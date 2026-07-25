# Standard di piattaforma — Apache HTTP Server

## Metadati

- ID: `STD-APACHE-001`
- Stato: Bozza
- Versione: 0.1
- Ambito: installazioni Apache HTTP Server 2.4 gestite tramite pacchetti di sistema
- Sistemi operativi di riferimento: distribuzioni Linux derivate da RHEL e Debian/Ubuntu
- Owner tecnico: da definire
- Ultima revisione: 2026-07-25

## 1. Introduzione

### Concetti di base

Apache HTTP Server, comunemente chiamato Apache o `httpd`, è un server web open source sviluppato dalla Apache Software Foundation. Può pubblicare contenuti statici, terminare connessioni TLS, applicare controlli di accesso e operare come reverse proxy verso servizi applicativi.

È disponibile su diverse piattaforme, incluse Linux, Windows e macOS. Nell'ambito di questo standard si considerano principalmente installazioni Linux gestite tramite i pacchetti della distribuzione.

### Caratteristiche principali

- **Modularità:** le funzionalità sono estese attraverso moduli caricabili, per esempio TLS, autenticazione, compressione, proxying, riscrittura URL e monitoring.
- **Configurabilità:** il comportamento è definito mediante file di configurazione organizzabili per server, VirtualHost, directory e URL.
- **Stabilità e affidabilità:** l'architettura multiprocesso limita l'impatto di un singolo processo e consente riavvii graceful.
- **Portabilità:** Apache supporta sistemi operativi e modelli di esecuzione differenti.
- **Documentazione:** la documentazione ufficiale di Apache HTTP Server 2.4 è disponibile su <https://httpd.apache.org/docs/2.4/>.

### Configurazioni architetturali

Apache può operare:

- in modalità standalone su un singolo nodo;
- su più nodi dietro un load balancer;
- come origin web server;
- come reverse proxy verso application server, API o servizi containerizzati;
- come livello di terminazione TLS e controllo degli accessi.

Apache non realizza autonomamente un cluster con stato condiviso. La distribuzione del traffico e l'eventuale alta affidabilità devono essere gestite da componenti esterni, mentre configurazioni, certificati e contenuti devono essere mantenuti coerenti tra i nodi.

### Download e gestione dei pacchetti

Per le installazioni standard, software, aggiornamenti e moduli devono essere gestiti attraverso i repository approvati del sistema operativo. I pacchetti della distribuzione possono avere layout, moduli compilati e valori predefiniti diversi rispetto a una compilazione da sorgente.

### Manualistica

- Documentazione ufficiale: <https://httpd.apache.org/docs/2.4/>
- Installazione: <https://httpd.apache.org/docs/2.4/install.html>
- Multi-Processing Modules: <https://httpd.apache.org/docs/2.4/mpm.html>
- Mozilla SSL Configuration Generator: <https://ssl-config.mozilla.org/>

## Installazione

### Distribuzioni derivate da RHEL

```bash
dnf install httpd
```

Su sistemi meno recenti che utilizzano ancora YUM:

```bash
yum install httpd
```

### Debian e Ubuntu

```bash
apt install apache2
```

L'installazione deve includere soltanto pacchetti e dipendenze provenienti dai repository approvati.

### Verifiche iniziali

Versione installata:

```bash
httpd -v
```

Su Debian/Ubuntu il comando può essere:

```bash
apache2 -v
```

Validazione della configurazione:

```bash
apachectl configtest
```

Su Debian/Ubuntu è disponibile anche:

```bash
apache2ctl configtest
```

MPM attivo:

```bash
apachectl -V | grep -i 'Server MPM'
```

Moduli caricati:

```bash
apachectl -M
```

Il metodo di selezione dell'MPM e i file coinvolti dipendono dal pacchetto e dalla distribuzione. Non si deve dedurre l'MPM attivo soltanto da `/etc/sysconfig/httpd` o `/etc/default/apache2`.

### Multi-Processing Modules

Deve essere attivo un solo MPM.

- **prefork:** utilizza processi senza thread. È indicato quando sono richieste compatibilità con componenti non thread-safe o un forte isolamento tra richieste, a fronte di un maggiore consumo di memoria.
- **worker:** utilizza più processi, ciascuno con più thread. Consente di gestire molte connessioni con meno risorse rispetto a `prefork`.
- **event:** deriva da `worker` e gestisce in modo più efficiente le connessioni keep-alive, liberando i thread di lavoro quando non stanno elaborando una richiesta. È normalmente la scelta preferibile sui sistemi moderni, salvo incompatibilità documentate.

