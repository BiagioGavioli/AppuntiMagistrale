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
