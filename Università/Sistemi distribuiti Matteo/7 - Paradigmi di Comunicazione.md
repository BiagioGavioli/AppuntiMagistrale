
## Fondamenti e Tassonomia della Comunicazione tra Processi

La comunicazione tra processi in un ambiente locale o distribuito si avvale dello scambio di messaggi. Un **messaggio** è una struttura dati composta da due parti fondamentali:

1. **Header:** di lunghezza fissa, contenente metadati di controllo e instradamento.
2. **Corpo (Payload):** di dimensione variabile, contenente i dati effettivi inviati dal mittente al destinatario.

Le primitive di comunicazione operano a differenti livelli di astrazione:

- **Inter-Process Communication (IPC):** Scambio di messaggi a basso livello (es. _socket_).
- **Remote Invocation:** Meccanismi di invocazione remota ad alto livello (es. _RPC_, _RMI_).
- **Transazioni:** Astrazioni che garantiscono consistenza e specifiche semantiche di esecuzione.
- **Comunicazione Indiretta:** Modelli in cui l'interazione avviene tramite entità terze.

Indipendentemente dal livello di astrazione, i processi richiedono la registrazione presso un **servizio di nomi** per consentire l'identificazione e l'instradamento dei messaggi.

### Le Dimensioni Ortogonali della Comunicazione

I modelli di comunicazione si classificano analizzando due dimensioni indipendenti (ortogonali):

1. **Designazione:** La modalità con cui vengono identificati il processo sorgente e il processo destinatario.
2. **Sincronizzazione:** Il livello di coordinamento temporale imposto tra i processi comunicanti durante l'invio e la ricezione.

---

## Schemi di Designazione e Modelli di Disaccoppiamento

La designazione stabilisce il grado di conoscenza reciproca richiesto tra i partecipanti alla comunicazione.

### Schemi Diretti (Simmetrici e Asimmetrici)

Negli schemi diretti si instaura un canale di comunicazione in cui i messaggi fluiscono direttamente tra le parti.

- **Diretto Simmetrico:** Sia il mittente sia il destinatario devono conoscersi esplicitamente e reciprocamente.
    - _Primitive:_ `send(ProcessD, message)` / `receive(ProcessM, message)`.
    - _Esempio applicativo:_ Le **pipe in Unix**. Il processo padre e il processo figlio condividono i descrittori di file (`fd[0]` per la lettura, `fd[1]` per la scrittura) e si scambiano dati attraverso il kernel mediante le chiamate di sistema `read()` e `write()`.
- **Diretto Asimmetrico:** Il mittente conosce esplicitamente il destinatario, mentre il destinatario può accettare messaggi da un qualsiasi processo mittente.
    - _Primitive:_ `send(ProcessD, message)` / `receive(AnyProcess, message)`.
    - _Esempio applicativo:_ Il modello **Client/Server tramite socket stream (TCP) in Unix**. Il client esegue una `connect()` verso una porta e un indirizzo IP specifici (conosce il server), mentre il server si pone in ascolto tramite `listen()` ed esegue una `accept()`, accettando connessioni da un client generico. La `accept()` genera un nuovo socket descrittore (`ns`) dedicato a servire lo specifico client, consentendo la gestione concorrente (es. tramite `fork()`) o sequenziale delle richieste.

### Schemi Indiretti e Disaccoppiamento

Gli schemi diretti impongono che i processi si conoscano e siano attivi simultaneamente. Gli schemi indiretti superano queste rigidità introducendo un terzo oggetto intermedio (es. una _mailbox_), il quale esiste indipendentemente dai processi e sopravvive a essi.

- _Primitive:_ `send(mailbox, msg)` / `receive(mailbox, msg)`.

L'adozione di un oggetto intermedio introduce due forme fondamentali di disaccoppiamento:

- **Disaccoppiamento Spaziale (Referenziale):** Mittente e destinatario comunicano senza conoscere i rispettivi indirizzi di rete o identità. Richiede un livello architetturale che curi l'instradamento.
- **Disaccoppiamento Temporale:** Mittente e destinatario comunicano senza la necessità di essere attivi nello stesso momento. Richiede un livello architetturale dotato di supporto di memorizzazione persistente.

#### Matrice del Disaccoppiamento Spaziale e Temporale

Le due proprietà di disaccoppiamento sono fra loro indipendenti, dando luogo alle seguenti quattro combinazioni:


|                                | Accoppiati nel Tempo        | Disaccoppiati nel Tempo                        |
| ------------------------------ | --------------------------- | ---------------------------------------------- |
| **Accoppiati nello Spazio**    | RPC, Socket, Telefonata     | Mailbox, Posta elettronica                     |
| **Disaccoppiati nello Spazio** | Multicast IP, Bus di eventi | Publish/Subscribe con persistenza, Tuple Space |


