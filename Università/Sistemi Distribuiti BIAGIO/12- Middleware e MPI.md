Siamo abituati a ragionare a livelli, a partire dallo stack OSI e in TCP/IP (dove i livelli di sessione e presentazione non compaiono come protocolli autonomi). Ma **dove si collocano i servizi di interesse generale**, quelli necessari a moltissime applicazioni eterogenee (autenticazione distribuita, autorizzazione, commit a due fasi, locking, RPC, streaming, multicast)?

- **Non dentro l'applicazione:** andrebbero riprogettati da zero ogni volta; ciascuna applicazione li implementerebbe a modo proprio, impedendo qualsiasi interoperabilità.
- **Non dentro la rete:** diventerebbero obbligatori per tutti (e tutti ne pagherebbero il costo computazionale e di banda), mentre la rete deve rimanere snella, veloce e focalizzata sul mero inoltro dei pacchetti (_end-to-end principle_).

La risposta architetturale è collocarli in uno strato intermedio: il **Middleware**.

---

1. La Definizione Formale: RFC 2768

La **RFC 2768** fornisce una definizione fondamentale che racchiude tre considerazioni chiave:

>[!quote] Definizione della RFC 2768 _"Generally, in advanced networks,_ **middleware consists of services and other resources located between** _both the applications and the underlying packet forwarding and routing infrastructure, although_ **no consensus currently exists on the precise lines of demarcation** _that would define those domains..._ _The middleware of yesterday (e.g., Domain Name Service, Public Key Infrastructure, and Event Services) may become the fundamental network infrastructure of tomorrow._ _Application environment users and programmers see_ **everything below the API as middleware**_. Networking gurus see_ **anything above IP as middleware**_. Those working between these two extremes see it as somewhere between TCP and the API..."_

##### Le Tre Lezioni Chiave della Definizione

1. **Dov'è il middleware:** Si colloca tra le applicazioni e l'infrastruttura di inoltro e instradamento; **il confine non è rigidamente concordato**.
2. **Il confine si sposta nel tempo ("Il middleware che funziona scompare"):** Servizi che nel 2000 erano considerati middleware innovativo (come il **DNS**, le **PKI** o i servizi di eventi) oggi sono considerati **infrastruttura di base data per scontata**. Smettono di essere una scelta di progetto e diventano un presupposto.
3. **Dipende dal punto di vista dell'osservatore:**
    - Per lo sviluppatore applicativo: **tutto ciò che sta sotto l'API** è middleware.
    - Per l'ingegnere di rete: **tutto ciò che sta sopra IP** è middleware.
    - Per chi progetta sistemi distribuiti: è l'insieme di astrazioni compreso tra il livello di trasporto (TCP/UDP) e l'interfaccia applicativa (API).

![[architettura_middleware_livelli_rfc2768.jpg]]

---

#### 2. Funzioni Principali e Requisiti di un Middleware

Un middleware si definisce per i **bisogni che soddisfa** e per i **servizi riusabili che offre** a supporto delle applicazioni distribuite:

##### Le Quattro Funzioni Fondamentali

1. **Nascondere la distribuzione (Trasparenza di Distribuzione):** Rendere trasparente la collocazione fisica e l'allocazione dei componenti in esecuzione su macchine disgiunte.
2. **Nascondere l'eterogeneità (Trasparenza di Eterogeneità):** Mascherare le differenze tra architetture hardware, sistemi operativi, linguaggi di programmazione e protocolli sottostanti.
3. **Fornire i principali servizi di base:** Mettere a disposizione un ampio ventaglio di funzioni comuni (naming, sicurezza, transazioni, logging) per massimizzare la produttività ed evitare duplicazioni.
4. **Fornire interfacce comuni e standard:** Garantire specifiche **complete** (dicono tutto ciò che serve per implementarle) e **neutre** (indipendenti dal singolo vendor o linguaggio), favorendo l'interoperabilità e l'integrazione di componenti _legacy_.

##### Requisiti Funzionali vs Non Funzionali

