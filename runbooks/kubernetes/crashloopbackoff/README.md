# Kubernetes — Diagnosi e ripristino di `CrashLoopBackOff`

## Metadati

```yaml
document_version: 0.1.0
status: draft
runbook_type: incident
execution_mode: incident
owner: infrastructure_sysadmin
technical_reviewer: da_definire
approver: da_definire
created_at: 2026-07-26
last_reviewed_at: non_applicabile
next_review_at: 2027-07-26
review_frequency: 12_months
```

| Versione | Data | Autore | Revisore | Modifica | Motivo | Validazione |
|---|---|---|---|---|---|---|
| 0.1.0 | 2026-07-26 | ChatGPT, su indicazioni del team Infrastrutture | Da definire | Prima bozza | POC del processo di creazione runbook | Non eseguita |

## Scopo

Diagnosticare la causa di un container in stato `CrashLoopBackOff` e applicare
l'azione di ripristino coerente con le evidenze raccolte.

`CrashLoopBackOff` indica che Kubernetes sta ritardando i tentativi di riavvio di un
container che continua a terminare. Non identifica da solo la root cause.

## Applicabilità

```yaml
platform: upstream_kubernetes
kubernetes_version:
  fixed_version: false
  preventive_check: required
container_runtime: CRI
node_tool: crictl
operating_systems:
  - Ubuntu
  - RHEL
  - Rocky Linux
init_system: systemd
environments:
  - development
  - test
  - staging
  - production
workload_controllers:
  - Deployment
  - StatefulSet
  - DaemonSet
  - Job
  - CronJob
exclusions:
  - Windows worker nodes
  - OpenShift-specific procedures
  - Rancher-specific procedures
  - cloud-provider-specific procedures for EKS, AKS and GKE
```

La procedura è indipendente dalla versione del sistema operativo. Le eventuali
differenze tra versioni devono essere verificate prima dell'esecuzione.

## Ruolo operativo e accessi

- Sysadmin del team Infrastrutture.
- Accesso amministrativo al cluster tramite `kubectl`.
- Accesso `root` o `sudo` ai worker Linux.
- `crictl` configurato verso il runtime CRI del nodo.
- Accesso alla fonte dichiarativa del workload: repository, pipeline o Helm.

Se manca uno degli accessi, eseguire soltanto i controlli compatibili e conservare le
evidenze prima dell'escalation.

## Impatto e priorità

```yaml
service_impact: da_verificare
priority: da_verificare
impact_description: dipende dal numero di repliche sane e dal ruolo del workload
affected_services:
  - da_verificare
affected_users: da_verificare
data_integrity_risk: da_verificare
security_risk: da_verificare
```

Non dedurre la priorità dal solo stato `CrashLoopBackOff`. Prima di intervenire
verificare almeno:

- numero di repliche desiderate, disponibili e non disponibili;
- presenza di altri pod sani dello stesso workload;
- eventuale ruolo primario o stateful del pod;
- impatto applicativo effettivo;
- rischio di perdita o corruzione dei dati.

## Classificazione operativa

| Livello | Significato | Change Request |
|---|---|---|
| `SAFE` | Lettura o controllo senza modifica dello stato | Non richiesta |
| `CHANGE` | Modifica della configurazione o dello stato | Obbligatoria |
| `DISRUPTIVE` | Possibile interruzione o azione difficilmente reversibile | Obbligatoria |

> **Change Request richiesta:** prima di ogni passaggio `CHANGE` o `DISRUPTIVE`
> deve essere aperta e gestita manualmente una Change Request, includendo la
> valutazione degli impatti. Questo runbook non gestisce il processo di Change
> Management.

## Tempi

```yaml
estimated_total_duration: da_misurare
estimated_downtime: dipende_dalla_ridondanza_del_workload
estimated_step_duration: da_misurare
estimated_rollback_duration: da_misurare
```

## Checklist preliminare

