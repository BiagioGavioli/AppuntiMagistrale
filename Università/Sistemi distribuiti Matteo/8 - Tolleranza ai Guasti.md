## Il Concetto di Dependability e le Metriche di Sistema

Nei sistemi distribuiti la qualità del servizio in presenza di guasti viene definita dal termine ombrello **dependability**. In italiano le traduzioni tendono a perdere di precisione, sovrapponendo i concetti di _dependability_ e _reliability_ sotto l'unico termine "affidabilità", o confondendo _security_ e _safety_ con il termine "sicurezza".

#### La _dependability_ si articola in quattro componenti indipendenti:

1. **Disponibilità (Availability):** La probabilità (%) che un sistema sia pronto all'uso in un determinato istante. Viene misurata contrattualmente tramite la cosiddetta "regola dei nove" (Numero dei 9 dopo 99%).
2. **Affidabilità (Reliability):** La capacità di un sistema di funzionare continuativamente senza guasti per un determinato arco temporale. La metrica di riferimento è il **MTBF (Mean Time Between Failure)**, calcolato come: $$\text{MTBF} = \frac{\text{Tempo totale di servizio}}{\text{Numero di guasti}}$$
3. **Safety:** La garanzia che, in caso di arresto o guasto del sistema, non si verifichino conseguenze catastrofiche o danni fisici per le persone (attributo di primaria importanza nel settore del _manufacturing_).
4. **Manutenibilità (Maintainability):** La facilità con cui un sistema può essere riparato a seguito di un guasto. Nei sistemi distribuiti è di fondamentale interesse la capacità di rilevare e riparare automaticamente i guasti.
---
## La Catena Causale: Fault, Error e Failure

Un malfunzionamento si propaga attraverso tre stadi distinti:

$$\text{Fault (Guasto)} \longrightarrow \text{Error (Errore)} \longrightarrow \text{Failure (Fallimento del Sistema)}$$

- **Fault (Guasto):** La causa primaria, hardware o software.
- **Error (Errore):** Lo stato scorretto assunto dal sistema a tempo di esecuzione a causa del guasto.
- **Failure (Fallimento):** La deviazione dal comportamento corretto osservata dall'esterno (interruzione o malfunzionamento del servizio).

#### Esempi Concreti di Propagazione

- **Ambito Hardware/Rete:** Un cavo Ethernet danneggiato (_fault_) corrompe i pacchetti dati in transito (_error_), causando un fallimento della comunicazione o il crash dell'applicazione (_failure_).
- **Ambito Software:** Un bug presente nel codice sorgente (_fault_) genera un puntatore nullo o una variabile corrotta in memoria durante l'esecuzione (_error_), provocando il crash visibile dell'applicazione (_failure_).

#### Tipologie di Guasto (Fault)

I guasti possono classificarsi in base alla loro persistenza nel tempo:

- **Transiente:** Si verifica una sola volta e non si ripresenta.
- **Intermittente:** Si ripresenta a intervalli di tempo ciclici o casuali.
- **Permanente:** Permane in modo continuativo finché il componente guasto non viene riparato o sostituito.

---
## Classificazione dei Failure nei Sistemi Distribuiti

I fallimenti dei componenti (in particolare dei server e dei canali di comunicazione) si strutturano secondo livelli crescenti di gravità e complessità di gestione:

|Classe di Failure|Componente Coinvolto|Descrizione del Comportamento|
|---|---|---|
|**Fail-stop**|Processo|Il processo si arresta definitivamente (_halts_). Gli altri processi **possono** rilevare tale stato.|
|**Crash**|Processo|Il processo si arresta definitivamente. Gli altri processi **potrebbero non essere in grado** di rilevare tale stato.|
|**Omission**|Canale|Un messaggio inserito nel buffer di uscita non raggiunge mai il buffer di ingresso della destinazione.|
|**Send-omission**|Processo|Il processo esegue l'invio, ma il messaggio non viene depositato nel proprio buffer di uscita.|
|**Receive-omission**|Processo|Il messaggio perviene nel buffer di ingresso del processo, ma il processo non lo riceve/elabora.|
|**Timing**|Processo|Il server risponde correttamente nell'elaborazione ma non rispetta i vincoli temporali richiesti dall'applicazione (fondamentale nei servizi multimediali o con requisiti di QoS).|
|**Arbitrary (Byzantine)**|Processo o Canale|Comportamento del tutto arbitrario: invio di messaggi errati o falsificati a orari casuali, omissioni, arresti improvvisi o passaggi a stati non corretti (è il caso peggiore).|

---
## La Problematica del Rilevamento dei Guasti nei Sistemi Asincroni

La differenza fondamentale tra un guasto di tipo _fail-stop_ e un generico _crash_ non risiede nella natura del guasto stesso, bensì nelle **assunzioni sul sistema sottostante**.

