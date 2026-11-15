Nei sistemi distribuiti, l'entità computazionale fondamentale per l'esecuzione del codice è il **processo**. A seconda di come i processi interagiscono e condividono le informazioni, si distinguono due modelli di riferimento:

1. **Modello ad ambiente locale** (a scambio di messaggi), ad esempio i processi Unix (che comunicano mediante IPC).
2. **Modello ad ambiente globale** (a memoria comune), ad esempio Thread Java, thread .NET ecc.

---

### 1. I Due Modelli di Riferimento
![[modelli_processo_ambiente_locale_globale_v2.jpg]]

| Caratteristica              | Modello ad Ambiente Locale                                        | Modello ad Ambiente Globale                                              |
| --------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Astrazione Hardware**     | **Multicomputer** a memoria distribuita (_distributed memory_).   | **Multiprocessore** a memoria condivisa (_shared memory_).               |
| **Modalità di Interazione** | Solo tramite **scambio di messaggi** su canali di comunicazione.  | Tramite **variabili ed oggetti condivisi** in memoria comune.            |
| **Entità Tipica**           | Processi pesanti Unix/Linux.                                      | **Thread** (processi leggeri) all'interno dello stesso processo.         |
| **Risorse**                 | Ogni processo ha spazio di indirizzamento e memoria privati.      | Spazio di indirizzamento, codice, dati e file descriptor sono condivisi. |
| **Scalabilità**             | Scala naturalmente oltre la singola macchina (su cluster e reti). | Limitato alla **singola macchina** (multi-core / multiprocessore)68.     |

---

### 2. Modello ad Ambiente Globale: Threads

In questo modello le applicazioni concorrenti sono strutturate come **multi-threaded**. 
![[Pasted image 20261110174915.png]]

Ogni thread possiede un proprio **Program Counter**, **registri CPU** e **Stack privato**, ma condivide con gli altri thread dello stesso processo il **codice**, i **dati globali** e le **risorse di sistema** (es. file descriptor).
#### Pro e Contro del Multithreading

- **Vantaggi (+):**
    - **Context switching rapido:** Il cambio di contesto tra thread non richiede il cambio della tabella delle pagine o dello spazio di memoria6.
    - **Basso consumo di risorse:** Creare un thread richiede molta meno memoria rispetto a un processo pesante.
    - **Comunicazione immediata:** Scambio dati ad altissima velocità tramite puntatori e memoria condivisa.
    - **Sfruttamento naturale del multi-core:** Parallelismo hardware effettivo68.
- **Svantaggi e Sfide (−):**
    - **Sincronizzazione complessa:** Richiede primitive avanzate (Semafori di Dijkstra, Monitor di Hoare/Hansen) per prevenire race condition ed accessi concorrenti scorretti810.
    - **Non scala oltre la singola macchina:** Non può essere esteso nativamente su nodi fisicamente separati.

![[Pasted image 20261110175036.png]]

#### Applicazioni Tipiche

- **Client Web Multithreaded:** Per mascherare la latenza di rete, i browser aprono connessioni concorrenti verso i server (scaricando testo, immagini e script in parallelo) con thread dedicati al rendering grafico.
- **Server Multithreaded:** Sfruttamento intensivo di CPU multicore, sovrapposizione tra calcolo e I/O bloccante, condivisione delle cache in memoria.

---

### 3. L'Illusione della Distributed Shared Memory (DSM)

Dato che programmare ad ambiente globale (memoria condivisa) è molto più semplice rispetto allo scambio di messaggi, in passato si è tentato di simulare un unico spazio di indirizzi condiviso su macchine distinte collegate in rete (**Distributed Shared Memory**).

![[dsm_page_fault_schema.jpg]]


#### Le Alternative Moderne

- **Tuple Space (es. Linda, JavaSpaces):** Accesso a dati condivisi tramite operazioni esplicite e ristrette (`read`, `write`, `take`), senza simulare puntatori diretti7.
- **RDMA (Remote Direct Memory Access):** Condivisione assistita da hardware ultra-veloce, ma limitata rigorosamente all'interno del singolo **rack** (dove le latenze sono di pochi microsecondi e il dominio di guasto è condiviso).
- **Filosofia "Shared Nothing":** Al di fuori del rack, il modello vincente nei sistemi distribuiti è che **ogni nodo possiede esclusivamente i propri dati** e comunica unicamente scambiando messaggi.

---

### 4. Modello ad Ambiente Locale e Tipologie di Server

