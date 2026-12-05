
$\textcolor{green}{\textbf{Nota: Candidate Elimination e Find-S non sono trattati nell'anno 26-27}}$
### $\textcolor{red}{\textbf{PDF 1 – Introduction to Machine Learning}}$

#### 1) Quali sono i tre ingredienti fondamentali del Machine Learning?

I tre ingredienti principali del *Machine Learning* sono:
1) **Task**: problema che vogliamo risolvere mediante machine learning, ossia l'obiettivo dell'applicazione. Possono essere di due tipi:
	1) **Task Predittivi**: prevedono una variabile obiettivo, detta target, a partire dalle features (es. classificazione di un oggetto o previsione di un valore numerico)
	2) **Task Descrittivi**: individuano e descrivono la struttura presente nei dati (es. raggruppamento di oggetti simili)
2) **Models**: struttura di conoscenza estratta dai dati (es. nell'apprendimento supervisionato può essere una funzione che associa un vettore di features a un output previsto). L'algoritmo di apprendimento è la procedura che usa i dati per costruire o selezionare un modello. Il modello è il risultato di questo procedimento che viene poi applicato ai nuovi dati. Alcuni esempi di modelli sono:
	1) **Geometrici**: basati su distanze, trasformazioni o separazioni nello spazio (es. classificatori lineari)
	2) **Probabilistici**: rappresentano l'incertezza tramite distribuzioni di probabilità
	3) **Logici**: espressi tramite strutture interpretabili, come alberi e regole
3) **Features**: attributi o misure con cui rappresentiamo ciascun esempio da analizzare. Le features sono misure che possono essere fatte su qualsiasi istanza. Possono essere:
	1) **Numeriche reali**
	2) **Intere**
	3) **Booleane**
	4) **Categoriali**
	 Le features non sono necessariamente già disponibili nei dati grezzi, possono dover essere costruite o trasformate. 
	 Le feature possono interagire tra di loro, un esempio di interazione è la *correlazione*, che rappresenta il grado con cui le variabili cambiano insieme. Una correlazione positiva indica che, all'aumentare di una variabile, aumenta anche l'altra. Una correlazione negativa indica che, all'aumentare di una variabile, l'altra cala. La correlazione non implica causalità, due variabili posso variare insieme in un modo o nell'altro perché influenzate da una terza variabile non nota.

#### 2) Cos’è l’apprendimento automatico e quali sono i diversi tipi di apprendimento?

L'apprendimento automatico (machine learning) è una disciplina che deriva dall'intelligenza artificiale che si occupa di creare sistemi che *apprendono e migliorano le performance* a partire da un *insieme di dati* e che siano successivamente in grado di *effettuare previsioni* e analisi.

L'apprendimento automatico può essere suddiviso per varie caratteristiche, la divisione principale è legata ai paradigmi di learning:
- *apprendimento supervisionato*: caso in cui la variabile target è disponibile, i dati sono etichettati e i risultati del modello sono confrontati con i valori reali disponibili. $$(\textbf{x}_i,y_i)$$dove $\textbf{x}_i$ è il vettore delle features e $y_i$ è il target corrispondente. L'obiettivo di questo apprendimento è quello di prevedere il target di nuove istanze. Classificazione: il target è una classe, Regressione: prevedere un valore numerico.

- *apprendimento non supervisionato*: i dati non sono etichettati quindi la variabile target non si conosce a priori, tipicamente applicato per task di descrizione. Abbiamo solo il vettore delle feature disponibile: $$\textbf{x}_1,\textbf{x}_2,...,\textbf{x}_n$$senza i corrispondenti output corretti. Alcuni esempi sono: 
	- Clustering: individuare gruppi di elementi simili
	- Stima di densità: descrivere la distribuzione delle istanze nel loro dominio.
	- Riduzione della dimensionalità: rappresentare gli oggetti con un insieme più piccolo di features.
	- Rilevamento di anomalie: individuare istanze anomale

- *apprendimento semi-supervisionato*: alcuni dati sono etichettati e alcuni no, si possono usare quelli disponibili come base per il modello, si mischiano i due paradigmi di learning. Gli esempi disponibili sono quindi di due tipi:
$$(\textbf{x}_i,y_i) \hspace{1 cm} \text{e} \hspace{1 cm} \textbf{x}_j \hspace{0.25cm}\text{senza target noto}$$
	l'obiettivo è sfruttare anche i dati non etichettati per apprendere, limitando la necessità di etichettare manualmente molti esempi, operazione che può essere costosa.

- *reinforcement learning*: paradigma in cui un agente deve raggiungere un obiettivo e riceve dei premi ad ogni step corretto e delle penalità per ogni errore commesso, cercando di imparare dai feedback ricevuti. L'obiettivo è quello di apprendere una sequenza di azioni, detta *policy*, che massimizzi il premio ricevuto.

In poche parole l'apprendimento automatico è il processo di sviluppo di un modello che apprenda dai dati e sia in grado di generalizzare ciò che ha imparato anche a nuovi dati.
#### 3) Dare le definizioni di ipotesi, funzione di loss, apprendimento, modello e inferenza

 Un *ipotesi* è una *combinazione di valori degli attributi* che può potenzialmente rappresentare il concetto target.
- Una *funzione di loss* è una *misura degli errori che commette il modello*, è generalmente rappresentata come la differenza tra i valori di $y$ reali e i valori di $y$ predetti.
- L'*apprendimento* è un processo in cui il *modello "impara"*, analizzando relazioni e pattern contenute nei dati, che gli consentono di generalizzare a nuovi dati.
- Il *modello* è una *rappresentazione matematica del problema* che si sta analizzando, si dice modello un algoritmo che è stato sottoposto ad una fase di training.
- *Inferenza* è la fase in cui il *modello effettua delle previsioni* sui nuovi dati basandosi su ciò che ha imparato in fase di training.

#### 4) Cosa sono le matrici predictive-descrittive e supervised-unsupervised

| Tipo di apprendimento  | Scopo predittivo                                                                                                    | Scopo descrittivo                                                                                                                                                                             |
| :--------------------- | :------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Supervisionato**     | Classificazione e regressione: si utilizzano esempi con target noto per imparare a prevederlo su nuove istanze.     | Subgroup discovery: si utilizzano dati etichettati per individuare sottogruppi che si comportano in modo diverso rispetto al target, senza avere come obiettivo principale la sua previsione. |
| **Non supervisionato** | Predictive clustering: si individuano cluster con l’intenzione di utilizzarli per assegnare etichette a nuovi dati. | Clustering, scoperta di regole associative e decomposizione di matrici: si cerca una struttura nei dati senza disporre di target noti per gli esempi.                                         |
La matrice incrocia due criteri **distinti**:
- **Supervised / unsupervised:** 
  - Nell'apprendimento supervisionato sono disponibili esempi con input e output corretto: $(\textbf{x}_i,y_i)$. 
  - Nell'apprendimento non supervisionato sono disponibili soltanto gli input $\textbf{x}_i$, senza i corrispondenti output corretti.
  Questo asse riguarda quindi le informazioni fornite durante l'apprendimento.
- **Predictive / descriptive:**
  - Un task predittivo mira a prevedere una variabile target a partire dalle features.
  - Un task descrittivo mira a individuare e comprendere la struttura sottostante ai dati.
  Questo asse riguarda quindi ciò che vogliamo ottenere dal modello.

Le altre due combinazioni possibili sono:
- **Supervisionato e descrittivo: subgroup discovery**
  E' possibile utilizzare dati con target noto non per prevedere principalmente quel target, ma per identificare sottogruppi di dati che presentano un comportamento particolare rispetto ad esso. E' quindi supervisionato per i dati utilizzati, ma descrittivo per lo scopo.
- **Non supervisionato e predittivo: predictive clustering**
  Si raggruppano i dati senza etichette notte, ma con l'intenzione di utilizzare i cluster per assegnare etichette a nuove istanze. E' quindi non supervisionato nella fase di apprendimento, ma predittivo nell'utilizzo del modello.
#### 5) Quali sono gli usi pratici dell’apprendimento supervisionato e non supervisionato

L'apprendimento supervisionato si usa quando si dispone di esempi con input e target corretto ($\textbf{x}_i, y_i$), e si vuole prevedere il target di nuove istanze. Le slide indicano come casi tipici la classificazione, quando il target è una classe, e la regressione, quando il target è un valore numerico.

Alcuni esempi possono essere:
- Filtro antispam: classificare un'email come spam oppure non spam
- Medicina e nuovi farmaci: prevedere, a partire dalle caratteristiche di un paziente, se reagirà bene o male a un nuovo farmaco.
- Diagnosi dei guasti: individuare il problema di un sistema a partire dai dati disponibili
- Computer vision: analizzare o classificare immagini
- Approvazione del credito da parte di una banca: si impara un modello dai dati dei clienti per effettuare previsioni su nuovi clienti

**Uso pratico dell'apprendimento non supervisionato**
L'apprendimento non supervisionato si usa quando si dispone soltanto degli input, senza output corretti, e si vuole individuare una struttura o una regolarità nei dati.

Alcuni esempi possono essere:
- Clustering di articoli: raggruppare articoli in base agli argomenti
- Analisi di segnalazioni del traffico: individuare aree pericolose a partire da dati di traffico con posizione
- Rilevamento di anomalie: analizzare i log di una rete per generare allarmi di intrusione
- Riduzione della dimensionalità: rappresentare gli oggetti con un insieme più piccolo di features, mediante selezione o estrazione delle features

In questo caso non si prevede una classe o un valore target noto in fase di apprendimento: si cerca di descrivere la struttura presente nei dati.

### $\textcolor{red}{\textbf{PDF 2 – Use of data in Machine Learning}}$

#### 1) Cos’è la cross-validation e perché è importante?

La cross-validation è una tecnica utilizzata nell'apprendimento automatico che *divide il dataset in partizioni* e *addestra il modello su ciascuna di esse*, *escludendone una* per il test, questo processo si *ripete iterativamente* finché tutte le partizioni sono state utilizzate per il test.

Esistono diverse varianti per la cross-validation tra cui: 
- **K-fold**: divide il dataset in $k$ parti di dimensione uguale, ne usa $k-1$ per il training e l'ultimo lo tiene per l test. Ripete questo procedimento $k$ volte e valuta le performance dell'algoritmo ogni volta. Alla fine calcola le performance medie sul test set delle varie iterazioni. In sintesi, l'algoritmo di apprendimento viene valutato $k$ volte (non vengono valutati $k$ modelli).
- **Leave-one-out cross-validation:** allena l'algoritmo su tutte le istanze di un dataset, tranne una, per un numero di volte pari al numero di istanze. Vuol dire che ad ogni round l'accuracy stimata è 0 o 1.
- **Stratified k-fold:** se la distribuzioni di classi non è bilanciata, le fold vengono stratificate per raggiungere più o meno le stessa distribuzione delle classi per ogni fold. Facendo la media tra i training set riusciamo a capire la **varianza** dell'algoritmo, che dipende dalle variazioni nei dati di training.

Questa tecnica è *molto utile* in casi in cui si ha a che fare con *dataset di dimensioni ridotte*, inoltre fornisce una *stima attendibile delle performance* del modello e aiuta a *ridurre il rischio di overfitting*.

#### 2) Spiegare generalizzazione, underfitting e overfitting

**Generalizzazione:** la sfida centrale del machine learning è comportarsi bene su input nuovi, mai visti prima, cioè la *generalization*. 
- In fase di fitting si vuole ridurre il *training error*. 
- In fase di predizione si vuole ridurre il *generalization error* (o *test error*). 
Le prestazioni di un algoritmo dipendono da due fattori: rendere piccolo il training error e rendere piccolo il *gap* tra training error e test error.

