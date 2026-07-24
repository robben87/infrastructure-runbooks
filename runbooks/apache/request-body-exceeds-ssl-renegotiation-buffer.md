# Apache — Request body exceeds SSL renegotiation buffer

## Metadati

| Campo | Valore |
|---|---|
| ID | `APACHE-001` |
| Stato | `Bozza` |
| Criticità | `Media` |
| Owner tecnico | `Da assegnare` |
| Ultima revisione | `2026-07-24` |
| Versione | `0.1` |
| Ambienti interessati | `Da verificare` |
| Tag | `apache2, mod_ssl, client-certificate, request-body` |

> **Stato della validazione:** gli errori riportati nei Sintomi e la presenza di una `Location` applicativa dedicata derivano da un caso reale. Comandi, output, causa e correzione descritti di seguito costituiscono una ricostruzione tecnica da validare su un sistema reale prima di promuovere il runbook allo stato `Approvato`.

## Scopo

Diagnosticare gli errori `AH02018` e `AH02257` generati quando Apache deve conservare il body di una richiesta durante una nuova verifica SSL, ma la sua dimensione supera il buffer configurato.

## Ambito

### Incluso

- Apache HTTP Server 2.4 con `mod_ssl`.
- Verifica del certificato client applicata a una `Location` specifica.
- Richieste con body superiore al valore predefinito di `SSLRenegBufferSize`.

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

- dimensione effettiva del request body;
- limite mostrato da `AH02018`;
- dimensione massima prevista dall'applicazione;
- numero massimo di richieste concorrenti sulla `Location`.

**Risultati e interpretazione**

| Risultato | Significato | Passo successivo |
|---|---|---|
| Body maggiore di 131072 byte e minore o uguale a 1048576 byte | Un buffer da 1 MiB può coprire il caso | Valutare l'azione correttiva |
| Body può superare 1048576 byte | Il valore di esempio non è sufficiente | Concordare il limite con il team applicativo |
| Dimensione del body non nota | Non è possibile dimensionare in sicurezza | Raccogliere l'evidenza prima della modifica |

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

- **Operazione:** confermare la dimensione massima del body con il team applicativo e individuare il solo contesto interessato.
- **Rischio:** basso; attività di analisi in sola lettura.
- **Autorizzazione richiesta:** nessuna per la raccolta dati.
- **Rollback:** non applicabile.

### Azione con autorizzazione

Aggiungere `SSLRenegBufferSize` esclusivamente alla `Location` interessata. Esempio da 1 MiB:

```apache
<Location "/api/upload/fake-location">
    SSLVerifyClient require
    SSLRenegBufferSize 1048576
</Location>
```

- **Operazione:** impostare il buffer al valore concordato, eseguire il test sintattico e applicare un reload controllato.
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
- la verifica del certificato client continua a funzionare;
- il servizio non mostra nuovi errori correlati dopo il reload;
- il comportamento rimane stabile durante la finestra di osservazione concordata.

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

## Problemi correlati e riferimenti

- [Apache HTTP Server 2.4 — SSLRenegBufferSize](https://httpd.apache.org/docs/2.4/mod/mod_ssl.html#sslrenegbuffersize)
- [Apache HTTP Server 2.4 — SSLVerifyClient](https://httpd.apache.org/docs/2.4/mod/mod_ssl.html#sslverifyclient)

## Casi reali validati

Nessun caso ancora validato end-to-end. Gli errori iniziali derivano da un caso reale, mentre la sequenza diagnostica e la correzione devono essere confermate su un sistema disponibile.

## Cronologia delle revisioni

La cronologia Git conserva il dettaglio completo delle modifiche. Riportare qui soltanto le revisioni approvate del contenuto operativo.

| Data | Versione | Modifica | Proposta da | Approvata da |
|---|---|---|---|---|
| `2026-07-24` | `0.1` | Prima bozza basata su caso Apache parzialmente ricostruito | `AI` | `In attesa` |
