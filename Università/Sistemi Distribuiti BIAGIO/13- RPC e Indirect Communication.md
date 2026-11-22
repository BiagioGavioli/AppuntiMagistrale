I modelli di comunicazione a scambio esplicito di messaggi (come le socket BSD) operano a un **livello di astrazione molto basso**. Caricano l'intero onere sul programmatore: definire i protocolli a livello applicativo, costruire manualmente i pacchetti, superare le differenze di rappresentazione dei dati (endianness) e gestire i canali di connessione. Per superare queste complessità emergono due grandi famiglie architetturali di middleware:

1. **Remote Procedure Call (RPC):** Far sembrare un'invocazione di rete una comune chiamata a funzione locale.
2. **Indirect Communication (Comunicazione Indiretta):** Disaccoppiare le entità comunicanti nello spazio e nel tempo mediante intermediari.

---

### **1. Remote Procedure Call (RPC): Principi Fondamentali**

Tutti i linguaggi di programmazione imperativi e orientati agli oggetti possiedono il concetto nativo di **chiamata a procedura o funzione**. L'obiettivo cardine di RPC è **uniformare la programmazione distribuita a quella locale**, mascherando i dettagli di basso livello della rete.

> [!important] L'Origine Storica: Birrell e Nelson (1984)
>  L'idea formale e la prima implementazione completa si devono a **Andrew Birrell e Bruce Nelson** (Xerox PARC, 1984). Introdussero i concetti fondamentali di **stub** e di **binding** dinamico su cui si fondano tutti i middleware RPC moderni.

#### **I Passi di una Chiamata RPC**

In una chiamata RPC, i parametri dell'invocazione viaggiano impacchettati in un messaggio di **richiesta** e il valore di ritorno in un messaggio di **risposta**:

![[architettura_rpc_client_server_passi.jpg]]

1. **Passo 1 (Chiamata locale):** Il processo client invoca localmente la procedura (es. `k = add(i, j)`) credendo di chiamare una funzione ordinaria.
2. **Passo 2 (Marshalling):** Il **Client Stub** intercetta la chiamata, raccoglie i parametri, converte i formati dati e li impacchetta in un messaggio binario auto-descrittivo.
3. **Passo 3 (Trasmissione):** Il sistema operativo del client trasmette il pacchetto attraverso la rete verso l'host remoto.
4. **Passo 4 (Ricezione):** Il sistema operativo del server riceve il pacchetto e lo consegna al **Server Stub** (o _Skeleton_) in ascolto.
5. **Passo 5 (Unmarshalling):** Il Server Stub estrae i parametri dal messaggio, riconvertendoli nelle strutture dati native della macchina server.
6. **Passo 6 (Esecuzione reale):** Lo stub del server effettua una vera chiamata locale alla funzione `add()` implementata dal processo server, raccoglie il valore calcolato e ripercorre l'intera trafila a ritroso per restituire il risultato `k` al client.

> [!tip] IDL (Interface Definition Language)
>  Gli stub del client e del server **non si scrivono a mano**: vengono generati automaticamente da un compilatore apposito a partire da un file di testo che descrive l'interfaccia, scritto in un **Interface Definition Language (IDL)**.

![[rpc_passi_chiamata_architettura.jpg]]

---

### **2. Le Differenze Invalicabili tra Chiamata Locale e Remota**

Nonostante l'astrazione, una chiamata remota **non potrà mai essere identica a una chiamata locale**. 
Esistono profonde differenze semantiche:

| Dimensione Critica              | Chiamata a Procedura Locale                                                                                         | Chiamata RPC Remota                                                                                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Spazio di Memoria**           | I parametri possono essere passati **per riferimento (puntatori)** condividendo la memoria comune dello stack/heap. | **Spazi di indirizzamento disgiunti**: i puntatori non hanno senso; il passaggio deve avvenire **per valore (copia fisica dei dati)**.                   |
| **Latenza di Esecuzione**       | Ordine dei **nanosecondi** (accesso diretto a registri e cache CPU).                                                | Ordine da **centinaia di microsecondi a millisecondi**: da **1.000 a 1.000.000 di volte più lenta** a causa della rete.                                  |
| **Concorrenza e Ciclo di Vita** | Chiamante e procedura appartengono allo stesso processo; condividono la medesima sorte.                             | I processi hanno vita separata su macchine eterogenee; il server esegue in **piena concorrenza** servendo più client simultaneamente.                    |
| **Tipologia di Guasto**         | **Tutto o niente:** o la procedura calcola il risultato, oppure l'intero processo crasha.                           | **Guasto parziale:** la rete può perdere la richiesta o la risposta; il server può morire a metà calcolo creando **processi orfani** e stati incoerenti. |

