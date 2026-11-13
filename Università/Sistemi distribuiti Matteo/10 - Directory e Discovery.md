
## Servizi di Directory: Principi Fondamentali e Modelli di Dati

### Distinzione tra Naming e Directory

A differenza di un **servizio di nomi** (come il DNS tradizionale), che riceve un nome univoco e restituisce i relativi attributi (funzionamento tipo "pagine bianche"), un **servizio di directory** esegue il percorso inverso: il client specifica un insieme di attributi desiderati e il servizio restituisce tutte le entità che soddisfano tali requisiti (funzionamento tipo "pagine gialle").

- **Servizio di Nomi**: Risposta puntuale (1 nome $\rightarrow$ 1 insieme di attributi).
- **Servizio di Directory**: Selezione tramite filtro (1 insieme di attributi $\rightarrow$ 0, 1 o molte entità).

### Il Ruolo dello Schema

La ricerca per attributi presuppone che l'==🟡intera organizzazione condivida uno **schema** rigoroso==, ossia un vocabolario uniforme degli attributi. L'accordo preventivo sulla denominazione e sul significato delle etichette (ad esempio, definire in modo univoco l'uso di "stanza" rispetto ad "ufficio") costituisce il problema teorico e pratico più complesso nell'adozione di una directory.

### Asimmetria Operativa

Le directory mostrano un'asimmetria strutturale nei volumi di traffico:

- **Moltissime letture**: Consultazioni continue per autenticazione, rubriche e autorizzazioni.
- **Pochissime scritture**: Gli aggiornamenti avvengono raramente e solo da parte di soggetti autorizzati.

Per questo motivo, le directory non sono strutturate come database relazionali, ma sono sistemi fortemente ottimizzati per la **replica**, la **distribuzione ad albero** e la memorizzazione in **cache**.

---
## Dal Modello OSI X.500 al Successo di LDAP

### Lo Standard OSI X.500

Definito da ITU/ISO, X.500 descrive una base dati distribuita di informazioni su oggetti del mondo reale (utenti, dispositivi, servizi, applicazioni). La struttura si compone di:

- **DIB (Directory Information Base)**: L'intero database globale.
- **DIT (Directory Information Tree)**: La struttura ad albero gerarchica delle informazioni.
- **DUA (Directory User Agent)**: Il client che effettua le richieste.
- **DSA (Directory Service Agent)**: Il server responsabile di una porzione dell'albero DIT.

Analogamente alle zone del DNS, la DIB è partizionata tra più DSA che replicano e mettono in cache le informazioni per garantire affidabilità e velocità.

#### Il Distinguished Name (DN)

Ogni nodo dell'albero possiede un nome derivato dal cammino che va dalla radice alla foglia. Nella sintassi, il nome distinto (**Distinguished Name - DN**) si scrive partendo dalla foglia ed risalendo verso la radice, separando i nodi con virgole:

$$\text{cn=F. Jones, ou=Sales, o=ABC Ltd, c=AU}$$

_Significato delle abbreviazioni X.500_:

- `c` (_Country_): Paese
- `o` (_Organization_): Organizzazione
- `ou` (_Organizational Unit_): Unità organizzativa
- `cn` (_Common Name_): Nome completo
- `sn` (_Surname_): Cognome

_Differenza fondamentale rispetto al DNS_: Mentre nel DNS ogni etichetta è una stringa opaca non interpretata dal sistema, in X.500 ogni passo dell'albero è esplicitamente una coppia `attributo-valore`.

#### Operazioni in X.500 e Sintassi dei Filtri

1. **read**: Riceve un DN e restituisce i suoi attributi (comportamento analogo a un servizio di nomi; al più una risposta).
2. **search**: Cerca le voci che soddisfano determinati criteri. Richiede tre parametri:
    - **Base**: Il punto dell'albero da cui iniziare la ricerca (es. `ou=Ingegneria, o=Unife, c=IT`).
    - **Ampiezza (Scope)**: Solo il nodo base, i figli diretti, o tutto il sottoalbero.
    - **Filtro**: Condizione booleana sugli attributi formulata in notazione prefissa (operatore davanti).

_Esempi di filtri di ricerca_:

- Ricerca per cognome: `(sn=Stefanelli)`
- Ricerca complessa (AND logico `&`): `(&(objectClass=person) (ou=Ingegneria) (roomNumber=2A))`
- **Operazioni di Scrittura**: Aggiunta, modifica e cancellazione sono riservate a utenti autenticati con privilegi specifici.

### L'Affermazione di LDAP (Lightweight Directory Access Protocol)

Nato nel 1993 come protocollo leggero per consentire a client TCP/IP di interrogare directory X.500 senza sostenere il peso della pila di protocolli OSI, LDAP ha finito per sostituire completamente lo standard originario. Oggi "Directory" e "Server LDAP" sono usati come sinonimi.

- **Cosa ha ereditato da X.500**: La struttura ad albero (DIT), i DN e il concetto di schema.
- **Cosa ha semplificato**: Ha unificato `read` e `search` in un'unica operazione di ricerca, ha adottato TCP/IP, ha semplificato le codifiche e ridotto il numero di operazioni.
- **Autenticazione**: Per accedere occorre autenticarsi; l'identità usata è essa stessa un DN contenuto nella directory (`dn: uid=cstefanelli, ou=people, dc=unife, dc=it`).
- **Localizzazione del Server LDAP**: Avviene tramite record DNS dedicati (es. `_ldap._tcp.unife.it`).

#### Saldatura tra DNS e LDAP tramite Domain Component (`dc`)

Nelle implementazioni concrete di LDAP, anziché usare la gerarchia geografica di X.500 (che richiedeva un'autorità mondiale mai nata), le etichette del dominio DNS diventano livelli dell'albero della directory attraverso l'attributo `dc` (_Domain Component_): `dc=unife, dc=it` corrisponde direttamente al dominio `unife.it`.

Ogni voce LDAP definisce la propria natura tramite la classe dell'oggetto (`objectClass`, es. `inetOrgPerson`), che stabilisce gli attributi obbligatori e quelli facoltativi. Gli attributi possono anche contenere valori multipli (es. più numeri di telefono o indirizzi e-mail).

#### Active Directory

**Active Directory (AD)** è l'implementazione Microsoft integrata nei sistemi operativi server. Un "dominio Windows" è sostanzialmente una directory LDAP integrata con un servizio di autenticazione (Kerberos). I client individuano i controller di dominio AD interrogando il DNS tramite i record **SRV** (`_ldap._tcp` e `_kerberos._tcp`), ottenendo l'elenco dei server con relative priorità, pesi e indicazioni specifiche sul sito geografico.

---
## Architetture di Discovery: Ricerca in Ambienti Incerti

Quando un host entra in una rete sconosciuta e necessita di un servizio (es. una stampante), non conosce gli indirizzi dei server, né i nomi delle risorse, né a chi chiedere.

Mentre una Directory presuppone la conoscenza preventiva dell'indirizzo del server, il sistema di **Discovery** risolve il problema dell'incertezza tramite il **multicast sulla rete locale**. Poiché il broadcast/multicast non scala su grandi reti, la Discovery è intrinsecamente **locale**.

### Confronto Strutturale: Directory vs Discovery

|Caratteristica|Directory|Discovery|
|---|---|---|
|**Come si trova il servizio**|Il client conosce l'indirizzo del server|Il client non conosce nessuno: invia richieste in **multicast**|
|**Ambito (Scope)**|Un'intera organizzazione|Una singola **rete locale** (segmento di rete)|
|**Dove risiedono le informazioni**|In un server dedicato centralizzato/distribuito|In un **registro locale**, oppure **distribuite su ogni singolo dispositivo**|
|**Gestione delle rimozioni**|Cancellazione esplicita della voce|La registrazione **scade autonomamente** (Lease)|
|**Natura dei dati memorizzati**|Dati stabili e globali (persone, credenziali, gruppi)|Dati dinamici e locali ("cosa è raggiungibile _qui e adesso_")|

---
## Discovery con Registro: Modello e Casi di Studio

In questa architettura si utilizzano due passaggi sequenziali:

1. **Integrazione iniziale**: Il client invia un messaggio multicast solo all'ingresso nella rete per trovare l'indirizzo del **Registro**.
2. **Interrogazione puntuale**: Trovato il registro, il client comunica direttamente con esso in modalità unicast tramite query per attributi.

```
[ Servizio / Host ] --( 1. Annuncio/Registrazione )--> [ Registro Locale ]
[ Client ]          --( 2. Multicast "Dov'è il registro?" )--> [ Registro Locale ]
[ Client ]          --( 3. Query unicast per attributi )-----> [ Registro Locale ]

```

### La Gestione dei Guasti: Il Meccanismo del Lease

Poiché i dispositivi in una rete locale possono disconnettersi improvvisamente (spegnimenti, disconnessioni Wi-Fi) senza inviare una notifica di de-registrazione esplicita, i registri non possono fare affidamento sui messaggi di disconnessione.

La soluzione consiste nell'invertire l'onere tramite il **Lease**:

- La registrazione di un servizio non è permanente, ma ha una **durata temporale dichiarata**.
- Il fornitore del servizio deve **rinnovare periodicamente** il lease prima della scadenza.
- Se il lease scade senza rinnovo, il registro rimuove automaticamente la voce. Il **silenzio** diventa un'informazione di avvenuta disconnessione.
- La durata del lease è stabilita dal registro stesso per proteggersi da dati stantii (_stale_). Questo meccanismo equivale concettualmente al **TTL (Time To Live)** del DNS.

### Casi di Studio: Jini e UDDI

- **Jini (Sun Microsystems)**: Esempio puro di discovery con registro (_Lookup Service_). Ha introdotto formalmente il concetto di lease nei sistemi distribuiti. Restituiva al client direttamente oggetti Java eseguibili anziché semplici indirizzi. Non è sopravvissuto (ritirato nel 2022) a causa dell'elevata complessità (richiedeva una JVM su ogni nodo e un'infrastruttura sempre attiva).
- **UDDI (Universal Description, Discovery and Integration)**: Tassonomia promossa da IBM, Microsoft e SAP per creare un unico registro mondiale dei Web Service aziendali. Ha fallito ed è stato chiuso nel 2005 perché, cercando di operare su scala globale, ha perso le due caratteristiche essenziali della discovery: la **località** e l'**automatismo** (le voci dovevano essere inserite a mano da amministratori).

---
## Discovery senza Registro e Standard Industriali

### Principio Funzionale

L'architettura priva di registro elimina qualsiasi componente centrale. Non esiste un punto di registrazione:

- Il client invia la domanda di ricerca direttamente in **multicast a tutti i nodi** della rete locale.
- Ogni dispositivo presente agisce come autorità per se stesso e risponde solo se offre il servizio richiesto.
- L'informazione non risiede in alcun database, ma viene **composta dinamicamente al momento** raccogliendo le risposte ricevute.

_Compromesso dell'architettura_: Si paga il costo di un messaggio multicast per ogni singola ricerca, ma si ottiene l'assenza totale di componenti da installare, configurare o gestire, eliminando qualsiasi _single point of failure_.

### Il Protocollo SLP (Service Location Protocol)

Definito da IETF, SLP dimostra che le due architetture (con o senza registro) possono coesistere nello stesso protocollo:

- **User Agent (UA)**: Il client che ricerca.
- **Service Agent (SA)**: Il dispositivo che eroga il servizio.
- **Directory Agent (DA)**: Il registro (opzionale).

Se nella rete è presente un DA, i SA si registrano presso di esso e gli UA lo interrogano. Se il DA non è presente, gli UA inviano le query direttamente in multicast ai SA.

### mDNS (Multicast DNS)

mDNS rimuove la necessità di un server DNS in reti locali isolate.

- **Dominio Riservato**: `.local`
- **Indirizzo Multicast**: `224.0.0.251` (porta UDP 5353).
- **Funzione**: Risolve un **nome già noto** in un indirizzo IP (non è ancora un sistema di discovery completo).

_Esempio di interrogazione mDNS via terminale_:

```
dig @224.0.0.251 -p 5353 MacBook-Air-5.local
```

Il resolver invia la domanda in multicast e il dispositivo interessato risponde dichiarando il proprio indirizzo e il TTL (lease) della risposta.

### DNS-SD (DNS Service Discovery)

DNS-SD completa mDNS aggiungendo la possibilità di cercare servizi per attributi mediante la sintassi strutturata dei record DNS tradizionali.

Se il nome richiesto termina in `.local`, DNS-SD opera via multicast senza server; se termina con un dominio standard (es. `unife.it`), la query viene inviata al server DNS unicast preconfigurato.

#### Struttura Multi-livello dei Record in DNS-SD

Per scoprire ed interrogare un servizio (es. stampanti IPP), DNS-SD impiega tre livelli consecutivi di record DNS:

```
[ Tipo di Servizio: _ipp._tcp.local ]
        |
        +---> PTR ---> "Stampante Segreteria._ipp._tcp.local"
        |
        +---> PTR ---> "Stampante Studenti._ipp._tcp.local"
                                |
                                v
               +----------------+----------------+
               |                                 |
               v                                 v
        SRV (Host &amp; Porta)               TXT (Attributi)
     "hp-seg.local:631"               "Color=T Duplex=T"
               |
               v
         mDNS (Record A)
         "192.168.1.47"

```

|Tipo Record|Nome del Record|Valore Restituito|Descrizione|
|---|---|---|---|
|**PTR**|`_ipp._tcp.local`|`Stampante Segreteria._ipp._tcp.local`|Mappa il tipo di servizio ai nomi delle istanze presenti.|
|**PTR**|`_ipp._tcp.local`|`Stampante Studenti._ipp._tcp.local`|Più record PTR indicano più istanze disponibili sul segmento.|
|**SRV**|`Stampante Segreteria._ipp._tcp.local`|`hp-seg.local` (porta 631)|Individua il nome dell'host target e la porta di ascolto.|
|**TXT**|`Stampante Segreteria._ipp._tcp.local`|`Color=T Duplex=T`|Contiene gli attributi chiave-valore specifici del servizio.|
|**A**|`hp-seg.local`|`192.168.1.47`|Risoluzione finale dell'host in indirizzo IP (eseguita via mDNS).|
Poiché nessuno possiede l'elenco completo delle risorse nella rete (le risposte provengono in modo indipendente da ciascun dispositivo), il comando di browsing (`dns-sd -B`) non termina autonomamente, a differenza delle normali query `dig`.

## Considerazioni Finali e Lezioni di Architettura

Dall'analisi evolutiva dei sistemi di Directory e Discovery emergono quattro concetti fondamentali:

1. **L'impossibilità del server spinge alla località**: La mancata conoscenza dell'indirizzo del server obbliga all'uso del multicast. Poiché il multicast non è scalabile oltre i limiti di un segmento di rete, la Discovery è intrinsecamente un fenomeno locale.
2. **Necessità strategica del Lease**: Nei contesti dinamici non è possibile fare affidamento su disconnessioni esplicite. L'uso di scadenze temporali gestite da chi custodisce il dato (lease/TTL) è l'unico modo efficiente per gestire le assenze non annunciate.
3. **Vittoria dei sistemi Senza Registro sul segmento locale**: Sebbene le architetture con registro siano diffuse in ambiti gestiti e strutturati, nei segmenti di rete ad-hoc i sistemi privi di registro hanno prevalso grazie all'azzeramento dei costi di amministrazione.
4. **Riutilizzo dell'esistente**: Le tecnologie di maggior successo commerciale (mDNS e DNS-SD) non hanno inventato nuovi protocolli di denominazione, ma hanno riutilizzato i formati di messaggio e i tipi di record del DNS preesistente, modificando unicamente il mezzo di trasporto da unicast a multicast.