- **Requisiti Funzionali:** Nomi e risoluzione, modelli di comunicazione (sincrona a richiesta/risposta vs asincrona a messaggi), rappresentazione dei dati (marshalling/unmarshalling), gestione del ciclo di vita delle risorse, e **dichiarazione esplicita della semantica in caso di guasto** (_at-least-once_, _at-most-once_, ecc.).
- **Requisiti Non Funzionali:** Prestazioni, scalabilità, latenza e overhead (il middleware aggiunge istruzioni a ogni interazione), sicurezza, osservabilità e supporto all'evoluzione delle interfacce (retrocompatibilità tra versioni differenti).

---

#### 3. Dove Risiede Fisicamente il Middleware? Le Tre Forme

La collocazione del codice del middleware incide radicalmente sui vincoli di manutenzione e sull'impatto dei guasti:

| Forma Architetturale                  | Dove Risiede il Codice                                                                              | Esempi Reali                                                            | Impatto del Guasto e della Manutenzione                                                                                                                                                                                                           |
| ------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Libreria (In-Process)**             | Collegata staticamente o dinamicamente **all'interno del processo** applicativo.                    | Socket BSD, **MPI**, stub RPC, gRPC library.                            | **Prezzo:** Per aggiornare il middleware occorre ricompilare o riavviare l'applicazione. Il guasto è isolato al singolo processo.                                                                                                                 |
| **Broker (Out-of-Process Condiviso)** | Un componente/processo autonomo interposto, **condiviso da tutte le applicazioni**.                 | Message Broker MOM (**RabbitMQ**, **Apache Kafka**, IBM MQ), ORB CORBA. | **Prezzo:** È un componente infrastrutturale separato da amministrare; **se il broker si arresta, si ferma l'intera comunicazione del sistema**.                                                                                                  |
| **Sidecar (Service Mesh)**            | Un processo proxy dedicato che **affianca ogni singola istanza applicativa** nello stesso host/pod. | **Envoy** (governato dal control plane di **Istio** o Linkerd).         | **Prezzo:** L'applicazione non cambia una riga di codice; il proxy intercetta il traffico, cifra con mTLS, bilancia e ritenta. Per cambiare il middleware basta **aggiornare la configurazione del sidecar** senza toccare il codice applicativo. |

![[forme_middleware_libreria_broker_sidecar.jpg]]

---

#### 4. Tassonomia dei Middleware in Base al Paradigma di Comunicazione

I middleware si classificano primariamente in base alla **forma di comunicazione** che offrono alle applicazioni:

![[tipi_di_middleware_comunicazione.jpg]]

1. **Scambio Diretto di Messaggi:** Socket BSD (modello transiente e punto-a-punto su TCP/UDP) e **MPI** (per supercalcolo ed elaborazione scientifica parallela).
2. **Invocazione Remota di Procedure e Oggetti:** Il chiamante invoca un metodo come se fosse locale; il middleware maschera la rete tramite stub/skeleton (RPC, gRPC, Java RMI, CORBA).
3. **Comunicazione Indiretta e Asincrona:** Disaccoppiamento spaziale e temporale mediante code persistenti o canali publish/subscribe (Message-Oriented Middleware come RabbitMQ e Kafka).

---

#### 5. MPI (Message Passing Interface) per il Calcolo ad Alte Prestazioni

Nelle reti geografiche tradizionali, le socket su TCP/IP garantiscono affidabilità e controllo di congestione a fronte di un overhead sensibile. Nel calcolo ad alte prestazioni (**HPC - High Performance Computing**) e nei cluster computazionali, tuttavia, le applicazioni scientifiche richiedono **scambi frequentissimi di dati, coordinamento stretto tra migliaia di nodi, latenza bassissima e overhead minimo**. Per evitare protocolli proprietari nacque uno standard universale: **MPI**.

Caratteristiche dello Standard

