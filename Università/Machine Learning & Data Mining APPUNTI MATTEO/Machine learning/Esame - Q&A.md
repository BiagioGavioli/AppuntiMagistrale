---
indice: "[[Index - Machine Learning]]"
tags:
  - "#1°Anno"
  - "#1°Semestre"
  - "#LM"
  - "#ML"
link:
  - https://classroom.google.com/u/1/
Date: 04-01-2025
Time: 17:00
info: domande d'esame Machine Learning e Data Mining aa2024/2025 e precedenti
---
# Esame 15/07/2024
#### Come funziona l’algoritmo di Bagging? Per quali motivi viene impiegata questa tecnica? (6 pt)
Gli algoritmi di *Bagging* (Bootstrap Aggregating) sono una *categoria di metodi di ensamble* che utilizzano più modelli semplici durante l'apprendimento.
Il funzionamento prevede di *dividere il dataset in sample* chiamati Bootstrap sui quali addestrare in maniera indipendente ciascun modello semplice, (es. alberi decisionali).
Ad ogni modello viene *assegnato un punteggio* sulla base degli errori che commette e al termine dell'addestramento dopo una fase di *voting si sceglie il modello più performante* come definitivo.
Gli algoritmi algoritmi di Bagging sono generalmente più performanti e  più robusti dei modelli semplici ma a discapito del costo e della complessità computazionale.
Le tecniche di Bagging come Random Forest sono dette *variance-reduction* quindi efficaci quando si vuole ridurre la varianza di un modello.

#### Cos’è e a che cosa serve l’AUC ROC? (8 pt)
ROC è una metrica di valutazione per algoritmi di classificazione che *misura la capacità del modello di distinguere correttamente tra positivi e negativi*.
Utilizza le misure *TPR* e *FPR* per definire le coordinate di ciascun punto nel grafico, generando una curva che parte dall'origine e termina nell'angolo in alto a destra.
Per ottenere un *valore numerico si calcola l'area sotto la curva* AUC-ROC, il cui risultato può essere interpretato come segue:
- un valore *AUC=1* indica che il modello distingue perfettamente tra le classi e la curva si trova nell'angolo in alto a sinistra
- un valore *1 < AUC < 0.5* indica che il modello commette degli errori, e più si avvicina a 1 e migliori sono le prestazioni
- un valore *AUC <= 0.5* indica delle performance pessime del modello in quanto la distinzione tra le classi avviene in maniera casuale
- un valore *AUC = 0* indica un caso particolare in cui il modello distingue perfettamente tra le classi ma ne inverte le etichette

#### Dare la definizione di regola associativa e fornire un esempio reale. Descrivere il problema di scoperta di regole associative. (6 pt)
Una regola associativa rappresenta la *relazione tra due elementi in un insieme di dati*, è della forma $A \to B$ dove $A \cap B = \emptyset$, e si basano sul principio che e*venti che compaiono spesso assieme sono in relazione tra di loro*.
$A$ e $B$ si chiamano itemset.
Un esempio di regola associativa è il seguente: `se un cliente acquista uova e latte allora è probabile che acquisti del pane`.
La scoperta di regole associative può essere guidata dall'applicazione di *algoritmi di Data Mining come APRIORI*, a seconda dei dati a disposizione e dei risultati che si vogliono ottenere è anche necessario utilizzare delle metriche appropriate come *Support* e *Confidence* per valutare i risultati ottenuti.

---
# Esame 09/02/2024
#### Dare la definizione di ‘concept learning’ (apprendimento di concetti) e fare un esempio in un dominio di propria invenzione. (6 pt)
L'apprendimento di concetti è un sottocampo dell'apprendimento induttivo, il cui obiettivo è quello di trovare una *funzione target* appresa dai dati di input con la quale *associare un concetto a ciascun esempio*.
es. se un paziente con problemi respiratori è un fumatore e ha più di 80 anni allora ha il cancro.
Nell'esempio il concetto è rappresentato dal fatto che il paziente abbia o meno il cancro.

#### Cosa si intende per ‘curse of dimensionality’ relativamente all’algoritmo k-NN? Quali soluzioni vengono adottate per tale problema? (7 pt)
La maledizione della dimensionalità è una situazione che si genera quando si ha a che fare con dati in uno spazio a *molte dimensioni*, questa condizione fa si che la distanza tra i punti diventi meno significativa perchè con l'aumentare delle dimensioni le distanze tendono ad assomigliarsi.
Algoritmi come K-NN che di fatto sfruttano la distanza tra i punti nello spazio per la predizione possono soffrire di un *calo delle performance*.
Per combattere questa condizione si possono applicare tecniche di *dimensionality reduction* come la PCA, oppure applicare dei *pesi* a ciascun punto in modo da penalizzare i punti dati più distanti.

