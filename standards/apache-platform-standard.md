# Standard di piattaforma — Apache HTTP Server

## Metadati

- ID: `STD-APACHE-001`
- Stato: In revisione
- Versione: 0.5
- Ambito: installazioni Apache HTTP Server 2.4 gestite tramite pacchetti di sistema
- Sistemi operativi di riferimento: distribuzioni Linux derivate da RHEL e Ubuntu 22.04/24.04
- Owner tecnico: SME di riferimento
- Frequenza di revisione: annuale e in occasione di aggiornamenti rilevanti di Apache, sistema operativo, OpenSSL o baseline Mozilla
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

Per le installazioni standard, software, aggiornamenti e moduli devono provenire esclusivamente dai repository ufficiali Ubuntu o RHEL. I repository di terze parti non sono ammessi, salvo eccezioni formalmente autorizzate. I pacchetti della distribuzione possono avere layout, moduli compilati e valori predefiniti diversi rispetto a una compilazione da sorgente.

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

L'installazione deve includere soltanto pacchetti e dipendenze provenienti dai repository ufficiali della distribuzione.

Per gli ambienti Ubuntu gestiti, le versioni di riferimento sono:

- **Ubuntu 24.04 LTS:** versione preferita per i nuovi progetti;
- **Ubuntu 22.04 LTS:** supportata nella fase transitoria verso la versione di riferimento;
- **Ubuntu 20.04 LTS:** esclusa dal perimetro di questo standard.

### Layout standard

Devono essere utilizzati i percorsi previsti dalla distribuzione:

| Distribuzione | Configurazione | Log |
|---|---|---|
| Ubuntu | `/etc/apache2/` | `/var/log/apache2/` |
| RHEL | `/etc/httpd/` | `/var/log/httpd/` |

### Moduli

Si adotta l'installazione predefinita del pacchetto `apache2` su Ubuntu o `httpd` su RHEL. I moduli aggiuntivi devono essere abilitati esclusivamente quando strettamente necessari al servizio; non è ammessa l'abilitazione preventiva di moduli inutilizzati.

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


### Parametri MPM da dimensionare

I valori MPM non sono universali: devono essere considerati valori di progetto e validati con consumo di memoria, concorrenza attesa, capacità dei backend e test di carico.

| MPM | Parametro | Significato |
|---|---|---|
| event/worker | `ServerLimit` | Limite superiore dei processi server configurabili. |
| event/worker | `StartServers` | Processi figli avviati inizialmente. |
| event/worker | `MinSpareThreads` / `MaxSpareThreads` | Intervallo desiderato di thread inattivi pronti a servire richieste. |
| event/worker | `ThreadsPerChild` | Thread di servizio creati da ciascun processo figlio. |
| event/worker | `MaxRequestWorkers` | Numero massimo di richieste elaborate contemporaneamente. |
| event/worker | `MaxConnectionsPerChild` | Connessioni gestite da un processo prima del riciclo; `0` non impone un limite. |
| prefork | `ServerLimit` | Limite superiore dei processi figli configurabili. |
| prefork | `StartServers` | Processi figli avviati inizialmente. |
| prefork | `MinSpareServers` / `MaxSpareServers` | Intervallo desiderato di processi inattivi. |
| prefork | `MaxRequestWorkers` | Numero massimo di processi che possono servire richieste. |
| prefork | `MaxConnectionsPerChild` | Connessioni gestite da un processo prima del riciclo. |

Per l'MPM `event`, la seguente configurazione costituisce una baseline iniziale per carichi elevati:

```apache
ServerLimit 32
ThreadLimit 64
ThreadsPerChild 64
MaxRequestWorkers 2048
```

La relazione `ServerLimit × ThreadsPerChild = MaxRequestWorkers` consente fino a 2048 richieste attive simultanee. I valori devono comunque essere validati in base a CPU, RAM, tempi di risposta, capacità dei backend e test di carico.

Per l'MPM `prefork`, i valori di riferimento `ServerLimit 2000`, `StartServers 180` e `MaxRequestWorkers 2000` sono destinati esclusivamente a sistemi adeguatamente dimensionati. Non costituiscono una baseline applicabile indiscriminatamente: il limite deve essere calcolato in base alla memoria fisica disponibile e al consumo medio di ciascun processo Apache, evitando il ricorso allo swap.

Verifiche minime dopo il dimensionamento:

- assenza del messaggio `server reached MaxRequestWorkers setting`;
- utilizzo di RAM e swap entro le soglie concordate;
- scoreboard e worker non saturi;
- latenza e tasso di errore stabili;
- backend in grado di sostenere la concorrenza configurata.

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

