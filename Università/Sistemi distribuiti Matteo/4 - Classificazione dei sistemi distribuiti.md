## Tipi di Sistemi Distribuiti

Solitamente **quattro** gruppi principali:

- High Performance Computing (Cluster, Grid, Supercomputer)
- Cloud Computing
- Sistemi distribuiti pervasivi (Mobile, Ad-hoc, Reti di sensori, IoT)
- Sistemi informativi distribuiti (Transazionali, Enterprise Application Integration)

Tuttavia, una classificazione per categorie rigide costituisce una "partizione" che costringe ogni sistema all'interno di un unico contenitore. Nello scenario attuale, molti sistemi reali sfuggono a questo schema: ad esempio, un impianto di _Industria 4.0_ presenta contemporaneamente aspetti di sistema pervasivo, _edge_, _cloud_ e informativo.

### High Performance Computing

Storicamente ideati per il calcolo scientifico mediante macchine dedicate ad altissimo costo (es. Cray, Blue Gene), i sistemi HPC si sono evoluti sfruttando l'economia di scala dei componenti standard di mercato (**COTS - Components Off The Shelf**) combinati con software Open Source.
#### Osservazioni chiave sull'HPC di frontiera:

1. **Calcolo Industriale:** L'HPC di punta non è più solo accademico, ma fondamentale per modellazione del sottosuolo, fluidodinamica, stoccaggio CO2 e come piattaforma per l'IA aziendale.
2. **Efficienza Energetica e Raffreddamento:** Il vincolo primario di progettazione è diventato l'energia. La dissipazione del calore richiede tassativamente soluzioni avanzate di raffreddamento a liquido.
#### Evoluzione Architetturale: Cluster, Grid e AI Factories

- **Cluster Computing (es. Beowulf):** Architettura omogenea racchiusa in una LAN. Composta da nodi PC Linux (COTS), uno switch Ethernet, un nodo _master_ che gestisce l'interfaccia utente e lo scheduling dei processi, storage di rete e librerie di comunicazione (MPI, PVM).
![[Pasted image 20260929125753.png|400]]

- **Grid Computing:** Sistema complesso ed eterogeneo che unisce risorse di calcolo fornite da organizzazioni trasversali a più domini amministrativi, formando un'_Organizzazione Virtuale_.
    - _Architettura del Middleware Grid:_
        - **Applications Layer:** Applicazioni utente.
        - **Collective Layer:** Gestione e accesso a risorse multiple (discovery, allocation, scheduling).
        - **Resource Layer:** Management e controllo accessi della singola risorsa.
        - **Connectivity Layer:** Protocolli di comunicazione, transazioni grid e autenticazione.
        - **Fabric Layer:** Interfaccia per la gestione della singola risorsa fisica in un sito specifico.

- **AI Factories:** Supercomputer espressamente ottimizzati per l'intero ciclo di vita dello sviluppo dell'Intelligenza Artificiale (addestramento di modelli di IA generativa e reti neurali).
    - _Caratteristiche principali:_ Uso massiccio di GPU e acceleratori, reti di interconnessione a bassissima latenza (es. NVLink), storage ad altissima velocità per grandi dataset e ottimizzazione spinta per la sostenibilità energetica.

## Il cloud Computing
Il Cloud Computing sposta dati e applicazioni dalla macchina locale a datacenter remoti accessibili via Internet. Si basa sulla virtualizzazione per consentire il _statistical multiplexing_ delle risorse fisiche.

### Modelli di Servizio e Ripartizione delle Responsabilità

Rispetto alla definizione NIST del 2011 (IaaS, PaaS, SaaS), l'offerta Cloud moderna si è articolata in un _continuum_ di livelli basato su quale unità viene fornita dal provider e sottratta alla gestione dell'utente:

|Livello|Il Provider Gestisce|L'Utente Gestisce|Esempi|Modello di Costo|
|---|---|---|---|---|
|**IaaS**|Hardware, Hypervisor, Macchina Virtuale|Sistema Operativo, Runtime, Scaling, Codice|Amazon EC2, Azure VM|VM accesa (capacità)|
|**CaaS**|+ Sistema Operativo e nodi dell'infrastruttura|Immagine Container, Codice|Kubernetes gestito|Nodi del cluster|
|**PaaS**|+ Runtime, Deployment, Auto-scaling|Codice applicativo|Google App Engine, Heroku|Istanza attiva|
|**FaaS**|+ Ciclo di vita del processo, scaling a zero|Codice _stateless_ (sviluppato su eventi)|AWS Lambda, Azure Functions|Invocazioni (ms); zero se ferma|
|**SaaS**|+ L'applicazione stessa|Solo Dati e Configurazioni|Microsoft 365, Salesforce|Utente / mese|
|**GPUaaS**|Nodo intero (es. 8 GPU) con rete InfiniBand|Ambiente di calcolo HPC avanzato|CoreWeave, Nebius|Nodo/Rete riservata|
|**MaaS**|Modelli LLM/AI erogati via API|Prompt e integrazione applicativa|API di Modelli di IA|Proporzionale ai Token|