_Nota sul Multicast IP:_ Disaccoppia nello spazio ma non nel tempo; un processo non in ascolto nell'istante esatto dell'emissione perde il messaggio.

### **Esempio di Schema Indiretto: Il Modello Tuple Space**

Il **Tuple Space** (Spazio delle Tuple) è una celebre astrazione di memoria condivisa distribuita che realizza la comunicazione e la sincronizzazione indiretta.

- **Struttura:** Uno spazio di tuple è un insieme strutturato di relazioni intese come contenitori di attributi/valori (es. `{Antonio, Cesare, msg1}`).
- **Operazioni Fondamentali:**
    - `Out`: Inserisce una tupla nello spazio di tuple.
    - `In`: Estragga e rimuove una tupla dallo spazio che corrisponde a un determinato pattern (può bloccare il lettore se non vi sono match).
    - `Read`: Legge i dati di una tupla corrispondente senza estrarla o rimuoverla.
- **Implementazioni celebri:** Linda, JavaSpaces, sistemi _blackboard_ nella programmazione logica.


## Sincronizzazione, Blocco e Gestione dei Buffer

### Sincronizzazione: Comunicazione Sincrona vs. Asincrona

La sincronizzazione definisce il grado di attesa correlato all'esecuzione della primitiva di comunicazione:

- **Comunicazione Sincrona:** Implica l'attesa del completamento dell'interazione con il pari. Si distinguono due casi principali:
    1. Il mittente attende fino a quando il messaggio è stato consegnato al buffer/processo destinatario.
    2. **Sincronizzazione Estesa (Rendez-vous):** Il mittente prolunga l'attesa fino al completamento dell'elaborazione del servizio richiesto da parte del destinatario (ovvero fino alla ricezione della risposta finale). Tipico dei modelli RPC/RMI derivati dai concetti di CSP e occam.
- **Comunicazione Asincrona:** Il mittente consegna il messaggio al middleware di comunicazione e riprende immediatamente la propria esecuzione. Non vi è attesa dell'esito della consegna né del risultato dell'elaborazione.

#### Gestione dell'Asincronismo in Unix

La comunicazione asincrona comporta una notevole complessità implementativa. In ambiente Unix, un esempio è rappresentato dalle **socket asincrone guidate dai segnali**:

1. Si associa il segnale di I/O a una funzione di gestione: `signal(SIGIO, io_handler)`.
2. Si configurano le socket (datagram o stream) rendendole asincrone tramite funzioni dedicate (`set_up_async`).
3. Il programma principale entra in un ciclo di attesa spenta (`pause()`).
4. All'arrivo dei dati, il segnale `SIGIO` attiva l'handler `io_handler()`, il quale utilizza la chiamata `select()` con maschere di bit (`FD_SET`, `FD_ISSET`) per identificare quale descrittore di socket è pronto per la lettura (`recvfrom()`) o per la gestione delle connessioni (`accept()`).

### Primitive Bloccanti e Non-Bloccanti

Mentre la sincronicità è una proprietà semantica della comunicazione, il **blocco** è una decisione di ambito puramente **locale al processo**:

- **Primitive Bloccanti:** La chiamata di sistema non restituisce il controllo al programma fino a quando il buffer locale non può essere riutilizzato (in invio) o il messaggio non è presente nel buffer locale (in ricezione).
    - _Send Bloccante:_ Non termina finché il buffer di invio del mittente non è riutilizzabile.
    - _Receive Bloccante:_ Non termina finché il messaggio non è stato copiato nel buffer del ricevente.
- **Primitive Non-Bloccanti:** La chiamata restituisce immediatamente il controllo al processo, consentendogli di proseguire, ma l'operazione di I/O continua in sottofondo impegnando il buffer.
    - _Gestione del completamento:_ Richiede meccanismi specifici come l'interrogazione periodica (polling), l'attesa differita o la notifica asincrona tramite segnali.
    - _Vantaggi:_ Massima flessibilità ed evitamento dei blocchi indeterminati.
    - _Svantaggi:_ Elevata complessità nella programmazione, nella verifica dello stato dei partner e nelle fasi di testing e debugging.

### Analisi Incrociata: Sincronicità e Blocco

La distinzione fondamentale risiede nel significato del ritorno della chiamata: _quando la_ _send_ _ritorna, il mittente ha ottenuto informazioni sullo stato del destinatario?_ Se la risposta è no, la comunicazione è asincrona, anche laddove il processo sia rimasto bloccato in attesa del middleware.

#### Matrice di Confronto e Casi d'Uso