#### Dare le definizioni di ipotesi, funzione di loss, apprendimento, modello, inferenza. (6 pt)
- Un *ipotesi* è una *combinazione di valori degli attributi* che può potenzialmente rappresentare il concetto target.
- Una *funzione di loss* è una *misura degli errori che commette il modello*, è generalmente rappresentata come la differenza tra i valori di $y$ reali e i valori di $y$ predetti.
- L'*apprendimento* è un processo in cui il *modello "impara"*, analizzando relazioni e pattern contenute nei dati, che gli consentono di generalizzare a nuovi dati.
- Il *modello* è una *rappresentazione matematica del problema* che si sta analizzando, si dice modello un algoritmo che è stato sottoposto ad una fase di training.
- *Inferenza* è la fase in cui il *modello effettua delle previsioni* sui nuovi dati basandosi su ciò che ha imparato in fase di training.

#### Descrivere il processo di KDD. (8 pt)
KDD (Knowledge Extraction in Databases) è il processo di estrarre e trovare pattern, relazioni e regole contenute nei dati che siano nuove, valide, comprensibili e utili.
- *nuove*: ciascuna regola non doveva essere conosciuta in precedenza
- *valide*: le regole devono poter essere applicate a nuovi dati 
- *comprensibili*: le regole devono essere chiare e comprensibili
- *utili*: le regole devono poter essere impiegate per ottenere dei vantaggi

Il processo di KDD si divide in varie fasi:
1. *comprensione del dominio*: è necessario studiare e comprendere il dominio del problema a cui fanno riferimento i dati
2. *consolidamento dei dati*: unificare e consolidare i dati in un unica collezione
3. *preprocessing dei dati*: se necessario i dati devono essere sottoposti a fasi come scaling, encoding ecc.
4. *scelta del task di Data Mining*: ad esempio Clustering ecc.
5. *scelta dell'algoritmo di Data Mining*; ad esempio Apriori ecc.
6. *applicazione dell'algoritmo di Data Mining*: applicazione dell'algoritmo nei dati a disposizione
7. *valutazione dei risultati*: valutare con metriche opportune le regole e i risultati ottenuti
8. *applicazione delle regole*: le regole trovare possono essere applicate
- se necessario è possibile ripetere ciascuno degli step sopracitati.

---
# Esame 29/01/2024
#### Dare la definizione di ‘varianza’. (5 pt)
La *varianza* rappresenta la *misura di come varia la funzione target al variare dei dati di input*, può essere vista come una misura di sparsità dei dati.
Un valore di *varianza alto* indica che un cambiamento nei dati di input comporta un *grande cambiamento della funzione target*.
Un valore di varianza basso invece suggerisce che il modello è consistente.
La varianza è spesso considerata assieme al concetto di bias, un errore sistematico che misura la tendenza di un modello di preferire un certo tipo di risultati.
L'ideale sarebbe avere un basso bias e una bassa varianza, tuttavia queste due misure sono spesso in conflitto tra loro ed è necessario ricercare un compromesso.
Un alta varianza associata ad un basso bias può portare il modello ad una condizione di overfitting.
Una bassa varianza associata ad un alto bias invece può generare situazioni di underfitting.
In generale un alta varianza e un alto bias indicano che il modello è inaccurato e inconsistente.

#### Descrivere l’algoritmo di apprendimento di una Random Forest. (6 pt)
*Random Forest* è un algoritmo di apprendimento basato su alberi decisionali che fa parte dei *modelli di ensemble*, ovvero una categoria di modelli che combinano assieme più modelli semplici per ottenerne uno complessivamente più performante.
In particolare RF appartiene ai modelli di *Bootstrap Aggregating*, che *dividono il dataset in sample chiamati Bootstrap* sui quali vengono addestrati i modelli semplici in maniera indipendente l'uno dall'altro. 
Al termine dell'addestramento avviene una fase di *voting* in cui viene scelto il modello più performante come definitivo.
Random Forest è un algoritmo di tipo *variance-reduction*, è robusto ed efficace, tuttavia risulta più costoso e complesso rispetto ai modelli tradizionali.

#### Qual è lo scopo dell’algoritmo k-NN? Quali funzioni target utilizza nel caso base e nelle sue estensioni? (8 pt)
K-NN è un algoritmo di apprendimento supervisionato non parametrico applicabile sia a task di classificazione che di regressione.
Viene detto di tipo "lazy" perchè memorizza la posizione di ciascun punto dato, è particolarmente efficace in casi in cui la funzione target sia particolarmente complessa, tuttavia non è un algoritmo efficiente.
Dato un nuovo dato, *K-NN effettua una previsione sulla base delle etichette dei $K$ punti dati vicini più vicini a quello nuovo*.
I $K$ vicini sono determinati utilizzando varie misure di distanza, la più comune è quella euclidea.
Nel caso base le funzioni target di K-NN sono:
- *classificazione*: *l'etichetta più frequente* nei $K$ vicini viene assegnata al nuovo punto
- *regressione*: si *calcola la media* dei valori dei $K$ vicini e questo valore viene associato al nuovo punto

Tra le estensioni di K-NN troviamo le varianti con pesatura valide sia per classificazione che regressione, in cui a ciascun vicino viene *associato un peso* e le nuove etichette vengono assegnate tenendo conto anche del valore dei pesi associati a ciascun punto.