- Standard aperto gestito dall'**MPI Forum** (prima specifica nel 1994, fino a **MPI-5.0** nel 2025).
- Fornisce API standard e portabili principalmente per **C** e **Fortran** (con binding esterni come _mpi4py_ per Python).
- Implementazioni open-source di riferimento: **Open MPI** e **MPICH**.
- Modello di comunicazione: **diretta e transiente**.

>[!important] Il Ruolo dei Buffer di Libreria in MPI MPI introduce esplicitamente dei **buffer di libreria** sia nello spazio del processo mittente sia in quello del destinatario. La domanda cardine per il programmatore parallelo è: **«Quando posso considerare riutilizzabile o modificabile il mio buffer applicativo di invio?»** e **«A quale condizione la chiamata ritorna?»** Le primitive di MPI differiscono esattamente per il modo in cui rispondono a questo quesito.

![[buffer_memoria_mpi_send_recv.jpg]]

---

#### 6. Matrice delle Primitive di Invio Punto-a-Punto in MPI

Le 8 varianti di `send` in MPI scaturiscono dalla combinazione di due scelte ortogonali:

1. **Modalità di Ritorno:** **Bloccante** (ritorna solo quando la condizione di sicurezza è soddisfatta) vs **Non Bloccante** (ritorna immediatamente, prefisso **I** per _Immediate_, restituendo un `request handle` monitorabile con `MPI_Wait` o `MPI_Test`).
2. **Modalità di Trasferimento:** Standard (_Generic_), Sincrona (_Synchronous_), Bufferizzata (_Buffered_), o Pronta (_Ready_).

| Modalità di Invio           | Primitiva Bloccante | Primitiva Non Bloccante | Condizione di Sblocco / Significato Operativo                                                                                                                                                                                                                    |
| --------------------------- | ------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Standard (Generic)**      | `MPI_Send`          | `MPI_Isend`             | Si sblocca quando il buffer applicativo può essere riusato (il dato è stato copiato in un buffer MPI o è già in transito). **La scelta è demandata all'implementazione**: tipicamente asincrona/bufferizzata per messaggi piccoli, sincrona per messaggi grandi. |
| **Sincrona (Synchronous)**  | `MPI_Ssend`         | `MPI_Issend`            | **Sincronizzazione stretta:** ritorna solo quando la ricezione sull'altro capo è stata effettivamente avviata (`rendez-vous`).                                                                                                                                   |
| **Bufferizzata (Buffered)** | `MPI_Bsend`         | `MPI_Ibsend`            | Il mittente alloca esplicitamente una memoria di libreria con `MPI_Buffer_attach`; la chiamata ritorna non appena il dato è copiato in tale buffer locale. È pienamente **asincrona**.                                                                           |
| **Pronta (Ready)**          | `MPI_Rsend`         | `MPI_Irsend`            | Può essere chiamata **solo se il ricevente ha già eseguito la corrispondente receive**. Permette al protocollo sottostante di saltare l'handshake risparmiando latenza (se il ricevente non è pronto, il comportamento è indefinito o genera errore).            |

##### Primitive di Ricezione

- **MPI_Recv:** Ricezione bloccante; sospende il processo finché un messaggio corrispondente non è stato completamente depositato nel buffer applicativo.
- **MPI_Irecv:** Ricezione non bloccante; registra la richiesta e ritorna all'istante, permettendo di sovrapporre il calcolo al trasferimento di rete. Il completamento effettivo si attende con `MPI_Wait` o si interroga con `MPI_Test`.
- **MPI_Iprobe:** Ispezione non bloccante; controlla se ci sono messaggi in arrivo senza estrarli.

---

#### 7. Operazioni Collettive e il Caso Moderno dell'Addestramento AI

Accanto alle comunicazioni punto-a-punto tra coppie di processi, MPI offre un insieme fondamentale di **operazioni collettive**, che coinvolgono simultaneamente tutti i processi appartenenti a un gruppo (_Communicator_, come `MPI_COMM_WORLD`):