- [ ] Cluster e ambiente identificati senza ambiguità.
- [ ] Namespace, pod e container interessato identificati.
- [ ] Accessi `kubectl` e `sudo` verificati.
- [ ] Incident o ticket di riferimento disponibile.
- [ ] Impatto e repliche sane verificati.
- [ ] Versione client e server Kubernetes rilevata.
- [ ] Controller proprietario del pod identificato.
- [ ] Fonte dichiarativa del workload identificata.
- [ ] Change Request disponibile prima di azioni `CHANGE` o `DISRUPTIVE`.
- [ ] Evidenze iniziali salvate prima di modificare lo stato.

## Variabili utilizzate

Sostituire tutti i placeholder prima dell'esecuzione:

```text
<CONTEXT>              contesto kubectl corretto
<NAMESPACE>            namespace del workload
<POD>                  pod in CrashLoopBackOff
<CONTAINER>            container in errore
<CONTROLLER_KIND>      deployment, statefulset, daemonset, job o cronjob
<CONTROLLER_NAME>      nome del controller
<NODE>                 worker sul quale è schedulato il pod
<CONTAINER_ID>         identificativo CRI del container
<APPROVED_DEBUG_IMAGE> immagine diagnostica approvata
<REVISION>             revisione precedente verificata
```

## Procedura diagnostica

### 1. Verificare contesto e compatibilità

```yaml
classification: SAFE
execution_target: postazione_amministrativa
execution_method: manual
repeatable: true
purpose: evitare di operare sul cluster errato e rilevare le versioni
```

```bash
kubectl config current-context
kubectl config use-context <CONTEXT>
kubectl version
```

Risultato atteso:

- il contesto corrente corrisponde al cluster interessato;
- client e server Kubernetes rispondono;
- le versioni sono registrate nelle evidenze.

Se il contesto non è quello atteso, interrompere la procedura. Il comando
`kubectl config use-context` modifica soltanto il contesto locale e deve essere
eseguito esclusivamente dopo aver identificato il cluster corretto.

### 2. Confermare stato, nodo e container interessato

```yaml
classification: SAFE
execution_target: api_server
execution_method: manual
repeatable: true
purpose: confermare CrashLoopBackOff e delimitare il problema
```

```bash
kubectl get pod -n <NAMESPACE> <POD> -o wide
kubectl get pod -n <NAMESPACE> <POD> \
  -o jsonpath='{range .status.initContainerStatuses[*]}init{"\t"}{.name}{"\t"}{.state.waiting.reason}{"\t"}{.lastState.terminated.reason}{"\t"}{.lastState.terminated.exitCode}{"\t"}{.restartCount}{"\n"}{end}{range .status.containerStatuses[*]}app{"\t"}{.name}{"\t"}{.state.waiting.reason}{"\t"}{.lastState.terminated.reason}{"\t"}{.lastState.terminated.exitCode}{"\t"}{.restartCount}{"\n"}{end}'
```

Conservare:

- nome del container o init container in errore;
- `waiting.reason`;
- motivo e codice di uscita dell'ultima terminazione;
- numero di riavvii;
- nodo assegnato.

Se il pod non è più presente, individuare il pod sostitutivo tramite etichette del
workload e ripetere il controllo sul nuovo oggetto.

### 3. Raccogliere eventi e descrizione del pod

```yaml
classification: SAFE
execution_target: api_server
execution_method: manual
repeatable: true
purpose: rilevare errori di probe, mount, configurazione, scheduling e runtime
```

```bash
kubectl describe pod -n <NAMESPACE> <POD>
kubectl get events -n <NAMESPACE> \
  --field-selector involvedObject.name=<POD> \
  --sort-by=.lastTimestamp
```

Ricercare in particolare:

- fallimenti di liveness o startup probe;
- errori di mount o permessi;
- riferimenti a `ConfigMap` o `Secret` mancanti;
- problemi di immagine o runtime;
- riavvii avviati dal kubelet;
- pressione o indisponibilità del nodo.

Gli eventi hanno una conservazione limitata: raccoglierli prima di eliminare o
ricreare il pod.

### 4. Leggere i log correnti e precedenti

```yaml
classification: SAFE
execution_target: api_server_e_kubelet
execution_method: manual
repeatable: true
purpose: ottenere l'errore dell'istanza corrente e di quella terminata
```

