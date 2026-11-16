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

### 3. Le Tre Definizioni Classiche di Sistema Distribuito

La letteratura propone tre prospettive complementari:

1. **Definizione 1 — Tanenbaum, van Steen:** _"Un sistema distribuito è un gruppo di computer autonomi e indipendenti che appare ai propri utenti come un singolo sistema coerente."_
2. **Definizione 2 — Coulouris, et al.:** _"In a distributed system hardware or software components located at networked computers communicate and coordinate their actions only by passing messages."_ — definizione che tuttavia descrive in generale una rete di calcolatori.
3. **Definizione 3 — Leslie Lamport:** _"A distributed system is one in which the failure of a computer you didn’t even know existed, can render your own computer unusable."_

---

### 4. Conseguenze e Problemi Fondamentali

Dalle definizioni precedenti discendono direttamente tre problemi strutturali:

- **Concorrenza:** in ogni istante moltissime attività (gruppi di processi) possono trovarsi in esecuzione simultanea, anche in località differenti, tentando di accedere a risorse condivise.
- **Nessun tempo globale:** non è possibile ottenere una sincronizzazione perfetta degli orologi di una moltitudine di macchine connesse in rete (Lamport).
- **Fallimenti indipendenti:** oltre al crash delle singole macchine, possono verificarsi guasti di rete; inoltre, una macchina isolata dalla rete può continuare a eseguire la propria computazione localmente. In assenza di limiti temporali noti sui ritardi di comunicazione, **un nodo guasto e un nodo (o una rete) lento risultano indistinguibili dall'esterno**.

---

### 5. L'Assenza di Tempo Globale: Il Caso del Database Replicato

Per garantire tolleranza ai guasti e bassa latenza ai clienti, un conto corrente con saldo iniziale di **1000 €** viene replicato su due sedi (San Francisco e New York) che devono restare identiche. Avvengono quasi simultaneamente due operazioni:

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

Ogni nodo dispone di un proprio orologio hardware basato su un oscillatore al quarzo, caratterizzato da due grandezze:

- **Scarto (skew):** la differenza istantanea fra le letture di due orologi, $C_1(t) - C_2(t)$.
- **Deriva (drift):** la differenza tra le rispettive velocità di avanzamento; per il quarzo vale circa $10^{-6}$ ($\approx 0,1\text{ s}$ al giorno), rappresentando la causa che fa crescere progressivamente lo scarto.

I protocolli di sincronizzazione attenuano il fenomeno ma non lo eliminano:

- **NTP (Network Time Protocol):** stima l'offset sfruttando il _Round-Trip Time_ (RTT - durata totale, misurata in ms, per un pacchetto dati o segnale per viaggiare dalla sorgente alla destinazione e ritornare con un acknowledgment) del messaggio e assumendo percorsi simmetrici tra andata e ritorno, ipotesi violata su WAN asimmetriche; l'errore tipico è di alcuni millisecondi in LAN e decine di millisecondi su Internet.
- **PTP (Precision Time Protocol):** esegue la marcatura temporale direttamente nell'hardware di rete raggiungendo precisioni nell'ordine dei microsecondi, ma è applicabile solo in ambito locale con infrastruttura dedicata.

>[!important] Incertezza Irriducibile Per calcolare l'offset esatto occorrerebbe conoscere il ritardo esatto del singolo messaggio, cosa impossibile; con un solo scambio l'offset resta confinato in un intervallo ampio quanto l'RTT. Di conseguenza, **una marca temporale fisica non consente di stabilire con certezza quale di due eventi su nodi diversi sia avvenuto prima**. Per ordinare gli eventi di un sistema distribuito il tempo fisico non serve (Lamport, 1978).

---

### 7. La Relazione "Accaduto Prima" (_Happened-Before_, Lamport 1978)

Ciò che conta in un sistema distribuito non è _quando_ accade un evento, ma **quali eventi possono averne influenzati altri**. La relazione $\rightarrow$ (_happened-before_) è definita da tre regole:

1. Se $\alpha$ e $\beta$ appartengono allo stesso processo e $\alpha$ precede $\beta$ nell'esecuzione locale, allora $\alpha \rightarrow \beta$.
2. Se $\alpha$ è l'invio di un messaggio e $\beta$ è la sua ricezione, allora $\alpha \rightarrow \beta$.
3. **Proprietà transitiva:** se $\alpha \rightarrow \beta$ e $\beta \rightarrow \gamma$, allora $\alpha \rightarrow \gamma$.

Se non vale né $\alpha \rightarrow \beta$ né $\beta \rightarrow \alpha$, i due eventi sono **concorrenti (**$\alpha \parallel \beta$**)** e nessuno dei due può aver influenzato l'altro. La relazione $\rightarrow$ definisce pertanto un **ordinamento parziale** e non totale, poiché non tutte le coppie di eventi sono confrontabili.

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

![[multicast_totalmente_ordinato_database_bancario 1.jpg]]
#### B. Mutua Esclusione Distribuita

Più nodi si contendono l'accesso esclusivo a una risorsa condivisa senza alcun arbitro centrale, mantenendo ciascuno una coda locale ordinata per $(C_i, P_i)$:

1. **Richiesta:** $P_i$ incrementa $C_i$, inserisce `REQUEST(Ci, Pi)` nella propria coda e la invia a tutti.
2. **Ricezione:** ogni altro nodo inserisce la richiesta nella propria coda secondo la marca e risponde con `REPLY`.
3. **Ingresso:** un nodo entra nella sezione critica quando la propria richiesta è in testa alla coda **e** ha ricevuto la `REPLY` da tutti gli altri nodi.
4. **Uscita:** rimuove la richiesta dalla propria coda e invia `RELEASE` a tutti affinché la rimuovano dalle loro code.
5. **Proprietà:** garantisce mutua esclusione, assenza di deadlock e assenza di attesa indefinita.
6. **Costi e limiti:** richiede $3(N - 1)$ **messaggi** per ogni accesso critico, la conoscenza globale di tutti i nodi, canali affidabili e ordinati, e **non tollera guasti** (un singolo nodo bloccato che non invia la propria `REPLY` blocca tutti i partecipanti).![[mutua_esclusione_distribuita_lamport.jpg]]