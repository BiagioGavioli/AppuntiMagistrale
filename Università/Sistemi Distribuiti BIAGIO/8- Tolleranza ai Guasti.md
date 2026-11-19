Nei **sistemi NON distribuiti**, un guasto è quasi sempre **totale**: o l'intera macchina funziona, oppure si arresta del tutto. Nei **sistemi distribuiti**, invece, la caratteristica cardine è la presenza del **guasto parziale**: un componente (nodo, processo, switch o collegamento di rete) si blocca o fallisce, mentre il resto del sistema continua ad essere attivo ed operativo.

>[!important] L'Obiettivo della Tolleranza ai Guasti
> Progettare sistemi capaci di continuare a operare in presenza di guasti parziali, provvedendo in modo **automatico al ripristino del corretto funzionamento** (possibilmente senza che l'utente se ne accorga) e mantenendo tempi di risposta accettabili.

---

#### 1. Il Concetto di Dependability (Affidabilità Globale)

Un sistema tollerante ai guasti è definito **dependable**. La _dependability_ è una proprietà complessa che abbraccia quattro requisiti distinti:

| Termine Inglese     | Traduzione Italiana Corretta        | Definizione e Significato Operativo                                                                                  | Metrica / Esempio di Misura                                                    |
| ------------------- | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **Availability**    | **Disponibilità**                   | Probabilità che il sistema sia **pronto all'uso in un dato istante**.                                                | Percentuale di disponibilità (la "regola dei nove").                           |
| **Reliability**     | **Affidabilità** (in senso stretto) | Capacità di funzionare **in modo continuativo senza guasti** per un intervallo temporale.                            | **MTBF** (_Mean Time Between Failure_) = tempo di servizio / numero di guasti. |
| **Safety**          | **Sicurezza operativa**             | Garanzia che, in caso di guasto o arresto, **non si verifichino danni fisici alle persone o catastrofi ambientali**. | Cruciale in aviazione, automotive e manufacturing.                             |
| **Maintainability** | **Manutenibilità**                  | Facilità con cui un sistema guasto può essere **riparato (o auto-riparato)**.                                        | Rilevamento e ripristino autonomo (_self-healing_).                            |

>[!warning] Attenzione ai Falsi Amici nella Traduzione Italiana
>
>- Spesso in italiano si usa genericamente "affidabile" confondendo la **dependability** (il quadro d'insieme) con la **reliability** (il funzionamento continuativo).
>- Si usa erroneamente "sicuro" confondendo la **security** (protezione da attacchi e intrusioni malevole) con la **safety** (assenza di danni fisici e pericoli letali).

#### La "Regola dei Nove" (SLA e Contratti di Servizio)

| Disponibilità (%)                         | Tempo di Fermo Totale Ammesso all'Anno |
| ----------------------------------------- | -------------------------------------- |
| **99 %** (due nove)                       | **3,6 giorni**                         |
| **99,9 %** (tre nove)                     | **8,8 ore**                            |
| **99,99 %** (quattro nove)                | **53 minuti**                          |
| **99,999 %** (cinque nove - tipico telco) | **5,3 minuti**                         |
| **99,9999 %** (sei nove)                  | **32 secondi**                         |

>[!example] Availability vs Reliability: Il Paradosso del Millisecondo
> Consideriamo un sistema che smette di funzionare per **1 millisecondo ogni singola ora**:
>
>- La sua **disponibilità** è altissima: $\approx 99,99997\%$ (quasi sei nove).
>- La sua **affidabilità** è pessima: il suo **MTBF è inferiore a 1 ora** (non garantisce alcuna continuità di calcolo a lungo termine). _(Come termine di paragone, un comune hard disk moderno ha un MTBF dichiarato superiore a 1.000.000 di ore)_.

---

#### 2. La Catena di Propagazione: Fault $\rightarrow$ Error $\rightarrow$ Failure

I guasti non sono eventi isolati, ma l'origine di una reazione a catena:

![[catena_propagazione_guasti.jpg]]

1. **Guasto (Fault):** La causa primaria oggettiva (un difetto fisico o software).
2. **Errore (Error):** Lo stato interno anomalo o scorretto del sistema generato dal guasto (non sempre visibile all'esterno).
3. **Fallimento (System Failure):** La deviazione del comportamento del sistema rispetto alle specifiche pattuite; il momento in cui il servizio cessa di funzionare correttamente agli occhi dell'utente o dei client.

>[!example] Due Esempi Concreti di Propagazione
>
>- **Esempio Hardware/Rete:**
>    - _Fault:_ Un cavo Ethernet piegato o con contatti usurati.
>    - _Error:_ Bit invertiti o pacchetti corrotti nel buffer del driver di rete.
>    - _Failure:_ Timeout applicativo e caduta della connessione TCP del server.
>- **Esempio Software:**
 >   - _Fault:_ Un bug logico o un mancato controllo nel codice sorgente.
 >   - _Error:_ Un puntatore `null` a runtime o una variabile corrotta in memoria.
 >   - _Failure:_ Eccezione non catturata e crash del processo server.

#### Classificazione Temporale dei Guasti (Faults)

- **Transiente:** Si manifesta una sola volta e poi scompare spontaneamente (es. interferenza radio temporanea o raggio cosmico su RAM).
- **Intermittente:** Appare, scompare e si ripresenta a intervalli spesso casuali; è la tipologia più difficile da riprodurre e diagnosticare (es. contatto elettrico instabile).
- **Permanente:** Rimane attivo e costante finché il componente difettoso non viene fisicamente riparato o sostituito (es. cavo tranciato, disco bruciato).

---

#### 3. Tassonomia dei Fallimenti (Server Failures)

Quando il sistema fallisce verso l'esterno (_Failure_), il comportamento anomalo viene catalogato in base alla gravità:

![[tassonomia_fallimenti_server.jpg]]

| Tipologia di Fallimento           | Comportamento del Server                                                                                                                                                                                                                            | Impatto sul Sistema                                                                                                      |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Crash failure**                 | Il server smette improvvisamente di funzionare e si arresta definitivamente.                                                                                                                                                                        | Interruzione totale del servizio fornito dal singolo nodo.                                                               |
| **Fail-Stop**                     | Caso particolare di Crash in cui **gli altri nodi possono accorgersi con certezza** dell'avvenuto arresto.                                                                                                                                          | Facilita la rielezione o il subentro immediato delle repliche.                                                           |
| **Omission failure**              | Il server omette di rispondere a una richiesta8. Può essere: - _Receive-omission:_ il messaggio entra nel buffer del canale ma il processo non lo legge. - _Send-omission:_ il processo fa la `send()` ma il messaggio non esce dal buffer di rete. | Mancata erogazione di singole transazioni o richieste.                                                                   |
| **Timing failure**                | Il server calcola il risultato corretto ma **viola i vincoli temporali** stabiliti (troppo in anticipo o, più tipicamente, troppo in ritardo).                                                                                                      | Distruttivo nei sistemi real-time, multimediali e con requisiti stringenti di QoS.                                       |
| **Arbitrary failure (Bizantino)** | Il server esibisce un comportamento arbitrario: **può inviare risposte errate, contraffatte o agire in modo malevolo**.                                                                                                                             | Il caso peggiore in assoluto: non basta trovare chi risponde, occorre verificare se la risposta è autentica e veritiera. |

---
#### 4. Il Dilemma del Rilevamento: Rilevare vs Sospettare

Perché è così difficile gestire i guasti in un sistema distribuito? Perché distinguere un nodo guasto da un nodo vivo dipende dalle assunzioni temporali sul sistema:

>[!danger] Il Teorema di Impossibilità nei Sistemi Asincroni
> In un sistema asincrono (dove non esiste un limite massimo noto né al tempo di transito dei messaggi, né alla velocità dei processori), **un processo morto e un processo infinitamente lento sono formalmente indistinguibili**.

L'unico strumento ingegneristico a disposizione è il **timeout**, ma il timeout non è una misurazione oggettiva: è una scommessa statistica.

![[rilevamento_guasti_timeout.jpg]]

#### Completezza vs Accuratezza

Un rilevatore di guasti (_Failure Detector_) ideale dovrebbe possedere due proprietà:

1. **Completezza:** Prima o poi sospetta chiunque sia realmente morto (garantita da timeout corti).
2. **Accuratezza:** Non sospetta mai chi è in realtà ancora vivo (garantita da timeout molto lunghi).

In un sistema distribuito asincrono reale **non è matematicamente possibile averle entrambe contemporaneamente**. Ne consegue il principio cardine: **in un sistema distribuito un guasto non si rileva mai con certezza matematica: si sospetta**.

---

#### 5. Mascheramento dei Guasti mediante Ridondanza

Poiché non è possibile eliminare tutti i guasti alla radice, l'obiettivo progettuale primario è **mascherare i guasti** (_trasparenza ai guasti_), facendo in modo che il sistema assorba gli errori continuando a funzionare senza che l'utente esterno se ne avveda.

>[!warning] Il Costo del Mascheramento dei guasti richiede consumo di banda, repliche hardware e latenza supplementare. Inoltre, rischia di occultare un degrado interno che continua ad accumularsi fino al collasso improvviso del sistema. In alcuni scenari si preferisce una strategia di **fail-fast** (fallire subito ed esplicitamente anziché mascherare male).

#### Le Tre Forme di Ridondanza

![[tecniche_di_ridondanza_mascheramento.jpg]]

1. **Ridondanza Informativa:** Si aggiungono dati o bit supplementari per rilevare o ricostruire l'informazione originale in caso di corruzione del canale (es. codici di controllo errore, CRC, codici a correzione di errore FEC).
2. **Ridondanza Temporale:** Si ripete un'azione nel tempo finché non ha successo (es. reinvio del messaggio su timeout, ri-esecuzione di una transazione abortita).
3. **Ridondanza Fisica:** Si aggiungono componenti fisici o processi replicati indipendenti in modo che, se uno fallisce, gli altri continuino a garantire il servizio.

---

#### 6. Quante Repliche Fisiche Servono? (Sistemi $k$-Fault Tolerant)

Un sistema si definisce $k$**-fault tolerant** se è in grado di sopravvivere e continuare a operare correttamente in presenza di $k$ **guasti simultanei**.

Il numero di repliche necessarie dipende interamente da **come si comporta il componente guasto**:

| Tipologia di Guasto                                               | Repliche Minime Necessarie | Meccanismo di Decisione / Algoritmo                                                                               | Principio di Funzionamento                                                                                                                                              |
| ----------------------------------------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $k$ **Guasti di tipo Crash** _(si ferma e basta)_                 | $k + 1$ **repliche**       | **Basta una risposta:** chi risponde dice sempre la verità.                                                       | Tra le $k+1$ repliche, nel caso peggiore $k$ muoiono ma ne **rimane almeno 1 viva** a servire la richiesta.                                                             |
| $k$ **Guasti Arbitrari (Bizantini)** _(risposte errate/malevole)_ | $2k + 1$ **repliche**      | **Maggioranza Assoluta (Quorum):** occorre confrontare le risposte e prendere il valore votato dalla maggioranza. | Se $k$ nodi sono corrotti o bugiardi, per sopraffarli con la maggioranza assoluta occorrono almeno $k + 1$ nodi corretti. Il totale è: $k + (k + 1) = \mathbf{2k + 1}$. |

>[!note] Rilevamento vs Mascheramento Bizantino
>
>- Con $2k$ **repliche** possiamo **rilevare** che c'è una discordanza (non c'è unanimità), ma non possiamo sapere chi mente.
>- Con $2k + 1$ **repliche** possiamo **mascherare** il guasto decidendo a maggioranza.

>[!example] Esempio dell'Aviazione: I Sensori di Velocità Immaginiamo un aereo commerciale che vuole tollerare $k = 1$ sensore guasto:
>
>- Servono $2(1) + 1 = \mathbf{3}$ sensori.
>- Se i sensori rilevano rispettivamente: **850 km/h, 850 km/h e 750 km/h**, il computer di bordo vota a maggioranza $2 > 1$ scartando il valore anomalo e assumendo 850 km/h come velocità reale.

#### Il Limite dei Guasti Comuni (Common Mode Failure)

Le formule sopra descritte sono valide solo sotto l'assunto teorico di **guasti indipendenti**. Nella pratica reale, le repliche possono condividere lo stesso rack, la stessa linea di alimentazione o la medesima versione del software:

- Se un aereo attraversa una tempesta gelata e i tubi di Pitot di tutti e 3 i sensori si ghiacciano contemporaneamente, **il sistema non può recuperare il dato corretto**.
- Replicare 3 istanze dello stesso identico software non protegge da un errore logico: **tutte e tre le copie sbaglieranno esattamente nello stesso modo**.

>[!quote] Regola Aurea _"Aggiungere repliche fornisce tolleranza ai guasti indipendenti; contro un errore di progettazione non serve, perché viene replicato anch'esso."_
