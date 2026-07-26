# Template per la stesura di un runbook

Questo file definisce la struttura completa, le regole operative e i criteri di qualità
dei runbook tecnici. Non è il modulo da compilare per avviare un nuovo runbook.

Per una nuova richiesta utilizzare [RUNBOOK_REQUEST.md](RUNBOOK_REQUEST.md), che raccoglie
soltanto le informazioni iniziali essenziali. Le informazioni mancanti verranno poi
richieste una alla volta e il runbook finale sarà generato secondo questa specifica.

## Istruzioni per ChatGPT

Quando ricevi questo template:

1. analizza tutte le informazioni già fornite;
2. individua e sanitizza hostname, FQDN, indirizzi IP, domini, URL interni, nomi di
   clienti o ambienti, username, identificativi, credenziali, token, certificati e secret;
3. sostituisci i dati sensibili con placeholder coerenti, per esempio
   `<WEB_SERVER_01>`, `<DATABASE_HOST>`, `<INTERNAL_DOMAIN>` e `<SERVICE_NAME>`;
4. separa chiaramente:
   - fatti confermati;
   - ipotesi da verificare;
   - informazioni mancanti;
5. riassumi ciò che hai compreso prima di iniziare l'intervista;
6. poni una sola domanda per volta e attendi la risposta prima di continuare;
7. non ripetere domande alle quali è già stata fornita una risposta;
8. argomenta e integra tecnicamente le informazioni ricevute;
9. distingui standard ufficiali, direttive aziendali, scelte progettuali e
   raccomandazioni;
10. non inventare configurazioni, valori, output, tempistiche, root cause o riferimenti;
11. proponi prima controlli non invasivi;
12. utilizza comandi completi e specifici dello scenario sanificato, senza puntini di
    sospensione o parti implicite;
13. per ogni comando significativo indica scopo, destinazione, output atteso,
    interpretazione e azione successiva;
14. classifica ogni passaggio come `SAFE`, `CHANGE` o `DISRUPTIVE`;
15. per ogni passaggio `CHANGE` o `DISRUPTIVE`, notifica l'obbligo di apertura e
    gestione manuale di una Change Request con valutazione degli impatti;
16. non aprire, gestire o simulare il processo di Change Management;
17. per ogni passaggio `CHANGE` o `DISRUPTIVE`, documenta stato precedente, backup,
    rollback, condizioni di rollback e verifica del ripristino;
18. se uno di questi elementi non è applicabile, indicalo esplicitamente e motivane
    l'esclusione;
19. struttura la procedura con passaggi numerati e punti decisionali `se... allora...`;
20. verifica applicabilità, compatibilità, prerequisiti, rischi ed escalation;
21. prepara una bozza soltanto dopo avere raccolto le informazioni essenziali;
22. presenta il runbook per revisione: un documento non collaudato deve restare
    nello stato `draft`;
23. genera un workflow Figma/FigJam quando il runbook presenta più diramazioni,
    coinvolge più componenti oppure contiene passaggi `CHANGE` o `DISRUPTIVE`;
24. mantieni il Markdown come fonte operativa principale;
25. produci al termine un `README.md` pronto per GitHub.

## Classificazione dei passaggi

| Livello | Significato | Change Request |
|---|---|---|
| `SAFE` | Consultazione o controllo senza modifica dello stato | Non richiesta |
| `CHANGE` | Modifica della configurazione o dello stato del servizio | Da notificare come obbligatoria |
| `DISRUPTIVE` | Possibile interruzione, perdita di connettività o operazione difficilmente reversibile | Da notificare come obbligatoria |

Per ogni passaggio `CHANGE` o `DISRUPTIVE` inserire il seguente avviso:

> **Change Request richiesta:** prima dell'esecuzione deve essere aperta e gestita
> manualmente una Change Request, includendo la valutazione degli impatti. Il presente
> runbook si limita a notificare il requisito e non gestisce il processo di Change
> Management.

---

# Questionario

Compilare le informazioni disponibili. Utilizzare `da definire`, `da verificare` o
`non applicabile` quando opportuno.

## 1. Identificazione

```yaml
title:
short_description:

runbook_type: incident | operational_procedure | recovery
execution_mode: routine | planned | incident | emergency
scope_type: single_technology | cross_technology

technologies:
  -

tags:
  -
```

### Descrizione

- Qual è lo scopo del runbook?
- Quale risultato deve permettere di ottenere?
- In quali circostanze deve essere utilizzato?
- In quali circostanze non deve essere utilizzato?

## 2. Metadati e ciclo di vita

```yaml
document_version: 0.1.0
versioning_scheme: semantic
status: draft | validated | approved | deprecated

owner:
technical_reviewer:
approver:

created_at:
last_reviewed_at:
next_review_at:
review_frequency: 12_months
```

### Regole di versione

- `MAJOR`: modifica sostanziale del flusso, dei prerequisiti o dei rischi;
- `MINOR`: aggiunta di controlli, casistiche o passaggi compatibili;
- `PATCH`: correzioni o chiarimenti senza variazioni operative.

