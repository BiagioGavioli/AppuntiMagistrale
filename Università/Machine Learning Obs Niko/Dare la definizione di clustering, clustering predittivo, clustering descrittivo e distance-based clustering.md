#### 1. Definizione di clustering:
Il **clustering** è un'attività di apprendimento non supervisionato che consiste nell'individuare gruppi, detti *cluster*, di istanze simili tra loro. Partendo soltanto dai vettori delle caratteristiche:
$$\textbf{x}_1, \textbf{x}_2, ..., \textbf{x}_n$$
senza avere a disposizione le corrispondenti etichette corrette. Lo scopo è estrarre informazioni sintetiche dai dati, per esempio individuando sottoinsiemi di elementi simili.

La differenza rispetto alla classificazione supervisionata è quindi che non si parte da esempi con classi già note, ma si cerca una struttura nei dati forniti.

##### 2. Descriptive clustering:
Il clustering ha uno scopo descrittivo quando viene utilizzato per scoprire e comprendere la struttura dei dati, mettendo in evidenza gruppi di istanze simili.

In questo caso, dunque, il risultato di interesse è la suddivisione dei dati in gruppi: serve a descrivere ciò che è presente nel dataset, non principalmente a prevedere un target per nuove istanze.

Il **descriptive clustering** mappa una funzione $g : D \rightarrow C$, con $D \subseteq \mathcal{X}$ in un dominio comprendente solo i dati dati. Non è in grado di generalizzare a nuove istanze.
##### 3. Predictive Clustering:
Il *predictive clustering* è definito come apprendimento non supervisionato di un modello predittivo: si raggruppano i dati con l'intenzione di utilizzare i cluster per assegnare etichette di classe ai nuovi dati.

Il **predictive clustering** mappa una funzione $g : \mathcal{X} \rightarrow C$ in un dominio che è l'intero spazio delle istanze. E' in grado di generalizzare a istanze nuove.

La distinzione rispetto al clustering descrittivo riguarda quindi lo scopo con cui si usano i gruppi ottenuti:
$$
\begin{array}{ll}
\textbf{Uso del clustering} & \textbf{Obiettivo} \\
\hline
\text{Descrittivo} & \text{Individuare gruppi per descrivere e comprendere la struttura dei dati.} \\
\text{Predittivo}  & \text{Utilizzare i gruppi individuati per assegnare un'etichetta a nuove istanze.}
\end{array}
$$
##### 4. Distance-based clustering
Un algoritmo distance-based valuta la similarità, o più comodamente la distanza, tra le istanze. Mette istanze simili nello stesso cluster e istanze dissimili in cluster diversi.

La maggior parte di questi metodi richiede di poter definire un "centro di massa" o esemplare per un insieme arbitrario di istanze. L'esemplare è scelto in modo da minimizzare una quantità legata alla distanza su tutte le istanze dell'insieme, detta **scatter**. Un buon clustering è quello in cui lo scatter sommato sui cluster, il *within-cluster scatter*, è molto più piccolo dello scatter dell'intero dataset.

Il problema diventa trovare una partizione $D = D1 \cup ... \cup D_K$ che minimizzi il within-cluster scatter. Le slide indicano due difficoltà:
1. Esiste una soluzione banale: con $K = |D|$ ogni cluster ha una sola istanza e scatter zero. E' l'equivalente clustering dell'overfitting. Si può penalizzare un $K$ grande, ma di solito si assume di poter indovinare $K$.
2. Con $K$ fissato, il problema è NP-hard per dataset grandi, quindi non si può risolvere in modo efficiente.

Per la seconda difficoltà ci sono due strade: un approccio euristico, che trova una soluzione abbastanza buona invece della migliore possibile, oppure un clustering *soft*, in cui ogni istanza ha un grado di appartenenza a più cluster. La maggior parte degli algoritmi segue la via euristica, compreso il k-means. Il soft clustering si affronta con Expectation-Maximisation o con la decomposizione di matrici.

##### Misure di distanza
Con feature numeriche $(\mathcal{X}=\mathbb{R}^d)$ la misura più ovvia è la distanza euclidea, che è il caso $p=2$ della metrica di Minkowski. Ha valori in $[0, +\infty)$. Per le feature non numeriche esistono altre scelte.

##### Il k-means come esempio
Il k-means è presentato come clustering predictive esclusivo. Impara un modello dai dati di training e può poi assegnare nuovi dati ai cluster. Trova $k$ cluster e un'assegnazione dei punti che minimizza la somma dei quadrati entro i cluster (within-cluster sum of squares). Il centro di ogni cluster è il centroide, cioè la media.

La qualità si valuta con la SSE (*Sum of Squared Error*), la somma dei quadrati delle differenze tra ogni osservazione e la media del suo cluster. Una SSE più bassa indica quanti punti vicini ai centroidi, quindi un buon clustering.

#### Risposta sintetica 1
Il clustering è un apprendimento non supervisionato che impara una nuova etichettatura da dati senza etichette: un clusterer è una mappa $g:\mathcal X\to C$ verso nuove etichette, i cluster. È predictive se il dominio è l'intero spazio delle istanze e quindi generalizza a istanze nuove; è descriptive se il dominio è solo il dataset $D$, cioè una partizione dei dati dati. Il distance-based clustering usa la distanza (per esempio euclidea) per mettere istanze simili nello stesso cluster, cercando una partizione che minimizzi il within-cluster scatter rispetto a un centro o esemplare. Il problema ha una soluzione banale con $K=|D|$ ed è NP-hard per $K$ fissato, quindi si usano euristiche come il k-means, che minimizza la somma dei quadrati entro i cluster, oppure il soft clustering.

#### Risposta sintetica 2
Il distance-based clustering è un tipo di clustering in cui il principio di raggruppamento si basa sull'idea che *punti vicini nello spazio siano simili*.
In questo tipo di algoritmi il raggruppamento avviene mediante l'utilizzo di varie *misure di distanza*, la più comune è la distanza euclidea.
I punti all'interno di un cluster si chiamano *scatter* e la *distanza intra-cluster* è la misura calcolata a partire dal centroide al cofine del cluster, *indica la compattezza* del raggruppamento.
Il clustering deve gestire due problemi principali:
- *Scelta per il numero di $k$ cluster*, generalmente è sufficiente una educated guess penalizzando valori di $k$ alti che possono portare ad overfitting.
- Generare *raggruppamenti che possono funzionare anche per dataset a grandi dimensioni*, in questo caso possiamo decidere di avere una certa tolleranza agli errori, o fare in modo che più punti possano appartenere a più cluster.

Tra i vari algoritmi troviamo k-means (exclusive clustering), fuzzy C-means (overlapping clustering), agglomerative clustering e divisive clustering (hierarchical clustering), GMM (probabilistic clustering).
Essendo una tecnica di apprendimento non supervisionata per valutare la qualità dei raggruppamenti esistono delle misure apposite:
- *misurare la compattezza dei singoli cluster*, cluster più compatti indicano un raggruppamento migliore
- *misurare la distanza tra i singoli cluster*, maggiore è la distanza e migliore è il raggruppamento
- *misurare la similarità tra i cluster*, più i cluster sono dissimili tra loro e migliori saranno


