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