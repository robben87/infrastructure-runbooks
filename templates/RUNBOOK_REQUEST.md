# Richiesta di creazione runbook

Usa questo file per avviare la creazione di un nuovo runbook tecnico.

Compila solo le informazioni che conosci già. I campi possono rimanere vuoti oppure riportare `da verificare`.
Dopo aver analizzato la richiesta, ChatGPT deve riassumere quanto compreso e porre una sola domanda integrativa per volta, senza ripetere informazioni già fornite.

Le regole complete di struttura, sicurezza, Change Request, rollback, validazione e pubblicazione sono definite in [RUNBOOK_TEMPLATE.md](RUNBOOK_TEMPLATE.md).

## 1. Identificazione

```yaml
title:
runbook_type: incident | operational_procedure | recovery
execution_mode: routine | planned | incident | emergency
```

## 2. Obiettivo

Descrivi cosa deve permettere di diagnosticare, eseguire o ripristinare il runbook.

```text
<OBIETTIVO>
```

## 3. Tecnologia e ambiente

```yaml
technologies:
  -
environment: development | test | staging | production
operating_systems:
  -
product_versions:
  -
```

## 4. Scenario o problema

Descrivi il contesto operativo, il problema osservato o l'attività da eseguire.

```text
<SCENARIO>
```

## 5. Sintomi ed evidenze

Inserisci errori, log, output, metriche o altri elementi disponibili. Non è necessario interpretarli.

```text
<EVIDENZE>
```

## 6. Impatto

```yaml
service_impact: none | limited | degraded | partial_outage | total_outage | da_verificare
affected_services:
  -
affected_users:
data_integrity_risk:
security_risk:
```

## 7. Attività già eseguite

Indica controlli, modifiche, tentativi e relativi risultati.

| Ordine | Attività eseguita | Risultato |
|---:|---|---|
| 1 |  |  |

## 8. Risultato atteso

Descrivi lo stato finale che deve dimostrare la riuscita della procedura.

```text
<RISULTATO_ATTESO>
```

## 9. Vincoli e rischi noti

Indica eventuali limiti operativi, finestre di intervento, dipendenze, divieti, rischi o requisiti aziendali già noti.

```text
<VINCOLI_E_RISCHI>
```

## 10. Materiale allegato e riferimenti

Elenca file, screenshot, ticket, documentazione ufficiale, standard aziendali o runbook correlati.

```yaml
attachments:
  -
references:
  -
```

---

## Istruzione finale per ChatGPT

Analizza quanto fornito applicando le regole di `RUNBOOK_TEMPLATE.md`.

Prima di produrre il runbook:

1. sanitizza automaticamente gli eventuali dati sensibili;
2. separa fatti confermati, ipotesi e informazioni mancanti;
3. riassumi ciò che hai compreso;
4. poni una sola domanda essenziale per volta e attendi la risposta;
5. non chiedere dati già presenti;
6. non inventare configurazioni, output, tempistiche o root cause;
7. mantieni il runbook nello stato `draft` finché non è documentata una validazione.