In un **sistema asincrono** (in cui non esistono limiti temporali noti al ritardo dei messaggi né alla velocità di elaborazione dei processi), **un processo morto è del tutto indistinguibile da un processo lento**.

L'unico strumento disponibile per identificare un guasto è l'uso del **timeout**, che rappresenta una scommessa probabilistica e non una misura certa:

- **Timeout corto:** Aumenta la rapidità di reazione ma genera **falsi positivi** (si interviene dichiarando morto un processo che in realtà sta ancora elaborando).
- **Timeout lungo:** Riduce i falsi positivi ma lascia il guasto invisibile a lungo, mantenendo il servizio bloccato senza reazioni.

### Il Trade-off Ineliminabile: Completezza vs Accuratezza

Un rilevatore di guasti può essere:

1. **Completo:** Se prima o poi sospetta tutti i processi effettivamente morti (ottiene ciò con timeout corti).
2. **Accurato:** Se non sospetta mai un processo che è ancora vivo (ottiene ciò con timeout lunghi).

> **Conclusione teorica:** In un sistema distribuito asincrono **non è possibile ottenere contemporaneamente completezza e accuratezza**. Un guasto non si può mai rilevare con certezza assoluta: **si sospetta**. Tutta la tolleranza ai guasti poggia teoricamente su un sospetto.

---
## Strategie di Ridondanza e Mascheramento dei Guasti

L'obiettivo ideale della tolleranza ai guasti è il **mascheramento del guasto** (_fault transparency_), ovvero la capacità del sistema di continuare l'elaborazione correggendo i guasti senza che l'utente finale se ne accorga.

Il mascheramento comporta costi in termini di latenza, numero di repliche e complessità computazionale; in certi contesti, il mascheramento vischioso può nascondere un degrado progressivo del sistema fino al crollo totale, rendendo preferibile una strategia di **fail-fast** (arresto immediato ed esplicito al manifestarsi dell'errore).

Per realizzare la trasparenza ai guasti si ricorre alla **ridondanza**, articolata in tre forme:

1. **Ridondanza di Informazione:** Aggiunta di bit supplementari ai dati originali per consentire la rilevazione o la ricostruzione dell'informazione corretta (es. checksum, codici CRC per il rilevamento e la correzione degli errori nei messaggi).
2. **Ridondanza Temporale:** Ri-esecuzione di un'azione a fronte di un errore (es. ri-invio di un messaggio non confermato, ri-esecuzione di una transazione fallita).
3. **Ridondanza Fisica:** Aggiunta di componenti hardware o processi fisici supplementari per sopperire alla perdita di elementi del sistema.

---

## Dimensionamento della Ridondanza Fisica e i suoi Limiti

Il numero di repliche fisiche ($n$) necessarie per garantire la continuità operativa dipende dalla tipologia di guasto che si intende tollerare ($k$ guasti contemporanei):

#### Tolleranza a $k$ Guasti di tipo Crash

Se un componente guasto si limita ad arrestarsi (_crash_ o _fail-stop_), qualsiasi componente che risponde dice la verità. Il problema si riduce a trovare almeno un componente attivo.

- **Formula:** Servono $k + 1$ processi/dispositivi.

#### Tolleranza a $k$ Guasti Arbitrari (Bizantini)

Un componente affetto da guasto bizantino può fornire risposte false o deliberatamente errate. Per determinare la risposta corretta occorre interrogare tutti i componenti e applicare un algoritmo di **votazione a maggioranza**. Affinché la maggioranza sia valida, le risposte corrette ($k+1$) devono superare quelle guaste ($k$).

- **Formula:** Servono $2k + 1$ processi/dispositivi.

**Rilevazione vs Mascheramento:**

- Con $2k$ repliche è possibile **rilevare** la discordanza tra le risposte, ma non si può determinare quale sia quella corretta.
- Con $2k + 1$ repliche la discordanza viene **mascherata** e il sistema estrae il valore corretto a maggioranza.

### Limite Fondamentale della Ridondanza Fisica: L'Indipendenza dei Guasti

I calcoli sulle repliche ($k+1$ e $2k+1$) presuppongono tassativamente che i guasti siano **statisticamente indipendenti**.

In contesti reali, l'indipendenza spesso decade per cause correlate:

- Stesso armadio _rack_, stessa linea di alimentazione elettrica o stesso aggiornamento firmware.
- **Errori di Progettazione Software:** Replicare un processo software in 3 copie identiche non protegge da un bug di programmazione. Se si verifica la condizione scatenante, tutte e tre le copie eseguiranno esattamente lo stesso errore nello stesso momento (es. se i 3 sensori dell'aereo si congelano simultaneamente, la ridondanza non permette di recuperare il dato corretto).

La ridondanza fisica protegge esclusivamente dai guasti hardware/operativi **indipendenti**, mentre risulta inefficace contro gli errori sistematici di progetto.
