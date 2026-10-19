## Dare le definizioni di ipotesi, funzione di loss, apprendimento, modello, inferenza.
- una ipotesi è una funzione che descrive il modello in apprendimento supervisionato, mappa la variabile target nel dominio delle features.
- funzione di loss, è la funzione che descrive la distanza tra i valori predetti e i valori reali.
- apprendimento, è la fase in cui il modello impara analizzando i dati e i pattern, 
	- può essere supervisionato in caso le istanze abbiano l'etichetta corrispondente
	- non supervisionato, non abbiamo le etichette
	- semi-supervisionato, in caso solo alcune istanze hanno un etichetta
	- rinforzo, etichette selezionate ad hoc
- modello la rappresentazione matematica del problema che si sta analizzando, ci sono modelli geometrici, logici e probabilistici.
- inferenza è la fase in cui il modello effettua delle predizioni su nuovi dati basandosi sull'apprendimento che gli è stato fatto.

## Quali formule descrivono i modelli a regressione lineare, logistica e polinomiale?
- il regressore lineare ha una formula del tipo $y=w+wx$, che rappresenta di fatto una retta sul piano
- logistica utilizza una funzione sigmoide $\sigma(x)=1/(1+e^{-x})$ per classificazione binaria, distinguo valori tra 0.5 e 1 e valori tra 0 e 0.5
- polinomiale rappresenta una curva $y=w_1+w_2x+w_3x^2$, più iperparametri ho e più il modello fitterà i dati di training

## Dare la definizione di ‘concept learning’ (apprendimento di concetti) e fare un esempio in un dominio di propria invenzione.
l'apprendimento di concetti costituisce apprendere automaticamente la definizione generale di un concetto, tramite un gruppo di esempi positivi e negativi di training appartenenti o non al concetto, e poi di utilizzarla in futuro per classificare nuovi dati. Un esempio di questo è la tabella enjoy sport, dove ogni riga rappresenta un ipotesi h composta da vincoli, ognuno dei quali con diversi possibili valori.

## Dare la definizione di ‘varianza’.
La varianza è la stima di quanto la funzione target cambia utilizzando dati di training diversi.
$var(Y_p)=E(Y_p-E(Y_p)^2)$ . 
idealmente non dovrebbe cambiare molto tra un modello e l'altro. e si cerca di farla tendere a 0 insieme al bias, spesso però bias e varianza sono in contrasto quindi si cerca un compromesso tra i due.
Alta varianza rappresenta un modello in overfitting.

## Dare la definizione di 'bias'
il bias è la differenza tra il valore target predetto con quello reale. $E(Y-Y_p)$
Più alto è il bias più i nuovi dati saranno sparsi, alto bias significa che il modello è in under-fitting.

## Descrivere l’algoritmo di ‘tree induction’.
L'algoritmo di tree induction è l'algoritmo di costruzione di un albero decisionale.
è composto da tre funzioni principali
- Homogeneus(D), verifica se tutte le istanze di D sono omogenee (possono essere etichettate con una singola classe)
- Label(D), assegna l'etichetta più appropriata a D
- BestSplit(D,f), Determina il miglior criterio per suddividere D utilizzando le caratteristiche f.
L'algoritmo chiama ricorsivamente la funzione GrowTree(D,f) per corstuire l'albero.

- condizione iniziale: 
	- se D è omogeneo gli assegno l'etichetta appropriata
	- un nodo diventa una foglia dell'albero
- ricerca la divisione migliore:
	- chiamo bestsplit(D,f) che divide i dati D in base alle caratteristiche f
- i dati vengono suddivisi in sottoinsiemi Di:
	- se il sottoinsieme non è vuoto chiamo ricorsivamente growtree
	- altrimenti è una foglia e gli assegno l'etichetta 

