## Quali sono i 3 "ingredienti" fondamentali del Machine learning? Fornire una descrizione per ciascuno di essi.
- task, ovvero Il compito da svolgere e può essere predittivo (predirre una variabile target dalle features) oppure descrittivo (sfruttare la struttura dati sottostante)
	- apprendimento supervisionato
	- non supervisionato
	- semi-supervisionato
	- rinforzo
- models, sono i modelli del machine learning
	- geometrici
	- probabilistici
	- logici
- features, sono un tipo di misurazione che può essere facilmente eseguita su qualsiasi esempio. I valori delle features sono il dominio delle features. Possiamo cambiarle a nostro piacimento. Le features possono interagire tra loro, se sono correlate o non correlate.

## Dare le definizioni di ipotesi, funzione di loss, apprendimento, modello, inferenza.
- L’ipotesi è una funzione che descrive al meglio il target in ML supervisionato, mappa le features in una etichetta.
- Funzione di loss è la funzione che misura la differenza tra una label predetta e la vera label.
- L’ apprendimento è un processo in cui il modello impara, analizzando relazioni e pattern nei dati, che gli consentono poi di generalizzare a nuovi dati. Può essere supervisionato quando conosciamo l’etichetta delle features, non supervisionato quando non abbiamo etichette o semi supervisionato quando abbiamo l’etichetta solo su alcuni vettori di features.
- Modello è una rappresentazione matematica del problema che si sta realizzando, ci sono modelli geometrici, probabilistici e logici.
- Inferenza è la fase in cui il modello effettua delle previsioni sui nuovi dati basandosi su ciò che hai imparato in fase di training.

## Quali formule descrivono i modelli a regressione lineare, logistica e polinomiale?
- formula per il regressore lineare : $y=w+wx$, la relazione dei dati nel piano viene rappresentata come una retta
- formula per il regressore logistico : $\sigma(x) = 1/(1+e^{-x})$, utilizza una funzione sigmoide per la predizione in cui ciascun valore è compreso nell'intervallo [0,1]. 
- formula per il regressore polinomiale $y = w + wx + wx^2$, e le potenze possono aumentare (si cerca di tenere un polinomio basso), la relazione dei dati viene rappresentata come una curva che varia al variare del polinomio.

## Dare la definizione di ‘concept learning’ (apprendimento di concetti) e fare un esempio in un dominio di propria invenzione.

Il concept learning costituisce nell'acquisire automaticamente la definizione generale di una categoria (concetto), dato un campione di esempi positivi o negativi di training, etichettati come appartenenti o non al concetto.
un esempio può essere la tabella enjoy sport, dove ogni riga rappresenta un ipotesi h composta da vincoli, ognuno dei quali con diversi possibili valori. Ogni ipotesi ha associata la label yes o no. 

## Dare la definizione di ‘varianza’. 
la varianza rappresenta quanto la funzione target cambia utilizzando dati di training diversi.
$var(Y_p)=E[(Y_p-E(Y_p))^2]$.
Idealmente non dovrebbe cambiare molto da un training dataset ad un altro, indicando che l'algoritmo è bravo ad identificare le mappature nascoste tra input e output.
idealmente un modello deve avere bassa varianza.
La varianza va a braccetto con il bias e si cerca di farli tendere entrambi a 0, tuttavia spesso queste due misure sono in conflitto tra loro e spesso bisogna cercare un compromesso.
## Dare la definizione di 'bias'
il bias rappresenta quanto i dati predetti sono diversi dai dati reali. Più il bias è alto più grande sarà la dispersione dei dati predetti su nuovi input. Di solito con alto bias il modello è in under-fitting. 

## Descrivere l’algoritmo di ‘tree induction’.
è la procedura ricorsiva per costruire alberi decisionali con tecnica dividi e impera.
Dataset D, featrues F
abbiamo 3 funzioni:
- Homogeneous(D):
	- verifica se tutte le istanze nel dataset D possono essere etichettate con una singola classe
	- è vero se tutti i dati appartengono alla stessa classe
