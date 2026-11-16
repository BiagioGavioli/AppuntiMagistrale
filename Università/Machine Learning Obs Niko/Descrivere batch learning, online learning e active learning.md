**Batch (offline) learning:** i dati sono presentati all'algoritmo nella loro interezza all'inizio del processo di apprendimento. Ad esempio, batch di (email, spam?) produce uno spam filter, batch di (patient, cancer) produce un cancer classifier. E' molto comune nel supervised learning.

**Online (incremental) learning**: il dataset è dato all'algoritmo un esempio alla volta, oppure in piccoli batch. Serve per data stream da elaborare "al volo", come i dati dei sensori, e quando ci sono limitazioni di calcolo e di storage. Il modello va aggiornato ogni volta che arriva un nuovo data point.
- Ogni passo di apprendimento è veloce ed economico
- Dopo aver appreso dalle nuove istanze, il sistema non ne ha più bisogno. Si possono eliminare per risparmiare spazio, a meno che non si voglia mantenere la possibilità di effettuare un rollback
- Può addestrare su dataset enormi che non stanno nella memoria principale di una macchina
E' supervised learning se i dati sono etichettati. E' reinforcement learning se l'ipotesi migliora ricevendo le istanze in sequenza.