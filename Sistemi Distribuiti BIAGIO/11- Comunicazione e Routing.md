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