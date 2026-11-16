Un **albero decisionale** per la classificazione è un modello che assegna una classe a un'istanza mediante una successione di test sulle sue caratteristiche (*features*). Può gestire sia attributi numerici sia attributi discreti.

**Struttura di un albero decisionale**
L'albero è composto da:
- *Nodo radice*: è il nodo iniziale, dal quale parte la classificazione e in cui viene eseguito il primo test.
- *Nodi interni, o nodi decisionali*: sono associati a una feature sulla quale viene effettuato un test.
- *Archi o rami*: rappresentano i possibili risultati del test. Ogni ramo è etichettato con una condizione, chiamata nelle slide *letterale*, come `colore = rosso` oppure una condizione su una soglia numerica. L'insieme delle condizioni in uscita da un nodo costituisce uno *split*, cioè la suddivisione delle istanze.
- *Nodi foglia*: sono i nodi terminali e contengono l'etichetta della classe da assegnare alle istanze che li raggiungono.

**Come viene classificata un'istanza**
Per classificare una nuova istanza:
1) Si parte dalla radice
2) Si valuta il test del nodo usando il valore della corrispondente feature dell'istanza
3) Si segue il ramo la cui condizione è soddisfatta
4) Si ripete il procedimento nei nodi successivi fino al raggiungere una foglia
5) Si assegna all'istanza la classe indicata nella foglia

Ogni percorso dalla radice a una foglia rappresenta quindi una congiunzione logica, cioè un AND, delle condizioni incontrate: l'istanza deve soddisfarle tutte per raggiungere quella foglia. Tutte le istanze che arrivano alla stessa foglia ricevono la stessa classe. Se gli esempi di training associati a una foglia non appartengono tutti alla stessa classe, si indica come etichetta appropriata la classe maggioritaria.

**Esempio** 
$$(Gills=no)∧(Length=4)∧(Teeth=many)$$

![[Pasted image 20261018155425.png|467]]

Un'istanza senza branchie, con lunghezza pari a 4 e molti denti soddisfa tutte queste condizioni: seguendo i relativi rami, raggiunge una foglia etichettata come positiva.

#### Risposta sintetica
Gli alberi decisionali sono algoritmi di machine learning *supervisionato* applicabili sia per task di *classificazione* che *regressione*, fanno parte dei *modelli logici*.
Ogni albero decisionale è composto dalle seguenti caratteristiche:
- *nodo radice*: il nodo dal quale si genera l'albero
- *nodi*: rappresentano gli attributi del dataset sui quali applicare i test
- *rami*: rappresentano la suddivisione dei nodi data dal test
- *foglie*: sono dei nodi senza figli, rappresentano le classi che il modello predice

Ciascun albero decisionale viene costruito a partire da una serie di *test effettuati sugli attributi*, che ne *separano le varie classi in split*, l'obiettivo è quello cercare una separazione che *massimizzi il guadagno* di informazioni (information gain) e riduca quindi la misura di impurità del nodo (es. entropia o indice di gini).
I nodi con l'information gain più alto vengono posti in cima all'albero.
Gli alberi decisionali sono algoritmi molto *efficaci e versatili* che possono gestire molti tipi di dati, inoltre per via della loro natura i risultati sono *facilmente interpretabili*, tuttavia è importante saper gestire la *crescita dell'albero* in quanto alberi troppo profondi possono portare a *condizioni di overfitting*.