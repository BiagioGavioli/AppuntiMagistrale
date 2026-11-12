K-means è un algoritmo di Clustering, in particolare di clustering esclusivo e si basa sul principio che un *punto può appartenere ad uno e un solo cluster*.
Come tutti gli algoritmi di Distance-Based Clustering l'intuizione alla base è che *dati vicini nello spazio saranno simili*.
Vengono impiegate delle *misure di distanza* per effettuare e misurare la qualità del raggruppamento dei dati ed è spesso usato in contesti di cluster predittivo.
- Una volta scelto il numero di $K$ cluster che si vogliono ottenere, l'algoritmo comincia con un raggruppamento random.
- Viene calcolata la media dei punti per ciascun cluster e con questo valore vengono aggiornati i centroidi dei $K$ cluster (riduzione della varianza).
- Il procedimento si ripete in maniera iterativa fino a covergenza, ovvero fino a quando i cluster non cambiano più o variano di poco.

La funzione obiettivo è la *SSE (Sum Squared Error)* seguente $$\sum_i^k (\widehat{y_k}-y_k)^2$$I centroidi iniziali possono essere scelti secondo varie strategie tra cui:
- scegliere $K$ random all'interno del dataset
- utilizzare un algoritmo di clustering gerarchico per ottenere una suddivisione iniziale in $K$ cluster
- eseguire K-means più volte con centroidi casuali e scegliere poi i centroidi iniziali che hanno dato i risultati migliori