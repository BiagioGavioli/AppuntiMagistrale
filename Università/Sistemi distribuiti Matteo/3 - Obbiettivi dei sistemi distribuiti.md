
## Architettura logica e ruolo del Middleware
L'obiettivo primario nello studio dei sistemi distribuiti è il passaggio dal sistema fisico a una sua **astrazione logica**. Questo processo permette di gestire meglio l'eterogeneità dell'hardware e del software coinvolti.

### Middleware

![[Pasted image 20260923154603.png|300]]

Il middleware è uno strato che si estende su più macchine eterogenee, offrendo alle applicazioni una singola interfaccia coerente.

- **Ruolo:** Svolge nei sistemi distribuiti la stessa funzione che il sistema operativo svolge nei computer singoli.

- **Funzioni Principali:**
    - Gestione delle risorse.
    - Supporto alla comunicazione tra i processi (IPC).
    - Fornitura di servizi per la sicurezza.
    - Servizi di accounting.
    - Gestione e mascheramento dei guasti, inclusi i processi di ripristino.

- **Vantaggio:** Spostare queste funzioni a livello di middleware semplifica drasticamente lo sviluppo delle applicazioni finali.

## Obbiettivi 
La progettazione di un sistema distribuito si basa su alcuni pilastri strategici:

### Apertura (Openness)
Un sistema si definisce aperto quando i suoi componenti possono essere facilmente integrati in altri sistemi o usati da terzi.

- **Interoperabilità e Portabilità:** Raggiunte tramite la definizione di standard per la sintassi e la semantica dei servizi.
- **IDL (Interface Definition Language):** Strumento cruciale per specificare interfacce complete e neutrali, svincolate da specifiche tecnologie.

### Trasparenza
La trasparenza mira a far percepire il sistema distribuito come un unico sistema di elaborazione, nascondendo la complessità della distribuzione (astrazione).

|Forma di Trasparenza|Descrizione|
|---|---|
|**Accesso**|Stesse operazioni per accedere a risorse locali o remote.|
|**Locazione**|Accesso alle risorse senza conoscerne la posizione fisica.|
|**Concorrenza**|Più processi usano risorse condivise senza interferenze.|
|**Replicazione**|L'utente non sa che le risorse sono replicate.|
|**Guasti**|Alcuni guasti vengono nascosti all'utente.|
|**Mobilità**|Spostamento di utenti/risorse senza alterare il servizio.|
|**Performance**|Potenziamento del sistema per migliorare le prestazioni.|
|**Scalabilità**|Il sistema cresce senza cambiare struttura o algoritmi.|

**Nota critica:** La trasparenza totale non è sempre auspicabile. Esistono casi (es. servizi _location aware_, interazione tra diversi fusi orari o feedback su server lenti) in cui è preferibile esporre il grado di distribuzione all'utente.

### Scalabilità

La scalabilità è la capacità di un sistema di adattarsi alla crescita lungo tre direzioni:

1. **Dimensionale:** Capacità di aggiungere utenti e risorse senza cali di prestazioni.
	- _Nemico principale:_ La **centralizzazione** (servizi, dati o algoritmi centralizzati) che crea colli di bottiglia.
2. **Geografica:** Capacità di operare su distanze mondiali nonostante i ritardi di comunicazione.
	- Aspetti a cui porre attenzione: 
		- Primitive di comunicazione sincrone
		- Affidabilità della comunicazione
		- Schemi di comunicazione broadcast
3. **Amministrativa:** Facilità di gestione anche quando sono coinvolte organizzazioni indipendenti. È considerata la sfida più difficile a causa di ostacoli tecnologici e organizzativi (es. sicurezza).

#### Strategie per Migliorare la Scalabilità

- **Evitare la centralizzazione:** Adottare algoritmi decentralizzati dove la conoscenza è limitata ai nodi vicini.
- **Nascondere la latenza:** Utilizzare comunicazioni asincrone e modelli _fat-client_ (es. Ajax).
- **Partizionamento e Distribuzione:** Scomporre i componenti centralizzati e distribuirli su nodi diversi (es. DNS).
- **Replica e Caching:** Replicare dati/componenti per migliorare prestazioni e tolleranza ai guasti, affrontando però i problemi di consistenza.
	- Replica, replico il database lato server.
	- Caching, replico i dati per avvicinarli al client (tipicamente i dati hanno un tempo di vita).