**Definizione di clustering:**
Il **clustering** è un'attività di apprendimento non supervisionato che consiste nell'individuare gruppi, detti *cluster*, di istanze simili tra loro. Partendo soltanto dai vettori delle caratteristiche:
$$\textbf{x}_1, \textbf{x}_2, ..., \textbf{x}_n$$
senza avere a disposizione le corrispondenti etichette corrette. Lo scopo è estrarre informazioni sintetiche dai dati, per esempio individuando sottoinsiemi di elementi simili.

La differenza rispetto alla classificazione supervisionata è quindi che non si parte da esempi con classi già note, ma si cerca una struttura nei dati forniti.

**Descriptive clustering:**
Il clustering ha uno scopo descrittivo quando viene utilizzato per scoprire e comprendere la struttura dei dati, mettendo in evidenza gruppi di istanze simili.

In questo caso, dunque, il risultato di interesse è la suddivisione dei dati in gruppi: serve a descrivere ciò che è presente nel dataset, non principalmente a prevedere un target per nuove istanze.

**Predictive Clustering:**
Il *predictive clustering* è definito come apprendimento non supervisionato di un modello predittivo: si raggruppano i dati con l'intenzione di utilizzare i cluster per assegnare etichette di classe ai nuovi dati.

La distinzione rispetto al clustering descrittivo riguarda quindi lo scopo con cui si usano i gruppi ottenuti:
$$
\begin{array}{ll}
\textbf{Uso del clustering} & \textbf{Obiettivo} \\
\hline
\text{Descrittivo} & \text{Individuare gruppi per descrivere e comprendere la struttura dei dati.} \\
\text{Predittivo}  & \text{Utilizzare i gruppi individuati per assegnare un'etichetta a nuove istanze.}
\end{array}
$$

DA FINIRE