**Underfitting:** si ha quando il modello non riesce ad ottenere un errore sufficientemente basso sul training set.  E' di solito causato da un *bias* alto, ossia il modello è troppo semplice e, ad esempio, assume che i dati siano lineari quando in verità seguono una funzione complessa. Ha errore alto sul training e test set.

**Overfitting:** si ha quando il gap tra training error e test error è troppo grande. E' causato da una *variance* alta: il modello va molto bene sul training ma ha errori alti sul test, perché rappresenta anche il rumore presente nei dati di training. 

**Capacità del modello:** si controlla la tendenza a fare overfitting o underfitting modificando la *capacity* cioè la varietà di funzioni target che il modello è in grado di apprendere.
- Con capacità bassa il modello fatica a fittare il training set
- Con capacità alta il modello può andare in overfitting, perché memorizza proprietà del training set che non servono sul test set.
- La capacità si controlla scegliendo lo spazio delle ipotesi. Ad esempio, passando da un polinomio di grado 1 ($Y=aX+b$) a uno di grado 9 ($Y = b + \sum_{i=1}^{9} a_i x^i$) si aumenta la capacità.
- Per evitare l'overfitting, i parametri stimati dai dati devono essere molto meno dei punti dati

![[Pasted image 20261118111801.png]]

#### 3) Dare la definizione di bias

Il *bias* è un tipo di errore sistematico che rappresenta la *tendenza del modello a favorire un certo tipo di risultati*, e si misura come la differenza tra i valori predetti e quelli reali.
$$ bias(\hat{y}) = E(\hat{y})-y=E(\hat{y}-y)$$
Il *bias* indica quanto sono lontani i valori predetti dal modello rispetto ai valori reali.
Se la media dei valori predetti è lontana dal valore reale, allora abbiamo un *alto bias*, sinonimo di un modello troppo semplice che effettua assunzioni sbagliate. 

![[Pasted image 20261118172421.png|343]]

**!!! Un alto bias generalmente causa underfitting !!!** 

Idealmente vorremo sempre che il bias avesse un valore basso, tuttavia questa misura è spesso in conflitto con il concetto di varianza ed è pertanto necessario trovare un compromesso tra le due.

- alto bias ed alta varianza $\rightarrow$ pessime performance, inaccuratezza e inconsistenza
- alto bias e bassa varianza $\rightarrow$ underfitting
- basso bias ed alta varianza $\rightarrow$ overfitting


**Bias, varianza e rimedi**
Il legame con bias e varianza è dato dalla formula : 
$$\text{generalization error} = \text{bias}^2 + \text{variance} + \text{irreducible error}$$
L'errore irriducibile è il rumore nei dati. Si mitiga rimuovendo gli outlier e controllando le fonti dei dati, ad esempio sensori malfunzionanti.

Tra bias e varianza c'è un compromesso (*tradeoff*): ridurre l'uno può aumentare l'altra. Possibili soluzioni sono:
- Raccogliere più dati, per ridurre la varianza
- Fare feature engineering, per ridurre sia bias che varianza
- Usare la regolarizzazione (L1, L2) che aggiunge una penalità alla loss
- Semplificare il modello, ad esempio con il pruning degli alberi troppo profondi, per ridurre la varianza
- Usare modelli più complessi per ridurre il bias

#### 4) Dare la definizione di varianza

La *varianza* rappresenta la *misura di come varia la funzione target al variare dei dati di input*.
$$variance(\hat{y}) = \sigma^2(\hat{y}) = \text{E}[(\hat{y} - \text{E}(\hat{y}))^2] = \sum_{i=1}^{N} (\hat{y}_i - \mu)2$$
La varianza di un set di numeri è la misura di quanto i valori sono sparsi rispetto al valore medio. In pratica, indica quanto le performance di un modello predittivo cambiano quando è allenato su un subset diverso dei dati di training.

![[Pasted image 20261118173809.png|352]]

**!!! Un'alta varianza generalmente causa overfitting !!!**

Un valore di *varianza alto* indica che un cambiamento nei dati di input comporta un *grande cambiamento della funzione target*, il modello raffigura anche il rumore dei dati.
Un valore di *varianza basso* invece suggerisce che il modello è consistente.

L'ideale sarebbe avere un basso bias e una bassa varianza, tuttavia queste due misure sono spesso in conflitto tra loro ed è necessario ricercare un compromesso.

- alto bias ed alta varianza $\rightarrow$ pessime performance, inaccuratezza e inconsistenza
- alto bias e bassa varianza $\rightarrow$ underfitting
- basso bias ed alta varianza $\rightarrow$ overfitting

La varianza è spesso considerata assieme al concetto di bias, un errore sistematico che misura la tendenza di un modello di preferire un certo tipo di risultati.

**Bias, varianza e rimedi**
Il legame con bias e varianza è dato dalla formula : 
$$\text{generalization error} = \text{bias}^2 + \text{variance} + \text{irreducible error}$$
L'errore irriducibile è il rumore nei dati. Si mitiga rimuovendo gli outlier e controllando le fonti dei dati, ad esempio sensori malfunzionanti.

Tra bias e varianza c'è un compromesso (*tradeoff*): ridurre l'uno può aumentare l'altra. Possibili soluzioni sono:
- Raccogliere più dati, per ridurre la varianza
- Fare feature engineering, per ridurre sia bias che varianza
- Usare la regolarizzazione (L1, L2) che aggiunge una penalità alla loss
- Semplificare il modello, ad esempio con il pruning degli alberi troppo profondi, per ridurre la varianza
- Usare modelli più complessi per ridurre il bias

### $\textcolor{red}{\textbf{PDF 3 – Linear models}}$

#### 1) Quali formule descrivono i modelli a regressione lineare, logistica e polinomiale

##### **Regressione lineare** 
Un regressore è una funzione f: 𝒳 → ℝ, cioè con target a valori reali. Nel caso semplice (una sola variabile indipendente) il modello è $$\hat{y} = g(x) = w_0 + w_1x.$$
![[{ECC3FD92-B7F5-4891-A79B-E105350E6908}.png|427]]
Qui w₁ è la pendenza e w₀ l'intercetta. Nel caso multiplo il modello è $$ŷ = g(x) = w₀ + w₁x₁ + w₂x₂ + … + wₖxₖ.$$Ogni wᵢ è il coefficiente di regressione della variabile i-esima. Un esempio delle slide è $$heartdisease = 15 − 0.2·biking + 0.178·smoking.$$![[{91252FE1-DDDE-42FB-8D76-B76ADA6B9DC0}.png|425]]
##### **Regressione polinomiale (grado k)**
Il modello è $$ŷ = wᵀx = w₀ + w₁x + w₂x² + … + wₖxᵏ.$$È un modello non lineare in $x$ ma lineare nei parametri, quindi è un caso speciale di regressione lineare multipla. Permette di catturare le **curve** dei trend tra i dati, aumentando la flessibilità. Ogni potenza $x^j$ è trattata come una nuova feature derivata da $x$. 
Il caso con $k = 2$ è: $$ŷ = w₀ + w₁x + w₂x².$$
![[{D1070538-7E74-4BB9-A034-9806C6702F3B}.png|439]]

Un polinomio di grado $k$ ha $k+1$ parametri. Per evitare overfitting conviene scegliere un grado il più basso possibile.

##### **Regressione logistica** 
Il modello è $$ŷ = σ(wᵀx).$$Si calcola prima $$z = wᵀx + w₀,$$che è un valore continuo. Poi si applica la funzione logistica (sigmoide) $$σ(z) = \frac{1}{(1 + e^{-z})},$$sempre compresa tra 0 e 1. Il risultato si interpreta come probabilità: $$P(y=1|x) = σ(z) \quad \text{ e } \quad P(y=0|x) = 1 − σ(z).$$La classe si ottiene con una soglia, di solito 0.5: $σ ≥ 0.5 \text{ dà la classe 1, altrimenti la classe 0}.$ Nell'esempio sul voto, $z = 4 − 0.08·Salary$ 

A differenza della regressione lineare, che predice valori continui, la regressione logistica predice la probabilità che un input appartenga ad una classe specifica.

##### **Apprendimento dei pesi**

- **Lineare e polinomiale:** si usano i minimi quadrati. Si minimizza $$S = \sum{\varepsilon_i^2},$$con residui $$\varepsilon_i = y_i − \hat{y}_i.$$
- **Logistica:** si usa la massima verosimiglianza condizionata. La verosimiglianza è $$L(w) = \prod_{i=1}^n p_i^{y_i} (1−p_i)^{(1−y_i)}.$$ La log-verosimiglianza è $$CLL(w) = \sum[y_iz_i − ln(1+e^{z_i})].$$
  Il problema dell'apprendimento dei parametri diventa: $$\hat{w}=\text{arg max}_w \text{ CLL}(w).$$
- **Ottimizzazione della logistica:** non esiste una soluzione in forma chiusa, ma CLL è concava. Si usa quindi la salita del gradiente, o la discesa del gradiente sulla log-verosimiglianza negativa.

#### 2) Descrivere la regressione polinomiale a 1, 6 e 11 parametri; scrivere le formule, disegnare il grafico e usarlo per spiegare underfitting e overfitting

La regressione polinomiale prevede un valore numerico mediante un polinomio:
$$\hat{y}=g(x)=w_0+w_1x+w_2x^2+...+w_dx^d$$
I coefficienti $w_0,...w_d$ sono i parametri appresi dai dati. Il modello può descrivere una relazione curva tra $x$ e $y$, ma rimane lineare rispetto ai coefficienti.

La distinzione fondamentale è tra parametri e grado: un polinomio di grado $d$ ha $d+1$ parametri, contando anche l'intercetta $w_0$. Quindi:
$$
\begin{array}{|l|l|l|}
\hline
\textbf{Numero di parametri} & \textbf{Grado massimo} & \textbf{Formula} \\
\hline
1  & 0  & \hat{y} = w_0 \\
6  & 5  & \hat{y} = w_0 + w_1 x + w_2 x^2 + w_3 x^3 + w_4 x^4 + w_5 x^5 \\
11 & 10 & \hat{y} = w_0 + w_1 x + w_2 x^2 + \dots + w_{10} x^{10} \\
\hline
\end{array}
$$
Con un solo parametro il modello è costante, quindi il grafico è una retta orizzontale. Una retta con pendenza e intercetta libere, $\hat{y}=w_0+w_1x$, ha invece due parametri.

**Esempio**
Per rendere visibile il fenomeno, immaginiamo che l'andamento reale sia:
$$f(x)=1+2x-x^2$$
e che le misure osservate siano leggermente disturbate dal rumore. Usiamo11 punti inventati.

I dati possono essere rumorosi e il modello deve cogliere l'andamento generale, non necessariamente riprodurre ogni oscillazione osservata.

Per ciascun modello si apprendono i coefficienti minimizzando la somma dei residui al quadrato:
$$S(\mathbf{w}) = \sum_{i=1}^{n} [y_i - g(x_i)]^2$$

**Come interpretare i tre grafici**
- **Un parametro: underfitting**:
  Il modello può scegliere soltanto una costante:  $$\hat{y}=w_0$$Il grafico è una retta orizzontale: non riesce a seguire né la crescita né la curvatura dei dati.

  Questo è un esempio di underfitting: il modello ha la capacità insufficiente e non riesce a ottenere un errore basso neppure sui dati di training. Questa situazione è associata a un modello troppo semplice e a bias elevato
  
- **Sei parametri: buon compromesso**
  Il modello è un polinomio id grado massimo 5:
$$\hat{y}=w_0+w_1x+w_2x^2+w_3x^3+w_4x^4+w_5x^5$$
  Nel grafico segue l'andamento dei punti senza dover passare esattamente per ciascuno di essi. In questo specifico confronto rappresenta un buon compromesso tra adattamento e generalizzazione.

- **Undici parametri: overfitting**
  Il modello è un polinomio di grado massimo 10:  $$\hat{y}=w_0+w_1x+...+w_{10}x^{10}$$
  Con 11 punti aventi ascisse distinte, un polinomio di grado al massimo 10 può interpolarli tutti: l'errore di training diventa praticamente nullo. Questo applica la proprietà richiamata nelle slide secondo cui $n$ punti possono essere interpolati con un polinomio di grado al massimo $n-1$.

  In questo caso, però, tra i punti la curva presenta oscillazioni marcate e si allontana dall'andamento reale. Il modello sta riproducendo anche il rumore delle osservazioni.

  Questo indica l'overfitting: un ottimo andamento di training non si traduce in buone previsioni su nuovi input. Si viene a creare un divario eccessivo tra errore di training e errore di generalizzazione

**Grafici** 

![[Pasted image 20261019100125.png]]

Passando da 6 a 11 parametri, l'errore di training migliora, ma quello sui nuovi input peggiora.

#### 3) Cos'è il MSE

L'MSE (*Mean Squared Error*, errore quadratico medio) misura quanto, in media, le previsioni di un modello di discostano dai valori reali. Per un insieme di $n$ esempi:
$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
dove:
- $y_i$ è il valore osservato
- $\hat{y}_i$ è il valore previsto dal modello
- $y_i - \hat{y}_i$ è il residuo dell'esempio $i$

Il residuo è la differenza tra il valore osservato e quello stimato dal modello. Elevando al quadrato, gli errori positivi e negativi non si compensano e gli errori grandi valgono di più.

**Uso nella regressione lineare**
Nella regressione lineare, l'algoritmo cerca i pesi che rendono le previsioni più vicine ai valori desiderati (**minimizzazione della somma dei residui al quadrato**):
$$\text{S} = \sum_{i=1}^{n} (\varepsilon_i)^2$$
Questa quantità è strettamente collegata all'MSE: l'MSE è la sua media, cioè:
$$MSE = \frac{S}{n}$$
Il metodo dei minimi quadrati trova i parametri che minimizzano $S$; pertanto, minimizza anche l'MSE sui dati di training.

**Uso negli alberi regressori**
L'MSE viene usato per valutare l'impurità di un nodo in un albero regressore. Se l'MSE di un nodo è ritenuto accettabile, il nodo diventa una foglia e memorizza il valore di regressione, cioè un numero reale.

Quindi, in questo contesto, un MSE basso indica che i valori target degli esempi nel nodo sono vicini tra loro e possono essere rappresentati bene da un unico valore previsto.

#### 4) Dare una rappresentazione geometrica in R^2 del concetto di separabilità lineare dei dati. Specificare e descrivere la formula del separatore

**Rappresentazione Geometrica**
Un insieme di dati appartenenti a due classi si dice linearmente separabile se esiste una retta che divide completamente le due classi: tutti i punti di una classe si trovano in un semipiano e tutti quelli dell'altra classe nel semipiano opposto, senza errori di classificazione. In $\mathbb{R}^2$, ogni esempio è un punto $x$ = ($x_1$, $x_2$), le cui coordinate rappresentano le due features.
![[Pasted image 20261016170244.png|682]]
La retta è il **separatore**, cioè il confine decisionale tra le due classi. Se non esiste alcuna retta capace di separarle completamente, i dati non sono linearmente separabili nello spazio delle features considerato.

In due dimensioni l'equazione generale è: 
$$w_1x_1+w_2x_2+b=0$$
oppure, in forma vettoriale:
$$\textbf{w}^T\textbf{x}+b=0$$
Dove:
- $x_1, x_2$: valori delle due features dell'esempio
- $w_1, w_2$: pesi delle features; il vettore $\textbf{w}=(w_1, w_2)$, diverso da zero, è perpendicolare alla retta e ne determina l'orientamento
- $b$: termine noto, detto *bias* che determina la posizione della retta rispetto all'origine, a parità di $\textbf{w}$  
Se $w_2 \neq 0$, possiamo riscriverla nella forma familiare $x_2 = mx_1 + q$: 
$$x_2​=\frac{−w1}{​w2​}​x1​−\frac{b}{w2}​$$ Quindi il coefficiente angolare è $m = -w1/w2$ e l'intercetta è $q = -b/w2$. Questa forma si ottiene semplicemente isolando $x2$ nell'equazione del separatore. 

**Come si assegna la classe** 
Per classificare un punto si calcola:
$$s(x) = w_1x_1+w_2x_2+b$$
E il segno del risultato indica da quale parte della retta si trova il punto:
$$\hat{y} = \begin{cases} +1 & \text{se } s(\mathbf{x}) > 0, \\ -1 & \text{se } s(\mathbf{x}) < 0. \end{cases}$$
Se $s(x)=0$, il punto si trova esattamente sulla retta e serve una convenzione per assegnargli una classe. Nel caso di separazione stretta dei dati di training, nessun esempio si trova sul separatore.

**Esempio**
Il classificatore antispam usa la regola:
$$4x_1+4x_2>5$$
Il confine tra le decisioni è quindi la retta:
$$4x_1+4x_2-5=0$$
In questo esempio i pesi sono $w_1=w_2=4$ e il bias è $b=-5$: i punti che superano la soglia vengono classificati come spam.
### $\textcolor{red}{\textbf{PDF 4 – Learning protocols}}$

#### 1) Descrivere batch learning, online learning e active learning

**Batch (offline) learning:** i dati sono presentati all'algoritmo nella loro interezza all'inizio del processo di apprendimento. Alcuni esempi:
- batch di (email, spam?) produce uno spam filter, 
- batch di (patient, cancer) produce un cancer classifier. 
E' molto comune nel supervised learning.

**Online (incremental) learning**: il dataset è dato all'algoritmo un esempio alla volta, oppure in piccoli batch. Serve per data stream da elaborare "al volo", come i dati dei sensori, e quando ci sono limitazioni di calcolo e di storage. Il modello va aggiornato ogni volta che arriva un nuovo data point.
- Ogni passo di apprendimento è veloce ed economico
- Dopo aver appreso dalle nuove istanze, il sistema non ne ha più bisogno. Si possono eliminare per risparmiare spazio, a meno che non si voglia mantenere la possibilità di effettuare un rollback
- Può addestrare su dataset enormi che non stanno nella memoria principale di una macchina
E' supervised learning se i dati sono etichettati. E' reinforcement learning se l'ipotesi migliora ricevendo le istanze in sequenza.

**Active Learning (AL):** E' un caso speciale di supervised ML. Per migliorare il modello, l'AL seleziona in modo iterativo, durante il training, i data point più informativi da un dataset non etichettato. Poi richiede le etichette $y_n$ per quei punti $x_n$. L'obiettivo è migliorare l'ipotesi con meno etichette, ponendo domande in modo strategico. E' utile quando i dati non etichettati sono abbondanti ma l'etichettatura manuale è costosa, o quando la potenza di calcolo è limitata.

Le strategie principali sono:
- **Uncertainty sampling:** è la tecnica più usata. Il modello interroga gli esempi di cui è meno sicuro. Per esempio, in un classificatore binario una probabilità di 0.51 per la classe A e 0.49 per la B è più incerta di 0.99 e 0.01.
- **Query by Committee (QBC):** più modelli sono addestrati sullo stesso dataset etichettato. Si misura il disaccordo tra i membri del comitato e si scelgono i campioni con il disaccordo massimo
- **Diversity samplig:** garantisce un'ampia copertura della distribuzione dei dati, scegliendo esempi diversi tra loro.

### $\textcolor{red}{\textbf{PDF 5 – Concept learning}}$

#### 1) Deduzione, Induzione e Abduzione

**Deduzione:** ragionamento da presupposti generali e da un caso noto per derivare conclusioni *logicamente valide*
$$Regola + Caso \Rightarrow Conclusione$$ 
- A implica B ($A \rightarrow B$), dove A è l'*osservazione* e B è l'*implicazione*
- Top-down, monotona: aggiungere nuove premesse non può invalidare conclusioni già dedotte

**Induzione:** ragionamento basato su osservazioni ripetute e particolari di cause ed effetti (casi) per derivare *generalizzazioni più ampie*
$$ Casi \Rightarrow Regola\text{ }Generale$$
- Casi osservati: $(A_1 \rightarrow B, A_2 \rightarrow B, A_3 \rightarrow B)$ $\Rightarrow$ Generalizzazione: $(A \rightarrow B)$ 
- Bottom-up, non monotono: l'aggiunta di nuove informazioni può revocare conclusioni già tratte (la conclusione induttiva è **probabile/plausibile**)

**Abduzione:** coinvolge la ricerca di ipotesi esplicative $A$ che, unite a una teoria di background $T$, producono i dati osservati $B$:  
$$T \cup A \models B,$$mantenendo la consistenza ($T \cup A$ è consistente). L'abduzione cerca la *migliore* spiegazione per i dati.
$$Regola + Caso \Rightarrow Spiegazione/Causa\text{ }plausibile\text{ }(A)$$
- $C \rightarrow D$. Osservazione: $D \Rightarrow C$
	(C implica D; accade D, quindi **potrebbe** essere accaduto C *spiegazione plausibile*) 
- Non monotona: nuove prove possono invalidare una spiegazione precedentemente accettata

#### 2) Dare la definizione di concept learning e fare un esempio in un dominio di propria invenzione

L'obiettivo del **Concept Learning** è acquisire automaticamente la definizione generale di una classe (concetto $c$), dato un campione di esempi positivi e negativi di training (**apprendimento induttivo**). Ossia, **inferire** una funzione booleana da esempi di training del suo input e del suo output. 
##### 1. I dati: gli esempi di training
Nel problema *EnjoySport* le slide descrivono le giornate con attributi (Sky, AirTemp, Humidity, Wind, Water, Forecast) e una colonna finale con il valore del concetto (Enjoy Sport: Yes/No).

In questo caso gli esempi di training sono **giornate** per le quali si sa se Luca ha fatto sport o no. Ogni serata è descritta da attributi, e l'ultima colonna è il valore del concetto.
##### 2. La funzione target
Il concetto da apprendere è "giornate in cui Luca pratica sport". Nelle slide è il concetto target $c$, una funzione booleana definita sull'insieme delle istanze:
$$
c : \mathcal{X} \rightarrow \{0, 1\}, \quad c(x) = \begin{cases} 
1 & \text{Luca fa sport quella giornata } x \\ 
0 & \text{altrimenti.} 
\end{cases}
$$
Qui $\mathcal{X}$ è l'insieme di tutte le possibili giornate, ciascuna descritta dai suoi attributi. E' una funzione booleana perché il concetto vale 1 per i membri e 0 per i non membri. 
##### 3. Descrizione formale del problema
Gli elementi formali sono:
- $L$ : un algoritmo di apprendimento di concetti
- $\mathcal{X}$ : insieme delle istanze, qui le giornate possibili
- $c$ : concetto target, la funzione appena definita
- $D = \{\langle x, c(x) \rangle\}$ : insieme degli esempi di training, cioè le serate osservate con la loro etichetta
- $H$ : spazio delle ipotesi, l'insieme delle funzioni $h:\mathcal{X} \rightarrow \{0,1\}$ che il programma di apprendimento sa rappresentare. Lo spazio delle ipotesi è implicitamente definito dalla rappresentazione delle ipotesi che può fare il programma.