_Nota sul Lock-in:_ Man mano che si sale nei livelli di astrazione, aumenta la dipendenza dall'ecosistema del provider (es. un container CaaS gira ovunque, una funzione FaaS Lambda è legata al sistema di eventi di AWS).

### Vantaggi e Svantaggi del Cloud

#### Vantaggi

- **Economia di scala:** La gestione di datacenter di enormi dimensioni riduce il TCO (Total Cost of Ownership) per server fino all'80% e abbatte i costi di energia elettrica fino al 70%.
- **Aggregazione della domanda:** Massimizza l'utilizzo effettivo dell'hardware bilanciando utenti in fusi orari diversi.
- **Efficienza finanziaria ed elasticità:** Azzeramento dei costi di investimento iniziali (_up-front_), ideale per start-up.
- **Indipendenza dal Client:** Accesso universale via browser web.

#### Svantaggi e Rischi

- **Dipendenza dalla Rete:** Performance, disponibilità e costi dipendono dalla connessione Internet.
- **Governance e Controllo:** Mancanza di controllo diretto sull'infrastruttura sottostante.
- **Sicurezza e Privacy:** Delega a terzi della protezione dati; necessità di adempimento a normative stringenti come il GDPR europeo.
- **Disponibilità ed Eventi critici:** Nonostante gli SLA elevati, si registrano disservizi storici e recenti (es. blocco AWS del 2025 causato da una _race condition_ nel DNS di DynamoDB, con oltre 100 servizi fermi in 60 paesi).

### Data Center, Classificazione Tier e Impatto Ambientale

I Data Center sono strutture ad alto consumo energetico. La qualità costruttiva e l'affidabilità fisica sono classificate da **Uptime Institute** in quattro livelli (Tier):