#### Qual è lo scopo di K-means? Qual è la formula della funzione obiettivo? Come si scelgono i centri iniziali?(8 pt)
K-means è un algoritmo di Clustering, in particolare di clustering esclusivo e si basa sul principio che un *punto può appartenere ad uno e un solo cluster*.
Come tutti gli algoritmi di Distance-Based Clustering l'intuizione alla base è che *dati vicini nello spazio saranno simili*.
Vengono impiegate delle *misure di distanza* per effettuare e misurare la qualità del raggruppamento dei dati ed è spesso usato in contesti di cluster predittivo.
- Una volta scelto il numero di $K$ cluster che si vogliono ottenere, l'algoritmo comincia con un raggruppamento random.
- Viene calcolata la media dei punti per ciascun cluster e con questo valore vengono aggiornati i centroidi dei $K$ cluster (riduzione della varianza).
- Il procedimento si ripete in maniera iterativa fino a covergenza, ovvero fino a quando i cluster non cambiano più o variano di poco.

La funzione obiettivo è la *SSE (Sum Squared Error)* seguente $$\sum_i^k (\widehat{y_k}-y_k)^2$$
I centroidi iniziali possono essere scelti secondo varie strategie tra cui:
- scegliere $K$ random all'interno del dataset
- utilizzare un algoritmo di clustering gerarchico per ottenere una suddivisione iniziale in $K$ cluster
- eseguire K-means più volte con centroidi casuali e scegliere poi i centroidi iniziali che hanno dato i risultati migliori

---
# Esame 08/01/2024
#### Quali formule descrivono i modelli a regressione lineare, logistica e polinomiale? (5 pt)
Il modello di *regressione lineare* assume una *relazione lineare tra i dati*, nel piano viene rappresentata come una retta la cui distanza dai punti rappresenta l'errore di predizione.
La formula di regressione lineare è: $$y = w_0 + w_1x_1$$
Il modello di *regressione polinomiale* invece assume una *relazione non lineare tra i dati* e si rappresenta nel grafico come una curva che varia in base al grado del polinomio.
La formula di regressione polinomiale è: $$y=w_0 + w_1x + w_2x^2 + \ldots + w_kx^k$$
La *regressione logistica* invece utilizza una *funzione sigmoide* per la predizione in cui ciascun valore è compreso nell'intervallo 0 e 1 e appartiene ad una classe se supera una certa soglia, solitamente 0.5.
La formula di regressione logistica è: $$y=\sigma(w^Tx)$$
dove $\sigma$ rappresenta la funzione sigmoide ovvero: $$\sigma = \frac{1}{1+e^{-x}}$$ 
#### Dare la definizione di ‘bias’. (5 pt)
Il *bias* è un tipo di errore sistematico che rappresenta la *tendenza del modello a favorire un certo tipo di risultati*, e si misura come la differenza tra i valori predetti e quelli reali.
Un *alto bias* indica che il modello commette *molti errori* ed è generalmente inaccurato, mentre un *basso bias* indica una certa accuratezza del modello in quanto commette *pochi errori*.
Idealmente vorremo sempre che il bias avesse un valore basso, tuttavia questa misura è spesso in conflitto con il concetto di varianza ed è pertanto necessario trovare un compromesso tra le due.
Alto bias ed alta varianza suggeriscono delle pessime performance e che il modello è inaccurato e generalmente inconsistente.
Un alto bias ed una bassa varianza possono portare ad una condizione di underfitting.
Un basso bias ed alta varianza possono portare ad una condizione di overfitting.

#### Descrivere l’algoritmo di ‘tree induction’. (7 pt)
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

#### Che cosa si intende per distance-based clustering? (5 pt)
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

#### Dare la definizione di KDD esistente in letteratura, spiegando il significato di tutti i termini in essa utilizzati. Descrivere quindi gli step che compongono il processo di KDD. (10 pt)
KDD (Knowledge Discovery in Databases) è il *processo di estrarre* e trovare pattern, relazioni e *regole all'interno di un insieme di dati* e che queste siano utili, valide, comprensibili e nuove.
- le *regole descrivono relazioni tra gli elementi* di un dataset
- un insieme di dati è una *raccolta di dati strutturati* e pronti per l'analisi
- *utili*: le regole devono poter portare ad un beneficio
- *valide*: devono poter essere applicate a nuovi dati
- *comprensibili*: devono essere chiare e intuitive
- *nuove*: non devono già essere note in precedenza

Il processo di KDD si compone di vari step, in particolare:
- *comprensione del dominio*: comprendere il problema a cui i dati fanno riferimento
- *consolidamento dei dati*: raggruppare i dati in un unica fonte per poterli analizzare
- *preprocessing dei dati*: preparazione dei dati all'analisi tramite l'applicazione delle tecniche più opportune come scaling, encoding ecc.
- *scelta del task di Data Mining*: scelta del compito da svolgere es. clustering.
- *scelta dell'algoritmo di Data Mining*: scelta dell'algoritmo per la scoperta delle regole es. APRIORI.
- *applicazione dell'algoritmo di Data Mining*: applicazione dell'algoritmo scelto per l'estrazione di regole
- *valutazione dei risultati*: valutazione delle regole e dei risultati ottenuti con le metriche più opportune
- *applicazione delle regole*: applicazione delle regole scoperte