Il diagramma rappresenta una possibile architettura a più nodi. L'impiego di VIP o load balancer deve essere valutato caso per caso in base all'architettura, ai requisiti di disponibilità e alle caratteristiche del servizio. Quando presente, il load balancer distribuisce le richieste tra nodi Apache equivalenti. I nodi applicano le configurazioni di VirtualHost, TLS, autenticazione e proxying.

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

Per i nuovi progetti si adotta il profilo Mozilla **Intermediate** come baseline. Per i servizi già esistenti, il profilo deve essere valutato caso per caso considerando client, compatibilità e integrazioni in essere; non sono previsti adeguamenti automatici. Eventuali configurazioni legacy richiedono un requisito documentato, un'analisi del rischio e una scadenza per la loro rimozione.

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
- Gestire emissione, installazione, rinnovo e sostituzione dei certificati TLS tramite l'automazione aziendale `ca-apirest`.
- Monitorare scadenza e corretta installazione dei certificati.
- Disabilitare protocolli e algoritmi non ammessi dallo standard vigente.
- Verificare la catena completa e il comportamento dei client richiesti.
- Per LDAPS e HTTPS verso i backend utilizzare esclusivamente CA aziendali o pubbliche attendibili presenti nei trust store standard del sistema operativo. La verifica dei certificati non deve essere disabilitata, salvo eccezioni temporanee formalmente autorizzate.

### Riduzione della superficie esposta

- Installare e abilitare soltanto i moduli necessari.
- Disabilitare directory listing se non richiesto.
- Limitare metodi HTTP, endpoint amministrativi e pagine di status.
- Non esporre informazioni di versione non necessarie.
- Separare VirtualHost e privilegi quando i servizi hanno requisiti differenti.
- Impostare limiti coerenti per body, timeout, header e connessioni.
- Applicare patch e aggiornamenti secondo il processo aziendale.

### Direttive di hardening applicativo

Le seguenti direttive costituiscono la baseline iniziale della POC, da verificare rispetto al servizio e allo standard di sicurezza vigente:

```apache
TraceEnable Off
ServerTokens Prod
ServerSignature Off
```

- `TraceEnable Off` disabilita il metodo TRACE e normalmente restituisce `405 Method Not Allowed`.
- `ServerTokens Prod` riduce le informazioni pubblicate nell'header `Server`.
- `ServerSignature Off` rimuove la firma di versione dalle pagine generate da Apache.

Per i nuovi progetti, la baseline iniziale della POC abilita TLS 1.2 e TLS 1.3 e disabilita i session ticket:

```apache
SSLProtocol -all +TLSv1.2 +TLSv1.3
SSLSessionTickets Off
```

Un profilo limitato al solo TLS 1.3 può essere adottato esclusivamente se tutti i client supportati sono compatibili. Cipher suite, curve, `SSLHonorCipherOrder` e session ticket devono derivare dal profilo Mozilla approvato e dalle versioni effettive di Apache e OpenSSL; non devono essere mantenuti come valori fissi senza revisione periodica.

`SSLUseStapling` richiede una valutazione completa di raggiungibilità OCSP, cache, comportamento in errore e supporto della catena certificativa. Non deve essere abilitato come singola direttiva isolata.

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


## 5. Casi d'uso di riferimento

I casi d'uso descrivono pattern riutilizzabili, non configurazioni universalmente autorizzate. OIDC, reverse proxy e bilanciamento devono essere definiti e validati caso per caso in base all'architettura e ai requisiti del servizio. Configurazioni complete, endpoint, certificati, segreti e valori applicativi devono rimanere nella documentazione del servizio.

### Autenticazione OpenID Connect

Su Debian/Ubuntu il modulo può essere installato tramite il pacchetto approvato:

```bash
apt install libapache2-mod-auth-openidc
a2enmod auth_openidc
apache2ctl configtest
```

Configurazione minima anonimizzata:

```apache
OIDCProviderMetadataURL https://<identity-provider>/.well-known/openid-configuration
OIDCRedirectURI https://<nome-servizio>/oauth2callback
OIDCClientID <client-id>
OIDCClientSecret <riferimento-al-segreto>
OIDCCryptoPassphrase <riferimento-al-segreto>
OIDCRemoteUserClaim preferred_username

<Directory "/percorso/applicazione">
    AuthType openid-connect
    Require valid-user
</Directory>
```

Per limitare l'accesso mediante claim:

```apache
Require claim groups:<gruppo-autorizzato>
```

