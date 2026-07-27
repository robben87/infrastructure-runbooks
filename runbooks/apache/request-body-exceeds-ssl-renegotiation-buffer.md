# Apache — Request body exceeds SSL renegotiation buffer

## Metadati

| Campo | Valore |
|---|---|
| ID | `APACHE-001` |
| Stato | `Validato (POC)` |
| Criticità | `Media` |
| Owner tecnico | `Mario Rossi (POC - nome fittizio)` |
| Ultima revisione | `2026-07-27` |
| Versione | `0.2` |
| Ambienti interessati | `Apache HTTP Server 2.4 con mod_ssl; caso validato su Ubuntu 22.04.5 LTS e Apache 2.4.52` |
| Tag | `apache2, mod_ssl, client-certificate, request-body` |

> **Stato della validazione:** POC validata su un caso reale in produzione con Ubuntu 22.04.5 LTS, Apache 2.4.52 e `mod_ssl`. Dopo l'impostazione di `SSLRenegBufferSize 1048576` nelle `Location` valutate dal tecnico, la richiesta precedentemente in errore è stata completata correttamente. L'ultimo errore è stato rilevato il 16 luglio 2026; nei successivi 12 giorni di osservazione non sono ricomparsi `AH02018` o `AH02257` e non sono state segnalate anomalie applicative.

## Scopo

Diagnosticare gli errori `AH02018` e `AH02257` generati quando Apache deve conservare il body di una richiesta durante una nuova verifica SSL, ma la sua dimensione supera il buffer configurato.

## Ambito

### Incluso

- Apache HTTP Server 2.4 con `mod_ssl`.
- Verifica del certificato client applicata a una `Location` specifica.
- Richieste con body superiore al valore predefinito di `SSLRenegBufferSize`.
- Caso reale validato su Ubuntu 22.04.5 LTS con Apache 2.4.52.

### Escluso

- Errori TLS durante l'handshake iniziale.
- Problemi di upload imposti dall'applicazione o da direttive quali `LimitRequestBody`.
- Modifiche alla PKI, ai certificati o alle CA autorizzate.

## Sintomi

Nel log di Apache compaiono:

```text
AH02018: request body exceeds maximum size (131072) for SSL buffer
AH02257: could not buffer message body to allow SSL renegotiation to proceed
```

La richiesta verso la `Location` protetta non viene completata. Il valore `131072` corrisponde a 128 KiB, valore predefinito di `SSLRenegBufferSize`.

## Prerequisiti

### Informazioni da raccogliere

- Timestamp della richiesta fallita.
- URL o `Location` interessata.
- Dimensione del request body.
- VirtualHost che gestisce la richiesta.
- Versione di Apache e moduli caricati.
- Eventuali modifiche SSL recenti.

### Accessi e strumenti necessari

- Accesso in lettura alla configurazione Apache e ai log.
- Comandi `apache2ctl`, `grep` e `find`.
- Autorizzazione al reload esclusivamente per l'applicazione della correzione.

## Rischi e limitazioni

- I controlli diagnostici sono in sola lettura.
- Un buffer più grande aumenta la memoria potenzialmente utilizzata per ogni richiesta interessata.
- Non aumentare il valore globalmente senza valutare l'impatto.
- Non assumere `1048576` come valore standard: è il valore applicato nel caso reale della POC.
- Valutare separatamente ogni `Location`; l'estensione della modifica ad altre `Location` è una decisione del tecnico basata sul funzionamento del servizio.
- Non inserire nei ticket body delle richieste, certificati o altri dati sensibili.
- La modifica deve superare il test sintattico prima del reload.

## Diagnostica

Eseguire i controlli nell'ordine indicato. Non passare al controllo successivo senza aver valutato il risultato del precedente.

### 1. Correlare gli errori alla richiesta

**Obiettivo**

Confermare che `AH02018` e `AH02257` si riferiscano alla stessa richiesta e individuare la `Location` interessata.

**Comando**

```bash
grep -nE 'AH02018|AH02257' <file-error-log>
```

**Risultati e interpretazione**

| Risultato | Significato | Passo successivo |
|---|---|---|
| Entrambi gli errori hanno timestamp e contesto compatibili | Apache non riesce a conservare il body durante la verifica SSL | Controllo 2 |
| Compare solo uno degli errori | Evidenza incompleta | Ampliare l'intervallo dei log e correlare access log/error log |
| Il problema riguarda un handshake iniziale | Scenario differente | Usare un runbook TLS dedicato |

**Evidenze da conservare**

- Timestamp, codice errore, VirtualHost e URI anonimizzato.
- Dimensione del body, se disponibile.