Il **compito di apprendimento** è trovare, tra le ipotesi di $H$, un'ipotesi $h$ che approssimi $c$. Idealmente si vorrebbe $h(x) = c(x)$ per ogni $x \in \mathcal{X}$, cioè un'ipotesi identica a $c$ su tutto $\mathcal{X}$. Si dispone però soltanto di $D$, non di $c$ su tutte le serate.
##### 4. Perché funziona: assunzione induttiva e bias
Il passaggio dai dati osservati alle giornate nuove si basa sull'*assunzione di apprendimento induttivo*. Un'ipotesi che approssima bene $c$ su un insieme sufficientemente grande di esempi la approssimerà bene anche su quelli non osservati.

Poiché i soli esempi non bastano a determinare $h$, serve un bias induttivo, cioè delle assunzioni sulla forma delle ipotesi in $H$. Con $L$ algoritmo di apprendimento, la classificazione di una nuova serata $x_i$ è $L(x_i, D_c)$.

#### 3) Algoritmo induttivo e bias induttivo

**Che cos’è un algoritmo di apprendimento induttivo**
Un algoritmo di apprendimento induttivo parte da esempi particolari di training per ricavare un'ipotesi generale, utilizzabile anche su istanze mai osservate. Il passaggio è quindi:$$\text{esempi particolari} \longrightarrow \text{ipotesi generale}$$L'induzione procede dal particolare al generale, cioè $bottom-up$. A differenza della deduzione, le sue conclusioni non sono logicamente certe: nuove osservazioni possono portare a modificarle.

Nel caso dell'apprendimento di concetti:
- Si dispone di un insieme di esempi positivi e negativi
- Si cerca un'ipotesi $h$ che approssimi il concetto target $c$
- La ricerca avviene in uno spazio delle ipotesi $H$, definito dalla rappresentazione che l'algoritmo può utilizzare.
- L'ipotesi appresa viene poi utilizzata per classificare nuove istanze

Per esempio, nel problema $EnjoySport$, si osservano giornate per le quali è noto se ad Aldo è piaciuto fare sport e si cerca una definizione generale delle giornate che gli piacciono.

**L’assunzione dell'apprendimento induttivo è**
L'assunzione secondo cui un'ipotesi che approssima correttamente la funzione target su un'insieme sufficientemente grande di esempi approssimerà bene la funzione target anche sugli esempi non osservati. E' un'assunzione alla base della generalizzazione, non una garanzia derivante dai soli dati di training.

**Che cos'è il bias induttivo**
Il bias induttivo è l'insieme di **assunzioni** che un algoritmo utilizza per effettuare previsioni oltre i dati sui quali è stato addestrato. 

Serve perché gli stessi esempi possono essere compatibili con più ipotesi, che però producono previsioni diverse su nuovi dati. Esempio di due punti nel piano: possono essere descritti da una retta, ma anche da infinite curve. I soli punti osservati non stabiliscono quale andamento adottare al di fuori di essi.

Il bias orienta quindi l'apprendimento, stabilendo quali ipotesi considerare o quali preferire. Non è necessariamente un difetto: rende possibile il "salto induttivo" dai dati osservati ai casi non osservati. Se però le assunzioni sono inadeguate al problema, possono compromettere la generalizzazione.

**Formalizzazione**
- $L$: l'algoritmo di apprendimento
- $D_c$: gli esempi di training relativi al concetto target $c$
- $x_i$: una nuova istanza
- $L(x_i,D_c)$: la classificazione prodotta dall'algoritmo
- $B$: le assunzioni che costituiscono il bias induttivo

Il bias induttivo di un algoritmo di apprendimento $L$ è un **qualsiasi insieme minimo di asserzioni** B tale che, per ogni concetto target $c$, per il corrispondente insieme di esempi di addestramento $D_c$ e per tutte le nuove istanze $x_i$, valga:
$$(B \wedge D_c \wedge x_i) \vdash L(x_i, D_c)$$
Dove il simbolo $\vdash$ significa "è deducibile logicamente". Il senso è che i soli dati e la descrizione della nuova istanza non bastano, in generale, a giustificare la previsione: aggiungendo le assunzioni $B$, la conclusione dell'algoritmo può essere giustificata deduttivamente. Ciò non rende automaticamente vere le assunzioni sul fenomeno reale.

**Alcuni esempi di bias induttivo**
**Bias di restrizione (restriction bias):** Limita l’insieme delle ipotesi che l’algoritmo può considerare.
**Bias di preferenza (preference bias):** Favorisce alcune ipotesi rispetto ad altre.

**Vantaggi del bias induttivo:**
1) Apprendere da dataset limitati: permette la generalizzazione
2) Guidare l'apprendimento: tra innumerevoli ipotesi che possono adattarsi a un dataset permette di scegliere quella più plausibile
3) Prevenzione dell'overfitting: senza assunzioni il modello potrebbe adattarsi troppo ai dati di training; il bias gli permette di preferire modelli più semplici
#### 4) Spazio delle ipotesi biased

**Spazio delle ipotesi biased**
Uno spazio delle ipotesi è *biased*, nel senso di una restrizione della rappresentazione, quando consente di esprimere soltanto una parte dei concetti potenzialmente apprendibili. Alcune soluzioni vengono quindi escluse a priori (*restriction bias* o *language bias*).

Per esempio, se si ammettono soltanto ipotesi espresse come congiunzioni di condizioni, non si possono rappresentare tutti i possibili concetti.

La conseguenza importante è che il concetto target potrebbe non essere contenuto in $H$: in quel caso, nessuna ricerca all'interno di quello spazio non può trovare una rappresentazione del target. E' per questo che la scelta dello spazio delle ipotesi è fondamentale.

**Spazio delle ipotesi ubiased**
In questo confronto, uno spazio *unbiased* è uno spazio completo dal punto di vista della rappresentazione: non esclude a priori nessuno dei concetti del dominio considerato (*complete hypothesis space*).

Nel caso di un insieme finito di istanze $\mathcal{X}$ e di concetti booleani, ogni concetto corrisponde a un sottoinsieme di $\mathcal{X}$, quello delle istanze positive. Uno spazio capace di rappresentarli tutti corrisponde quindi all'insieme delle parti:
$$H=\mathcal{P}(\mathcal{X})$$
**Attenzione: spazio completo non significa algoritmo senza bias**
Anche se lo spazio può rappresentare tutti i concetti, l'algoritmo può comunque preferire alcune ipotesi rispetto ad altre: questo è un *preference bias* o *search bias*).

**Esempio C4.5**
- Opera in uno spazio delle ipotesi completo
- Preferisce alberi più corti
- Preferisce collocare vicino alla radice gli attributi con maggior information gain

C4.5 può generalizzare grazie al suo bias di ricerca, pur non escludendo concetti attraverso il linguaggio di rappresentazione.

| Aspetto                 | Spazio biased per restrizione                  | Spazio unbiased nella rappresentazione                               |
| ----------------------- | ---------------------------------------------- | -------------------------------------------------------------------- |
| Ipotesi rappresentabili | Soltanto una parte dei concetti possibili.     | Tutti i concetti del dominio considerato.                            |
| Presenza del target     | Non è garantita.                               | Il target è rappresentabile.                                         |
| Bias dell’algoritmo     | Può derivare dalla restrizione del linguaggio. | Può comunque derivare dalle preferenze e dalla strategia di ricerca. |


### $\textcolor{red}{\textbf{PDF 6 – Decision trees}}$

#### 1) Cosa sono gli alberi decisionali e come funzionano

Gli alberi decisionali sono algoritmi di machine learning *supervisionato* applicabili sia per task di *classificazione* che *regressione*, fanno parte dei *modelli logici*.
Ogni albero decisionale è composto dalle seguenti caratteristiche:
- *nodo radice*: il nodo dal quale si genera l'albero
- *nodi*: rappresentano gli attributi del dataset sui quali applicare i test
- *rami*: rappresentano la suddivisione dei nodi data dal test
- *foglie*: sono dei nodi senza figli, rappresentano le classi che il modello predice

Ciascun albero decisionale viene costruito a partire da una serie di *test effettuati sugli attributi*, che ne *separano le varie classi in split*, l'obiettivo è quello cercare una separazione che *massimizzi il guadagno* di informazioni (information gain) e riduca quindi la misura di impurità del nodo (es. entropia o indice di gini).
I nodi con l'information gain più alto vengono posti in cima all'albero.
Gli alberi decisionali sono algoritmi molto *efficaci e versatili* che possono gestire molti tipi di dati, inoltre per via della loro natura i risultati sono *facilmente interpretabili*, tuttavia è importante saper gestire la *crescita dell'albero* in quanto alberi troppo profondi possono portare a *condizioni di overfitting*.
#### 2) Descrivere l’algoritmo di tree induction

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
#### 3) Cos’è l’entropia e come viene utilizzata negli alberi decisionali

L'entropia è una *misura di impurità* di un attributo (nodo negli alberi decisionali), indica quanto i valori in un nodo siano distribuiti in maniera uniforme. Per un problema con due classi:
$$H(D)=-p_+\text{log}_2p_+-p_-\text{log}_2p_-$$
- Un *alto valore* di entropia suggerisce un alto disordine o impurità, indica che i *valori appartengono a più classi*. 
- Un *basso valore* di entropia suggerisce una bassa impurità, i *valori appartengono per lo più ad una classe*.

Il valore di entropia è compreso nell'intervallo 0 e 1 ma nel caso multi-classe può anche essere maggiore di 1. Per un problema binario, se $n_+$ è il numero di esempi positivi e $n_-$ quello dei negativi, la proporzione di esempi positivi è:
$$p_+=\frac{n_+}{n_+ + n_-}$$
Una misura di impurità ideale vale 0 quando $p_+ = 0$ oppure $p_+ = 1$, cioè quando tutti gli esempi sono della stessa classe, ed è massima quando $p_+ = 1/2$, cioè quando due classi sono equilibrate.

L'entropia negli alberi decisionali viene utilizzata assieme all'*information gain*. L'**Information gain** misura la riduzione attesa dell'entropia ottenuta dividendo i dati secondo un attributo $X$:
$$
\text{GAIN}(D,X) = H(D)-H_X(D)
$$
In altre parole, indica quanto conoscere il valore di $X$ riduce l'incertezza sulla classe. Un valore alto significa che lo split è utile per separare le classi.


L'obiettivo è quello di *massimizzare il guadagno* e di porre i nodi con l'information gain maggiori in cima all'albero.
Esistono varie misure di impurità le principali sono *Entropia* e *Gini Index*.

#### 4) Cos’è il gain ratio e perché può essere preferibile all’information gain

Il gain ratio rappresenta una *variante normalizzata* dell'information gain, ricavata dal rapporto tra information gain e split information.

- **Information gain:** misura la riduzione attesa di entropia sulla classe ottenuta partizionando $D$ con l'attributo $X$. Si calcola come $$Gain(D,X) = H(D) − H_X(D).$$ $H_X(D)$ è la somma delle entropie dei sottoinsiemi $D_i$, pesate per $\frac{|D_i|}{|D|}$.
    
- **Split information:** è l'entropia della partizione, $$SplitInfo(D,X) = −\sum p_i log_2 p_i,$$dove $pᵢ = \frac{|Dᵢ|}{|D|}$. Misura quanto è incerto il ramo che seguirà un'istanza scelta a caso. Non dipende dalla classe. Con $n$ rami equiprobabili vale $log_2(n)$. 
    
- **Gain ratio:** $$GainRatio(D,X) = \frac{Gain(D,X)}{SplitInfo(D,X)}.$$ È definito solo se $SplitInfo > 0$, e allora vale tra 0 e 1.

E' una misura che *penalizza gli attributi che generano suddivisioni in tanti piccoli gruppi* (SplitInfo elevata > denominatore elevato > GainRatio più basso), questo perché generalmente questo tipo di attributi sono ritenuti *meno significativi* anche se hanno un alto information gain, e possono portare ad *overfitting*.