Se necessario è possibile ripetere ciascuno degli step sopracitati.
La fase di preprocessig dei dati è di estrema importanza e buona parte dei risultati ottenuti dipendono da essa.

---

# Esercizi Confusion Matrix
#### Esercizio 6
In a Covid test of 1000 patients, there were 45 positive tests, of which 30 patients had covid
and 15 were falsely tested positive.
Of the 955 negative tests there were 5 that were incorrect, these patients had covid but were tested negatively.

- Tot: 1000
- TP + FP: 45
- TP: 30
- FP: 15
- TN + FN: 955
- TN: 950
- FN: 5

Confusion Matrix:

| TP: 30 | FP: 15  |
| :----: | :-----: |
| FN: 5  | TN: 950 |

Accuracy: $$accuracy=\frac{TP+TN}{TP+TN+FP+FN}=\frac{980}{1000}=0.98$$
Precision: $$precision = \frac{TP}{TP+FP}=\frac{30}{45}=0.66$$
Recall: $$recall = \frac{TP}{TP+FN}=\frac{30}{35}=0.85$$
F1-score: $$F1-score =2\times \frac{recall\times precision}{recall + precision} =\frac{1.122}{1.51}= 0.74$$
#### Esercizio 7
Imagine we are playing a game where you have to guess if the next item is a ball or
not. You are aware it happens around half the time.

You make a guess, the item is a ball or nor a ball, and you are awarded one or zero
points. 
The prediction ball was made 4 times and it was correct 3 out of those 4 times. The
prediction no ball was made 6 times, with 3 out of those 6 attempts correct.

- Tot: 10
- TP+FP: 4
- TP: 3
- FP: 1
- TN+FN: 6
- TN: 3
- FN: 3

Confusion Matrix

| TP: 3 | FP: 1 |
| :---: | :---: |
| FN: 3 | TN: 3 |

Accuracy: $$accuracy=\frac{TP+TN}{TP+TN+FP+FN}=\frac{6}{10}=0.6=60\%$$
Precision: $$precision = \frac{TP}{TP+FP}=\frac{3}{3+1}=0.75=75\%$$
Recall: $$recall = \frac{TP}{TP+FN} = \frac{3}{3+3}=0.5=50\%$$
F1-score: $$F1-score= 2\times \frac{recall \times precision}{recall + precision} = \frac{0.75}{1.25}=0.6=60\%$$
Specificity: $$specificity = \frac{TN}{TN+FP}= \frac{3}{3+1}=0.75=75\%$$
TPR = Recall: $$TPR = \frac{TP}{TP+FN}=\frac{3}{3+3}=0.5=50\%$$
FPR: $$FPR = \frac{FP}{FP + TN}=\frac{1}{1+3}=0.25=25\%$$
#### Esercizio 8
The table below provides a training data set containing five examples, a feature $X$, and a qualitative target attribute $Y$.

| Example |  X  |  Y  |
| :-----: | :-: | :-: |
|    1    |  0  |  5  |
|    2    |  1  |  4  |
|    3    |  3  |  3  |
|    4    |  5  |  2  |
|    5    |  6  |  1  |
What is the variance of the target attribute by the linear regression on $x$ if the regression parameter estimates are $w_0 = 5$ and $w_1 = −1$?

Data la funzione target di linear regression $\hat y = w_0 + w_1x$ otteniamo i seguenti valori predetti:
- $\hat y = 5 + (-1 \times 0) = 5$ 
- $\hat y = 5 + (-1 \times 1) = 4$
- $\hat y = 5 + (-1 \times 3) = 2$
- $\hat y = 5 + (-1 \times 5) = 0$
- $\hat y = 5 + (-1 \times 6) = -1$

| Example |  X  |  Y  | $\hat y$ |
| :-----: | :-: | :-: | :------: |
|    1    |  0  |  5  |    5     |
|    2    |  1  |  4  |    4     |
|    3    |  3  |  3  |    2     |
|    4    |  5  |  2  |    0     |
|    5    |  6  |  1  |    -1    |
 La varianza si calcola come il quadrato della differenza tra la media dei valori predetti e i valori reali $$\sum_i^k(\hat y_k - \bar y)^2$$ quindi: $$\bar y=\frac{5+4+3+2+1}{5}=3$$
 calcolando la varianza otteniamo: $$(5-3)^2+(4-3)^2+(2-3)^2+(0-3)^2+(-1-3)^2= 31$$
 $$Explained\ Variance = 31$$
#### Esercizi 1 e 2
A binary classifier was evaluated using a set of 1,000 test examples in which 50% of all examples are negative. It was found that the classifier has 60% sensitivity and 70% accuracy. Write the confusion matrix.

- Tot: 1000
- TP+FN: 500
- TN+FP: 500