```bash
kubectl logs -n <NAMESPACE> <POD> -c <CONTAINER> \
  --timestamps --tail=200
kubectl logs -n <NAMESPACE> <POD> -c <CONTAINER> \
  --previous --timestamps --tail=200
```

Se il problema riguarda un init container, impostare `<CONTAINER>` con il nome
dell'init container.

Interpretazione:

- errore applicativo o stack trace: passare al ramo **Errore applicativo**;
- file, variabile o configurazione mancante: passare a **Configurazione e secret**;
- connessione rifiutata, timeout o risoluzione DNS: passare a **Dipendenze esterne**;
- assenza di log: proseguire con eventi, stato terminato e controlli sul nodo.

Non riportare in ticket o repository credenziali, token o contenuti di secret presenti
nei log.

### 5. Identificare controller e configurazione effettiva

```yaml
classification: SAFE
execution_target: api_server
execution_method: manual
repeatable: true
purpose: individuare la fonte che ricrea il pod e confrontare lo stato applicato
```

```bash
kubectl get pod -n <NAMESPACE> <POD> \
  -o jsonpath='{range .metadata.ownerReferences[*]}{.kind}{"\t"}{.name}{"\n"}{end}'
kubectl get pod -n <NAMESPACE> <POD> -o yaml
kubectl get <CONTROLLER_KIND> -n <NAMESPACE> <CONTROLLER_NAME> -o yaml
```

Il proprietario diretto può essere un `ReplicaSet` o un `Job`. In tal caso risalire al
controller superiore prima di applicare modifiche.

Verificare:

- `command`, `args`, immagine e tag;
- variabili d'ambiente e riferimenti a `ConfigMap`/`Secret`;
- probe;
- request e limit;
- volume, mount path e security context;
- strategia di aggiornamento;
- revisioni e modifiche recenti.

Non usare `kubectl get secret ... -o yaml` per raccogliere evidenze. Verificare
esistenza, metadati e chiavi attese senza esporre i valori.

## Matrice diagnostica

| Evidenza | Verifica successiva | Causa possibile |
|---|---|---|
| `lastState.terminated.reason=OOMKilled` o exit code `137` | Controllare limit, consumo, eventi e pressione del nodo | Limite memoria o memoria del nodo |
| Exit code diverso da zero con stack trace | Correlare log e configurazione applicativa | Errore applicativo o `entrypoint` |
| `CreateContainerConfigError` o riferimenti mancanti | Verificare esistenza e chiavi di `ConfigMap`/`Secret` | Configurazione incompleta |
| `Unhealthy` negli eventi | Confrontare probe con porta, path e tempo di startup | Probe non coerente |
| Timeout, DNS o connessione rifiutata | Testare la dipendenza dalla stessa rete del pod | Dipendenza esterna indisponibile |
| `MountVolume`, `permission denied`, filesystem read-only | Verificare PVC, mount e security context | Volume o permessi |
| Nessun log e sandbox/runtime error | Eseguire i controlli sul nodo | Kubelet o runtime CRI |

### Ramo A — Memoria e `OOMKilled`

```yaml
classification: SAFE
```

```bash
kubectl top pod -n <NAMESPACE> <POD> --containers
kubectl describe node <NODE>
```

`kubectl top` è utilizzabile soltanto se Metrics Server o un'API metriche compatibile
è disponibile. La misura corrente non dimostra da sola il picco che ha causato
l'`OOMKilled`.

Confrontare le evidenze con request, limit, metriche storiche e log applicativi. Non
aumentare automaticamente il limite: distinguere un dimensionamento insufficiente da
un consumo anomalo o memory leak.

### Ramo B — Configurazione, `ConfigMap` e `Secret`

```yaml
classification: SAFE
```

```bash
kubectl get configmap -n <NAMESPACE>
kubectl get secret -n <NAMESPACE>
kubectl describe configmap -n <NAMESPACE> <CONFIGMAP_NAME>
kubectl describe secret -n <NAMESPACE> <SECRET_NAME>
```

Verificare nomi, chiavi attese e riferimenti nel workload. Non inserire i valori dei
secret nelle evidenze.

### Ramo C — Probe

```yaml
classification: SAFE
```

Confrontare `startupProbe`, `livenessProbe` e `readinessProbe` con:

- porta e protocollo realmente esposti;
- path o comando eseguito;
- tempo necessario all'avvio;
- `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds` e `failureThreshold`;
- dipendenze richieste dall'endpoint.

La readiness probe non causa il riavvio del container; liveness e startup probe
possono causarlo.

### Ramo D — Dipendenze esterne

Utilizzare un pod già autorizzato o un ambiente diagnostico approvato per verificare
DNS, porta e risposta applicativa. Non installare strumenti nel container applicativo
e non usare immagini non approvate.

Se il container resta attivo abbastanza a lungo:

```yaml
classification: SAFE
```

```bash
kubectl exec -n <NAMESPACE> <POD> -c <CONTAINER> -- <COMANDO_DIAGNOSTICO_APPROVATO>
```

Se il container termina troppo rapidamente, valutare il ramo seguente.

### Ramo E — `kubectl debug` ed ephemeral container

```yaml
classification: CHANGE
execution_target: pod
execution_method: manual
repeatable: false
repeatability_warning: ogni esecuzione aggiunge un ephemeral container non rimovibile dal pod
purpose: diagnosticare rete, filesystem o processi senza modificare l'immagine applicativa
```

Prerequisiti:

- funzionalità supportata dalla versione Kubernetes rilevata;
- policy di sicurezza compatibili;
- immagine diagnostica approvata;
- Change Request aperta.

```bash
kubectl debug -n <NAMESPACE> <POD> -it \
  --image=<APPROVED_DEBUG_IMAGE> \
  --target=<CONTAINER>
```

Rollback: l'ephemeral container non può essere rimosso dal pod esistente. Terminata la
diagnosi, ricreare il pod soltanto dopo aver valutato impatto e controller.

### Ramo F — Nodo, kubelet e runtime CRI

Eseguire sul worker `<NODE>`:

```yaml
classification: SAFE
execution_target: worker_node
execution_method: manual
repeatable: true
purpose: correlare il problema con kubelet e runtime
```

```bash
systemctl status kubelet
journalctl -u kubelet --since "30 minutes ago"
crictl ps -a
crictl pods
crictl logs <CONTAINER_ID>
crictl inspect <CONTAINER_ID>
```

Limitare l'analisi al timestamp, pod e container interessati. Se `crictl` non raggiunge
il runtime, verificare la sua configurazione e lo stato del runtime senza riavviare
servizi in questa fase.

## Azioni di ripristino

Applicare una sola azione coerente con la causa individuata. Prima di procedere
registrare manifest corrente, immagine, revisione, numero di repliche disponibili e
stato delle dipendenze.

La correzione preferita è dichiarativa tramite repository, pipeline o Helm. Le
modifiche dirette con `kubectl edit` o `kubectl patch` sono ammesse soltanto in
emergenza e devono essere riportate successivamente nella fonte dichiarativa.

### 6. Correggere manifest, configurazione, probe o risorse

```yaml
classification: CHANGE
execution_target: repository_pipeline_or_helm
execution_method: manual_or_automated
repeatable: false
previous_state: salvare commit, release e manifest applicato
backup_required: true
backup_procedure: conservare la revisione dichiarativa precedente
rollback_procedure: ridistribuire la revisione precedente
rollback_trigger: aumento dell'impatto, nuovi errori o mancato recupero
recovery_verification: eseguire la sezione Verifica finale
```

Correggere esclusivamente il parametro collegato alle evidenze e distribuire tramite
il processo dichiarativo previsto.

Esempi di correzione:

- comando o argomenti del container;
- riferimento a `ConfigMap` o `Secret`;
- probe;
- request o limit;
- volume, mount o security context;
- immagine o configurazione applicativa.

### 7. Riavviare in modo controllato un workload

```yaml
classification: CHANGE
execution_target: deployment_statefulset_or_daemonset
execution_method: manual
repeatable: false
previous_state: registrare pod, repliche e revisione
rollback_procedure: non_applicabile_al_solo_riavvio; ripristinare la configurazione se modificata
rollback_trigger: nuovi pod non Ready o impatto crescente
recovery_verification: controllare rollout, pod, eventi e log
```