`OIDCClientSecret` e `OIDCCryptoPassphrase` non devono essere salvati nel repository. La sintassi effettiva del claim deve essere verificata rispetto alla versione di `mod_auth_openidc` e alla struttura dei claim emessi dall'Identity Provider.

Per un debug temporaneo e autorizzato:

```apache
LogLevel auth_openidc:debug
```

Il livello di log deve essere ripristinato dopo la diagnosi e i log devono essere controllati per evitare l'esposizione di token o dati personali.

### Reverse proxy con autenticazione LDAP/LDAPS

Questo pattern è riferito a sistemi Ubuntu 22.04 o 24.04 con Apache davanti a un backend applicativo e autenticazione centralizzata. Ubuntu 24.04 è la versione preferita per i nuovi progetti.

Prerequisiti:

- certificato server e relativa chiave privata emessi o approvati dalla PKI aziendale;
- CA necessaria a verificare il server LDAPS;
- endpoint LDAPS e base DN;
- utenza tecnica dedicata con privilegi minimi;
- gruppo autorizzato;
- VIP o load balancer per l'ambiente di produzione, se previsto dall'architettura.

Pacchetti e moduli candidati su Debian/Ubuntu:

```bash
apt install apache2
a2enmod authnz_ldap proxy proxy_http ssl headers
apache2ctl configtest
```

Esempio anonimizzato:

```apache
<VirtualHost *:443>
    ServerName <nome-servizio>

    SSLEngine on
    SSLCertificateFile <certificato>
    SSLCertificateKeyFile <chiave-privata>

    <Location "/">
        AuthType Basic
        AuthName "LDAP Authentication"
        AuthBasicProvider ldap
        AuthLDAPURL "ldaps://<ldap-host>:636/<base-dn>?sAMAccountName?sub?(objectClass=*)"
        AuthLDAPBindDN "<utenza-tecnica>"
        AuthLDAPBindPassword "<riferimento-al-segreto>"
        AuthLDAPGroupAttributeIsDN on
        AuthLDAPGroupAttribute member
        Require ldap-group <dn-gruppo-autorizzato>
    </Location>

    SSLProxyEngine On
    SSLProxyCheckPeerCN On
    SSLProxyCheckPeerExpire On
    ProxyPass        / https://<backend>:<porta>/
    ProxyPassReverse / https://<backend>:<porta>/
</VirtualHost>
```

La password dell'utenza tecnica LDAP deve essere conservata nel sistema aziendale di secret management. L'integrazione per il prelievo e la distribuzione dei segreti deve essere definita e validata caso per caso e deve rispettare i permessi del file e del processo Apache. I segreti non devono mai essere inseriti in chiaro nei file versionati.

La verifica del certificato LDAPS deve rimanere attiva. `LDAPVerifyServerCert off` non è una baseline ammessa: eventuali eccezioni richiedono analisi del rischio, autorizzazione e durata limitata. La CA corretta deve essere installata nel trust store previsto dalla distribuzione o dal componente.

La porta TCP `80` deve essere disabilitata per impostazione predefinita. Può essere attivata soltanto quando necessaria al servizio e previa valutazione documentata; l'eventuale redirect HTTP verso HTTPS non è quindi automatico. Prima dell'attivazione occorre verificare almeno autenticazione valida e non valida, appartenenza al gruppo, catena LDAPS, certificato frontend, certificato backend, header inoltrati e, quando presente, comportamento del load balancer.

### Reverse proxy HTTPS

Abilitare soltanto i moduli richiesti dal flusso effettivo. Per un proxy HTTP/HTTPS tipico su Debian/Ubuntu:

```bash
a2enmod proxy proxy_http headers ssl
apache2ctl configtest
```

Moduli come `proxy_ajp`, `proxy_balancer`, `proxy_wstunnel`, `rewrite` e `deflate` devono essere abilitati solo se utilizzati.

Esempio minimo anonimizzato:

```apache
<VirtualHost *:443>
    ServerName <nome-servizio>

    SSLEngine on
    SSLCertificateFile <certificato>
    SSLCertificateKeyFile <chiave-privata>

    ProxyPreserveHost On
    RequestHeader set X-Forwarded-Proto "https"

    ProxyPass        / http://<backend>:<porta>/
    ProxyPassReverse / http://<backend>:<porta>/

    ErrorLog  ${APACHE_LOG_DIR}/<servizio>-error.log
    CustomLog ${APACHE_LOG_DIR}/<servizio>-access.log combined
</VirtualHost>
```

Prima del reload:

```bash
apache2ctl configtest
systemctl reload apache2
```