- Label(D): 
	- restituisce l'etichetta più appropriata per un insieme di dati D.
	- Tipicamente, questa etichetta è la classe maggioritaria 
- BestSplit(D,F):
	- Determina il miglior criterio per suddividere D utilizzando le caratteristiche F.
	- Per esempio, utilizzare metriche come l'entropia, guadagno informativo o gini index.

funziona tramite questi passaggi:
1. condizione iniziale:
	- se Homogeneous(D) si assegna l'etichetta Label(D)
	- un nodo omogeneo diventa una foglia dell'albero
2. ricerca della divisione migliore:
	- La funzione BestSplit(D,F) identifica il miglior criterio di suddivisione dei dati D, in base a una caratteristica o insieme di caratteristiche F.
3. Divisione dei dati
	- i dati vengono suddivisi in sottoinsiemi Di, ciascuno corrispondente a un valore o condizione del criterio di divisione trovato
4. Costruzione ricorsiva
	- Per ogni sottoinsieme D:
		- se il sottoinsieme non è vuoto si chiama ricorsivamente GrowTree(Di, F)
		- se invece Di è vuoto, si assegna una foglia con la etichetta più appropriata per quel sottoinsieme.
5. risultato finale:
	- L'albero restituito con la radice etichettata dal miglior criterio di suddivisione e con i sotto-alberi costruiti ricorsivamente. 

## Cos’è e a che cosa serve l’AUC ROC?

L'auc roc è l'area sotto la curva ROC.
Il grafico ROC rappresenta il TP rate rispetto al FP rate per illustrare le prestazioni di un classificatore binario in termini di veri positivi e falsi positivi.
Un classificatore discreto produce solo un etichetta di classe, una coppia Fp rate e Tp rate corrispondente ad un singolo punto nello spazio ROC. Più i punti sono nell'angolo alto sinistra migliori sono le performance. La linea in centro è un random guessing.
La curva roc si costruisce disegnando tutti i punti sul grafico ROC.
L'area sotto la curva da l'indice di performance:
- AUC=1 il modello distingue perfettamente positivi e negativi
- 0.5<AUC<1 il modello ha una buona precisione
- AUC = 0.5 è il caso peggiore perché performa come un random guessing
- AUC = 0 il modello distingue perfettamente ma applica le etichette al contrario

## Dare una rappresentazione geometrica in R2 del concetto di separabilità lineare dei dati. Specificare e descrivere la formula del separatore.
R^2 è un misura statistica per valutare quanto bene un modello di regressione si adatta ai punti dati. Descrive la variabilità tra i valori previsti e quelli effettivi.
è un valore compreso tra 0 e 1 (può essere negativo in caso il modello sia peggiore del modello medio adattato)
=1 se il modello si adatta perfettamente ai dati
= 0 se non prevede alcuna variabilità nel modello e non apprende alcuna relazione tra le variabili dipendenti e indipendenti.
.... guardare pdf per la formula
## Come funziona l'algoritmo di bagging
il bagging prevede la creazione di diversi modelli a partire da campioni bootstrap dei dati di training(campioni estratti con reinserimento). Ogni modello viene addestrato su un diverso campione bootstrap e le previsioni finali sono ottenute mediando le previsioni di tutti i modelli attraverso un voto (regressione) o a maggioranza (classificazione)
Un esempio è il random forest.
Bootstrap samples li creo estraendo casualmente dal dataset con reinserimento dai dati di training.
Gli algoritmi di Bagging sono generalmente più performanti e più robusti dei modelli
semplici ma a discapito del costo e della complessità computazionale.
Le tecniche di Bagging come Random Forest sono dette variance-reduction quindi efficaci
quando si vuole ridurre la varianza di un modello.