## Cos’è e a che cosa serve l’AUC ROC?
L'auc roc è l'area sotto la curva roc. il grafico roc rappresenta il TPRate rapportato al TNrate.
Un classificatore discreto genererà un solo punto sul grafico.
Tale grafico è tagliato dalla linea che rappresenta un random guesser, un classificatore al di sotto di tale linea performa in modo peggiore di un random guesser.
I punti devono stare nell'angolo in alto a sinistra del grafico.
La curva roc si costruisce disegnando tutti i punti sul grafico roc.
Valori area sotto la curva
- area = 1, il classificatore ha performance perfette
- 0.5 < area < 1, buone performance
- area < 0.5 performance pessime
- area = 0, classifica in modo perfetto ma con etichette invertite

## Dare una rappresentazione geometrica in R2 del concetto di separabilità lineare dei dati. Specificare e descrivere la formula del separatore.

R^2 è una misura statistica che indica quanto un modello di regressione si adatta ai punti dati. descrive la variabilità tra i valori predetti e quelli effettivi.
è un valore compreso tra 0 e 1 (1 si adatta perfettamente).
si calcola (residuo della somma dei quadrati/varianza)

## Come funziona l'algoritmo di bagging
Il bagging è una delle due tecniche principali di ensamble models.
Consiste nel costruire un modello partendo da modelli più semplici. Creo modelli semplici partendo da campioni di dati boostrap, i dati boostrap sono campioni di dati estratti con reinserimento dal dataset originale. Per ogni modello lascio fuori circa 1/3 di dati outofbag che verranno utilizzati successivamente per valutarne le performance.
Successivamente addestro tali modelli e le previsioni finali sono ottenute mediando le previsioni di tutti i modelli attraverso un voto o a maggioranza.
Un esempio è il random forest.
Il bagging è una tecnica di riduzione della varianza, infatti se aumento il numero di alberi decisionali non andrò a peggiorare le performance di generalizzazione della random forest.

## Descrivere l’algoritmo di apprendimento di una Random Forest.
La random forest è un algoritmo di bagging.
Creo un set di alberi decisionali partendo da diversi campioni boostrap (i campioni boostrap sono set di dati estratti con reinserimento dal dataset originale, solitamente per ogni campione boostrap lascio fuori 1/3 di dati chiamati outofbag che andranno poi a valuare le performance).
Ogni albero decisionale viene fatto crescere senza potatura.
L'algoritmo darà poi in output un ensemble le cui prediction sono la combinazione per voto o per media di tutti gli alberi generati.
Le random forest non fanno overfitting all'aumentare del numero di alberi decisionali, infatti sono una tecnica per ridurla.

## Descrivere il boosting
Il boosting è un algoritmo di model ensemble, è una tecnica di riduzione del bias. Al contrario del bagging che genera parallelamente diversi modelli, nel boosting i modelli sono generati in sequenza partendo da un modello molto semplice che in ogni passaggio avrà performance sempre migliori. 
Si parte da un ensemble vuoto e con ogni round si incorpora un nuovo modello generato sull'ensemble precedente che ne migliora le prestazioni.
I modelli hanno pesi diversi in base alle loro performance. 
Il boosting solitamente genera dei classificatori più performanti del bagging ma tuttavia non è così consistente.

## Cosa si intende per ‘curse of dimensionality’ relativamente all’algoritmo k-NN? Quali soluzioni vengono adottate per tale problema?
K-nn è un classificatore supervisionato non parametrico che utilizza la distanza per classificare o prevedere sul raggruppamento di un singolo punto dati.
Apprendimento lazy perché ritarda l'elaborazione fino alla classificazione di una nuova istanza.
Si parla di curse of dimensionality in quanto knn considera tutti gli attributi dagli esempi, al contrario degli alberi decisionali e questo può portare a considerare vicini degli esempi per meriti di features non rilevanti. La soluzione è pesare in modo diverso ogni attributo durante il calcolo della distanza, accorciando gli assi degli attributi meno rilevanti e allungando quelli dei più rilevanti. 
Un altro metodo è impostare a 0 il peso degli attributi non rilevanti attraverso la cross-validation.

