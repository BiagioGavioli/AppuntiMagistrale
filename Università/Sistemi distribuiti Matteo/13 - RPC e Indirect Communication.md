## Remote Procedure Call (RPC)

### Obiettivi e Principi Fondamentali

I modelli di comunicazione a basso livello basati su socket impongono al programmatore un carico di lavoro elevato, legato alla costruzione dei messaggi, alla gestione dell'eterogeneità dei dati e all'apertura dei canali di rete.

L'architettura RPC nasce con l'obiettivo di mascherare questi dettagli di basso livello:

- **Scopo**: Far apparire l'invocazione di un servizio remoto come se fosse una chiamata a procedura locale. I parametri viaggiano in un messaggio di richiesta e il risultato torna tramite un messaggio di risposta.
- **Origini**: L'idea e la prima implementazione completa si devono a Birrell e Nelson (Xerox PARC, 1984), che introdussero i concetti di _stub_ e _binding_.
- **Generazione degli Stub**: Gli _stub_ lato client e server non vengono scritti manualmente, ma sono generati da un compilatore a partire dalla descrizione delle interfacce definite tramite un **Interface Definition Language (IDL)**.

### Flusso Operativo di una Chiamata RPC

La sequenza delle operazioni durante l'esecuzione di una chiamata RPC si articola in 6 fasi principali:

1. **Invocazione Locale**: Il processo client esegue una chiamata a procedura locale (es. `k = add(i,j)`), indirizzata allo _stub_ del client.
2. **Impacchettamento (Marshaling)**: Lo _stub_ del client costruisce un messaggio contenente l'identificativo della procedura e i parametri (es. `proc: "add"`, `int: val(i)`, `int: val(j)`).
3. **Invio in Rete**: Il sistema operativo del client invia il messaggio attraverso la rete.
4. **Ricezione**: Il sistema operativo del server consegna il messaggio allo _stub_ del server.
5. **Disimpacchettamento (Unmarshaling)**: Lo _stub_ del server estrae i dati e i parametri dal messaggio.
6. **Esecuzione Locale**: Lo _stub_ del server effettua la chiamata locale alla funzione reale (es. `add`) presente nel processo server, avviando poi il percorso inverso per la restituzione del risultato.

- Gli stub **non si scrivono a mano**: li genera un compilatore a partire dall'interfaccia descritta in un **IDL** (_Interface Definition Language_).
- Gli stub realizzano la **trasparenza** e rientrano fra gli elementi che gestiscono l'**eterogeneità dei dati**.

### Differenze Semantiche tra RPC e Chiamata Locale

Sotto il profilo concettuale e operativo, l'invocazione remota differisce nettamente da quella locale per diversi aspetti:

- **Spazio di Indirizzamento**: Client e server sono processi distinti, privi di memoria condivisa. I parametri possono essere passati esclusivamente _per valore_.
- **Ciclo di Vita e Concorrenza**: I processi hanno cicli di vita separati, possono eseguire su architetture eterogenee e operano in concorrenza (il server può gestire più client contemporaneamente).
- **Latenza**: Una chiamata locale richiede pochi nanosecondi, mentre una chiamata remota richiede da centinaia di microsecondi a diversi millisecondi (un fattore da $10^3$ a $10^6$ volte superiore).
- **Guasti Parziali**: La presenza della rete introduce possibili guasti nei nodi o nei canali di trasmissione, sollevando problematiche di coerenza dello stato e di gestione dei processi "orfani".

#### Si può nascondere la rete? Waldo et al. (1994)

L'argomentazione fondamentale degli autori sostiene che mascherare queste differenze non le elimina, ma le rende invisibili nelle fasi iniziali per poi renderle ingestibili al crescere della scala del sistema. La criticità principale è il **guasto parziale**: mentre in locale una chiamata o termina correttamente o interrompe l'intero programma, in un sistema distribuito la mancata risposta lascia il client nell'incertezza circa l'avvenuta esecuzione da parte del server.

I middleware **RPC moderni** (come **gRPC**) **evitano di nascondere completamente la rete**, rendendola visibile nell'interfaccia di programmazione attraverso l'impostazione di **scadenze (deadline)** per ogni chiamata e la gestione diretta di codici d'errore di rete specifici (es. `UNAVAILABLE`, `DEADLINE_EXCEEDED`).

### Elementi Costitutivi e Sincronizzazione