## Descrivere l’algoritmo di apprendimento di una Random Forest.
random forest è un algoritmo di apprendimento basato su alberi decisionali che fa parte dei model ensemble, modelli che combinano assieme più modelli semplici per ottenerne complessivamente uno più performante.
In input l'algoritmo riceve un dataset D, T numero boostrap samples e dimensione d dei boostrap.
L'algoritmo poi ciclando da uno a T andrà a costruire il boostrap sample Dt, selezionare d features da estrarre e poi allenare il modello Mt su Dt. 
in output verrà dato l'ensamble di un modello ad albero per cui le prediction sono la combinazione per voto o media di tutti i modelli generati.
le random forest non fanno overfitting all'aumentare del numero di alberi, infatti viene utilizzato per ridurlo. 
## Descrivere il boosting
addestro i classificatori in sequenza, ogni classificatore deve essere debole in modo tale da essere facile da creare.
Come il bagging utilizzo un voto o la media per combinare l'output dei singoli modelli, combino modelli dello stesso tipo.
Nel boosting i modelli ricevono un peso diverso in base alle performance, più un modello performa più alto sarà il peso.
Ogni modello quindi è influenzato da quello costruiti in precedenza.
Il boosting inizia con un ensemble vuoto e incorpora nuovi membri in sequenza. In ogni fase, viene aggiunto il modello che massimizza le prestazioni predittive dell'ensemble nel suo complesso, senza alterare quelli già presenti. Il modello successivo dovrebbe concentrarsi sulle istanze di training su cui l'ensemble ha prestazioni scarse.
il boosting produce classificatori più accurati del bagging su nuovi dati. tuttavia non è così consistente.
il bagging è prevalentemente una tecnica di riduzione della varianza.

## Cosa si intende per ‘curse of dimensionality’ relativamente all’algoritmo k-NN? Quali soluzioni vengono adottate per tale problema?

Knn è un classificatore di apprendimento supervisionato non parametrico, che utilizza la prossimità per effettuare classificazioni o prevsioni sul raggruppamento di un signolo punto dati.
Apprendimento lazy perché ritarda l'elaborazione fino alla classificazione di una nuova istanza.
knn considera tutti gli attributi dagli esempi, al contrario degli alberi deccisionali. Questo è un problema perché molti esempi possono risultare più vicini per meriti di features che non impattano realmente sulla loro classificazione.
La soluzione è quella di pesare ogni attributo diversamente durante il calcolo della distanza, accorciando gli assi che corrispondono ad attributi meno rilevanti e allungando i più rilveanti. 
un approccio è quello di pesare 0 alcuni attributi, tramite cross validation, eliminandoli completamente dallo spazio delle istanze.
Knn è quindi soggetto all'overfitting.

## Qual è lo scopo di K-means? Qual è la formula della funzione obiettivo? Come si scelgono i centri iniziali?
K-means è una tecnica di clustering predittivo, apprende un modello di clustering dai dati di addestramento che può successivamente essere utilizzato per assegnare nuovi dati ai cluster. 
vengono divisi i dati in k cluster, dove k è un parametro specificato dall'utente.
funzione obbiettivo minimizzare la varianza intra cluster
funzionamento:
- vengono scelti k punti casuali dal dataset come centroidi iniziali, scelti per:
	- i primi k dati del dataset
	- selezioni k istanze a intervalli regolari
	- k esempi in modo casuale
	- genero k punti casuali
- assegno i punti ai cluster del centroide più vicino
- aggiorno i centroidi, per ogni cluster ricalcola il centroide come la media dei punti assegnati
- ripeto i passaggi 2 e 3 finché :
	- i centroidi non cambiano significativamente (convergenza)
	- raggiungo un numero massimo di iterazioni
- Test: utilizzo la somma delle differenze quadrate tra ogni osservazione x appartente a un cluster S e la media del cluster ui.

## Che cosa si intende per distance-based clustering?
Il clustering basato sulla distanza è un approccio dove i dati vengono raggruppati in base della prossimità o similarità calcolata con una misura di distanza.
Assume che dati più vicini l'uno all'altro abbiano caratteristiche simili