## Qual è lo scopo di K-means? Qual è la formula della funzione obiettivo? Come si scelgono i centri iniziali?
K-means è un algoritmo di clustering predittivo esclusivo. Utilizzo k centroidi per dividere i dati in k cluster.
L'algoritmo inizia selezionando dei centroidi iniziali per :
- generandoli casualmente
- primi k istanze
- seleziono k istanze in modo casuale o a intervalli regolari
Successivamente assegno i punti ai cluster più vicini (in base alla distanza euclidea tipicamente).
Ricalcolo i nuovi centroidi dei cluster, facendo la media dei punti assegnati
E itero finché non arrivo ad una convergenza oppure dopo un tot di iterazioni.
Per il test utilizzo la SSE
K-means è un problema NP-completo e le prestazioni dipendono molto dalla selezione dei centroidi iniziali.

## Che cosa si intende per distance-based clustering?
Il clustering basato sulla distanza è una tecnica per suddividere i dati in cluster per la loro vicinanza o similarità. Questo assume che dati vicini abbiano caratteristiche simili tra loro.
Scatter: dispersione dei dati
Within cluster scatter: dispersione dei dati all'interno del cluster
Problemi:
- numero adeguato di cluster, non devo scegliere un numero troppo alto altrimenti cado nell'overfitting
- trovare una soluzione ottima anche per problemi grandi
## Dare la definizione di regola associativa e fornire un esempio reale. Descrivere il problema di scoperta di regole associative.
Una regola associativa descrive la correlazione di eventi attributo valore e possono essere viste come regole probabilistiche.
Due eventi correlati possono essere quando vengono visti frequentemente assieme.
Implicazione X->Y dove X e Y sono insiemi disgiunti.
Un esempio può essere in un supermercato i clienti che acquistano latte è molto probabile che acquistino anche uova Latte->Uova.
Il problema della scoperta di regole associative consiste in: 
- trovare tutti gli item set con supporto > di min sup utilizzo APRIORI
- generare tutte le regole associative con confidenza >= di min conf a partire dagli item set frequenti.

## Dare la definizione di KDD esistente in letteratura, spiegando il significato di tutti i termini in essa utilizzati. Descrivere quindi gli step che compongono il processo di KDD.
Il KDD è il processo non banale di identificazione di pattern nuovi, validi, utili e comprensibili tra i dati.
Dati F sono un insieme di record del database
Pattern E è un espressione che descrive fatti in un sottoinsieme FE di F

Il processo consiste in:
- comprensione del dominio applicativo
- consolidamento dei dati
- selezione e pre processamento dei dati 
- selezione del task di data mining
- applicazione dell'algoritmo
- interpretazione e validazione dei pattern, con possibilità di ripetere i passaggi precedenti
- consolidamento della conoscenza scoperta

## Cos'è l'apprendimento automatico e quali sono i diversi tipi di apprendimento?
L'apprendimento automatico è un campo dell'intelligenza artificiale in cui si creano algoritmi in grado di imparare a prevedere, classificare, gestire nuovi dati in base all'allenamento.
I tipi di apprendimento possono essere:
- supervisionato quando i dati di allenamento sono etichettati
- non supervisionato quando non ho etichette
- semi-supervisionato quando solo alcuni hanno etichette 
- rinforzo dove ho delle etichette ad hoc
i dati sono composti da features e etichette. Quelli dati in input si chiamano esempi.

## Cos'è la cross-validation e perché è importante?
La cross validation è una tecnica utilizzata quando il dataset non è abbastanza grande per dividere i dati nel solito modo training 70% e test 30% oppure training 70% validation 20% e test 10%.
La cross validation divide il dataset in fold, e si ripete l'apprendimento utilizzando ogni volta una fold di test diversa. Infine si mediano le prestazioni dell'algoritmo di apprendimento.
Quindi non genero k algoritmi diversi ma controllo k volte lee performance di un singolo algoritmo.
Ad esempio la k-fold divide il dataset in k fold (k tipicamente 10 o 4 o 5), oppure la leave one out divide il dataset in n (n numero istanze del dataset) e ripete il procedimento n volte.

