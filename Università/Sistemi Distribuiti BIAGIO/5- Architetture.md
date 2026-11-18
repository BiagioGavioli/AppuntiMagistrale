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

> [!note] Indipendenza delle Scelte
> Si sceglie _una_ architettura software e *un'*architettura di sistema; non si tratta di un'alternativa mutualmente esclusiva. La scelta dell'architettura di sistema comporta compensazioni (_trade-off_) in termini di latenza di rete, consumo di banda e tolleranza ai guasti.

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

- **Thin Client:** La macchina client esegue unicamente l'interfaccia utente, lasciando logica ed elaborazione dati al server.
- **Fat Client:** Il client si fa carico anche della logica applicativa e di parte dell'elaborazione. Le _Rich Internet Applications (RIA)_ usano il modello Fat Client per migliorare l'interattività e mascherare la latenza di rete.
![[Pasted image 20261009142312.png]]
#### **Decomposizione a Tier e Distribuzione**
L'architettura **2-tier** è la forma classica di partizionamento Client/Server in cui il sistema è distribuito su **due sole macchine fisiche**:

- **Client:** Esegue l'interfaccia utente (e facoltativamente parte della logica applicativa).
- **Server:** Esegue la gestione dei dati ed eventualmente la logica applicativa residua.

>[!info] Varianti di 2-Tier
> Un'architettura 2-tier può variare lungo tutto lo spettro da Thin a Fat Client a seconda di dove viene tracciata la linea di separazione:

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
