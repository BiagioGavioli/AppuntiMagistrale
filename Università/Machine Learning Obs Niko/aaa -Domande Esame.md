
1) [[Domanda 2]] Sul concept learning, ha dato una frase del tipo: serate in cui luca guarda la televisione. Da questa frase bisognava spiegare i dati, la funzione target e descrivere in modo formale il problema di learning del concetto target
2) [[Domanda 3]] Rappresentante geometrica e formula di un separatore lineare
3) [[Domanda 4]] Descrivere la struttura di un albero decisionale e come viene classificata un istanza
4) [[Domanda 5]] Perché l’SVM è considerato kernel
5) [[Domanda 6]] Algoritmi candidate-elimination (Ti sei dimenticata di dire che il candidate-elimination era da applicare dati degli esempi <?,?,?>. E che l’albero era da costruire e disegnare)
6) [[Domanda 7]] Curva ROC
7) [[Domanda 8]] Alberi regressori
8) [[Domanda 9]] Regressore lineare
9) [[Domanda 10]] Regressione polinomiale a 1, 6, 11 parametri, scrivere formule e grafico ed usarli come esempi per spiegare underfitting e overfitting con punti inventati
10) [[Domanda 11]] Definizione e predictive o descriptive clustering. Distance based clustering.
11) [[Domanda 12]] Confidence, support e association rules. Definizioni e spiegazioni
12) [[Domanda 13]] Matrice predictive e descriptive e matrice supervised e unsupervised
13) [[Domanda 14]] Algoritmo APRIORI e i suoi vantaggi e svantaggi
14) [[Domanda 15]] AUC e graficare modello con performance perfette, pessime, ramdom guess, buone
15) [[Domanda 16]] Algoritmo induttivo e bias induttivo
16) [[Domanda 17]] Descrivere il processo KDD e le sue fasi
17) [[Domanda 18]] Descrivere l'apprendimento supervisionato, l'apprendimento non supervisionato, l'apprendimento semi-supervisionato e l'apprendimento per rinforzo. Spiegare gli input, gli output e lo scopo
18) Spiegare l'algoritmo Find-S, vantaggi e svantaggi
19) [[Domanda 20]] Che cos'è il bias induttivo, descrivere che cos'è uno spazio delle ipotesi biased e unbiased
20) [[Domanda 21]] What is the k-means algorithm and explain the objective execution and output
21) **DA FINIRE** [[Domanda 22]] Practical use for supervised learning and unsupervised learning (this one could be invented by us or an example from the lectures) **DA FINIRE**
22) what are the principles bagging is based on?
23) [[Domanda 24]] What is MSE
24) Disegnare un grafico di un algoritmo basato sulle istanze per k=5 e k=3
25) Find-S soluzione e limiti
26) K-means pro e con e la metrica di bontà dell'algoritmo
27) SVM caso non lineare + equazioni
28) [[Domanda 30]] entropia + definizione purezza + algortimi applicati con entropy

---
#### PDF 1 – Introduction to Machine Learning
1) Cos’è l’apprendimento automatico e quali sono i diversi tipi di apprendimento
2) [[Quali sono i tre ingredienti fondamentali del Machine Learning]]
3) Dare le definizioni di ipotesi, funzione di loss, apprendimento, modello e inferenza
4) Dare una rappresentazione geometrica in R2\mathbb{R}^2R2 del concetto di separabilità lineare dei dati. Specificare e descrivere la formula del separatore
5) Cosa sono le matrici predictive/descrittive e supervised/unsupervised
6) Quali sono gli usi pratici dell’apprendimento supervisionato e non supervisionato

#### PDF 2 – Use of data in Machine Learning
1) Cos’è la cross-validation e perché è importante
2) Dare la definizione di bias
3) Dare la definizione di varianza
4) Spiegare generalizzazione, underfitting e overfitting

#### PDF 3 – Linear models
1) Quali formule descrivono i modelli a regressione lineare, logistica e polinomiale
2) Descrivere la regressione polinomiale a 1, 6 e 11 parametri; scrivere le formule, disegnare il grafico e usarlo per spiegare underfitting e overfitting
3) Cos’è il MSE

#### PDF 4 – Learning protocols
1) Descrivere batch learning, online learning e active learning

#### PDF 5 – Concept learning
1) Dare la definizione di concept learning e fare un esempio in un dominio di propria invenzione
2) Descrivere l’algoritmo Candidate-Elimination e applicarlo agli esempi forniti
3) Descrivere l’algoritmo Find-S e come trova un’ipotesi massimamente specifica
4) Quali sono soluzione e limiti di Find-S
5) Cos’è il bias induttivo? Descrivere lo spazio delle ipotesi biased e unbiased
6) Cos’è un algoritmo di apprendimento induttivo

#### PDF 6 – Decision trees
1) Cosa sono gli alberi decisionali e come funzionano
2) Descrivere l’algoritmo di tree induction
3) Cos’è l’entropia e come viene utilizzata negli alberi decisionali
4) Cos’è il gain ratio e perché può essere preferibile all’information gain
5) Descrivere gli alberi di regressione

#### PDF 7 – Metriche di performance
1) Cosa sono le metriche di performance e come vengono utilizzate per valutare i modelli
2) Cos’è e a cosa serve l’AUC ROC
3) Disegnare e spiegare ROC/AUC per un modello con performance perfette, pessime, random guess e buone

#### PDF 8 – Model Ensembles
1) Come funziona l’algoritmo di Bagging? Per quali motivi viene impiegato
2) Descrivere l’algoritmo di apprendimento di una Random Forest
3) Cosa sono gli ensemble di modelli e come migliorano le prestazioni predittive

#### PDF 9 – k-NN
1) Cos’è l’algoritmo k-Nearest Neighbors e come funziona
2) Qual è lo scopo dell’algoritmo k-NN? Quali funzioni target utilizza nel caso base e nelle estensioni
3) Cos’è la curse of dimensionality relativamente a k-NN? Quali soluzioni vengono adottate
4) Disegnare un grafico di un algoritmo basato sulle istanze per k=5k=5k=5 e k=3k=3k=3

#### PDF 10 – SVM
1) Cosa sono le Support Vector Machine e come funzionano
2) Perché l’SVM è considerato un metodo kernel
3) Spiega il concetto di funzioni kernel e come vengono utilizzate negli SVM per classificare dati non linearmente separabili

#### PDF 11 – Unsupervised learning – clustering
1) Dare la definizione di clustering, clustering predittivo, clustering descrittivo e distance-based clustering
2) Qual è lo scopo di k-means? Qual è la formula della funzione obiettivo? Come si scelgono i centri iniziali
3) Descrivi il clustering k-means e spiega come funziona l’algoritmo
4) Quali sono pro e contro di k-means e qual è la metrica di bontà dell’algoritmo
5) Descrivi il clustering gerarchico e spiega come funziona l’algoritmo
6) Descrivi GMM e spiega come funziona l’algoritmo

#### PDF 12 – Data mining
1) Cos’è il KDD? Dare la definizione presente in letteratura, spiegare tutti i termini e descrivere le fasi del processo
2) Descrivere il processo di KDD e le sue fasi
3) Cosa sono le regole di associazione e come vengono utilizzate nel data mining
4) Dare la definizione di regola associativa e fornire un esempio reale. Descrivere il problema di scoperta delle regole associative
5) Cos’è il supporto e la confidence/fiducia nelle regole di associazione? Come vengono usati per identificare regole significative
6) Descrivi l’algoritmo APRIORI e i suoi vantaggi e svantaggi

 