K-means è un algoritmo di clustering esclusivo e predittivo. Impara un modello di clustering dai dati di training e poi lo usa per assegnare nuovi dati ai cluster. Ogni istanza appartiene a un solo cluster.

Data una serie di osservazioni $(x_1, ..., x_n)$, ciascuna un vettore reale $d$-dimensionale, l'algoritmo trova $k$ cluster, con $k \le n$. Assegna i punti all'insieme di cluster $S =\{S_1...S_k\}$ in modo da minimizzare la somma dei quadrati intra-cluster (la varianza).

La funzione obiettivo usa $u_i$, la media dei punti del cluster $S_i$. Il centro del cluster è quindi il centroide, cioè la media.

Minimizzare questa quantità significa minimizzare lo "scatter" intra-cluster totale. Lo scatter misura quanto sono compatti gli elementi di un cluster.

##### Esecuzione dell'algoritmo
L'algoritmo alterna due passi:
1. Partiziona i dati con la regola del centroide più vicino. Ogni istanza va al cluster con il centro più vicino.
2. Ricalcola i centroidi come media dei punti assegnati a ciascun cluster.

Esempio (guardare l'esempio grafico dalle slide):
- (a) si scelgono i centri iniziali
- (b) ogni punto va al cluster con il centro più vicino
- (c) ogni centro viene ricalcolato come media dei suoi punti

I passi (b) e (c) si ripetono. L'algoritmo converge quando le istanze sono assegnate agli stessi cluster in due iterazioni successive.

Una singola iterazione non può mai aumentare lo scatter intra-cluster. Per questo l'algoritmo raggiunge un punto stazionario, cioè un punto in cui non sono possibili altri miglioramenti.

##### Output dell'algoritmo
- Una partizione dei dati in $k$-cluster, con ogni punto assegnato a un solo cluster
- I centroidi dei cluster, che formano il modello. Servono ad assegnare nuovi dati al cluster più vicino
- Una valutazione tramite SSE (*Sum o Squared Error*), cioè la somma dei quadrati delle differenze tra ogni osservazione e la media del suo cluster. Un SSE più basso indica punti più vicini ai centroidi e quindi un clustering migliore.

##### Limiti dell'algoritmo
- Il problema è NP-completo, quindi serve un algoritmo euristico. Non esiste un modo efficiente per trovare il minimo globale.
- La convergenza avviene in tempo finito, ma senza garanzie che il punto raggiunto sia il minimo globale. Anche un dataset semplice può avere molti punti stazionari.
- Una cattiva inizializzazione dei centroidi può dare soluzioni sub-ottimali. E' consigliabile eseguire l'algoritmo più volte e di scegliere la soluzione con lo scatter intra-cluster minore.
- Molte dimensioni o dataset grandi aumentano la complessità. Il risultato dipende dalla misura di distanza scelta, che a volte va definita a mano.
- Il vantaggio è la semplicità di implementazione.

#### Risposta sintetica
KNN è un algoritmo di apprendimento *supervisionato* utilizzabile per task di *classificazione* e *regressione*, fa parte dei *modelli geometrici*.
L'obiettivo di KNN è quello *predire l'etichetta* di un nuovo dato sulla base delle *etichette dei suoi $k$ vicini* più vicini nello spazio, i vicini vengono calcolati con l'uso di varie misure di distanza.
KNN è un algoritmo detto "*lazy*" perchè *memorizza le etichette* di ciascun elemento, e per questo risulta *efficace quando la funzione target è particolarmente complessa*, tuttavia può essere *computazionalmente costoso*.
In caso di *valori discreti* l'etichetta del nuovo dato viene decisa in base alla *frequenza dei valori* dei suoi $k$ vicini.
Per *valori numerici* invece di effettua la *media dei valori* dei vicini e si assegna poi la nuova etichetta.