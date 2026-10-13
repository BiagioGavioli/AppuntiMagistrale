![[Pasted image 20260922151329.png]]

### **I Sistemi Distribuiti: importanti considerazioni**

Importanti conseguenze e problemi discendono direttamente dalle
precedenti definizioni:
- **Concorrenza:** In un qualunque momento moltissime attività (gruppi di processi) possono essere in esecuzione, anche in diverse località, e tentare di accedere a risorse condivise.
    
- **Nessun tempo globale:** Non è possibile una perfetta sincronizzazione degli orologi di una moltitudine di macchine in rete.
    
>[!warning] Attenzione In assenza di limiti temporali noti sui ritardi, un nodo guasto e un nodo o una rete lenti sono indistinguibili dall'esterno.
    
- **Fallimenti indipendenti:** Ci sono molte cause di fallimento, tra cui crash di macchine e possibili problemi di rete. Una macchina isolata dalla rete potrebbe peraltro continuare la computazione.

### Importanti considerazioni

##### • Concorrenza.
  In un qualunque momento moltissime attività (gruppi di processi) possono essere in esecuzione (anche in diverse località) e tentare di accedere a risorse condivise.
##### • Nessun tempo globale.
Non è possibile una perfetta sincronizzazione degli orologi di una moltitudine di macchine in rete (Lamport).
##### • Fallimenti indipendenti.
Molte cause di fallimento, oltre a crash di macchine, possibili anche problemi di rete. Una macchina isolata dalla rete potrebbe peraltro continuare la computazione ...

### Risoluzione Problema Concorrenza

Ogni processo Pi definisce e mantiene il proprio tempo logico, un contatore locale Ci (qui C1, C2, C3), inizializzato a 0. Non esiste alcun tempo-contatore globale: 1. prima di ogni evento locale (incluso invio messaggio), Pi fa: Ci := Ci + 1 2. il messaggio inviato porta con sé il valore del contatore del mittente: t = Ci 3. alla ricezione, il destinatario Pj fa: Cj := max(Cj , t) + 1

![[Pasted image 20261002114943.png]]

