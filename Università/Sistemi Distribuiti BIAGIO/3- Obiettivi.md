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