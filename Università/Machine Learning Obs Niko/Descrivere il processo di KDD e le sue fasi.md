##### **Che cos'è il KDD**
Il KDD (*Knowledge Discovery in Database*) è il processo non banale di identificare pattern validi, nuovi, potenzialmente utili e comprensibili nei dati. 
- Dati: un insieme di record $F$ in un database.
- Pattern: un'espressione $E$ in un linguaggio $L$ che descrive fatti di un sottoinsieme $F_E$ di $F$. E' un pattern se è più semplice dell'elenco dei fatti $F_E$.
- Non banale: richiede una forma di ricerca o inferenza, non il calcolo di una quantità predefinita.
- Valido: applicabile a nuovi dati.
- Nuovo: non già noto.
- Potenzialmente utile: può portare ad azioni utili.
- Comprensibile: leggibile da una persona, per capire i dati sottostanti.

Il data mining è un passo del KDD. E' l'applicazione di algoritmi che estraggono pattern $E$ da $F$ entro limiti accettabili di tempo di calcolo. Lo spazio dei possibili pattern è spesso infinito, quindi serve una ricerca automatizzata.

##### **Le fasi del processo**
1. Comprensione del dominio applicativo, della conoscenza a priori rilevante e degli obiettivi dell'utente finale.
2. Consolidamento dei dati
3. Selezione del preprocessing
4. Scelta del task di data mining, per esempio il clustering
5. Scelta dell'algoritmo di data minig
6. Data mining: applicazione dell'algoritmo
7. Interpretazione e valutazione dei pattern, con possibile ritorno alle fasi da 1 a 6 per ulteriori iterazioni
8. Consolidamento della conoscenza scoperta: inserirla in un sistema o in un documento da mostrare all'utente, risolvendo anche eventuali conflitti con conoscenze precedenti

##### **Le fasi preparatorie in dettaglio**
**Consolidamento**. I dati provenienti da fonti eterogenee, come DBMS relazionali, file piatti e DBMS legacy, vengono riuniti e puliti in repository consolidati, per esempio un data warehouse.

**Selezione e preprocessing**.
- selezionare un campione di record, se non si può usare l'intero database;
- ridurre la dimensionalità degli attributi, eliminando quelli ridondanti o correlati e combinandone altri con somma, prodotto, differenza
- ridurre i domini degli attributi, raggruppando valori discreti e quantizzando quelli continui
- scegliere come trattare i valori nulli: eliminarli, stimarli o non trattarli
- rimuovere outlier e rumore

**Trasformazione**. Comprende la normalizzazione dei valori, per esempio per portare gli input di una rete neurale tra 0 e 1 oppure tra -1 e 1, e la codifica dei dati in una rappresentazione adatta allo strumento di data mining scelto.

##### **Caratteristiche del processo**
Il KDD è **iterativo**, perché i passi possono essere ripetuti, e **interattivo**, perché richiede l'intervento dell'analista in molte decisioni e nella scelta dei vincoli da imporre agli algoritmi.

Il 50-70% dello sforzo è dedicato alla selezione e al processing dei dati, e la qualità dei risultati dipende direttamente dalla qualità dei dati.

I due obiettivi di data mining sono clustering, che scopre i sottogruppi di dati simili tra loro, e la scoperta di regole associative, che descrivono regolarità nei dati. Alcune applicazioni sono: marketing, analisi del rischio e il rilevamento di frodi.

**Esempio**
Un'azienda vuole contrastare l'infedeltà dei clienti in un mercato competitivo. Con un database di scelte e profili dei clienti, si analizzano i comportamenti degli ex clienti per individuare le caratteristiche di chi cambia prodotto e di chi resta fedele. Poi si identificano i clienti attuali a rischio, per riservare loro un trattamento speciale.

#### Risposta sintetica
KDD (Knowledge Extraction in Databases) è il processo di estrarre e trovare pattern, relazioni e regole contenute nei dati che siano nuove, valide, comprensibili e utili.
- *nuove*: ciascuna regola non doveva essere conosciuta in precedenza
- *valide*: le regole devono poter essere applicate a nuovi dati 
- *comprensibili*: le regole devono essere chiare e comprensibili
- *utili*: le regole devono poter essere impiegate per ottenere dei vantaggi

Il processo di KDD si divide in varie fasi:
1. *comprensione del dominio*: è necessario studiare e comprendere il dominio del problema a cui fanno riferimento i dati
2. *consolidamento dei dati*: unificare e consolidare i dati in un unica collezione
3. *preprocessing dei dati*: se necessario i dati devono essere sottoposti a fasi come scaling, encoding ecc.
4. *scelta del task di Data Mining*: ad esempio Clustering ecc.
5. *scelta dell'algoritmo di Data Mining*; ad esempio Apriori ecc.
6. *applicazione dell'algoritmo di Data Mining*: applicazione dell'algoritmo nei dati a disposizione
7. *valutazione dei risultati*: valutare con metriche opportune le regole e i risultati ottenuti
8. *applicazione delle regole*: le regole trovare possono essere applicate
- se necessario è possibile ripetere ciascuno degli step sopracitati.