Tutti i middleware RPC si basano su alcuni pilastri architetturali:

- Modello **Client/Server** con accoppiamento stretto (richiede la presenza simultanea delle parti e la conoscenza diretta del riferimento del server da parte del client).
- **IDL** per definire il contratto d'interfaccia.
- **Binding** statico o dinamico (es. il servizio `rpcbind` in ONC RPC gestisce l'associazione dinamica delle porte sul server).
- **Semantica di guasto** esplicita: _at-least-once_ o _at-most-once_.

#### Forme di Sincronizzazione RPC

|Forma|Cosa attende il Client|Modello applicativo ideale|
|---|---|---|
|**Sincrona**|La risposta dal server|Operazioni il cui risultato è necessario immediatamente.|
|**Sincrona con la consegna**|La confermata consegna del messaggio al server|Operazioni prive di valore di ritorno, ma che necessitano di conferma di ricezione.|
|**Sincrona differita**|La consegna della richiesta (risultato tramite callback o polling)|Operazioni a lunga esecuzione o chiamate multiple eseguite in parallelo.|
|**Asincrona**|Nulla (invio a fondo perduto)|Invio di notifiche dove non si richiede conferma dell'arrivo.|

---
## Middleware a Comunicazione Indiretta

### Concetto di Indirezione

I middleware a comunicazione indiretta introducono un intermediario (gruppo, canale/topic, coda) tra il mittente e il destinatario. 

I middleware indiretti garantiscono due fondamentali forme di disaccoppiamento:

1. **Disaccoppiamento nello spazio**: Le parti non devono conoscersi reciprocamente; l'instradamento è gestito dall'intermediario.
2. **Disaccoppiamento nel tempo**: Le parti possono essere attive in momenti distinti; ciò richiede una comunicazione di tipo persistente capace di memorizzare i messaggi.

#### Indirezione come strumento (e come costo)

Ogni livello aggiuntivo di indirezione porta flessibilità e costa latenza e un componente in più che può guastarsi.


### Categorie di Comunicazione Indiretta

#### Group Communication

Consentono l'invio di un messaggio a un intero gruppo di processi senza che il mittente debba conoscerne le singole identità.

- **Gestione dei gruppi**: Servizi per la creazione/rimozione dei gruppi, l'adesione/uscita (_join/leave_) dei processi e la notifica dei cambiamenti di composizione.
- **Gestione dei guasti**: Monitoraggio costante dei membri per rilevare _crash_ o irraggiungibilità.
- **Garanzie di consegna ed ordine (Ordered Multicast)**:
    - **Affidabilità**: Il messaggio deve raggiungere tutti i membri del gruppo.
    - **Ordinamento**: Può essere FIFO (_source ordering_), Causale o Totale. L'ordinamento totale è equivalente al raggiungimento del **consenso** distribuito (meccanismo su cui si basano sistemi di coordinamento).

#### Publish/Subscribe

Sistemi basati su una relazione 1:N tra due ruoli:

- **Publisher**: Pubblicano eventi nell'infrastruttura.
- **Subscriber**: Esprimono interesse tramite _subscription_. Il middleware valuta gli eventi rispetto alle sottoscrizioni e invia le notifiche (_event notification_).

I modelli di sottoscrizione si dividono in:

- **Topic-based (per argomento)**: Canali con nomi definiti (es. `meteo/ferrara`).
- **Content-based (per contenuto)**: Condizioni esplicite sugli attributi dell'evento (es. _"pioggia a Ferrara con > 20mm"_). Offre maggiore espressività a fronte di un costo computazionale di valutazione superiore.

#### Message Oriented Middleware (MOM)

I MOM nascono tradizionalmente attorno allo schema di messaggistica **Point-to-Point (1:1)** basato su code (_queues_), pur supportando frequentemente anche modelli 1:N.

- **Modello Produttore/Consumatore**: Il produttore inserisce un messaggio in una coda; il consumatore lo preleva.
- **Modalità di Receive**:
    1. _Bloccante_
    2. _Non bloccante (Poll)_
    3. _Guidata dagli eventi (Notify)_
- **Gestione delle Code e Consegna**: Le code sono solitamente gestite in modalità FIFO, ma possono supportare priorità o filtri basati sui metadati del messaggio.
- **Semantica di Consegna**: La garanzia tipica è _at least once_. Un messaggio può essere consegnato due volte (ad esempio se il consumatore si guasta dopo l'elaborazione ma prima dell'invio della conferma). Di conseguenza, i consumatori devono essere **idempotenti** o implementare la deduplicazione.
- **Funzionalità Avanzate**:
    - _Transazioni_: Permettono di rendere atomica la ricezione di un messaggio e il contestuale aggiornamento di un database.
    - _Trasformazione dei Messaggi_: Gestione dell'eterogeneità dei formati mediante integrazione applicativa (EAI) e l'ausilio di _Schema Registry_ (con formati come JSON Schema, Protocol Buffers).
    - _Sicurezza_: Cifratura TLS dei canali, autenticazione dei client e autorizzazioni sulle singole code.

### Focus di Confronto: Code di Messaggi vs. Log Distribuito (Apache Kafka)

A differenza dei MOM tradizionali in cui il messaggio viene eliminato una volta consumato, **Apache Kafka** opera come un **log distribuito** di eventi.

- **Persistenza dell'Evento**: Gli eventi vengono accodati in fondo a un registro persistente e vi rimangono per un tempo configurabile, indipendentemente dall'avvenuta lettura.
- **Gestione dell'Offset**: Ogni consumatore mantiene in modo indipendente il proprio identificatore di lettura (_offset_). Ciò consente a più consumatori di rileggere lo stesso flusso in modo autonomo o di ricominciare l'elaborazione dall'inizio della storia degli eventi.
- **Partizionamento e Ordinamento**: Un _topic_ Kafka è suddiviso in **partizioni** replicate su più nodi. L'ordine dei messaggi è garantito esclusivamente **all'interno della singola partizione**, non sull'intero topic.
- **Consumer Group**: I consumatori appartenenti a un medesimo _consumer group_ si dividono le partizioni del topic in modo che ogni messaggio vada a un solo membro del gruppo. Tale meccanismo implementa un **bilanciamento del carico**, non una comunicazione di gruppo.
- **Caso d'uso**: Architetture di _event streaming_, in cui nuovi servizi possono ricostruire il proprio stato elaborando lo storico degli eventi senza impattare sui produttori.

### IBM MQ

**IBM MQ** rappresenta uno dei middleware di messaggistica enterprise commerciali di riferimento. La sua architettura si fonda sui **Queue Manager**, entità trasversali che gestiscono le code e comunicano tra loro.

![[Pasted image 20261111155644.png|334]]
#### Interazione e Persistenza

Un'applicazione interagisce con un Queue Manager mediante:

- Librerie client MQ nativi tramite API **MQI** o standard **JMS**.
- Client con protocollo **MQTT**.
- Interfacce **REST** erogate via HTTP.

> **Garanzia di Persistenza**: IBM MQ assicura la persistenza dei messaggi **esclusivamente all'interno della rete dei Queue Manager**, mentre la comunicazione diretta tra l'applicazione client e il Queue Manager primario non gode della medesima garanzia nativa.

#### Modelli, Sicurezza e Trasformazione

- **Semantiche di Consegna**: Supporta _at-least-once_, _at-most-once_ ed _exactly-once_.
- **Modelli di Comunicazione**: Supporta sia la messaggistica _Point-to-Point (1:1)_ sia il paradigma _Publish/Subscribe (1:n)_.
- **Sicurezza Integrata**:
    - Autenticazione e autorizzazioni granulari sulle operazioni di coda (deposito/prelievo).
    - Riservatezza di canale tramite protocollo TLS.
    - Protezione del messaggio a riposo nelle code tramite il modulo **Advanced Message Security**.
- **Eterogeneità**: Fornisce motori di conversione nativi per gestire le differenze tra linguaggi, sistemi operativi e set di caratteri (_charset_).

#### Topologie Architetturali

IBM MQ supporta due configurazioni principali di rete tra Queue Manager:

1. **Topologia Hub and Spoke**: Utilizzata tipicamente in strutture organizzative a filiali (es. filiali territoriali collegate a una sede centrale). Ogni filiale dispone di un proprio Queue Manager locale collegato tramite canali definiti manualmente (_manually-defined channels_) all'Hub centrale.
2. **Topologia Cluster (MQ Cluster)**: Più Queue Manager erogano simultaneamente la medesima coda; l'infrastruttura cluster si occupa di distribuire automaticamente i messaggi tra i nodi, ottimizzando le prestazioni e la disponibilità.