Proprietà: a → b ⟹ C(a) < C(b). Non vale il contrario: C2 (c)=1 < C1 (b)=2 ma c e b sono concorrenti. Gli orologi di Lamport non garantiscono un ordine totale: per esempio gli eventi a, c, f si sono verificati tutti a un tempo 1. Se fosse necessario indicare un ordine tra i 3 eventi si può usare l’id del processo in aggiunta al contatore, per rompere la “parità”. La regola di ordinamento degli id dei processi deve essere condivisa tra tutti i processi.
### Middleware
il middleware (Distributed system layer) è quello strato che ci permette di supportare le operazioni tra il SO e l'applicazione
Nel middlware ci vanno i servizi che servono a tutte le applicazioni (come si può vedere dall'immagine, può essere condiviso tra varie applicazioni)
![[Pasted image 20260923155339.png|425]]
### Obiettivi 
Principali obiettivi di progetto di un sistema distribuito:

| Condivisione di risorse              | fisiche o logiche, supporto alla collaborazione tra utenti.                                                                                             |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Apertura (Open)                      | Un sistema aperto è composto di componenti che possono essere facilmente usati da altri o integrati in altri sistemi.                                   |
| Trasparenza                          | Facilitare il lavoro degli utenti nascondendo la complessità (astrazione).                                                                              |
| Scalabilità                          | Un sistema capace di crescere, che si adatta alla crescita                                                                                              |
| Favorire accessibilità delle risorse | Le risorse remote devono essere accessibili in modo semplice ed efficiente.                                                                             |
| Garantire sicurezza                  | Garantire sicurezza in tutte le sue forme (autenticazione, autorizzazione, integrità, privacy, disponibilità, paternità (inteso come firma digitale) ). |
| Supportare mobilità                  | La mobilità, in tutte le sue forme e accezioni, è ormai una caratteristica irrinunciabile. Mobilità di: utenti, terminali, applicazioni.                |
| Nascondere eterogeneità              | La grande varietà hardware e software non deve impedire la cooperazione e la comunicazione nel sistema.                                                 |

### Obiettivo "Openness" (Apertura)

Un sistema aperto (open) è composto da componenti che possono essere facilmente utilizzati da altri, oppure integrati in altri sistemi. Questo favorisce tre concetti chiave: **interoperabilità**, **composizione** ed **estensibilità**.

Per raggiungere questo obiettivo, si devono definire degli **standard** a cui il sistema aperto fa riferimento. Gli standard specificano la sintassi e la semantica del servizio offerto dal componente.

- **IDL (Interface Definition Language):** Viene utilizzato per la specifica dell'interfaccia del servizio. Permette di avere una specifica di interfaccia completa e **neutrale**, ovvero che non si lega a una specifica tecnologia sottostante.
    
- L'uso combinato di standard e IDL porta come risultato finale alla reale **interoperabilità** e **portabilità**.
    

### Obiettivo Trasparenza

La trasparenza fa sì che un sistema distribuito venga percepito come un **unico sistema di elaborazione**. L'obiettivo è nascondere i vari componenti separati e distribuiti a utenti e programmatori, facilitandone l'uso e la programmazione attraverso l'**astrazione**.

**Varie forme di trasparenza:**

- **Accesso:** l'accesso a risorse locali oppure remote avviene esattamente con le stesse operazioni.
    
- **Locazione:** le risorse vengono accedute senza il bisogno di sapere dove si trovino fisicamente.
    
- **Concorrenza:** molti processi vengono eseguiti senza interferenze, anche se utilizzano risorse condivise.
    
- **Replicazione:** le risorse vengono replicate senza che l'utente ne abbia conoscenza.
    
- **Guasti:** si nascondono alcuni guasti per evitare interruzioni visibili all'utente.
    
- **Mobilità:** lo spostamento di risorse o utenti avviene senza alterare la fruizione del servizio.
    
- **Performance:** è possibile potenziare il sistema per ottenere prestazioni migliori in modo trasparente.
    
- **Scalabilità:** il sistema scala all'aumentare del carico senza dover cambiare la struttura e gli algoritmi.
    

> [!question] Quale grado di trasparenza offrire? È sempre da perseguire? La trasparenza **non** è un valore sempre positivo o da ricercare in modo assoluto. Da valutare caso per caso. In alcuni casi, esporre all'applicazione o all'utente un qualche grado di distribuzione può essere preferibile.
> 
> **Casi in cui è meglio NON essere trasparenti:**
> 
> - **Servizi location aware:** come trovare amici o risorse a noi vicini.
>     
> - **Time Zone:** quando dobbiamo interagire con utenti situati in fusi orari differenti.
>     
> - **Feedback all'utente:** per far capire all'utente cosa sta succedendo e che azioni compiere (per esempio, se un server remoto non risponde per molto tempo è meglio notificarlo piuttosto che far sembrare il programma bloccato).
>

### Obiettivo Scalabilità

La scalabilità è la capacità di un sistema di adattarsi alla crescita. Può essere analizzata su diverse direzioni.

#### 1. Scalabilità Dimensionale

Si verifica quando si possono aggiungere utenti e/o risorse al sistema senza una perdita significativa di prestazioni. Molti problemi e ostacoli possono compromettere la capacità di un sistema di scalare dimensionalmente. Il nemico principale in questo caso è la **centralizzazione**, che introduce inevitabili colli di bottiglia.

|**Concetto**|**Esempio**|
|---|---|
|**Servizi centralizzati**|Un singolo server per tutti gli utenti (es. il server di una Banca).|
|**Dati centralizzati**|Un unico database per tutti (es. Elenco telefonico, DNS?).|
|**Algoritmi centralizzati**|Sistemi di routing: è utile conoscere il carico di traffico su tutti i canali di comunicazione per instradare i messaggi con la massima efficienza?|

> [!info] Perché i sistemi vengono centralizzati? I punti di centralizzazione in un sistema distribuito possono essere presenti per molte ragioni: l'evoluzione storica del software, una maggiore semplicità realizzativa, o un'efficienza migliore iniziale (se in fase di progetto non si pensava che il sistema dovesse scalare).

**I problemi degli algoritmi centralizzati:**

- Le informazioni da elaborare devono convergere nell'unico punto dove si trova l'algoritmo.
    
- La rete potrebbe essere (o diventare) sovraccarica.
    
- Nel tempo in cui l'informazione viaggia, potrebbe perdere di validità, oppure qualche nodo potrebbe guastarsi nel frattempo.
    
- Non si può assumere una sincronizzazione dei clock in un sistema distribuito (come dimostrato da Lamport).
    

_Conclusione:_ In molti casi, nei sistemi distribuiti si possono adottare solo soluzioni **decentralizzate** in cui la conoscenza è limitata ai nodi "vicini".

#### 2. Scalabilità Geografica

Si ha quando utenti e risorse si possono trovare in zone diverse e lontane del mondo, ma i diversi tempi (e ritardi) di comunicazione non causano problemi.

> [!danger] L'errore critico di progettazione (LAN vs. WAN) Un errore diffuso nella progettazione di un sistema distribuito è quello di realizzarlo e testarlo su una rete locale (LAN) e poi portarlo a operare su una rete geografica (WAN). Purtroppo gli scenari LAN e WAN sono molto diversi tra loro, specialmente se si pensa all'ordine di grandezza delle latenze:
> 
> - **Accesso in RAM:** circa 100 ns
>     
> - **SSD:** circa 100 μs
>     
> - **RTT dentro un datacenter:** meno di 1 ms
>     
> - **Ferrara–USA:** circa 90 ms (con il limite invalicabile dato dalla velocità della luce nella fibra)
>     

**Aspetti a cui porre particolare attenzione nel passaggio a WAN:**

- **Primitive di comunicazione sincrone:** Sono molto usate in ambiente LAN dove i tempi di latenza della comunicazione sono bassi, ma diventano un problema critico su scala geografica.
    
- **Affidabilità della comunicazione:** È molto alta in LAN, mentre in WAN si possono facilmente perdere messaggi o avere failure improvvise di host e router.
    
- **Schemi di comunicazione broadcast:** Sono molto convenienti in ambiente LAN (es. il protocollo ARP), ma risultano totalmente impraticabili in quello WAN. _Questo pone un grosso problema architetturale: come posso quindi fare il lookup di servizi su scala geografica?_
#### • Scalabilità Amministrativa

Si ottiene quando la gestione del sistema si mantiene facile anche se vengono coinvolte differenti e indipendenti organizzazioni. I nemici più difficili di questo tipo di scalabilità sono proprio gli aspetti amministrativi e organizzativi:

- **Ostacoli tecnologici:** un'organizzazione può decidere di legarsi a specifiche tecnologie hardware o software che possono non favorire la scalabilità amministrativa.
    
- **Ostacoli organizzativi:** le policy aziendali (ad esempio per la sicurezza) impongono spesso limiti ferrei alla scalabilità amministrativa.
    
- **Soluzioni:** per favorire questo tipo di scalabilità si adottano spesso i concetti di **dominio amministrativo** e di **relazioni di fiducia** tra enti.
    

### Come migliorare la scalabilità in fase di progetto?

Una primissima soluzione, seppur limitata, è semplicemente quella di potenziare le macchine (CPU, Storage, Network). Tuttavia, a livello di progettazione, un sistema risulta predisposto alla scalabilità se adotta alcune specifiche soluzioni architetturali o sistemistiche:

1. **Evitare punti di centralizzazione:** laddove sia possibile.
    
2. **Nascondere la latenza nella comunicazione:**
    
    - Utilizzando schemi di comunicazione **asincrona**.
        
    - Utilizzando modelli **fat-client** (per esempio spostando logica lato client con Ajax - Javascript).
        
3. **Partizionamento e distribuzione:** invece di un singolo componente centralizzato, bisogna scomporlo e dividerlo in parti da allocare poi su nodi diversi (esempi classici sono il DNS o l'architettura stessa del Web).
    
4. **Replica:** replicare un componente (o dei dati) e allocarne copie su nodi diversi. Questo porta a migliorare le prestazioni e fornisce un'ottima tolleranza ai guasti.
    
    - _Nota sulla consistenza:_ Bisogna scegliere tra il _caching_ dei dati oppure la _replica_ dei dati, affrontando in entrambi i casi i problemi legati al garantire la consistenza delle informazioni distribuite.

![[Pasted image 20260929115158.png]]

> [!bug] Tipiche assunzioni errate (Le "Fallacies" del calcolo distribuito) Nel progetto di sistemi e applicazioni distribuite bisogna assolutamente evitare gli errori più comuni. Queste assunzioni derivano spesso dal portare nel mondo distribuito le conoscenze e le abitudini sviluppate in un ambito puramente locale. Le tipiche assunzioni errate sono:
> 
> - La rete è affidabile.
>     
> - La rete è sicura.
>     
> - La rete e i sistemi sono omogenei.
>     
> - La topologia non cambia.
>     
> - La latenza è zero.
>     
> - L'ampiezza di banda è infinita.
>     
> - Il costo di trasporto è zero.
>     
> - C'è un solo amministratore.
>     
> - Il Cloud è sempre disponibile.
>     
> - Le dipendenze del sistema sono solo quelle che vedo.
>     
## Tipi di Sistemi Distribuiti

Ci sono moltissimi tipi di sistemi distribuiti, progettati per rispondere alle esigenze di scenari anche molto differenti tra di loro. I gruppi principali sono:

- **High Performance Computing (HPC):** supercomputer, cluster, grid.
    
- **Cloud Computing:** erogazione di servizi tramite Internet.
    
- **Sistemi distribuiti pervasivi:** mobile, ad-hoc, pervasive.
    
- **Sistemi informativi distribuiti:** transazionali, enterprise application integration (EAI).
    

> [!info] Una classificazione in rapida evoluzione Il panorama odierno (che spazia dalle transazioni finanziarie alle reti di sensori, fino alle AI Factory) rende qualunque classificazione parziale e di rapida obsolescenza.

### High Performance Computing (HPC)

I primi supercomputer della storia erano macchine dedicate ad altissime prestazioni e altissimi costi. Oggi, l'evoluzione delle tecnologie ICT (processori, reti) e soprattutto l'**economia di scala** nella produzione dei dispositivi, hanno reso conveniente un approccio alternativo.

I due pilastri dell'HPC moderno sono:

- **COTS (Components Off The Shelf):** l'utilizzo di componenti hardware standard presenti sul mercato e prodotti in enormi volumi.
    
- **Software Open Source:** librerie e sistemi operativi aperti che svolgono un ruolo fondamentale per gestire il supercalcolo.
    

Gli esempi tradizionali di questa evoluzione del supercalcolo sono il **Cluster Computing** e il **Grid Computing**, a cui oggi si uniscono le **AI Factory**.

> [!note] L'era Exascale e il problema energetico Oggi l'HPC ha superato la soglia _Exascale_ ($10^{18}$ operazioni in virgola mobile al secondo). Il vincolo principale nella progettazione di queste macchine è diventata l'**energia**: per l'efficienza e la dissipazione si usa sempre più spesso il raffreddamento a liquido.

#### Cluster Computing per HPC

L'architettura **Beowulf** è un famosissimo sistema di calcolo distribuito di tipo "Cluster Computing" (multi-computer). È composto da:

- Nodi di elaborazione: comuni **PC con sistema operativo Linux**.
    
- Rete di collegamento: **Ethernet** o tecnologie simili.
    
- Libreria di comunicazione per i processi: ad esempio **PVM** o **MPI**.
    

![[Pasted image 20261002120454.png]]

- **Il Nodo Master:** Un singolo nodo si interfaccia con l'utente e svolge il ruolo di "regista", occupandosi di caricare i processi sui vari nodi operativi del cluster.

### HPC - Grid Computing

Mentre i nodi di un **Cluster** sono tipicamente omogenei (stessi elaboratori, stesso sistema operativo, stessa LAN), un sistema **Grid** si spinge molto oltre.

Un sistema Grid è un sistema complesso in cui diverse risorse di calcolo sono fornite da **diverse organizzazioni** che si impegnano a promuovere la collaborazione e la ricerca, superando i confini dei differenti domini amministrativi.

- **Organizzazione Virtuale:** La collaborazione tra organizzazioni crea un'entità virtuale con un sistema di calcolo costituito dalla somma dei vari contributi distribuiti (server, storage, ecc.).
    
- **Il Ruolo del Middleware:** Un Middleware Grid deve essere in grado di gestire piattaforme di elaborazione fortemente **eterogenee**.
    

> [!info] Obiettivo Centrale del Middleware Grid Lo scopo primario del middleware Grid è fornire astrazioni di alto livello per offrire all'utente una piattaforma di elaborazione **uniforme e omogenea**, nascondendo completamente il fatto che si basi su risorse fisiche eterogenee e lontane geograficamente.

**Architettura a livelli di un Middleware Grid** Per gestire questa complessità, l'architettura del middleware è strutturata in livelli (layers):

|**Livello**|**Funzione Principale**|
|---|---|
|**Collective Layer**|Si occupa della gestione e dell'accesso a _molte_ risorse tramite vari protocolli e servizi coordinati (come il discovery, la resource allocation e lo scheduling).|
|**Resource Layer**|Si occupa del management delle singole risorse (include la gestione dell'access control).|
|**Connectivity Layer**|Fornisce i protocolli di comunicazione necessari per il supporto delle transazioni grid su più risorse (include le funzionalità di autenticazione).|
|**Fabric Layer**|Costituisce l'interfaccia di base per gestire concretamente la singola risorsa in un sito specifico (gestisce l'hardware fisico, i lock e l'accesso remoto).|
### AI Factories

I supercomputer, nati originariamente per il calcolo scientifico, sono ora diventati fondamentali per la rivoluzione dell'Intelligenza Artificiale. L'addestramento dei modelli di AI generativa richiede un'enorme potenza di calcolo, spingendo alla creazione di questi sistemi ottimizzati per l'intero ciclo di vita dello sviluppo AI.

**Elementi chiave dell'architettura:**

- Utilizzo massiccio di GPU e acceleratori.
    
- Reti di interconnessione a bassissima latenza (ad esempio, NVLink).
    
- Sistemi di archiviazione veloci per riuscire a gestire enormi dataset.
    

## Cloud Computing

Il termine "Cloud" (nuvola) deriva storicamente dalla metafora visiva con cui si indicava la rete Internet. Con **Cloud Computing** si indica la possibilità di utilizzare applicazioni e dati che non risiedono più nella macchina locale dell'utente, ma che si trovano in server (datacenter) remoti e sono acceduti attraverso la rete Internet.

![[Pasted image 20261002120933.png]]

### Tipologie di Servizio Cloud

Il termine indica un ampio spettro di servizi offerti a differenti livelli di astrazione. Storicamente (secondo la definizione del NIST), si dividono in tre categorie principali:

|**Tipologia**|**Descrizione**|**Esempi**|
|---|---|---|
|**IaaS (Infrastructure-as-a-Service)**|Un completo sistema di elaborazione hardware disponibile via Internet, tipicamente sotto forma di macchina virtuale.|Amazon EC2, Azure VM.|
|**PaaS (Platform-as-a-Service)**|Una piattaforma chiavi in mano che fornisce un ambiente di sviluppo e di supporto per l'esecuzione di applicazioni.|Google App Engine, Microsoft Azure App Service, Heroku.|
|**SaaS (Software-as-a-Service)**|Applicazioni finali complete, accessibili e utilizzabili direttamente via rete dall'utente.|Google Apps, Microsoft Office 365, Salesforce.|

> [!note] Il compromesso del controllo (Governance) N.B. Il livello di controllo da parte dell'utente diminuisce man mano che si sale da IaaS verso SaaS. Ogni gradino della piramide sposta una grossa porzione di responsabilità e gestione dell'infrastruttura dall'utente al provider del servizio. Questo spostamento di responsabilità ha ovviamente i suoi pro e i suoi contro (es. comodità contro vendor lock-in e dipendenza).

![[Pasted image 20261002121243.png]]

| Vantaggi                                |                                                                                                                                                                                                                                                                                                                             |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Costi                                   | No investimento up-front su infrastruttura hw-sw. Nessun costo per gestione infrastruttura. Si pensi caso start-up. <br>Economia di scala. La gestione di datacenter con milioni di server riduce drasticamente il costo "per server".<br>I costi di corrente elettrica ridotti anche del 70%.                              |
| Flessibilità                            | Se il business cresce, si può espandere facilmente l’infrastruttura.                                                                                                                                                                                                                                                        |
| Accesso Utenti                          | Utenti accedono da qualunque dispositivo (PC, Smartphone), mediante browser. Quindi la piattaforma Client diventa irrilevante.                                                                                                                                                                                              |
| Disponibilità                           | Grandi provider garantiscono livelli di disponibilità elevatissimi (diversi SLA a seconda delle tariffe). Un “clamoroso” crash ad Amazon per (sole) 3 ore nel 2008, Salesforce per 6 ore, Google (autenticazione) per alcuni minuti (2019). AWS nel 2025 (race condition in DNS di DynamoDB, 100 servizi down in 60 paesi). |
| Integrazione e cooperazione applicativa | I migliori middleware di cloud computing seguono standard SOA (SOAP, WSDL,…) o ReST per facilitare integrazione componenti (anche legacy).                                                                                                                                                                                  |
| Efficienza                              | Il pesante uso della virtualizzazione consente il statistical multiplexing delle risorse fisiche (server, processori, ecc.).                                                                                                                                                                                                |

| Svantaggi              |                                                                                                                                                       |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rete vincolante        | La rete è vincolante e determinante in termini di:<br>- Performance (attenzione ai tipi di applicazione)<br>- Disponibilità<br>- Costi di connessione |
| Controllo (Governance) | No gestione dell’infrastruttura può essere visto come svantaggio (per alcuni, sempre di meno).                                                        |
| Security               | Non si ha il controllo, quindi si demanda ad altri la gestione della sicurezza. Per alcuni utenti può essere visto come uno svantaggio.               |
| Privacy                | Il tema privacy è di grande interesse e in continua evoluzione (attenzione alle normative europee su “General Data Protection Regulation”).           |

### I Data Center e l'Infrastruttura

La topologia dell'infrastruttura e la qualità costruttiva dei Data Center è definita in termini di livelli (**Tier**) da **Uptime Institute**. I Tier mettono in evidenza una classificazione dell'affidabilità dell'infrastruttura fisica di un data center.

|**Tier Data Center**|**Caratteristiche Principali**|**Disponibilità**|
|---|---|---|
|**Tier I**|Un singolo sistema di alimentazione e raffreddamento con singoli componenti.|Disponibilità di servizio superiore al 99.671%.|
|**Tier II**|Ridondanza dei componenti (UPS, generatori, raffreddamento).|-|
|**Tier III**|Manutenzione senza fermarsi: qualsiasi componente dell'infrastruttura può essere sottoposto a manutenzione senza interrompere il funzionamento dell'IT.|-|
|**Tier IV**|Fault Tolerant (guasto senza fermarsi). Sistema di alimentazione e raffreddamento ridondato.|Disponibilità di servizio superiore al 99.995%.|

> [!warning] Il problema energetico (Sostenibilità) Ovviamente la gestione di queste infrastrutture enormi e ridondate crea grandi problemi a livello di consumi energetici. Per questo motivo vengono create e gestite normative apposite per i Data Center (come la _Energy Efficiency Directive_ europea, che impone limiti e la comunicazione periodica sull'efficienza).

### Da Cloud Computing verso Edge Computing

Nel mondo delle applicazioni **IIoT (Industrial Internet of Things)** si stanno adottando sempre più spesso modelli misti di computazione.

Può essere molto conveniente analizzare e lavorare i dati già in periferia (**Edge**), ovvero dove essi vengono generati, in modo da farli arrivare filtrati e semilavorati al centro (in **Cloud**), per poi essere memorizzati e ulteriormente processati. Oggi, tipicamente, si utilizzano e si integrano sia architetture Edge che Cloud Computing all'interno dello stesso sistema.

![[Pasted image 20261002123602.png]]

#### Vantaggi del Modello Edge

- **Riduzione dei tempi di attesa (Latenza):** L'elaborazione dei dati alla fonte elimina la necessità di trasmettere tutte le informazioni a un server centrale. Questo garantisce una migliore reattività nel controllo di processo.
    
- **Operatività locale:** La capacità dei dispositivi edge di archiviare ed elaborare localmente i dati garantisce continuità di servizio anche in presenza di connettività Internet limitata o assente.
    
- **Sicurezza e privacy:** È possibile evitare molti trasferimenti di dati tra dispositivi e Cloud filtrando le informazioni sensibili a livello locale, riducendo così l'esposizione dei dati durante il transito (e al limite anche sul Cloud stesso).
    
- **Soluzione economica:** Le computazioni pesanti sono eseguite localmente, riducendo drasticamente i costi di trasferimento dati in rete.
### Requisiti Progettuali Fondamentali

Nei sistemi pervasivi, le scelte di progettazione cambiano rispetto ai sistemi classici2:

- **Capacità di adattamento al contesto (Context Adaptation):** I dispositivi e le applicazioni devono saper reagire autonomamente ai cambiamenti ambientali e di rete (come la perdita della connessione).
- **Composizione ad hoc:** Facilità di configurazione per consentire l'uso dinamico di dispositivi e sensori da parte di utenti e contesti applicativi differenti.
- **Condivisione come default:** I dati rilevati da sensori e dispositivi periferici sono pensati per essere condivisi nativamente tra più componenti.
- **Trasparenza vs Context Awareness:** La trasparenza totale (nascondere la localizzazione o la distribuzione) non è sempre un obiettivo desiderabile; al contrario, il sistema deve essere consapevole del contesto (_context-aware_) per operare al meglio.

---

### Tipologie di Sistemi Pervasivi

1. Ubiquitous Computing Systems

Sistemi in cui l'utente è costantemente immerso nell'infrastruttura e interagisce in modo continuo e trasparente con l'ambiente circostante.

- **Distribuzione:** Presenza di un'ampia rete di nodi, sensori ed attuatori (anche remoti).
- **Interazione:** Modalità di interazione naturale e semplificata con i dispositivi.
- **Context Awareness:** Il sistema conosce e sfrutta il contesto per ottimizzare le interazioni. Il contesto si declina in:
    - **Location** (posizione geografica/spaziale)
    - **Identity** (identità dell'utente o del dispositivo)
    - **Time** (dimensione temporale)
    - **Activity** (azione o compito in corso)
- **Autonomia (Self-management):** I dispositivi si auto-gestiscono in modo indipendente dall'intervento umano continuo.
- **Intelligenza:** Gestione coordinata di una moltitudine di eventi e interazioni.

2. Mobile Computing Systems

Sistemi focalizzati sulla mobilità fisica dei nodi. Introducono sfide architetturali specifiche:

- **Comunicazione Wireless:** Utilizzo di canali trasmissivi senza fili, intrinsecamente soggetti a variabilità di segnale.
- **Location Changes:** I nodi si muovono ed entrano o escono continuamente dalla portata del sistema.
- **Service Discovery:** Meccanismi dinamici per consentire ai nodi mobili di individuare le risorse e i servizi erogati nel dominio in cui si trovano.
- **Routing dei messaggi:** Algoritmi capaci di garantire la consegna dei dati con una topologia di rete in continuo mutamento.

3. Sensor Networks (WSN)

Reti composte da decine di migliaia di nodi (sensori ed eventualmente attuatori) nate grazie alla miniaturizzazione dei componenti.

>[!warning] Vincoli dei Nodi (Constrained Devices) I nodi delle Sensor Network sono fortemente limitati (_constrained_) in termini di **potenza di calcolo**, **capacità di comunicazione** e **autonomia energetica** (spesso alimentati a batteria). Questo richiede middleware e protocolli progettati ad hoc per massimizzare l'efficienza.

4. Internet of Things (IoT) e Continuum Cloud–Edge

>[!quote] Prima Definizione di IoT (MIT, 1999 - Kevin Ashton) _"Se avessimo computer che sapessero tutto sulle cose — usando dati raccolti in autonomia senza il nostro aiuto — saremmo in grado di tracciare e misurare ogni cosa, riducendo sprechi e costi. Sapremmo quando le cose necessitano di riparazione o sostituzione..."_

Negli ecosistemi IoT, l'uso di **RFID** e **smart tag** permette di collegare univocamente un oggetto fisico alla sua descrizione informatica.

### Architettura a Catena (Continuum Cloud–Edge–Dispositivo)

I dati di rete mostrano che il **56% delle connessioni** avviene a corto raggio (Wi-Fi 32%, Bluetooth 24%, LPWAN/altre 22%). Più della metà dei dispositivi non parla direttamente con il Cloud, ma si collega a un hub/gateway locale, formando una vera e propria **catena di elaborazione**:

| Livello         | Ruolo Architetturale                                         | Requisito / Tempi di Risposta                           |
| --------------- | ------------------------------------------------------------ | ------------------------------------------------------- |
| **Dispositivo** | Sensori e attuatori                                          | Vincolo energetico stringente (batteria)                |
| **Gateway**     | Aggregazione e traduzione protocolli locali $\rightarrow$ IP | Interfaccia e conversione locale                        |
| **Edge**        | Filtraggio dati e decisioni in tempo reale                   | Tempi di risposta nell'ordine dei **millisecondi**      |
| **Cloud**       | Archiviazione storica e addestramento modelli                | Tempi di risposta nell'ordine delle **centinaia di ms** |

>[!tip] Principi Progettuali dell'IoT Industriale
>1. **Riduzione progressiva del dato:** Il volume dei dati viene contratto a ogni livello (es. un sensore di vibrazione campiona migliaia di dati al secondo, ma al Cloud invia soltanto un indicatore sintetico al minuto) per non saturare la banda.
>2. **Gestione dei Guasti e Sleep Mode:** Un dispositivo silenzioso non è guasto, ma è in stato di _sleep_ per conservare la batteria. La disconnessione temporanea è lo stato normale di funzionamento, non l'eccezione.

---

### Sistemi Informativi Distribuiti ed EAI

I sistemi informativi distribuiti coordinano l'accesso concorrente di più applicazioni e processi a risorse condivise, evitando interferenze reciproche.

Dal Lock alla Transazione Distribuita

- **Mutua Esclusione (Lock):** Risolve la concorrenza su un singolo oggetto locale (es. `synchronized` in Java).
- **Transazione Distribuita:** Necessaria quando un'operazione coinvolge più oggetti o nodi distinti (es. spostamento di denaro da CC1 a CC2). Garantisce l'atomicità ed evita stati intermedi non validi (come l'addebito su CC1 senza il contestuale accredito su CC2).

### Integrazione Applicativa Enterprise (EAI)

Far interagire applicazioni aziendali nate separatamente comporta la scelta del grado di **accoppiamento** (_coupling_):

| Modalità di Integrazione | Grado di Accoppiamento               | Caratteristiche e Limiti                                                                              |
| ------------------------ | ------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| **Trasferimento File**   | Debole nel tempo, rigido nel formato | Semplice, ma introduce latenza ed elevata rigidità.                                                   |
| **Database Condiviso**   | Fortissimo                           | Rischioso: lo schema del DB diventa un'interfaccia pubblica immutabile.                               |
| **RPC / RMI**            | Forte e sincrono                     | Il chiamante dipende direttamente dalla disponibilità del chiamato.                                   |
| **Messaging (MOM)**      | Debole nello spazio e nel tempo      | Disaccoppia mittente e destinatario; il flusso globale è però più complesso da tracciare e debuggare. |

### Evoluzione delle Architetture di Integrazione

1. **Punto a Punto:** Collegamento diretto tra ogni coppia di applicazioni. Con $N$ applicazioni si generano $\frac{N(N-1)}{2}$ connessioni ("architettura a spaghetti", ingestibile su larga scala).
2. **ESB (Enterprise Service Bus):** Hub centrale che traduce e instrada i messaggi tra tutte le applicazioni. Risolve l'intreccio dei cavi ma introduce un punto singolo di centralizzazione.
3. **Approccio Moderno:** **API Gateway** per le interazioni sincrone ed **Event Streaming** (es. Apache Kafka) con log persistente per la gestione asincrona degli eventi.

---

### Classificazione su Spazio Multidimensionale (Assi)

Le classificazioni rigide a categorie ("scatole chiuse") sono obsolete perché i sistemi reali (es. Industria 4.0) integrano contemporaneamente aspetti Cloud, Edge, Pervasivi e Informativi. È quindi preferibile valutare un sistema distribuito posizionandolo su **6 Assi Multidimensionali**:

1. **Scala Geografica:** Dal singolo rack / sala macchine $\rightarrow$ Data Center $\rightarrow$ Scala Globale.
2. **Amministrazione:** Da $1$ dominio aziendale $\rightarrow$ Federazione di domini $\rightarrow$ Multi-tenant $\rightarrow$ Nessuna amministrazione (P2P).
3. **Eterogeneità dei Nodi:** Da nodi identici $\rightarrow$ Nodi estremamente vari.
4. **Dinamicità (Churn):** Da un insieme statico di nodi $\rightarrow$ Entrate e uscite continue.
5. **Accoppiamento:** Da sincronizzazione fortissima ad ogni passo $\rightarrow$ Disaccoppiamento nullo.
6. **Vincoli di Risorse:** Da memoria/energia illimitate $\rightarrow$ Dispositivi a batteria con pochi kB.

>[!note] Il Requisito Dominante Collocare un sistema sugli assi permette di estrarne il **requisito dominante** (throughput, latenza, consistenza, disponibilità, autonomia energetica), che guida la scelta del middleware adeguato.

Matrice Comparativa dei Sistemi Distribuiti

| Tipologia Sistema       | Scala Geografica | Dominio Amministrativo   | Eterogeneità Nodi | Dinamicità (Churn) | Accoppiamento       | Requisito Dominante       |
| ----------------------- | ---------------- | ------------------------ | ----------------- | ------------------ | ------------------- | ------------------------- |
| **Cluster HPC**         | Sala macchine    | 1 dominio                | Minima            | Statica            | Fortissimo          | Throughput                |
| **Grid Computing**      | Globale          | Molte organizzazioni     | Alta              | Media              | Debole              | Throughput e condivisione |
| **Cloud Computing**     | Globale          | 1 provider, multi-tenant | Media             | Elastica           | Variabile           | Elasticità e costo        |
| **AI Factory**          | Data Center      | 1 dominio                | Minima            | Statica            | Fortissimo          | Throughput ed energia     |
| **Sistemi Informativi** | Aziendale        | Pochi domini             | Alta (legacy)     | Bassa              | Forte (transazioni) | Consistenza               |
| **Edge / IoT**          | Capillare        | Molti domini frammentati | Estrema           | Alta               | Debole              | Autonomia e latenza       |
| **Peer-to-Peer (P2P)**  | Globale          | Nessun dominio           | Alta              | Altissima          | Nullo               |                           |
### **Concetti Fondamentali e Middleware**

I sistemi distribuiti moderni sono composti da nodi di elaborazione fisici (server, PC, smartphone, sensori) interconnessi da reti cablate o wireless. Questa infrastruttura costituisce il livello della **piattaforma fisica** (_physical platform_).

Per gestire la complessità e l'eterogeneità dell'hardware fisicamente distribuito, si introduce il **Middleware**: una piattaforma software unica di esecuzione situata al di sopra dell'hardware e al di sotto delle applicazioni. La progettazione del middleware richiede di operare per **livelli di astrazione** e **architetture logiche**.

#### **Entità Computazionali e Connettori**

Un'architettura definisce logicamente come le **entità computazionali** interagiscono tra loro mediante **connettori** (astrazioni che mediano comunicazione, coordinamento e cooperazione).

- **Entità orientate al sistema (basso livello):** Processi e thread.
- **Entità orientate al problema (alto livello):** Oggetti distribuiti, Componenti modulari (con dipendenze esplicite) e Web Services.
- **Paradigmi di Comunicazione:** Meccanismi IPC di basso livello (Socket), Invocazione Remota (RPC, RMI) e Comunicazione Indiretta (Publish-Subscribe, Code di messaggi, Spazi di tuple).

---

### **Architettura Software vs Architettura di Sistema**

La progettazione si articola su due scelte fondamentali e **indipendenti** tra loro:

| Dimensione                  | Domanda Guida                            | Focus e Scopo                                                                                                                                             | Esempi / Stili                                          |
| --------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **Architettura Software**   | _Come è organizzato il software?_        | Definisce quali sono le entità e come interagiscono. Scelta per **integrazione, manutenzione ed evoluzione**.                                             | Layered, Object-based, ReST, Publish-Subscribe.         |
| **Architettura di Sistema** | _Dove lo collochiamo e con quali ruoli?_ | Definisce i ruoli dei processi e il loro posizionamento (_placement_) sui nodi fisici. Scelta per **prestazioni, affidabilità, scalabilità e sicurezza**. | Client/Server (2-tier, 3-tier, Thin/Fat), Peer-to-Peer. |

> [!note] Indipendenza delle Scelte Si sceglie _una_ architettura software e *un'*architettura di sistema; non si tratta di un'alternativa mutualmente esclusiva. La scelta dell'architettura di sistema comporta compensazioni (_trade-off_) in termini di latenza di rete, consumo di banda e tolleranza ai guasti.

---

### **Stili di Architettura Software**

#### **1. Architetture a Livelli (Layered Architecture)**

I componenti sono organizzati in livelli sovrapposti. Ogni livello fornisce un servizio al livello superiore e richiede servizi esclusivamente al livello immediatamente sottostante. Il flusso di controllo e dati è strettamente _top-down_ e _bottom-up_.

- **Application Layering (Pattern a 3 livelli logici):**
    1. **User Interface / Presentation Level:** Gestisce l'interazione con l'utente o con sistemi esterni.
    2. **Processing / Business Logic Level:** Esegue i calcoli e la logica applicativa.
    3. **Data Level:** Gestisce la persistenza e l'accesso al database.

#### **2. Service Oriented Architecture (SOA) e Oggetti Distribuiti**

Con l'aumentare della complessità, il vincolo rigido delle architetture a livelli crea forte dipendenza. Le architetture orientate ai servizi forniscono una struttura più lasca:

- **Architetture a Oggetti Distribuiti:** L'interazione avviene tramite chiamata a metodo remoto (simile a RPC) usando **Proxy** sul client e **Skeleton** sul server, proteggendo lo stato tramite _encapsulation_.
- **SOA e Microservizi:** Entità indipendenti che incapsulano un servizio e comunicano tramite interfacce ben definite.

#### **3. Architetture Basate sui Dati (ReST)**

Nate per superare le complessità di SOA nel Web, le architetture **Representational State Transfer (ReST)** considerano il sistema distribuito come una collezione di **risorse** gestite individualmente.

> [!tip] Principi Fondamentali di ReST
>1. **Schema di Naming Unico:** Le risorse sono identificate univocamente (es. tramite URI).
>2. **Interfaccia Uniforme:** Tutti i servizi espongono soltanto 4 operazioni base (`GET`, `PUT`, `POST`, `DELETE`).
>3. **Messaggi Self-described:** Ogni messaggio contiene tutte le informazioni necessarie per la sua interpretazione.
>4. **Esecuzione Stateless:** Ogni richiesta è del tutto indipendente dalle precedenti.

_Esempio (Amazon S3):_ Gli oggetti/file sono organizzati in _bucket_ e identificati da URI (es. `http://s3.amazonaws.com/BucketName/ObjectName`) e gestiti con la semantica HTTP/REST standard.

#### **4. Architetture Loosely Coupled (Disaccoppiate)**

Progettate per contesti in cui molti processi entrano ed escono dinamicamente dal sistema. Il disaccoppiamento si valuta su due dimensioni:

- **Disaccoppiamento Spaziale (Referenziale):** Mittente e destinatario comunicano senza conoscere l'indirizzo reciproco.
- **Disaccoppiamento Temporale:** Mittente e destinatario possono comunicare senza dover essere attivi contemporaneamente.

| Modello                 | Disaccoppiamento Spaziale                | Disaccoppiamento Temporale                   | Meccanismo di Funzionamento                                                |
| ----------------------- | ---------------------------------------- | -------------------------------------------- | -------------------------------------------------------------------------- |
| **Mailbox**             | **No** (serve l'indirizzo della mailbox) | **Sì** (richiede persistenza)                | Il messaggio attende nella mailbox che il ricevente lo prelevi.            |
| **Event Bus (Pub/Sub)** | **Sì** (orientato ad eventi)             | **Di norma No** (richiede subscriber attivo) | I publisher inviano eventi al bus; i subscriber li ricevono se attivi.     |
| **Shared Data Space**   | **Sì**                                   | **Sì** (richiede repository persistente)     | Spazio dati condiviso in cui inserire, leggere ed estrarre messaggi/tuple. |

---

### **Architetture di Sistema: Il Modello Client/Server**

Il modello **Client/Server** è un'architettura asimmetrica (molti-a-1) in cui il Server è un processo perennemente in attesa di richieste per risolvere il problema del _rendez-vous_ di sincronizzazione.

#### **Gestione dello Stato**

- **Stateful Server:** Mantiene lo stato delle interazioni in corso. Garantisce messaggi più compatti e risposte rapide, ma penalizza l'affidabilità.
- **Stateless Server:** Non memorizza lo stato tra le richieste. Garantisce alta tolleranza ai guasti grazie a operazioni **idempotenti** (es. il file system NFS di Sun).
#### **Partizionamento dei Livelli e Placement (Thin vs Fat Client)**

A seconda di dove risiede la logica applicativa si distinguono:

- **Thin Client:** La macchina client esegue unicamente l'interfaccia utente, lasciando logica ed elborazione dati al server.
- **Fat Client:** Il client si fa carico anche della logica applicativa e di parte dell'elaborazione. Le _Rich Internet Applications (RIA)_ usano il modello Fat Client per migliorare l'interattività e mascherare la latenza di rete.
![[Pasted image 20261009142312.png]]
#### **Decomposizione a Tier e Distribuzione**
L'architettura **2-tier** è la forma classica di partizionamento Client/Server in cui il sistema è distribuito su **due sole macchine fisiche**:

- **Client:** Esegue l'interfaccia utente (e facoltativamente parte della logica applicativa).
- **Server:** Esegue la gestione dei dati ed eventualmente la logica applicativa residua.

>[!info] Varianti di 2-Tier Un'architettura 2-tier può variare lungo tutto lo spettro da Thin a Fat Client a seconda di dove viene tracciata la linea di separazione:

- _2-tier Thin:_ Client (GUI) $\leftrightarrow$ Server (App + DB).
- _2-tier Fat:_ Client (GUI + App Logic) $\leftrightarrow$ Server (DB Management)
![[Pasted image 20261009143056.png]]

All'aumentare degli utenti e della complessità, il Server unico in un'architettura 2-tier diventa il collo di bottiglia del sistema. L'architettura **3-tier** decompone e distribuisce il carico di lavoro del Server su **tre macchine/nodi fisici distinti**:
1. Il **Client** invia una richiesta di operazione all'**Application Server**.
2. L'**Application Server** elabora la richiesta, sospende la risposta in attesa dei dati e richiede i dati al **Database Server**.
3. Il **Database Server** esegue la query SQL sui dati e restituisce i risultati all'App Server.
4. L'**Application Server** completa la logica di business e invia la risposta finale al Client.
![[Pasted image 20261009143119.png]]

- **Distribuzione Verticale:** Spezza il sistema posizionando **componenti/livelli diversi** su macchine distinte (es. Client $\rightarrow$ App Server $\rightarrow$ DB Server). Se un nodo cade, quella funzionalità sparisce.
- **Distribuzione Orizzontale:** Replica lo **stesso componente** su più macchine dietro un bilanciatore di carico per incrementare le prestazioni e tollerare i guasti.
![[Pasted image 20261009143235.png]]
### **Mobilità del Codice e Modelli di Programmazione**
Il movimento di codice e dati sulla rete dipende da un solo criterio: **chi possiede il know-how (codice)** e **chi possiede la risorsa (dati)**
![[Pasted image 20261009143306.png]]
- **Remote Evaluation (REV):** Si sposta il codice verso i dati perché muovere il codice (pochi KB) costa molto meno che trasferire grandi moli di dati (terabyte). _Esempi:_ Stored Procedure nei DB, Federated Learning / Gboard.
- **Code on Demand (COD):** Il client scarica ed esegue il codice locale per adattarsi a funzionalità dinamiche. _Esempi:_ JavaScript, WebAssembly.
- **Il prezzo, in entrambi i casi (COD e REV):** bisogna eseguire codice altrui. Da qui la sandbox
del browser, e i privilegi e i limiti che un DBMS impone al codice che ospita.
#### **Agenti Mobili (Mobile Agents)**
Entità computazionali autonome che operano per conto di un utente e possono decidere a runtime di migrare su un altro nodo portando con sé **codice**, **dati** e lo **stato di esecuzione (Execution Unit)** per riprendere la computazione senza ripartire dall'inizio.

![[Pasted image 20261013122547.png]]

#### **Ricapitolando**

| Paradigma                   | Posizione Iniziale Know-How (Codice) | Posizione Iniziale Risorsa (Dati) | Luogo di Esecuzione | Stato di Esecuzione Trasferito? |
| --------------------------- | ------------------------------------ | --------------------------------- | ------------------- | ------------------------------- |
| **Client/Server**           | Server (B)                           | Server (B)                        | Server (B)          | No                              |
| **Remote Evaluation (REV)** | Client (A)                           | Server (B)                        | Server (B)          | No                              |
| **Code on Demand (COD)**    | Server (B)                           | Client (A)                        | Client (A)          | No                              |
| **Mobile Agent**            | Client (A)                           | Server (B)                        | Server (B)          | **Sì (Execution Unit)**         |

---

### **Architetture di Sistema: Il Modello Peer-to-Peer (P2P)**

Il P2P supera la centralizzazione e i colli di bottiglia del modello Client/Server distribuendo ruoli e responsabilità in modo simmetrico tra nodi pari (_peer_). L'obiettivo primario è l'**alta disponibilità** ottenuta tramite l'elevata replicazione dei dati.

#### **Evoluzione Storica del P2P**

1. **1ª Generazione (1999 - Napster):** Condivisione tra pari coordinata da una directory centrale (soggetto a punto singolo di guasto e problemi legali).
2. **2ª Generazione (2000-2003 - Gnutella, BitTorrent):** Ricerca decentralizzata e suddivisione dei dati in blocchi per scaricamento/invio contemporaneo.
3. **3ª Generazione (2001-2006 - Chord, Pastry, JXTA):** Introduzione degli **overlay strutturati** e delle **DHT** per creare un middleware P2P generico.
4. **4ª Generazione (dal 2009 - Bitcoin/Blockchain, IPFS, WebRTC):** Il P2P diventa una soluzione specializzata per casi d'uso specifici integrata nel web e nei data center.

#### **Localizzazione dei Contenuti**

Ogni sistema P2P deve svolgere due funzioni base: _localizzare_ il contenuto e _trasferire_ il file (solitamente via connessione diretta tra 2 pari).

Localizzazione contenuti secondo diversi modelli architetturali, con diverso grado di distribuzione:
1. Directory centralizzata (Napster)
2. Directory decentralizzata (KaZaA)
3. Query flooding (Gnutella)

Queste soluzioni offrono diversi vantaggi/svantaggi, da vari punti di vista:
• Tolleranza ai guasti
• Prestazioni
• “Responsabilità legale”
![[Pasted image 20261009143908.png]]
### Overlay Strutturati e Distributed Hash Table (DHT)

L'idea chiave delle DHT è **smettere di cercare e iniziare a calcolare**:
- sia il contenuto (tramite hash del nome) sia i nodi hanno un ID nello **stesso spazio di indirizzamento**.
- Il contenuto con chiave $k$ è assegnato al nodo con identificatore immediatamente successivo a $k$.
- **Overlay Strutturato:** La topologia della rete virtuale è vincolata in modo che ogni nodo conosca un numero limitato di vicini a distanze prestabilite, riducendo la complessità di ricerca a $O(\log N)$ salti anziché $O(N)$ del flooding.
![[Pasted image 20261009144633.png]]

>[!warning] Limiti e Deriva Industriale della DHT: 
>La DHT supporta unicamente query per **chiave esatta** (nessuna ricerca per sottostringa o attributi). Sebbene il middleware P2P universale non si sia affermato sul mercato di massa, la tecnica della DHT e dell'_hashing consistente_ è diventata la colonna portante dell'architettura interna dei **Data Center moderni** (es. Amazon Dynamo, Apache Cassandra).

