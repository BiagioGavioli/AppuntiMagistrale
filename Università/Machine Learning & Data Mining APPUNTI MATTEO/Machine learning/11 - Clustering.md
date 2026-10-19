---
indice: "[[Index - Machine Learning]]"
lezione precedente: "[[09 - Neural Network]]"
lezione successiva: "[[11 - Data Mining]]"
tags:
  - "#1°Anno"
  - "#1°Semestre"
  - "#LM"
  - "#ML"
link:
  - https://classroom.google.com/u/1/
Date: 05-12-2024
Time: 10:36
info: gli appunti fanno riferimento al corso di ML dell'anno 2024/25
---
# Clustering
>Le tecniche di Clustering fanno parte della categoria degli algoritmi di **apprendimento non supervisionati**, in quanto nei dati **non sono presenti delle variabili target** o feature etichettate.

>L'obiettivo è raggruppare dati simili tra loro in gruppi o **cluster**, senza l’uso di etichette predefinite. 
>In pratica, il modello analizza le caratteristiche dei dati per identificarne automaticamente una struttura sottostante.

- Non disponendo di una variabile target assumiamo che il concetto da imparare (learning target) sia una misura di distanza
- Puntiamo a trovare cluster compatti in relazione alla misura di distanza
## Clustering descrittivo
>I modelli descrittivi si concentrano sull’**analisi dei dati** per *identificare pattern, strutture o relazioni all’interno di un dataset* senza predire un risultato futuro.

Applicazioni:
- scoprire segmenti o gruppi nascosti
- identificare relazioni o caratteristiche condivise
- ridurre la dimensionalità dei dati

## Clustering predittivo
>Sebbene il clustering sia principalmente utilizzato per scopi descrittivi, può anche essere impiegato nei **modelli predittivi** come fase intermedia o ausiliaria. 
>Questo accade quando il clustering f*ornisce informazioni utili per predire un risultato futuro*.

Applicazioni:
- i cluster possono essere utilizzati per creare nuove variabili predittive
- etichettatura semi-supervisionata
- costruire modelli specifici per ciascun cluster

## Clustering basato sulla distanza
>Il clustering basato sulla distanza è un approccio, dove i dati vengono raggruppati in cluster sulla base della **prossimità** o **similarità** calcolata con una misura di distanza. 
>
>Questo metodo assume che punti dati più vicini l'uno all'altro abbiano caratteristiche simili e possano essere raggruppati insieme.

![[Pasted image 20260115161410.png|400]]

