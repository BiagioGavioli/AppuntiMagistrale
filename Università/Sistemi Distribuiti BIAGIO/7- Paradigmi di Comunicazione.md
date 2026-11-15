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