## Definizioni e Concetti Fondamentali del Middleware

La necessità di introdurre uno strato di middleware nasce dall'esigenza di collocare servizi di interesse generale (autenticazione distribuita, autorizzazione, commit, locking, RPC, stream, multicast) al di fuori sia delle singole applicazioni sia della rete sottostante. Inserire tali servizi nelle applicazioni costringerebbe a riprogettarli ogni volta, generando incompatibilità; inserirli direttamente nella rete aumenterebbe la complessità e i costi dell'infrastruttura di base per tutti gli utenti.

### Analisi della RFC 2768

La RFC 2768 descrive il middleware attraverso tre concetti fondamentali:

1. Collocazione spaziale: Il middleware è costituito da servizi e risorse situati tra le applicazioni e l'infrastruttura sottostante di inoltro e instradamento dei pacchetti, sebbene non esista un confine di demarcazione univoco.
2. Dinamicità del confine: I servizi middleware di ieri (es. Domain Name Service - DNS, Public Key Infrastructure - PKI, servizi di eventi) diventano l'infrastruttura di rete fondamentale di domani. Quando un servizio middleware funziona in modo capillare, smette di essere una scelta progettuale e si trasforma in un presupposto infrastrutturale.
3. Dipendenza dalla prospettiva dell'osservatore:
	- I programmatori di applicazioni considerano middleware tutto ciò che risiede al di sotto dell'API.
	- Gli esperti di rete definiscono middleware tutto ciò che sta al di sopra del livello IP.
	- Gli sviluppatori intermedi collocano il middleware tra TCP e l'API, suddividendolo in livelli inferiore (risorse specifiche), intermedio (generico) e superiore (specifico per le applicazioni).

In sintesi, la definizione più efficace del middleware non si basa sulla sua sola collocazione geografica o architetturale, ma sui bisogni funzionali: un insieme riusabile ed espandibile di servizi e funzioni comunemente necessari a molte applicazioni per operare in ambiente di rete.

### Il Middleware è già stato usato: DNS, Directory, Discovery

I servizi visti nelle lezioni precedenti sono già middleware, anche se non così chiamati:

- Il **DNS** è un servizio di nomi usato da tutte le applicazioni e che nessuna si riscrive.
- Una **directory** è un servizio centrale per ogni organizzazione (anche per autenticazione e autorizzazione).
- Il **discovery** è un servizio di localizzazione dei servizi per entità mobili in ambienti di rete non noti.

Sono servizi tolti dalle applicazioni e messi sotto, scritti una volta per tutte. Oggi nessuno chiamerebbe il DNS un middleware: è infrastruttura. **Il middleware che funziona scompare**: smette di essere una scelta di progetto e diventa un presupposto. Per questo, nel seguito, un middleware si descrive per i **servizi che offre**.

---

## Funzioni Principali di un Middleware

Un middleware svolge quattro funzioni generali:

|Funzione|Descrizione|
|---|---|
|**Nascondere la distribuzione**|Rendere trasparente l'allocazione dei componenti di un'applicazione in esecuzione su macchine diverse.|
|**Nascondere l'eterogeneità**|Rendere trasparente la presenza di hardware, sistemi operativi, linguaggi e protocolli diversi.|
|**Fornire servizi di base**|Offrire alle applicazioni un ampio ventaglio di funzioni di interesse generale, per aumentare la produttività, evitare duplicazioni, migliorare risultati e prestazioni.|
|**Fornire interfacce comuni**|Facilitare il riuso di componenti, anche _legacy_, con la massima interoperabilità.|

La specifica di un'interfaccia deve essere:

- **Completa**: dice tutto quello che serve per implementarla.
- **Neutra**: non impone una tecnologia.

