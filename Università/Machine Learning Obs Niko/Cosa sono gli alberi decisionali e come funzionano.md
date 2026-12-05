Gli alberi decisionali sono algoritmi di machine learning *supervisionato* applicabili sia per task di *classificazione* che *regressione*, fanno parte dei *modelli logici*.
Ogni albero decisionale è composto dalle seguenti caratteristiche:
- *nodo radice*: il nodo dal quale si genera l'albero
- *nodi*: rappresentano gli attributi del dataset sui quali applicare i test
- *rami*: rappresentano la suddivisione dei nodi data dal test
- *foglie*: sono dei nodi senza figli, rappresentano le classi che il modello predice

Ciascun albero decisionale viene costruito a partire da una serie di *test effettuati sugli attributi*, che ne *separano le varie classi in split*, l'obiettivo è quello cercare una separazione che *massimizzi il guadagno* di informazioni (information gain) e riduca quindi la misura di impurità del nodo (es. entropia o indice di gini).
I nodi con l'information gain più alto vengono posti in cima all'albero.
Gli alberi decisionali sono algoritmi molto *efficaci e versatili* che possono gestire molti tipi di dati, inoltre per via della loro natura i risultati sono *facilmente interpretabili*, tuttavia è importante saper gestire la *crescita dell'albero* in quanto alberi troppo profondi possono portare a *condizioni di overfitting*.