
## Fondamenti delle Architetture Distribuite

#### Entità Computazionali e Paradigmi di Comunicazione

Le entità software e i meccanismi di comunicazione variano in base al livello di astrazione adottato:

- **Tassonomia delle Entità**:
    - _Prospettiva Sistemistica (**Basso livello**)_: 
	    - Processi 
	    - Thread.
    - _Prospettiva Orientata ai Problemi (**Alto livello**)_: 
	    - Oggetti distribuiti (interfaccia basata su metodi)
	    - Componenti (unità modulari con dipendenze ed interazioni completamente specificate) 
	    - Web Services (applicazioni distribuite basate su standard W3C).
- **Paradigmi di Comunicazione**:
    - _Interprocess Communication (IPC)_: Meccanismi a basso livello come le socket (message passing).
    - _Remote Invocation_: Invocazione diretta via RPC (Remote Procedure Call) o RMI (Remote Method Invocation), basata su modello request-reply.
    - _Indirect Communication_: Comunicazione disaccoppiata tramite comunicazione di gruppo (multicast), sistemi di Publish-Subscribe, code di messaggi (Message Queues), Spazi di Tuple (Tuple Spaces) o Memoria Condivisa Distribuita (DSM).

#### Distinzione tra Architettura Software e Architettura di Sistema

La progettazione di un sistema distribuito non impone una scelta esclusiva tra architettura software e di sistema, bensì la combinazione coerente di entrambe:

|Dimensione|Quesiti Fondamentali|Modelli Principali|Criteri di Scelta (Driver)|
|---|---|---|---|
|**Architettura Software**|• Quali sono le entità computazionali?  <br>• Come comunicano tra loro?|A livelli, A oggetti/SOA, Basata sui dati (REST), Loosely coupled (Pub-Sub)|Ingegneria del software: integrazione, manutenzione, evoluzione.|
|**Architettura di Sistema**|• Che ruoli rivestono le entità?  <br>• Come vengono mappate sui nodi fisici (_placement_)?|Client/Server (Thin/Fat, 2/3-tier), Peer-to-Peer (P2P)|Requisiti operativi: prestazioni, affidabilità, scalabilità, sicurezza.|

## Modelli di Architettura Software

### Architettura a livelli

![[Pasted image 20261007145601.png|200]]

I componenti sono organizzati in una gerarchia rigida in cui ogni livello (layer) offre servizi a quello superiore e utilizza esclusivamente i servizi forniti dal livello sottostante. Il flusso di richiesta/risposta procede rigidamente top-down e bottom-up.

- **Application Layering (3 livelli tipo)**:
    1. _User Interface / Presentazione_: Gestione dell'interazione con l'utente o sistemi esterni.
    2. _Processing / Logica Applicativa_: Esecuzione dei calcoli e della logica di business.
    3. _Data Level_: Gestione e accesso al database storage.
- _Limite principale_: Forte accoppiamento e dipendenza diretta tra i livelli vicini, che complica l'evoluzione di sistemi complessi.

### Architetture a Oggetti e Service-Oriented (SOA)

Nelle architetture a oggetti distribuiti, la computazione è svolta da oggetti che proteggono il proprio stato (incapsulamento e _information hiding_) rendendolo accessibile solo tramite metodi.

- **Trasparenza di Distribuzione**: La posizione fisica dell'oggetto è nascosta. La chiamata remota avviene mediante componenti di supporto: il **Proxy** sul client (che espone la stessa interfaccia dell'oggetto) e lo **Skeleton** sul server, che impacchettano (_marshalling_) e trasmettono la chiamata sulla rete tramite meccanismi RPC-like.
- **Evoluzione**: Questo modello ha gettato le basi per le _Service-Oriented Architectures (SOA)_ (SOAP, WSDL, UDDI) e per i moderni microservizi.

![[Pasted image 20261007151010.png|400]]

### Architetture Basate sui Dati (REST)

Per ovviare alla complessità di integrazione delle SOA, l'architettura REST concepisce il sistema distribuito come una collezione di risorse individuali accessibili e gestibili sul Web tramite uno schema unico.

- **Caratteristiche chiave**:
    1. _Naming Unico_: Le risorse sono identificate univocamente (es. URI).
    2. _Interfaccia Uniforme_: Operazioni standard derivate dal protocollo HTTP: `PUT` (creazione), `GET` (lettura stato), `POST` (modifica/trasferimento nuovo stato), `DELETE` (rimozione).
    3. _Messaggi Auto-descrittivi_: Ogni messaggio contiene tutte le informazioni necessarie alla sua elaborazione.
    4. _Esecuzione Stateless_: Ogni richiesta è autonoma e indipendente dal contesto passato o futuro.
- _Esempio reale_: **Amazon S3 (Simple Storage Service)**, in cui gli oggetti (file con metadati fino a 2KB) sono contenuti in _bucket_ (directory) ed esposti tramite interfacce RESTful accessibili via URL (`http://s3.amazonaws.com/BucketName/ObjectName`).