### Storico revisioni

| Versione | Data | Autore | Revisore | Modifica | Motivo | Validazione |
|---|---|---|---|---|---|---|
| 0.1.0 |  |  |  | Prima bozza |  | Non eseguita |

Il runbook deve essere riesaminato:

- almeno ogni 12 mesi;
- dopo un incidente rilevante;
- dopo modifiche alla tecnologia, all'architettura o agli standard;
- quando il suo utilizzo evidenzia errori, ambiguità o passaggi mancanti.

## 3. Applicabilità e compatibilità

```yaml
applicability:
  operating_systems:
    -
  product_versions:
    -
  environments:
    - development | test | staging | production
  supported_architectures:
    -
  exclusions:
    -
  version_specific_differences:
    -
```

- Su quali sistemi operativi e versioni è applicabile?
- Quali versioni dei prodotti sono supportate?
- Sono presenti differenze tra sviluppo, test, collaudo e produzione?
- Quali architetture, topologie o modalità di deployment sono supportate?
- Esistono condizioni che rendono il runbook non applicabile?

## 4. Impatto e priorità

```yaml
service_impact: none | limited | degraded | partial_outage | total_outage
priority: P1 | P2 | P3 | P4

impact_description:
priority_reason:

affected_services:
  -
affected_users:
data_integrity_risk:
security_risk:
```

- Qual è l'impatto osservato o previsto?
- Quanti servizi, nodi o utenti sono coinvolti?
- Esiste un rischio per integrità, disponibilità o riservatezza dei dati?
- La priorità deriva da criteri aziendali confermati?

Non dedurre automaticamente la priorità quando i criteri aziendali non sono disponibili.

## 5. Scenario, sintomi ed evidenze iniziali

```yaml
scenario:
symptoms:
  -
first_observed_at:
timezone:
frequency:
reproducible: true | false | unknown
trigger_event:
recent_changes:
  -
```

### Errori e output

Inserire messaggi di errore, log, eventi, schermate o output completi disponibili:

```text
<EVIDENZE_INIZIALI>
```

- Qual è il comportamento atteso?
- Qual è il comportamento effettivo?
- Il problema è continuo o intermittente?
- È riproducibile?
- Sono state eseguite modifiche prima della comparsa del problema?

## 6. Componenti, dipendenze e topologia

```yaml
components:
  - name:
    role:
    version:

dependencies:
  - source:
    destination:
    protocol:
    port:
    purpose:

external_dependencies:
  -
```

- Quali componenti partecipano al flusso?
- Quali dipendenze devono essere disponibili?
- Sono presenti bilanciatori, proxy, firewall, cluster, database o code?
- Su quale nodo o componente deve essere eseguito ciascun controllo?

## 7. Prerequisiti

```yaml
prerequisites:
  required_access:
    -
  required_permissions:
    -
  required_tools:
    -
  required_packages:
    -
  minimum_resources:
    -
  required_dependencies:
    -
  operational_window:
  incident_or_ticket_reference:
  change_request_reference:
```

### Checklist preliminare

- [ ] Ambiente identificato senza ambiguità
- [ ] Nodo o componente corretto identificato
- [ ] Accessi e permessi verificati
- [ ] Dipendenze necessarie disponibili
- [ ] Spazio disco e risorse minime verificati
- [ ] Backup disponibile, se richiesto
- [ ] Strumenti e pacchetti necessari presenti
- [ ] Finestra operativa verificata
- [ ] Incident o ticket di riferimento disponibile, se applicabile
- [ ] Change Request notificata per passaggi `CHANGE` o `DISRUPTIVE`

## 8. Tempi

```yaml
timing:
  estimated_total_duration:
  estimated_downtime:
  estimated_step_duration:
  estimated_rollback_duration:
```

Utilizzare `da misurare` quando non sono disponibili dati attendibili. Non produrre stime
arbitrarie.

## 9. Attività già eseguite

Per ogni tentativo già effettuato indicare:

| Ordine | Attività | Classificazione | Risultato | Evidenza | Reversibile |
|---:|---|---|---|---|---|
| 1 |  | `SAFE` / `CHANGE` / `DISRUPTIVE` |  |  |  |

- Quali verifiche sono già state eseguite?
- Quali modifiche sono già state tentate?
- È stato eseguito un rollback?
- Quali ipotesi sono già state escluse?

## 10. Ipotesi diagnostiche

```yaml
confirmed_facts:
  -
working_hypotheses:
  -
excluded_causes:
  -
missing_information:
  -
```

Le ipotesi devono essere ordinate in base alle evidenze disponibili, senza presentarle come
root cause confermate.

## 11. Procedura

Ripetere il blocco seguente per ogni passaggio.

### Passaggio `<NUMERO>` — `<TITOLO>`

```yaml
classification: SAFE | CHANGE | DISRUPTIVE
execution_target:
execution_method: manual | automated | partially_automated
automation_reference:
repeatable: true | false
repeatability_warning:
estimated_duration:
purpose:
```

