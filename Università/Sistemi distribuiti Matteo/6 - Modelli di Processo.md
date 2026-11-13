
## Architettura dei modelli di Processo

Nello studio dei sistemi distribuiti, le entità computazionali fondamentali (i processi) sono modellate secondo due paradigmi di riferimento che determinano il tipo di strumenti di comunicazione e sincronizzazione necessari per garantire una corretta concorrenza.

### Modello ad Ambiente Globale (memoria comune)

![[Pasted image 20261014142649.png|200]]

- **Astrazione Hardware:** Rappresenta l'astrazione naturale di sistemi a molti processori con accesso alla stessa memoria comune (_shared memory multiprocessors_).
- **Meccanismo di Interazione:** I processi (comunemente definiti **thread** o _processi leggeri_) interagiscono esclusivamente mediante l'uso di risorse comunemente accessibili (variabili condivise od oggetti presenti in memoria condivisa).
- **Esempi Applicativi:** Thread Java, thread POSIX (`pthread`), thread .NET.

### Modello ad Ambiente Locale (scambio di messaggi)

![[Pasted image 20261014142720.png|200]]

- **Astrazione Hardware:** Rappresenta l'astrazione naturale di un sistema composto da processori ciascuno dotato di una propria memoria privata (_distributed memory multicomputer_).
- **Meccanismo di Interazione:** I processi operano in un ambiente locale non direttamente accessibile dagli altri. L'interazione (sia per cooperare sia per competere) avviene esclusivamente tramite **scambio di messaggi** su canali di comunicazione.
- **Esempi :** Processi Unix legati tramite meccanismi di IPC (_Inter-Process Communication_).

## Modello ad Ambiente Globale: Analisi dei Thread e della Sincronizzazione

Nel modello ad ambiente globale, un processo rappresenta un contesto di esecuzione all'interno del quale possono coesistere più thread concorrenti (con esecuzione parallela ove supportata dall'hardware).

### Struttura Interna della Memoria Condivisa

All'interno di un processo multithreaded, la ripartizione dello spazio di indirizzamento e delle risorse avviene secondo lo schema seguente:

![[Pasted image 20261014144252.png|400]]
### Vantaggi e Svantaggi del Multithreading

**Vantaggi:**

- **Context switching più veloce:** Minore overhead rispetto al cambio di contesto tra processi pesanti.
- **Minore occupazione di risorse:** Condivisione delle risorse strutturali del processo madre.
- **Comunicazione efficiente:** Lo scambio di informazioni è immediato grazie alla condivisione dello spazio di indirizzamento.
- **Sfruttamento nativo del Multicore:** Scalabilità naturale su architetture multi-core e multiprocessore.

**Svantaggi e Criticità:**

- **Complessità di Sincronizzazione:** Elevata difficoltà nel garantire una sincronizzazione corretta ed efficiente quando più thread accedono e modificano le medesime risorse (es. scrittura simultanea sulla stessa variabile).
- **Assenza di Scalabilità Oltre la Singola Macchina:** Il modello non si estende nativamente oltre i confini del singolo elaboratore.

### Casi d'Uso Tipici

- **Client Web Multithreaded:** Utilizzati nei browser per mascherare la latenza di comunicazione. Vengono create connessioni concorrenti verso il server (scaricando prima il testo e poi le immagini, anche da server distinti) mantenendo un thread separato dedicato all'interfaccia utente/visualizzazione.
- **Server Multithreaded:** Sfruttano il parallelismo su I/O, il multi-core e la condivisione dei dati in cache per servire elevate moli di richieste.

## Distributed Shared Memory

Un quesito centrale nell'architettura dei sistemi distribuiti è la possibilità di simulare l'ambiente globale su macchine distinte collegate in rete.

#### Il Tentativo della Distributed Shared Memory (DSM)

La DSM cerca di fornire l'illusione di un unico spazio di indirizzi condiviso su un cluster di macchine tramite il meccanismo di _page fault_:

![[Pasted image 20261014145829.png|400]]

1. Un processo $P1$ sul Nodo A tenta di leggere un elemento `a[i]`.
2. Se la pagina di memoria risiede sul Nodo B, si verifica un _page fault_.
3. Il sistema intercetta la richiesta e fa viaggiare la pagina di memoria attraverso la rete dal Nodo B al Nodo A.

#### Cause del Fallimento della DSM

L'astrazione DSM è fallita poiché ha tentato di nascondere due fattori strutturali non mascherabili:

1. **Il Costo (Latenza):** L'accesso locale richiede circa $100\text{ ns}$, mentre l'accesso remoto è di $10^4 - 10^5$ **volte più lento**. L'astrazione rimuove dal codice proprio l'informazione necessaria al programmatore per ottimizzare i cicli di esecuzione.
2. **Il Guasto Parziale:** La caduta di un singolo nodo lascia le pagine di memoria prive di proprietario in uno stato inconsistente, non contemplato dalle premesse del modello a memoria comune.

#### Alternative Modernamente Adottate

- **Infrastrutture entro il rack:** Si utilizzano tecnologie assistite dall'hardware come **RDMA** (_Remote Direct Memory Access_), dove la latenza è nell'ordine dei microsecondi e il dominio di guasto è unitario, oppure astrazioni a interfaccia ristretta come i **Tuple Space** (Linda, JavaSpaces).
- **Infrastrutture fuori dal rack:** Prevale inderogabilmente la dottrina **Shared Nothing**: la memoria condivisa si può simulare, la latenza e i guasti parziali no. Di conseguenza, i sistemi distribuiti su vasta scala adottano esclusivamente il **modello ad ambiente locale**.

## Virtualizzazione: Macchine Virtuali, Container e Serverless

Virtualizzare significa fornire a ciascun utente l'illusione di disporre di una risorsa dedicata che, nella realtà, è singola e condivisa.

![[Pasted image 20261014154324.png]]

### Differenza Concettuale tra VM e Container

- **Macchina Virtuale (VM):** Interpone un livello astratto — l'**Hypervisor** — fornendo a ciascun utente la simulazione di un elaboratore completo dotato di proprio _Guest OS_.
- **Container:** Non aggiunge strati intermedi di virtualizzazione hardware. Richiede al sistema operativo host di fornire a ciascun processo una vista isolata di se stesso. Si tratta essenzialmente di un processo con una vista ristretta sulle risorse di sistema Linux (**namespace**) e un limite massimo al consumo di risorse (**cgroup**).

### Distinzione tra Eseguibile, Immagine e Container

- **Eseguibile/Processo:** Per essere avviato, un eseguibile necessita di una macchina già configurata (librerie, cartelle, permessi, utenze).
- **Immagine:** Un pacchetto statico che include l'applicazione unitamente a tutto il suo ambiente di esecuzione.
- **Container:** Un'istanza di processo in esecuzione che porta rigorosamente con sé il proprio ambiente definito dall'immagine.

|Parametro|(b) Macchina Virtuale|(c) Container|
|---|---|---|
|**Cosa si aggiunge**|Un Hypervisor e un kernel dedicato per ogni VM|Nessun livello aggiuntivo|
|**Sistemi Operativi**|Diversi ed eterogenei (es. anche Windows su host Linux)|Uno solo, il kernel dell'OS host|
|**Tempo di Avvio**|Ordine dei secondi|Ordine dei millisecondi|
|**Peso / Footprint**|Centinaia di Megabyte (MB)|Megabyte (MB)|