Le prime due funzioni sono forme di **trasparenza** (le stesse viste all'inizio del corso): qui diventano il mestiere di uno strato software.

---

## Organizzazione dei Servizi del Middleware

### Classificazione per Livello (dal basso verso l'alto)

Strutturazione vicina a quella della RFC 2768:

1. **Host infrastructure middleware**: livello di base, locale all'host, che abilita alla comunicazione e nasconde il sistema operativo (es. JVM, .NET).
2. **Distribution middleware**: fornisce il modello di programmazione distribuita e gestisce le risorse remote (es. RMI, CORBA). Qui stanno comunicazione e naming.
3. **Common middleware services**: servizi di interesse generale aggiunti sopra, come sicurezza, transazioni, tolleranza ai guasti, streaming (es. CORBAservices, Jakarta EE).
4. **Domain specific middleware services**: servizi per un settore particolare (finanza, sanità, telecomunicazioni).

### Classificazione per Categoria

Si raggruppa per tipo di servizio, senza badare al livello:

|Categoria|Esempi|
|---|---|
|**Presentation**|GUI|
|**Information**|DBMS, file, log|
|**Communication**|messaggi, RPC, tuple|
|**Control**|scheduler, process manager|
|**System management**|configurazione, sicurezza, accounting, prestazioni|

---

## Dove si Colloca il Middleware: Libreria, Broker, Sidecar

La scelta su dove risiede fisicamente il codice del middleware influisce sulle modalità di **aggiornamento** e sugli impatti in caso di **guasto**.

|Forma|Dov'è il codice|Esempi|Il prezzo|
|---|---|---|---|
|**Libreria**|Collegata dentro il processo dell'applicazione|socket, MPI, stub RPC, gRPC|Una libreria per linguaggio; per aggiornarla si ricompila tutto|
|**Broker**|In un componente a parte, in mezzo fra le applicazioni|IBM MQ, ORB CORBA, RabbitMQ, Kafka|Un componente da amministrare; se si ferma, si ferma tutto|
|**Sidecar**|Un processo che affianca ogni applicazione|Envoy (governato da Istio o Linkerd)|Un processo in più per ogni applicazione|

### Il Sidecar

Soluzione recente: accanto a ogni applicazione gira un processo (un **proxy**) che gestisce la comunicazione per conto dell'applicazione.

- Il traffico viene deviato sul proxy; l'applicazione non se ne accorge né cambia una riga di codice.
- Il proxy **cifra, ritenta, bilancia il carico e misura**.
- L'insieme dei proxy e del sistema che li configura è un **service mesh**.
- La comunicazione resta **diretta** fra i processi (ma mediata dal sidecar).

**Un ==🟡sidecar non è un broker.==** Il broker è un middleware condiviso da tutte le applicazioni, che prende il messaggio in consegna e lo recapita: permette quindi la **comunicazione indiretta**.

### Criterio di Scelta

Per cambiare il middleware, che cosa bisogna toccare?

- Con la **libreria**: il codice, da ricompilare.
- Con il **broker**: un componente condiviso, da fermare per tutti.
- Con il **sidecar**: la sola configurazione di un processo.

---

## Requisiti di Progetto per un Middleware

### Requisiti Funzionali (che cosa deve saper fare)

- **Nomi e risoluzione**: identificare le entità con nomi logici, indipendenti dalla posizione, e risolverli in un riferimento utilizzabile.
- **Comunicare**: gestire l'interazione fra le parti, sia come richiesta con risposta (RPC, CORBA), sia come messaggio depositato in una coda, conservato anche mentre il destinatario è inattivo e consegnato quando torna disponibile (MOM).
- **Rappresentare i dati**: _marshalling_ e _unmarshalling_ fra macchine, linguaggi e versioni diverse.
- **Gestire il ciclo di vita delle risorse** (oggetti, servizi, code): creazione, eventuale attivazione e rilascio, secondo le politiche previste.
- **Dichiarare la semantica in caso di guasto**: che cosa è garantito quando qualcosa si rompe (_at-least-once_, _at-most-once_, ...), per un'invocazione come per un messaggio. Va dichiarata sempre, anche solo per dire che non c'è garanzia.

### Requisiti Non Funzionali (quanto bene lo fa)

- **Prestazioni, scalabilità, bilanciamento del carico, sicurezza.**
- **Latenza e overhead**: un middleware si paga a ogni interazione.
- **Trasparenza**: nascondere alcuni dettagli della distribuzione.
- **Osservabilità**: permettere di comprendere il comportamento del sistema e diagnosticare i guasti.
- **Evoluzione delle interfacce**: due versioni dello stesso servizio convivono e devono capirsi.

---

## Tipi di Middleware

Si classificano i middleware in base alla **forma della comunicazione** offerta alle applicazioni:

|Forma della comunicazione|Esempi|
|---|---|
|**Scambio di messaggi**|socket, MPI|
|**Remote Procedure Call**|ONC RPC, gRPC, Apache Thrift|
|**Comunicazione indiretta**|comunicazione di gruppo, publish/subscribe, Message-Oriented Middleware (IBM MQ, RabbitMQ, Kafka)|
|**Oggetti distribuiti**|CORBA, Java RMI|

Altri middleware si caratterizzano invece per una **proprietà** o per l'**ambito applicativo** a cui sono destinati, e al loro interno usano una delle forme precedenti: middleware transazionali, Web Services e cloud computing, mobile computing, multimedia distribuito, P2P.

---

## Scambio di Messaggi: le Socket

Introdotte come interfaccia di programmazione sui protocolli TCP/UDP su IP. 

Obiettivi:
- Comunicazione fra processi su nodi diversi.
- Interfaccia indipendente dall'architettura di rete.
- Supporto di diversi protocolli, diversi hardware, diversi nomi, ecc.

Il canale di comunicazione fra il processo A e il processo B è definito da:

$$\langle \text{protocollo};\ \text{IP locale};\ \text{porta locale};\ \text{IP remoto};\ \text{porta remota} \rangle$$

Si tratta di una comunicazione con **supporto transiente**.

### Socket Datagram e Socket Stream

|Tipo|Interfaccia a|Semantica e modello di guasto|
|---|---|---|
|**Socket Datagram**|UDP|_omission failures_ e problemi di _ordering_|
|**Socket Stream**|TCP|_at most once_, controllo di flusso, messaggi non duplicati e ordinati. Uno stream è un canale **1:1**|

Le socket sono presenti in tutti i sistemi operativi (Unix, Linux, Windows, macOS). 

---

## Message Passing Interface (MPI) per il Calcolo ad Alte Prestazioni

Le socket non offrono prestazioni adeguate per le reti locali ad altissima velocità utilizzate nell'ambito dell'High-Performance Computing (HPC), poiché sono state progettate per reti geografiche (WAN). Nel campo HPC, dopo una prima fase basata su soluzioni proprietarie o strumenti storici ormai abbandonati (come PVM - Parallel Virtual Machine), lo standard di riferimento è diventato MPI (Message Passing Interface).

### Caratteristiche Generali di MPI

MPI è uno standard aperto definito dall'MPI Forum. La prima versione risale al 1994, sino alla versione MPI-5.0 del 2025.

- Modello di comunicazione: Diretta e transiente.
- Obbiettivo: Garantire efficienza, bassa latenza, contenuto overhead e portabilità per applicazioni altamente parallelizzabili.
- Linguaggi: L'interfaccia standard è definita per C e Fortran. Per altri linguaggi si utilizzano librerie esterne (es. mpi4py per Python).
- Implementazioni principali: Open MPI e MPICH (entrambe open source).
- Gestione dei Buffer: MPI introduce esplicitamente buffer di libreria (sia sul processo mittente sia sul destinatario) per la gestione dei messaggi in transito.

### Message Passing e Buffer di Libreria

MPI introduce esplicitamente dei **buffer di libreria**, sia sul processo mittente sia sul destinatario, gestiti da MPI per i messaggi in transito.

```
Processo p                                      Processo q
[ applicazione: send m ]                        [ applicazione: receive ]
[ libreria MPI ]                                [ libreria MPI ]
[ buffer di libreria (eventuale) ] -- messaggio --> [ buffer di libreria ]
```

La domanda per il programmatore è sempre la stessa: **quando posso riusare il mio buffer e quando il messaggio è arrivato?** Le primitive di MPI si distinguono proprio per la risposta.

---

## MPI: Primitive di Invio

Le **otto varianti di send** combinano due scelte:

1. **Quando ritorna la chiamata**: bloccante o non bloccante (la `I` sta per _immediate_).
2. **A quale condizione** ritorna (generica, sincrona, bufferizzata, ready).

| Modalità        | Bloccante                                                                                                                                                          | Non bloccante                                                                                                                |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| **Generic**     | `MPI_Send`: il mittente si blocca finché è sicuro tornare, cioè finché il messaggio è in transito o consegnato e il buffer applicativo è riutilizzabile.           | `MPI_Isend`: ritorna subito e restituisce un _handle_ per verificare l'avanzamento tramite `MPI_Wait` o `MPI_Test`.          |
| **Synchronous** | `MPI_Ssend`: mittente e destinatario si sincronizzano; ritorna solo quando il messaggio è stato **consegnato** al destinatario.                                    | `MPI_Issend`: come `Isend`, ma `Wait`/`Test` indicano se il messaggio è stato consegnato a destinazione.                     |
| **Buffered**    | `MPI_Bsend`: il mittente alloca esplicitamente un buffer MPI (con `MPI_Buffer_attach`); ritorna quando i dati sono **copiati** nel buffer.                         | `MPI_Ibsend`: come `Isend`, ma `Wait`/`Test` indicano se il messaggio è stato copiato nel buffer MPI (quindi è in transito). |
| **Ready**       | `MPI_Rsend`: ritorna quando il buffer è riutilizzabile (come `Send`), ma il programmatore **dichiara che il ricevente è già pronto**: ciò permette ottimizzazioni. | `MPI_Irsend`: stesso effetto di `Isend`, con l'indicazione che il ricevente è garantito pronto.                              |
|                 |                                                                                                                                                                    |                                                                                                                              |

---

## MPI: Ricezione e Operazioni Collettive

### Primitive di Ricezione

- `MPI_Recv`: riceve un messaggio; **si blocca** finché non ne arriva uno.
- `MPI_Irecv`: registra una ricezione e **ritorna subito**; il messaggio arriverà nel buffer indicato e il completamento si verifica con `MPI_Wait` o `MPI_Test`.
- `MPI_Iprobe`: controlla, **senza bloccarsi**, se c'è un messaggio in arrivo.

### Operazioni Collettive

MPI ha un ricco insieme di operazioni che coinvolgono **tutti i processi di un gruppo**:

|Operazione|Che cosa fa|
|---|---|
|**broadcast**|un processo invia lo stesso dato a tutti|
|**scatter / gather**|un processo distribuisce parti diverse di un dato / le raccoglie|
|**reduce**|i dati di tutti vengono combinati (somma, massimo, ...) in un processo|
|**all-reduce**|come reduce, ma il risultato arriva a **tutti** i processi|

---

## Le Collettive Oggi: Addestramento delle Reti Neurali

L'addestramento dei grandi modelli di intelligenza artificiale è oggi il **principale uso delle operazioni collettive**:

1. Ogni GPU elabora una parte dei dati e calcola i propri **gradienti**.
2. Una **all-reduce** ne fa la media su tutte le GPU.
3. Il ciclo ricomincia.

È lo stesso modello di MPI su un hardware diverso: **NCCL** (NVIDIA) realizza le collettive fra GPU, su reti InfiniBand, ed è usata da PyTorch.

#### E la Tolleranza ai Guasti?

La risposta classica era: rete locale affidabile e, prima di tutto, le prestazioni. Ma con $N$ nodi la probabilità che **almeno uno** si guasti cresce con $N$.

**Caso Llama 3 (Meta)**:
- **16.384 GPU** per **54 giorni**.
- **419 interruzioni inattese**, circa una ogni tre ore.
- Il lavoro è proseguito grazie a **checkpoint frequenti** e **ripartenze automatiche**, con oltre il **90%** di tempo di calcolo utile.