```bash
kubectl rollout restart <CONTROLLER_KIND>/<CONTROLLER_NAME> -n <NAMESPACE>
kubectl rollout status <CONTROLLER_KIND>/<CONTROLLER_NAME> -n <NAMESPACE>
```

Utilizzare soltanto con `Deployment`, `StatefulSet` o `DaemonSet`. Un riavvio senza
correzione non risolve una causa persistente.

### 8. Eliminare il singolo pod

```yaml
classification: DISRUPTIVE
execution_target: pod
execution_method: manual
repeatable: false
previous_state: registrare manifest, controller, repliche sane e volumi
backup_required: false
rollback_procedure: non è possibile ripristinare lo stesso oggetto; il controller deve ricrearlo
rollback_trigger: non_applicabile_dopo_la_cancellazione
recovery_verification: verificare creazione e stato del pod sostitutivo
```

```bash
kubectl delete pod -n <NAMESPACE> <POD>
```

Non eseguire se:

- il controller non è stato identificato;
- il pod non è gestito da un controller;
- non è stato valutato l'impatto di una replica in meno;
- sono presenti dati locali non ricostruibili;
- il workload stateful richiede una procedura dedicata.

### 9. Eseguire il rollback del workload

```yaml
classification: DISRUPTIVE
execution_target: deployment_daemonset_or_statefulset
execution_method: manual_or_automated
repeatable: false
previous_state: registrare revisione corrente e revisione target
backup_required: true
backup_procedure: conservare manifest e riferimenti delle due revisioni
rollback_procedure: ridistribuire la revisione iniziale se il rollback peggiora il servizio
rollback_trigger: nuovi errori, incompatibilità o impatto crescente
recovery_verification: eseguire la sezione Verifica finale
```

Prima del rollback:

```bash
kubectl rollout history <CONTROLLER_KIND>/<CONTROLLER_NAME> -n <NAMESPACE>
```

Quando la revisione target è stata verificata:

```bash
kubectl rollout undo <CONTROLLER_KIND>/<CONTROLLER_NAME> \
  -n <NAMESPACE> \
  --to-revision=<REVISION>
kubectl rollout status <CONTROLLER_KIND>/<CONTROLLER_NAME> -n <NAMESPACE>
```

Verificare il supporto del controller e preferire il rollback tramite repository,
pipeline o Helm quando quella è la fonte dichiarativa.

### 10. Intervenire su kubelet o runtime CRI

```yaml
classification: DISRUPTIVE
execution_target: worker_node
execution_method: manual
repeatable: false
previous_state: registrare pod presenti, stato nodo, kubelet e runtime
backup_required: false
rollback_procedure: ripristinare il servizio e verificare la registrazione del nodo
rollback_trigger: nodo NotReady, perdita di workload o peggioramento dell'impatto
recovery_verification: nodo Ready, runtime raggiungibile e workload ristabiliti
```

Il comando varia in base al runtime installato e deve essere determinato sul nodo
prima dell'esecuzione. Non riavviare kubelet o runtime sulla base del solo
`CrashLoopBackOff`: servono evidenze di un problema del nodo o del runtime.

Valutare preventivamente:

- cordon e drain secondo una procedura dedicata;
- PodDisruptionBudget;
- workload locali o stateful;
- capacità residua del cluster;
- ordine di riavvio tra runtime e kubelet.

### Controller `Job` e `CronJob`

- Non usare `kubectl rollout restart` o `rollout undo`.
- Correggere il template del `Job` o del `CronJob` nella fonte dichiarativa.
- Verificare `backoffLimit`, `restartPolicy`, concorrenza e storico delle esecuzioni.
- Non cancellare o ricreare un `Job` senza valutare idempotenza, duplicazione
  dell'elaborazione e integrità dei dati.

## Verifica finale

```yaml
expected_final_state:
  - container Running
  - pod Ready quando previsto dal workload
  - restartCount stabile durante il periodo di osservazione
  - controller con repliche disponibili attese
  - servizio applicativo verificato
```

```bash
kubectl get pod -n <NAMESPACE> <POD> -w
kubectl describe pod -n <NAMESPACE> <POD>
kubectl logs -n <NAMESPACE> <POD> -c <CONTAINER> \
  --timestamps --tail=200
kubectl get events -n <NAMESPACE> \
  --field-selector involvedObject.name=<POD> \
  --sort-by=.lastTimestamp
```