| Operazione Collettiva | Nome Funzione   | Meccanismo Operativo                                                                                                                                                                          |
| --------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Broadcast**         | `MPI_Bcast`     | Un singolo processo radice (_root_) invia la medesima copia di un dato a **tutti i processi del gruppo**.                                                                                     |
| **Scatter**           | `MPI_Scatter`   | Il processo radice divide un array in partizioni distinte e ne distribuisce **una porzione diversa a ciascun processo**.                                                                      |
| **Gather**            | `MPI_Gather`    | Operazione inversa: il processo radice raccoglie i singoli blocchi calcolati da tutti i processi assemblandoli in un unico vettore ordinato.                                                  |
| **Reduce**            | `MPI_Reduce`    | Raccoglie i dati da tutti i processi, li combina mediante un'operazione associativa e commutativa (es. somma, massimo, prodotto) e deposita il risultato finale **solo sul processo radice**. |
| **All-Reduce**        | `MPI_Allreduce` | Esegue la riduzione logico-aritmetica combinando i contributi di tutti, ma distribuisce il **risultato finale a tutti i processi del gruppo**.                                                |
| **Barriera**          | `MPI_Barrier`   | Sincronizzazione globale temporale: nessun processo può superare la barriera finché tutti i nodi non l'hanno raggiunta.                                                                       |

![[operazioni_collettive_mpi_ai_training.jpg]]

---

#### 8. L'HPC Incontra l'Intelligenza Artificiale: Addestramento di Grandi Modelli (LLM)

Oggi il principale campo di applicazione su scala planetaria delle operazioni collettive è l'**addestramento distribuito dei Large Language Models (LLM)** e delle reti neurali profonde:

![[all_reduce_ai_training_gpu.jpg]]

1. **Parallelismo Dati:** Un dataset enorme viene suddiviso tra migliaia di acceleratori grafici (GPU).
2. Ciascuna GPU esegue la propagazione in avanti (_forward pass_) e all'indietro (_backpropagation_) calcolando i propri **gradienti locali** rispetto a un sottoinsieme di dati4.
3. Tramite una primitiva collettiva di **All-Reduce**, i gradienti vengono sommati e mediati ad altissima velocità su tutta la rete di interconnessione (InfiniBand/RoCE), consentendo a tutte le GPU di aggiornare i pesi del modello in modo identico e coerente prima del passo successivo.
4. **Implementazioni Moderne:** **NCCL** (_NVIDIA Collective Communications Library_) implementa lo stesso modello algoritmico di MPI, ottimizzandolo a livello hardware per comunicazioni dirette memoria-memoria (NVLink/InfiniBand) all'interno di framework come **PyTorch**.

##### Il Cambio di Paradigma sulla Tolleranza ai Guasti

Storicamente, i cluster MPI non implementavano tolleranza ai guasti interna: l'assunto era che la rete locale fosse ultra-affidabile e che la priorità assoluta fossero le prestazioni pure (se un nodo moriva, l'intero job computazionale veniva interrotto e rilanciato). 
Con l'esplosione dei cluster per l'addestramento dell'Intelligenza Artificiale, questo approccio non è più sostenibile:

- La probabilità che **almeno un nodo fallisca cresce esponenzialmente con il numero** $N$ **di macchine**.

>[!example] Caso di Studio Reale: L'Addestramento di LLaMA 3 (Meta) Per addestrare il modello **LLaMA 3**, Meta ha impiegato **16.384 GPU per 54 giorni continuativi**:
>
>- Si sono verificate **419 interruzioni inattese** (guasti hardware, memorie HBM corrotte, cadute di link di rete), pari a una media di **un guasto ogni 3 ore circa**.
>- Il lavoro non è andato perso grazie a un'infrastruttura massiva di **checkpointing periodico e ripartenze automatiche del cluster**, preservando oltre il **90% di tempo di calcolo utile effettivo**.
>- **Conclusione ingegneristica:** Nei moderni cluster distribuiti, _il guasto non è più un'eccezione remota da ignorare, ma un evento ordinario che il sistema deve saper gestire continuativamente_.