`RemoteIPHeader` e `RemoteIPTrustedProxy` vanno configurati soltanto conoscendo i proxy fidati; in caso contrario un client potrebbe falsificare l'indirizzo sorgente. WebSocket, bilanciamento, sticky session, riscrittura cookie e header di sicurezza richiedono configurazioni dedicate e test applicativi.

Le cipher suite presenti nella documentazione storica che includono `RC4` non sono ammesse come baseline moderna. Protocollo e cipher devono derivare dal profilo Mozilla approvato e dalle versioni effettive di Apache/OpenSSL.

### Bilanciamento applicativo

Esempio schematico:

```apache
ProxyPass "/app" "balancer://app-cluster" stickysession=JSESSIONID|jsessionid

<Proxy "balancer://app-cluster">
    BalancerMember "http://<backend-1>:<porta>" route=node1
    BalancerMember "http://<backend-2>:<porta>" route=node2
</Proxy>
```

Affinità, health check, timeout, retry e comportamento in caso di nodo indisponibile devono essere definiti per il singolo servizio.

## 6. Metriche e monitoraggio

Il set minimo proposto per un web server comprende:

- richieste al secondo e connessioni attive;
- codici HTTP per classe e tasso di errore;
- latenza e durata per richiesta;
- byte trasferiti per secondo e per richiesta;
- utilizzo e saturazione di processi/thread MPM;
- raggiungimento di `MaxRequestWorkers`;
- CPU, memoria, swap, filesystem e rete;
- errori TLS e scadenza dei certificati;
- disponibilità dei VirtualHost e dei backend;
- restart, graceful restart e variazioni anomale dell'uptime.

Gli strumenti aziendali di riferimento sono:

- **metriche e dashboard:** Telegraf per la raccolta e Grafana per la visualizzazione;
- **monitoraggio e alerting:** Checkmk;
- **raccolta dei log:** Filebeat;
- **elaborazione e inoltro:** Logstash di BL;
- **centralizzazione e consultazione:** Elasticsearch e Kibana centralizzati.

Metriche obbligatorie, soglie e retention devono essere definite nel contesto del servizio. Installazione, configurazione, verifica e aggiornamento sono candidati all'automazione quando ripetibilità e numero di nodi lo giustificano.

## Collegamento ai runbook

I runbook diagnostici Apache devono riferirsi a questo standard per layout, principi architetturali, sicurezza e modalità di validazione. I valori specifici di un servizio o ambiente devono rimanere nel relativo inventario o nella documentazione applicativa, non nello standard generale.

## Decisioni validate per la POC

- pacchetti provenienti dai repository ufficiali Ubuntu e RHEL;
- percorsi standard della distribuzione per configurazioni e log;
- installazione predefinita di Apache e moduli aggiuntivi solo quando strettamente necessari;
- gestione completa del ciclo di vita dei certificati TLS tramite `ca-apirest`;
- Telegraf/Grafana per le metriche, Checkmk per monitoraggio e alerting, Filebeat e Logstash di BL verso Elasticsearch/Kibana centralizzati per i log;
- OIDC, reverse proxy e bilanciamento validati caso per caso;
- integrazione con il secret management definita caso per caso, senza segreti in chiaro nei file versionati;
- CA aziendali o pubbliche attendibili nei trust store standard e verifica certificati obbligatoria;
- baseline `TraceEnable Off`, `ServerTokens Prod`, `ServerSignature Off`, con cipher suite e curve derivate dal profilo Mozilla `Intermediate` applicabile;
- owner assegnato allo SME di riferimento e revisione almeno annuale o a seguito di aggiornamenti rilevanti.

## Cronologia delle revisioni

| Data | Versione | Modifica | Proposta da | Approvata da |
|---|---|---|---|---|
| 2026-07-25 | 0.1 | Prima bozza dello standard Apache | AI, da materiale fornito dal tecnico | Da approvare |
| 2026-07-25 | 0.2 | Aggiunti parametri MPM, casi d'uso OIDC/reverse proxy e monitoraggio | AI, da documentazione tecnica allegata | Da approvare |
| 2026-07-25 | 0.3 | Aggiunti hardening applicativo e pattern LDAP/LDAPS per reverse proxy | AI, da ulteriore standard allegato | Da approvare |
| 2026-07-25 | 0.4 | Recepiti gli otto punti validati: Ubuntu, MPM, TLS, LDAP/LDAPS, secret management, porta 80 e load balancer | AI, da validazione del tecnico | Validazione tecnica POC |
| 2026-07-25 | 0.5 | Recepiti repository, layout, moduli, `ca-apirest`, monitoring, pattern applicativi, secret management, trust store, hardening e governance | AI, da validazione del tecnico | In revisione |