L'MPM non deve essere scelto sulla base del solo valore predefinito della distribuzione. La scelta deve considerare moduli caricati, compatibilità applicativa, profilo delle connessioni, memoria disponibile e test di carico.

## 2. Architettura interna e diagrammi

### Vista fisica di riferimento

```mermaid
flowchart LR
    C["Client"] --> LB["Load balancer"]
    LB --> A1["Apache nodo 1"]
    LB --> A2["Apache nodo 2"]
    A1 --> APP["Servizi applicativi"]
    A2 --> APP
```

Il load balancer distribuisce le richieste tra nodi Apache equivalenti. I nodi applicano le configurazioni di VirtualHost, TLS, autenticazione e proxying. I servizi a valle gestiscono la logica applicativa e l'eventuale accesso ai database.

### Flusso logico di una richiesta

```mermaid
flowchart TD
    L["Listener"] --> VH["VirtualHost"]
    VH --> SEC["TLS e accesso"]
    SEC --> MAP["Mapping URL"]
    MAP --> H["Handler o proxy"]
    H --> R["Risposta e log"]
```

1. L'MPM accetta la connessione sulle porte configurate.
2. Apache seleziona il VirtualHost in base a indirizzo, porta e nome richiesto.
3. I moduli applicano TLS, autenticazione, autorizzazione, riscritture e header.
4. L'URL viene associato a un file locale, a un handler oppure a un backend.
5. La risposta attraversa i filtri configurati e viene registrata nei log.

### Componenti fondamentali

| Componente | Ruolo |
|---|---|
| Processo padre | Avvia e coordina i processi figli, rilegge la configurazione e gestisce restart e graceful reload. |
| MPM | Accetta le connessioni e assegna le richieste a processi o thread. |
| Processi figli e thread | Elaborano le richieste secondo il modello `prefork`, `worker` o `event`. |
| VirtualHost | Separa siti e servizi per indirizzo, porta e hostname. |
| Moduli | Implementano funzionalità aggiuntive come TLS, proxy, autenticazione, compressione e status. |
| Handler e filtri | Producono o trasformano contenuti e risposte. |
| Log | Registrano accessi, errori e informazioni utili al monitoring e alla diagnosi. |

### Integrazioni

- **Load balancer:** health check, distribuzione del traffico, alta affidabilità ed eventuale TLS offloading.
- **Application server e API:** integrazione tramite moduli proxy HTTP, AJP o FastCGI, quando approvati.
- **Identity provider e directory:** autenticazione mediante moduli LDAP, Kerberos, certificati client o integrazioni esterne.
- **Database:** normalmente l'accesso avviene attraverso il livello applicativo; Apache non dovrebbe collegarsi direttamente al database salvo casi espressamente progettati.
- **Monitoring e logging:** metriche e log possono essere raccolti da agenti esterni e inviati alle piattaforme aziendali.
- **DNS e PKI:** risoluzione dei nomi, certificati, catene di trust, revoche e rinnovi devono seguire gli standard aziendali.

## 3. Scalabilità

### Scalabilità verticale

È possibile aumentare CPU, memoria e limiti del nodo e adeguare i parametri dell'MPM. Ogni variazione deve essere validata rispetto a:

- memoria massima disponibile;
- numero massimo di processi, thread e richieste concorrenti;
- limiti del sistema operativo;
- connessioni verso i backend;
- risultati di test di carico e metriche reali.

Aumentare `MaxRequestWorkers` senza stimare il consumo di memoria e la capacità dei backend può causare saturazione anziché maggiore capacità.

### Scalabilità orizzontale

È possibile aggiungere nodi Apache dietro un load balancer. Per mantenere i nodi equivalenti occorre:

- distribuire configurazioni e moduli tramite automazione;
- sincronizzare certificati e catene di trust con procedure controllate;
- evitare stato locale o gestirlo esternamente;
- utilizzare health check rappresentativi;
- definire strategie di rollout e rollback;
- centralizzare log e monitoring.

Le sessioni applicative non devono dipendere dal singolo nodo Apache. Se è necessaria affinità, deve essere una decisione esplicita e documentata.

## 4. Sicurezza

### Principio generale di hardening TLS

Per definire protocolli, cipher suite e impostazioni TLS si utilizza come riferimento il **Mozilla SSL Configuration Generator**, selezionando:

- tecnologia e versione effettivamente installate;
- profilo di compatibilità richiesto;
- versione delle librerie TLS;
- client minimi che devono essere supportati.

I profili Mozilla sono aggiornati nel tempo. La configurazione generata non deve essere copiata automaticamente in produzione: deve essere revisionata, adattata agli standard aziendali, validata con `configtest` e provata in un ambiente controllato.

Il livello deve essere scelto esplicitamente:

- **Modern:** massima sicurezza, compatibilità limitata ai client moderni;
- **Intermediate:** compromesso normalmente adatto a una platea eterogenea;
- eventuali profili legacy devono essere utilizzati soltanto con un requisito documentato, un'analisi del rischio e una scadenza per la loro rimozione.

### Autenticazione e autorizzazione

- Applicare il minimo privilegio.
- Limitare le regole di accesso al VirtualHost, `Directory` o `Location` necessari.
- Preferire autenticazione centralizzata quando prevista dagli standard aziendali.
- Per mTLS, proteggere chiavi private e trust store e definire revoca e rinnovo.
- Non inserire password, token o segreti nei file versionati.

### Crittografia e gestione delle chiavi

- Utilizzare certificati emessi da CA approvate.
- Conservare le chiavi private con proprietario e permessi restrittivi.
- Non trasferire chiavi private nei log, nei ticket o nel repository.
- Automatizzare rinnovi e monitorare scadenza e corretta installazione dei certificati.
- Disabilitare protocolli e algoritmi non ammessi dallo standard vigente.
- Verificare la catena completa e il comportamento dei client richiesti.

### Riduzione della superficie esposta

- Installare e abilitare soltanto i moduli necessari.
- Disabilitare directory listing se non richiesto.
- Limitare metodi HTTP, endpoint amministrativi e pagine di status.
- Non esporre informazioni di versione non necessarie.
- Separare VirtualHost e privilegi quando i servizi hanno requisiti differenti.
- Impostare limiti coerenti per body, timeout, header e connessioni.
- Applicare patch e aggiornamenti secondo il processo aziendale.

### Header di sicurezza

Gli header devono essere definiti in base al tipo di applicazione e testati per evitare regressioni. Possono includere HSTS, Content-Security-Policy, Referrer-Policy, Permissions-Policy, X-Content-Type-Options e protezioni sui cookie. Non devono essere applicati indiscriminatamente senza verificare redirect, sottodomini, contenuti incorporati e dipendenze applicative.

### Logging, monitoring e audit

- Separare access log ed error log quando utile alla diagnosi.
- Evitare la registrazione di credenziali, token, dati personali e body sensibili.
- Proteggere i log da accessi e modifiche non autorizzati.
- Monitorare errori TLS, tassi di risposta, latenza, saturazione MPM, restart e scadenza certificati.
- Sincronizzare l'orario dei nodi per consentire correlazioni affidabili.
- Conservare le evidenze secondo le policy aziendali.

### Processo minimo per ogni modifica

1. Verificare versione, MPM e moduli attivi.
2. Salvare la configurazione precedente o predisporre un rollback equivalente.
3. Applicare la modifica nell'ambiente di test o su un nodo controllato.
4. Eseguire `apachectl configtest`.
5. Eseguire test funzionali e TLS.
6. Effettuare un graceful reload quando possibile.
7. Controllare error log, metriche e comportamento applicativo.
8. Ripristinare la configurazione precedente se i criteri di validazione non sono soddisfatti.

## Collegamento ai runbook

I runbook diagnostici Apache devono riferirsi a questo standard per layout, principi architetturali, sicurezza e modalità di validazione. I valori specifici di un servizio o ambiente devono rimanere nel relativo inventario o nella documentazione applicativa, non nello standard generale.

## Punti da validare prima dell'approvazione

- distribuzioni e versioni effettivamente supportate;
- repository di pacchetti approvati;
- MPM standard e relative eccezioni;
- layout aziendale di configurazioni e log;
- profilo Mozilla TLS adottato;
- moduli obbligatori e vietati;
- modalità aziendale di gestione dei certificati;
- strumenti ufficiali di monitoring e centralizzazione dei log;
- owner tecnico e frequenza di revisione.

## Cronologia delle revisioni

| Data | Versione | Modifica | Proposta da | Approvata da |
|---|---|---|---|---|
| 2026-07-25 | 0.1 | Prima bozza dello standard Apache | AI, da materiale fornito dal tecnico | Da approvare |