Scatter: gruppo di istanze con un centro ben definito con una relazione di distanza tra loro
Within cluster scatter: definisce la compattezza i ciascun cluster rispetto ai rispettivi elementi.

Come misure distanza posso prendere la distanza euclidea o minkowski. 
Ho due problemi:
- trovare un numero adeguato di cluster, ottimale rispetto al training set.
	- valori troppo elevati di k tendono all'overfitting
- trovare una soluzione globale per problemi grandi
	- approccio euristico: trovo una soluzione accettabile e non ottima
	- soft clustering: offro tolleranza agli errori

## Dare la definizione di regola associativa e fornire un esempio reale. Descrivere il problema di scoperta di regole associative.

Le regole associative descrivono correlazioni di eventi attributo valore e possono essere viste come regole probabilistiche.
Due eventi possono essere correlati quando vengono visti frequentemente assieme.
è una implicazione X->Y dove X e Y sono insiemi disgiunti.
Un esempio se un cliente acquista delle uova allora è probabile che acquisterà anche il latte 
Uova->Latte
Il problema di scoperta delle regole associative consiste in:
- trovare tutti gli item-set frequenti con supporto maggiore di min sup, risolto da APRIORI.
- Generare tutte le regole associative con confidenza >= min-conf a partire dagli item-set frequenti

## Dare la definizione di KDD esistente in letteratura, spiegando il significato di tutti i termini in essa utilizzati. Descrivere quindi gli step che compongono il processo di KDD.

il knowledge discovery databases è il processo non banale di identificazione di pattern validi, nuovi, potenzialmente utili e comprensibili nei dati.
- dati F sono un insieme di record in un database
- pattern è un espressione E che descrive fatti in un sottoinsieme FE di F.

Processo KDD composto da diversi passaggi e non deve essere banale, coinvolgere una ricerca:
- Comprensione del dominio applicativo
- consolidamento dei dati
- selezione e pre-processamento
- scelta del task di data mining 
- data mining, applicazione dell'algoritmo 
- interpretazione e validazione dei pattern, con possibile ritorno sui passi precedenti
- Consolidamento della conoscenza scoperta


# FAQ

## Cos'è l'apprendimento automatico e quali sono i diversi tipi di apprendimento?

L'apprendimento automatico (machine learning) è un campo dell'intelligenza artificiale, in particolare è lo studio di nuovi algoritmi e sistemi che migliorano la loro conoscenza o le prestazioni con l'esperienza.
Goals:
- estrazione della conoscenza
- miglioramenti delle performance di una macchina

i task possono essere predittivi (predirre un fenomeno a partire da delle features), oppure descrittivi (estrapolo strutture nascoste nei dati)

I tipi di apprendimento possono essere :
- supervisionato (data points hanno una label assegnata)
- non supervisionato (i dati non hanno un etichetta assegnata)
- semi supervisionato (solo alcuni dati hanno etichette assegnate)
- rinforzo (i dati hanno label implicitamente previste per bontà)

## Cos'è la cross-validation e perché è importante?
La cross validation è un metodo di divisione del dataset per aumentare le performance di validation in caso di dataset troppo piccoli (il test set è troppo piccolo).
Ripeto il training e testing più volte, ognuna su differenti subsets scelti casualmente o divisi dal  dataset iniziale.
K fold cross validation, divido il dataset in k pieghe, ad esempio 10
utilizzo 9 fold per il training e 1 per il test. Ripeto 10 volte le due fasi utilizzando ogni volta un fold diverso per il test.
alla fine computo le performance medie.