#### 5) Descrivere gli alberi di regressione

Un albero regressore è un albero decisionale utilizzato per prevedere una variabile target numerica continua, anziché una classe. Ogni foglia contiene quindi un valore numerico e identifica una regione dello spazio degli input nella quale le istanze hanno valori del target simili.

La differenza fondamentale rispetto a un albero di classificazione riguarda l'output:
- Un albero di classificazione assegna una classe, per esempio "positivo" o "negativo"
- Un albero regressore restituisce un numero, per esempio il prezzo previsto di un oggetto

**Struttura e previsione di una nuova istanza**
La struttura è quella di un albero decisionale: i nodi interni eseguono test sulle features, i rami rappresentano i possibili esiti e le foglie forniscono la previsione. Per una nuova istanza si parte dalla radice, si seguono i rami corrispondenti alle condizioni soddisfatte e si restituisce il valore della foglia raggiunta.

Il valore assegnato a una foglia è la **media** dei valori target degli esempi di training che vi appartengono. Se $Y$ è l'insieme dei valori target della foglia, la previsione è quindi: 
$$ \hat{y} = \bar{y} = \frac{1}{|Y|} \sum_{y \in Y} y $$
Di conseguenza, tutte le nuove istanze che raggiungono la stessa foglia ricevono la stessa previsione numerica.

**Come viene costruito**
Durante l'apprendimento, l'algoritmo suddivide progressivamente gli esempi in gruppi con valori target sempre più omogenei. Per la regressione, l'impurità viene misurata mediante la varianza dei valori target, cioè la distanza quadratica media dalla loro media:
$$ \operatorname{Var}(Y) = \frac{1}{|Y|} \sum_{y \in Y} (y - \bar{y})^2 $$
Una varianza bassa indica che i valori target del gruppo sono vicini tra loro e possono essere rappresentati bene da un unico valore medio.

Se uno split divide il gruppo di sottoinsiemi $Y_1,...,Y_\ell$, si valuta la media ponderata delle varianze dei gruppi ottenuti:
$$ \operatorname{Var}_{\text{split}} = \sum_{j=1}^{\ell} \frac{|Y_j|}{|Y|} \operatorname{Var}(Y_j)$$
Si sceglie lo split che minimizza questa quantità: il peso $|Y_j|/|Y|$ tiene conto del numero di esempi presenti in ciascun gruppo. Quando la varianza è nulla o inferiore a una soglia sufficientemente bassa, il gruppo viene considerato omogeneo e può diventare una foglia.

### $\textcolor{red}{\textbf{PDF 7 – Metriche di performance}}$

#### 1) Cosa sono le metriche di performance e come vengono utilizzate per valutare i modelli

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
#### 2) Cos’è e a cosa serve l’AUC ROC

ROC è una metrica di valutazione per algoritmi di classificazione che *misura la capacità del modello di distinguere correttamente tra positivi e negativi*.
Utilizza le misure *TPR* e *FPR* per definire le coordinate di ciascun punto nel grafico, generando una curva che parte dall'origine e termina nell'angolo in alto a destra.
Per ottenere un *valore numerico si calcola l'area sotto la curva* AUC-ROC, il cui risultato può essere interpretato come segue:
- un valore *AUC=1* indica che il modello distingue perfettamente tra le classi e la curva si trova nell'angolo in alto a sinistra
- un valore *1 < AUC < 0.5* indica che il modello commette degli errori, e più si avvicina a 1 e migliori sono le prestazioni
- un valore *AUC <= 0.5* indica delle performance pessime del modello in quanto la distinzione tra le classi avviene in maniera casuale
- un valore *AUC = 0* indica un caso particolare in cui il modello distingue perfettamente tra le classi ma ne inverte le etichette
#### 3) Disegnare e spiegare ROC/AUC per un modello con performance perfette, pessime, random guess e buone

Una curva ROC è una descrizione in due dimensioni delle performance di un classificatore. L'area sotto la curva (AUC) è equivalente alla probabilità che un classificatore assegnerà a un’istanza positiva scelta a caso un punteggio più alto rispetto a un’istanza negativa scelta a caso.

![[{9715391B-257B-4954-90D8-B947A6607509}.png|277]] 
Performance perfette: con performance perfette il modello è in grado di distinguere perfettamente gli esempi di test senza errori.

![[{BD8271C7-710C-4CA0-8057-6212C29CCEC1}.png|276]] 
Performance pessime: con performance pessime il modello indovina perfettamente le classi, solo che sono tutte invertite.

![[{23053E55-6E02-4B39-80A8-8C6B20196958}.png|275]] 
Random Guess: il modello non è in grado di distinguere gli esempi e effettua delle ipotesi casuali

![[{5548CBE0-A018-43D0-8994-B5F1EF0FE424}.png|275]] 
Performance buone: in questo caso possiamo dire che il modello ha delle buone performance perché le due classi si sovrappongono in parte e il modello riesce a distinguere l'80% degli esempi

### $\textcolor{red}{\textbf{PDF 8 – Model Ensembles}}$

#### 1) Come funziona l’algoritmo di Bagging. Per quali motivi viene impiegato

Gli algoritmi di *Bagging* (Bootstrap Aggregating) sono una *categoria di metodi di ensamble* che utilizzano più modelli semplici durante l'apprendimento.
Il funzionamento prevede di *dividere il dataset in sample* chiamati Bootstrap sui quali addestrare in maniera indipendente ciascun modello semplice, (es. alberi decisionali).
Ad ogni modello viene *assegnato un punteggio* sulla base degli errori che commette e al termine dell'addestramento dopo una fase di *voting si sceglie il modello più performante* come definitivo.
Gli algoritmi algoritmi di Bagging sono generalmente più performanti e  più robusti dei modelli semplici ma a discapito del costo e della complessità computazionale.
Le tecniche di Bagging come Random Forest sono dette *variance-reduction* quindi efficaci quando si vuole ridurre la varianza di un modello.
#### 2) Descrivere l’algoritmo di apprendimento di una Random Forest

*Random Forest* è un algoritmo di apprendimento basato su alberi decisionali che fa parte dei *modelli di ensemble*, ovvero una categoria di modelli che combinano assieme più modelli semplici per ottenerne uno complessivamente più performante.
In particolare RF appartiene ai modelli di *Bootstrap Aggregating*, che *dividono il dataset in sample chiamati Bootstrap* sui quali vengono addestrati i modelli semplici in maniera indipendente l'uno dall'altro. 
Al termine dell'addestramento avviene una fase di *voting* in cui viene scelto il modello più performante come definitivo.
Random Forest è un algoritmo di tipo *variance-reduction*, è robusto ed efficace, tuttavia risulta più costoso e complesso rispetto ai modelli tradizionali.
#### 3) Cosa sono gli ensemble di modelli e come migliorano le prestazioni predittive

Gli ensemble model sono una categoria di modelli che combinano assieme *più modelli predittivi semplici, combinandone le previsioni tramite media o voto* per ottenere un *modello finale complessivamente più performante*.
Si possono distinguere in *Bagging* (Bootstrap Aggregating), in cui i modelli semplici vengono addestrati in maniera indipendente l'uno dall'altro e sono considerati *variance-reduction*, es. Random Forest.
E *Boosting*, in cui i modelli vengono addestrati in serie, con lo scopo di correggere gli errori del modello precedente, sono di tipo *bias-reduction*, es. Adaptive Boosting, Gradient Boosting o Extreme Gradient Boosting.
In generale i modelli di ensemble sono generalmente più *efficienti*, e *robusti*, tuttavia possono risultare *costosi* e *complessi*.


### $\textcolor{red}{\textbf{PDF 9 – k-NN}}$

#### 1) Cos’è l’algoritmo k-Nearest Neighbors e come funziona

K-means è un algoritmo di clustering esclusivo e predittivo. Impara un modello di clustering dai dati di training e poi lo usa per assegnare nuovi dati ai cluster. Ogni istanza appartiene a un solo cluster.

Data una serie di osservazioni $(x_1, ..., x_n)$, ciascuna un vettore reale $d$-dimensionale, l'algoritmo trova $k$ cluster, con $k \le n$. Assegna i punti all'insieme di cluster $S =\{S_1...S_k\}$ in modo da minimizzare la somma dei quadrati intra-cluster (la varianza).

La funzione obiettivo usa $u_i$, la media dei punti del cluster $S_i$. Il centro del cluster è quindi il centroide, cioè la media.

Minimizzare questa quantità significa minimizzare lo "scatter" intra-cluster totale. Lo scatter misura quanto sono compatti gli elementi di un cluster.

##### Esecuzione dell'algoritmo
L'algoritmo alterna due passi:
1. Partiziona i dati con la regola del centroide più vicino. Ogni istanza va al cluster con il centro più vicino.
2. Ricalcola i centroidi come media dei punti assegnati a ciascun cluster.

- (a) si scelgono i centri iniziali
- (b) ogni punto va al cluster con il centro più vicino
- (c) ogni centro viene ricalcolato come media dei suoi punti

I passi (b) e (c) si ripetono. L'algoritmo converge quando le istanze sono assegnate agli stessi cluster in due iterazioni successive.

Una singola iterazione non può mai aumentare lo scatter intra-cluster. Per questo l'algoritmo raggiunge un punto stazionario, cioè un punto in cui non sono possibili altri miglioramenti.

##### Output dell'algoritmo
- Una partizione dei dati in $k$-cluster, con ogni punto assegnato a un solo cluster
- I centroidi dei cluster, che formano il modello. Servono ad assegnare nuovi dati al cluster più vicino
- Una valutazione tramite SSE (*Sum o Squared Error*), cioè la somma dei quadrati delle differenze tra ogni osservazione e la media del suo cluster. Un SSE più basso indica punti più vicini ai centroidi e quindi un clustering migliore.

##### Limiti dell'algoritmo
- Il problema è NP-completo, quindi serve un algoritmo euristico. Non esiste un modo efficiente per trovare il minimo globale.
- La convergenza avviene in tempo finito, ma senza garanzie che il punto raggiunto sia il minimo globale. Anche un dataset semplice può avere molti punti stazionari.
- Una cattiva inizializzazione dei centroidi può dare soluzioni sub-ottimali. E' consigliabile eseguire l'algoritmo più volte e di scegliere la soluzione con lo scatter intra-cluster minore.
- Molte dimensioni o dataset grandi aumentano la complessità. Il risultato dipende dalla misura di distanza scelta, che a volte va definita a mano.
- Il vantaggio è la semplicità di implementazione.
#### 2) Qual è lo scopo dell’algoritmo k-NN. Quali funzioni target utilizza nel caso base e nelle estensioni

K-NN è un algoritmo di apprendimento supervisionato non parametrico applicabile sia a task di classificazione che di regressione.
Viene detto di tipo "lazy" perchè memorizza la posizione di ciascun punto dato, è particolarmente efficace in casi in cui la funzione target sia particolarmente complessa, tuttavia non è un algoritmo efficiente.
Dato un nuovo dato, *K-NN effettua una previsione sulla base delle etichette dei $K$ punti dati vicini, più vicini a quello nuovo*.
I $K$ vicini sono determinati utilizzando varie misure di distanza, la più comune è quella euclidea.
Nel caso base le funzioni target di K-NN sono:
- *classificazione*: *l'etichetta più frequente* nei $K$ vicini viene assegnata al nuovo punto
- *regressione*: si *calcola la media* dei valori dei $K$ vicini e questo valore viene associato al nuovo punto