#### **Il Dibattito Storico: «A Note on Distributed Computing» (1994)**

Nel 1994 Waldo, Wyant, Wollrath e Kendall (Sun Microsystems Laboratories) pubblicarono un articolo celebre contestando alla radice l'illusione di RPC:

> *«Gli oggetti che interagiscono in un sistema distribuito devono essere trattati in modi intrinsecamente differenti rispetto a quelli che condividono un unico spazio di memoria.»*

Nascondere la rete non la elimina: **la rende invisibile finché il sistema è piccolo e ingestibile appena cresce**. Per questo i moderni framework RPC (come **gRPC**) hanno smesso di nascondere la rete: richiedono di specificare una **scadenza temporale esplicita (** **deadline** **)** per ogni chiamata e restituiscono codici di errore nativi di rete come `UNAVAILABLE` o `DEADLINE_EXCEEDED`.

---

### **3. Sincronizzazione in RPC: Le Quattro Forme**

A seconda di **cosa attende il client**, i modelli di sincronizzazione RPC si classificano in quattro varianti operative:

![[rpc_modelli_sincronizzazione_confronto.jpg]]

| Forma di Sincronizzazione       | Che Cosa Attende il Client                                                       | Comportamento Operativo                                                                                                                                     | Scenario Ideale                                                                                           |
| ------------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **1. RPC Sincrona**             | **La risposta finale del server**.                                               | È la sincronizzazione più estesa. Il thread chiamante rimane **completamente bloccato** per l'intera durata del transito e dell'elaborazione remota.        | Operazioni in cui il risultato serve immediatamente per proseguire. Poco efficiente se la latenza è alta. |
| **2. Sincrona con la Consegna** | **La conferma di ricezione (ACK)** da parte del server.                          | Il client si sblocca non appena il server ha accettato il messaggio, senza attendere che la procedura termini il calcolo.                                   | Operazioni senza valore di ritorno che richiedono garanzia di presa in carico.                            |
| **3. Sincrona Differita**       | **La presa in carico immediata**, ricevendo un token (**Future** o **Promise**). | Il thread del client prosegue subito; il risultato finale verrà raccolto in un secondo momento tramite **polling**, **callback** o costrutti `async/await`. | Operazioni a lunga durata computazionale o per lanciare molte chiamate parallele.                         |
| **4. RPC Asincrona (One-Way)**  | **Nulla** (nemmeno la consegna).                                                 | Il client effettua una trasmissione _"fire-and-forget"_; non vi è alcun blocco né conferma di recapito.                                                     | Notifiche ad alta frequenza, telemetria e log dove la perdita occasionale è tollerabile.                  |

![[rpc_forme_di_sincronizzazione.jpg]]

---

### **4. Panorama dei Middleware RPC: Dal Passato al Presente**

L'evoluzione dei middleware RPC riflette il passaggio dai grandi sistemi monolitici ai microservizi nel cloud:

| Middleware            | Origine e Specifiche                         | Formato Dati e Trasporto                                    | Ambiti di Utilizzo Oggi                                                                                                                     |
| --------------------- | -------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **ONC RPC (Sun RPC)** | Sun Microsystems, anni '80 (RFC 5531).       | Codifica binaria **XDR** su protocolli UDP o TCP.           | Base storica del file system distribuito **NFS** e di NIS.                                                                                  |
| **DCE RPC / MS-RPC**  | Open Software Foundation (1990) / Microsoft. | Codifica binaria **NDR** su TCP/UDP.                        | Cuore del networking Windows: **Active Directory**, DCOM, SMB.                                                                              |
| **Java RMI**          | Sun Microsystems (1997).                     | Serializzazione nativa di oggetti Java su stream TCP.       | Comunicazione tra JVM eterogenee (orientata a oggetti).                                                                                     |
| **CORBA**             | Object Management Group - OMG (1991).        | Protocollo binario **IIOP** su TCP; neutrale tramite IDL.   | Sistemi critici legacy, apparati bancari e telecomunicazioni.                                                                               |
| **gRPC**              | Google (2015, open source).                  | **Protocol Buffers (Protobuf)** su canale **HTTP/2**.       | **Standard dominante nel Cloud, Kubernetes, Microservizi e backend moderni**.                                                               |
| **JSON-RPC 2.0**      | Specifiche aperte (2010).                    | Payload testuale **JSON** su qualsiasi canale di trasporto. | Protocollo **LSP** (Language Server Protocol) negli editor di codice, integrazioni Web3 e assistenti AI (**MCP - Model Context Protocol**). |

---

### **5. Comunicazione Indiretta (Indirect Communication)**