Recall: $$0.6 = \frac{TP}{TP+FN} = \frac{TP}{500}$$
invertendo la formula per trovare TP otteniamo: $$TP = 0.6 \times 500 = 300$$
quindi possiamo anche ricavare che: $$FN = 500 - 300 = 200$$
Accuracy: $$0.7 = \frac{TP+TN}{TP+FN+TN+FP} = \frac{300+TN}{1000}$$
anche in questi caso possiamo invertire la formula per trovare TN: $$TN = (0.7 \times 1000) - 300 = 400$$
da qui possiamo ricavare che: $$FP = 500 - 400 = 100$$
Confusion Matrix

| TP: 300 | FP: 100 |
| ------- | ------- |
| FN: 200 | TN: 400 |

Precision: $$precision = \frac{TP}{TP+FP}= \frac{300}{300+100} = 0.75=75\%$$
Specificity: $$specificity = \frac{TN}{TN+FP} = \frac{400}{400+100} = 0.8 = 80\%$$
F1-score: $$F1-score=2 \times \frac{precision \times recall}{precision + recall} = \frac{0.9}{1.35}=0.66 = 66\%$$
#### Esercizio 3
To test a binary classifier, a data set consisting of 100 positive and 400 negative examples was used. It turned out that the ROC curve goes through the point TPR = FPR = 0.2. Calculate Precision at this point.

- Tot: 500
- TP + FN: 100
- TN + FP: 400

TPR: $$0.2 = \frac{TP}{TP+FN} = \frac{TP}{100}$$
moltiplichiamo per 100 per ricavare il valore di TP: $$TP = 0.2 \times 100 = 20$$
ora è possibile ricavare anche il valore dei FN: $$FN = 100-20=80$$


FPR: $$0.2 = \frac{FP}{FP+TN} = \frac{FP}{400}$$
ancora una volta invertiamo la formula per ottenere l'incognita FP: $$FP = 0.2 \times 400 = 80$$
ricaviamo anche il valore dei TN: $$TN = 400-80 = 320$$
Confusion Matrix

| TP: 20 | FP: 80  |
| ------ | ------- |
| FN: 80 | TN: 320 |

Precision: $$precision = \frac{TP}{TP+FP}=\frac{20}{20+80} = 0.2 = 20\%$$
Recall = TPR

F1-score: $$F1-score = 2 \times \frac{precision \times recall}{precision + recall} = \frac{0.08}{0.4}= 0.2= 20\%$$
Specificity: $$specificity = \frac{TN}{TN + FP} = \frac{320}{400} = 0.8 = 80\%$$
Accuracy: $$accuracy = \frac{TP+TN}{TP+FP+TN+FN}=\frac{340}{500}=0.68=68\%$$
# FAQ: Machine Learning & Data Mining
#### Cos'è l'apprendimento automatico e quali sono i diversi tipi di apprendimento?
L'apprendimento automatico (machine learning) è una disciplina che deriva dall'intelligenza artificiale che si occupa di creare sistemi che *apprendono e migliorano le performance* a partire da un *insieme di dati* e che siano successivamente in grado di *effettuare previsioni* e analisi.
L'apprendimento automatico può essere suddiviso per varie caratteristiche, la divisione principale è legata ai paradigmi di learning:
- *apprendimento supervisionato*: caso in cui la variabile target è disponibile, si dice che i dati sono etichettati, i risultati del modello sono confrontati con i valori reali disponibili.
- *apprendimento non supervisionato*: i dati non sono etichettati quindi la variabile target non si conosce a priori, tipicamente applicato per task di descrizione.
- *apprendimento semi-supervisionato*: alcuni dati sono etichettati e alcuni no, si possono usare quelli disponibili come base per il modello, si mischiano i due paradigmi di learning.
- *reinforcement learning*: paradigma in cui un agente deve raggiungere un obiettivo e riceve dei premi ad ogni step corretto e delle penalità per ogni errore commesso, cercando di imparare dai feedback ricevuti.

In poche parole l'apprendimento automatico è il processo di sviluppare un modello che apprenda dai dati e sia in grado di generalizzare ciò che ha imparato anche a nuovi dati.

#### Cosa sono gli alberi decisionali e come funzionano?
Gli alberi decisionali sono algoritmi di machine learning *supervisionato* applicabili sia per task di *classificazione* che *regressione*, fanno parte dei *modelli logici*.
Ogni albero decisionale è composto dalle seguenti caratteristiche:
- *nodo radice*: il nodo dal quale si genera l'albero
- *nodi*: rappresentano gli attributi del dataset sui quali applicare i test
- *rami*: rappresentano la suddivisione dei nodi data dal test
- *foglie*: sono dei nodi senza figli, rappresentano le classi che il modello predice

Ciascun albero decisionale viene costruito a partire da una serie di *test effettuati sugli attributi*, che ne *separano le varie classi in split*, l'obiettivo è quello cercare una separazione che *massimizzi il guadagno* di informazioni (information gain) e riduca quindi la misura di impurità del nodo (es. entropia o indice di gini).
I nodi con l'information gain più alto vengono posti in cima all'albero.
Gli alberi decisionali sono algoritmi molto *efficaci e versatili* che possono gestire molti tipi di dati, inoltre per via della loro natura i risultati sono *facilmente interpretabili*, tuttavia è importante saper gestire la *crescita dell'albero* in quanto alberi troppo profondi possono portare a *condizioni di overfitting*.

