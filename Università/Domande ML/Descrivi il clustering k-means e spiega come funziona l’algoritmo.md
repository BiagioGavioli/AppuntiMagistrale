K-means è un algoritmo di clustering che fa parte della famiglia *distance-based*, ovvero che basano il *raggruppamento su misure di prossimità* e similarità dei dati, calcolate tramite misure di distanza.
L'intuizione alla base è che *punti dati simili siano vicini nello spazio*.
K-means è un algoritmo di *clustering esclusivo*, cioè *un punto può appartenere ad uno e un solo cluster*.
Il funzionamento è il seguente:
1. Dopo aver determinato il valore di $k$ (numero di cluster) e la posizione dei centroidi iniziali (tipicamente inizializzata a random) si generano i primi cluster.
2. Sulla base della *media dei punti* per ciascun cluster vengono *aggiornate le posizioni dei $k$ centroidi* (riduzione della varianza).
3. Il procedimento si *ripete fino a convergenza* o fino a quando i centroidi variano di poco.

K-means è un algoritmo *versatile* ed *efficace*, tuttavia la qualità dei cluster dipende molto dalla *qualità dei dati* e dalla *scelta dei centroidi iniziali*.