## Descrivi l'algoritmo Find-S nell'apprendimento dei concetti e come trova un'ipotesi massimamente specifica.
L'apprendimento di concetti è un sottoinsieme dell'apprendimento induttivo che si occupa di associare un concetto o una definizione a ciascun esempio a partire dalle relazioni presenti nei dati, tramite la scoperta di una funzione target.
Find s riduce lo spazio delle ipotesi trovando un ipotesi massimamente specifica che rappresenti il concetto target.
Find s comincia inizializzando il confine S come massimamente specifico (vuoto), e per ogni esempio generalizza il confine finché non trova un ipotesi massimamente specifica coerente con i dati di training. 
L'algoritmo nel suo funzionamento considera solo esempi positivi, e assume che non vi siano errori nei dati, altrimenti non avremmo correttezza nei risultati ottenuti.

## Cosa sono gli alberi decisionali e come funzionano?
gli alberi decisionali sono algoritmi di machine learning supervisionato applicabili sia per task di classificazione e regressione, fanno parte dei modelli logici.
Ogni albero decisionale è composto dalle seguenti caratteristiche:
- nodo radice: nodo che genera l'albero
- nodi: rappresentano gli attributi del dataset sui quali applicare i test
- rami: rappresentano la suddivisione dei nodi data dal test
- foglie: sono dei nodi senza figli, rappresentano le classi che il modello predice.
Ciascun albero decisionale viene generato a partire da una serie di test effettuati sugli attributi che ne separano le varie classi in split, l'obbiettivo è quello di cercare una separazione che massimizzi il guadagno d'informazione e riduca quindi l'impurità del nodo (entropia o indice gini).
I nodi con information gain più alto vengono posti in cima.
Gli alberi decisionali sono molto efficaci e versatili potendo gestire grandi quantità di dati, inoltre sono facilmente interpretabili.
è importante però saper gestire la crescita dell'albero in quanto alberi troppo profondi possono tendere all'overfitting.

## Cos'è l'entropia nell'apprendimento automatico e come viene utilizzata negli alberi decisionali?
Nella teoria dell'informazione l'entropia è la misura dell'incertezza associata ad una variabile casuale discreta.
Un alto valore di entropia suggerisce alta impurità, indica che i valori appartengono a più classi.
un basso valore di entropia suggerisce invece una bassa impurità, i valori appartengono per lo più ad una classe.
Negli alberi decisionali viene utilizzata assieme all'information gain, che misura la riduzione dell'impurità per un determinato test su un nodo.
L'obbiettivo è massimizzare il guadagno e porre i nodi con information gain maggiore in cima all'albero.
Un set massimamente puro non è utile ai fini dell'apprentimento perché contiene solo esempi appartenenti ad una sola classe.

## Qual è il rapporto di guadagno (Gain Ratio) e perché è preferibile al guadagno di informazione (Information Gain) nella selezione degli attributi per gli alberi decisionali?

il rapporto di guadagno rappresenta una variante normalizzata dell'information gain, ricavata dal rapporto tra information gain e split information.
è una misura che penalizza gli attributi che generano suddivisioni in tanti piccoli gruppi, questo perché generalmente questo tipo di attributi sono ritenuti meno significativi anche se hanno un information gain elevato, e possono portare ad overfitting.

## Cosa sono gli ensemble di modelli e come migliorano le prestazioni predittive?
gli ensemble model sono tecniche di creazione di modelli che utilizzano una combinazione di modelli semplici per ottenerne uno molto performante.
Vengono creati diversi modelli predittivi a partire da versioni modificate dei dati di training. 
Le previsioni dei vari modelli vengono combinate tra loro spesso attraverso un voto o una media.
La media di più misurazioni può portare a una stima più stabile e affidabile, riducendo l'influenza delle fluttuazioni casuali.
Metodi ben noti:
- bagging, prevede la creazione di diversi modelli a partire da campioni di bootstrap dei dati di training (campioni estratti con reinserimento). ogni modello viene addestrato su un diverso campione di bootstrap e le previsioni finali sono ottenute facendo la media di tutte le previsioni dei singoli modelli o attraverso un voto di maggioranza
- boosting, invece costruisce modelli in sequenza, dove ogni nuovo modello cerca di correggere gli errori commessi da quello precedente. i dati di training vengono riponderati in modo da dare più peso alle istanze che sono state classificate erroneamente dai modelli precedenti.

