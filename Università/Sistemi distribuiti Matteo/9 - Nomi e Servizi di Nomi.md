## Il Problema del Naming e i Livelli di Astrazione

L'identificazione e il ritrovamento delle entità è un problema comune a tutti i sistemi operativi, sia concentrati sia distribuiti. Nei sistemi distribuiti varia l'implementazione del meccanismo di risoluzione.

### Tipi di Nomi

Un **nome** è una costruzione linguistica utilizzata per distinguere univocamente un'entità all'interno di una collezione. Si distinguono due categorie principali:

1. **Nome Logico (Esterno)**: Human-readable, scelto frequentemente dall'utente (es. URL web, nomi di file).
2. **Identificatore (Interno)**: Definito dal sistema per l'uso esclusivo dei suoi componenti (es. ID di processi, ID di oggetti remoti). Un identificatore è **unico**, legato permanentemente alla medesima entità e **mai riutilizzato** (es. il Codice Fiscale).

I nomi si suddividono ulteriormente in base alla presenza di riferimenti posizionali:

- **Nomi Non Puri**: Contengono riferimenti diretti alla locazione dell'oggetto (es. URL). Risoluzione rapida, ma suscettibili a errori (es. _Error 404_) se la risorsa viene spostata.
- **Nomi Puri**: Esenti da riferimenti alla locazione (es. DOI). Sopravvivono allo spostamento dell'oggetto, ma richiedono un livello di risoluzione aggiuntivo.

### Gerarchia dei Livelli e Mapping

Il passaggio da un nome logico al raggiungimento fisico della risorsa richiede una serie di funzioni di corrispondenza (**Mapping**):

$$\text{Nome (Logico/Identificatore)} \xrightarrow{\text{Servizi di Nomi}} \text{Indirizzo Fisico/Access Point} \xrightarrow{\text{Protocolli di Routing}} \text{Route}$$

- **Nomi**: Di norma statici.
- **Binding Nome** $\rightarrow$ **Indirizzo**: Dinamico (regolato da parametri di validità temporale come il TTL).
- **Route**: Quasi sempre dinamiche.

---
## Spazio dei Nomi e Meccanismi di Risoluzione

Uno **spazio dei nomi** (_name space_) rappresenta l'insieme di tutti i nomi sintatticamente validi per un dato tipo di oggetto.

### Tipologie di Spazi dei Nomi

|Tipologia|Struttura|Esempi|Meccanismi di Risoluzione / Note|
|---|---|---|---|
|**Piatto (Flat)**|Nessuna struttura sintattica; il nome non contiene indizi sulla locazione.|PID Unix, chiavi in DHT, `cesare.stefanelli`|Meccanismi esterni (Broadcast, Home-based, DHT).|
|**Gerarchico (Strutturato)**|Organizzazione ad albero, basata su contesti e gerarchie.|Domain names (`www.ing.unife.it`)|La risoluzione segue la struttura del nome (es. DNS). Alta scalabilità.|
|**Descrittivo (Attribute-based)**|L'entità è associata a un insieme di attributi descrittivi.|Directory OSI X.500|Ricerca mediante directory e _discovery_; può restituire più entità.|

### Meccanismi di Risoluzione per Spazi Flat

Quando lo spazio dei nomi non offre supporto strutturale, si adottano tre strategie principali:

1. **Broadcast / Multicast**: Invio della richiesta a tutte le macchine del sistema. Risponde solo il nodo che conosce l'indirizzo dell'entità. **Limite**: Scarsa scalabilità (es. protocollo ARP).
2. **Home-based**: Per entità mobili. Un agente fisso (_home agent_ nella posizione d'origine dell'entità) traccia i continui cambi di indirizzo (_care-of address_) del nodo mobile. **Limite**: Inefficiente in contesti ad altissima dinamicità (es. Mobile IP).
3. **Distributed Hash Table (DHT)**: Impiego di funzioni hash distribuite tra nodi (sviluppate originariamente in contesti Peer-to-Peer) per posizionare e reperire i dati.

