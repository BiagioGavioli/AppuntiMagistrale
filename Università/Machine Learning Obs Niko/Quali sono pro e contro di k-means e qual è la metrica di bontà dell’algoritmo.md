K-means è un clustering esclusivo e predittivo. Dato un insieme di osservazioni $(x_1,...,x_n)$, ciascuna un vettore reale $d$-dimensionale, trova $k$ cluster (con $k \leqslant n$ ). Assegna i punti ai cluster in modo da minimizzare la *within-cluster sum of square* (varianza). Il centro dei cluster è il centroide, cioè la media.

L'algoritmo alterna due passi:
- assegna ogni istanza al cluster con il centro più vicino (regola del centroide più vicino);
- ricalcola i centroidi come media dei punti assegnati

Si ferma quando le istanze restano negli stessi cluster in due iterazioni successive. Una iterazione non può mai aumentare la within-cluster scatter, quindi l'algoritmo raggiunge un punto stazionario.

##### PRO
- E' facile da implementare.
- Essendo predittivo, il modello appreso può assegnare ai cluster anche nuovi dati.

##### Contro
- Il problema è NP-completo, quindi non esiste una soluzione efficiente per il minimo globale. Serve un algoritmo euristico.
- Converge a un punto stazionario in tempo finito, ma non c'è garanzia che sia il minimo globale né quanto disti. Anche il dataset più semplice ha molti punti stazionari.
- Una cattiva inizializzazione dei centroidi può dare una soluzione subottimale. In pratica conviene eseguire l'algoritmo più volte e scegliere la soluzione con la within-cluster scatter minore.
- Molte dimensioni e/o dataset grandi aumentano la complessità temporale.
- Se non esiste una distanza ovvia, bisogna definirla, e non è sempre facile, soprattutto in spazi multidimensionali. Le prestazioni dipendono dalla misura di distanza scelta.
- Il numero di cluster k va fissato a priori.

##### SSE (Sum of Squared Error)
E' la somma delle differenze al quadrato tra ogni osservazione $x$ del cluster $S_i$ e la media $u_i$ del cluster, cioè il centroide. 

Una **SSE** più bassa significa che i punti sono vicini ai loro centroidi, quindi il clustering è buono.

Poiché K-means converge a punti stazionari che possono essere subottimali, è consigliato eseguire l'algoritmo più volte e di scegliere la soluzione con la within-cluster scatter minore. In pratica la SSE serve a confrontare le soluzioni ottenute con inizializzazioni diverse.