Mentre RPC richiede uno **stretto accoppiamento** (client e server devono essere attivi contemporaneamente e conoscersi reciprocamente tramite un'interfaccia pattuita), la **comunicazione indiretta** interpone un componente terzo:

![[disaccoppiamento_spaziale_temporale_comunicazione_indiretta.jpg]]

- **Disaccoppiamento Spaziale:** Il mittente deposita il messaggio verso un gruppo, un topic o una coda; non conosce quanti o quali destinatari lo riceveranno. Richiede un livello intermedio che **instrada**.
- **Disaccoppiamento Temporale:** Il mittente può spedire un dato e terminare la propria esecuzione; il destinatario può accendersi ore dopo e prelevarlo intatto. Richiede un livello intermedio che **memorizza in modo persistente**.

> [!quote] Il Teorema Fondamentale dell'Informatica sull'Indirezione Celebre massima attribuita a **David Wheeler** e diffusa da Butler Lampson: *«Tutti i problemi dell'informatica possono essere risolti con un ulteriore livello di indirezione... eccetto il problema di avere troppi livelli di indirezione.»* A cui fa da corollario sul piano dell'efficienza: *«Non c'è problema di prestazioni che non possa essere risolto eliminando un livello di indirezione.»* Ogni livello apporta flessibilità architetturale ma **costa latenza, risorse di memoria e un componente in più soggetto a guasti**.

---

### **6. Le Famiglie di Comunicazione Indiretta**

#### **A. Group Communication (Multicast di Gruppo)**

Permette di recapitare un messaggio a un **gruppo di processi** identificato da un unico indirizzo o nome logico, senza che il mittente conosca la composizione del gruppo:

- **Gestione dei Gruppi:** Servizi per creare/distruggere gruppi, gestire il _join_ e il _leave_ dinamico dei membri e notificarne le variazioni.
- **Gestione dei Guasti:** Rilevamento continuo del crash o dell'irraggiungibilità dei membri.
- **Ordinamento dei Messaggi (** **Ordered Multicast** **):** FIFO (ordine sorgente), causale, o **Total Order Multicast (Ordinamento Totale)**. L'ordinamento totale è formalmente equivalente al problema del **consenso distribuito**, alla base di sistemi come **ZooKeeper** ed **etcd**.
- _Piattaforme di riferimento:_ JGroups, Spread Toolkit, Isis.

#### **B. Sistemi Publish / Subscribe**

Modello intrinsecamente **1 a N** basato su due ruoli distinti:

- **Publisher:** Generano e pubblicano eventi senza indirizzarli a nodi specifici.
- **Subscriber:** Registrano manifestazioni di interesse (**sottoscrizioni**).
- Il middleware valuta gli eventi in arrivo e li recapita a tutti i sottoscrittori compatibili.

La sottoscrizione si distingue in:

1. **Per Argomento (** **Topic-based** **):** Il messaggio viene inviato a un canale nominato gerarchicamente (es. `meteo/ferrara`). È lo schema adottato da **MQTT** (il protocollo principe dell'IoT) e Google Cloud Pub/Sub.
2. **Per Contenuto (** **Content-based** **):** La sottoscrizione esprime un predicato booleano sui dati dell'evento (es. `temperatura &gt; 30 AND citta == 'Ferrara'`). Estremamente espressivo ma computazionalmente più oneroso da valutare per il broker.

---

### **7. Message-Oriented Middleware (MOM) e Code di Messaggi**

I **Message-Oriented Middleware (MOM)** nascono storicamente secondo uno schema punto-a-punto (**1 a 1**), basato sul **modello Produttore/Consumatore** mediato da una **Coda (Queue)**:

![[architettura_mom_code_messaggi_broker.jpg]]

- **Disaccoppiamento e Persistenza:** Le code poggiano su dischi o database; se il consumatore è spento, i messaggi restano memorizzati.
- **Tre modalità di prelievo (Receive):**
    1. _Bloccante:_ Il consumatore si sospende in attesa che un messaggio sia disponibile nella coda.
    2. _Non bloccante (Poll):_ Interroga la coda e riceve subito il dato oppure un codice di coda vuota.
    3. _Guidata da eventi (Notify):_ Il broker invoca un callback asincrono verso il consumatore non appena deposita un nuovo messaggio.
- **Semantica di Consegna e Idempotenza:** I MOM garantiscono tipicamente la consegna **at-least-once**. Se un consumatore crasha dopo aver elaborato un messaggio ma prima di aver inviato la conferma di rimozione (_ACK_), il messaggio verrà riproposto da un altro worker. Il codice del consumatore deve perciò essere **idempotente** o implementare una tabella di deduplicazione.

---

### **8. Cambio di Paradigma: Code Tradizionali vs Log Distribuito (Apache Kafka)**

Negli ultimi anni, l'elaborazione dati su larga scala ha contrapposto il modello tradizionale delle code al modello a **log distribuito di eventi**:

| Dimensione Architetturale     | Code di Messaggi Tradizionali (RabbitMQ, IBM MQ)                                                                 | Log Distribuito di Eventi (Apache Kafka)                                                                                                                                |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ciclo di Vita del Dato**    | **Distruttivo:** Non appena un consumatore preleva e conferma il messaggio, **esso viene eliminato dalla coda**. | **Persistente e Immutabile:** Gli eventi vengono appesi in un log immutabile e **vi rimangono per giorni o mesi**, anche dopo essere stati letti.                       |
| **Stato di Lettura**          | Mantenuto centralmente dal **Broker**.                                                                           | Mantenuto in modo indipendente dal **Consumatore tramite un indice di lettura (** **Offset** **)**.                                                                     |
| **Rilettura Storica**         | **Impossibile:** ciò che è consumato scompare per sempre.                                                        | **Nativa:** Più consumatori leggono a velocità diverse; un servizio nuovo può **riavvolgere l'offset a zero** e ricostruire il proprio stato dalla storia degli eventi. |
| **Scalabilità e Ordinamento** | La coda può diventare un collo di bottiglia per accessi concorrenti.                                             | I topic sono suddivisi in **Partizioni** parallele replicate; **l'ordinamento temporale è garantito rigorosamente solo all'interno della singola partizione**.          |
| **Ripartizione del Carico**   | Più worker estraggono messaggi dalla stessa coda concorrentemente.                                               | **Consumer Groups:** Le partizioni del topic vengono assegnate in modo esclusivo ai membri del gruppo, realizzando un bilanciamento ad altissimo throughput.            |

![[confronto_coda_mom_vs_log_kafka.jpg]]

---

### **9. Caso di Studio Industriale: IBM MQ**

Introdotto nel 1993, **IBM MQ** rappresenta il punto di riferimento storico per le transazioni mission-critical in ambito bancario e finanziario:

- **Architettura a Queue Manager:** Ciascuna applicazione si interfaccia localmente con un demone **Queue Manager**, demandando ad esso l'instradamento affidabile e la persistenza dei messaggi verso i Queue Manager delle altre macchine.
- **Integrazione Eterogenea:** Le applicazioni dialogano con il Queue Manager tramite librerie native (MQI), standard aperti (**JMS**, Jakarta Messaging), protocolli IoT (**MQTT**) o interfacce web **REST su HTTP**.
- **Topologie Distribuite:**
    - _Hub-and-Spoke:_ Un Queue Manager locale in ciascuna filiale (_branch_), interconnesso a stella verso il Queue Manager centrale della sede istituzionale.
    - _MQ Cluster:_ Più Queue Manager offrono la medesima coda virtuale, ripartendo i messaggi in ingresso per garantire scalabilità e tolleranza ai guasti.


> [!info] Integrazioni di Dettaglio - Dispensa 13

#### A. Binding e Semantiche di Guasto in RPC (Lucido 251) - **Binding Dinamico (`rpcbind`):**
 
  Il client non ha la porta cablata nel codice: interroga il demone `rpcbind` (o `portmapper`) sull'host server per scoprire su quale porta effimera sia registrato il servizio cercato. - **Semantiche dichiarate in caso di guasto:** - `at-least-once`: In caso di mancato ACK, il client ritrasmette la richiesta finché non ottiene risposta. Sicuro solo per operazioni *idempotenti*. - `at-most-once`: Il server riconosce i messaggi duplicati e non riesegue la procedura due volte (essenziale per operazioni con effetti collaterali non idempotenti). 
  
#### B. La Quarta Categoria:
Spazi di Tuple e DSM (Lucido 257) - Accanto a Group Communication, Pub/Sub e MOM, le slide includono i **Sistemi a memoria condivisa distribuita e spazi di tuple** (modello *Linda* / *JavaSpaces*), dove le entità comunicano scambiandosi tuple associative in uno spazio globale condiviso. 
  
#### C. Proprietà Avanzate dei MOM e IBM MQ (Lucidi 263, 265, 267) - **Politiche di Coda:**
Supporto a **code con priorità** e selezione selettiva tramite **filtri su metadati/attributi**. - **Supporto Transazionale e Schema Registry:** I MOM coordinano commit transazionali tra consumo di messaggi e aggiornamento database; usano *Schema Registry* (Avro, Protobuf, JSON Schema) per trasformare i formati dati al volo. - **IBM MQ - Dettagli Architetturali:** - Garantisce la persistenza e il commit solo **tra Queue Manager**, non tra applicazione locale e Queue Manager. - Supporta la semantica di consegna **`exactly-once`**. - **Advanced Message Security:** Cifra e firma i messaggi mantenendoli protetti anche mentre riposano memorizzati nelle code su disco.