#### Cosa sono le Support Vector Machine (SVM) e come funzionano?
Le SVM sono un tipo di algoritmo di machine learning *supervisionato* utilizzabili per *classificazione* e *regressione*, che fanno parte dei *modelli geometrici*.
Lo scopo delle SVM è di trovare un *separatore* (decision boundry) che *meglio separi le classi* nel grafico. 
Quando si ha a che fare con uno spazio bidimensionale il separatore è una retta, nel caso di spazi a dimensioni maggiori si parla di iperpiano.
*Maggiore è la distanza* tra il separatore e i punti dati più vicini (chiamati vettori di supporto), *migliore sarà la separazione*, questa distanza si chiama *margine*.
Si può distinguere tra *Hard Margin*, quando non si ammettono errori nella ricerca del separatore, e *Soft Margin*, quando vogliamo ammettere una certa tolleranza agli errori.
La tolleranza può essere controllata da un *iperparametro di regolarizzazione* $C$ il cui valore determina la quantità di errori ammessi, maggiore è il valore e minore sarà la tolleranza.
Le SVM fanno uso di *kernel function* per trovare separatori lineari anche quando la relazione tra i dati non è lineare.
Le kernel function trasformano, *scalano i dati* dallo spazio di dimensioni di partenza in uno *spazio di dimensioni maggiori*, senza tuttavia mappare realmente i dati nel nuovo spazio ma calcolando solo i dot product guadagnandone in efficienza.
Esistono vari tipi di di kernel function a seconda delle relazioni nei dati e dal risultato che si vuole ottenere, es. funzioni polinomiali, sigmoidi o radiali. 
In generale SVM sono algoritmi *potenti* ed *efficaci*, tuttavia possono soffrire di *problematiche come curse of dimensionality* e dipendono molto dalla *qualità dei dati*.

#### Cos'è l'algoritmo K-Nearest Neighbors (KNN) e come funziona?
KNN è un algoritmo di apprendimento *supervisionato* utilizzabile per task di *classificazione* e *regressione*, fa parte dei *modelli geometrici*.
L'obiettivo di KNN è quello *predire l'etichetta* di un nuovo dato sulla base delle *etichette dei suoi $k$ vicini* più vicini nello spazio, i vicini vengono calcolati con l'uso di varie misure di distanza.
KNN è un algoritmo detto "*lazy*" perchè *memorizza le etichette* di ciascun elemento, e per questo risulta *efficace quando la funzione target è particolarmente complessa*, tuttavia può essere *computazionalmente costoso*.
In caso di *valori discreti* l'etichetta del nuovo dato viene decisa in base alla *frequenza dei valori* dei suoi $k$ vicini.
Per *valori numerici* invece di effettua la *media dei valori* dei vicini e si assegna poi la nuova etichetta.

#### Cosa sono le regole di associazione e come vengono utilizzate nel data mining?
Le *regole associative rappresentano relazioni tra elementi* (itemset) nei dati, sono del tipo $A \to B$ dove $A \cap B = \emptyset$.
Si basano sull'idea che *eventi che avvengono spesso assieme sono in relazione* tra di loro.
Le regole vengono scoperte tramite l'*applicazione di algoritmi di data mining* (es. APRIORI), con lo scopo di essere applicate per *ottenere benefici e vantaggi* o *comprendere meglio il problema* che si sta analizzando.
Ciascuna regola una volta scoperta può essere *valutata* tramite l'utilizzo di metriche come *Support* e *Confidence*, spesso applicate assieme ad una soglia minima di riferimento al di sotto della quale le regole vengono scartate.

#### Cos'è la cross-validation e perché è importante?
La cross-validation è una tecnica utilizzata nell'apprendimento automatico che *divide il dataset in partizioni* e *addestra il modello su ciascuna di esse*, *escludendone una* per il test, questo processo si *ripete iterativamente* finchè tutte le partizioni sono state utilizzate per il test.
Esistono diverse varianti per la cross-validation tra cui: k-fold, stratified k-fold e leave-one-out cross-validation.
Questa tecnica è *molto utile* in casi in cui si ha a che fare con *dataset di dimensioni ridotte*, inoltre fornisce una *stima attendibile delle performance* del modello e aiuta a *ridurre il rischio di overfitting*.

#### Cosa sono gli ensemble di modelli e come migliorano le prestazioni predittive?
Gli ensemble method sono una categoria di modelli che combinano assieme *più modelli semplici* per ottenere un *modello finale complessivamente più performante*.
Si possono distinguere in *Bagging* (Bootstrap Aggregating), in cui i modelli semplici vengono addestrati in maniera indipendente l'uno dall'altro e sono considerati *variance-reduction*, es. Random Forest.
E *Boosting*, in cui i modelli vengono addestrati in serie, con lo scopo di correggere gli errori del modello precedente, sono di tipo *bias-reduction*, es. Adaptive Boosting, Gradient Boosting o Extreme Gradient Boosting.
In generale i modelli di ensemble sono generalmente più *efficienti*, e *robusti*, tuttavia possono risultare *costosi* e *complessi*.