Tra le estensioni di K-NN troviamo le varianti con pesatura valide sia per classificazione che regressione, in cui a ciascun vicino viene *associato un peso* e le nuove etichette vengono assegnate tenendo conto anche del valore dei pesi associati a ciascun punto.

#### 3) Cos’è la curse of dimensionality relativamente a k-NN. Quali soluzioni vengono adottate

k-NN considera tutti gli attributi degli esempi (anziché considerare solo gli attributi più rilevanti). Se su un elevato numero di attributi, solo alcuni sono davvero rilevanti, istanze che hanno valori simili sugli attributi **rilevanti** possono essere classificate diversamente per via di tutti gli altri attributi **non rilevanti**. Questo fenomeno è appunto chiamato **curse of dimensionality**.

Una possibile soluzione è pesare ogni attributo diversamente, quando si calcola la distanza tra due istanze. Questo equivale al variare la lunghezza degli assi nello spazio euclideo di un valore costante pari a $w_j$, accorciando gli assi degli attributi meno rilevanti ed allungando quelli degli attributi più rilevanti.  $w_1, ..., w_n$ sono scelti mediante *cross-validation*.

Un'altra soluzione è quella di porre alcuni pesi $w_j$ pari a 0. In questo modo si annulla completamente il contributo di alcuni attributi. 

A causa della **curse of dimensionality** k-NN è più incline all'overfitting.

#### 4) Disegnare un grafico di un algoritmo basato sulle istanze per $k=5$ e $k=3$

![[Pasted image 20261205162759.png|657]]

Con l'algoritmo k-NN i risultati di classificazione sarebbero i seguenti:
- **k=3**: i vicini del punto da classificare sono **+ , - , - ,** quindi vince **-** con 2 voti contro 1
- **k=5**: i vicini sono **+ , - , - , + , + ,** quindi vince **+** con 3 voti contro 1

Con k basso ( 1 o 3) il modello è più sensibile al rumore. Ha varianza alta e bias basso, e rischia l'overfitting.
Con k alto la previsione è meno sensibile ai singoli punti. Ha bias più alto e varianza minore, e rischia l'underfitting.
Conviene scegliere k dispari per evitare i pareggi nel voto.


### $\textcolor{red}{\textbf{PDF 10 – SVM}}$

#### 1) Cosa sono le Support Vector Machine e come funzionano

Le SVM sono un tipo di algoritmo di machine learning *supervisionato* utilizzabili per *classificazione* e *regressione*, che fanno parte dei *modelli geometrici*.
Lo scopo delle SVM è di trovare un *separatore* (decision boundry) che *meglio separi le classi* nel grafico. 
Quando si ha a che fare con uno spazio bidimensionale il separatore è una retta, nel caso di spazi a dimensioni maggiori si parla di iperpiano.
*Maggiore è la distanza* tra il separatore e i punti dati più vicini (chiamati vettori di supporto), *migliore sarà la separazione*, questa distanza si chiama *margine*.
Si può distinguere tra *Hard Margin*, quando non si ammettono errori nella ricerca del separatore, e *Soft Margin*, quando vogliamo ammettere una certa tolleranza agli errori.
La tolleranza può essere controllata da un *iperparametro di regolarizzazione* $C$ il cui valore determina la quantità di errori ammessi, maggiore è il valore e minore sarà la tolleranza.
Le SVM fanno uso di *kernel function* per trovare separatori lineari anche quando la relazione tra i dati non è lineare.
Le kernel function trasformano, *scalano i dati* dallo spazio di dimensioni di partenza in uno *spazio di dimensioni maggiori*, senza tuttavia mappare realmente i dati nel nuovo spazio ma calcolandone solo i prodotti scalari guadagnando in efficienza.
Esistono vari tipi di di kernel function a seconda delle relazioni nei dati e dal risultato che si vuole ottenere, es. funzioni polinomiali, sigmoidi o radiali. 
In generale SVM sono algoritmi *potenti* ed *efficaci*, tuttavia possono soffrire di *problematiche come curse of dimensionality* e dipendono molto dalla *qualità dei dati*.
#### 2) Perché l’SVM è considerato un metodo kernel

L'SVM è considerato un metodo **kernel** perché nel suo problema di ottimizzazione e nella sua funzione di decisione i dati compaiono solo attraverso prodotti scalari. Questi prodotti si possono sostituire con una funzione kernel, che calcola il prodotto scalare in uno spazio di feature a dimensione più alta senza costruirlo esplicitamente.

L'SVM lineare usa l'ipotesi $h(\textbf{x})=\textbf{w}^T\textbf{x}+b$ e cerca l'iperpiano a margine massimo. Nella forma duale si risolve il problema:
$$
\max_{\boldsymbol{\alpha}} \sum_{i} \alpha_i - \frac{1}{2} \sum_{i,j} \alpha_i \alpha_j y_i y_j \mathbf{x}_i^T \mathbf{x}_j
$$
con vincoli $\sum_{i} \alpha_i y_i = 0 \quad \text{e} \quad 0 \leq \alpha_i \leq C$.

La classificazione di un nuovo punto avviene con:
$$
f(\mathbf{x}) = \sum_{i} \alpha_i y_i \mathbf{x}_i^T \mathbf{x} + b.
$$
Gli esempi con $\alpha_i \neq 0$ sono i support vector.
 
#### 3) Spiega il concetto di funzioni kernel e come vengono utilizzate negli SVM per classificare dati non linearmente separabili

Le funzioni kernel sono tecniche utilizzate per *trasformare* i dati da uno *spazio di dimensioni di partenza* ad uno *spazio di dimensioni maggiori*, senza che sia necessario mappare o calcolare le coordinate dei punti nel nuovo spazio.

Se i dati non sono separabili da un iperpiano, si può mappare lo spazio di input in uno spazio di feature di dimensione maggiore:
$$
\Phi : \mathbf{x} \rightarrow \varphi(\mathbf{x}).
$$
Nel nuovo spazio il training set può diventare linearmente separabile. Il classificatore è un iperpiano nello spazio trasformato, ma risulta non lineare nello spazio originale.

Calcolare esplicitamente $\varphi(\mathbf{x})$ può però essere molto costoso, perché lo spazio di feature ha dimensione elevata e può essere infinito. Il **kernel trick** evita questo passaggio. Poiché i dati compaiono solo nei prodotti scalari, basta una funzione:
$$
K(\mathbf{x}_i, \mathbf{x}_j) = \varphi(\mathbf{x}_i)^T \varphi(\mathbf{x}_j).
$$
Una funzione kernel equivale quindi a un prodotto scalare in qualche spazio di feature e permette di lavorare lì senza calcolare le coordinate.

Nel caso non lineare le equazioni diventano:
$$
\begin{aligned}
\max_{\boldsymbol{\alpha}} \sum_{i} \alpha_i - \frac{1}{2} \sum_{i,j} \alpha_i \alpha_j y_i y_j K(\mathbf{x}_i, \mathbf{x}_j) \\[10pt]
f(\mathbf{x}) = \sum_{i} \alpha_i y_i K(\mathbf{x}_i, \mathbf{x}) + b.
\end{aligned}
$$
Gli algoritmi che trovano gli $\alpha_i$ restano gli stessi.



### $\textcolor{red}{\textbf{PDF 11 – Unsupervised learning – clustering}}$

#### 1) Dare la definizione di clustering, clustering predittivo, clustering descrittivo e distance-based clustering

##### 1. Definizione di clustering:
Il **clustering** è un'attività di apprendimento non supervisionato che consiste nell'individuare gruppi, detti *cluster*, di istanze simili tra loro. Partendo soltanto dai vettori delle caratteristiche:
$$\textbf{x}_1, \textbf{x}_2, ..., \textbf{x}_n$$
senza avere a disposizione le corrispondenti etichette corrette. Lo scopo è estrarre informazioni sintetiche dai dati, per esempio individuando sottoinsiemi di elementi simili.

La differenza rispetto alla classificazione supervisionata è quindi che non si parte da esempi con classi già note, ma si cerca una struttura nei dati forniti.

##### 2. Descriptive clustering:
Il clustering ha uno scopo descrittivo quando viene utilizzato per scoprire e comprendere la struttura dei dati, mettendo in evidenza gruppi di istanze simili.

In questo caso, dunque, il risultato di interesse è la suddivisione dei dati in gruppi: serve a descrivere ciò che è presente nel dataset, non principalmente a prevedere un target per nuove istanze.

Il **descriptive clustering** mappa una funzione $g : D \rightarrow C$, con $D \subseteq \mathcal{X}$ in un dominio comprendente solo i dati dati. Non è in grado di generalizzare a nuove istanze.
##### 3. Predictive Clustering:
Il *predictive clustering* è definito come apprendimento non supervisionato di un modello predittivo: si raggruppano i dati con l'intenzione di utilizzare i cluster per assegnare etichette di classe ai nuovi dati.

Il **predictive clustering** mappa una funzione $g : \mathcal{X} \rightarrow C$ in un dominio che è l'intero spazio delle istanze. E' in grado di generalizzare a istanze nuove.

