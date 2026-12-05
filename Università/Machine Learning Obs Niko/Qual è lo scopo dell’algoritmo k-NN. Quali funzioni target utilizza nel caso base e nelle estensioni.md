K-NN è un algoritmo di apprendimento supervisionato non parametrico applicabile sia a task di classificazione che di regressione.
Viene detto di tipo "lazy" perchè memorizza la posizione di ciascun punto dato, è particolarmente efficace in casi in cui la funzione target sia particolarmente complessa, tuttavia non è un algoritmo efficiente.
Dato un nuovo dato, *K-NN effettua una previsione sulla base delle etichette dei $K$ punti dati vicini, più vicini a quello nuovo*.
I $K$ vicini sono determinati utilizzando varie misure di distanza, la più comune è quella euclidea.
Nel caso base le funzioni target di K-NN sono:
- *classificazione*: *l'etichetta più frequente* nei $K$ vicini viene assegnata al nuovo punto
- *regressione*: si *calcola la media* dei valori dei $K$ vicini e questo valore viene associato al nuovo punto

Tra le estensioni di K-NN troviamo le varianti con pesatura valide sia per classificazione che regressione, in cui a ciascun vicino viene *associato un peso* e le nuove etichette vengono assegnate tenendo conto anche del valore dei pesi associati a ciascun punto.