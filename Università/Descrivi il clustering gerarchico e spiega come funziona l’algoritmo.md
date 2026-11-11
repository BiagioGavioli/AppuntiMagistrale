Il clustering gerarchico è una categoria di clustering che crea una *gerarchia di raggruppamenti* dalla forma ad albero.
Può essere diviso in agglomerative e divisive clustering in base alla strategia addottata.
*Agglomerative Clustering* (bottom-up) è la stategia più utilizzata e si basa nel *raggruppare i singoli punto dati in cluster*, in base a varie misure di distanza, fino al raggiungimento di un cluster unico.
*Divisive Clustering* (top-down) invece funziona in maniera inversa e partendo da un unico cluster cerca di *creare gruppi più piccoli fino al raggiungimento dei singoli punti*.
Nel caso della strategia più comune, questo è il funzionamento:
1. si creano cluster partendo dai singoli punti.
2. in base alla misura di distanza scelta (es. single linkage, complete linkage, average linkage, centroid linkage) si *raggruppano i singoli punti in cluster via via più grandi*.
3. il procedimento si ripete fino all'ottenimento di un *singolo cluster che comprenda tutti i punti iniziali*.

Il clustering gerarchico è una tecnica utile se si vogliono scoprire relazioni tra i dati, inoltre data la forma simile ad un albero (dendrogramma) del *raggruppamento risulta facilmente interpretabile*, tuttavia le prestazioni dipendono molto dalla *qualità dei dati* e dalle *misure di distanza scelte*, oltre che dalla *quantità dei dati*.