#### Cosa sono le metriche di performance e come vengono utilizzate per valutare i modelli di apprendimento automatico?
Le metriche di performance sono delle misure che permettono di *calcolare le prestazioni dei modelli* sotto vari punti di vista e caratteristiche.
La scelta delle *metriche più opportune* è fondamentale per poter valutare in maniera chiara i risultati restituiti dal modello, in modo da *evitare risultati che possono essere fuorvianti* (es. accuracy per dataset sbilanciati).
A seconda del task che si sta valutando esistono differenti metriche di valutazione (es. per classificazione e per regressione).
In *task di classificazione* i risultati vengono riportati in una tabella chiamata *matrice di confusione* suddivisi per:
- *True Positive*: risultati predetti come positivi che sono effettivamente positivi
- *False Positive*: risultati predetti come positivi che sono in realtà negativi
- *False Negative*: risultati predetti come negativi che sono in realtà positivi
- *True Negative*: risultati predetti come negativi che sono effettivamente tali

Questi valori vengono poi usati per poter calcolare i valori di varie metriche come accuracy, precision, recall ecc.
In *task di regressione* invece si tende a misurare la *differenza tra i valori predetti e i valori reali* sotto vari punti di vista, in base al più opportuno.

#### Descrivi l'algoritmo Find-S nell'apprendimento dei concetti e come trova un'ipotesi massimamente specifica.
L'*apprendimento dei concetti* è un sottocampo dell'apprendimento induttivo che si occupa di *associare un concetto* o una definizione a *ciascun esempio* a *partire dalle relazioni* presenti nei dati, tramite la scoperta di una funzione target.
L'algoritmo *Find-S riduce lo spazio delle ipotesi* (esempi potenzialmente coerenti con i dati di training), *trovando un ipotesi massimamente specifica* che rappresenti il concetto target.
Find-S comincia inizializzando il confine (S) come massimamente specifico, e per ogni esempio *generalizza il confine* fino a quando non trova un ipotesi massimamente specifica coerente con i dati di training.
L'algoritmo nel suo funzionamento *considera solo esempi positivi*, e assume che *non vi siano errori nei dati*, qualora questo non fosse vero non avremmo nessuna garanzia della correttezza dei risultati ottenuti.

#### Cos'è l'entropia nell'apprendimento automatico e come viene utilizzata negli alberi decisionali?
L'entropia è una *misura di impurità* di un attributo (nodo negli alberi decisionali), indica quanto i valori in un nodo siano distribuiti in maniera uniforme.
Un *alto valore* di entropia suggerisce un alto disordine o impurità, indica che i *valori appartengono a più classi*. 
Un *basso valore* di entropia suggerisce una bassa impurità, i *valori appartengono per lo più ad una classe*.
Il valore di entropia è compreso nell'intervallo 0 e 1 ma nel caso multiclasse può anche essere maggiore di 1.
L'entropia negli alberi decisionali viene utilizzata assieme all'*information gain*, che *misura la riduzione dell'imputità* per un determinato test su un nodo.
L'obiettivo è quello di *massimizzare il guadagno* e di porre i nodi con l'information gain maggiori in cima all'albero.
Esistono varie misure di impurità le principali sono *Entropia* e *Gini Index*.

#### Qual è il rapporto di guadagno e perché è preferibile al guadagno di informazione nella selezione degli attributi per gli alberi decisionali?
Il gain ration rappresenta una *variante normalizzata* dell'information gain, ricavata dal rapporto tra information gain e split information
E' una misura che *penalizza gli attributi che generano suddivisioni in tanti piccoli gruppi*, questo perchè generalmente questo tipo di attributi sono ritenuti *meno significativi* anche se hanno un alto information gain, e possono portare ad *overfitting*.

#### Spiega il concetto di funzioni kernel e come vengono utilizzate negli SVM per classificare dati non linearmente separabili.
Le funzioni kernel sono tecniche utilizzate per *trasformare*, scalare i dati da uno *spazio di dimensioni di partenza* ad uno *spazio di dimensioni maggiori*, senza che sia necessario mappare o calcolare le coordinate dei punti nel nuovo spazio.
Per ottenere questo risultato si utilizzano delle misure di similarità.
Nelle SVM vengono utilizzate per *trovare un separatore lineare* nel nuovo spazio anche quando i *dati non sono linearmente separabili*.
Queste tecniche sono computazionalmente efficienti tuttavia è necessario scegliere attentamente la funzione kernel più opportuna.
Alcuni esempi di funzioni kernel sono, polinomial, sigmoid o radial function.

