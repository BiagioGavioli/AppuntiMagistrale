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

> [!note] L'era Exascale e il problema energetico
>  Oggi l'HPC ha superato la soglia _Exascale_ ($10^{18}$ operazioni in virgola mobile al secondo). Il vincolo principale nella progettazione di queste macchine è diventata l'**energia**: per l'efficienza e la dissipazione si usa sempre più spesso il raffreddamento a liquido.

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
    

> [!info] Obiettivo Centrale del Middleware Grid
>  Lo scopo primario del middleware Grid è fornire astrazioni di alto livello per offrire all'utente una piattaforma di elaborazione **uniforme e omogenea**, nascondendo completamente il fatto che si basi su risorse fisiche eterogenee e lontane geograficamente.

#### **Architettura a livelli di un Middleware Grid**

Per gestire questa complessità, l'architettura del middleware è strutturata in livelli (layers):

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

| **Tipologia**                          | **Descrizione**                                                                                                      | **Esempi**                                              |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **IaaS (Infrastructure-as-a-Service)** | Un completo sistema di elaborazione hardware disponibile via Internet, tipicamente sotto forma di macchina virtuale. | Amazon EC2, Azure VM.                                   |
| **PaaS (Platform-as-a-Service)**       | Una piattaforma chiavi in mano che fornisce un ambiente di sviluppo e di supporto per l'esecuzione di applicazioni.  | Google App Engine, Microsoft Azure App Service, Heroku. |
| **SaaS (Software-as-a-Service)**       | Applicazioni finali complete, accessibili e utilizzabili direttamente via rete dall'utente.                          | Google Apps, Microsoft Office 365, Salesforce.          |

> [!note] Il compromesso del controllo (Governance) 
> N.B. Il livello di controllo da parte dell'utente diminuisce man mano che si sale da IaaS verso SaaS. Ogni gradino della piramide sposta una grossa porzione di responsabilità e gestione dell'infrastruttura dall'utente al provider del servizio. Questo spostamento di responsabilità ha ovviamente i suoi pro e i suoi contro (es. comodità contro vendor lock-in e dipendenza).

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

| **Tier Data Center** | **Caratteristiche Principali**                                                                                                                          | **Disponibilità**                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| **Tier I**           | Un singolo sistema di alimentazione e raffreddamento con singoli componenti.                                                                            | Disponibilità di servizio superiore al 99.671%. |
| **Tier II**          | Ridondanza dei componenti (UPS, generatori, raffreddamento).                                                                                            | -                                               |
| **Tier III**         | Manutenzione senza fermarsi: qualsiasi componente dell'infrastruttura può essere sottoposto a manutenzione senza interrompere il funzionamento dell'IT. | -                                               |
| **Tier IV**          | Fault Tolerant (guasto senza fermarsi). Sistema di alimentazione e raffreddamento ridondato.                                                            | Disponibilità di servizio superiore al 99.995%. |

> [!warning] Il problema energetico (Sostenibilità)
>  Ovviamente la gestione di queste infrastrutture enormi e ridondate crea grandi problemi a livello di consumi energetici. Per questo motivo vengono create e gestite normative apposite per i Data Center (come la _Energy Efficiency Directive_ europea, che impone limiti e la comunicazione periodica sull'efficienza).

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

Nei sistemi pervasivi, le scelte di progettazione cambiano rispetto ai sistemi classici:

- **Capacità di adattamento al contesto (Context Adaptation):** I dispositivi e le applicazioni devono saper reagire autonomamente ai cambiamenti ambientali e di rete (come la perdita della connessione).
- **Composizione ad hoc:** Facilità di configurazione per consentire l'uso dinamico di dispositivi e sensori da parte di utenti e contesti applicativi differenti.
- **Condivisione come default:** I dati rilevati da sensori e dispositivi periferici sono pensati per essere condivisi nativamente tra più componenti.
- **Trasparenza vs Context Awareness:** La trasparenza totale (nascondere la localizzazione o la distribuzione) non è sempre un obiettivo desiderabile; al contrario, il sistema deve essere consapevole del contesto (_context-aware_) per operare al meglio.

---

### Tipologie di Sistemi Pervasivi

#### 1. Ubiquitous Computing Systems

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

#### 2. Mobile Computing Systems

Sistemi focalizzati sulla mobilità fisica dei nodi. Introducono sfide architetturali specifiche:

- **Comunicazione Wireless:** Utilizzo di canali trasmissivi senza fili, intrinsecamente soggetti a variabilità di segnale.
- **Location Changes:** I nodi si muovono ed entrano o escono continuamente dalla portata del sistema.
- **Service Discovery:** Meccanismi dinamici per consentire ai nodi mobili di individuare le risorse e i servizi erogati nel dominio in cui si trovano.
- **Routing dei messaggi:** Algoritmi capaci di garantire la consegna dei dati con una topologia di rete in continuo mutamento.

#### 3. Sensor Networks (WSN)

Reti composte da decine di migliaia di nodi (sensori ed eventualmente attuatori) nate grazie alla miniaturizzazione dei componenti.

>[!warning] Vincoli dei Nodi (Constrained Devices)
>I nodi delle Sensor Network sono fortemente limitati (_constrained_) in termini di **potenza di calcolo**, **capacità di comunicazione** e **autonomia energetica** (spesso alimentati a batteria). Questo richiede middleware e protocolli progettati ad hoc per massimizzare l'efficienza.

#### 4. Internet of Things (IoT) e Continuum Cloud–Edge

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

#### Dal Lock alla Transazione Distribuita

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

#### Matrice Comparativa dei Sistemi Distribuiti

| Tipologia Sistema       | Scala Geografica | Dominio Amministrativo   | Eterogeneità Nodi | Dinamicità (Churn) | Accoppiamento       | Requisito Dominante       |
| ----------------------- | ---------------- | ------------------------ | ----------------- | ------------------ | ------------------- | ------------------------- |
| **Cluster HPC**         | Sala macchine    | 1 dominio                | Minima            | Statica            | Fortissimo          | Throughput                |
| **Grid Computing**      | Globale          | Molte organizzazioni     | Alta              | Media              | Debole              | Throughput e condivisione |
| **Cloud Computing**     | Globale          | 1 provider, multi-tenant | Media             | Elastica           | Variabile           | Elasticità e costo        |
| **AI Factory**          | Data Center      | 1 dominio                | Minima            | Statica            | Fortissimo          | Throughput ed energia     |
| **Sistemi Informativi** | Aziendale        | Pochi domini             | Alta (legacy)     | Bassa              | Forte (transazioni) | Consistenza               |
| **Edge / IoT**          | Capillare        | Molti domini frammentati | Estrema           | Alta               | Debole              | Autonomia e latenza       |
| **Peer-to-Peer (P2P)**  | Globale          | Nessun dominio           | Alta              | Altissima          | Nullo               |                           |
