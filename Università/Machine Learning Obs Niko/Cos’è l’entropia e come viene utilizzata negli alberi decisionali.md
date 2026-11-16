#### **Purezza e impurità**
La **purezza** indica quanto gli esempi contenuti in un nodo appartengono tutti alla stessa classe.
- Un nodo è **puro** se tutti i suoi esempi appartengono alla stessa classe
- Un nodo è **impuro** se contiene esempi di più classi

Per un problema binario, se $n_+$ è il numero di esempi positivi e $n_-$ quello dei negativi, la proporzione di esempi positivi è:
$$p_+=\frac{n_+}{n_+ + n_-}$$
Una misura di impurità ideale cale 0 quando $p_+ = 0$ oppure $p_+ = 1$, cioè quando tutti gli esempi sono della stessa classe, ed è massima quando $p_+ = 1/2$, cioè quando due classi sono equilibrate.

#### **Entropia**
L'**entropia** è una misura di impurità e incertezza di una collezione di esempi. E' minima quando il nodo contiene esempi di una sola classe ed è massima quando contiene un numero uguale di esempi delle due classi.

Per un problema con due classi:
$$H(D)=-p_+\text{log}_2p_+-p_-\text{log}_2p_-$$
dove $p_+$ e $p_-$ sono le proporzioni di esempi positivi e negativi. Poiché $p_-=1-p_+$, la formula può essere scritta anche come:
$$H(D)=-p_+\text{log}_2p_+-(1-p_+)\text{log}_2(1-p_+)$$
Per convenzione, $0*\text{log}_2 0 = 0$.

#### **Valori principali**

| Situazione                | Proporzioni       | Entropia |
| ------------------------- | ----------------- | -------- |
| Nodo puro positivo        | $p_+=1, p_-=0$    | 0        |
| Nodo puro negativo        | $p_+=0,p_-=1$     | 0        |
| Nodo perfettamente impuro | $p_+=0,5,p_-=0,5$ | 1        |
Quindi, per due classi, l'entropia è compresa tra 0 e 1. Con più di due classi può superare 1.

#### **Esempio**
Con 9 esempi positivi e 5 negativi:
$$H(9+,5-)=-\frac{9}{14}\text{log}_2\frac{9}{14}-\frac{5}{14}\text{log}_2\frac{5}{14}=0,94$$
L'entropia è alta perché le due classi sono abbastanza bilanciate: c'è quindi incertezza sulla classe di un esempio estratto a caso.

#### **Entropia con più classi** 
Se il target può assumere $k$ valori $c_1,...,c_k$, la formula generale è:
$$H(D) = -\sum_{j=1}^{k} P(c_j) \log_2 P(c_j)$$
dove $P(c_j)$ è la proporzione di esempi della classe $c_j$. Il massimo si ottiene quando le classi sono uniformemente distribuite:
$$H_{\text{max}}=\text{log}_2k$$
Ad esempio, con tre classi equidistribuite, l'entropia massima è:
$$\text{log}_23 ≈ 1,585$$

#### **Entropia e costruzione degli alberi**
Negli alberi decisionali, l'entropia viene usata per scegliere il miglior attributo su cui dividere i dati. L'obiettivo è trovare lo split che riduce di più l'incertezza sulla classe.

Dopo aver diviso il dataset $D$ mediante un attributo $X$, si ottengono $n$ sottoinsiemi $D_1,...,D_n$. L'entropia media dopo lo split è:
$$
H_X(D) = \sum_{i=1}^{n} \frac{|D_i|}{|D|} H(D_i).
$$
Il peso $\frac{|D_i|}{|D|}$ tiene conto di quanti esempi finiscono in ciascun ramo.

#### **Information gain**
L'**Information gain** misura la riduzione attesa dell'entropia ottenuta dividendo i dati secondo un attributo $X$:
$$
\text{GAIN}(D,X) = H(D)-H_X(D)
$$
In altre parole, indica quanto conoscere il valore di $X$ riduce l'incertezza sulla classe. Un valore alto significa che lo split è utile per separare le classi.

L'algoritmo sceglie l'attributo con il massimo information gain per dividere il nodo corrente. Questo criterio è usato da **ID3** e **C4.5**, due algoritmi per la costruzione di alberi decisionali.

#### **Algoritmi applicati con entropy**
**ID3**
ID3 (*Iterative Dichotomiser 3*) è l'algoritmo base che utilizza l'information gain per scegliere gli attributi. A ogni nodo:
1. Calcola l'entropia del dataset corrente
2. Valuta ogni possibile attributo di split
3. Calcola l'information gain di ciascuno
4. Sceglie l'attributo con information gain massimo
5. Ripete il procedimento sui sottoinsiemi generati

**C4.5**
C4.5 è un'evoluzione di ID3. Utilizza il **gain ratio**, che normalizza l'information gain rispetto alla *split information*, cioè l'entropia della distribuzione degli esempi nei rami:
$$\text{GainRatio}(D,X)=\frac{\text{Gain}(D,X)}{\text{SplitInfo}(D,X)}$$
Questa correzione riduce la tendenza dell'information gain a favorire attributi con molti valori distinti.

**Quando si ferma l'albero?**
La costruzione si ferma quando:
- tutti gli attributi sono già stati usati lungo il percorso corrente
- oppure tutti gli esempi associati alla foglia hanno lo stesso valore del target, cioè l'entropia è 0

#### Risposta sintetica
L'entropia è una *misura di impurità* di un attributo (nodo negli alberi decisionali), indica quanto i valori in un nodo siano distribuiti in maniera uniforme.
Un *alto valore* di entropia suggerisce un alto disordine o impurità, indica che i *valori appartengono a più classi*. 
Un *basso valore* di entropia suggerisce una bassa impurità, i *valori appartengono per lo più ad una classe*.
Il valore di entropia è compreso nell'intervallo 0 e 1 ma nel caso multiclasse può anche essere maggiore di 1.
L'entropia negli alberi decisionali viene utilizzata assieme all'*information gain*, che *misura la riduzione dell'imputità* per un determinato test su un nodo.
L'obiettivo è quello di *massimizzare il guadagno* e di porre i nodi con l'information gain maggiori in cima all'albero.
Esistono varie misure di impurità le principali sono *Entropia* e *Gini Index*.