- **Scatter:** gruppo di istanze con un centro ben definito con una relazione di distanza tra loro (dispersione).
- **Within-cluster scatter:** definisce la compattezza di ciascun cluster rispetto ai rispettivi elementi (dispersione all'interno del cluster).

==Le istanze simili (o più vicine) vengono raggruppate nello stesso cluster e viceversa==

##### Problemi: Clustering
>**Problema 1.** trovare un valore di $k$ (numero di cluster) ottimale rispetto al training set del nostro problema

**Soluzione:**
- Solitamente una soluzione sufficientemente buona è quella di penalizzare valori di $k$ troppo elevati che portano ad overfitting, e cercare di stimare il numero educatamente

>**Problema 2.** trovare una soluzione globale ottimale per problemi grandi, in modo da rendere funzionale il modello su più situazioni

**Soluzione:**
- *approccio euristico:* trovare una soluzione accettabile, invece di quella ottima
- *soft clustering:* offrire alle classificazioni un certo grado di tolleranza agli errori (rilasso il problema)

### Misure di distanza 
>Se le nostre feature sono numeriche ($X=R^d$), la misura di distanza più ovvia è la distanza euclidea. Tuttavia, esistono altre misure di distanza, alcune delle quali possono essere generalizzate a feature non numeriche.
- intervallo $[0,+\infty]$
- distanza tra due punti in $R^n$ 
	- Euclidea
	- Minkowski
---
## Tecniche di clustering
## Exclusive Clustering 
>L’**exclusive clustering** (o **hard clustering**) è una tipologia di clustering in cui ogni punto dati appartiene esclusivamente a un unico cluster.

### K-Means
>K-means apprende un clustering predittivo: apprende un modello di clustering dai dati di addestramento che può successivamente essere utilizzato per assegnare nuovi dai ai cluster.
>K-Means è un algoritmo di **exclusive predictive clustering** che divide i dati in $k$ cluster, dove $k$ è un parametro specificato dall’utente. 

- **dati**: set di osservazioni $(x_1, x_2, ..., x_n)$, dove ogni osservazione è un vettore d-dimensionale di numeri reali.
- **obbiettivo**: **minimizzare la varianza intra-cluster**, cioè la somma delle distanze quadrate dei punti dati dai centroidi dei cluster.
- **funzione obbiettivo**: 
	![[Pasted image 20260115170540.png||200]]
##### Funzionamento: K-Means
1. **Inizializzazione**:
    - Scegli $k$ punti casuali dal dataset come centroidi iniziali (i "centri" dei cluster).
	    - Usare i primi k esempi del dataset
	    - Selezionare istanze a intervalli regolari
	    - Scegliere k esempi in modo casuale
	    - Generare k punti casuali
	    - Partizionare il dataset in k sottoinsiemi esclusivi e considerare i centroidi di questi sottoinsiemi
2. **Assegnazione dei punti ai cluster**:
    - Ogni punto dati viene assegnato al cluster il cui centroide è il più vicino (*distanza euclidea tipicamente*).
3. **Aggiornamento dei centroidi**:
    - Per ogni cluster, *ricalcola il centroide come la media dei punti assegnati*.
4. **Ripetizione**:
    - Ripeti i passaggi 2 e 3 fino a quando:
        - I *centroidi non cambiano significativamente* (convergenza).
        - Raggiunto un numero massimo di iterazioni.
5. **Test:**
	- Utilizzo la SSE, ovvero la somma delle differenze quadrate tra ogni osservazione x appartenente a un cluster S e la media del cluster $u_i$.
	- Più l'SSE è basso più i punti sono vicini ai rispettivi centroidi, clustering migliore.

![[es_km.png]]
*l'immagine riassume il funzionamento del clustering k-means*

##### Vantaggi e Svantaggi:
- (+) **facile da implementare**
- (-) **problema NP-completo** 
- (-) non è garantito che il punto di convergenza sia il minimo globale
- (-) le **performance dipendono dalla misura di distanza** scelta
- (-) dataset grandi **aumentano la complessità** dell'algoritmo
- (-) scelte dei **centroidi iniziali possono portare a risultati diversi**

## Overlapping Clustering
>L'**overlapping clustering** è una tipologia di clustering in cui un *punto dati può appartenere a più di un cluster contemporaneamente.* 
>Questa tecnica è utile quando i confini tra i cluster non sono ben definiti, o quando un dato ha caratteristiche che lo rendono rilevante per più gruppi.

- **Appartenenza multipla:** Ogni punto può appartenere a più cluster con un *grado di appartenenza* (degree of membership)(solitamente espresso come una probabilità o un peso).

### Fuzzy C-Means (FCM)
>L'algoritmo **Fuzzy C-Means** è una tecnica di overlapping clustering che permette a ciascun punto dati di appartenere a più cluster con un **grado di appartenenza**. 
>Questo grado è rappresentato da un valore compreso tra 0 e 1, dove la somma dei gradi di appartenenza di un punto su tutti i cluster è uguale a 1.

- **Dati**: insieme finito di n esempi $X={x_1,...,x_n}$
- **Obbiettivo**:
	- trovare una serie di c centroidi $C={c_1,...,c_c}$
	- una matrice di partizione U, dove ogni elemento indica il grado di appartenenza di $x_i$ al cluster j.
	- minimizzare la funzione obbiettivo
	- la procedura converge ad un minimo locale
##### Funzionamento: FCM
1. **Inizializzazione**:
    - Inizialmente, vengono assegnati casualmente a ciascun punto dei numeri che indicano **quanto appartiene a ogni cluster** (livelli di appartenenza). Questi numeri devono sommare a 1 per ogni punto.
2. **Trovare i centri dei cluster**:
    - *Calcoliamo i centri* dei cluster (chiamati **centroidi**) *basandoti sui punti dati e sui loro livelli di appartenenza*. 
	- Più un punto appartiene a un cluster, più influenza avrà sul calcolo del centro di quel cluster.
- **Aggiornare i livelli di appartenenza**:
    - Per ogni punto, *ricalcoliamo quanto appartiene a ogni cluster in base a quanto è vicino al centro di quel cluster*. 
    - Se un punto è vicino, il suo livello di appartenenza sarà alto; se è lontano, sarà basso.
- **Ripetizione**:
    - Continuiamo a calcolare i centroidi e aggiornare i livelli di appartenenza finché i valori non cambiano più di tanto (cioè il modello "converge").

##### Vantaggi e Svantaggi:
- (+) adatto per dati con con cluster che **non sono ben separati**
- (+) **adatto a dati rumorosi**
- (-) la scelta della **matrice iniziale può influenzare i risultati**
- (-) **computazionalmente più costoso**

## Clustering Gerarchico
>Il clustering gerarchico è un approccio alternativo al clustering K-means per identificare gruppi nel dataset, che non richiede di pre-specificare il numero di cluster da generare.
>è una tecnica di clustering che crea una gerarchia di gruppi (cluster) organizzati in una struttura ad **albero**. 
>Questa gerarchia consente di esplorare i dati a diversi livelli di granularità, *partendo da un unico cluster che include tutti i dati fino a raggiungere gruppi sempre più piccoli* (o viceversa).

Ci sono due approcci principali:
1. **Agglomerative Clustering (Bottom-Up)**:
    - Si parte con ogni punto come un singolo cluster.
    - Gradualmente, i *cluster più simili vengono uniti finché non rimane un unico cluster* contenente tutti i dati.
    - Questo è il metodo più comune.
2. **Divisive Clustering (Top-Down)**:
    - Si parte con un unico cluster che include tutti i punti.
    - Gradualmente, i *cluster vengono divisi in gruppi più piccoli* fino a quando ogni punto diventa un cluster separato.
    - Meno usato rispetto all'approccio agglomerativo.

##### Funzionamento: Agglomerative Clustering
1. **Inizializzazione**:
    - Ogni punto dati è considerato un cluster separato.
2. **Calcolo della similarità**:
    - Si *misura quanto sono simili (o vicini) tra loro i cluster.* Questa misura è chiamata **distanza inter-cluster** e può essere calcolata in diversi modi:
        - *Single Linkage*: Distanza minima tra due punti di cluster diversi.
        - *Complete Linkage*: Distanza massima tra due punti di cluster diversi.
        - *Average Linkage*: Media delle distanze tra tutti i punti di cluster diversi.
        - *Centroid Linkage*: Distanza tra i centroidi dei cluster.
3. **Unione dei cluster**:
    - I due *cluster più simili vengono uniti* in un unico cluster.
4. **Ripetizione**:
    - Si *ricalcolano le distanze tra i nuovi cluster e si uniscono nuovamente i due cluster* più vicini.
    - Questo processo continua finché tutti i punti non sono stati uniti in un unico cluster.
5. **Output**:
    - Il risultato è un **dendrogramma**, un diagramma ad albero che mostra l’ordine in cui i cluster sono stati uniti e le distanze relative.

##### Vantaggi e Svantaggi:
- (+) il dendrograma fornisce una **rappresentazione intuitiva dei dati**
- (+) **non richiede di specificare il numero di cluster**
- (-) la **complessità aumenta rapidamente** con il numero di punti $O(n^2)$
- (-) **dipende molto dalle metriche di distanza** scelte
- (-) **aggiunta** di una singola nuova istanza può alterare radicalmente l'intera struttura

## Probabilistic Clustering
>Il **probabilistic clustering** è una tecnica in cui i punti dati vengono assegnati a cluster in base a probabilità. 
>Il probabilistic clustering *considera che un punto possa appartenere a più cluster con diverse probabilità*.

- **Modello probabilistico:** Ogni cluster è rappresentato da una distribuzione probabilistica (ad esempio, una distribuzione normale o gaussiana).
- **Appartenenza frazionaria:** Un punto dati può appartenere parzialmente a più cluster in base alle probabilità calcolate.

>Un **mixture model** è un modello probabilistico che assume che tutti i punti dati siano generati da una mescolanza di un numero finito di distribuzioni con parametri sconosciuti. Quindi, si regolano i parametri del modello per massimizzare la probabilità che esso produca esattamente i dati che abbiamo osservato.
### Mixture of Gaussians (GMM - Gaussian Mixture Model)
>Il **Mixture of Gaussians** è un tipo di probabilistic clustering in cui i cluster vengono modellati come distribuzioni gaussiane (campane). 
>Un **Gaussian Mixture Model (GMM)** assume che i dati siano generati da una combinazione di più distribuzioni gaussiane.

![[Pasted image 20260115173139.png||400]]


##### Funzionamento: GMM
1. **Inizializzazione:**
    - Si definisce il numero di cluster ($k$) e si inizializzano casualmente i parametri delle gaussiane:
        - Media ($\mu$) rappresenta il centro della gaussiana.
        - Varianza ($\sigma$) rappresenta la grandezza della gaussiana.
        - Peso ($\pi$): rappresenta la proporzione di punti appartenenti a quel cluster.
2. **Passaggio E (Expectation):**
    - Per ogni punto dati, si calcola la **probabilità di appartenenza** a ciascun cluster, utilizzando la funzione di densità della distribuzione gaussiana.
3. **Passaggio M (Maximization):**
    - Si aggiornano i parametri delle gaussiane ($\mu$, $\sigma$, $\pi$) in base alle probabilità calcolate nel passo precedente. È la massimizzazione della verosimiglianza delle distribuzioni di dati.
4. **Iterazione:**
    - Si ripetono i passaggi E e M finché i parametri non convergono (cioè, non cambiano significativamente).

##### Vantaggi e Svantaggi:
- (+) **maggiore flessibilità** nella creazione dei cluster
- (-) **computazionalmente costoso**
- (-) **parametri iniziali possono portare a risultati non ottimi**


