**Batch (offline) learning:** i dati sono presentati all'algoritmo nella loro interezza all'inizio del processo di apprendimento. Alcuni esempi:
- batch di (email, spam?) produce uno spam filter, 
- batch di (patient, cancer) produce un cancer classifier. 
E' molto comune nel supervised learning.

**Online (incremental) learning**: il dataset è dato all'algoritmo un esempio alla volta, oppure in piccoli batch. Serve per data stream da elaborare "al volo", come i dati dei sensori, e quando ci sono limitazioni di calcolo e di storage. Il modello va aggiornato ogni volta che arriva un nuovo data point.
- Ogni passo di apprendimento è veloce ed economico
- Dopo aver appreso dalle nuove istanze, il sistema non ne ha più bisogno. Si possono eliminare per risparmiare spazio, a meno che non si voglia mantenere la possibilità di effettuare un rollback
- Può addestrare su dataset enormi che non stanno nella memoria principale di una macchina
E' supervised learning se i dati sono etichettati. E' reinforcement learning se l'ipotesi migliora ricevendo le istanze in sequenza.

**Active Learning (AL):** E' un caso speciale di supervised ML. Per migliorare il modello, l'AL seleziona in modo iterativo, durante il training, i data point più informativi da un dataset non etichettato. Poi richiede le etichette $y_n$ per quei punti $x_n$. L'obiettivo è migliorare l'ipotesi con meno etichette, ponendo domande in modo strategico. E' utile quando i dati non etichettati sono abbondanti ma l'etichettatura manuale è costosa, o quando la potenza di calcolo è limitata.

Le strategie principali sono:
- **Uncertainty sampling:** è la tecnica più usata. Il modello interroga gli esempi di cui è meno sicuro. Per esempio, in un classificatore binario una probabilità di 0.51 per la classe A e 0.49 per la B è più incerta di 0.99 e 0.01.
- **Query by Committee (QBC):** più modelli sono addestrati sullo stesso dataset etichettato. Si misura il disaccordo tra i membri del comitato e si scelgono i campioni con il disaccordo massimo
- **Diversity samplig:** garantisce un'ampia copertura della distribuzione dei dati, scegliendo esempi diversi tra loro.
