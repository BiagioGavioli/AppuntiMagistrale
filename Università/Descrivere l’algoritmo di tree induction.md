*Tree Induction* è un algoritmo per la *costruzione di alberi* decisionali di tipo divide and conquer.
Ogni albero è composto dai seguenti elementi:
- *nodo radice*: nodo dal quale parte la generazione dell'albero
- *nodi*: rappresentano gli attributi a disposizione sui quali vengono effettuati i test
- *rami*: rappresentano i risultati dei test quindi gli split di un determinato nodo
- *foglie*: rappresentano dei nodi senza figli e sono le classi che il modello predice

L'idea alla base del'algoritmo è quella di costruire l'albero effettuando *test sui singoli nodi* e unendo i singoli alberi in modo da *massimizzare il guadagno*, ponendo in cima quelli che hanno l'information gain più alto.
L'information gain è la misura di come cambia il valore di impurità di un nodo all'applicazione di un test su quel determinato attributo.
Maggiore è l'information gain e minore sarà la misura di impurità.
L'impurità di un nodo può essere calcolata usando varie metriche, le due principali sono Entropia e Indice di Gini.
- *Entropia*: misura il disordine dei valori presenti in un nodo, un valore più alto indica che i valori appartengono a più classi in maniera equa (es. 5 positivi e 5 negativi)
- *Indice di Gini*: misura la probabilità che un elemento venga assegnato alla classe sbagliata, un valore più alto indica un impurità maggiore nel nodo

Esistono anche altre misure per valutare il guadagno come il *gain ratio* che è la misura del *rapporto tra l'information gain e la split information*, utile per penalizzare attributi con tanti gruppi poco informativi.
Inoltre si preferiscono *alberi più corti* perchè *riducono il rischio di overfitting*.