### Architetture Disaccoppiate (Publish-Subscribe)

Nei sistemi dinamici a elevata scala, dove i processi entrano ed escono frequentemente, si adottano modelli di coordinamento basati sul disaccoppiamento:

- **Disaccoppiamento Spaziale (Referenziale)**: Mittente e destinatario comunicano senza conoscere i rispettivi indirizzi di rete.
- **Disaccoppiamento Temporale**: Mittente e destinatario non devono necessariamente essere attivi ed esistenti nello stesso istante temporale.

I principali modelli disaccoppiati sono:

1. **Mailbox**: I messaggi sono depositati in una casella di posta intermedia. È presente accoppiamento spaziale (bisogna conoscere l'indirizzo della mailbox), ma c'è disaccoppiamento temporale. Sostrato con supporto di persistenza obbligatorio.
2. **Event Bus (Publish-Subscribe)**: I processi pubblicano eventi su un bus comune. Il middleware recapita le notifiche solo ai processi che hanno preventivamente registrato una sottoscrizione (_subscribe_). Presenta disaccoppiamento spaziale; solitamente richiede accoppiamento temporale (il subscriber deve essere attivo al momento dell'evento).
3. **Shared Data Space**: Repository dati comune, persistente e condiviso. I processi utilizzano primitive per inserire, leggere o estrarre messaggi. Garantisce disaccoppiamento sia spaziale che temporale.


## Modelli di Architetture di Sistema

### Il Paradigma Client Server

Modello di interazione asimmetrico (molti-a-uno) prevalente su Internet. Risolve il problema del _rendez-vous_ assegnando al Server il ruolo di processo sempre attivo in attesa di richieste.

#### Scelte di Progettazione C/S:

- **Connessione**: _Connection-oriented_ vs _Connection-less_.
- **Gestione dello Stato**:
    - _Stateful_: Il server mantiene la memoria dell'interazione. Garantisce messaggi più compatti e risposte più rapide, ma offre una minore tolleranza ai guasti.
    - _Stateless_: Nessun dato di sessione memorizzato tra le chiamate. Alta affidabilità, tolleranza alla perdita di messaggi e uso di operazioni idempotenti (es. file server NFS di SUN).
- **Distribuzione della Logica (Thin vs Fat Client)**:
    - _Thin Client_: La macchina client esegue unicamente la User Interface; la logica applicativa e il database risiedono interamente sul server.
    - _Fat Client_: La logica applicativa viene spostata parzialmente o totalmente sul client. Tipico delle **Rich Internet Applications (RIA)** del Web 2.0 per ridurre la latenza percepita dall'utente e diminuire il carico sul server.

#### Architetture Multi-Tier e Partizionamento

I tre livelli logici (Presentazione, Applicazione, Database) possono essere allocati fisicamente su topologie trasversali:

- **Architettura 2-Tier**: Distribuzione diretta tra Client (interfaccia) e Server (applicativo e dati).
- **Architettura 3-Tier**: Separazione su tre nodi distinti (Client di presentazione $\rightarrow$ Application Server $\rightarrow$ Database Server). Rappresenta una _distribuzione verticale_.

```
[Distribuzione Verticale]
Componenti diversi su macchine diverse (es. GUI -> App Server -> Database)
Vantaggi: Separazione delle responsabilità, hardware dedicato.
Svantaggio: Se cade un nodo, la relativa funzione si interrompe.

[Distribuzione Orizzontale]
Lo stesso componente replicato/partizionato su più macchine tramite Bilanciatore.
Vantaggi: Elevata scalabilità del carico e tolleranza ai guasti (se un nodo cade, gli altri proseguono).
```

Nelle architetture web reali, i livelli dell'architettura a tier vengono combinati replicando orizzontalmente ciascun livello verticale.

#### Pattern Specializzati per il Web

- **Model-View-Controller (MVC)**:
    - _Model_: Custodisce lo stato dell'applicazione, le logiche di business e gestisce i dati. Notifica le variazioni alla View.
    - _View_: Renderizza l'interfaccia utente e interpreta il Model.
    - _Controller_: Intercetta gli input dell'utente, invoca le modifiche sul Model e seleziona la View appropriata.

### Mobilità del Codice e Agenti Mobili

I modelli di mobilità determinano lo spostamento del codice (know-how), dei dati (risorse) o dell'unità di esecuzione (_Execution Unit_ - EU) sulla rete, guidati da requisiti di efficienza e flessibilità.

- **Remote Evaluation (REV)**: Il client possiede il codice ma richiede l'esecuzione sul server che possiede i dati. _Motivazione_: Trasferire pochi kilobyte di codice costa molto meno che spostare Terabyte di dati (es. _Stored Procedures_ nei DBMS, Apprendimento Federato).
- **Code on Demand (COD)**: Il client possiede i dati e scarica il codice dal server per eseguirlo in locale. _Motivazione_: Impiegato quando i client sono eterogenei e sconosciuti o il codice cambia rapidamente (es. JavaScript, WebAssembly in browser). Richiede ambienti di isolamento sicuro (_sandbox_).
- **Agenti Mobili**: Entità autonome capaci di migrare durante il runtime portando con sé codice, dati e stato di esecuzione corrente tra ambienti di ospitalità diversi. Offrono programmabilità _location-aware_ e _context-aware_.

#### Schema Comparativo della Mobilità del Codice

|Paradigma|Posizione Iniziale (Before)|Posizione Finale (After)|Esecutore Finale|Esempi Tipici|
|---|---|---|---|---|
|**Client-Server**|Client: A  <br>Server: Know-how, Risorse, B|Client: A  <br>Server: Know-how, Risorse, B|Server (B)|Query SQL standard, Richiesta HTTP Web|
|**Remote Evaluation (REV)**|Client: Know-how, A  <br>Server: Risorse, B|Client: A  <br>Server: Know-how, Risorse, B|Server (B)|Stored Procedures DBMS, Federated Learning (es. Gboard)|
|**Code on Demand (COD)**|Client: Risorse, A  <br>Server: Know-how, B|Client: Risorse, Know-how, A  <br>Server: B|Client (A)|JavaScript nel browser, WebAssembly (Figma, Google Earth)|
|**Mobile Agent**|Client: Know-how, A  <br>Server: Risorse|Server: Know-how, Risorse, A|Server (A migrato)|Workflow dinamici, ricerca distribuita autonoma|

---

## Il Modello Peer-to-Peer (P2P) ed Evoluzione

Il modello Peer-to-Peer supera la centralizzazione e l'asimmetria del Client/Server: tutti i nodi (_peer_) condividono le medesime responsabilità e svolgono contemporaneamente il ruolo di client e server. Il suo obiettivo primario è l'alta disponibilità ottenuta mediante un'elevata replicazione delle risorse.

### Generazioni Storiche del P2P

|Generazione|Sistemi di Riferimento|Innovazioni Tecniche|Eredità Attuale|
|---|---|---|---|
|**1ª Gen (1999)**|Napster|Condivisione fra pari gestita da un server/directory centrale.|Nessuna (disattivato per vie legali a causa della centralizzazione).|
|**2ª Gen (2000-2003)**|Gnutella, KaZaA, BitTorrent|Ricerca decentralizzata; elevata scalabilità e tolleranza ai guasti; download a pezzi.|BitTorrent rimane attivo e ampiamente utilizzato.|
|**3ª Gen (2001-2006)**|Chord, Pastry, Tapestry, JXTA|Introduzione di **Overlay Strutturati** e **DHT**; ambizione di un middleware generale.|La DHT è migrata nei data center e nelle blockchain; JXTA è stato abbandonato.|
|**4ª Gen (dal 2009)**|Bitcoin, Blockchain, IPFS, WebRTC|P2P applicato a domini specifici (valuta, storage immutabile, comunicazioni media direct-browser).|Rappresenta lo standard P2P moderno integrato nei sistemi.|

_Nota sul Calcolo Volontario_: Avviato da **SETI@home** (concluso nel 2020), il modello prosegue oggi tramite la piattaforma **BOINC** e **Folding@home**, quest'ultimo capace di superare l'Exaflop di potenza di calcolo durante le ricerche sul COVID-19.


### Localizzazione dei Contenuti

Nei sistemi P2P, l'operazione di trasferimento file è una connessione diretta tra peer; la vera sfida risiede nella **localizzazione** della risorsa:

1. **Directory Centralizzata (Napster)**: I peer notificano i propri contenuti a un server centrale. I client interrogano il server centrale, ottenendo l'indirizzo del peer da cui scaricare direttamente.
	- _Limiti_: Punto unico di fallimento (_single point of failure_) e vulnerabilità legale.
2. **Directory Decentralizzata / Super-nodi (KaZaA)**: I nodi più potenti diventano _Leader di gruppo_ (Super-nodi) e gestiscono l'indice per i peer ordinari ad essi collegati, coordinandosi tra loro.
3. **Query Flooding (Gnutella)**: Assenza totale di server. La richiesta di ricerca viene inviata a tutti i nodi vicini nella rete sovrapposta (_overlay_), propagandosi a pioggia.
	- _Limiti_: Consumo elevatissimo di banda; ricerca "cieca" priva di garanzie di rilevamento.

### Overlay Strutturati e Distributed Hash Table (DHT)

Le tre soluzioni precedenti hanno un limite comune: o c’è un punto centrale, o si cerca alla cieca.
L’idea che le supera è un ribaltamento: smettere di cercare e cominciare a calcolare.

![[Pasted image 20261013130421.png|200]]


