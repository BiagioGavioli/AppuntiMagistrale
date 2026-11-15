### 1. Motivazioni e Ambiti Applicativi

Le due motivazioni principali alla base dei sistemi distribuiti sono la **condivisione delle risorse** e il **supporto alla collaborazione tra le persone** (sia per lavoro sia per svago).

| Ambito Applicativo                       | Esempi Principali                                                                                    |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Finanza e commercio**                  | eCommerce (Amazon, eBay), pagamenti online, banking e trading.                                       |
| **Società dell'informazione**            | Web e motori di ricerca (Google), ebook, Wikipedia, social networking (Meta, Instagram).             |
| **Industrie creative e intrattenimento** | Giochi online (MMOG), streaming di musica e film, contenuti generati dagli utenti (YouTube, TikTok). |
| **Sanità (Healthcare)**                  | E-Health, cartelle cliniche online, monitoraggio dei pazienti.                                       |
| **Istruzione (Education)**               | E-learning, ambienti di apprendimento virtuali, didattica a distanza.                                |
| **Trasporti e logistica**                | Sistemi GPS per il calcolo dei percorsi, servizi cartografici (Google Maps, Earth).                  |
| **Scienza**                              | Grid HPC come tecnologia abilitante per la collaborazione tra scienziati.                            |
| **Gestione ambientale**                  | Sensori per il monitoraggio ambientale (terremoti, alluvioni, tsunami).                              |
| **Industria 4.0 (e 5.0)**                | Tecnologie ICT come innovazione digitale per la manifattura.                                         |

---

### 2. Centralizzazione, Decentralizzazione e Distribuzione

Confrontando le tre topologie organizzative si distinguono chiaramente i rispettivi vincoli:

- **Sistema centralizzato:** non rappresenta necessariamente una cattiva scelta architetturale, poiché risulta intrinsecamente più semplice da realizzare e da gestire.
- **Sistema decentralizzato:** le risorse e i processi si trovano **necessariamente** su nodi separati.
- **Sistema distribuito:** le risorse e i processi sono **sufficientemente** distribuiti su nodi separati.

![[centralizzato_decentralizzato_distribuito.jpg]]

---

3. Le Tre Definizioni Classiche di Sistema Distribuito

La letteratura propone tre prospettive complementari:

1. **Definizione 1 — Tanenbaum, van Steen:** _"Un sistema distribuito è un gruppo di computer autonomi e indipendenti che appare ai propri utenti come un singolo sistema coerente."_
2. **Definizione 2 — Coulouris, et al.:** _"In a distributed system hardware or software components located at networked computers communicate and coordinate their actions only by passing messages."_ — definizione che tuttavia descrive in generale una rete di calcolatori.
3. **Definizione 3 — Leslie Lamport:** _"A distributed system is one in which the failure of a computer you didn’t even know existed, can render your own computer unusable."_

---

### 4. Conseguenze e Problemi Fondamentali

Dalle definizioni precedenti discendono direttamente tre problemi strutturali:

- **Concorrenza:** in ogni istante moltissime attività (gruppi di processi) possono trovarsi in esecuzione simultanea, anche in località differenti, tentando di accedere a risorse condivise5.
- **Nessun tempo globale:** non è possibile ottenere una sincronizzazione perfetta degli orologi di una moltitudine di macchine connesse in rete (Lamport).
- **Fallimenti indipendenti:** oltre al crash delle singole macchine, possono verificarsi guasti di rete; inoltre, una macchina isolata dalla rete può continuare a eseguire la propria computazione localmente5. In assenza di limiti temporali noti sui ritardi di comunicazione, **un nodo guasto e un nodo (o una rete) lento risultano indistinguibili dall'esterno**.

---

### 5. L'Assenza di Tempo Globale: Il Caso del Database Replicato

Per garantire tolleranza ai guasti e bassa latenza ai clienti, un conto corrente con saldo iniziale di **1000 €** viene replicato su due sedi (San Francisco e New York) che devono restare identiche6. Avvengono quasi simultaneamente due operazioni:

- **Operazione A (da San Francisco):** il cliente versa **100 €**.
- **Operazione B (da New York):** la banca accredita l'**1% di interessi**.

Ciascuna sede applica subito l'operazione locale e la propaga all'altra, ma i ritardi di propagazione in rete sono differenti:

| Replica                       | Ordine di Ricezione     | Calcolo Applicato     | Saldo Finale |
| ----------------------------- | ----------------------- | --------------------- | ------------ |
| **Replica 1 — San Francisco** | Riceve **A**, poi **B** | `(1000 + 100) × 1,01` | **1111 €**   |
| **Replica 2 — New York**      | Riceve **B**, poi **A** | `1000 × 1,01 + 100`   | **1110 €**   |

![[divergenza_database_replicato_senza_tempo_globale.jpg]]

- **Effetto critico:** le due copie **divergono in modo permanente**, pur senza alcun errore locale di calcolo o segnalazione di guasto, perché ciascuna replica ha eseguito le operazioni nell'ordine di arrivo.
- **Requisito reale:** non occorre stabilire un ordine "vero" assoluto (che in un sistema distribuito non è neppure definito), ma garantire che **tutte le repliche applichino le operazioni esattamente nello stesso ordine** (_multicast totalmente ordinato_).

---

### 6. I Limiti degli Orologi Fisici

Ogni nodo dispone di un proprio orologio hardware basato su un oscillatore al quarzo, caratterizzato da due grandezze8:

- **Scarto (****skew****):** la differenza istantanea fra le letture di due orologi, $C_1(t) - C_2(t)$.
- **Deriva (****drift****):** la differenza tra le rispettive velocità di avanzamento; per il quarzo vale circa $10^{-6}$ ($\approx 0,1\text{ s}$ al giorno), rappresentando la causa che fa crescere progressivamente lo scarto.

I protocolli di sincronizzazione attenuano il fenomeno ma non lo eliminano:

- **NTP (Network Time Protocol):** stima l'offset sfruttando il _Round-Trip Time_ (RTT) del messaggio e assumendo percorsi simmetrici tra andata e ritorno, ipotesi violata su WAN asimmetriche; l'errore tipico è di alcuni millisecondi in LAN e decine di millisecondi su Internet8.
- **PTP (**Precision Time Protocol):** esegue la marcatura temporale direttamente nell'hardware di rete raggiungendo precisioni nell'ordine dei microsecondi, ma è applicabile solo in ambito locale con infrastruttura dedicata.

>[!important] Incertezza Irriducibile Per calcolare l'offset esatto occorrerebbe conoscere il ritardo esatto del singolo messaggio, cosa impossibile; con un solo scambio l'offset resta confinato in un intervallo ampio quanto l'RTT. Di conseguenza, **una marca temporale fisica non consente di stabilire con certezza quale di due eventi su nodi diversi sia avvenuto prima**. Per ordinare gli eventi di un sistema distribuito il tempo fisico non serve (Lamport, 1978).

---

### 7. La Relazione "Accaduto Prima" (_Happened-Before_, Lamport 1978)

Ciò che conta in un sistema distribuito non è _quando_ accade un evento, ma **quali eventi possono averne influenzati altri**10. La relazione $\rightarrow$ (_happened-before_) è definita da tre regole10:

1. Se $\alpha$ e $\beta$ appartengono allo stesso processo e $\alpha$ precede $\beta$ nell'esecuzione locale, allora $\alpha \rightarrow \beta$10.
2. Se $\alpha$ è l'invio di un messaggio e $\beta$ è la sua ricezione, allora $\alpha \rightarrow \beta$.
3. **Proprietà transitiva:** se $\alpha \rightarrow \beta$ e $\beta \rightarrow \gamma$, allora $\alpha \rightarrow \gamma$.

Se non vale né $\alpha \rightarrow \beta$ né $\beta \rightarrow \alpha$, i due eventi sono **concorrenti (**$\alpha \parallel \beta$**)** e nessuno dei due può aver influenzato l'altro10. La relazione $\rightarrow$ definisce pertanto un **ordinamento parziale** e non totale, poiché non tutte le coppie di eventi sono confrontabili.

---

### 8. Orologi Logici di Lamport

Ogni processo $P_i$ mantiene un contatore logico locale $C_i$ inizializzato a $0$, senza alcun contatore globale:

1. Prima di ogni evento locale (incluso l'invio di un messaggio), $P_i$ incrementa: $C_i := C_i + 1$.
2. Ogni messaggio inviato trasporta con sé il valore corrente del contatore del mittente: $t = C_i$.
3. Alla ricezione di un messaggio con marca $t$, il destinatario $P_j$ aggiorna il proprio contatore: $C_j := \max(C_j, t) + 1$.

![[orologi_logici_lamport_happened_before.jpg]]

- **Proprietà fondamentale:** vale sempre $a \rightarrow b \implies C(a) < C(b)$, ma **non vale il viceversa** (ad esempio $C_2(c) = 1 < C_1(b) = 2$, eppure $c$ e $b$ sono concorrenti).
- **Ordine totale tramite ID di processo:** poiché gli orologi di Lamport non impediscono valori identici su processi distinti (come gli eventi $a, c, f$ tutti a tempo $1$), per imporre un ordine totale si affianca al contatore l'identificatore univoco del processo, $(C_i, P_i)$, secondo una regola di ordinamento condivisa da tutti i processi.

---

### 9. Applicazioni Pratiche delle Marche Logiche

#### A. Multicast Totalmente Ordinato (Database Bancario)

Per far sì che tutte le repliche applichino le operazioni non commutative nello stesso identico ordine usando solo marche logiche:

1. Ogni operazione viene inviata in **multicast** a tutte le repliche (mittente incluso), marcata con $(C_i, P_i)$ dell'evento di invio.
2. Chi riceve l'operazione la inserisce in una **coda locale ordinata per marca crescente** e invia a tutti un riscontro (`ACK`), anch'esso marcato.
3. Un'operazione viene eseguita solo quando raggiunge la **testa della coda** ed è stata confermata (`ACK`) da **tutte** le altre repliche.

Nel caso di parità sul contatore — ad esempio **A** con marca `(3, P1)` e **B** con marca `(3, P2)` — il confronto sugli ID stabilisce `(3, P1) < (3, P2)` su **entrambe** le repliche, che applicheranno prima A e poi B ottenendo entrambe `1111 €`.

- **Ipotesi e limiti:** richiede canali affidabili con consegna ordinata (FIFO) tra ogni coppia di nodi e **nessun nodo guasto**; se una replica smette di rispondere gli `ACK` non arrivano e l'intero sistema si blocca (privilegia la **consistenza** a scapito della disponibilità). L'ordinamento totale è necessario solo per operazioni **non commutative** (con sole somme l'ordine sarebbe irrilevante).

#### B. Mutua Esclusione Distribuita

Più nodi si contendono l'accesso esclusivo a una risorsa condivisa senza alcun arbitro centrale, mantenendo ciascuno una coda locale ordinata per $(C_i, P_i)$:

1. **Richiesta:** $P_i$ incrementa $C_i$, inserisce `REQUEST(Ci, Pi)` nella propria coda e la invia a tutti16.
2. **Ricezione:** ogni altro nodo inserisce la richiesta nella propria coda secondo la marca e risponde con `REPLY`.
3. **Ingresso:** un nodo entra nella sezione critica quando la propria richiesta è in testa alla coda **e** ha ricevuto la `REPLY` da tutti gli altri nodi.
4. **Uscita:** rimuove la richiesta dalla propria coda e invia `RELEASE` a tutti affinché la rimuovano dalle loro code.
5. **Proprietà:** garantisce mutua esclusione, assenza di deadlock e assenza di attesa indefinita17.
6. **Costi e limiti:** richiede $3(N - 1)$ **messaggi** per ogni accesso critico, la conoscenza globale di tutti i nodi, canali affidabili e ordinati, e **non tollera guasti** (un singolo nodo bloccato che non invia la propria `REPLY` blocca tutti i partecipanti).

## Obiettivi
### **1. Dal Sistema Fisico all'Astrazione Logica e Ruolo del Middleware**

Per gestire efficacemente l'eterogeneità e la complessità delle infrastrutture reali, si passa dalla visione del **sistema fisico** (macchine e reti diverse) a una sua modellazione e **astrazione logica**.

- **Il ruolo del Middleware:** lo strato di _middleware_ si estende trasversalmente su molte macchine (anche eterogenee, ciascuna con il proprio hardware e sistema operativo locale) e presenta alle applicazioni **un'unica interfaccia uniforme**.
- **Analogia fondamentale:** il middleware svolge nei sistemi distribuiti **lo stesso ruolo che il sistema operativo svolge nei singoli calcolatori**.

#### **Funzioni Svolte dal Middleware**

Portare le funzionalità trasversali nello strato di middleware semplifica notevolmente lo sviluppo delle applicazioni:

- Gestione delle risorse.
- Supporto alla comunicazione tra i processi (_IPC_).
- Fornitura di servizi per la sicurezza.
- Servizi di _accounting_.
- Gestione (o mascheramento) dei guasti e ripristino dai guasti.

![[astrazione_middleware_sistema_distribuito.jpg]]

---

### **2. Quadro Generale degli Obiettivi di Progetto**

Un sistema distribuito viene progettato perseguendo otto obiettivi principali:

| Obiettivo Principale              | Descrizione Sintetica                                                                                      |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Condivisione di risorse**       | Condividere risorse fisiche o logiche e supportare la collaborazione tra utenti.                           |
| **Apertura (** **Openness** **)** | Comporre il sistema con componenti facilmente riutilizzabili o integrabili in altri sistemi.               |
| **Trasparenza**                   | Facilitare il lavoro di utenti e programmatori nascondendo la complessità distributiva tramite astrazione. |
| **Scalabilità**                   | Permettere al sistema di crescere e adattarsi all'aumento di scala senza degrado.                          |
| **Accessibilità delle risorse**   | Rendere le risorse remote accessibili in modo semplice ed efficiente.                                      |
| **Sicurezza**                     | Garantire autenticazione, autorizzazione, integrità, privacy, disponibilità e paternità (_non ripudio_).   |
| **Mobilità**                      | Supportare la mobilità in tutte le sue forme: di **utenti**, di **terminali** e di **applicazioni**.       |
| **Nascondere l'eterogeneità**     | Evitare che la grande varietà hardware e software impedisca la cooperazione e la comunicazione.            |

---

### **3. Obiettivo Apertura (_Openness_)**

Un sistema si dice **aperto** quando i suoi componenti possono essere utilizzati facilmente da terzi o integrati in altri sistemi, abilitando **interoperabilità**, **composizione** ed **estensibilità**.

- **Standard condivisi:** per raggiungere l'apertura occorre definire standard che fissino con precisione la **sintassi** e la **semantica** del servizio offerto da ogni componente.
- **IDL (** **Interface Definition Language** **):** la specifica dell'interfaccia di servizio tramite IDL deve possedere due proprietà essenziali:
    1. **Completa:** ogni aspetto necessario all'utilizzo deve essere specificato chiaramente.
    2. **Neutrale:** non deve vincolarsi a una singola tecnologia, linguaggio o fornitore.
- **Risultato architetturale:** specifiche complete e neutrali garantiscono **interoperabilità** e **portabilità**.

---

### **4. Obiettivo Trasparenza: Forme e Limiti**

Un sistema distribuito appare agli utenti come un unico sistema di elaborazione coerente perché maschera la separazione fisica dei propri componenti.

#### **Le 8 Forme di Trasparenza**

| Tipo di Trasparenza | Che Cosa Nasconde                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------- |
| **Accesso**         | Consente di accedere a risorse locali o remote usando esattamente le stesse operazioni.                 |
| **Locazione**       | Permette di utilizzare le risorse senza dover sapere dove risiedano fisicamente.                        |
| **Concorrenza**     | Permette a più processi di operare senza interferenze reciproche anche accedendo a risorse condivise.   |
| **Replicazione**    | Nasconde all'utente l'esistenza di più copie replicate della stessa risorsa.                            |
| **Guasti**          | Maschera all'utente e alle applicazioni il verificarsi di determinati guasti.                           |
| **Mobilità**        | Consente lo spostamento di risorse o utenti senza alterare la fruizione del servizio.                   |
| **Performance**     | Consente di potenziare o riconfigurare il sistema per migliorare le prestazioni in modo invisibile.     |
| **Scalabilità**     | Permette al sistema di espandersi in scala senza dover modificare la propria struttura o gli algoritmi. |

> [!warning] La Trasparenza Totale Va Sempre Perseguita? **No, va valutata caso per caso.** In diversi contesti è preferibile **esporre** all'applicazione o all'utente un certo grado di distribuzione[7]:

- **Servizi** **location-aware** **:** ad esempio per individuare amici o risorse fisicamente vicine.
- **Fusi orari diversi (** **Time Zone** **):** quando si interagisce con utenti distribuiti geograficamente.
- **Feedback su guasti o ritardi:** per far comprendere all'utente cosa sta accadendo e quali azioni compiere (ad esempio quando un server remoto non risponde per molto tempo).

![[trasparenza_tipi_e_limiti_distribuiti.jpg]]

---

### **5. Obiettivo Scalabilità: Le 3 Direzioni**

Un sistema distribuito deve poter scalare lungo almeno **tre dimensioni distinte**:

#### **A. Scalabilità Dimensionale**

Capacità di aggiungere utenti e risorse al sistema senza subire perdite significative di prestazioni.

- **Il nemico principale è la centralizzazione**, che introduce colli di bottiglia in tre ambiti:
    - **Servizi centralizzati:** un unico server per tutti gli utenti (es. server bancario).
    - **Dati centralizzati:** un solo database globale (es. elenco telefonico unico).
    - **Algoritmi centralizzati:** ad esempio un algoritmo di routing che pretenda di conoscere il carico di tutti i link della rete per decidere ogni percorso.
- **Perché esistono punti di centralizzazione:** spesso derivano da evoluzione storica, semplicità realizzativa o maggiore efficienza iniziale (quando non si prevedeva che il sistema crescesse).
- **Problemi specifici degli algoritmi centralizzati:** tutte le informazioni devono convergere in un unico punto, rischiando di sovraccaricare la rete; inoltre durante il tragitto i dati possono perdere validità o alcuni nodi possono guastarsi, e non è possibile assumere una sincronizzazione globale dei clock (Lamport). Per questo nei sistemi distribuiti si adottano spesso soluzioni **decentralizzate** basate sulla conoscenza limitata ai nodi vicini.

#### **B. Scalabilità Geografica**

Capacità di far cooperare utenti e risorse situati in aree lontane del mondo senza che i tempi di comunicazione causino malfunzionamenti.

- **L'errore tipico di progettazione:** sviluppare e testare un sistema in **LAN** e portarlo poi a operare su **WAN**.

```
  Ordini di grandezza delle latenze:
  Accesso in RAM:     ~ 100 ns
  Accesso su SSD:     ~ 100 µs
  RTT in Datacenter:  &lt; 1 ms
  RTT Ferrara – USA:  ~ 90 ms  (limite fisico invalicabile: velocità della luce nella fibra)
```

_(Valori indicativi di riferimento dai lucidi_*)*

| Aspetto di Rete            | Scenario LAN                            | Scenario WAN                                                          |
| -------------------------- | --------------------------------------- | --------------------------------------------------------------------- |
| **Comunicazione sincrona** | Molto usata grazie alle latenze minime. | Problematica per gli elevati tempi di attesa.                         |
| **Affidabilità**           | Molto alta.                             | Possibili perdite di messaggi e guasti di host o router.              |
| **Schemi Broadcast**       | Convenienti (es. protocollo ARP).       | Impraticabili su larga scala (pone il problema del _service lookup_). |

#### **C. Scalabilità Amministrativa**

Capacità di mantenere gestibile il sistema anche quando coinvolge organizzazioni differenti e indipendenti.

- Gli aspetti amministrativi e organizzativi rappresentano **i nemici più difficili della scalabilità**.
- **Ostacoli principali:** vincoli **tecnologici** (scelta di tecnologie chiuse da parte di un'organizzazione) e vincoli **organizzativi** (soprattutto legati alle politiche di sicurezza).
- **Soluzioni adottate:** introduzione di **domini amministrativi** e **relazioni di fiducia** (_trust_).

---

### **6. Tecniche per Migliorare la Scalabilità**

Oltre al semplice potenziamento hardware di CPU, memoria e rete (soluzione intrinsecamente limitata), la progettazione prevede quattro strategie architetturali:

1. **Evitare punti di centralizzazione** ovunque possibile.
2. **Nascondere la latenza di comunicazione:**

- Adottare schemi di **comunicazione asincrona**.
- Impiegare modelli **fat-client** che spostano elaborazione lato client (es. applicazioni Web con Ajax / JavaScript).

1. **Partizionamento e distribuzione:** scomporre un singolo componente centralizzato dividendone le parti su più nodi distinti (come nel caso del **DNS** o del **Web**).
2. **Replica (e Caching):** allocare copie di componenti o dati su più nodi per incrementare prestazioni e tolleranza ai guasti. _Problema risultante:_ la replica e il caching introducono la complessità di dover **garantire la consistenza** tra le copie.

![[scalabilita_tre_direzioni_tecniche_v2.jpg]]

---

### **7. Evoluzione dei Sistemi Distribuiti ed Errori Comuni**

#### **Evoluzione Storica delle Sfide Progettuali**

| Caratteristica                 | Sistemi Iniziali (_Early_)                       | Scala Internet (_Internet-scale_)                           | Sistemi Contemporanei (_Contemporary_)                                            |
| ------------------------------ | ------------------------------------------------ | ----------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Scala**                      | Piccola                                          | Grande                                                      | Ultra-grande                                                                      |
| **Eterogeneità**               | Limitata (configurazioni relativamente omogenee) | Significativa (piattaforme, linguaggi e middleware diversi) | Nuove dimensioni incluse, con stili architetturali radicalmente diversi           |
| **Apertura**                   | Non prioritaria                                  | Priorità rilevante, con introduzione di molti standard      | Sfida di ricerca aperta: gli standard esistenti non bastano per sistemi complessi |
| **Qualità del Servizio (QoS)** | Agli esordi                                      | Priorità rilevante, con ampia gamma di servizi              | Sfida di ricerca aperta: i servizi esistenti non coprono sistemi così complessi   |

#### **Errori Comuni da Evitare (Assunzioni Errate)**

Trasportare nel mondo distribuito le assunzioni valide in ambito locale porta a errori gravi di progettazione. 
È errato assumere che:
- La rete sia affidabile.
- La rete sia sicura.
- La rete e i sistemi siano omogenei.
- La topologia non cambi.
- La latenza sia zero.
- L'ampiezza di banda sia infinita.
- Il costo di trasporto sia zero.
- Ci sia un solo amministratore.
- Il Cloud sia sempre disponibile.
- Le dipendenze siano solo quelle visibili.
## Tipi di Sistemi Distribuiti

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

> [!note] L'era Exascale e il problema energetico Oggi l'HPC ha superato la soglia _Exascale_ ($10^{18}$ operazioni in virgola mobile al secondo). Il vincolo principale nella progettazione di queste macchine è diventata l'**energia**: per l'efficienza e la dissipazione si usa sempre più spesso il raffreddamento a liquido.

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
    

> [!info] Obiettivo Centrale del Middleware Grid Lo scopo primario del middleware Grid è fornire astrazioni di alto livello per offrire all'utente una piattaforma di elaborazione **uniforme e omogenea**, nascondendo completamente il fatto che si basi su risorse fisiche eterogenee e lontane geograficamente.

**Architettura a livelli di un Middleware Grid** Per gestire questa complessità, l'architettura del middleware è strutturata in livelli (layers):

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

|**Tipologia**|**Descrizione**|**Esempi**|
|---|---|---|
|**IaaS (Infrastructure-as-a-Service)**|Un completo sistema di elaborazione hardware disponibile via Internet, tipicamente sotto forma di macchina virtuale.|Amazon EC2, Azure VM.|
|**PaaS (Platform-as-a-Service)**|Una piattaforma chiavi in mano che fornisce un ambiente di sviluppo e di supporto per l'esecuzione di applicazioni.|Google App Engine, Microsoft Azure App Service, Heroku.|
|**SaaS (Software-as-a-Service)**|Applicazioni finali complete, accessibili e utilizzabili direttamente via rete dall'utente.|Google Apps, Microsoft Office 365, Salesforce.|

> [!note] Il compromesso del controllo (Governance) N.B. Il livello di controllo da parte dell'utente diminuisce man mano che si sale da IaaS verso SaaS. Ogni gradino della piramide sposta una grossa porzione di responsabilità e gestione dell'infrastruttura dall'utente al provider del servizio. Questo spostamento di responsabilità ha ovviamente i suoi pro e i suoi contro (es. comodità contro vendor lock-in e dipendenza).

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

|**Tier Data Center**|**Caratteristiche Principali**|**Disponibilità**|
|---|---|---|
|**Tier I**|Un singolo sistema di alimentazione e raffreddamento con singoli componenti.|Disponibilità di servizio superiore al 99.671%.|
|**Tier II**|Ridondanza dei componenti (UPS, generatori, raffreddamento).|-|
|**Tier III**|Manutenzione senza fermarsi: qualsiasi componente dell'infrastruttura può essere sottoposto a manutenzione senza interrompere il funzionamento dell'IT.|-|
|**Tier IV**|Fault Tolerant (guasto senza fermarsi). Sistema di alimentazione e raffreddamento ridondato.|Disponibilità di servizio superiore al 99.995%.|

> [!warning] Il problema energetico (Sostenibilità) Ovviamente la gestione di queste infrastrutture enormi e ridondate crea grandi problemi a livello di consumi energetici. Per questo motivo vengono create e gestite normative apposite per i Data Center (come la _Energy Efficiency Directive_ europea, che impone limiti e la comunicazione periodica sull'efficienza).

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

Nei sistemi pervasivi, le scelte di progettazione cambiano rispetto ai sistemi classici2:

- **Capacità di adattamento al contesto (Context Adaptation):** I dispositivi e le applicazioni devono saper reagire autonomamente ai cambiamenti ambientali e di rete (come la perdita della connessione).
- **Composizione ad hoc:** Facilità di configurazione per consentire l'uso dinamico di dispositivi e sensori da parte di utenti e contesti applicativi differenti.
- **Condivisione come default:** I dati rilevati da sensori e dispositivi periferici sono pensati per essere condivisi nativamente tra più componenti.
- **Trasparenza vs Context Awareness:** La trasparenza totale (nascondere la localizzazione o la distribuzione) non è sempre un obiettivo desiderabile; al contrario, il sistema deve essere consapevole del contesto (_context-aware_) per operare al meglio.

---

### Tipologie di Sistemi Pervasivi

1. Ubiquitous Computing Systems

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

2. Mobile Computing Systems

Sistemi focalizzati sulla mobilità fisica dei nodi. Introducono sfide architetturali specifiche:

- **Comunicazione Wireless:** Utilizzo di canali trasmissivi senza fili, intrinsecamente soggetti a variabilità di segnale.
- **Location Changes:** I nodi si muovono ed entrano o escono continuamente dalla portata del sistema.
- **Service Discovery:** Meccanismi dinamici per consentire ai nodi mobili di individuare le risorse e i servizi erogati nel dominio in cui si trovano.
- **Routing dei messaggi:** Algoritmi capaci di garantire la consegna dei dati con una topologia di rete in continuo mutamento.

3. Sensor Networks (WSN)

Reti composte da decine di migliaia di nodi (sensori ed eventualmente attuatori) nate grazie alla miniaturizzazione dei componenti.

>[!warning] Vincoli dei Nodi (Constrained Devices) I nodi delle Sensor Network sono fortemente limitati (_constrained_) in termini di **potenza di calcolo**, **capacità di comunicazione** e **autonomia energetica** (spesso alimentati a batteria). Questo richiede middleware e protocolli progettati ad hoc per massimizzare l'efficienza.

4. Internet of Things (IoT) e Continuum Cloud–Edge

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

Dal Lock alla Transazione Distribuita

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

Matrice Comparativa dei Sistemi Distribuiti

| Tipologia Sistema       | Scala Geografica | Dominio Amministrativo   | Eterogeneità Nodi | Dinamicità (Churn) | Accoppiamento       | Requisito Dominante       |
| ----------------------- | ---------------- | ------------------------ | ----------------- | ------------------ | ------------------- | ------------------------- |
| **Cluster HPC**         | Sala macchine    | 1 dominio                | Minima            | Statica            | Fortissimo          | Throughput                |
| **Grid Computing**      | Globale          | Molte organizzazioni     | Alta              | Media              | Debole              | Throughput e condivisione |
| **Cloud Computing**     | Globale          | 1 provider, multi-tenant | Media             | Elastica           | Variabile           | Elasticità e costo        |
| **AI Factory**          | Data Center      | 1 dominio                | Minima            | Statica            | Fortissimo          | Throughput ed energia     |
| **Sistemi Informativi** | Aziendale        | Pochi domini             | Alta (legacy)     | Bassa              | Forte (transazioni) | Consistenza               |
| **Edge / IoT**          | Capillare        | Molti domini frammentati | Estrema           | Alta               | Debole              | Autonomia e latenza       |
| **Peer-to-Peer (P2P)**  | Globale          | Nessun dominio           | Alta              | Altissima          | Nullo               |                           |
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

> [!note] Indipendenza delle Scelte Si sceglie _una_ architettura software e *un'*architettura di sistema; non si tratta di un'alternativa mutualmente esclusiva. La scelta dell'architettura di sistema comporta compensazioni (_trade-off_) in termini di latenza di rete, consumo di banda e tolleranza ai guasti.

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

- **Thin Client:** La macchina client esegue unicamente l'interfaccia utente, lasciando logica ed elborazione dati al server.
- **Fat Client:** Il client si fa carico anche della logica applicativa e di parte dell'elaborazione. Le _Rich Internet Applications (RIA)_ usano il modello Fat Client per migliorare l'interattività e mascherare la latenza di rete.
![[Pasted image 20261009142312.png]]
#### **Decomposizione a Tier e Distribuzione**
L'architettura **2-tier** è la forma classica di partizionamento Client/Server in cui il sistema è distribuito su **due sole macchine fisiche**:

- **Client:** Esegue l'interfaccia utente (e facoltativamente parte della logica applicativa).
- **Server:** Esegue la gestione dei dati ed eventualmente la logica applicativa residua.

>[!info] Varianti di 2-Tier Un'architettura 2-tier può variare lungo tutto lo spettro da Thin a Fat Client a seconda di dove viene tracciata la linea di separazione:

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

### Modelli di Processo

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

### Paradigmi di Comunicazione

Nei sistemi distribuiti ad ambiente locale, i processi cooperano e si sincronizzano esclusivamente mediante lo **scambio di messaggi**.

- **Messaggio:** Unità di dati composta da un **header** (a lunghezza fissa con metadati di controllo e indirizzamento) e da un **corpo** (_payload_, a dimensione variabile) inviato da un mittente a uno o più destinatari.

Le primitive di comunicazione si collocano a vari livelli di astrazione: dalle **socket** (basso livello IPC), all'**invocazione remota** (RPC/RMI), fino alla **comunicazione indiretta** (MOM, Spazi di Tuple) e alle **transazioni distribuite**. In tutti i casi sorge la necessità di registrare i processi presso un **servizio di nomi** per consentire il rendez-vous iniziale.

---

#### 1. Dimensioni Fondamentali di Classificazione

I modelli di comunicazione si classificano analizzando due dimensioni ortogonali tra loro3:

1. **Designazione dei processi comunicanti:** Come mittente e destinatario si identificano e si associano.
2. **Tipo di sincronizzazione:** Quali vincoli temporali e semantici legano le azioni di mittente e destinatario.

---

#### 2. Designazione dei Processi
![[designazione_processi_comunicazione 2.jpg]]

#### A. Schemi Diretti Simmetrici

Mittente e destinatario devono **conoscersi reciprocamente per nome/identificativo**3:

- Mittente: `send(ProcessoDestinatario, messaggio)`
- Destinatario: `receive(ProcessoMittente, messaggio)`

>[!example] Esempio Unix: Scambio messaggi tramite Pipe anonima Due processi condividono per via gerarchica (ereditata con la `fork`) un canale di comunicazione nel kernel. Entrambi sanno con chi stanno parlando grazie alla parentela del processo:

```
int fd[2];
if (pipe(fd) < 0) { exit(1); }

if ((pid = fork()) == 0) { /* Processo Figlio */
    close(fd); /* Chiude lettura */
    write(fd[1], buffer, length); /* Scrive verso il padre */
    exit(0);
} else { /* Processo Padre */
    close(fd[1]); /* Chiude scrittura */
    read(fd, buffer, length); /* Legge dal figlio */
    exit(0);
}
```

#### B. Schemi Diretti Asimmetrici

Il mittente conosce esplicitamente l'identità del destinatario, ma il destinatario riceve messaggi da **chiunque**:

- Mittente: `send(ProcessoDestinatario, messaggio)`
- Destinatario: `receive(AnyProcess, messaggio)`

>[!example] Esempio Unix: Client/Server con Socket Stream (TCP)
>
>- Il **Client** conosce indirizzo IP e porta del server per invocare la `connect()`.
>- Il **Server** esegue `bind()`, `listen()` e si mette in attesa passiva sulla `accept()`. Non sa in anticipo quale client si collegherà; quando arriva una connessione, la `accept()` restituisce un nuovo socket descriptor (`ns` o `nuovo_sd`) dedicato alla sessione.
>- A seconda della gestione del nuovo descrittore si realizza un **Server Sequenziale** (gestisce il client nel ciclo principale) o un **Server Concorrente Multi-processo** (il padre delega a un figlio generato con `fork()` l'uso di `ns`).

#### C. Schemi Indiretti

Nessuno dei due processi nomina l'altro: entrambi fanno riferimento a una terza entità intermedia (chiamata **mailbox**, **coda** o **canale**) che esiste indipendentemente da loro e sopravvive ad entrambi:

- Mittente: `send(mailbox, messaggio)`
- Destinatario: `receive(mailbox, messaggio)`

---

### 3. Disaccoppiamento Spaziale e Temporale

Gli schemi indiretti consentono di realizzare due forme indipendenti di disaccoppiamento7:

- **Disaccoppiamento Spaziale (Referenziale):** Mittente e destinatario comunicano senza conoscere l'indirizzo o l'identità fisica della controparte.
- **Disaccoppiamento Temporale:** Mittente e destinatario possono comunicare senza essere contemporaneamente attivi o connessi.

>[!important] La Regola Fondamentale del Middleware
>
>- **Per il disaccoppiamento spaziale basta un livello che INSTRADA**.
>- **Per il disaccoppiamento temporale serve un livello che MEMORIZZA**.

Il Passo Minimo: Confronto tra Pipe, FIFO e Mailbox

| Proprietà                      | Pipe Anonima                                  | FIFO (Pipe con nome)                                                                                        | Mailbox / Coda                                              |
| ------------------------------ | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **Come ci si trova**           | Ereditata tramite `fork` (parentela stretta). | Nome registrato nel File System.                                                                            | Nome logico gestito dal Middleware.                         |
| **Disaccoppiamento Spaziale**  | **No** (si conoscono per costruzione).        | **Sì** (nessuno nomina l'altro, entrambi aprono lo stesso file).                                            | **Sì** (entrambi puntano alla coda).                        |
| **Disaccoppiamento Temporale** | **No**.                                       | **No** (devono essere contemporaneamente attivi).                                                           | **Sì** (il messaggio attende nella coda).                   |
| **Livello Intermedio**         | Canale ereditato nel kernel.                  | **Instrada:** fa incontrare i processi (l'apertura si blocca finché non c'è l'altro; `ls` dà dimensione 0). | **Memorizza:** conserva i messaggi su supporto persistente. |

#### Matrice dei Possibili Casi di Accoppiamento

|                            | Accoppiati nel Tempo                                                                                         | Disaccoppiati nel Tempo                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| Accoppiati nello Spazio    | RPC, Socket TCP, Pipe anonima, Telefonata classica                                                           | Mailbox proprietaria, Posta Elettronica (Email)           |
| Disaccoppiati nello Spazio | Multicast IP, Bus di Eventi, FIFO (Pipe con nome) (Chi non è in ascolto in quell'istante perde il messaggio) | Publish/Subscribe con persistenza, Spazi di Tuple (Linda) |

>[!example] Esempio di Sistema Indiretto: Lo Spazio di Tuple (Tuple Space) Introdotto dal linguaggio **Linda** (e ripreso da _JavaSpaces_), è un'astrazione di memoria condivisa distribuita basata su relazioni associative:

- Una tupla è un insieme strutturato di attributi e valori: `{mittente, destinatario, corpo}`, es. `{"Antonio", "Cesare", "msg1"}`1213.
- **Primitive:**
    - `Out(tupla)`: Inserisce una nuova tupla nello spazio.
    - `Read(pattern)`: Cerca e legge una tupla corrispondente al pattern senza rimuoverla.
    - `In(pattern)`: Estrae (_take_) la tupla dallo spazio rimuovendola; se non ci sono tuple corrispondenti, il processo chiamante si sospende in attesa.

---

#### 4. Sincronizzazione: Comunicazione Sincrona vs Asincrona

![[sincronizzazione_comunicazione_schemi.jpg]]

- **Comunicazione Sincrona:** L'azione comporta **l'attesa del completamento** della primitiva.
    - _Sincronizzazione alla consegna:_ Il mittente attende finché il messaggio non è stato recapitato al processo destinatario.
    - _Sincronizzazione estesa (Rendez-vous):_ Il mittente attende fino al **completamento del servizio** e alla ricezione della risposta (tipico di RPC/RMI o CSP).
- **Comunicazione Asincrona:** Il mittente affida il messaggio al middleware e **riprende immediatamente l'esecuzione** senza attendere alcun riscontro dal destinatario né aspettare un risultato.

>[!example] Esempio Unix: Socket Asincrone Guidate dai Segnali Rendere asincrona la comunicazione a basso livello introduce grande complessità applicativa1516:

```
signal(SIGIO, io_handler); /* Installa l'handler per I/O asincrono */

ds = socket(AF_INET, SOCK_DGRAM, 0);
bind(ds, &myaddr, sizeof(myaddr));
set_up_async(ds); /* Rende la socket asincrona via F_SETFL / O_ASYNC */

ss = socket(AF_INET, SOCK_STREAM, 0);
bind(ss, &myaddr, sizeof(myaddr));
set_up_async(ss);
listen(ss, 5);

for (;;) { pause(); } /* Il processo fa altro o dorme, risvegliato dal segnale */

void io_handler() {
    /* Deve analizzare con select() chi ha generato l'evento tra ds e ss */
    select(max + 1, &readmask, NULL, NULL, &timeout);
    if (FD_ISSET(ds, &readmask)) { recvfrom(ds, buf, ...); }
    if (FD_ISSET(ss, &readmask)) { newsock = accept(ss, ...); }
}
```

---

### 5. Sincronicità vs Blocco: Le 4 Combinazioni

Spesso si confondono "sincrono" e "bloccante". Si tratta invece di concetti distinti17:

- **Sincronicità (Proprietà Semantica di Sistema):** Quando l'operazione di invio termina, il mittente sa qualcosa sullo stato del destinatario?
- **Blocco (Decisione Locale di Processo):** La funzione restituisce il controllo subito o sospende il thread finché il buffer applicativo non è riutilizzabile?

| Combinazione                | Significato Operativo                                                                                                  | Esempio di Vita Reale                                                                                                                         | Esempio Tecnico nel Software                                                                                                |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Sincrona Bloccante**      | Il mittente si ferma finché il destinatario non ha ricevuto o risposto.                                                | **La telefonata:** chiamo, aspetto che l'altro risponda e parlo.                                                                              | **RPC / RMI**, richiesta HTTP/Socket con attesa della risposta.                                                             |
| **Sincrona Non Bloccante**  | La chiamata ritorna subito, ma l'applicazione riceverà una notifica/attesa differita sull'esito della consegna.        | **Raccomandata con ricevuta di ritorno:** non aspetto il postino, ma riceverò la ricevuta che attesta la consegna.                            | **Future / Promise / async-await:** la funzione ritorna subito un oggetto promessa; il risultato si ritira successivamente. |
| **Asincrona Non Bloccante** | Invio immediato senza attesa e senza alcuna informazione sul recapito.                                                 | **Imbucare una lettera ordinaria:** imbucata nella cassetta, nessuna attesa e nessuna notizia.                                                | `sendto()` su **UDP**, socket configurate con flag non-bloccante, `MPI_Isend`.                                              |
| **Asincrona Bloccante**     | Il processo si sospende localmente per consegnare i dati al middleware, ma ignora se e quando il destinatario leggerà. | **Portare un pacco allo sportello postale:** faccio la fila e aspetto allo sportello, ma so solo che l'impiegato ha preso in carico il pacco. | **write()** **su socket TCP bloccante**.                                                                                    |

>[!warning] La Trappola della `write()` su Socket TCP Quando una chiamata `write()` o `send()` su socket TCP si sblocca e ritorna con successo, **i byte sono stati semplicemente copiati nel buffer del kernel/middleware locale**! Non significa che i dati siano partiti sul cavo, né che siano arrivati a destinazione, né che l'applicazione remota abbia eseguito la propria `read()`. Per questo motivo è una **asincrona bloccante**.

---

### 6. Bufferizzazione e Gestione della Memoria

![[bufferizzazione_memoria_comunicazione.jpg]]

La gestione dei buffer influenza direttamente il grado di autonomia temporale:

- **Buffer Applicativo:** Area di memoria allocata dall'applicazione per preparare o leggere il messaggio.
    - _Domanda chiave:_ **"Quando posso riutilizzarlo?"** (appena la primitiva bloccante ritorna o la non-bloccante segnala il completamento).
- **Buffer di Sistema:** Code gestite dal middleware/sistema operativo.
    - _Domanda chiave:_ **"Quanto è grande?"**

| Dimensione Buffer di Sistema     | Quando la `send` si ferma                                | Anticipo massimo del Mittente  | Chi se ne accorge                                                                                      |
| -------------------------------- | -------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------ |
| **Nessun buffer (dimensione 0)** | **Sempre:** finché il ricevente non esegue la `receive`. | **0 passi (Rendez-vous)**.     | Il mittente ad ogni singolo invio.                                                                     |
| **Finita (capacità** $N$**)**    | Solo quando la coda del buffer è satura.                 | Al più $N$ **messaggi**.       | Il mittente solo sotto sovraccarico. Richiede **controllo di flusso** con feedback (es. finestra TCP). |
| **Illimitata**                   | **Mai**.                                                 | Numero arbitrario di messaggi. | Nessuno, finché non si esaurisce la memoria o il ritardo esplode.                                      |

---

### 7. Comunicazione Persistente vs Transiente

La classificazione riguarda il ciclo di vita del messaggio all'interno del middleware di comunicazione:

- **Comunicazione Transiente (Transitoria):** Il messaggio viene conservato in memoria solo finché mittente e destinatario sono contemporaneamente attivi e connessi. Se il destinatario è spento o la rete si interrompe, il messaggio viene scartato.
    - _Esempi:_ Socket TCP/UDP, chiamate RPC/RMI convenzionali.
- **Comunicazione Persistente:** Il messaggio viene depositato dal middleware su memoria stabile finché non può essere consegnato con certezza26. Il mittente può completare il lavoro e terminare; il destinatario può non essere ancora stato avviato al momento dell'invio.
    - _Esempi:_ Server di posta elettronica SMTP/IMAP, Message-Oriented Middleware (RabbitMQ, Apache Kafka).

![[comunicazione_persistente_vs_transiente.jpg]]

---

### 8. Comunicazione di Gruppo: Broadcast e Multicast

- **Broadcast (1 : Tutti):** Invio indiscriminato a tutti i nodi dell'ambiente27. Semplice a livello LAN ma distruttivo su larga scala (tempeste di broadcast)27.
- **Multicast (1 : Molti):** Invio controllato a un gruppo selezionato di destinatari27.
    - Ampiamente supportato a livello di rete (IP Multicast), ma difficile da implementare in modo trasparente a livello applicativo, dove richiede **reti di overlay** dedicate.

>[!question] Come gestire le risposte a un messaggio di gruppo? Un'operazione di multicast pone delicati problemi di sincronizzazione sulla risposta:
>
>1. _Nessuna risposta attesa_ (Fire and forget).
>2. _Attesa della prima risposta_ (es. ricerca del primo server disponibile).
>3. _Attesa di un quorum / numero_ $K$ _di risposte_.
>4. _Attesa di tutte le risposte_ (critica: un solo nodo lento o in crash blocca l'intero sistema).

---

### 9. Semantica della Comunicazione e Tolleranza agli Errori

Nei sistemi distribuiti reali i messaggi possono andare persi, arrivare duplicati o giungere disordinati. A seconda di come client e server gestiscono ritrasmissioni e stato si definiscono diverse **semantiche di affidabilità**:

![[semantiche_affidabilita_comunicazione.jpg]]

| Semantica                    | Garanzia Fornita                                                                                             | Ruolo del Client e del Server                                                                                                                                                                       | Tipologia di Operazioni Ammesse                                                          | Esempi Reali                                                  |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **May-Be**                   | Il messaggio **forse** arriva; nessun tentativo di recupero o riscontro.                                     | **Nessuno stato:** né client né server fanno controlli.                                                                                                                                             | Tolleranti alle perdite (dati volatili).                                                 | **UDP**, IP.                                                  |
| **At-Least-Once**            | Se arriva, arriva **almeno una volta**; possibili duplicati.                                                 | **Client affidabile:** il client gestisce timeout e ritrasmissioni. Il server è _stateless_ e non riconosce le richieste già processate.                                                            | Solo operazioni **IDEMPOTENTI**31 (es. `lettura_saldo()`, `imposta_temperatura(20)`).    | File System NFS v3, DNS query.                                |
| **At-Most-Once**             | Se arriva, arriva **al più una volta**; niente duplicati eseguiti.                                           | **Client + Server cooperativi:** il client ritrasmette su timeout; il server è **stateful** e memorizza la tabella delle richieste già eseguite per filtrare i duplicati senza rieseguire l'azione. | Adatta anche a operazioni **NON IDEMPOTENTI**33 (es. `bonifico_100_euro()`, `append()`). | **TCP**, invocazioni RPC avanzate.                            |
| **Exactly-Once (Atomicità)** | Il messaggio è trattato **esattamente una volta** ed entrambe le parti concordano sul medesimo esito finale. | Non è ottenibile con il solo canale di rete: richiede un protocollo applicativo di accordo atomico transazionale.                                                                                   | Operazioni critiche che richiedono la proprietà "tutto o niente".                        | **Two-Phase Commit (2PC)**, transazioni bancarie distribuite. |

>[!danger] L'Illusione del Canale Affidabile Anche un canale perfettamente affidabile (come TCP) **non garantisce la semantica Exactly-Once applicativa**! Se il server riceve il pacchetto, aggiorna il database e va in crash prima di inviare l'Ack applicativo, il client non sa se l'azione è avvenuta o meno e deve intervenire un protocollo di recupero a livello transazionale.

---

### 10. Comunicazione Orientata agli Stream

Fino ad ora il **messaggio** è stato trattato come un'unità discreta e indipendente in cui conta unicamente **se** arriva. In uno **stream** (flusso continuo di dati multimediali o telemetrici), il fattore tempo entra nella semantica: conta **quando** arriva ciascun elemento e con quale **regolarità**.

#### Tipologie di Flusso in Base ai Vincoli Temporali

| Modello di Flusso | Vincolo Temporale                                                               | Descrizione                                                                                                       | Esempio Tipico                                           |
| ----------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **Asincrono**     | **Nessuno**.                                                                    | I pacchetti arrivano in sequenza ma senza vincoli di tempo per elemento.                                          | Trasferimento file via FTP/HTTP.                         |
| **Sincrono**      | Ritardo massimo fissato su ogni elemento preso singolarmente.                   | Ogni pacchetto deve pervenire entro una scadenza definita.                                                        | Flussi di telemetria, controllo di processo industriale. |
| **Isocrono**      | Ritardo massimo e minimo vincolati sulla **distanza tra elementi consecutivi**. | Non conta solo il ritardo del singolo pacchetto, ma la costanza di emissione (un elemento ogni $T$ millisecondi). | Flussi audio e video in tempo reale, VoIP.               |

>[!note] Perché lo Stream Isocrono è Diverso In uno stream sincrono ogni frame video potrebbe arrivare entro la scadenza massima consentita, ma con intervalli irregolari che renderebbero la riproduzione scattosa e inascoltabile36. Il riproduttore esige la regolarità isocrona: **un frame ogni** $T$36. Quando si hanno flussi paralleli (es. audio e video di una videochiamata), occorre inoltre garantire il **Lip-Sync** (allineamento reciproco tra i due flussi entro poche decine di millisecondi)37.

#### Parametri di Qualità di Servizio (QoS)

La qualità di uno stream non si esprime con "affidabile / non affidabile", ma mediante 4 grandezze fondamentali:

1. **Banda passante richiesta**.
2. **Ritardo massimo di propagazione (Delay)**.
3. **Jitter massimo:** Variazione del ritardo tra pacchetti successivi.
4. **Tasso di perdita tollerato (Packet Loss Rate)**.

#### Gestione del Jitter e Filosofia dei Protocolli di Streaming
![[buffer_playout_jitter_streaming.jpg]]

1. **Il Buffer di Playout:** Il ricevente non consuma i campioni appena arrivano dalla rete; li accumula in un buffer iniziale per poi emetterli a frequenza costante. **Il buffer converte il jitter in ritardo puro**.
2. **Dimensionamento del Buffer:**
    - _Videochiamata interattiva:_ Il ritardo percepito umano tollera al massimo circa **150 ms**; di conseguenza il buffer deve essere microscopico, accettando di perdere qualche pacchetto.
    - _Streaming video on-demand (Netflix, YouTube):_ Non essendo interattivo, può accumulare molti secondi di dati in buffer senza alcun degrado percepito, eliminando i glitch visivi.
3. **"Un pacchetto in ritardo vale meno di un pacchetto perso":** Nei flussi isocroni in tempo reale, ritrasmettere un pacchetto perso (come farebbe TCP) è controproducente: il pacchetto ritrasmesso arriverebbe **dopo** che il frame è già stato visualizzato, risultando inutile e sottraendo banda preziosa. Per questo motivo si impiegano protocolli senza ritrasmissione (**UDP**, **RTP**), inviando ridondanza in anticipo (**FEC - Forward Error Correction**) o mascherando l'errore per **interpolazione**.

# Tolleranza ai Guasti

Nei **sistemi NON distribuiti**, un guasto è quasi sempre **totale**: o l'intera macchina funziona, oppure si arresta del tutto. Nei **sistemi distribuiti**, invece, la caratteristica cardine è la presenza del **guasto parziale**: un componente (nodo, processo, switch o collegamento di rete) si blocca o fallisce, mentre il resto del sistema continua ad essere attivo ed operativo.

>[!important] L'Obiettivo della Tolleranza ai Guasti Progettare sistemi capaci di continuare a operare in presenza di guasti parziali, provvedendo in modo **automatico al ripristino del corretto funzionamento** (possibilmente senza che l'utente se ne accorga) e mantenendo tempi di risposta accettabili2.

---

#### 1. Il Concetto di Dependability (Affidabilità Globale)

Un sistema tollerante ai guasti è definito **dependable**. La _dependability_ è una proprietà complessa che abbraccia quattro requisiti distinti:

| Termine Inglese     | Traduzione Italiana Corretta        | Definizione e Significato Operativo                                                                                  | Metrica / Esempio di Misura                                                    |
| ------------------- | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **Availability**    | **Disponibilità**                   | Probabilità che il sistema sia **pronto all'uso in un dato istante**.                                                | Percentuale di disponibilità (la "regola dei nove").                           |
| **Reliability**     | **Affidabilità** (in senso stretto) | Capacità di funzionare **in modo continuativo senza guasti** per un intervallo temporale.                            | **MTBF** (_Mean Time Between Failure_) = tempo di servizio / numero di guasti. |
| **Safety**          | **Sicurezza operativa**             | Garanzia che, in caso di guasto o arresto, **non si verifichino danni fisici alle persone o catastrofi ambientali**. | Cruciale in aviazione, automotive e manufacturing.                             |
| **Maintainability** | **Manutenibilità**                  | Facilità con cui un sistema guasto può essere **riparato (o auto-riparato)**.                                        | Rilevamento e ripristino autonomo (_self-healing_).                            |

>[!warning] Attenzione ai Falsi Amici nella Traduzione Italiana
>
>- Spesso in italiano si usa genericamente "affidabile" confondendo la **dependability** (il quadro d'insieme) con la **reliability** (il funzionamento continuativo).
>- Si usa erroneamente "sicuro" confondendo la **security** (protezione da attacchi e intrusioni malevole) con la **safety** (assenza di danni fisici e pericoli letali).

#### La "Regola dei Nove" (SLA e Contratti di Servizio)

| Disponibilità (%)                         | Tempo di Fermo Totale Ammesso all'Anno |
| ----------------------------------------- | -------------------------------------- |
| **99 %** (due nove)                       | **3,6 giorni**                         |
| **99,9 %** (tre nove)                     | **8,8 ore**                            |
| **99,99 %** (quattro nove)                | **53 minuti**                          |
| **99,999 %** (cinque nove - tipico telco) | **5,3 minuti**                         |
| **99,9999 %** (sei nove)                  | **32 secondi**                         |

>[!example] Availability vs Reliability: Il Paradosso del Millisecondo Consideriamo un sistema che smette di funzionare per **1 millisecondo ogni singola ora**:
>
>- La sua **disponibilità** è altissima: $\approx 99,99997\%$ (quasi sei nove)4.
>- La sua **affidabilità** è pessima: il suo **MTBF è inferiore a 1 ora** (non garantisce alcuna continuità di calcolo a lungo termine). _(Come termine di paragone, un comune hard disk moderno ha un MTBF dichiarato superiore a 1.000.000 di ore)_.

---

#### 2. La Catena di Propagazione: Fault $\rightarrow$ Error $\rightarrow$ Failure

I guasti non sono eventi isolati, ma l'origine di una reazione a catena:

![[catena_propagazione_guasti.jpg]]

1. **Guasto (Fault):** La causa primaria oggettiva (un difetto fisico o software)6.
2. **Errore (Error):** Lo stato interno anomalo o scorretto del sistema generato dal guasto (non sempre visibile all'esterno).
3. **Fallimento (System Failure):** La deviazione del comportamento del sistema rispetto alle specifiche pattuite; il momento in cui il servizio cessa di funzionare correttamente agli occhi dell'utente o dei client.

>[!example] Due Esempi Concreti di Propagazione
>
- **Esempio Hardware/Rete:**
    - _Fault:_ Un cavo Ethernet piegato o con contatti usurati6.
    - _Error:_ Bit invertiti o pacchetti corrotti nel buffer del driver di rete6.
    - _Failure:_ Timeout applicativo e caduta della connessione TCP del server6.
- **Esempio Software:**
    - _Fault:_ Un bug logico o un mancato controllo nel codice sorgente6.
    - _Error:_ Un puntatore `null` a runtime o una variabile corrotta in memoria6.
    - _Failure:_ Eccezione non catturata e crash del processo server6.

#### Classificazione Temporale dei Guasti (Faults)

- **Transiente:** Si manifesta una sola volta e poi scompare spontaneamente (es. interferenza radio temporanea o raggio cosmico su RAM).
- **Intermittente:** Appare, scompare e si ripresenta a intervalli spesso casuali; è la tipologia più difficile da riprodurre e diagnosticare (es. contatto elettrico instabile).
- **Permanente:** Rimane attivo e costante finché il componente difettoso non viene fisicamente riparato o sostituito (es. cavo tranciato, disco bruciato).

---

3. Tassonomia dei Fallimenti (Server Failures)

Quando il sistema fallisce verso l'esterno (_Failure_), il comportamento anomalo viene catalogato in base alla gravità:

![[tassonomia_fallimenti_server.jpg]]

| Tipologia di Fallimento           | Comportamento del Server                                                                                                                                                                                                                            | Impatto sul Sistema                                                                                                      |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Crash failure**                 | Il server smette improvvisamente di funzionare e si arresta definitivamente.                                                                                                                                                                        | Interruzione totale del servizio fornito dal singolo nodo.                                                               |
| **Fail-Stop**                     | Caso particolare di Crash in cui **gli altri nodi possono accorgersi con certezza** dell'avvenuto arresto.                                                                                                                                          | Facilita la rielezione o il subentro immediato delle repliche.                                                           |
| **Omission failure**              | Il server omette di rispondere a una richiesta8. Può essere: - _Receive-omission:_ il messaggio entra nel buffer del canale ma il processo non lo legge. - _Send-omission:_ il processo fa la `send()` ma il messaggio non esce dal buffer di rete. | Mancata erogazione di singole transazioni o richieste.                                                                   |
| **Timing failure**                | Il server calcola il risultato corretto ma **viola i vincoli temporali** stabiliti (troppo in anticipo o, più tipicamente, troppo in ritardo).                                                                                                      | Distruttivo nei sistemi real-time, multimediali e con requisiti stringenti di QoS.                                       |
| **Arbitrary failure (Bizantino)** | Il server esibisce un comportamento arbitrario: **può inviare risposte errate, contraffatte o agire in modo malevolo**.                                                                                                                             | Il caso peggiore in assoluto: non basta trovare chi risponde, occorre verificare se la risposta è autentica e veritiera. |

---
#### 4. Il Dilemma del Rilevamento: Rilevare vs Sospettare

Perché è così difficile gestire i guasti in un sistema distribuito? Perché distinguere un nodo guasto da un nodo vivo dipende dalle assunzioni temporali sul sistema:

>[!danger] Il Teorema di Impossibilità nei Sistemi Asincroni In un sistema asincrono (dove non esiste un limite massimo noto né al tempo di transito dei messaggi, né alla velocità dei processori), **un processo morto e un processo infinitamente lento sono formalmente indistinguibili**.

L'unico strumento ingegneristico a disposizione è il **timeout**, ma il timeout non è una misurazione oggettiva: è una scommessa statistica.

![[rilevamento_guasti_timeout.jpg]]

#### Completezza vs Accuratezza

Un rilevatore di guasti (_Failure Detector_) ideale dovrebbe possedere due proprietà:

1. **Completezza:** Prima o poi sospetta chiunque sia realmente morto (garantita da timeout corti).
2. **Accuratezza:** Non sospetta mai chi è in realtà ancora vivo (garantita da timeout molto lunghi).

In un sistema distribuito asincrono reale **non è matematicamente possibile averle entrambe contemporaneamente**. Ne consegue il principio cardine: **in un sistema distribuito un guasto non si rileva mai con certezza matematica: si sospetta**.

---

#### 5. Mascheramento dei Guasti mediante Ridondanza

Poiché non è possibile eliminare tutti i guasti alla radice, l'obiettivo progettuale primario è **mascherare i guasti** (_trasparenza ai guasti_), facendo in modo che il sistema assorba gli errori continuando a funzionare senza che l'utente esterno se ne avveda.

>[!warning] Il Costo del Mascheramento dei guasti richiede consumo di banda, repliche hardware e latenza supplementare. Inoltre, rischia di occultare un degrado interno che continua ad accumularsi fino al collasso improvviso del sistema. In alcuni scenari si preferisce una strategia di **fail-fast** (fallire subito ed esplicitamente anziché mascherare male).

#### Le Tre Forme di Ridondanza

![[tecniche_di_ridondanza_mascheramento.jpg]]

1. **Ridondanza Informativa:** Si aggiungono dati o bit supplementari per rilevare o ricostruire l'informazione originale in caso di corruzione del canale (es. codici di controllo errore, CRC, codici a correzione di errore FEC).
2. **Ridondanza Temporale:** Si ripete un'azione nel tempo finché non ha successo (es. reinvio del messaggio su timeout, ri-esecuzione di una transazione abortita).
3. **Ridondanza Fisica:** Si aggiungono componenti fisici o processi replicati indipendenti in modo che, se uno fallisce, gli altri continuino a garantire il servizio.

---

#### 6. Quante Repliche Fisiche Servono? (Sistemi $k$-Fault Tolerant)

Un sistema si definisce $k$**-fault tolerant** se è in grado di sopravvivere e continuare a operare correttamente in presenza di $k$ **guasti simultanei**.

Il numero di repliche necessarie dipende interamente da **come si comporta il componente guasto**:

| Tipologia di Guasto                                               | Repliche Minime Necessarie | Meccanismo di Decisione / Algoritmo                                                                               | Principio di Funzionamento                                                                                                                                              |
| ----------------------------------------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $k$ **Guasti di tipo Crash** _(si ferma e basta)_                 | $k + 1$ **repliche**       | **Basta una risposta:** chi risponde dice sempre la verità.                                                       | Tra le $k+1$ repliche, nel caso peggiore $k$ muoiono ma ne **rimane almeno 1 viva** a servire la richiesta.                                                             |
| $k$ **Guasti Arbitrari (Bizantini)** _(risposte errate/malevole)_ | $2k + 1$ **repliche**      | **Maggioranza Assoluta (Quorum):** occorre confrontare le risposte e prendere il valore votato dalla maggioranza. | Se $k$ nodi sono corrotti o bugiardi, per sopraffarli con la maggioranza assoluta occorrono almeno $k + 1$ nodi corretti. Il totale è: $k + (k + 1) = \mathbf{2k + 1}$. |

>[!note] Rilevamento vs Mascheramento Bizantino
>
>- Con $2k$ **repliche** possiamo **rilevare** che c'è una discordanza (non c'è unanimità), ma non possiamo sapere chi mente.
>- Con $2k + 1$ **repliche** possiamo **mascherare** il guasto decidendo a maggioranza.

>[!example] Esempio dell'Aviazione: I Sensori di Velocità Immaginiamo un aereo commerciale che vuole tollerare $k = 1$ sensore guasto:
>
>- Servono $2(1) + 1 = \mathbf{3}$ sensori.
>- Se i sensori rilevano rispettivamente: **850 km/h, 850 km/h e 750 km/h**, il computer di bordo vota a maggioranza $2 > 1$ scartando il valore anomalo e assumendo 850 km/h come velocità reale.

#### Il Limite dei Guasti Comuni (Common Mode Failure)

Le formule sopra descritte sono valide solo sotto l'assunto teorico di **guasti indipendenti**. Nella pratica reale, le repliche possono condividere lo stesso rack, la stessa linea di alimentazione o la medesima versione del software:

- Se un aereo attraversa una tempesta gelata e i tubi di Pitot di tutti e 3 i sensori si ghiacciano contemporaneamente, **il sistema non può recuperare il dato corretto**.
- Replicare 3 istanze dello stesso identico software non protegge da un errore logico: **tutte e tre le copie sbaglieranno esattamente nello stesso modo**.

>[!quote] Regola Aurea _"Aggiungere repliche fornisce tolleranza ai guasti indipendenti; contro un errore di progettazione non serve, perché viene replicato anch'esso."_

# Nomi e Servizi di Nomi

In qualunque sistema informatico (concentrato o distribuito) sussiste la necessità di **identificare e ritrovare** le entità e le risorse condivise: utenti, processi, file, macchine host, servizi web. Nei sistemi distribuiti il problema concettuale non cambia, ma cambia radicalmente la sua realizzazione tecnologica a causa dell'assenza di memoria centrale e dell'eterogeneità di rete.

---

#### 1. Nomi, Identificatori e Nomi Puri vs Non Puri

Un **nome** è una costruzione linguistica che serve a denotare in modo univoco un'entità all'interno di una collezione.

#### Tipologie Fondamentali di Nomi

- **Nome Logico (Esterno):** Human-readable, scelto frequentemente dall'utente per comodità mnemonica (es. URL di una pagina web, nome di un file).
- **Identificatore (Interno):** Definito dal sistema a esclusivo uso dei componenti interni (es. PID di un processo Unix, ID di un oggetto remoto distribuito, UUID).
    - **Proprietà vincolante dell'identificatore:** È unico, si riferisce _sempre e solo alla stessa entità_ e **non viene mai riciclato o riassegnato**.
    - _Esempio reale:_ Il **Codice Fiscale** è un vero identificatore (assegnato una sola volta alla persona); il **numero di telefono** _non_ è un identificatore perché, se dismesso, può essere riassegnato a un altro utente.

#### Nomi Puri vs Nomi Non Puri

- **Nome Non Puro:** Contiene al proprio interno informazioni esplicite sulla locazione o collocazione fisica dell'oggetto.
    - _Esempio:_ L'**URL Web** (`[suspicious link removed]`).
    - _Vantaggi e Svantaggi:_ Si risolve molto rapidamente perché l'indirizzo è già cablato nel nome, ma **si rompe appena la risorsa viene spostata** (origine del tipico `Error 404 - Not Found`).
- **Nome Puro:** È totalmente slegato da dove l'oggetto risiede.
    - _Esempio:_ Il codice **DOI** (Digital Object Identifier) per le pubblicazioni scientifiche3.
    - _Vantaggi e Svantaggi:_ Richiede un passaggio di risoluzione aggiuntivo per localizzare la risorsa, ma **sopravvive in modo trasparente a qualsiasi migrazione o spostamento** della risorsa stessa.

---

#### 2. Livelli di Astrazione: Nomi, Indirizzi e Route

La localizzazione e l'interazione con le risorse distribuite si articola su tre livelli concettuali distinti:

![[schema_nome_indirizzo_route.jpg]]

1. **Nome (Logico o Identificatore):** Specifica **QUALE** oggetto si intende riferire. Di norma è **statico** nel tempo.
2. **Indirizzo (Access Point):** Specifica **DOVE** l'oggetto risiede in un dato momento. Il legame (_binding_) nome $\rightarrow$ indirizzo è dinamico e mutevole nel tempo (es. tramite il TTL del DNS).
3. **Route (Percorso di Rete):** Specifica **COME** raggiungere fisicamente quell'indirizzo attraverso la topologia di rete. È quasi costantemente **dinamica** a causa dei protocolli di instradamento.

>[!tip] Le Due Funzioni di Corrispondenza (Mapping)
>
>- **Servizi di Nomi (Name Services):** Mappano i **Nomi in Indirizzi**.
>- **Protocolli di Routing:** Mappano gli **Indirizzi in Route** di inoltro.

![[livelli_naming_mapping_architettura.jpg]]

---

#### 3. Caso di Studio Reale: Risoluzione Completa di un URL

La complessità del naming in Internet risiede nella coesistenza di molteplici livelli e sistemi eterogenei sovrapposti:

![[risoluzione_completa_url_architettura.jpg]]

1. **Risoluzione Hostname** $\rightarrow$ **IP:** Il browser estrae `www.ing.unife.it` e interroga il **DNS**, ottenendo l'indirizzo IP `89.39.225.50`.
2. **Risoluzione IP** $\rightarrow$ **MAC (Livello Data Link):** Il protocollo **ARP** traduce l'indirizzo IP nell'indirizzo fisico di scheda di rete (`3:ad:67:df:ed:3e`) per instradare i frame Ethernet locali.
3. **Risoluzione Porta** $\rightarrow$ **Processo:** Giunto sull'host, la porta `8080` indirizza i segmenti TCP alla **socket** del processo servitore Web (avente ad esempio `PID=1234`).
4. **Risoluzione Percorso** $\rightarrow$ **File Fisico:** Il Web Server delega al **File System** del sistema operativo host la risoluzione del percorso `/esempio/prova.html` fino al blocco disco del file.

---

#### 4. Tassonomia degli Spazi dei Nomi (Name Space)

Uno **spazio dei nomi** è l'insieme di tutti i nomi sintatticamente validi per un dato tipo di risorsa.

![[tassonomia_spazi_dei_nomi.jpg]]

| Tipologia di Spazio          | Struttura del Nome                                                                                                    | Come si Risolve l'Indirizzo                                                                                                                                                                                                                         | Esempi Pratici                                                                     |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **Piatto (Flat)**            | **Nessuna struttura:** il nome è una stringa opaca di bit o caratteri senza indizi sulla posizione.                   | **Meccanismi ausiliari esterni:** <br>1. _Broadcast/Multicast (ARP)_: inondazione su rete locale. <br>2. _Home-Based (Mobile IP)_: agente fisso che traccia il _care-of address_. <br>3. _DHT (Distributed Hash Table)_: funzioni hash in reti P2P. | PID dei processi Unix (`1224`, `77777`), chiavi hash P2P, indirizzi MAC.           |
| **Gerarchico (Strutturato)** | **Albero a partizioni e contesti:** la struttura del nome guida la sequenza dei passi di risoluzione.                 | Il client naviga l'albero delegando la ricerca ai server dei vari sotto-alberi (sfrutta la semantica del nome).                                                                                                                                     | **DNS (Domain Name System)**, percorsi del File System Unix (`/usr/bin/python`).   |
| **Descrittivo (Attributi)**  | **Collezione di coppie** **(chiave = valore):** non esiste un singolo nome rigido ma una descrizione delle proprietà. | **Non si risolve, si cerca (Query):** si interroga un servizio di directory che valuta le condizioni e può restituire zero, una o più entità.                                                                                                       | Servizi di Directory **LDAP**, standard **OSI X.500**, Microsoft Active Directory. |

>[!important] Pagine Bianche vs Pagine Gialle
>
>- **Servizio di Nomi = Pagine Bianche:** Si conosce a priori il nome dell'entità e si vogliono recuperare i suoi attributi (in primis l'indirizzo IP)9.
>- **Servizio di Directory = Pagine Gialle:** Non si conosce il nome; si specifica ciò che serve (_«dove si trova una stampante a colori al secondo piano?»_) e il servizio restituisce i nomi e le posizioni degli oggetti corrispondenti9.

---

#### 5. Il Principio di Scalabilità dei Servizi di Nomi

Perché il DNS è riuscito a scalare a livello planetario su miliardi di dispositivi11? La risposta risiede nell'**enorme asimmetria tra letture e scritture**1127:

$$\mathbf{Risoluzioni\ (Letture)} \ggg \mathbf{Registrazioni\ /\ Modifiche\ (Scritture)}$$

- Un nome di dominio viene registrato o modificato una volta ogni svariati mesi o anni.
- Quello stesso nome viene risolto **milioni di volte al secondo** da utenti in tutto il mondo.

Questa asimmetria abilita tre scelte ingegneristiche fondamentali:

1. **Replicazione aggressiva a basso costo:** Se le scritture sono quasi nulle, allineare e sincronizzare repliche secondarie costa pochissimo carico di rete.
2. **Caching capillare e distribuito:** I record possono essere salvati in memoria cache ovunque (browser, librerie resolver del SO, router domestici, server di zona) con percentuali di successo (_hit rate_) elevatissime.
3. **Consistenza Debole (Eventual Consistency):** Si rinuncia alla coerenza immediata. Quando un binding cambia, per un certo tempo continuerà a circolare il vecchio valore. Il parametro **TTL (Time-To-Live)** specifica per quanti secondi l'informazione può essere considerata valida in cache.

---

#### 6. Architettura del Domain Name System (DNS)

Storicamente, la corrispondenza tra nomi logici e indirizzi IP risiedeva in un unico file statico centralizzato (`/etc/hosts`). Con la crescita della rete questo schema è collassato per l'impossibilità di distribuire copie a ogni variazione e arbitrare centralmente le collisioni. Il DNS (RFC 1034) ha introdotto un **albero gerarchico basato sul principio della delega amministrativa**.

#### Nomi di DNS Gerarchici

Si trova all'inizio del paragrafo **6. Architettura del Domain Name System (DNS)** (e richiamato nella tassonomia degli spazi dei nomi al punto 4).

- **La struttura logica:** Lo spazio dei nomi del DNS è organizzato come un **albero invertito** a contesti e partizioni gerarchiche, con la radice convenzionalmente indicata con un punto (`.`).
- **Composizione del nome:** I nodi dell'albero possiedono un'etichetta alfanumerica (fino a 63 caratteri per etichetta). Il nome di dominio completo (**FQDN - Fully Qualified Domain Name**) si legge dal basso verso l'alto (dalla foglia alla radice), separando i livelli con punti (es. `cesare.ing.unife.it.`).
- **Livelli dell'albero:**
    - **Root (Radice):** Indicata con `.`
    - **Top-Level Domains (TLD):** Primo livello sotto la radice, distinti in generici (`.com`, `.org`, `.edu`) e geografici/nazionali (`.it`, `.de`, `.uk`).
    - **Second-Level Domains:** Domini registrati da organizzazioni o atenei (es. `unife.it`).
    - **Sottodomini:** Ulteriori partizioni interne gestite autonomamente dall'organizzazione (es. `ing.unife.it`, `dmi.unife.it`).

#### Organizzazione dei Server DNS

Si trova nel sotto-paragrafo **"Domini vs Zone"** della Sezione 6 e nella Sezione 8 (**Modalità di Risoluzione: Iterativa vs Ricorsiva**).

L'organizzazione dei server si basa su due pilastri: **la distinzione tra dominio e zona** e **la gerarchia dei ruoli**:

##### A. Il Principio della Zona e della Delega

- Un **dominio** è un concetto logico (l'intero sotto-albero); la **zona** è l'unità reale di amministrazione e memorizzazione.
- I server appartengono alle **zone**: un server di zona detiene l'**autorità** (_Authority_) per i record di quella specifica porzione dell'albero. Se un dominio si divide in sotto-zone (come `ing.unife.it`), la zona genitore (`unife.it`) **delega** l'autorità inserendo nei propri archivi i record `NS` che puntano ai server della sotto-zona.

##### B. Ruoli e Tipologie dei Server DNS

1. **Server Autorevoli Primari (Master):**

- Custodiscono il file di zona originale e modificabile (copia master in lettura e scrittura).

2. **Server Autorevoli Secondari (Slave):**

- Repliche in sola lettura della zona che sincronizzano periodicamente i record dal primario (_Zone Transfer_). Devono risiedere su reti e router fisicamente indipendenti per garantire tolleranza ai guasti e alta disponibilità.

3. **Root Name Server:**

- 13 identità logiche globali (`a.root-servers.net` fino a `m.root-servers.net`, replicate capillarmente tramite indirizzamento _Anycast_) che conoscono i server autorevoli di tutti i TLD mondiali.

4. **Server TLD (Top-Level Domain):**

- Gestiscono i registri di primo livello (es. i server di `.it` o `.com`) e indirizzano verso i server autorevoli dei domini di secondo livello.

5. **Local DNS Server (Resolver Locale / Caching Server):**

- Non possiede autorità sui domini esterni, ma si trova vicino ai client (nel router domestico, nel campus universitario o presso l'ISP). Prende in carico le richieste ricorsive dei client, esegue le query iterative verso il mondo esterno e mantiene una **cache** locale con il rispettivo TTL per velocizzare gli accessi futuri.
#### Domini vs Zone

- **Dominio:** Un sotto-albero concettuale dello spazio dei nomi gerarchico (un nodo con tutto ciò che sta sotto, es. `unife.it` che racchiude `ing.unife.it` e `dmi.unife.it`)13.
- **Zona (L'Unità di Amministrazione):** L'insieme di nodi e record che un singolo gestore controlla ed amministra direttamente, per cui risponde con **autorità**. Uno stesso dominio può essere suddiviso in più zone autonome.
- 
![[gerarchia_domini_zone_dns.jpg]]

>[!note] I Server Appartengono alle Zone, Non ai Domini Un dominio non possiede server: è la **zona** che dispone di server dedicati. Ogni zona dispone obbligatoriamente di un **Server Autorevole Primario** (che detiene la copia master scrivibile) e di **Server Secondari** (repliche in sola lettura su reti geograficamente disgiunte per tolleranza ai guasti).



---

#### 7. Struttura del Database DNS: I Resource Records (RR)

Ogni record presente nel database DNS si compone di 5 campi fondamentali: `Nome`, `Time-To-Live (TTL)`, `Classe (IN)`, `Tipo` e `Valore`.

| Tipo Record | Nome Completo        | Descrizione e Significato                                                                | Esempio Reale / Valore                              |
| ----------- | -------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------- |
| **A**       | _IPv4 Address_       | Associa un nome host al suo indirizzo IPv4 a 32 bit.                                     | `star.cs.vu.nl. A 130.37.24.6`                      |
| **AAAA**    | _IPv6 Address_       | Associa un nome host al suo indirizzo IPv6 a 128 bit.                                    | `[suspicious link removed]. AAAA 2001:db8::1`       |
| **NS**      | _Name Server_        | Dichiara il server autorevole per la zona considerata.                                   | `cs.vu.nl. NS solo.cs.vu.nl.`                       |
| **CNAME**   | _Canonical Name_     | Definisce un **alias** che rimanda a un altro nome ufficiale.                            | `www.cs.vu.nl. CNAME soling.cs.vu.nl.`              |
| **MX**      | _Mail Exchange_      | Specifica il server di posta del dominio con la relativa **priorità**.                   | `gmail.com. MX 5 gmail-smtp-in.l.google.com.`       |
| **SRV**     | _Service Location_   | Pubblica la posizione di un servizio indicando **priorità, peso, porta e host**.         | `_sip._tcp.unife.it. SRV 10 60 5060 sip1.unife.it.` |
| **PTR**     | _Pointer_            | Risoluzione inversa: mappa un indirizzo IP nel rispettivo nome logico.                   | `6.24.37.130.in-addr.arpa. PTR star.cs.vu.nl.`      |
| **SOA**     | _Start of Authority_ | Parametri di gestione della zona (serial number, intervalli di refresh, TTL di default). | `star.cs.vu.nl. hostmaster.cs.vu.nl. ...`           |

#### Esempi Pratici di Gestione Avanzata (MX e SRV)

>[!example] Esempio 1: Priorità e Tolleranza ai Guasti nei Record MX Interrogando i record di posta con il comando shell `dig gmail.com MX`, il DNS restituisce una lista di server ordinati per priorità numerica:
>
>- `5 gmail-smtp-in.l.google.com.`
>- `10 alt1.gmail-smtp-in.l.google.com.`
>- `20 alt2.gmail-smtp-in.l.google.com.`
>
Il client contatta prima il server a **priorità numerica più bassa (5)**. Se questo non risponde o è in crash, scala automaticamente su quelli a priorità 10 e 20 (ridondanza fisica). Inoltre, il record MX punta a un **nome logico e non a un IP diretto**: in questo modo il gestore può cambiare l'infrastruttura di macchine aggiornando solo i record `A`, senza invalidare le cache mondiali dei record MX.

>[!example] Esempio 2: Bilanciamento di Carico nei Record SRV Il record `SRV` struttura il proprio valore in: `priorità`, `peso`, `porta` e `host`:
>```
_sip._tcp.unife.it. SRV 10 60 5060 sip1.unife.it.
_sip._tcp.unife.it. SRV 10 40 5060 sip2.unife.it.
_sip._tcp.unife.it. SRV 20  0 5060 sip-riserva.unife.it.
>```
>- **Priorità 10:** I primi due host operano a pari livello21. Il client ripartisce le richieste tra loro in proporzione al **peso (60% su** **sip1** **e 40% su** **sip2****)**.
>- **Priorità 20:** `sip-riserva` viene interpellato unicamente se entrambi i server di livello 10 sono fuori servizio.
>- **Porta 5060:** Il client riceve la porta di ascolto direttamente dal DNS, senza doverla conoscere a priori nel codice.

---

#### 8. Modalità di Risoluzione: Iterativa vs Ricorsiva

Quando il componente locale del client (**resolver**) invoca la risoluzione di un nome, sono previste due modalità architetturali:

1. **Risoluzione Ricorsiva:**
    - Il client interroga il server DNS locale; quest'ultimo si assume l'onere di risolvere completamente il nome, contattando a sua volta gli altri server fino a recapitare al client la risposta finale (o un codice di errore).
    - _Vantaggi e Svantaggi:_ Client estremamente leggero e semplice, ma **enorme carico di memoria e socket aperte sui server di alto livello**.
2. **Risoluzione Iterativa:**
    - Il server interrogato risponde fornendo la risposta diretta oppure il **miglior suggerimento** (_referral_), ossia l'indirizzo del name server successivo più competente a cui girare la domanda.
    - È il chiamante a dover compiere passo dopo passo l'intera trafila di richieste.

![[risoluzione_dns_iterativa_vs_ricorsiva.jpg]]

La Soluzione Reale Adottata in Internet (Server-Controlled)

Nella realtà di Internet si adotta una **soluzione ibrida di compromesso**:

- **Tratto Client** $\rightarrow$ **Local Resolver (Ricorsivo):** Il client invoca in modo ricorsivo il proprio DNS locale (es. `dns.unife.it` o il router aziendale), demandandogli il lavoro.
- **Tratto Local Resolver** $\rightarrow$ **Mondo Esterno (Iterativo Server-Controlled):** I server radice e di primo livello TLD non offrono la ricorsione per motivi di protezione e scalabilità. Il server DNS locale esegue autonomamente le interrogazioni iterative verso la radice, il TLD e infine il server autorevole, memorizzando in cache tutti i passaggi intermedi a beneficio di tutti i client della rete locale.

>[!example] Tracciamento Reale: Da `cesare.ing.unife.it` a `www.berkeley.edu` Eseguibile da terminale con il comando:
>
>```
dig +trace www.berkeley.edu
>```
>
>1. **Passo 1 (Ricorsivo):** Il client `cesare.ing.unife.it` chiede `www.berkeley.edu A?` al server locale `dns.unife.it`.
>2. **Passo 2 (Iterativo):** `dns.unife.it` contatta uno dei **Root Server (****.****)**, che risponde: _«Non conosco l'host, rivolgiti ai server della zona_ _.edu__»_ (restituisce i relativi record NS).
>3. **Passo 3 (Iterativo):** `dns.unife.it` contatta il **Server TLD di** **.edu**, che risponde: _«Rivolgiti al server autorevole_ _ns.berkeley.edu__»_.
>4. **Passo 4 (Iterativo):** `dns.unife.it` contatta `ns.berkeley.edu`, che detiene la zona master e risponde con la risposta autorevole: `www.berkeley.edu A 128.32.x.x`.
>5. **Passo 5:** `dns.unife.it` memorizza in cache i server di `.edu` e `berkeley.edu` e restituisce l'IP finale al client. _(Una successiva richiesta per un altro host dello stesso dominio, es._ _ftp.berkeley.edu__, salterà direttamente i primi passaggi attingendo dalla cache locale)_

# Directory e Discovery

Un **servizio di nomi** (come il DNS) effettua il percorso dal **nome all'indirizzo**: presuppone che l'utente o il client conosca già a priori l'identificativo esatto della risorsa12. Nel mondo reale, tuttavia, molto spesso **non si conosce il nome** dell'entità, ma se ne conoscono le proprietà desiderate:

- _«Dove trovo una stampante a colori nel Dipartimento di Ingegneria?»_
- _«Chi sono i docenti del corso di laurea in Ingegneria Informatica?»_

Per rispondere a queste esigenze entrano in gioco due paradigmi distinti ma complementari: i **Servizi di Directory** e i **Meccanismi di Discovery**.

---

#### 1. Servizi di Directory: Cercare per Attributi (Pagine Gialle)

Mentre un nome **denota** una singola entità, un filtro basato su un insieme di attributi la **seleziona**. Per questa ragione la risposta di un'interrogazione a una directory non è mai un singolo valore deterministico: può essere **nessuna, una o molte entità** contemporaneamente.

![[pagine_bianche_vs_pagine_gialle_naming_directory.jpg]]

#### Lo Schema: Il Vocabolario Condiviso

Cercare per attributi presuppone che tutti gli attori etichettino le informazioni con la medesima semantica: se un client filtra per `stanza` e il database registra `ufficio`, la ricerca fallisce pur esistendo la risorsa6. **Accordarsi preventivamente sullo schema** (il dizionario degli attributi ammessi e obbligatori) rappresenta il vero problema ingegneristico di una directory.

#### Il Profilo di Accesso (La Stessa Asimmetria del DNS)

Analogamente al DNS, una directory presenta una marcatissima asimmetria operativa6: $$\mathbf{Moltissime\ Letture} \ggg \mathbf{Pochissime\ Scritture}$$ Una directory aziendale o di ateneo è **ottimizzata per essere letta, replicata capillarmente e posta in cache** locale, non per sostenere transazioni continue ad alta frequenza di scrittura6. Per questo motivo non si impiega un database relazionale convenzionale (SQL), ma una struttura gerarchica dedicata6.

---

#### 2. Il Modello OSI X.500

Definito congiuntamente da ITU e ISO, lo standard **X.500** formalizza una base dati distribuita contenente informazioni sugli oggetti del mondo reale (utenti, computer, servizi, stampanti) leggibile da chiunque ma modificabile solo da soggetti autorizzati.

#### Struttura dei Dati e Terminologia

- **DIB (Directory Information Base):** L'intera base dati distribuita.
- **DIT (Directory Information Tree):** L'albero gerarchico dei dati. Ciascun nodo rappresenta una voce (_entry_) costituita da un insieme di coppie `attributo = valore`.
- **DN (Distinguished Name):** Il cammino completo che parte dalla radice e giunge alla voce foglia. Si scrive convenzionalmente dal basso verso l'alto (dalla foglia alla radice), separando i livelli con virgole:

```
cn=F. Jones, ou=Sales, o=ABC Ltd, c=AU
```

_(dove_ _c_ _= Country,_ _o_ _= Organization,_ _ou_ _= Organizational Unit,_ _cn_ _= Common Name,_ _sn_ _= Surname)_.

>[!tip] Differenza Decisiva tra DNS e X.500 / LDAP Nel **DNS**, ogni etichetta del cammino (`www`, `ing`, `unife`, `it`) è una stringa opaca non interpretata semanticamente dal sistema di risoluzione8. In **X.500 / LDAP**, ogni singolo passo lungo l'albero è esplicitamente una **coppia attributo-valore strutturata** (`ou=Ingegneria`, `c=IT`) validata contro lo schema di sistema.

#### Architettura Distribuita: DUA e DSA

L'infrastruttura si divide tra due componenti fondamentali:

- **DUA (Directory User Agent):** Il client applicativo che formula la richiesta.
- **DSA (Directory Service Agent):** Il server che gestisce e memorizza una porzione dell'albero. La DIB è **partizionata** su più server DSA indipendenti; i sotto-alberi si replicano e si mantengono in cache con lo stesso schema a zone e deleghe del DNS.

Le Operazioni Fondamentali: Read vs Search

1. **read:** Il client fornisce il _Distinguished Name_ esatto (`dn`) e riceve tutti i suoi attributi (si comporta esattamente come un servizio di nomi: una domanda, al più una risposta).
2. **search:** È l'operazione distintiva. Richiede tre parametri:
    - **Base:** Il punto di partenza nell'albero da cui iniziare l'esplorazione (es. `ou=Ingegneria, o=Unife, c=IT`).
    - **Ampiezza (Scope):** La profondità di ricerca (_solo la voce base_, _i figli diretti di primo livello_, oppure _l'intero sottoalbero_).
    - **Filtro:** L'espressione logica booleana sugli attributi con operatore prefisso:
        - `(sn=Stefanelli)`: trova tutti gli utenti con cognome Stefanelli.
        - `(&(objectClass=person)(ou=Ingegneria)(roomNumber=2A))`: trova chi occupa la stanza 2A nel dipartimento di Ingegneria.

---

#### 3. LDAP (Lightweight Directory Access Protocol)

Nato nel 1993 per consentire a client TCP/IP leggeri di interrogare server X.500 senza dover implementare la complessa e pesante pila protocollare OSI, **LDAP ha letteralmente soppiantato X.500**13. Oggi i server LDAP sono diventati la directory stessa.

![[evoluzione_x500_vs_ldap.jpg]]

- **Cosa ha ereditato:** L'albero gerarchico (DIT), il concetto di _Distinguished Name_ (`dn`) e lo schema degli attributi.
- **Cosa ha semplificato:** Ha unificato `read` e `search` in un'unica primitiva, ha adottato direttamente lo stack **TCP/IP** e una codifica dei messaggi estremamente snella.
- **Il Punto di Saldatura con il DNS:** Lo schema X.500 richiedeva un'autorità centrale mondiale per assegnare i nomi nazionali (`c=IT, o=Unife`), che non è mai nata10. LDAP ha risolto il problema agganciando l'albero al DNS tramite l'attributo **dc** **(Domain Component)**:

```
dc=unife, dc=it  <====>  unife.it
```

##### Esempio Reale di Voce LDAP

```
dn: uid=cstefanelli, ou=people, dc=unife, dc=it
objectClass: inetOrgPerson
cn: Cesare Stefanelli
sn: Stefanelli
uid: cstefanelli
mail: cesare.stefanelli@unife.it
ou: Dipartimento di Ingegneria
telephoneNumber: +39 0532 974092
```

- La prima riga è il **nome distintivo (****dn****)**; tutte le successive sono **attributi**910.
- **objectClass:** Dichiara il tipo strutturale della voce (es. `inetOrgPerson`), vincolando quali attributi siano obbligatori e quali facoltativi secondo lo schema condiviso.
- Un singolo attributo può essere **multivalore** (es. due numeri di telefono o due indirizzi email).

>[!example] Come Trovare il Server LDAP? L'Integrazione con i Record SRV del DNS Un client non ha bisogno di conoscere l'IP del server LDAP: interroga il DNS richiedendo il record di servizio `_ldap._tcp.unife.it`. In questo modo il DNS dice **dove risiede il servizio**, mentre la directory risponde **per attributi**. È la base di **Microsoft Active Directory**: un portatile appena avviato trova i domain controller cercando via DNS i record `_ldap._tcp` e `_kerberos._tcp` del proprio dominio, ricevendo le priorità e i pesi ponderati.

---

#### 4. Il Problema del Discovery: Quando Non Si Sa a Chi Chiedere

Una directory presuppone che **si conosca già l'indirizzo a cui inviare le query** (l'IP del server LDAP). Nel contesto mobile moderno, un dispositivo portatile entra in un ambiente estraneo (una nuova rete Wi-Fi) e deve stampare o proiettare uno schermo: **non sa quali dispositivi esistano, come si chiamino, né quale server gestisca la rete**.

>[!important] La Regola Aurea del Discovery Quando non si sa a chi chiedere, **si chiede a tutti: una domanda in multicast/broadcast sulla rete locale**. Il discovery **non è locale per scelta progettuale, è locale perché le trasmissioni in broadcast/multicast non scalano su scala geografica** oltre i router di confine.

| Proprietà Chiave        | Servizio di Directory (es. LDAP)                            | Servizio di Discovery (es. mDNS, DNS-SD)                                           |
| ----------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **Come si trova**       | Il client ne conosce l'indirizzo IP/DNS (Unicast).          | Il client non conosce nessuno: interroga in **multicast** locale.                  |
| **Ambito di Rete**      | Intera organizzazione o campus.                             | **Rete locale (singolo segmento LAN / dominio di broadcast)**.                     |
| **Natura del Dato**     | Valido ovunque, muta di rado (persone, ruoli, credenziali). | Valido **qui ed ora** (servizi raggiungibili in questo istante).                   |
| **Gestione delle Voci** | Un server dedicato inserisce, cancella e modifica le voci.  | Nessuna cancellazione esplicita: **la registrazione scade da sola tramite lease**. |

![[confronto_directory_vs_discovery.jpg]]

---

#### 5. Architetture di Discovery: Con Registro vs Senza Registro

Con Registro (Es. Jini, SLP con DA):
1. Client cerca il Registro in Multicast
2. Servizio si annuncia al Registro
3. Client interroga il Registro via TCP

Senza Registro (Es. mDNS / DNS-SD, SLP senza DA):
1. Client invia la DOMANDA STESSA in MULTICAST
2. Rispondono DIRETTAMENTE le istanze attive
3. Nessun server centrale: pura autonomia

![[discovery_con_registro_vs_senza_registro.jpg]]

#### A. Discovery con Registro (Lookup Service)

1. I servizi (es. una stampante di rete) contattano il **Registro Locale** e vi depositano il proprio annuncio con gli attributi di servizio.
2. Il client, appena collegato alla rete, invia **un solo multicast iniziale** per individuare l'indirizzo IP del Registro.
3. Ottenuto l'indirizzo, il client cessa l'uso del multicast e interroga il registro tramite normali connessioni unicast.

#### Il Meccanismo del Lease: Il Silenzio Diventa un'Informazione

In un ambiente distribuito mobile, un dispositivo portatile o una stampante vengono spenti o scollegati all'improvviso: **nessuno saluta prima di andarsene** inviando un messaggio esplicito di de-registrazione. 

La soluzione architetturale consiste nell'introdurre il **Lease (affitto a termine)**:
- La registrazione ha una scadenza prefissata concessa dal registro.
- Per rimanere visibile, il servizio deve rinnovare periodicamente il proprio lease prima del termine.
- **Se un servizio si spegne o si guasta, smette di rinnovare: il silenzio diventa un'informazione oggettiva e la registrazione scade da sola**.
- _Legame con la tolleranza ai guasti:_ Non potendo distinguere un nodo morto da uno lento, il lease rende il problema innocuo fissando a priori per quanti secondi si è disposti a mantenere una voce stantia (_stale_).

>[!example] Jini e il Fallimento di UDDI
>
>- **Jini (Sun Microsystems):** Il modello più puro con registro e lease (introdotto da Ken Arnold nel 1999). Invece di un semplice indirizzo IP, Jini scaricava dinamicamente nel client il codice Java (stub/proxy) dell'oggetto per interagire direttamente con la risorsa. È stato ritirato nel 2022 perché richiedeva una JVM ovunque e un server sempre attivo, ma ha lasciato al mondo il concetto di _lease_.
>- **UDDI (Universal Description, Discovery and Integration):** Promosso da IBM, Microsoft e SAP per creare un _registro globale mondiale dei Web Service_. **È fallito ed è stato chiuso nel 2005**: portando la discovery su scala mondiale si perdevano la _località_ (bisognava sapere a priori che UDDI esisteva, trasformandolo in una directory) e l'_automatismo_ (le voci venivano compilate a mano dagli amministratori). Non vince il sistema più completo e ambizioso, ma quello più economico da adottare.

#### B. Discovery Senza Registro (Peer-to-Peer Locale)

L'architettura alternativa elimina del tutto il registro centrale:

- Non c'è alcun componente da installare, configurare o manutenere.
- La domanda stessa viene inviata in **multicast a tutti i nodi del segmento di rete**.
- **Risponde chi si riconosce nella domanda:** ciascun dispositivo è autorevole per se stesso.
- L'elenco finale delle risposte si compone dinamicamente in memoria al momento della richiesta; poiché i dispositivi rispondono in modo asincrono e indipendente, **nessuno può stabilire con certezza quando le risposte siano terminate**.
- **Il compromesso ingegneristico:** Si paga il costo di un pacchetto multicast per ogni singola ricerca effettuata, ma si guadagna l'assenza totale di infrastruttura.

>[!note] SLP (Service Location Protocol - RFC 2608) Lo standard IETF **SLP** supporta nativamente entrambe le architetture tramite tre ruoli:
>
>- **UA (User Agent):** Il client che cerca.
>- **SA (Service Agent):** Chi eroga il servizio.
>- **DA (Directory Agent):** Il registro centralizzato opzionale. Se nella LAN è presente un DA, il protocollo funziona _con registro_; se il DA non risponde, ripiega automaticamente sulla modalità _senza registro_ tramite interrogazioni dirette tra UA e SA.

---

#### 6. mDNS e DNS-SD: Lo Standard che Ha Vinto

La soluzione dominante odierna (alla base di Apple Bonjour e Linux Avahi) non ha inventato protocolli complessi: ha preso i messaggi e i record del DNS e li ha trasposti su una rete locale distribuita senza server.

#### mDNS (Multicast DNS - RFC 6762)

- **Toglie il server DNS, ma non toglie il nome:** serve quando **si conosce già il nome** dell'host ma non si dispone di un server.
- Riservato al dominio speciale **.local**.
- L'interrogazione viene inviata all'indirizzo multicast `224.0.0.251` sulla porta UDP:

```
dig @224.0.0.251 -p 5353 MacBook-Air-5.local A
```

La domanda raggiunge tutta la LAN; risponde unicamente la macchina che si riconosce in quel nome (`MacBook-Air-5.local. 120 IN A 192.168.1.47`)30. Il valore di **TTL (120 secondi)** funge esattamente da **lease locale**.

#### DNS-SD (DNS Service Discovery - RFC 6763)

Chi entra in una stanza non conosce il nome del laptop altrui: cerca un servizio generico (es. _«una stampante IPP»_). DNS-SD struttura le interrogazioni concatenando **tre livelli gerarchici di record DNS standard**:

1. Record PTR ===> Mappa il tipo di servizio nelle istanze attive presenti in rete.
2. Record SRV ===> Risolve l'istanza scelta nell'Hostname e nella Porta di ascolto.
3. Record TXT ===> Restituisce gli attributi descrittivi (chiave=valore) della risorsa. 
4. (Record A) ===> Risolve l'Hostname nell'Indirizzo IP tramite mDNS.

![[risoluzione_dnssd_mdns_record.jpg]]

| Livello Record     | Nome del Record Richiesto              | Valore Restituito          | Significato Operativo                                                        |
| ------------------ | -------------------------------------- | -------------------------- | ---------------------------------------------------------------------------- |
| **PTR**            | `_ipp._tcp.local`                      | `Stampante Segreteria`     | **Scoperta delle Istanze:** elenca chi offre la stampa IPP sulla LAN.        |
| **SRV**            | `Stampante Segreteria._ipp._tcp.local` | `hp-seg.local` porta `631` | **Punto di Accesso:** indica quale macchina contattare e su quale porta TCP. |
| **TXT**            | `Stampante Segreteria._ipp._tcp.local` | `Color=T Duplex=T`         | **Attributi del Servizio:** descrive le proprietà fisiche della periferica.  |
| **A** _(via mDNS)_ | `hp-seg.local`                         | `192.168.1.47`             | **Risoluzione Finale dell'IP**.                                              |

#### Ispezione Reale da Terminale

Su macOS (`dns-sd`) o Linux (`avahi-browse`) è possibile toccare con mano il protocollo:

- **Navigare i servizi presenti:**

```
dns-sd -B _ipp._tcp local.
```

Restituisce le risposte generate autonomamente da ciascuna stampante accesa nella LAN. Il comando **non termina mai spontaneamente**, poiché non esistendo un catalogo centrale nessuno può certificare che le risposte siano finite.

- **Risolvere i dettagli di una stampante:**

```
dns-sd -L "Stampante Segreteria" _ipp._tcp local.
```

Interroga i record `SRV` e `TXT` dell'istanza selezionata, estraendo porta, parametri fronte-retro e supporto al colore.

---

# Comunicazione, Routing e Rappresentazione dei Dati

Dopo aver analizzato i paradigmi di comunicazione ad alto livello applicativo (Socket, RPC/RMI, Messaggistica), la domanda architetturale di fondo diventa: **come vengono effettivamente instradati e consegnati i messaggi dal sistema di comunicazione sottostante?** Inoltre, una volta che i bit giungono a destinazione attraverso la rete, **come fanno due macchine con architetture hardware ed endianness differenti a interpretare correttamente le medesime strutture dati?**

---

#### 1. I Tre Livelli: Nomi, Indirizzi e Route

La consegna dei messaggi si articola attraverso una catena di mappature che collega l'astrazione applicativa all'infrastruttura di rete fisica:

![[mapping_nome_indirizzo_route_dispensa11.jpg]]

1. **Nome:** Identifica univocamente l'entità logica astratta (es. URL o hostname).
2. **Indirizzo:** È orientato alla comunicazione e specifica l'access point o la collocazione logica (es. indirizzo IP). Come per i nomi, gli indirizzi possono essere _piatti o partizionati_, _statici o dinamici_, _individuali o di gruppo (multicast)_.
3. **Route (e Routing):** È il cammino effettivo composto da una sequenza di nodi e router intermedi necessari per far pervenire il pacchetto dalla sorgente al destinatario finale.

>[!important] Requisiti di un Buon Algoritmo di Routing Un algoritmo di routing deve garantire contestualmente: **correttezza**, **semplicità**, **robustezza** (tolleranza a guasti di link e variazioni di topologia), **stabilità della soluzione**, **ottimalità** del percorso e **fairness** (equità nell'allocazione delle risorse tra flussi concorrenti).

---

#### 2. Tassonomia e Classificazione del Routing

Le strategie di instradamento si classificano ponendosi tre interrogativi fondamentali7:

| Criterio Guida                      | Categorie Principali                                                     | Funzionamento e Proprietà Chiave                                                                                                                                                                                                                                                                                                                                                   |
| ----------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Chi prende le decisioni?**        | **1. Source Routing** <br>**2. Hop-by-Hop** <br>**3. Broadcast**         | - **Source Routing:** Il mittente specifica nell'header del pacchetto l'intero cammino esatto da percorrere. <br>- **Hop-by-Hop:** La decisione è demandata a ciascun router intermedio, che consulta la propria tabella locale; la sorgente non conosce il percorso globale. <br>- **Broadcast:** Inondazione a pioggia della rete (approccio molto costoso in termini di banda). |
| **Chi attua le decisioni?**         | **1. Centralizzato** <br>**2. Distribuito** <br>**3. Ibrido/Intermedio** | - **Centralizzato:** Un gestore logico unico calcola e impone le rotte ottimali a tutti i nodi. - **Distribuito:** Non esiste un centro unico di controllo; i router cooperano scambiandosi informazioni di stato.                                                                                                                                                                 |
| **Quando sono prese le decisioni?** | **1. Statico (Non Adattativo)**<br>**2. Dinamico (Adattativo)**          | - **Statico (Deterministico):** Le tabelle vengono configurate a priori e non cambiano a fronte di variazioni di carico. <br>- **Dinamico (Adattativo):** Le rotte si aggiornano continuamente e si adattano allo stato della rete, al traffico e ai guasti sopraggiunti.                                                                                                          |

![[classificazione_routing_architetture.jpg]]

---

#### 3. I Problemi Fondamentali nel Routing (Patologie di Rete)

Nei sistemi distribuiti reali, i router dispongono di code e memorie tampone (buffer) di dimensioni finite per assorbire i picchi di asincronismo. Quando la velocità di ingresso supera quella di smaltimento, emergono tre patologie critiche:

| Congestione       | Saturazione buffer router   | Soluzioni: drop, choke, quote    |
| ----------------- | --------------------------- | -------------------------------- |
| Deadlock (Stallo) | Dipendenza circolare buffer | Blocco totale della propagazione |
| Livelock          | Loop perpetuo di routing    | Soluzione: decremento TTL        |

![[patologie_routing_congestione_deadlock_livelock.jpg]]

1. **Congestione:** Più flussi indipendenti competono per le stesse risorse di rete saturando i buffer. Soluzioni operative:
    - _Scarto dei pacchetti (Packet Dropping):_ I pacchetti eccedenti vengono semplicemente eliminati.
    - _Pacchetti di Choke (Controllo di Flusso a ritroso):_ Notifiche inviate alla sorgente affinché rallenti la trasmissione.
    - _Numero massimo fisso (Crediti/Quote):_ Tetto prefissato al numero di messaggi circolanti.
2. **Deadlock (Stallo di Rete):** Si verifica quando si instaura una catena circolare di buffer saturi: ciascun router non può svuotare la propria coda perché il buffer del router successivo è pieno, provocando il blocco totale del flusso. Si contrasta con tecniche di _prevention_, _avoidance_ o _recovery_.
3. **Livelock:** I pacchetti continuano a viaggiare indefinitamente all'interno di un anello chiuso (routing loop) consumando risorse senza mai giungere a destinazione.
    - _Soluzione a priori:_ Algoritmi che mantengono traccia dei percorsi per impedire loop di routing.
    - _Soluzione a posteriori:_ Adozione del campo **TTL (Time-To-Live)** o _Hop Limit_ decrementato a ogni passo; raggiunto lo zero, il pacchetto viene scartato.

---

#### 4. Il Routing in Internet: L'Approccio IP

La rete Internet non è un unico grafo omogeneo, ma una federazione di **sottoreti**, ciascuna delle quali costituisce una distinta "unità di routing".

- **Routing a Due Livelli:** Il protocollo IP si preoccupa di recapitare il pacchetto alla sottorete di destinazione; la consegna finale all'interfaccia dell'host spetta poi alla tecnologia di rete locale (es. ARP ed Ethernet).
- **Filosofia di Progetto:** Strategie **dinamiche, adattative e distribuite**. I router cooperano tramite protocolli interni senza controllori centralizzati, adottando un'**organizzazione gerarchica** per contenere l'overhead e il numero di partecipanti alla decisione.
- **Instradamento Hop-by-Hop:** Ogni router esamina l'indirizzo IP di destinazione nell'intestazione e consulta la propria **tabella di routing locale** per scegliere l'interfaccia di uscita (_Next Hop_).

---

#### 5. Algoritmi a Confronto: Distance Vector vs Link State

La determinazione dinamica delle tabelle di routing si articola in due grandi famiglie algoritmiche:

- Distance Vector (Es. RIP):
	- Parla solo con i router vicini
	- Invia tutta la tabella nota
	- Convergenza lenta (problemi di loop)
- Link State (Es. OSPF):
	- Invia lo stato dei link a tutta la rete
	- Solo variazioni (LSA in flooding)
	- Calcolo locale di Dijkstra

![[distance_vector_link_state_confronto.jpg]]

| Proprietà Architetturale    | Distance Vector (es. RIP - RFC 1058 / RFC 1388)                                                     | Link State (es. OSPF - Open Shortest Path First)                                                                              |
| --------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Ambito di Comunicazione** | Parla **solo con i vicini immediati** adiacenti.                                                    | Comunica in **flooding broadcast con tutti i nodi** dell'area.                                                                |
| **Informazione Trasmessa**  | Invia l'intero vettore delle distanze stimate (_«Cosa so del mondo»_).                              | Invia solo lo stato dei propri link fisici diretti (_«Chi sono i miei vicini e quanto costano»_).                             |
| **Visione della Rete**      | Visione ristretta e locale (basata sulla fiducia nei vicini).                                       | **Mappa topologica globale completa** ricostruita in modo identico da ciascun router.                                         |
| **Velocità di Convergenza** | **Lenta convergenza:** la propagazione a catena dei guasti può generare transitori d'inconsistenza. | **Convergenza rapida e priva di loop:** ogni nodo calcola in proprio l'albero dei cammini minimi con l'algoritmo di Dijkstra. |
##### Studio di Caso: Distance Vector e Gestione dei Guasti

Consideriamo la topologia reale delle dispense con i router `A, B, C, D, E`:

- Il router **A** è connesso al link 1 (verso B) e al link 3 (verso D).
- Il router **B** è connesso al link 1 (verso A), al link 2 (verso C) e al link 4 (verso E).

Estratto delle tabelle a regime stabile:

|Destinazione|Next Link da A|Costo da A|Next Link da B|Costo da B|
|---|---|---|---|---|
|**A**|_locale_|0|1|1|
|**B**|1|1|_locale_|0|
|**C**|1|2|2|1|
|**D**|3|1|1|2|
|**E**|1|2|4|1|

>[!example] Cosa Accade in Caso di Guasto (Fault sul Link 4)?
>
>1. Il link 4 tra **B ed E si interrompe**.
>2. Il router B rileva la rottura e imposta immediatamente il costo verso E a **infinito (**$\infty$**)** nella propria tabella.
>3. Il protocollo RIP propaga l'aggiornamento. Poiché un router più vicino alla destinazione è ritenuto più autorevole, la riga di A verso E (che prima passava per il link 1 basandosi su B) deve essere ricalcolata: **A reindirizzerà il traffico per E attraverso il link 3 (via D ed E con percorso A-D-E)**.
>4. _Criticità del Distance Vector:_ Durante la fase di riallineamento transitorio, la lenta convergenza può innescare rimbalzi di pacchetti (_counting to infinity_) e perdita temporanea di dati prima della stabilizzazione.

---

#### 6. Rappresentazione dei Dati ed Eterogeneità

Una volta che il routing ha trasportato con successo il flusso di bit a destinazione, sorge il problema dell'**eterogeneità dei sistemi**5. Macchine diverse adottano rappresentazioni interne differenti:

- **Insiemi di Caratteri:** ASCII, EBCDIC, Unicode (UTF-8, UTF-16)5.
- **Numeri Interi:** Rappresentazione in complemento a 1 o complemento a 2, interi su 16, 32 o 64 bit.
- **Numeri Reali (Floating Point):** Dimensioni e formati differenti di mantissa ed esponente (standard IEEE 754 vs proprietari).
- **Endianness (Ordinamento dei Byte in Memoria):**
    - **Big-Endian (Network Byte Order):** Il byte più significativo (_MSB_) è memorizzato all'indirizzo più basso.
    - **Little-Endian (x86/ARM):** Il byte meno significativo (_LSB_) è memorizzato all'indirizzo più basso.

```
  Valore a 32 bit: 0x12345678
  Indirizzo Memoria:      [ 0x00 ]    [ 0x01 ]    [ 0x02 ]    [ 0x03 ]
  Big-Endian (Rete):        12          34          56          78
  Little-Endian (Host):     78          56          34          12
```

##### Le Due Soluzioni Ingegneristiche al Problema

1. **Conversione Punto-a-Punto (Ricevitore Converte):** Ciascun nodo trasmette nel proprio formato nativo; il ricevitore deve conoscere e convertire da qualsiasi formato sorgente6. Ottimizza le prestazioni se macchine omogenee parlano tra loro, ma richiede $N(N-1) \approx N^2$ routine di conversione complessive.
2. **Formato Comune Standard (Soluzione Adottata nei Sistemi Distribuiti):** Si fissa uno standard canonico unico613. Chi invia converte da nativo a standard; chi riceve converte da standard a nativo (richiede solo $2N$ conversioni).

---

#### 7. Marshalling, Unmarshalling e Serializzazione

Trasmettere strutture dati complesse in memoria (alberi, grafi, liste concatenate) richiede un'operazione preliminare fondamentale:

>[!important] Marshalling e Appiattimento (Flattening) In memoria locale, una struttura dati complessa è costituita da oggetti e puntatori a indirizzi esadecimali (es. `0x7fff40`). Tali puntatori hanno significato **esclusivamente nello spazio di indirizzamento locale di quel singolo processo**; spediti nudi su un'altra macchina causerebbero un crash immediato (_Segmentation Fault_). Il processo di **Marshalling** esegue il _pointer chasing_ e il **flattening (appiattimento)**, trasformando la rete di puntatori e tipi di dato in una sequenza lineare (_stream continuo di byte_) auto-descrittiva pronta per essere instradata sul canale di rete. Sul lato ricevente, l'operazione inversa di **Unmarshalling** ricostruisce l'albero o la struttura allocando nuovi puntatori validi nella memoria locale del destinatario.

#### Standard di Rappresentazione Storici e Moderni

Nel tempo si sono affermati diversi standard _de jure_ o _de facto_:

- **XDR (External Data Representation - RFC 1832):** Definito da Sun Microsystems per il protocollo RPC/NFS; adotta una codifica binaria basata su allineamenti a multipli di 4 byte e convenzione Big-Endian.
- **CORBA CDR (Common Data Representation):** Standard binario ad alte prestazioni per invocazioni a oggetti remoti (supporta sia Big che Little Endian con tag descrittivo)13.
- **Java Serialization:** Meccanismo nativo del runtime Java (usato da Java RMI) che serializza tipi, dati e bytecode di classi.
- **Formati Testuali Strutturati (Web & Cloud):**
    - **XML (e SOAP):** Ampiamente usato nei Web Services d'impresa; altamente espressivo ma verboso e pesante da elaborare.
    - **JSON:** Formato testuale compatto, standard di fatto per le architetture REST, Web 2.0 e microservizi moderni per via dell'immediata integrabilità con i browser e il linguaggio JavaScript.

---
# Middleware e MPI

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

# **RPC e Indirect Communication**

I modelli di comunicazione a scambio esplicito di messaggi (come le socket BSD) operano a un **livello di astrazione molto basso**. Caricano l'intero onere sul programmatore: definire i protocolli a livello applicativo, costruire manualmente i pacchetti, superare le differenze di rappresentazione dei dati (endianness) e gestire i canali di connessione. Per superare queste complessità emergono due grandi famiglie architetturali di middleware:

1. **Remote Procedure Call (RPC):** Far sembrare un'invocazione di rete una comune chiamata a funzione locale.
2. **Indirect Communication (Comunicazione Indiretta):** Disaccoppiare le entità comunicanti nello spazio e nel tempo mediante intermediari.

---

### **1. Remote Procedure Call (RPC): Principi Fondamentali**

Tutti i linguaggi di programmazione imperativi e orientati agli oggetti possiedono il concetto nativo di **chiamata a procedura o funzione**. L'obiettivo cardine di RPC è **uniformare la programmazione distribuita a quella locale**, mascherando i dettagli di basso livello della rete.

> [!important] L'Origine Storica: Birrell e Nelson (1984) L'idea formale e la prima implementazione completa si devono a **Andrew Birrell e Bruce Nelson** (Xerox PARC, 1984). Introdussero i concetti fondamentali di **stub** e di **binding** dinamico su cui si fondano tutti i middleware RPC moderni.

#### **I Passi di una Chiamata RPC**

In una chiamata RPC, i parametri dell'invocazione viaggiano impacchettati in un messaggio di **richiesta** e il valore di ritorno in un messaggio di **risposta**:

![[architettura_rpc_client_server_passi.jpg]]

1. **Passo 1 (Chiamata locale):** Il processo client invoca localmente la procedura (es. `k = add(i, j)`) credendo di chiamare una funzione ordinaria.
2. **Passo 2 (Marshalling):** Il **Client Stub** intercetta la chiamata, raccoglie i parametri, converte i formati dati e li impacchetta in un messaggio binario auto-descrittivo.
3. **Passo 3 (Trasmissione):** Il sistema operativo del client trasmette il pacchetto attraverso la rete verso l'host remoto.
4. **Passo 4 (Ricezione):** Il sistema operativo del server riceve il pacchetto e lo consegna al **Server Stub** (o _Skeleton_) in ascolto.
5. **Passo 5 (Unmarshalling):** Il Server Stub estrae i parametri dal messaggio, riconvertendoli nelle strutture dati native della macchina server.
6. **Passo 6 (Esecuzione reale):** Lo stub del server effettua una vera chiamata locale alla funzione `add()` implementata dal processo server, raccoglie il valore calcolato e ripercorre l'intera trafila a ritroso per restituire il risultato `k` al client.

> [!tip] IDL (Interface Definition Language) Gli stub del client e del server **non si scrivono a mano**: vengono generati automaticamente da un compilatore apposito a partire da un file di testo che descrive l'interfaccia, scritto in un **Interface Definition Language (IDL)**.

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