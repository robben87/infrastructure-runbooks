# [Tecnologia] — [Problema o scenario]

## Metadati

| Campo | Valore |
|---|---|
| ID | `[TECNOLOGIA-NNN]` |
| Stato | `Bozza` \| `Approvato` \| `Obsoleto` |
| Criticità | `Bassa` \| `Media` \| `Alta` \| `Critica` |
| Owner tecnico | `[team o ruolo]` |
| Ultima revisione | `YYYY-MM-DD` |
| Versione | `1.0` |
| Ambienti interessati | `[sviluppo, collaudo, produzione]` |
| Tag | `[tag1, tag2]` |

## Scopo

Descrivere il problema affrontato e il risultato operativo che il runbook permette di ottenere.

## Ambito

### Incluso

- Indicare sistemi, componenti e scenari coperti.

### Escluso

- Indicare ciò che richiede un altro runbook o l'intervento di un team differente.

## Sintomi

- Errori osservabili.
- Comportamenti anomali.
- Metriche o alert associati.
- Impatto sul servizio.

## Prerequisiti

### Informazioni da raccogliere

- Host, cluster, servizio o applicazione interessati.
- Ambiente.
- Data e ora di inizio del problema.
- Versioni dei componenti coinvolti.
- Modifiche, deploy o riavvii recenti.

### Accessi e strumenti necessari

- Permessi richiesti.
- Comandi o client necessari.
- Posizione dei log.

## Rischi e limitazioni

- Indicare quali verifiche sono in sola lettura.
- Indicare quali operazioni richiedono autorizzazione.
- Non inserire password, token, certificati o altri dati sensibili.
- Specificare i possibili impatti sul servizio.

## Diagnostica

Eseguire i controlli nell'ordine indicato. Non passare al controllo successivo senza aver valutato il risultato del precedente.

### 1. [Nome del controllo]

**Obiettivo**

Spiegare cosa verifica questo passaggio.

**Comando**

```bash
<comando>
```

**Risultati e interpretazione**

| Risultato | Significato | Passo successivo |
|---|---|---|
| `[output o condizione]` | `[interpretazione]` | `[azione o sezione]` |

**Evidenze da conservare**

- Indicare l'output da allegare al ticket o alla richiesta di escalation.
- Rimuovere o anonimizzare eventuali dati sensibili.

### 2. [Nome del controllo successivo]

Ripetere la struttura del controllo precedente.

## Causa identificata

Descrivere i criteri necessari per confermare la causa, distinguendola da sintomi e ipotesi non verificate.

## Azioni correttive

### Azione non invasiva

- **Operazione:** `[descrizione]`
- **Rischio:** `[basso/medio/alto e motivazione]`
- **Autorizzazione richiesta:** `[nessuna o ruolo richiesto]`
- **Rollback:** `[procedura oppure non applicabile]`

### Azione con autorizzazione

- **Operazione:** `[descrizione]`
- **Rischio:** `[basso/medio/alto e motivazione]`
- **Autorizzazione richiesta:** `[ruolo o team]`
- **Rollback:** `[procedura completa]`

## Verifica della risoluzione

La problematica può considerarsi risolta quando:

- il sintomo non è più presente;
- il servizio risulta operativo;
- metriche e log sono regolari;
- il comportamento rimane stabile per il tempo previsto;
- non sono stati introdotti nuovi errori correlati.

## Escalation

### Quando effettuare escalation

- I controlli non permettono di identificare la causa.
- Esiste un rischio di indisponibilità o perdita di dati.
- Sono necessarie modifiche applicative o infrastrutturali non autorizzate.
- Il problema supera l'ambito definito dal runbook.

### Informazioni da fornire

- Sistemi e ambiente coinvolti.
- Timestamp del problema.
- Controlli eseguiti e relativi output.
- Risultati ottenuti.
- Modifiche eventualmente effettuate.
- Stato attuale del servizio.

## Rollback

Descrivere come annullare in sicurezza tutte le modifiche previste dal runbook e come verificare il ripristino dello stato precedente.

## Problemi correlati e riferimenti

- `[Link a un altro runbook]`
- `[Documentazione interna]`
- `[Documentazione ufficiale]`

## Casi reali validati

Inserire soltanto casi anonimizzati, tecnicamente confermati e utili alla procedura.

| Data | Scenario | Causa confermata | Soluzione verificata | Riferimento |
|---|---|---|---|---|
| `YYYY-MM-DD` | `[scenario anonimizzato]` | `[causa]` | `[soluzione]` | `[ticket o riferimento]` |

## Cronologia delle revisioni

La cronologia Git conserva il dettaglio completo delle modifiche. Riportare qui soltanto le revisioni approvate del contenuto operativo.

| Data | Versione | Modifica | Proposta da | Approvata da |
|---|---|---|---|---|
| `YYYY-MM-DD` | `1.0` | Prima versione | `[autore]` | `[approvatore]` |