#### Descrivi il clustering k-means e spiega come funziona l'algoritmo.
K-means è un algoritmo di clustering che fa parte della famiglia *distance-based*, ovvero che basano il *raggruppamento su misure di prossimità* e similarità dei dati, calcolate tramite misure di distanza.
L'intuizione alla base è che *punti dati simili siano vicini nello spazio*.
K-means è un algoritmo di *clustering esclusivo*, cioè *un punto può appartenere ad uno e un solo cluster*.
Il funzionamento è il seguente:
1. Dopo aver determinato il valore di $k$ (numero di cluster) e la posizione dei centroidi iniziali (tipicamente inizializzata a random) si generano i primi cluster.
2. Sulla base della *media dei punti* per ciascun cluster vengono *aggiornate le posizioni dei $k$ centroidi* (riduzione della varianza).
3. Il procedimento si *ripete fino a convergenza* o fino a quando i centroidi variano di poco.

K-means è un algoritmo *versatile* ed *efficace*, tuttavia la qualità dei cluster dipende molto dalla *qualità dei dati* e dalla *scelta dei centroidi iniziali*.

#### Cos'è il supporto e la fiducia nelle regole di associazione e come vengono utilizzati per identificare regole significative?
Support e Confidence sono due *metriche per la valutazione* di regole associative.
Il supporto misura l'*importanza di una regola sul totale delle transazioni*, è calcolata come segue $$support = \frac{freq(A,B)}{N}$$
La fiducia misura la *forza della relazione tra due elementi di una regola*, è calcolata come segue $$confidence = \frac{freq(A,B)}{freq(A)}$$
Entrambe queste misure vengono spesso confrontate con un *valore di soglia minimo* determinato in precedenza, al di sotto del quale *le regole che non superano la soglia vengono scartate*.
Il valore di soglia è determinato in base a quante regole vogliamo ottenere e all'importanza delle stesse.

#### Descrivi il clustering Fuzzy C-means e spiega come funziona l'algoritmo.
Fuzzy C-means è un algoritmo di clustering appartenente alla categoria di *overlapping clustering*, in cui *più punti possono appartenere a più cluster* sulla base di un *grado di appartenenza* (degree of membership) associato a ciascun punto.
Il grado di appartenenza *varia da 0 a 1* e la somma dei gradi di appartenenza di tutti i punti uguali deve essere pari a 1.
Il funzionamento è il seguente:
1. dopo aver determinato il valore di $k$ si *inizializzano i primi cluster*, e si assegnano i gradi di appartenenza.
2. Si calcola la *vicinanza di ciascun punto al centro* e si *ricalcolano i cluster* aggiornando anche i gradi di appartenenza.
3. il processo termina al raggiungimento della *convergenza* o fino al raggiungimento del numero massimo di iterazioni.

#### Descrivi il clustering gerarchico e spiega come funziona l'algoritmo.
Il clustering gerarchico è una categoria di clustering che crea una *gerarchia di raggruppamenti* dalla forma ad albero.
Può essere diviso in agglomerative e divisive clustering in base alla strategia addottata.
*Agglomerative Clustering* (bottom-up) è la stategia più utilizzata e si basa nel *raggruppare i singoli punto dati in cluster*, in base a varie misure di distanza, fino al raggiungimento di un cluster unico.
*Divisive Clustering* (top-down) invece funziona in maniera inversa e partendo da un unico cluster cerca di *creare gruppi più piccoli fino al raggiungimento dei singoli punti*.
Nel caso della strategia più comune, questo è il funzionamento:
1. si creano cluster partendo dai singoli punti.
2. in base alla misura di distanza scelta (es. single linkage, complete linkage, average linkage, centroid linkage) si *raggruppano i singoli punti in cluster via via più grandi*.
3. il procedimento si ripete fino all'ottenimento di un *singolo cluster che comprenda tutti i punti iniziali*.

Il clustering gerarchico è una tecnica utile se si vogliono scoprire relazioni tra i dati, inoltre data la forma simile ad un albero (dendrogramma) del *raggruppamento risulta facilmente interpretabile*, tuttavia le prestazioni dipendono molto dalla *qualità dei dati* e dalle *misure di distanza scelte*, oltre che dalla *quantità dei dati*.

#### Descrivi GMM e spiega come funziona l'algoritmo.
GMM è un algoritmo di *clustering probabilistico* in cui ciascun punto può appartenere a *più cluster con un valore di probabilità*.
in particolare GMM assume una *distribuzione Gaussiana* tra i dati, pertanto i raggruppamenti sono determinati in base ai parametri della distribuzione.
Il funzionamento si divide in due fasi principali expectation e massimization:
1. inizialmente dopo aver determinato il valore di $k$ i *parametri della distribuzione vengono inizializzati random*.
2. *E-step*: l'*appartenenza dei punti* ai singoli cluster viene determinata in base ai *valori dei parametri*.
3. *M-step*: in base all'assegnamento dei punti ai vari cluster si *ricalcolano i parametri* della distribuzione.
4. il procedimento si ripete fino al raggiungere della *convergenza* o fino al raggiungimento di un *numero massimo di iterazioni*.

GMM risulta essere un algoritmo *potente* e *versatile*, tuttavia può essere computazionalmente *costoso* e *complesso* e i risultati possono dipendere dai *valori iniziali dei parametri della distribuzione*.