## Descrivi l'algoritmo Find-S nell'apprendimento dei concetti e come trova un'ipotesi massimamente specifica.
l'apprendimento di concetti è l'acquisire la definizione generale di una categoria (concetto) utilizzando un campione di esempi positivi o negativi, appartenenti o non al concetto. Ad esempio la tabella enjoy sport.
Find-s trova l'ipotesi massivamente specifica che copra tutti gli esempi positivi del concetto target.
- inizia partendo dall'ipotesi massivamente specifica (0,0,0,0) in H
- per ciascun esempio positivo x
	- per ciascun vincolo positivo Vi in un attributo ai
		- se il vincolo Vi è soddisfatto da x non fare nulla
		- altrimenti sostituisci Vi in h con il vincolo più generale che è soddisfatto da x
- restituisci h
Find s trova sempre una soluzione. Non si computano gli esempi negativi in quanto se non ci sono errori negli esempi e se il concetto target c è in H non c'è bisogno.
Ha delle limitazioni
- Possono esserci altre ipotesi massivamente specifiche in H, non sappiamo quali o se dobbiamo preferirne una
- Non sappiamo se i dati sono inconsistenti

## Cosa sono gli alberi decisionali e come funzionano?
Gli alberi decisionali sono un modello non lineare utilizzato spesso in machine learning, sono facili da implementare e danno una rappresentazione facilmente comprensibile.
è un linguaggio composto da coppie attributo valore dette literals.
Comprende rami, nodi e foglie.
- ogni nodo è etichettato con una features.
- ogni ramo rappresenta un literal
- le foglie rappresentano un espressione logica, la congiunzione di ogni literals incontrato sul cammino partendo dal nodo radice.
L'albero decisionale tende all'overfitting in quando è una tecnica che non impara regole generali, ma dettagli specifici
soluzioni per evitarlo:
- bias induttivo:
	- implicito, l'algoritmo cerca le soluzioni nel modo più semplice possibile senza dover rappresentare tutti i dettagli specifici.
	- esplicito, si aggiunge una penalizzazione per ipotesi troppo complesse
Il processo di costruzione di un albero comprende tre fuznioni principali
- Homogeneous(D): indica se il set di dati D è omogeneo ovvero rappresentabile con una sola etichetta
- Label(D), restituisce la migliore etichetta da assegnare a D
- BestSplit(D,f): indica il miglior modo per dividere D utilizzando i parametri f (entropia, gini, ecc)

## Cos'è l'entropia nell'apprendimento automatico e come viene utilizzata negli alberi decisionali?
L'entropia misura l'incertezza associata ad una variabile casuale discreta. 
L'impurità rappresenta la che un set appartiene a pi
Oscilla da 0 (set massimamente puro) a 1 (set massimamente impuro) (con più classi può essere maggiore di 1).
Negli alberi decisionali viene utilizzata insieme all'information gain che misura la riduzione di impurità per un determinato test su un nodo.
Il set con il miglior information gain viene utilizzato per lo split del nodo.

## Qual è il rapporto di guadagno (Gain Ratio) e perché è preferibile al guadagno di informazione (Information Gain) nella selezione degli attributi per gli alberi decisionali?
Il rapporto di guadagno rappresenta una versione normalizzata dell'information gain, divide il gain con lo split information.
è una misura che penalizza gli attributi che generano suddivisioni in tanti piccoli gruppi, questo perché generalmente questo tipo di attributi sono ritenuti meno significativi anche se hanno un information gain elevato, e possono portare ad overfitting.