La distinzione rispetto al clustering descrittivo riguarda quindi lo scopo con cui si usano i gruppi ottenuti:
$$
\begin{array}{ll}
\textbf{Uso del clustering} & \textbf{Obiettivo} \\
\hline
\text{Descrittivo} & \text{Individuare gruppi per descrivere e comprendere la struttura dei dati.} \\
\text{Predittivo}  & \text{Utilizzare i gruppi individuati per assegnare un'etichetta a nuove istanze.}
\end{array}
$$
##### 4. Distance-based clustering
Un algoritmo distance-based valuta la similarità, o più comodamente la distanza, tra le istanze. Mette istanze simili nello stesso cluster e istanze dissimili in cluster diversi.

La maggior parte di questi metodi richiede di poter definire un "centro di massa" o esemplare per un insieme arbitrario di istanze. L'esemplare è scelto in modo da minimizzare una quantità legata alla distanza su tutte le istanze dell'insieme, detta **scatter**. Un buon clustering è quello in cui lo scatter sommato sui cluster, il *within-cluster scatter*, è molto più piccolo dello scatter dell'intero dataset.

Il problema diventa trovare una partizione $D = D1 \cup ... \cup D_K$ che minimizzi il within-cluster scatter. Le slide indicano due difficoltà:
1. Esiste una soluzione banale: con $K = |D|$ ogni cluster ha una sola istanza e scatter zero. E' l'equivalente clustering dell'overfitting. Si può penalizzare un $K$ grande, ma di solito si assume di poter indovinare $K$.
2. Con $K$ fissato, il problema è NP-hard per dataset grandi, quindi non si può risolvere in modo efficiente.

Per la seconda difficoltà ci sono due strade: un approccio euristico, che trova una soluzione abbastanza buona invece della migliore possibile, oppure un clustering *soft*, in cui ogni istanza ha un grado di appartenenza a più cluster. La maggior parte degli algoritmi segue la via euristica, compreso il k-means. Il soft clustering si affronta con Expectation-Maximisation o con la decomposizione di matrici.

##### Misure di distanza
Con feature numeriche $(\mathcal{X}=\mathbb{R}^d)$ la misura più ovvia è la distanza euclidea, che è il caso $p=2$ della metrica di Minkowski. Ha valori in $[0, +\infty)$. Per le feature non numeriche esistono altre scelte.

##### Il k-means come esempio
Il k-means è presentato come clustering predictive esclusivo. Impara un modello dai dati di training e può poi assegnare nuovi dati ai cluster. Trova $k$ cluster e un'assegnazione dei punti che minimizza la somma dei quadrati entro i cluster (within-cluster sum of squares). Il centro di ogni cluster è il centroide, cioè la media.

La qualità si valuta con la SSE (*Sum of Squared Error*), la somma dei quadrati delle differenze tra ogni osservazione e la media del suo cluster. Una SSE più bassa indica quanti punti vicini ai centroidi, quindi un buon clustering.

##### Risposta sintetica 1
Il clustering è un apprendimento non supervisionato che impara una nuova etichettatura da dati senza etichette: un clusterer è una mappa $g:\mathcal X\to C$ verso nuove etichette, i cluster. È predictive se il dominio è l'intero spazio delle istanze e quindi generalizza a istanze nuove; è descriptive se il dominio è solo il dataset $D$, cioè una partizione dei dati dati. Il distance-based clustering usa la distanza (per esempio euclidea) per mettere istanze simili nello stesso cluster, cercando una partizione che minimizzi il within-cluster scatter rispetto a un centro o esemplare. Il problema ha una soluzione banale con $K=|D|$ ed è NP-hard per $K$ fissato, quindi si usano euristiche come il k-means, che minimizza la somma dei quadrati entro i cluster, oppure il soft clustering.

##### Risposta sintetica 2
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
#### 2) Qual è lo scopo di k-means. Qual è la formula della funzione obiettivo. Come si scelgono i centri iniziali

K-means è un algoritmo di Clustering, in particolare di clustering esclusivo e si basa sul principio che un *punto può appartenere ad uno e un solo cluster*.
Come tutti gli algoritmi di Distance-Based Clustering l'intuizione alla base è che *dati vicini nello spazio saranno simili*.
Vengono impiegate delle *misure di distanza* per effettuare e misurare la qualità del raggruppamento dei dati ed è spesso usato in contesti di cluster predittivo.
- Una volta scelto il numero di $K$ cluster che si vogliono ottenere, l'algoritmo comincia con un raggruppamento random.
- Viene calcolata la media dei punti per ciascun cluster e con questo valore vengono aggiornati i centroidi dei $K$ cluster (riduzione della varianza).
- Il procedimento si ripete in maniera iterativa fino a covergenza, ovvero fino a quando i cluster non cambiano più o variano di poco.

La funzione obiettivo è la *SSE (Sum Squared Error)* seguente $$\sum_i^k (\widehat{y_k}-y_k)^2$$I centroidi iniziali possono essere scelti secondo varie strategie tra cui:
- scegliere $K$ random all'interno del dataset
- utilizzare un algoritmo di clustering gerarchico per ottenere una suddivisione iniziale in $K$ cluster
- eseguire K-means più volte con centroidi casuali e scegliere poi i centroidi iniziali che hanno dato i risultati migliori
#### 3) Descrivi il clustering k-means e spiega come funziona l’algoritmo

K-means è un algoritmo di clustering che fa parte della famiglia *distance-based*, ovvero che basano il *raggruppamento su misure di prossimità* e similarità dei dati, calcolate tramite misure di distanza.
L'intuizione alla base è che *punti dati simili siano vicini nello spazio*.
K-means è un algoritmo di *clustering esclusivo*, cioè *un punto può appartenere ad uno e un solo cluster*.
Il funzionamento è il seguente:
1. Dopo aver determinato il valore di $k$ (numero di cluster) e la posizione dei centroidi iniziali (tipicamente inizializzata a random) si generano i primi cluster.
2. Sulla base della *media dei punti* per ciascun cluster vengono *aggiornate le posizioni dei $k$ centroidi* (riduzione della varianza).
3. Il procedimento si *ripete fino a convergenza* o fino a quando i centroidi variano di poco.

K-means è un algoritmo *versatile* ed *efficace*, tuttavia la qualità dei cluster dipende molto dalla *qualità dei dati* e dalla *scelta dei centroidi iniziali*.
#### 4) Quali sono pro e contro di k-means e qual è la metrica di bontà dell’algoritmo

K-means è un clustering esclusivo e predittivo. Dato un insieme di osservazioni $(x_1,...,x_n)$, ciascuna un vettore reale $d$-dimensionale, trova $k$ cluster (con $k \leqslant n$ ). Assegna i punti ai cluster in modo da minimizzare la *within-cluster sum of square* (varianza). Il centro dei cluster è il centroide, cioè la media.

L'algoritmo alterna due passi:
- assegna ogni istanza al cluster con il centro più vicino (regola del centroide più vicino);
- ricalcola i centroidi come media dei punti assegnati

Si ferma quando le istanze restano negli stessi cluster in due iterazioni successive. Una iterazione non può mai aumentare la within-cluster scatter, quindi l'algoritmo raggiunge un punto stazionario.
##### PRO
- E' facile da implementare.
- Essendo predittivo, il modello appreso può assegnare ai cluster anche nuovi dati.
##### Contro
- Il problema è NP-completo, quindi non esiste una soluzione efficiente per il minimo globale. Serve un algoritmo euristico.
- Converge a un punto stazionario in tempo finito, ma non c'è garanzia che sia il minimo globale né quanto disti. Anche il dataset più semplice ha molti punti stazionari.
- Una cattiva inizializzazione dei centroidi può dare una soluzione subottimale. In pratica conviene eseguire l'algoritmo più volte e scegliere la soluzione con la within-cluster scatter minore.
- Molte dimensioni e/o dataset grandi aumentano la complessità temporale.
- Se non esiste una distanza ovvia, bisogna definirla, e non è sempre facile, soprattutto in spazi multidimensionali. Le prestazioni dipendono dalla misura di distanza scelta.
- Il numero di cluster k va fissato a priori.
##### SSE (Sum of Squared Error)
E' la somma delle differenze al quadrato tra ogni osservazione $x$ del cluster $S_i$ e la media $u_i$ del cluster, cioè il centroide. 

Una **SSE** più bassa significa che i punti sono vicini ai loro centroidi, quindi il clustering è buono.

Poiché K-means converge a punti stazionari che possono essere subottimali, è consigliato eseguire l'algoritmo più volte e di scegliere la soluzione con la within-cluster scatter minore. In pratica la SSE serve a confrontare le soluzioni ottenute con inizializzazioni diverse.
#### 5) Descrivi il clustering gerarchico e spiega come funziona l’algoritmo

Il clustering gerarchico è una categoria di clustering che crea una *gerarchia di raggruppamenti* dalla forma ad albero.
Può essere diviso in agglomerative e divisive clustering in base alla strategia addottata.
*Agglomerative Clustering* (bottom-up) è la stategia più utilizzata e si basa nel *raggruppare i singoli punto dati in cluster*, in base a varie misure di distanza, fino al raggiungimento di un cluster unico.
*Divisive Clustering* (top-down) invece funziona in maniera inversa e partendo da un unico cluster cerca di *creare gruppi più piccoli fino al raggiungimento dei singoli punti*.
Nel caso della strategia più comune, questo è il funzionamento:
1. si creano cluster partendo dai singoli punti.
2. in base alla misura di distanza scelta (es. single linkage, complete linkage, average linkage, centroid linkage) si *raggruppano i singoli punti in cluster via via più grandi*.
3. il procedimento si ripete fino all'ottenimento di un *singolo cluster che comprenda tutti i punti iniziali*.

Il clustering gerarchico è una tecnica utile se si vogliono scoprire relazioni tra i dati, inoltre data la forma simile ad un albero (dendrogramma) del *raggruppamento risulta facilmente interpretabile*, tuttavia le prestazioni dipendono molto dalla *qualità dei dati* e dalle *misure di distanza scelte*, oltre che dalla *quantità dei dati*.
#### 6) Descrivi GMM e spiega come funziona l’algoritmo

GMM è un algoritmo di *clustering probabilistico* in cui ciascun punto può appartenere a *più cluster con un valore di probabilità*.
in particolare GMM assume una *distribuzione Gaussiana* tra i dati, pertanto i raggruppamenti sono determinati in base ai parametri della distribuzione.
Il funzionamento si divide in due fasi principali expectation e massimization:
1. inizialmente dopo aver determinato il valore di $k$ i *parametri della distribuzione vengono inizializzati random*.
2. *E-step*: l'*appartenenza dei punti* ai singoli cluster viene determinata in base ai *valori dei parametri*.
3. *M-step*: in base all'assegnamento dei punti ai vari cluster si *ricalcolano i parametri* della distribuzione.
4. il procedimento si ripete fino al raggiungere della *convergenza* o fino al raggiungimento di un *numero massimo di iterazioni*.

GMM risulta essere un algoritmo *potente* e *versatile*, tuttavia può essere computazionalmente *costoso* e *complesso* e i risultati possono dipendere dai *valori iniziali dei parametri della distribuzione*.
#### 7) Descrivi il clustering Fuzzy C-means e spiega come funziona l'algoritmo

Fuzzy C-means è un algoritmo di clustering appartenente alla categoria di *overlapping clustering*, in cui *più punti possono appartenere a più cluster* sulla base di un *grado di appartenenza* (degree of membership) associato a ciascun punto.
Il grado di appartenenza *varia da 0 a 1* e la somma dei gradi di appartenenza di tutti i punti uguali deve essere pari a 1.
Il funzionamento è il seguente:
1. dopo aver determinato il valore di $k$ si *inizializzano i primi cluster*, e si assegnano i gradi di appartenenza.
2. Si calcola la *vicinanza di ciascun punto al centro* e si *ricalcolano i cluster* aggiornando anche i gradi di appartenenza.
3. il processo termina al raggiungimento della *convergenza* o fino al raggiungimento del numero massimo di iterazioni.

### $\textcolor{red}{\textbf{PDF 12 – Data mining}}$

#### 1) Cos’è il KDD. Dare la definizione presente in letteratura, spiegare tutti i termini e descrivere le fasi del processo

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
#### 2) Descrivere il processo di KDD e le sue fasi

##### **Che cos'è il KDD**
Il KDD (*Knowledge Discovery in Database*) è il processo non banale di identificare pattern validi, nuovi, potenzialmente utili e comprensibili nei dati. 
- Dati: un insieme di record $F$ in un database.
- Pattern: un'espressione $E$ in un linguaggio $L$ che descrive fatti di un sottoinsieme $F_E$ di $F$. E' un pattern se è più semplice dell'elenco dei fatti $F_E$.
- Non banale: richiede una forma di ricerca o inferenza, non il calcolo di una quantità predefinita.
- Valido: applicabile a nuovi dati.
- Nuovo: non già noto.
- Potenzialmente utile: può portare ad azioni utili.
- Comprensibile: leggibile da una persona, per capire i dati sottostanti.

Il data mining è un passo del KDD. E' l'applicazione di algoritmi che estraggono pattern $E$ da $F$ entro limiti accettabili di tempo di calcolo. Lo spazio dei possibili pattern è spesso infinito, quindi serve una ricerca automatizzata.

##### **Le fasi del processo**
1. Comprensione del dominio applicativo, della conoscenza a priori rilevante e degli obiettivi dell'utente finale.
2. Consolidamento dei dati
3. Selezione del preprocessing
4. Scelta del task di data mining, per esempio il clustering
5. Scelta dell'algoritmo di data minig
6. Data mining: applicazione dell'algoritmo
7. Interpretazione e valutazione dei pattern, con possibile ritorno alle fasi da 1 a 6 per ulteriori iterazioni
8. Consolidamento della conoscenza scoperta: inserirla in un sistema o in un documento da mostrare all'utente, risolvendo anche eventuali conflitti con conoscenze precedenti

##### **Le fasi preparatorie in dettaglio**
**Consolidamento**. I dati provenienti da fonti eterogenee, come DBMS relazionali, file piatti e DBMS legacy, vengono riuniti e puliti in repository consolidati, per esempio un data warehouse.

**Selezione e preprocessing**.
- selezionare un campione di record, se non si può usare l'intero database;
- ridurre la dimensionalità degli attributi, eliminando quelli ridondanti o correlati e combinandone altri con somma, prodotto, differenza
- ridurre i domini degli attributi, raggruppando valori discreti e quantizzando quelli continui
- scegliere come trattare i valori nulli: eliminarli, stimarli o non trattarli
- rimuovere outlier e rumore

**Trasformazione**. Comprende la normalizzazione dei valori, per esempio per portare gli input di una rete neurale tra 0 e 1 oppure tra -1 e 1, e la codifica dei dati in una rappresentazione adatta allo strumento di data mining scelto.

##### **Caratteristiche del processo**
Il KDD è **iterativo**, perché i passi possono essere ripetuti, e **interattivo**, perché richiede l'intervento dell'analista in molte decisioni e nella scelta dei vincoli da imporre agli algoritmi.

Il 50-70% dello sforzo è dedicato alla selezione e al processing dei dati, e la qualità dei risultati dipende direttamente dalla qualità dei dati.

I due obiettivi di data mining sono clustering, che scopre i sottogruppi di dati simili tra loro, e la scoperta di regole associative, che descrivono regolarità nei dati. Alcune applicazioni sono: marketing, analisi del rischio e il rilevamento di frodi.

**Esempio**
Un'azienda vuole contrastare l'infedeltà dei clienti in un mercato competitivo. Con un database di scelte e profili dei clienti, si analizzano i comportamenti degli ex clienti per individuare le caratteristiche di chi cambia prodotto e di chi resta fedele. Poi si identificano i clienti attuali a rischio, per riservare loro un trattamento speciale.

##### Risposta sintetica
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

#### 3) Cosa sono le regole di associazione e come vengono utilizzate nel data mining

Le *regole associative rappresentano relazioni tra elementi* (itemset) nei dati, sono del tipo $A \to B$ dove $A \cap B = \emptyset$.
Si basano sull'idea che *eventi che avvengono spesso assieme sono in relazione* tra di loro.
Le regole vengono scoperte tramite l'*applicazione di algoritmi di data mining* (es. APRIORI), con lo scopo di essere applicate per *ottenere benefici e vantaggi* o *comprendere meglio il problema* che si sta analizzando.
Ciascuna regola una volta scoperta può essere *valutata* tramite l'utilizzo di metriche come *Support* e *Confidence*, spesso applicate assieme ad una soglia minima di riferimento al di sotto della quale le regole vengono scartate.
#### 4) Dare la definizione di regola associativa e fornire un esempio reale. Descrivere il problema di scoperta delle regole associative

Una regola associativa rappresenta la *relazione tra due elementi in un insieme di dati*, è della forma $A \to B$ dove $A \cap B = \emptyset$, e si basano sul principio che e*venti che compaiono spesso assieme sono in relazione tra di loro*.
$A$ e $B$ si chiamano itemset.
Un esempio di regola associativa è il seguente: `se un cliente acquista uova e latte allora è probabile che acquisti del pane`.
La scoperta di regole associative può essere guidata dall'applicazione di *algoritmi di Data Mining come APRIORI*, a seconda dei dati a disposizione e dei risultati che si vogliono ottenere è anche necessario utilizzare delle metriche appropriate come *Support* e *Confidence* per valutare i risultati ottenuti.
#### 5) Cos’è il supporto e la confidence-fiducia nelle regole di associazione. Come vengono usati per identificare regole significative

##### **Che cosa sono le regole associative**
Una regola associativa descrive correlazioni tra eventi, cioè coppie attributo-valore, e può essere vista come una regola probabilistica. Due eventi sono correlati quando vengono osservati spesso insieme.

Ha la forma $X \Rightarrow Y$ dove $X$ e $Y$ sono insiemi disgiunti di eventi $(X \cap Y = \emptyset).$ Nel database di un supermercato descrive quali oggetti vengono comprati spesso insieme, per esempio $panettone \Rightarrow spumant$

I termini utilizzati sono i seguenti:
- Item: una lettera attributo = valore, come `Outlook=rainy`.
- Itemset: un insieme di item; un $k$-itemset ne contiene $k$
- Transazione $T$: un insieme di item, per esempio `{Outlook=rainy, Temp=cool, Humidity=normal, Windy=T, Play=N}`.
- Una transazione contiene un itemset $X$ se $X  \subseteq T$ 
Alcuni esempi di regole estratte dal dataset PlayTennis sono `Outlook=overcast ⇒ Play=Y` e `Windy=F ∧ Play=N ⇒ Outlook=sunny ∧ Humidity=high`.

##### **Support**
Il support di un itemset $X$ è la frazione di transazioni del database $D$ che lo contengono:
$$
\text{support}(X) = \frac{\text{\# transazioni contenenti } X}{\text{\# transazioni totali}}.
$$
E' quindi la frequenza relativa dell'itemset nel dataset.

Il Support di una regola $X \Rightarrow Y$ è il support dell'unione:
$$s(X \Rightarrow Y) = \text{support}(X \cup Y).$$
Esempio dalle slide: $s(\text{Outlook}=\text{overcast}\Rightarrow\text{Play}=Y)=4/14=0,286$.

Il valoee va da 0 a 1. Un valore alto indica che la regola riguarda una grossa parte del database; per questo il support è anche chiamato copertura.

##### **Confidence**
La confidence di $X \Rightarrow Y$ è la frazione di transazioni che contengono anche $Y$ tra quelle che contengono $X$:
$$c(X \Rightarrow Y) = \frac{s(X \cup Y)}{s(X)}$$
Stima la probabilità condizionata $P(Y|X)$. Esempio: $c(\text{Outlook}=\text{overcast} \Rightarrow \text{Play} = Y) = 4/4 = 1$

Va da 0 a 1. Un valore alto significa che, se l'antecedente X è presente, è molto probabile che ci sia anche il conseguente $Y$. Entrambe le misure possono essere espresse in percentuale.

Esempio: La regola $i_1 \land i_2 \Rightarrow i_3$ ha confidence 90% se, tra chi ha comprato $i_1$ e $i_2$, il 90% ha comprato anche $i_3$. Ha support 20% se il 20% di tutte le transazioni contiene $i_1, i_2$ e $i_3$. Il support dice quanto spesso la regola si applica, la confidence quanto è affidabile quando si applica.

##### **Come si scoprono le regole**
L'utente fissa un support minimo (*minisup*) e una confidence minima (*miniconf*). Si cercano tutte le regole che li superano, in due sottoproblemi:
1. Trovare tutti gli itemset frequenti, cioè con support almeno *minisup*. Lo risolve l'agoritmo APRIORI
2. Generare da ciascun itemset frequente le regole con confidence almeno *miniconf*.

Per il secondo passo, dato un itemset frequente A, si considerano i suoi sottoinsiemi non vuoti $X_i$ e si genera $X_i \Rightarrow (A-X_i)$ solo se la confidence è almeno *miniconf*. Con $A = \{1,3\}: \{1\} \Rightarrow \{3\}$ ha confidence $2/3 \approx 0,66$ e $\{3\} \Rightarrow \{1\}$ ha confidence $2/2 = 1$; con *minconf* $=0,5$ entrambe sono valide.

Il suppor ha una proprietà usata da APRIORI. Se $X_2 \subset X_1$, allora $\text{support}(X_1) \le \text{support}(X_2)$: se un itemset non è frequente, nessun suo sovrainsieme lo è. Il contrario non vale, perché un itemset può avere tutti i sottoinsiemi frequenti senza essere frequente.

##### Risposta sintetica
Support e Confidence sono due *metriche per la valutazione* di regole associative.
Il supporto misura l'*importanza di una regola sul totale delle transazioni*, è calcolata come segue $$support = \frac{freq(A,B)}{N}$$
La fiducia misura la *forza della relazione tra due elementi di una regola*, è calcolata come segue $$confidence = \frac{freq(A,B)}{freq(A)}$$
Entrambe queste misure vengono spesso confrontate con un *valore di soglia minimo* determinato in precedenza, al di sotto del quale *le regole che non superano la soglia vengono scartate*.
Il valore di soglia è determinato in base a quante regole vogliamo ottenere e all'importanza delle stesse.

#### 6) Descrivi l’algoritmo APRIORI e i suoi vantaggi e svantaggi
##### 1. Cos'è APRIORI
APRIORI è il primo algoritmo per scoprire regole associative. Serve a risolvere il primo dei due sottoproblemi della scoperta di regole: trovare tutti gli itemset con support almeno pari al minimo (*minisup*). Dagli itemset frequenti si generano poi le regole con confidence almeno pari a *miniconf*. 

Si basa sulla proprietà del support: se un itemset ha support sotto *minisup*, tutti i suoi sovrainsiemi lo avranno sotto la soglia  e si possono ignorare.

##### 2. Funzionamento
E' un algoritmo iterativo che parte dagli itemset più piccoli, quelli con un solo item. Scandisce il database per vedere quali sono frequenti, poi costruisce gli itemset frequenti di dimensione $k$ a partire da quelli di dimensione $k-1$. Ad ogni passo si tengono solo gli itemset frequenti.

$L_k$ è l'insieme dei $k$-itemset frequenti, $C_k$ l'insieme dei candidati. Le iterazioni sono:
1. Con $k=1$ ogni itemset è un candidato; si contano le occorrenze e si ottiene $L_1$ con quelli che raggiungono *minisup*
2. Con $k=2$ si generano candidati $C_2$ combinando a coppie gli item di $L_1$ (*join*)
3. I candidati si eliminano (*pruning*) o si mantengono in base a *minisup*
4. Ci si ferma quando $C_k$ è vuoto; gli itemset più frequenti sono quelli di $L_{k-1}$ 

###### Join e pruning
Nel passo di *join* gli item sono ordinati. Un $k$-itemset nasce unendo due ($k-1$)-itemset frequenti che hanno uguali i primi $k-2$ elementi. Se $L_2 = \{\{2,3\},\{2,4\},\{2,5\}\}$, i candidati sono $C_3 = \{\{2,3,4\},\{2,3,5\},\{2,4,5\}\}$ .

Nel passo di *pruning* si elimina da $C_k$ ogni candidato che ha almeno un sottoinsieme di $k-1$ elementi non frequente, cioè non presente in $L_{k-1}$. 

###### Dalle frequenze alle regole
Per ogni itemset frequente $A$ si considerano i sottoinsiemi non vuoti di $X_i$ e si genera $X_i \Rightarrow (A-X_i)$ se la confidence è almeno *minconf*. Con $A = \{1,3\}$, la regola $\{1\} \Rightarrow \{3\}$ ha confidence $2/3$ e $\{3\} \Rightarrow \{1\}$ ha confidence $1$: entrambe superano $0{,}5$.

##### 3. Vantaggi
- E' facile da capire
- I passi di join e pruning sono semplici da implementare, anche su itemset grandi in database grandi

##### 4. Svantaggi
- Richiede molto calcolo se gli itemset sono molto grandi
- Deve scandire l'intero database: la generazione degli itemset richiede un passaggio per ogni dimensione di itemset, con conteggio degli item e memorizzazione dei sopravvissuti in una tabella hash
- La generazione delle regole richiede più test, perché per ogni sottoinsieme dell'itemset si valuta l'effetto di metterlo a destra, lasciando il resto come antecedente
Altre osservazioni:
- Il costo dipende molto dal support minimo scelto: se è molto basso, il calcolo aumenta. La confidence influisce meno, perché non cambia il numero di passaggi sul dataset
- Se il dataset è troppo grande per la memoria e sta su disco, si possono ridurre i passaggi controllando insieme itemset di due dimensioni consecutive
- Per ottenere un certo numero di regole, per esempio 50, con la massima copertura a una confidence minima prefissata, si parte da un support alto e lo si riduce rieseguendo l'intero algoritmo ogni volta