### 2. Verificare il valore del buffer

**Obiettivo**

Stabilire se Apache usa il default di 131072 byte oppure un valore configurato esplicitamente.

Eseguire dalla directory principale della configurazione Apache:

```bash
grep -Rni 'SSLRenegBufferSize' .
```

**Risultati e interpretazione**

| Risultato | Significato | Passo successivo |
|---|---|---|
| Nessuna corrispondenza e log con limite `131072` | È in uso il default di 128 KiB | Controllo 3 |
| Direttiva trovata nella `Location` interessata | È in uso il valore esplicito indicato | Confrontarlo con la dimensione massima attesa del body |
| Direttiva in un contesto non ammesso | La configurazione può fallire al test sintattico | Correggere il contesto prima del reload |

**Evidenze da conservare**

- File, riga, contesto e valore della direttiva, se presente.

### 3. Individuare la verifica SSL applicata alla Location

**Obiettivo**

Confermare che la richiesta entri in una configurazione SSL più restrittiva rispetto al contesto precedente.

Eseguire dalla directory principale della configurazione Apache:

```bash
grep -RniE 'SSLVerifyClient|SSLRequire|SSLRenegBufferSize|<Location' .
```

Verificare inoltre gli include caricati:

```bash
apache2ctl -t -D DUMP_INCLUDES
```

**Risultati e interpretazione**

| Risultato | Significato | Passo successivo |
|---|---|---|
| La `Location` usa `SSLVerifyClient require` e il body supera il buffer | Causa compatibile con il caso descritto | Controllo 4 |
| La direttiva si trova in un file incluso esternamente | La prima ricerca non copriva tutta la configurazione attiva | Analizzare il file incluso |
| Nessuna direttiva SSL per directory/location | La causa non è confermata | Effettuare escalation senza applicare la correzione |

**Evidenze da conservare**

- Estratto anonimizzato della `Location` e percorso del file attivo.
- Output di `DUMP_INCLUDES` pertinente.

### 4. Confrontare body e limite

**Obiettivo**

Dimensionare il buffer in base alla dimensione massima realmente prevista, evitando aumenti arbitrari.

Confrontare:

- dimensione del file inviato, se disponibile;
- dimensione effettiva del request body, se misurabile;
- limite mostrato da `AH02018`;
- dimensione massima prevista dall'applicazione, da concordare con i reparti applicativi;
- numero massimo di richieste concorrenti sulla `Location`.

Il metodo di rilevazione dipende dal funzionamento del servizio. Non assumere che la dimensione del file coincida sempre con quella dell'intero request body.

**Risultati e interpretazione**

| Risultato | Significato | Passo successivo |
|---|---|---|
| Il body supera il limite riportato nel log e la dimensione massima attesa è nota | Il buffer corrente non è sufficiente | Concordare il nuovo valore con i reparti applicativi e valutarne l'impatto |
| È nota soltanto la dimensione del file | Il request body completo può avere dimensione differente | Usare il dato come evidenza indicativa e coinvolgere i reparti applicativi |
| La dimensione massima non è nota o può crescere | Non esiste un valore standard applicabile in sicurezza | Non scegliere il buffer arbitrariamente; completare la valutazione tecnica prima della modifica |

**Evidenze da conservare**

- Dimensione osservata e dimensione massima concordata, senza conservare il contenuto del body.

## Causa identificata

La causa è confermata soltanto quando tutte le seguenti condizioni sono vere:

- la richiesta attraversa una `Location` con verifica del certificato client;
- Apache registra `AH02018` e `AH02257` per la stessa richiesta;
- il request body supera il limite indicato nel log;
- non è presente un'altra limitazione applicativa o Apache che spieghi il rifiuto.

Nel caso ricostruito, la `Location` anonimizzata è:

```apache
<Location "/api/upload/fake-location">
    SSLVerifyClient require
</Location>
```

## Azioni correttive

### Azione non invasiva

- **Operazione:** rilevare, dove possibile, la dimensione del file o del request body; concordare la dimensione massima attesa con i reparti applicativi e individuare i contesti interessati.
- **Rischio:** basso; attività di analisi in sola lettura.
- **Autorizzazione richiesta:** nessuna per la raccolta dati.
- **Rollback:** non applicabile.

### Azione con autorizzazione

Aggiungere `SSLRenegBufferSize` alle sole `Location` che il tecnico ritiene interessate dopo la valutazione del flusso applicativo. Il valore deve essere dimensionato per il servizio e concordato con i reparti applicativi.

Nel caso reale della POC è stato applicato 1 MiB; il valore seguente è un'evidenza del caso validato e non un valore standard:

```apache
<Location "/api/upload/fake-location">
    SSLVerifyClient require
    SSLRenegBufferSize 1048576
</Location>
```

- **Operazione:** aprire il change previsto dalla procedura aziendale, impostare il buffer al valore concordato, eseguire il test sintattico e applicare un reload controllato.
- **Rischio:** medio; un limite maggiore può aumentare il consumo di memoria per le richieste concorrenti.
- **Autorizzazione richiesta:** owner del servizio o procedura aziendale di change.
- **Rollback:** rimuovere la direttiva aggiunta o ripristinare il valore precedente, ripetere il test sintattico e applicare un nuovo reload.

Non collocare la direttiva direttamente nel contesto `<VirtualHost>`: nelle versioni interessate dal caso può produrre l'errore `SSLRenegBufferSize not allowed in <VirtualHost> context`.

Prima del reload:

```bash
apache2ctl configtest
```

Procedere soltanto se l'output è:

```text
Syntax OK
```

## Verifica della risoluzione

La problematica può considerarsi risolta quando:

- una richiesta di prova con body rappresentativo completa correttamente la `Location`;
- non ricompaiono `AH02018` o `AH02257` durante il test;
- `SSLVerifyClient require` rimane attivo nel contesto interessato;
- il servizio non mostra nuovi errori correlati dopo il reload;
- il comportamento rimane stabile durante la finestra di osservazione concordata.

Il test con certificato client assente o non valido è marcato **non applicabile** per questa POC. La continuità della verifica mTLS è considerata validata operativamente perché, dopo la modifica e il reload, il servizio in produzione ha continuato a funzionare correttamente senza anomalie o segnalazioni.

## Escalation

### Quando effettuare escalation

- Non è possibile individuare la direttiva che provoca la verifica SSL.
- La dimensione massima del body non è nota.
- Il valore necessario è elevato rispetto alla concorrenza prevista.
- La modifica richiede di spostare la verifica del certificato client al VirtualHost.
- Gli errori persistono dopo una correzione validata.

### Informazioni da fornire

- Versione Apache e moduli SSL caricati.
- VirtualHost e `Location` anonimizzati.
- Timestamp e codici errore.
- Dimensione del body e limite configurato.
- Output di `apache2ctl configtest`.
- Esito della richiesta di verifica.

## Rollback

1. Ripristinare la configurazione precedente della `Location`.
2. Eseguire:

   ```bash
   apache2ctl configtest
   ```

3. Se il risultato è `Syntax OK`, applicare il reload secondo la procedura aziendale.
4. Verificare che Apache sia operativo e registrare l'eventuale ricomparsa degli errori originali.

> **Stato del rollback nella POC:** procedura documentata, non eseguita sul caso reale.

## Problemi correlati e riferimenti

- [Apache HTTP Server 2.4 — SSLRenegBufferSize](https://httpd.apache.org/docs/2.4/mod/mod_ssl.html#sslrenegbuffersize)
- [Apache HTTP Server 2.4 — SSLVerifyClient](https://httpd.apache.org/docs/2.4/mod/mod_ssl.html#sslverifyclient)

## Casi reali validati

| Voce | Evidenza |
|---|---|
| Piattaforma | Ubuntu 22.04.5 LTS |
| Web server | Apache 2.4.52 con `ssl_module (shared)` |
| Configurazione | `SSLVerifyClient require` e `SSLRenegBufferSize 1048576` in contesto `<Location>` |
| Dimensione osservata | File o request body indicativamente nell'intervallo 580–600 KiB; misura esatta non disponibile |
| Esito funzionale | La richiesta precedentemente in errore è stata completata correttamente |
| Esito log | Nessuna nuova occorrenza di `AH02018` o `AH02257` |
| Ultimo errore | 16 luglio 2026 |
| Osservazione | 12 giorni in produzione senza anomalie o segnalazioni |
| Test mTLS negativo | Non applicabile nella POC; continuità validata dal corretto funzionamento del servizio in produzione |
| Rollback | Documentato, non eseguito sul caso reale |

## Cronologia delle revisioni

La cronologia Git conserva il dettaglio completo delle modifiche. Riportare qui soltanto le revisioni approvate del contenuto operativo.

| Data | Versione | Modifica | Proposta da | Approvata da |
|---|---|---|---|---|
| `2026-07-24` | `0.1` | Prima bozza basata su caso Apache parzialmente ricostruito | `AI` | `In attesa` |
| `2026-07-27` | `0.2` | POC validata su caso reale; aggiornati dimensionamento, verifica, rollback ed evidenze operative | `Mario Rossi (POC - nome fittizio)` | `Validato (POC)` |