## Cosa sono gli ensemble di modelli e come migliorano le prestazioni predittive?
i model ensemble generano modelli complessi partendo da modelli semplici. 
Le tecniche popolari di ensemble sono:
- bagging, dallo stesso dataset creo parallelamente tanti modelli semplici su boostrap samples. i  boostrap samples sono campioni estratti con reinserimento dal dataset originale, solitamente 1/3 viene escluso (outofbag) utilizzabile poi per validazione. mediando poi le questi modelli se ne crea uno più complesso e prestante. Un esempio sono le random forest. Utilizzato per modelli con problemi di varianza.
- Boosting, al contrario del bagging che genera parallelamente i modelli semplici nel boosting parto da un ensemble vuoto e in ogni round genero un modello basato sui precedenti che cerchi di migliorare le prestazioni generali dell'ensemble. Diversamente dal bagging in cui tutti i modelli hanno lo stesso peso, nel boosting i modelli con performance migliori hanno un peso  maggiore. Bisogna partire da un modello semplice altrimenti si tende all'overfitting. Utilizzato per migliorare il bias.

## Cosa sono le Support Vector Machine (SVM) e come funzionano?
Sono un modello di apprendimento supervisionato per classification, regressione e outlier detection. L'obbiettivo è trovare un iperpiano che possa massimizzare il margine tra due classi.
Il margine è la distanza dei punti di una classe dal margine, i punti che toccano tale margine sono detti vettori di supporto.
Si parla di separatori lineari quando i dati sono linearmente separabili, lavoro quindi per massimizzare il margine M=1/w (w è l'iperpiano). Posso avere una tolleranza agli errori quindi alcuni punti possono trovarsi dentro al margine o dalla parte sbagliata (misclassificati).
Se i dati non sono liearmente separabili bisogna lavorare in piani a più dimensioni, computalmente molto complesso quindi utilizzo il kernel trick.
una funzione kernel mappa i punti nei piani a più dimensioni, quindi non devo calcolarlo esplicitamente.
- kernel lineari
- polinomiale 
- gaussiano
- sigmoide

## descrivi il clustering Fuzzy C-means e spiega come funziona l'algoritmo.
il fuzzy c-means rappresenta un metodo di clustering overlapping dove un punto può appartenere a più clustering in base ad un valore di appartenenza da 0 a 1. 
- L' algoritmo inizialmente assegna valore di appartenenza casuale ai punti 
- si trovano i centri dei cluster analizzando la distanza tra i punti e il loro grado di appartenenza.
- si aggiornano i gradi di appartenenza dei punti per ogni cluster
- si ripetono questi passaggi finché non raggiungo una convergenza o un numero di iterazioni prestabilito
## Descrivi il clustering gerarchico e spiega come funziona l'algoritmo.
Il clustering gerarchico è una variante del k-means dove non bisogna specificare inizialmente il numero di cluster.
- approccio bottom-up: 
	- inizio generando un cluster per ogni punto nel dataset
	- successivamente unisco a coppie i due cluster più vicini (single linkage, complete linkage, average linkage)
	- ripeto finché non ottengo un unico cluster
- approccio top down
	- Inizio con tutti i punti all'interno di un singolo cluster
	- divido il cluster 
	- ripeto finché tutti i punti hanno un proprio cluster
Fornisce una rappresentazione intuitiva dei dati 
Computazionalmente può essere molto costoso

## Descrivi GMM (Gaussian Mixture Models) e spiega come funziona l'algoritmo.
Gmm è un approccio di clustering probabilistico, i dati vengono modellati come distribzioni gaussiane.
- Vengono generate casualmente le gaussiane e si indicano il numero di cluster k
- Passaggio E, per ogni punto dati si calcola l'appartenenza o no a ciascun cluster utilizzando la funzione della gaussiana
- passaggio M, si aggiornano i parametri delle gaussiane, con i risultati calcolati al passio precedente
- ripeto finché i parametri non convergono