---
## Architettura dei Servizi di Nomi

In uno spazio gerarchico, un **Servizio di Nomi** (_Name Service_) memorizza le associazioni (_binding_) tra i nomi e gli attributi degli oggetti (indirizzi IP, server di posta, TTL, ecc.).

**Nota di distinzione**: Il servizio di nomi opera come le "pagine bianche" (dal nome noto agli attributi). Le operazioni inverse, basate sul reperire risorse partendo dalle caratteristiche (es. "trovare una stampante a colori nel dipartimento"), competono ai servizi di **Directory e Discovery** ("pagine gialle").

### Entità Coinvolte e Modelli di Invocazione

Un servizio di nomi coinvolge tre entità fondamentali:

1. **Cliente**: Richiede la risoluzione di un nome per ottenerne gli attributi.
2. **Fornitore del Servizio**: Registra e aggiorna il proprio nome e i relativi attributi sul Name Server.
3. **Name Server**: Custodisce i binding e gestisce sia i clienti in lettura che quelli in scrittura (il fornitore agisce da cliente nei confronti del Name Server).

Dal punto di vista del codice applicativo, la risoluzione può avvenire:

- **Esplicitamente**: L'applicazione invoca direttamente un'API di risoluzione (es. `getaddrinfo()`).
- **Implicitamente**: Gestita trasparentemente dal middleware o dalle librerie di rete a seguito di un'operazione di livello superiore (es. richiesta HTTP verso un URL).

### Modello Economico e Scalabilità

La progettazione dei servizi di nomi a grande scala si fonda su un'asimmetria operativa intrinseca:

$$\text{Risoluzioni (Letture/Clienti)} \gg \text{Registrazioni (Scritture/Fornitori)}$$

Poiché i nomi variano con frequenze bassissime (un nome può rimanere invariato per anni mentre viene risolto milioni di volte), è possibile:

1. **Replicare i dati** senza la necessità di coordinamenti sincroni complessi ed onerosi.
2. **Applicare il caching diffuso** a molteplici livelli (resolver, sistema operativo, browser) garantendo un alto _hit rate_.
3. **Accettare una coerenza temporaneamente incoerente (Eventual Consistency)**: L'uso del TTL definisce la finestra temporale di tolleranza per le informazioni obsolete in cambio di una scalabilità globale su scala Internet.

---
## Il Domain Name System (DNS)

Il DNS (regolato dalla specifica **RFC 1034**) rappresenta l'implementazione standard del servizio di nomi su Internet. Ha sostituito lo storico file unico e statico `/etc/hosts`, che aveva mostrato insuperabili limiti di scalabilità, costi di ridistribuzione ed elevata frequenza di collisione dei nomi.

### Struttura dello Spazio dei Nomi DNS

Lo spazio dei nomi DNS è organizzato come un albero gerarchico con una **Radice innominata** (`.`):

- **Sintassi delle etichette**: In notazione punto (_dot notation_), legge la gerarchia dalla foglia verso la radice.
- **Regole di lunghezza**: Ogni etichetta può contenere fino a un massimo di **63 caratteri**; il nome completo (FQDN) ha un limite massimo di **253 caratteri**. Le etichette sono _case-insensitive_.
- **Natura Logica**: La gerarchia è di tipo amministrativo/logico e non riflette la collocazione fisica dei nodi.

![[Pasted image 20261027170932.png|300]]
### Domini vs Zone e Organizzazione dei Server

È fondamentale scindere il concetto logico di **Dominio** da quello operativo di **Zona**:

- **Dominio**: Sottoalbero dello spazio dei nomi gerarchico (es. il dominio `unife.it` include `ing.unife.it` e `dmi.unife.it`).
- **Zona**: L'unità autonoma di amministrazione. Una zona rappresenta l'insieme di nomi gestiti direttamente da un singolo ente autorevole. Un dominio può essere frazionato in più zone tramite la **delega** (es. `ing.unife.it` può costituire una zona separata da `unife.it`).

#### Tipologie di Name Server

- **Server Primario**: Detiene il database autorevole originale della zona.
- **Server Secondari**: Mantengono copie aggiornate del database per garantire la tolleranza ai guasti e il bilanciamento del carico. I server della stessa zona vanno distribuiti su reti geografiche diverse.
- **Sincronizzazione della Zona**: L'aggiornamento dei secondari avviene tramite modello **Pull** (il secondario interroga il primario ad intervalli stabiliti) o **Push** (il primario notifica il secondario al variare dei dati).
- **Server Caching-Only**: Server privi di autorità per qualsiasi zona; memorizzano esclusivamente le risposte ottenute per velocizzare le query successive.
- **Server Forwarder**: Server che non eseguono la risoluzione iterativa direttamente, ma inoltrano le richieste a un altro resolver.

---
## Anatomia del Database DNS e Tipi di Record

Ogni zona gestisce un database composto da **Resource Records (RR)**. Ogni record si compone dei seguenti campi:

$$\langle \text{Nome}, \text{TTL}, \text{Classe}, \text{Tipo}, \text{Valore} \rangle$$

- **Classe**: Pressoché universalmente `IN` (Internet).
- **TTL**: Tempo espresso in secondi per la validità della memorizzazione in cache.

### Principali Tipologie di Record DNS

|Tipo|Nome Esteso|Significato del Valore|
|---|---|---|
|**SOA**|Start of Authority|Parametri di configurazione della zona (es. tempi di refresh, e-mail responsabile).|
|**A**|IPv4 Host Address|Indirizzo IPv4 a 32 bit espresso in dot notation.|
|**AAAA**|IPv6 Host Address|Indirizzo IPv6 a 128 bit.|
|**MX**|Mail Exchange|Nome del server di posta del dominio, associato a un valore di priorità.|
|**NS**|Name Server|Nome del server DNS autorevole per la zona.|
|**CNAME**|Canonical Name|Alias di un nome canonico all'interno del dominio.|
|**PTR**|Pointer|Utilizzato per la risoluzione inversa (da Indirizzo IP a Nome).|
|**HINFO**|Host Info|Descrizione dell'hardware e del sistema operativo dell'host.|
|**TXT**|Text|Testo arbitrario leggibile da applicazioni esterne.|
|**SRV**|Service Location|Definizione dell'host, della porta, del peso e della priorità per uno specifico servizio.|

### Gestione di Record Multipli e Bilanciamento del Carico

Un singolo nome può essere associato a più record del medesimo tipo per implementare ridondanza e ripartizione delle richieste:

#### Record MX (Posta Elettronica)

In presenza di molteplici record `MX`, il client ordina i tentativi in base al parametro di **priorità** (il valore numerico più basso ha la precedenza massima):

```
gmail.com.    IN    MX    5     gmail-smtp-in.l.google.com.
gmail.com.    IN    MX    10    alt1.gmail-smtp-in.l.google.com.
gmail.com.    IN    MX    20    alt2.gmail-smtp-in.l.google.com.
```

_I valori restituiti dai record MX indicano nomi logici e non IP fisici, permettendo di modificare le macchine sottostanti aggiornando esclusivamente i record_ _A_ _correlati._

#### Record SRV (Servizi specifici)

I nomi dei record `SRV` usano il prefisso `_Servizio._Protocollo` per evitare collisioni (es. `_sip._tcp.unife.it`). Gestiscono la priorità, la porta e un parametro di **peso** per la ripartizione del carico proporzionale tra server con la stessa priorità:

```
_sip._tcp.unife.it.   IN   SRV   10   60   5060   sip1.unife.it.
_sip._tcp.unife.it.   IN   SRV   10   40   5060   sip2.unife.it.
_sip._tcp.unife.it.   IN   SRV   20    0   5060   sip-riserva.unife.it.
```

_Nell'esempio sopra, a parità di priorità (10), il carico viene suddiviso con un rapporto 3:2 (60% e 40%) tra_ _sip1_ _e_ _sip2__. Il server_ _sip-riserva_ _(priorità 20) viene contattato solo se l'intero gruppo con priorità 10 non è raggiungibile._

---
## Il Processo di Risoluzione DNS

La risoluzione è la procedura con cui un **resolver** (il componente software di risoluzione sul client) interroga la rete DNS.

### Modalità di Interrogazione

1. **Query Ricorsiva**: Il client richiede al server DNS contattato di fornirgli la risposta finale completa o un errore esplicito. Il server si fa carico di effettuare tutte le interrogazioni intermedie.
2. **Query Iterativa**: Il server risponde con la migliore informazione in suo possesso (la risposta finale se autorevole/in cache, oppure il referral/riferimento al server di livello successivo più vicino).

![[Pasted image 20261028142803.png|415]]
### La Soluzione Adottata su Internet

Internet adotta un **approccio ibrido guidato dal server** (_Server controlled_):

- **Tratta Client** $\rightarrow$ **Local Name Server**: Query **Ricorsiva**. Il resolver locale del client delega il lavoro al DNS configurato nella propria scheda di rete (`dns.unife.it`).
- **Tratta Local Name Server** $\rightarrow$ **Gerarchia DNS Globale**: Query **Iterative**. I Root Server e i Top-Level Domain (TLD) Server non accettano query ricorsive per motivi di carico, ma forniscono solo risposte iterative/referral.
#### Esempio Pratico di Risoluzione Passo-Passo

Risoluzione dell'host `www.berkeley.edu` a partire dal client `cesare.ing.unife.it`:

1. **Client** $\rightarrow$ **Server Locale (****dns.unife.it****)**: Invia una query ricorsiva chiedendo l'indirizzo IP (record `A`) per `www.berkeley.edu`.
2. **Server Locale** $\rightarrow$ **Root Server**: Query iterativa. Il **Root** Server risponde: _"Non lo so, chiedi ai server della zona_ _.edu__"_ (fornendo gli IP di questi ultimi).
3. **Server Locale** $\rightarrow$ **Server** **.edu**: Query iterativa. Il TLD Server `.edu` risponde: _"Non lo so, chiedi al server autorevole_ _ns.berkeley.edu__"_.
4. **Server Locale** $\rightarrow$ **ns.berkeley.edu**: Query iterativa. Il server autorevole risponde fornendo l'indirizzo IP definitivo.
5. **Server Locale** $\rightarrow$ **Client**: Il server `dns.unife.it` restituisce la risposta al client e **salva il risultato in cache**.

Qualsiasi query successiva nello stesso dominio (es. `ftp.berkeley.edu`) permetterà al server locale di saltare i passaggi 2 e 3, interrogando direttamente `ns.berkeley.edu`.

### Impatto Strategico del Caching e Tuning del TTL

La scalabilità dell'architettura DNS si fonda sulla cache distribuita sui server intermedi:

- **Pianificazione delle Migrazioni**: Quando un amministratore deve spostare un servizio su una nuova macchina, abbona preventivamente il TTL a valori molto bassi (es. pochi secondi) qualche giorno prima dell'operazione. Una volta completata la migrazione e propagato il nuovo indirizzo IP, il TTL viene nuovamente alzato.
- **Bilanciamento del Carico Dinamico**: Qualora si utilizzi la tecnica di più record `A` per uno stesso nome per distribuire le connessioni tra più server web, si impostano **TTL estremamente bassi** per evitare che i client continuino a contattare macchine non più attive attingendo da informazioni stantie in cache.