## Cosa sono le Support Vector Machine (SVM) e come funzionano?
sono una famiglia di metodi di apprendimento automatico supervisionato usati per classificazione, regressione e outlier detection.
L'obbiettivo è trovare un iperpiano che massimizza il margine tra due classi, questo margine è la distanza tra l'iperpiano e i punti più vicini di ciascuna classe (vettori di supporto). L'idea è migliorare la generalizzazione.
Ci sono separatori lineari per dati linearmente separabili, e non lineari dove un iperpiano non è sufficiente per trovare un classificatore.
Nei non lineari si utilizza il kernel trick, che permette di lavorare in spazi di dimensione superiore senza dover esplicitamente trasformare i dati. 
anziché calcolare la trasformazione del piano e poi il prodotto scalare usiamo direttamente la funzione kernel.
Tipi di kernel
- lineare
- polinomiale
- gaussiano
- sigmoide
un kernel più potente può separare meglio di dati ma rischia di overfittare.

## descrivi il clustering Fuzzy C-means e spiega come funziona l'algoritmo.
è una tecnica di overlapping clustering che permette a ciascun punti dati di appartenere a più cluster con un grado di appartenenza (tra 0  e 1, la somma di tutti i gradi di un punto è 1).
- Inizialmente vengono assegnati casualmente a ciascun punto l'appartenenza ad ogni cluster
- vengono calcolati i centri dei cluster basandosi sui punti dati e sui loro livelli di appartenenza, più un punto appartiene ad un cluster, più influenza avrà sul calcolo del centro di quel cluster
- per ogni punto viene poi ricalcolato il grado di appartenenza a ogni cluster in base a quanto è vicino al centro del cluster
- ripeto finché i valori non cambiano più di tanto (convergenza)

## Descrivi il clustering gerarchico e spiega come funziona l'algoritmo.
è un approccio alternativo al k-means per identificare gruppi nel dataset, che non richiede di pre specificare il numero di cluster da generare.
Crea una gerarchia di cluster organizzati ad albero, consente di esplorare a diversi livelli di granularità, partendo da un unico cluster che include tutti i dati fino a raggiungere gruppi sempre più piccoli (o viceversa).
due approcci:
- agglomerative clustering (bottom-up)
	- parto con ogni punto come un singolo cluster
	- gradualmente, cluster più simili vengono uniti finché  non rimane un unico cluster contenente tutti i dati
- divisive clustering (top down)
	- parto con un unico cluster che contiene tutti i dati
	- gradualmente i cluster vengono divisi in gruppi più piccoli fino a quando ogni punto diventa un cluster separato
il calcolo della similarità avviene misurando la distanza intra cluster:
- single linkage: distanza minima tra due punti di cluster diversi
- complete linkage: distanza massima tra due punti di cluster diversi
- average linkage: media della distanza tra tutti i punti di cluster diversi
- centroid linkage: distanza tra i centroidi dei cluster

## Descrivi GMM (Gaussian Mixture Models) e spiega come funziona l'algoritmo.
Fa parte dei modelli probabilistici, dove ogni cluster è rappresentato da una distribuzione probabilistica (distribuzione gaussiana).
Il GMM assume che i dati siano stati generati da una combinazione di più distribuzioni gaussiane.
- si definisce il numero di cluster k e si inizializzano casualmente i parametri delle gaussiane
- Passaggio E, per ogni punto di dati si calcola l'appartenenza a ciascun cluster, utilizzando la funzione di densità di distribuzione della gaussiana.
- Passaggio M, si aggiornano i parametri delle gaussiane in base alle probabilità calcolate nel punto precedente
- il procedimento si ripete finché si raggiunge una convergenza o fino ad un numero massimo di iterazioni.