#### Prerequisiti del passaggio

- 

#### Comando o attività

```bash
<COMANDO_COMPLETO_E_SANITIZZATO>
```

#### Output atteso

```text
<OUTPUT_ATTESO>
```

#### Interpretazione e punto decisionale

- Se `<CONDIZIONE_A>`, allora passare a `<PASSAGGIO_X>`.
- Se `<CONDIZIONE_B>`, allora passare a `<PASSAGGIO_Y>`.
- Se l'output non corrisponde ai casi documentati, interrompere ed eseguire
  l'escalation prevista.

#### Evidenze da conservare

- 

### Requisiti aggiuntivi per `CHANGE` e `DISRUPTIVE`

```yaml
change_request_notification:
impact_assessment:

previous_state:
backup_required:
backup_procedure:

rollback_procedure:
rollback_trigger:
recovery_verification:
```

## 12. Verifica finale

```yaml
expected_final_state:
service_verification:
  -
dependency_verification:
  -
functional_verification:
  -
technical_verification:
  -
```

- Quale stato dimostra che la procedura è riuscita?
- Come si verifica il servizio dall'esterno?
- Come si verificano le dipendenze?
- Quale output deve essere conservato?

## 13. Monitoraggio successivo

Questa sezione è condizionale e deve essere motivata.

```yaml
post_action_monitoring:
  required: true | false
  reason:
  observation_period:
  monitored_metrics:
    -
  monitored_logs:
    -
  success_criteria:
    -
  failure_thresholds:
    -
  responsible_role:
  final_status:
```

## 14. Escalation

```yaml
escalation:
  stop_conditions:
    -
  maximum_troubleshooting_time:
  unexpected_error_handling:
  rollback_failure:
  data_loss_risk:
  impact_worsening:
  escalation_target:
    -
  required_evidence:
    -
```

Utilizzare ruoli o gruppi tecnici, non nomi personali.

## 15. Pacchetto delle evidenze

Raccogliere, quando applicabile:

- [ ] Timestamp e timezone
- [ ] Host sanificato e ruolo del nodo
- [ ] Versione dei componenti
- [ ] Stato iniziale del servizio
- [ ] Comandi e attività eseguiti
- [ ] Output rilevanti
- [ ] Estratti dei log
- [ ] Stato finale
- [ ] Errori non previsti
- [ ] Riferimento all'incident
- [ ] Riferimento alla Change Request

## 16. Root cause analysis

Obbligatoria per `runbook_type: incident`. Può inizialmente contenere `in analisi`.

```yaml
root_cause_analysis:
  status: in_analysis | confirmed
  confirmed_root_cause:
  contributing_factors:
    -
  trigger_event:
  why_detection_failed_or_was_delayed:
  corrective_actions:
    -
  preventive_actions:
    -
  monitoring_improvements:
    -
  related_problem_record:
```

Non confondere il ripristino del servizio con l'identificazione della root cause.

## 17. Validazione

```yaml
validation:
  environment:
  validation_date:
  component_versions:
    -
  tested_steps:
    -
  untested_steps:
    -
  result:
  evidence:
    -
  validated_by:
```

Un runbook non collaudato rimane `draft`, anche se è stato revisionato tecnicamente.

## 18. Workflow Figma/FigJam

```yaml
workflow:
  required: true | false
  reason:
  type: troubleshooting | operational | recovery
  figma_url:
  exported_file: assets/workflow.svg
```

Il workflow è richiesto quando si verifica almeno una delle condizioni seguenti:

- sono presenti più diramazioni decisionali;
- sono coinvolti più componenti o tecnologie;
- è presente almeno un passaggio `CHANGE`;
- è presente almeno un passaggio `DISRUPTIVE`.

Il diagramma deve:

- rappresentare i passaggi con la stessa numerazione del runbook;
- distinguere visivamente `SAFE`, `CHANGE` e `DISRUPTIVE`;
- mostrare condizioni, rollback ed escalation;
- essere modificabile in Figma/FigJam;
- essere esportato in SVG o PNG nella cartella `assets`;
- non sostituire la procedura Markdown.

## 19. Riferimenti

```yaml
references:
  official_documentation:
    -
  company_standards:
    -
  related_runbooks:
    -
  incidents:
    -
  change_requests:
    -
```

Distinguere sempre documentazione ufficiale, standard aziendali e raccomandazioni.

---

# Struttura del repository

```text
templates/
├── RUNBOOK_REQUEST.md
└── RUNBOOK_TEMPLATE.md

runbooks/
└── <tecnologia-principale>/
    └── <nome-runbook>/
        ├── README.md
        └── assets/
            └── workflow.svg
```

Regole:

- cartelle in minuscolo;
- parole separate da trattini;
- nessun riferimento sensibile nel nome dei file o delle cartelle;
- runbook principale nel file `README.md`;
- diagrammi e immagini nella cartella `assets`;
- richiesta iniziale nel file `templates/RUNBOOK_REQUEST.md`;
- specifica completa nel file `templates/RUNBOOK_TEMPLATE.md`.