|Sincronizzazione e Blocco|Esempio Reale|Esempio Tecnico|
|---|---|---|
|**Sincrona Bloccante**|La telefonata: si attende che l'altro risponda e interagisca.|RPC / RMI; richiesta HTTP/socket con attesa bloccante della risposta.|
|**Sincrona Non-Bloccante**|Raccomandata con A/R: si prosegue la vita, ma la ricevuta conferma l'arrivo.|Costrutti `future` / `promise` / `async/await`: la funzione ritorna subito, il risultato si ritira in seguito.|
|**Asincrona Non-Bloccante**|Imbucare una lettera standard: nessuna attesa, nessuna notifica di ritorno.|`sendto` su socket UDP; socket impostate in modo non bloccante; MPI `Isend`.|
|**Asincrona Bloccante**|Consegna allo sportello postale: si attende in coda, ma si sa solo che l'impiegato ha preso la lettera.|`write()` su socket TCP bloccante: si attende spazio nel buffer di sistema, ma la funzione ritorna senza garantire che il server remoto abbia letto o ricevuto i dati.|

_Nota applicativa:_ Nei sistemi reali, per prevenire blocchi indefiniti dovuti all'inaccessibilità dei servitori, si introducono sistematicamente i meccanismi di **time-out**.

### Buffer Applicativi e Buffer di Sistema

L'architettura di rete prevede due livelli distinti di bufferizzazione:

![[Pasted image 20261020122355.png|700]]

1. **Buffer Applicativi:** Aree di memoria gestite direttamente dall'applicazione. Ospitano un messaggio alla volta; la criticità risiede nel determinare _quando_ l'applicazione può sovrascriverle in sicurezza.
2. **Buffer di Sistema:** Code gestite dal middleware o dal protocollo di trasporto situate tra la trasmissione e la ricezione. La loro presenza e stabilità condizionano la persistenza e la capacità di disaccoppiamento temporale.

#### Impatto della Dimensione del Buffer di Sistema

La dimensione del buffer determina quanti passi di vantaggio il mittente può accumulare rispetto al ricevente:

|Dimensione Buffer|Comportamento della `send`|Capacità di Precedere|Impatto Visibile|
|---|---|---|---|
|**Dimensione Zero (Nessun Buffer)**|Si blocca sempre, fino all'esecuzione della `receive` corrispondente.|0 passi (_Rendez-vous_ stretto).|Rilevato dal mittente a ogni singolo invio.|
|**Dimensione Finita (**$N$**)**|Si blocca o segnala errore solo quando il buffer è saturo.|Al più $N$ messaggi.|Rilevato dal mittente solo in condizioni di carico elevato.|
|**Dimensione Illimitata**|Non si ferma mai per ragioni di buffer.|Numero arbitrario di passi.|Invisibile finché non si esaurisce la memoria fisica o il ritardo diventa critico.|

Nel caso di buffer finiti ($N$), per evitare il traboccamento è necessario un meccanismo di retroazione dal ricevente verso il mittente: questo è il **controllo di flusso** (es. la _finestra annunciata_ nei segmenti TCP).

## Persistenza, Comunicazione di Gruppo e Semantiche di Affidabilità

### Persistenza della Comunicazione

- **Comunicazione Transiente:** Il middleware memorizza il messaggio unicamente se sia il mittente sia il destinatario sono contemporaneamente attivi. In caso di disconnessioni o guasti lungo il canale, il messaggio viene scartato. (Esempio: socket a livello trasporto).

- **Comunicazione Persistente:** Il middleware conserva il messaggio all'interno di un supporto di memorizzazione stabile fino all'avvenuta consegna. Il mittente può terminare l'esecuzione subito dopo l'invio e il destinatario può non essere attivo al momento della trasmissione. (Esempio: servizi di posta elettronica / SMTP).

### Comunicazione di Gruppo

La comunicazione di gruppo estende i modelli punto-a-punto verso schemi asimmetrici unici verso molti:

- **Broadcast (1:Tutti):** Invio generalizzato di un messaggio a tutti i processi appartenenti all'intero sistema.
- **Multicast (1:Molti):** Invio mirato di un messaggio a uno specifico sottoinsieme di processi del sistema.

Mentre broadcast e multicast sono nativamente supportati a livello di rete e trasporto, la loro implementazione a **livello applicativo** richiede la costruzione di **reti di overlay**. Una delle principali problematiche aperte nella comunicazione di gruppo riguarda la gestione delle risposte, che può prevedere:

- Assenza di attesa delle risposte.
- Attesa della prima risposta valida.
- Attesa di un numero $K$ prefissato di risposte.
- Attesa della totalità delle risposte da parte di tutti i membri del gruppo.