- **Tier I:** Sistema singolo di alimentazione e raffreddamento (Disponibilità convenzionale >99,671%).
- **Tier II:** Ridondanza dei componenti fisici (UPS, generatori).
- **Tier III:** Manutenzione concorrente (riparazioni senza interrompere l'operatività IT).
- **Tier IV:** _Fault Tolerant_ (tolleranza ai guasti senza fermi, sistemi di alimentazione e raffreddamento completamente ridondati, disponibilità >99,995%).

## Edge Computing, Sistemi Pervasivi e Continuum IoT

Nel settore dell'Industrial IoT (IIoT), l'elaborazione centralizzata nel Cloud è affiancata dal paradigma **Edge Computing**, ovvero l'elaborazione dei dati in prossimità della fonte di generazione.

```
[ Dispositivo ] ---> [ Gateway ] ---> [ Edge ] ---> [ Cloud ]
 (Sensori/Attuatori) (Traduzione) (Latenza ms) (Storico/Modelli)
```

#### Vantaggi dell'Edge Computing

- **Riduzione delle Latenze:** Eliminazione dei tempi di transito verso il Cloud per il controllo di processo in tempo reale.
- **Operatività Locale e Continuità:** Il sistema continua a funzionare anche in caso di disconnessione dalla rete Internet.
- **Sicurezza e Privacy:** I dati sensibili vengono pre-filtrati localmente senza transitare sulla rete pubblica.
- **Efficienza Economica:** Riduzione drastica dei volumi di dati da trasferire e memorizzare a remoto.

### Il Continuum Cloud-Edge-Dispositivo

I dati previsionali indicano 21,1 miliardi di dispositivi connessi nel 2025 e 39 miliardi entro il 2030. La distribuzione delle tecnologie di connessione vede:

- **Breve raggio (56% del totale):** Wi-Fi (32%) e Bluetooth (24%).
- **Lungo raggio / Infrastrutturali:** Reti Cellulari (22%), LPWAN, cablate e altro (22%).

Poiché oltre la metà dei dispositivi non si collega direttamente ad Internet con protocollo IP, la catena di elaborazione prevede la progressiva riduzione e aggregazione del dato:

1. **Dispositivo:** Raccoglie misurazioni fisiche (es. sensore di vibrazione a mille campioni/sec). Ha vincoli stringenti di energia (batteria) e lo stato normale è il "sonno" (_disconnessione progettuale_).
2. **Gateway:** Traduce i protocolli locali in IP ed effettua una prima aggregazione.
3. **Edge:** Filtra i dati ed esegue decisioni in tempi di millisecondi.
4. **Cloud:** Riceve solo indicatori sintetici (es. un dato al minuto) per la memorizzazione storica e la ri-calibrazione dei modelli.

### Tipologie di Sistemi Distribuiti Pervasivi

- **Ubiquitous Computing Systems:** Sistemi in cui l'utente è costantemente immerso. Caratterizzati da: _Distribuzione_, _Interazione continua_, _Context Awareness_ (conoscenza di posizione, identità, tempo, attività), _Autonomia_ (self-management) e _Intelligenza_.
- **Mobile Computing Systems:** Dispositivi caratterizzati da mobilità fisica. Richiedono comunicazioni wireless, gestione dei cambi di posizione (_location changes_), meccanismi di _service discovery_ dinamici e sistemi di _routing_ dei messaggi adattivi.
- **Sensor Networks:** Reti composte da decine di migliaia di nodi miniaturizzati e fortemente limitati (_constrained_) in termini di calcolo, memoria ed energia.
- **Internet of Things (IoT):** Definita al MIT nel 1999 come la capacità dei computer di raccogliere dati sul mondo reale in modo autonomo, senza l'intervento umano, tramite RFID e _smart tag_.

## Sistemi Informativi Distribuiti: Transazioni ed EAI

I sistemi informativi distribuiti gestiscono l'accesso concorrente di più processi a risorse condivise evitando interferenze di stato.

### Il Salto Concettuale: Dal Lock alla Transazione

- **Lock (Mutua Esclusione):** Protegge un _singolo oggetto_ dall'accesso simultaneo di più thread (es. parola chiave `synchronized` in Java su un conto corrente).
- **Transazione:** Protegge un _invariante di stato_ che coinvolge _più oggetti_ o macchine diverse (es. il trasferimento di denaro tra due conti: il saldo totale deve rimanere invariato prima e dopo l'operazione).

### Le Proprietà ACID

Ogni transazione distribuita deve garantire quattro proprietà fondamentali:

- **Atomicità:** L'operazione è indivisibile dall'esterno (_tutto o niente_).
- **Consistenza:** Il sistema transita solo tra stati validi rispettando gli invarianti.
- **Isolamento:** Le transazioni concorrenti non interferiscono tra loro. Il criterio formale adottato è la **Serializzabilità** (il risultato globale equivale a una sequenza strettamente seriale delle medesime transazioni).
- **Durabilità:** Una volta completata (commit), le modifiche sono permanenti e resistono ai guasti di sistema.

### Transazioni Distribuite e Protocollo Two-Phase Commit (2PC)

Quando una transazione coinvolge database o risorse situate su nodi distanti (es. Nodo A e Nodo B), le decisioni locali devono essere coordinate da un **Coordinatore**:

![[Pasted image 20261006124338.png|400]]

- **Fase 1 (Voto):** Il coordinatore invia la richiesta `prepare`. Ciascun partecipante verifica la fattibilità e risponde `SI` o `NO`. Chi vota `SI` si vincola rigidamente e non può più abortire in autonomia.
- **Fase 2 (Decisione):** Se tutti i partecipanti votano `SI`, il coordinatore invia il comando di `commit`. Se anche un solo partecipante vota `NO`, viene inviato un comando di `abort`.

#### Criticità del Protocollo 2PC

1. **Natura Bloccante:** 2PC è strutturalmente un protocollo bloccante. Se il coordinatore fallisce dopo che i partecipanti hanno votato `SI`, questi rimangono bloccati a tempo indeterminato mantenendo i _lock_ sulle risorse fisiche.
2. **Latenza di Rete:** L'esecuzione su scala geografica comporta elevati tempi di _Round Trip Time_ (RTT, es. ~100 ms tra Europa e America), limitando drasticamente il _throughput_ massimo delle transazioni.

### Evoluzione dell'Enterprise Application Integration (EAI)

L'integrazione tra applicazioni aziendali eterogenee e sistemi _legacy_ si sviluppa attraverso quattro modalità fondamentali:

|Modalità|Accoppiamento|Vantaggi e Svantaggi|
|---|---|---|
|**Trasferimento di File**|Debole nel tempo, rigido nel formato|Semplice da implementare; soffre di alte latenze e problematiche di locking sui file.|
|**Database Condiviso**|Fortissimo|Apparentemente semplice, ma lo schema del DB diventa un'interfaccia pubblica immutabile e rischiosa.|
|**RPC / RMI**|Forte e Sincrono|Comunicazione diretta; il chiamante dipende strettamente dalla disponibilità istantanea del chiamato.|
|**Messaging (MOM)**|Debole nello spazio e nel tempo|Disaccoppia i componenti; rende tuttavia complesso il tracciamento e il _debugging_ del flusso globale.|

#### Passaggi Storici delle Architetture EAI

1. **Punto-a-Punto:** Collegamento diretto tra ogni singola applicazione. Non gestibile all'aumentare dei nodi, con un numero di connessioni pari a $\frac{N(N-1)}{2}$.
2. **Enterprise Service Bus (ESB):** Un hub centrale che gestisce la traduzione dei protocolli e l'instradamento dei messaggi. Pur semplificando le connessioni, costituisce un punto singolo di centralizzazione e un potenziale _bottleneck_.
3. **Architetture Moderne:** Adozione combinata di **API Gateway** basati su standard ReST/SOA per le interazioni sincrone, e sistemi di **Event Streaming** per i flussi asincroni. L'uso di log persistenti negli eventi consente di aggiungere nuovi consumatori senza modificare i produttori e di rileggere lo storico delle informazioni.


## Classificare per dimensioni e non per categorie

![[Pasted image 20261006130638.png]]

![[Pasted image 20261006131408.png]]