Per `Deployment`, `StatefulSet` o `DaemonSet`:

```bash
kubectl rollout status <CONTROLLER_KIND>/<CONTROLLER_NAME> -n <NAMESPACE>
```

Completare anche una verifica funzionale del servizio. Il solo stato `Running` non
dimostra che l'applicazione sia correttamente operativa.

## Monitoraggio successivo

```yaml
post_action_monitoring:
  required: da_valutare
  reason: dipende dalla causa, dall'impatto e dalla modifica applicata
  observation_period: da_definire
  monitored_metrics:
    - restart_count
    - memoria e CPU quando disponibili
    - repliche Ready e disponibili
  monitored_logs:
    - log applicativi
    - eventi Kubernetes
    - log kubelet o runtime se coinvolti
  success_criteria:
    - nessun nuovo riavvio nel periodo concordato
    - assenza dell'errore originario
    - verifica funzionale riuscita
  failure_thresholds:
    - nuovo CrashLoopBackOff
    - restartCount in aumento
    - riduzione delle repliche disponibili
    - peggioramento dell'impatto
  responsible_role: infrastructure_sysadmin
  final_status: da_compilare
```

## Condizioni di interruzione ed escalation

Interrompere la procedura quando:

- cluster, ambiente, namespace o workload non sono identificati con certezza;
- gli output non corrispondono ai casi documentati;
- aumenta l'impatto o compare rischio di perdita dati;
- il rollback fallisce;
- il nodo diventa `NotReady`;
- sono necessarie modifiche senza Change Request;
- non è disponibile una revisione di rollback verificata.

```yaml
maximum_troubleshooting_time: da_definire_secondo_incident
escalation_targets:
  - application_team per errori applicativi o configurazione funzionale
  - kubernetes_platform_team per API server, scheduling o policy
  - network_team per connettività o DNS
  - storage_team per volumi persistenti
  - security_team per policy o rischio di esposizione
required_evidence:
  - timestamp e timezone
  - contesto, namespace, pod, container e nodo sanificati
  - versioni Kubernetes e runtime
  - stato iniziale e finale
  - describe, eventi e log correnti/precedenti
  - controller e revisione
  - comandi eseguiti
  - riferimenti a incident e Change Request
```

## Root cause analysis

```yaml
status: in_analysis
confirmed_root_cause: da_compilare
contributing_factors:
  - da_compilare
trigger_event: da_compilare
why_detection_failed_or_was_delayed: da_compilare
corrective_actions:
  - da_compilare
preventive_actions:
  - da_compilare
monitoring_improvements:
  - da_compilare
related_problem_record: da_compilare
```

La scomparsa di `CrashLoopBackOff` non costituisce da sola una root cause confermata.

## Validazione

```yaml
environment: non_eseguita
validation_date: non_eseguita
component_versions:
  - da_verificare
tested_steps:
  - nessuno
untested_steps:
  - intera_procedura
result: draft_non_validata
evidence:
  - nessuna
validated_by: da_definire
```

Questo documento deve rimanere `draft` finché la procedura non viene collaudata e le
evidenze di validazione non vengono registrate.

## Workflow

```yaml
required: true
reason:
  - diramazioni diagnostiche multiple
  - componenti Kubernetes, nodo, kubelet e runtime CRI
  - passaggi CHANGE e DISRUPTIVE
type: troubleshooting
figma_url: da_generare
exported_file: assets/workflow.svg
```

Il workflow deve mantenere la stessa numerazione dei passaggi e mostrare diagnosi,
azioni correttive, rollback ed escalation. Il Markdown resta la fonte operativa.

## Riferimenti ufficiali

- [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
- [Debugging Kubernetes nodes with crictl](https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/)
- [Debug running pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
- [Configure liveness, readiness and startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [kubectl rollout undo](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_undo/)

## Standard aziendali e documenti correlati

```yaml
company_standards:
  - da_definire
related_runbooks:
  - da_definire
incidents:
  - da_compilare
change_requests:
  - da_compilare
```