Nel modello locale non esistono risorse condivise direttamente: o la risorsa è incapsulata in un **processo servitore**, oppure viene trasferita esplicitamente tramite **messaggi** (es. pipe, socket IPC).
![[Pasted image 20261110180104.png]]
![[Pasted image 20261110180124.png]]
#### Tassonomia dei Server (Classificazione di Stevens)

![[tipologie_di_server_tassonomia.jpg]]

1. **Iterative Server:** Gestisce una sola richiesta alla volta in modo sequenziale.
2. **Concurrent Server (One-fork-per-client):** Il processo padre accetta la connessione (`accept`) e genera un processo figlio (`fork`) dedicato a servire il client. Garantisce ottimo isolamento ma alto sovraccarico di memoria e CPU.
3. **Concurrent Server (One-thread-per-client):** Il server alloca un thread per ciascuna connessione. Il codice è lineare e leggibile, ma **non scala con 10.000+ connessioni simultanee**, poiché il collo di bottiglia diventa l'occupazione di memoria dello stack dei thread (problema _C10K_).
4. **Single-process Concurrent Server (Event-driven):** Un unico thread gestisce migliaia di connessioni concorrenti impiegando **I/O non bloccante** e primitive di notifica del kernel (come `select`, `poll`, `epoll`)12. È il modello reattivo moderno più performante ed efficiente in memoria (es. Node.js, NGINX).

---

#### 5. Processi e Virtualizzazione

Virtualizzare significa dare a ciascun utilizzatore l'illusione di disporre di una risorsa hardware dedicata, partizionando in realtà una singola infrastruttura fisica sottostante.

![[confronto_virtualizzazione_vm_container.jpg]]

#### Confronto: Macchine Virtuali vs Container

| Parametro             | (b) Macchina Virtuale                           | (c) Container                                                                             |
| --------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Elemento Aggiunto** | **Hypervisor** + un intero Kernel per ogni VM.  | **Nessun livello extra**; sfrutta le feature del kernel host.                             |
| **Sistemi Operativi** | Diversi ed eterogenei (anche Windows su Linux). | **Uno solo**: condivide il kernel Linux della macchina host.                              |
| **Tempo di Avvio**    | Ordine dei **secondi** o minuti.                | Ordine dei **millisecondi**.                                                              |
| **Peso (Footprint)**  | **Centinaia di MB** o Gigabyte.                 | Pochi **MB**.                                                                             |
| **Meccanismo Base**   | Emulazione hardware tramite hypervisor.         | **Processo isolato** tramite `namespaces` (vista ristretta) e `cgroups` (limiti risorse). |

>[!quote] Eseguibile vs Immagine
>
>- **Eseguibile** $\rightarrow$ **Processo:** Per partire, un eseguibile richiede che l'ambiente host sia già configurato con librerie, percorsi, cartelle e permessi compatibili14.
>- **Immagine** $\rightarrow$ **Container:** L'immagine impacchetta l'applicazione e l'intero ecosistema di dipendenze; il container è semplicemente un processo che si porta dietro il proprio ambiente di esecuzione standardizzato14.

>[!tip] La Vera Vittoria dei Container I container non si sono imposti primariamente per il vantaggio computazionale/prestazionale rispetto alle VM, ma per la **semplicità e riproducibilità del deployment**: l'ambiente di esecuzione resta identico sul computer dello sviluppatore, nelle fasi di test e nei server di produzione.

---

#### La Terza Via: Oltre il Compromesso Isolamento vs Leggerezza

Il trade-off classico tra l'**isolamento forte (ma pesante) delle VM** e la **velocità (ma con kernel condiviso) dei container** è stato risolto con nuove tecnologie architetturali intermedie:

1. **MicroVM (es. AWS Firecracker):** Macchine virtuali minimali, prive di BIOS e dispositivi legacy, capaci di avviarsi in circa **100 ms** pur mantenendo un **kernel indipendente dedicato**.
2. **Sandbox a livello Kernel (es. Google gVisor):** Container protetti da un kernel applicativo in _user space_ che intercetta tutte le chiamate di sistema (_syscall_), evitando l'esposizione diretta del kernel dell'host.

>[!note] Il Fondamento del Serverless (FaaS) Le microVM e i sistemi sandboxed costituiscono l'infrastruttura sottostante dei moderni ambienti **Serverless / Function-as-a-Service (FaaS)**: il cosiddetto _cold start_ di una funzione corrisponde esattamente al loro tempo di avvio istantaneo.
