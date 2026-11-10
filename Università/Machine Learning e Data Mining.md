Gli algoritmi di Machine Learning estraggono da questi dati strutture di conoscenza esplicite, chiamate "modelli".

![[Pasted image 20260923120341.png]]

![[Pasted image 20260923120533.png]]

I 3 ingredienti principali del Machine Learning (ML) sono:

- **Task** (Compiti)
    
- **Modelli**
    
- **Feature** (Caratteristiche/Attributi)
    
- I task sono affrontati dai modelli, mentre i problemi di apprendimento sono risolti da algoritmi di apprendimento che producono modelli.
    
- Il machine learning si occupa di utilizzare le giuste feature per costruire i modelli giusti che portano a termine i task giusti.
    

### Vocabolario del Machine Learning

- **Data point/Esempio**: una singola informazione $x$ all'interno del dataset.
    
    - Sinonimi: input, osservazione, istanza, elemento, riga, record.
        
- **Feature**: insieme di attributi, spesso rappresentati come un vettore $x$, associati a un esempio.
    
    - Sinonimi: predittori, input, variabili indipendenti, attributi.
        
    - Il numero di attributi è $d$: un oggetto $x$ descritto da longitudine, latitudine e altitudine appartiene a $\mathbb{R}^3$ ($d = 3$).
        
- **Dataset**: l'intera raccolta di data point.
    
- **Etichetta (Label)**: una categoria assegnata agli esempi (non sempre disponibile!).
    
    - Sinonimi: classe, risposta, $y$, output, variabile dipendente, target.
        

### Task di Machine Learning

I task di machine learning più comuni sono predittivi, nel senso che riguardano la previsione di una variabile target a partire dalle feature.

> Ø _Cosa possiamo prevedere di questo fenomeno?_

I task descrittivi si occupano di sfruttare la struttura sottostante nei dati.

> Ø _Come possiamo descrivere/comprendere questo fenomeno in un modo nuovo?_

|                       | Predictive model           | Descriptive model                                     |
| --------------------- | -------------------------- | ----------------------------------------------------- |
| Supervised learning   | classification, regression | subgroup discovery                                    |
| Unsupervised learning | predictive clustering      | descriptive clustering,<br>association rule discovery |
**Tabella**: Una panoramica dei diversi contesti di machine learning. Le righe indicano se i dati di addestramento sono etichettati con una variabile target, mentre le colonne indicano se i modelli appresi vengono utilizzati per prevedere una variabile target o piuttosto per descrivere i dati forniti.

### Apprendimento Supervisionato (Supervised Learning)

- Il contesto più comune è l'apprendimento supervisionato di modelli predittivi – di fatto, è ciò che si intende abitualmente quando si parla di apprendimento supervisionato.
    
- I task tipici sono la classificazione e la regressione.
    
- **Scoperta di sottogruppi (Subgroup discovery)**: utilizza dati di addestramento etichettati per costruire un modello descrittivo che non è destinato principalmente a prevedere la variabile target, ma identifica invece sottoinsiemi di dati che si comportano in modo diverso rispetto al target. Solitamente estrae un insieme di relazioni (denominate sottogruppi) tra gli attributi di un dataset rispetto alla variabile target.
    

### Apprendimento Non Supervisionato (Unsupervised Learning)

- I modelli descrittivi possono naturalmente essere appresi in un contesto non supervisionato (clustering, scoperta di regole di associazione e decomposizione di matrici). Questo è spesso il contesto implicito quando si parla di apprendimento non supervisionato.
    
- **Clustering predittivo**: apprendimento non supervisionato di un modello predittivo in cui raggruppiamo i dati con l'intento di utilizzare i cluster per assegnare etichette di classe a nuovi dati.
    

![[Pasted image 20260923121354.png]]

### Apprendimento Supervisionato (Dettagli)

- Conosciamo le coppie (input, output corretto) negli esempi forniti (dati di input).
    
- Per ogni esempio $i$, il suo vettore di feature $\mathbf{x}_i$ è accompagnato dal corrispondente valore $y$: $(\mathbf{x}_i, y_i)$.
    
- L'obiettivo è prevedere, dati i valori delle feature di un nuovo elemento $\mathbf{x}$, il valore sconosciuto del suo target $y$.
    
- Target in $\{1, \dots, K\}$ oppure $\{-1, +1\} / \{0, +1\}$: **Classificazione** (multiclasse o binaria). Nella classificazione binaria, gli esempi sono divisi in positivi (classe +1) e negativi (classe -1 o 0).
    
- Target in $\mathbb{R}$: **Regressione**.

![[Pasted image 20260923121445.png]]
![[Pasted image 20260923121647.png]]
### Apprendimento Non Supervisionato (Unsupervised Learning)

- Invece di (input, output corretto), negli esempi otteniamo (input, ?).
    
- Ci vengono forniti solamente i vettori di input $x_1, \dots, x_n$ per $n$ esempi.
    
- Desideriamo estrarre alcune informazioni sintetiche:
    
    - sottoinsiemi di elementi simili (clustering)
        
        - articoli $\Rightarrow$ argomenti (topics)
            
    - la distribuzione degli elementi nel loro dominio (stima della densità)
        
        - bollettini del traffico con posizione $\Rightarrow$ aree pericolose
            
- La proiezione degli elementi su sottospazi a dimensionalità inferiore, ovvero la loro caratterizzazione mediante un insieme più piccolo di feature (selezione delle feature, estrazione delle feature).
    
- Rilevamento di anomalie (Outlier detection):
    
    - log di Internet $\Rightarrow$ allerta intrusioni
        
- Tipico nel Data Mining.
    

![[Pasted image 20260923122924.png]]

### Apprendimento per Rinforzo (Reinforcement Learning)

- Invece di (input, output corretto), otteniamo: (input, un certo output, valutazione per questo output).
    
- Come può un agente autonomo che agisce nel suo ambiente imparare a scegliere le azioni ottimali per raggiungere i propri obiettivi?
    
- Ogni volta che l'agente esegue un'azione nel suo ambiente, un addestratore (trainer) può fornire una ricompensa (reward) o una penalità per indicare quanto sia desiderabile lo stato risultante.
    
- Il compito dell'agente è imparare da questa ricompensa indiretta e ritardata a scegliere sequenze di azioni che producano la massima ricompensa cumulativa.

### Apprendimento Semi-Supervisionato (Semi-Supervised Learning - SSL)

- Otteniamo (alcuni input, output corretto) + (alcuni input, ?).
    
- L'obiettivo è la classificazione, avendo a disposizione una piccola quantità di dati etichettati e un ampio insieme di dati non etichettati.
    
- Sfruttare i dati non etichettati per evitare la "costosa" etichettatura manuale.
    
- Esempio: immagini di volti con alcune etichettate $\Rightarrow$ identificatore di volti.
    

![[Pasted image 20260923123415.png]]

Applicazioni dell'Apprendimento Semi-Supervisionato:

- Riconoscimento vocale.
    
- Classificazione dei contenuti web.
    
- Classificazione di documenti di testo.
    
- ecc.
    

### Vocabolario del Machine Learning (Continua)

- Un'**ipotesi** è una funzione che descrive il target nel ML supervisionato, mappando le feature (vettori di feature) a un'etichetta; è chiamata funzione target (target function).
    
- Lo **spazio delle ipotesi** (hypothesis space) è l'insieme di tutte le possibili ipotesi valide.
    
- Questo è l'insieme da cui l'algoritmo di machine learning determina la migliore opzione possibile (una sola) che descriva la funzione target o gli output.
    

![[Pasted image 20260923123819.png]]

- L'ipotesi (modello) prodotta da un algoritmo dipende dai dati e dipende anche dalle restrizioni e dai bias (pregiudizi/assunzioni) che abbiamo imposto allo spazio delle ipotesi.
    
    - Funzioni lineari
        
    - Descrizioni logiche
        
    - Alberi decisionali (Decision trees)
        
    - Reti neurali
        
    - ...

![[Pasted image 20260923124210.png]]

Esempio:
• Credit approval by a bank
• Salary, debt, years in residence, ...
• Approve credit or not
• True relationship between x and y
• Data on customers
$$
input\,x \in R^d = X
$$
$$
output\,y \in \{-1,+1\} = Y
$$
$$
target\,function\,f:X\to Y\\, (the\,target\,f\,is\,unknown)
$$
$$
data\,set\,D = (x_1,y_1),...,(x_N,y_N)
$$
$$
(y_n = f(x_n))
$$
• Start with a set of candidate hypotheses 𝐻 which you think are likely to represent f.
	• 𝐻 is called the hypothesis set 
• Select a hypothesis g from 𝐻. The way we do this is called a **(machine) learning algorithm**.• Use g for new customers (prediction): we hope g ≈ f
	• Ideally $$𝑔(𝒙_𝑛) = 𝑦_𝑛$$in practice $$𝑔(𝒙_𝑛) = \hat{𝑦}_𝑛$$
	• g is the **output model** (final hypothesis)

• 𝓧, 𝓨 and 𝕯 are given by the learning problem
• f is fixed but unknown
• We **choose** 𝐻 and the learning algorithm
• **Future decisions** will be based on g, and will be good only to the extent that g faithfully replicates f

### Modelli di Machine Learning

I modelli di machine learning possono essere distinti e classificati in base all'intuizione principale che ne guida il funzionamento:

- **Modelli Geometrici**: sfruttano concetti derivati dalla geometria, come (iper)piani di separazione, trasformazioni lineari e metriche di distanza.
    - _Esempi tipici:_ Classificatori lineari, Support Vector Machine (SVM).
- **Modelli Probabilistici**: interpretano l'apprendimento come un processo di riduzione dell'incertezza, modellato matematicamente attraverso l'uso di distribuzioni di probabilità.
- **Modelli Logici**: sono definiti attraverso espressioni logiche facilmente interpretabili dagli esseri umani (es. alberi decisionali, regole di associazione).

### Feature (Caratteristiche / Attributi)

Le feature determinano in gran parte il successo di un'applicazione di machine learning: **un modello è valido tanto quanto lo sono le feature su cui si basa**.

- Una feature è fondamentalmente un tipo di misurazione che può essere facilmente eseguita su qualsiasi istanza (data point).
- L'insieme dei valori validi che una feature può assumere è chiamato **dominio della feature**.

Le tipologie di dominio più comuni includono:

- **Numeri reali**: variabili continue (es. temperatura, prezzo, lunghezza).
- **Numeri interi**: variabili discrete (es. se la feature conta qualcosa, come il numero di occorrenze di una specifica parola in un testo).
- **Booleani**: la feature è un'affermazione che può essere vera o falsa per una determinata istanza (es. "questa e-mail è indirizzata a Peter Flach").
- **Insiemi finiti arbitrari**: spesso rappresentati come stringhe o categorie (es. un set di colori).

### Costruzione e Trasformazione delle Feature (Feature Engineering)

- Nell'esempio del filtro antispam o, più in generale, nella classificazione di testi, i messaggi o i documenti non sono forniti con feature "pronte all'uso". Al contrario, devono essere costruite appositamente dallo sviluppatore dell'applicazione di machine learning.
- Questo processo di costruzione delle feature (spesso noto come _Feature Engineering_) è assolutamente cruciale per il successo del progetto.
- In fase di design, siamo liberi di modificare le feature esistenti nel modo che riteniamo più opportuno, o di introdurne di nuove per far emergere i pattern nei dati.
- Ad esempio, le feature a valori reali contengono spesso dettagli superflui o "rumore" che possono essere rimossi attraverso la **discretizzazione**.

> [!info] Esempio pratico di Discretizzazione
> 
> - Immagina di voler analizzare il peso corporeo di 100 persone tracciando un istogramma. Se misurassimo il peso di ciascuno in chilogrammi mantenendo una cifra decimale, l'istogramma risulterebbe estremamente frammentato e disperso (sparso).
>     
>     PDF+ 1
>     
> - Sarebbe molto più utile discretizzare le misurazioni del peso, raggruppandole in intervalli più ampi (es. fasce da 10 o 20 chilogrammi).
>     
>     PDF
>     
> - Se ci trovassimo in un contesto di classificazione (es. per cercare di correlare il peso corporeo alla presenza di diabete), potremmo associare ogni singola barra dell'istogramma aggregato alla proporzione di persone affette dalla patologia all'interno di quella fascia di peso. Questa trasformazione aiuta il modello a generalizzare meglio e a isolare il vero segnale.
>     
>     PDF
>
![[Pasted image 20260923130352.png]]

### Interazione tra le Feature

- Le feature possono interagire tra loro in vari modi.
    
- A volte questa interazione può essere sfruttata a nostro vantaggio, a volte può essere ignorata, e in alcuni casi rappresenta una vera e propria sfida da gestire.
    
- Un classico esempio di interazione è la **correlazione**, un concetto statistico fondamentale.
    
    - La correlazione si riferisce al grado in cui le variabili cambiano insieme.
        
    - Una **correlazione alta** indica che le variabili tendono a muoversi in tandem (di pari passo).
        
    - Una **correlazione bassa** significa che le variabili non sono strettamente associate nelle loro fluttuazioni.
        

### Direzione e Forza della Correlazione

- Una correlazione alta può essere **positiva** o **negativa**:
    
    - **Correlazione positiva**: quando il valore di una feature aumenta, aumenta anche il valore dell'altra.
        
    - **Correlazione negativa**: quando il valore di una feature aumenta, il valore dell'altra diminuisce (comportamento inversamente proporzionale).
        
- Il **coefficiente di correlazione** quantifica la forza e la direzione di questo legame. Valori più vicini a 1 o -1 rappresentano correlazioni più forti, mentre i valori più vicini allo 0 indicano una scarsa connessione tra le variabili.
    

> [!warning] Attenzione: Correlazione NON implica Causalità (Correlation does not imply causation)
> 
> - Il semplice fatto che due fattori varino insieme, in base ai dati disponibili, **non** significa che un fattore sia la causa dei cambiamenti nell'altro. Potrebbe esserci una terza variabile latente (nascosta) che influenza entrambi.
>     
> - **Esempio classico**: le vendite di gelati e il numero di attacchi di squali sono correlati, ma è ovvio che il consumo di gelati non causi gli attacchi di squali. Il clima caldo (l'estate) potrebbe essere la terza variabile che influenza entrambi i fenomeni.
>     
> - I modelli di machine learning basati esclusivamente su dati correlazionali possono suggerire **legami causali spuri** (ovvero falsi o fuorvianti).
>     
> - Per stabilire spiegazioni causali credibili sono necessarie sperimentazioni più rigorose e solide competenze specifiche nel dominio del problema (domain expertise).
>     
> - Comprendere a fondo la distinzione tra correlazione e causalità aiuta i professionisti del machine learning a evitare di fare affermazioni causali infondate e permette loro di costruire modelli più robusti che tengono conto delle complesse dinamiche del mondo reale.
>     

### Correlazione dipendente dalla Classe (Class-conditional correlation)

- Nei problemi di classificazione, le feature possono presentare correlazioni diverse a seconda della classe considerata.
    

> [!example] Esempio pratico: Filtro antispam "Paris Hilton"
> 
> - Immagina un utente il cui cognome è "Hilton" e che lavora per il consiglio comunale di "Parigi" (Paris).
>     
> - Le e-mail contenenti _solo_ la parola "Paris" o _solo_ la parola "Hilton" sono probabili indicatori di messaggi genuini (ham), mentre le e-mail che contengono _entrambi_ i termini sono indicatori di spam.
>     
> - All'interno della classe **spam**, le parole "Paris" e "Hilton" sono **correlate positivamente** (se appare una, spesso appare anche l'altra).
>     
> - All'interno della classe **ham**, sono **correlate negativamente**.
>     
> - **Conclusione**: Non possiamo permetterci di ignorare queste interazioni se vogliamo garantire buone prestazioni di classificazione!

### Vocabolario del Machine Learning: Iperparametri (Hyperparameters)

- Gli algoritmi di machine learning presentano una serie di **iperparametri** che devono essere impostati _prima_ dell'esecuzione dell'algoritmo stesso.
    
- Sono noti anche come parametri di ottimizzazione (_tuning parameters_).
    
- Devono essere attentamente ottimizzati per ottenere le massime prestazioni dal modello.
    

Per selezionare una configurazione appropriata degli iperparametri per uno specifico dataset, chi utilizza algoritmi di ML ha diverse opzioni:

- **Valori di default:** può ricorrere ai valori predefiniti specificati nei pacchetti software e nelle librerie implementate.
    
- **Configurazione manuale:** può impostarli manualmente basandosi, ad esempio, su raccomandazioni presenti in letteratura, sull'esperienza pregressa o procedendo per tentativi ed errori (_trial-and-error_).
    

### Strategie di Hyperparameter Tuning

- In alternativa agli approcci manuali, è possibile utilizzare **strategie di hyperparameter tuning**. Queste sono procedure di ottimizzazione dipendenti dai dati che cercano di minimizzare l'errore dell'algoritmo esplorando un vasto _spazio di ricerca_ degli iperparametri. Generalmente, questo avviene valutando le previsioni del modello su un set di dati indipendente (fase di **validazione**).
    
- Sebbene il concetto sia intrinsecamente legato alla previsione, esistono anche tecniche di tuning dedicate agli **algoritmi di apprendimento non supervisionato**, dove non è possibile effettuare previsioni in senso stretto.
    

> [!warning] La responsabilità dell'utente nel Tuning Oltre a selezionare una strategia di tuning efficiente, l'utente ha il compito fondamentale di determinare a priori:
> 
> - L'insieme degli iperparametri da ottimizzare.
>     
> - I loro rispettivi **range** (intervalli di valori) e le **scale** (es. lineare o logaritmica).
>     
> - Le potenziali distribuzioni a priori da cui campionare i valori durante la ricerca.
>     
> 
> **Decisioni errate in queste fasi** possono compromettere severamente la qualità del modello finale o, nel migliore dei casi, inibire l'efficienza e la rapida convergenza della procedura di ottimizzazione.

### L'Onere degli Iperparametri

Questa necessità di configurazione crea un onere notevole per due categorie di persone:

1. **Gli utenti di ML:** Quali iperparametri dovrebbero essere ottimizzati e in quali intervalli (range)?
    
2. **I progettisti di algoritmi di ML:** Come si possono definire dei valori di _default_ (predefiniti) che siano robusti per la maggior parte dei problemi?

![[Pasted image 20261002155027.png]]

> [!example] Esempio pratico: Classificatore Decision Tree (Libreria scikit-learn) Ecco alcuni dei principali iperparametri di un albero decisionale:
> 
> - **`criterion` (Criterio di split):** determina la funzione matematica utilizzata per valutare e selezionare la migliore suddivisione di un nodo (es. Gini o Entropia).
>     
> - **`max_depth`:** limita la profondità massima raggiungibile dall'albero (cruciale per evitare l'overfitting).
>     
> - **`min_samples_split`:** il numero minimo di campioni (esempi) richiesti per poter suddividere ulteriormente un nodo interno.
>     
> - **`min_samples_leaf`:** il numero minimo di campioni che devono essere garantiti in un nodo foglia (nodo terminale).
>     
> - **`max_features`:** il numero massimo di feature da prendere in considerazione quando si cerca lo split migliore.
>     
> - **`ccp_alpha`:** parametro di complessità che controlla la quantità di _pruning_ (potatura) applicata all'albero.
>     

### Scomposizione del Dataset (Dataset Decomposition)
Per addestrare e valutare correttamente un modello, i dati a disposizione vengono suddivisi in diversi sottoinsiemi:

- **Training set (Set di addestramento):** L'insieme di esempi utilizzato per addestrare attivamente l'algoritmo di apprendimento.
    
- **Validation set (Set di validazione):** (Noto anche come _development set_ o _dev set_). Un insieme contenente esempi che l'algoritmo _non osserva_ durante l'addestramento. Viene utilizzato per ottimizzare (fare tuning) gli iperparametri dell'algoritmo quando si lavora con dati etichettati (ML supervisionato).
    
- **Test set (Set di test):** (Spesso definito _held-out test set_, ovvero tenuto da parte). Un insieme di esempi utilizzato per valutare le prestazioni finali di un algoritmo. Deve essere composto da esempi provenienti dalla stessa distribuzione dei dati di addestramento.
    

> [!warning] La Regola d'Oro del Test Set Gli esempi di test **non devono mai essere utilizzati in alcun modo per prendere decisioni sul modello**, inclusa la selezione e l'ottimizzazione degli iperparametri. Il test set serve esclusivamente per avere una valutazione finale e imparziale della capacità di generalizzazione del modello.

**Proporzioni di Split Tipiche:**

- **Split a tre vie (approccio standard rigoroso):** Circa il **70%** dei dati per l'addestramento, il **20%** per la validazione e il **10%** per il test.
    
- **Split a due vie (approccio più semplice):** **70%** per l'addestramento e **30%** per il test (usato spesso quando non si effettua tuning degli iperparametri o quando si applica la _cross-validation_ direttamente sul training set).

### Workflow dell'Apprendimento Supervisionato

1. **Inizializzazione**: Iniziare con una data collezione di esempi etichettati (il _dataset_).
    
2. **Definizione delle Feature**: Associare le feature rilevanti agli esempi.
    
    - Le feature sono scelte dall'utente (fase di _Feature Engineering_).
        
    - Feature utili e ben progettate possono guidare efficacemente l'algoritmo di apprendimento, mentre feature povere o non informative possono essere fuorvianti e peggiorare le prestazioni.
        
3. **Scomposizione dei Dati (Data Splitting)**: Suddividere casualmente i dati in un campione di addestramento (_training sample_), un campione di validazione (_validation sample_) e un campione di test (_test sample_).
    
4. **Selezione del Modello**: Scegliere l'algoritmo di apprendimento da utilizzare.
    
5. **Fase di Addestramento (Training Phase)**: Utilizzare le feature selezionate per addestrare l'algoritmo di apprendimento, testando diversi valori per i suoi iperparametri.
    
6. **Fase di Validazione (Validation Phase)**: Per ogni specifica configurazione di iperparametri, l'algoritmo seleziona una diversa ipotesi dallo spazio delle ipotesi.
    
    - Valutiamo queste ipotesi e scegliamo quella che ottiene le migliori prestazioni sul campione di validazione. Questo diventerà il nostro **modello finale**.
        
7. **Fase di Test (Test Phase)**: Utilizzando la migliore ipotesi selezionata al passo precedente, prevediamo le etichette degli esempi contenuti nel test set.
    
8. **Valutazione Finale**: Le prestazioni dell'algoritmo vengono valutate utilizzando la funzione di perdita (_loss function_) associata allo specifico task, calcolando l'errore effettivo sul campione di test.
    

![[Pasted image 20261002155709.png]]

### Convalida Incrociata (Cross-validation)

- Dividere il dataset in un training set e un test set fissi (come visto nel punto 3) può risultare problematico, specialmente se porta ad avere un test set troppo piccolo e statisticamente poco rappresentativo.
    
- **Soluzione**: Ripetere il calcolo di addestramento e test su diversi sottoinsiemi (chiamati _split_ o _fold_) scelti casualmente a partire dal dataset originale.
    
- Nella pipeline di apprendimento supervisionato illustrata sopra, i passaggi da 3 a 8 possono essere sostituiti in blocco dall'utilizzo della cross-validation.
    

#### K-fold Cross-validation

**Esempio: 10-fold cross-validation ($k=10$)**

1. Suddividere casualmente i dati in 10 parti ("fold") di uguali dimensioni. Utilizzare 9 parti raggruppate per creare il training set e la singola parte rimanente per il test.
    
2. Ripetere questa procedura esattamente 10 volte, assicurandosi di utilizzare ogni fold _esattamente una volta_ come set di test, valutando le prestazioni ad ogni iterazione.
    
3. Al termine del processo, calcolare la media delle prestazioni ottenute sui test set (es. calcolando l'errore di validazione medio).
    

![[Pasted image 20261002155808.png]]

> [!note] Concetti Chiave sulla Cross-validation
> 
> - **Stiamo valutando l'algoritmo, non il modello**: Attraverso questo processo, valutiamo l'efficacia e la robustezza di un _algoritmo di apprendimento_ per $k$ volte; NON stiamo valutando $k$ _modelli_ distinti (il modello è l'output finale dell'algoritmo).
>     
> - **Addestramento finale (Retraining)**: Una volta soddisfatti delle prestazioni medie del nostro algoritmo di apprendimento, possiamo rieseguirlo sull'intero dataset a nostra disposizione (senza più suddividerlo) per ottenere l'unico modello finale da mettere in produzione.
>     
> - **Valori tipici di $k$**: La cross-validation viene applicata convenzionalmente con $k = 10$, sebbene questa sia una scelta in parte arbitraria (altri valori tipici utilizzati in pratica sono $k = 4$ o $k = 5$, a seconda delle dimensioni del dataset).

#### Leave-one-out cross-validation (LOOCV)

- Impostiamo $k = n$ (dove $n$ è il numero totale degli esempi nel dataset) e addestriamo l'algoritmo su tutte le istanze tranne una, che viene tenuta da parte per il test. Questo processo viene ripetuto esattamente $n$ volte.
    
- Di conseguenza, in ogni "fold" composto da una singola istanza, la nostra stima dell'accuratezza (_accuracy_) per quell'iterazione sarà strettamente 0 (classificazione errata) oppure 1 (classificazione corretta).
    

![[Pasted image 20261002155936.png]]

### Convalida Incrociata Stratificata (Stratified cross-validation)

- Se la distribuzione delle classi all'interno del dataset originale è **sbilanciata** (es. 90% positivi, 10% negativi), i fold vengono "stratificati". Questo assicura che ogni fold mantenga all'incirca la stessa proporzione di classi del dataset completo.
    
- Calcolando la media delle prestazioni sui vari training set, otteniamo una stima della **varianza** dell'algoritmo di apprendimento (ovvero, quanto il modello dipenda e sia sensibile alle variazioni nei dati di addestramento).
    
- _Nota metodologica:_ È importante ricordare che i training set generati durante la cross-validation presentano una notevole sovrapposizione di dati (_overlap_) e, pertanto, non sono campioni statisticamente indipendenti.
    

![[Pasted image 20261002160000.png]]

### Generalizzazione, Underfitting e Overfitting (Apprendimento Supervisionato)

- La sfida centrale nel machine learning è la **generalizzazione**: il modello deve garantire buone prestazioni su nuovi input "mai visti" prima.
    
- Durante l'adattamento del modello (_fitting_), uno degli obiettivi primari è ridurre l'**errore di addestramento** (_training error_), ovvero una misura di errore calcolata direttamente sui dati di training.
    
- Durante la fase di previsione, l'obiettivo ultimo diventa invece minimizzare l'**errore di generalizzazione** (o _test error_).
    

I due fattori che determinano l'effettiva bontà di un algoritmo di ML sono la sua capacità di:

1. Rendere il più piccolo possibile l'errore di addestramento.
    
2. Rendere il più piccolo possibile il _gap_ (divario) tra l'errore di addestramento e l'errore di test.
    

Questi due fattori corrispondono direttamente alle due insidie principali del Machine Learning:

> [!danger] Underfitting vs Overfitting
> 
> - **Underfitting (Sottoadattamento):** Si verifica quando il modello non è in grado di ottenere un errore sufficientemente basso nemmeno sul training set. Il modello è tipicamente troppo "semplice" o rigido per catturare la struttura dei dati.
>     
> - **Overfitting (Sovradattamento):** Si verifica quando il divario tra l'errore di addestramento e l'errore di test diventa troppo grande. Il modello si adatta in modo eccessivo ai dati di training (memorizzando anche il rumore e le anomalie), perdendo così la capacità di generalizzare su dati nuovi.
>     

- Per bilanciare questo compromesso e controllare se un modello è più incline all'overfitting o all'underfitting, possiamo alterarne la **capacità** (_capacity_), che rappresenta la varietà e la complessità geometrica/matematica delle funzioni target che il modello è in grado di apprendere.

### Capacità del Modello (Model Capacity)

- I modelli con **bassa capacità** possono avere difficoltà ad adattarsi correttamente ai dati (fit) del training set.
    
- I modelli con **alta capacità** rischiano l'overfitting, memorizzando proprietà e rumore del training set che non risultano utili (ovvero non generalizzano bene) sul test set.
    
- Un modo efficace per controllare la capacità di un algoritmo di apprendimento è scegliere adeguatamente lo **spazio delle ipotesi**, ovvero l'insieme di funzioni matematiche con cui l'algoritmo lavora.
    

> [!info] Esempio: Spazio delle Ipotesi e Polinomi
> 
> - Un polinomio di grado 1 fornisce un modello lineare (di regressione) con la seguente funzione di previsione:
>     
>     $$Y = aX + b$$
>     
> - Introducendo $X^2$ come ulteriore feature fornita al modello, possiamo apprendere un modello che risulta quadratico in funzione di $X$:
>     
>     $$Y = a_2X^2 + a_1X + b$$
>     
> - Possiamo continuare ad aggiungere ulteriori potenze di $X$ come feature aggiuntive, espandendo la capacità. Ad esempio, un polinomio di grado 9:
>     
>     $$Y = b + \sum_{i=1}^9 a_iX^i$$
>     

### Il Compromesso della Capacità (Capacity Trade-off)

- Gli algoritmi di Machine Learning ottengono buone prestazioni quando la loro capacità è **appropriata e proporzionata** alla reale complessità del task da eseguire e alla quantità di dati di addestramento a disposizione.
    
- I modelli con capacità insufficiente non sono in grado di risolvere task complessi (**Underfitting**).
    
- I modelli con alta capacità possono risolvere task complessi ma, quando la loro flessibilità è nettamente superiore a quella necessaria per risolvere il problema attuale, rischiano di adattarsi eccessivamente ai dati (**Overfitting**).
    

> [!tip] Regola Pratica (Rule of Thumb)
> 
> Per evitare l'overfitting, il numero di parametri (pesi) che il modello deve stimare dai dati deve essere **notevolmente inferiore** al numero totale di data point (esempi) presenti nel dataset.

![[Pasted image 20261002162504.png]]

### Generalizzazione e Capacità

![[Pasted image 20261002163543.png]]

Il grafico illustra il fondamentale compromesso (trade-off) tra la **capacità** di un modello (sull'asse delle ascisse) e l'**errore** prodotto (sull'asse delle ordinate).

- **Errore di addestramento (Linea tratteggiata blu):** Tipicamente, l'errore sul training set diminuisce all'aumentare della capacità del modello, fino a stabilizzarsi asintoticamente sul valore di errore minimo possibile (assumendo che la misura dell'errore abbia un limite inferiore).
    
- **Errore di generalizzazione (Linea continua verde):** L'errore sui dati non visti (test set) presenta tipicamente una curva a forma di "U" in funzione della capacità del modello.
    

#### I Regimi di Apprendimento

1. **Zona di Underfitting (Regime di Sottoadattamento)**
    
    - Si trova nella porzione sinistra del grafico, prima della linea rossa.
        
    - In questa fase, il modello ha una capacità insufficiente per catturare la complessità dei dati. Di conseguenza, **sia l'errore di addestramento che l'errore di generalizzazione si mantengono elevati**.
        
2. **Capacità Ottimale (Linea verticale rossa)**
    
    - Rappresenta il punto ideale di equilibrio (il fondo della curva a "U" verde).
        
    - È il punto in cui sia l'errore di addestramento che il _generalization gap_ (divario di generalizzazione) assumono complessivamente il valore più basso e bilanciato.
        
3. **Zona di Overfitting (Regime di Sovradattamento)**
    
    - Si trova nella porzione destra del grafico, oltre la linea rossa.
        
    - Man mano che continuiamo ad aumentare la capacità del modello, l'errore di addestramento diminuisce sempre di più, ma il divario tra quest'ultimo e l'errore di generalizzazione cresce rapidamente.
        
    - In questo regime, **la dimensione del generalization gap supera e vanifica il vantaggio ottenuto dalla diminuzione dell'errore di training**.
        

> [!info] Il Generalization Gap (Divario di Generalizzazione) Rappresentato nel grafico dalla doppia freccia nera sulla destra, indica la distanza quantitativa tra l'errore di addestramento e l'errore di generalizzazione. Sebbene in fase di ottimizzazione l'obiettivo sia minimizzare l'errore di training, il vero successo del modello si misura mantenendo questo gap il più stretto possibile.

### Bias (Distorsione)

Il Bias rappresenta la differenza matematica tra:

- Il valore target predetto dal nostro modello, $\hat{y} = g(x)$ (ovvero lo stimatore di $y$ basato su un campione di dati).
    
- Il valore reale (o vero), $y = f(x)$.
    
$$bias(\hat{y}) = E(\hat{y}) - y = E(\hat{y} - y)$$

- $E(\hat{y})$ è il **valore atteso** dello stimatore $\hat{y}$. Misura, in media, quanto bene il modello si adatta ai dati.
    
- Possiamo interpretare $E(\hat{y})$ come una media calcolata su tutte le possibili variazioni del set di addestramento.
    
- Uno stimatore $\hat{y}$ si definisce **corretto** (o _unbiased_, cioè senza distorsione) se il suo bias è esattamente $0$, il che implica che $E(\hat{y}) = y$.
    

**Caratteristiche pratiche del Bias:**

- Indica quanto le previsioni del modello si discostano dai valori reali. Se i valori medi predetti sono molto lontani dai valori effettivi, il bias è **alto**.
    
- Un bias alto è tipico di un modello **troppo semplice**, che non possiede la capacità necessaria per catturare la reale complessità dei dati.
    
- È un tipo di errore che nasce da _assunzioni errate_ sui dati. Ad esempio, forzare un modello lineare quando la vera distribuzione dei dati segue una funzione complessa non lineare.
    
- Un modello con alto bias soffre tipicamente di **Underfitting**, producendo un errore elevato sia sui dati di addestramento (training) che su quelli di test.
    

![[Pasted image 20261002164523.png]]

### Varianza (Variance)

La Varianza stima la quantità di variazione subita dalla funzione target appresa (e quindi dalle previsioni) se utilizzassimo set di dati di addestramento diversi.

$$variance(\hat{y}) = \sigma^2(\hat{y}) = E[(\hat{y} - E(\hat{y}))^2] = \frac{1}{N} \sum_{i=1}^N(\hat{y}_i - \mu)^2$$

- Matematicamente, la varianza di un insieme di $N$ numeri misura quanto i valori siano dispersi rispetto alla loro posizione media ($\mu$). Si calcola come la somma delle distanze al quadrato tra ogni singolo valore predetto e il valore atteso delle previsioni.
    
- In pratica, rappresenta la misura in cui le prestazioni (o la forma) di un modello predittivo cambiano quando viene addestrato su sottoinsiemi differenti del training data.
    

**Caratteristiche pratiche della Varianza:**

- Idealmente, il modello non dovrebbe cambiare in modo drastico passando da un set di addestramento all'altro. Una **varianza bassa** significa che l'algoritmo è bravo a estrarre il vero legame logico sottostante (_mapping_) tra gli input e le variabili di output, ignorando il rumore statistico.
    
- La varianza ci dice quanto sono disperse le previsioni. Se i valori predetti dal modello sono molto lontani dalla loro stessa media a seconda del campione di addestramento utilizzato, allora la varianza è **alta**. Un modello ad alta varianza è solitamente associato all'**Overfitting**.

### Varianza (Dettagli)

- **Bassa Varianza**: corrisponde a piccole variazioni nella stima della funzione target al variare del dataset di addestramento.
    
- **Alta Varianza**: corrisponde a grandi variazioni nella stima della funzione target al variare del dataset di addestramento.
    
    - Un modello con alta varianza finisce per adattarsi e rappresentare anche il rumore casuale (_random noise_) presente specificamente in quel campione di dati.
        

> [!danger] Alta Varianza = Overfitting Un modello ad alta varianza causa **overfitting** (sovradattamento): ottiene prestazioni eccellenti sui dati di addestramento, ma presenta tassi di errore elevati sui dati di test, fallendo nella generalizzazione.

![[Pasted image 20261002165309.png]]

### Ottimizzazione di Bias e Varianza nei modelli di ML

Per migliorare le prestazioni di un modello, esistono diverse strategie pratiche per intervenire su bias e varianza:

- **Raccogliere più dati (Collect more data)**: Aumentare le dimensioni del dataset di addestramento aiuta a ridurre la varianza fornendo al modello esempi più diversificati da cui imparare, attenuando l'impatto del rumore.
    
- **Ingegnerizzazione delle Feature (Feature engineering)**: Selezionare e ingegnerizzare accuratamente le feature rilevanti può aiutare a ridurre sia il bias che la varianza. Includendo feature informative e rimuovendo quelle irrilevanti, miglioriamo la capacità del modello di catturare i veri pattern sottostanti nei dati.
    
- **Regolarizzazione (Regularization)**: Tecniche come la regolarizzazione L1 (Lasso) e L2 (Ridge) aiutano a controllare la complessità del modello e a ridurre la varianza. La regolarizzazione aggiunge un termine di penalità alla funzione di perdita (_loss function_), scoraggiando il modello dall'adattarsi al rumore presente nei dati di training.
    
- **Selezione del Modello (Model selection)**: Scegliere la giusta architettura o il giusto algoritmo è cruciale. Modelli diversi possiedono intrinsecamente bias e varianze differenti:
    
    - _Per ridurre la varianza_: semplificare il modello (ad esempio, utilizzando la regressione lineare o potando alberi decisionali troppo profondi) per evitare l'overfitting.
        
    - _Per ridurre il bias_: utilizzare modelli più complessi in grado di catturare relazioni non lineari (ad esempio, reti neurali profonde o metodi _ensemble_).
        

> [!warning] Il Trade-off Bias-Varianza (Bias-Variance Tradeoff) È fondamentale notare che esiste quasi sempre un compromesso intrinseco tra bias e varianza.
> 
> - Ridurre il bias porta tipicamente a un **aumento della varianza** (modello più complesso).
>     
> - Ridurre la varianza porta tipicamente a un **aumento del bias** (modello più semplice).
>     
> 
> L'equilibrio ottimale non è universale, ma dipende sempre dallo specifico problema da risolvere e dalla quantità/qualità dei dati a disposizione.

### Bias – Variance Dilemma
![[Pasted image 20261002165436.png]]
![[Pasted image 20261002165449.png]]

### Introduzione e Apprendimento Supervisionato

L'**Apprendimento Supervisionato** (_Supervised Learning_) sviluppa modelli predittivi basati su dati di input e output noti1. In base alla natura della variabile target, l'apprendimento si suddivide in due categorie:

- **Classificazione:** la variabile target è di tipo discreto o categorico.
- **Regressione:** la variabile target è continua e assume valori reali.

### Definizione di Regressore e Gestione del Rumore

Un **regressore** è definibile come una funzione di mappatura $f: \mathcal{X} \to \mathbb{R}$. L'obiettivo dell'algoritmo di regressione è apprendere una **funzione stimatrice** $g$ a partire da un insieme di esempi di addestramento $(\mathbf{x}_i, y_i)$.

- **Risoluzione Infinita:** A differenza della classificazione, la variabile target continua possiede una risoluzione teoricamente infinita. Tentare di riprodurre esattamente questa precisione porta inevitabilmente all'**overfitting**.
- **Presenza di Rumore:** Gli esempi di addestramento contengono fluttuazioni casuali e rumore. Di conseguenza, lo scopo dell'estimatore non è interpolare ogni punto, ma catturare la **tendenza generale** (_general trend_) o la forma della funzione sottostante.
- **Proprietà dei Modelli Lineari:** I modelli lineari sono **parametrici** (hanno una struttura fissa descritta da un numero limitato di parametri) e **stabili** (presentano bassa varianza, ovvero piccole variazioni nei dati di training hanno un impatto contenuto sul modello). Sono particolarmente indicati quando si dispone di un volume limitato di dati per prevenire l'overfitting.

---

### Regressione Lineare Semplice e Multipla

La regressione lineare modella la relazione tra variabili indipendenti (predittori) e la variabile target continua assumendo un legame di tipo lineare.

Regressione Lineare Semplice (SLR)

La **Simple Linear Regression** considera **un'unica variabile indipendente** $x$ per predire la variabile dipendente $y$.
$$\hat{y} = g(x) = w_0 + w_1 x$$
- **Intercetta (**$w_0$**):** Rappresenta il valore predetto di $y$ quando la variabile $x$ è pari a 05.
- **Pendenza (**$w_1$**):** Rappresenta il coefficiente di regressione associato alla variabile $x$5.
- **Applicazioni ed Esempi:** Un esempio classico in macroeconomia è la **Legge di Okun**, che descrive la relazione lineare tra la variazione percentuale del PIL ($y$) e la variazione del tasso di disoccupazione ($x$).
![[Pasted image 20261009192853.png]]
### Regressione Lineare Multipla (MLR)

La **Multiple Linear Regression** estende la SLR considerando $k$ variabili indipendenti quantitative ($k \ge 2$).
$$\hat{y} = g(\mathbf{x}) = w_0 + w_1 x_1 + w_2 x_2 + \dots + w_k x_k$$

- **Coefficienti di Regressione (**$w_i$**):** Il parametro $w_i$ esprime l'impatto stimato sulla variabile target $y$ derivante dall'incremento unitario di $x_i$, mantenendo costanti tutti gli altri predittori78.
- **Criticità e Multicollinearità:** All'aumentare del numero di feature, l'interpretazione del modello diventa complessa7. Inoltre, la MLR è sensibile alla **multicollinearità**: se due o più variabili indipendenti sono fortemente correlate tra loro, è opportuno trattenerne soltanto una nel modello per evitare distorsioni nella stima.
- **Esempio Reale:** Studio di salute pubblica sull'incidenza delle malattie cardiache ($y$, % della popolazione) in 500 città, analizzata in funzione della percentuale di lavoratori che vanno in bicicletta ($x_1$) e della percentuale di fumatori ($x_2$).
![[Pasted image 20261009192930.png]]
---

### Regressione Polinomiale e Regularizzazione

Quando la relazione tra i dati non è rettilinea, è possibile estendere i modelli lineari senza perderne la trattabilità matematica.

 ### Regressione Polinomiale

La **Regressione Polinomiale** modella relazioni non lineari (curve) tra la variabile indipendente $x$ e il target $y$ tramite un polinomio di grado $k$:
$$\hat{y} = w_0 + w_1 x + w_2 x^2 + \dots + w_k x^k$$
- **Natura del Modello:** Sebbene la curva prodotta sia non lineare nel piano cartesiano, il problema di stima statistica rimane **lineare rispetto ai parametri** $\mathbf{w}$10. La regressione polinomiale è quindi un caso speciale di MLR in cui le potenze $x^2, \dots, x^k$ vengono trattate come nuove feature.
- **Esempio del Consumo di Carburante:** Il consumo di un'automobile ($y$) in funzione della velocità media ($x$) segue un andamento parabolico (alto a basse velocità, minimo a velocità medie, in aumento ad alte velocità).
![[Pasted image 20261009193233.png]]
- **Scelta del Grado** $k$ **e Rischi di Overfitting:** Un insieme di $n$ punti dati può essere interpolato esattamente da un polinomio di grado $n - 1$. Tuttavia, gradi elevati (es. $k=4$ o $k=5$) introducono oscillazioni ingiustificate dai dati. Per evitare l'overfitting, il numero di parametri stimati ($k+1$) deve essere nettamente inferiore al numero di punti di addestramento.
### Tecniche di Regularizzazione: Ridge e Lasso

Per controllare la complessità del modello ed evitare che i coefficienti assumano valori troppo elevati in presenza di molte feature, si utilizzano le tecniche di **regularizzazione**:

| Tecnica              | Tipo di Penalità | Comportamento sui Coefficienti                                                           | Scopo Principale                                                    |
| -------------------- | ---------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **Ridge Regression** | Penalità $L_2$   | Riduce in modo continuo e fluido il valore dei coefficienti verso zero, senza azzerarli. | Gestione della multicollinearità e stabilizzazione delle stime.     |
| **Lasso Regression** | Penalità $L_1$   | Può azzerare esattamente alcuni coefficienti.                                            | Esegue **feature selection** automatica rendendo il modello sparso. |

---

### Addestramento nei Modelli di Regressione: Minimi Quadrati

L'apprendimento dei parametri ottimali $\mathbf{w}$ nei modelli di regressione lineare e polinomiale viene formulato come un problema di **ottimizzazione**.

Metodo dei Minimi Quadrati (Least Squares)

I **residui** ($\epsilon_i$) rappresentano la differenza tra il valore reale osservato $y_i$ e il valore stimato dal modello $\hat{y}_i$:
$$\epsilon_i = y_i - \hat{y}_i$$
Il metodo dei **Minimi Quadrati** individua il vettore di pesi ottimale $\mathbf{w}$ minimizzando la **Somma dei Residui Quadratici (RSS)**:
$$S = \sum_{i=1}^{n} \epsilon_i^2 = \sum_{i=1}^{n} \left( y_i - \hat{y}_i \right)^2$$

L'ottimizzazione si ottiene calcolando le **derivate parziali** di $S$ rispetto a ciascun parametro $w_j$, ponendole uguali a zero e risolvendo il sistema di equazioni risultante.

---

### Classificazione e Regressione Logistica

La regressione lineare standard non è idonea a risolvere problemi di **classificazione con target categoriale**.

#### Limiti della Regressione Lineare per Target Categoriali

Se codifichiamo una variabile target binaria come $0$ o $1$ (ad esempio, preferenza di voto: Labour = 1, Conservative = 0) e applichiamo la SLR rispetto al reddito:

1. Il modello lineare produrrà valori predetti che possono risultare **inferiori a 0 o superiori a 1**20.
2. Tali valori estremi non possono essere interpretati matematicamente come **probabilità** valide (che devono risiedere strettamente nell'intervallo 1).

### La Funzione Logistica (Sigmoide)

La **Regressione Logistica** risolve questo limite applicando la **funzione sigmoide** $\sigma(z)$ all'output della combinazione lineare $z = \mathbf{w}^T \mathbf{x} + w_0$:
$$\sigma(z) = \frac{1}{1 + e^{-z}}$$
- **Proprietà della Sigmoide:** Trasforma qualsiasi valore reale $z \in (-\infty, +\infty)$ in un valore compreso nell'intervallo $(0, 1)$.
- **Interpretazione Probabilistica:** L'output $\sigma(z)$ rappresenta la probabilità condizionata dell'evento target $P(y = 1 \mid \mathbf{x})$.
- **Assegnazione della Classe:** Confrontando la probabilità stimata con una soglia di decisione (solitamente $0.5$), si ottiene l'etichetta binaria finale:
    - Se $\sigma(z) \ge 0.5 \implies \text{Classe } 1$.
    - Se $\sigma(z) < 0.5 \implies \text{Classe } 0$.

### Varianti della Regressione Logistica

- **Binomiale:** Utilizzata per la classificazione binaria a due classi (es. Sano/Malato)18.
- **Multinomiale:** Estende il modello a 3 o più categorie non ordinate (es. Gatto/Cane/Pecora), sostituendo la funzione sigmoide con la funzione **Softmax**.
- **Ordinale:** Gestisce 3 o più categorie caratterizzate da un ordine naturale (es. Basso/Medio/Alto).

Stima dei Parametri: Maximum Likelihood Estimation (MLE)

A differenza della regressione lineare, per la regressione logistica non esiste una soluzione analitica in forma chiusa per calcolare direttamente i pesi $\mathbf{w}$. Si utilizza quindi la **Stima di Massima Verosimiglianza** (_Maximum Likelihood Estimation - MLE_).

1. **Log-Likelihood Condizionata (CLL):** Si definisce la funzione di verosimiglianza logaritmica complessiva sugli $n$ esempi: $$CLL(\mathbf{w}) = \sum_{i=1}^{n} \left[ y_i \ln(p_i) + (1 - y_i) \ln(1 - p_i) \right]$$
2. **Proprietà di Concavità e Minimizzazione:** La funzione $CLL(\mathbf{w})$ è concava e possiede un **massimo globale unico**. In ambito pratico, l'ottimizzazione viene formulata invertendo il segno, ovvero minimizzando la **Negative Log-Likelihood** (funzione convessa) tramite algoritmi iterativi quali il **Gradient Descent**.

---

### Confronto Sintetico tra Modelli

| Modello                      | Tipo di Output                     | Forma Funzionale                                         | Metodo di Addestramento                     |
| ---------------------------- | ---------------------------------- | -------------------------------------------------------- | ------------------------------------------- |
| **Simple / Multiple Linear** | Continuo ($\mathbb{R}$)            | Combinazione lineare $w_0 + \sum w_i x_i$                | Minimi Quadrati (RSS)                       |
| **Polynomial Regression**    | Continuo ($\mathbb{R}$)            | Polinomio di grado $k$ rispetto alle feature             | Minimi Quadrati (RSS)                       |
| **Logistic Regression**      | Probabilità 1$\to$ Classe discreta | Combinazione lineare trasformata da Sigmoide $\sigma(z)$ | Maximum Likelihood (MLE / Gradient Descent) |
## Protocolli di Apprendimento (Learning Protocols)

### Inquadramento dei Paradigmi di Apprendimento

Nel Machine Learning, i modelli possono essere classificati secondo due dimensioni principali1:

1. **Per Tipo di Output / Supervisione:** Apprendimento supervisionato, non supervisionato, semi-supervisionato e per rinforzo.
2. **Per Protocollo di Apprendimento:** Definisce la modalità e la dinamica temporale con cui i dati vengono forniti all'algoritmo durante l'addestramento (Batch, Online e Active Learning).

---

### Batch (Offline) Learning

Nel **Batch Learning** (o _Offline Learning_), l'intero dataset di addestramento viene fornito all'algoritmo **in un'unica soluzione** all'inizio del processo di apprendimento.

![[Pasted image 20261012142302.png]]
#### Caratteristiche Principali
- **Trattamento Cumulativo:** L'algoritmo elabora simultaneamente tutti gli esempi disponibili (ad esempio, un insieme completo di email per un filtro spam o un dataset clinico per un classificatore oncologico).
- **Ciclo di Sviluppo:** Se la valutazione delle prestazioni del modello non risulta soddisfacente, l'intero processo di addestramento viene rieseguito sull'intero dataset prima del rilascio in produzione.
- **Contesto d'Uso:** È il protocollo tradizionale e maggiormente diffuso nell'apprendimento supervisionato standard.
---
### Online o Incremental Learning

L'**Online Learning** (o _Apprendimento Incrementale_) elabora i dati in modo sequenziale, **un esempio alla volta o in piccoli blocchi** (_mini-batch_).

![[Pasted image 20261012142339.png]]
#### Vantaggi e Meccanismi
- **Gestione dei Flussi Continuati (Stream Data):** Risulta essenziale per dati generati in tempo reale (come i dati provenienti da sensori).
- **Efficienza di Calcolo e Memoria:** Ciascun passaggio di apprendimento è rapido ed economico dal punto di vista computazionale. Permette di addestrare modelli su **dataset giganteschi** (_huge datasets_) che non possono essere caricati per intero nella memoria RAM di una singola macchina.
- **Risparmio di Memoria di Archiviazione:** Una volta aggiornati i parametri del modello con una nuova istanza, quest'ultima può essere **scartata** per liberare spazio, a meno che non si desideri mantenere la possibilità di ripristinare uno stato precedente2.
- **Funzionamento nel Supervised Learning (es. Filtro Spam Online):**
    1. Il sistema osserva un'istanza $x_t$.
    2. Predice la classe tramite l'ipotesi corrente $g_t(x_t)$.
    3. Riceve la vera etichetta $y_t$ dall'utente.
    4. Calcola la funzione di perdita (_loss_).
    5. Aggiorna l'ipotesi in $g_{t+1}$ per minimizzare la perdita cumulativa nel tempo.

---
### Active Learning (AL)

L'**Active Learning** è un caso speciale di apprendimento supervisionato in cui il modello **seleziona attivamente le istanze più informative** da un insieme di dati non etichettati e richiede ad un oracolo (un esperto umano) di etichettarle.

![[Pasted image 20261012142425.png]]
#### Obiettivo e Ciclo di Vita
- **Obiettivo:** Ottenere un'elevata accuratezza del modello riducendo al minimo il numero di dati etichettati, ponendo "domande strategiche".
- **Contesto Applicativo:** Risulta ideale quando i dati grezzi non etichettati sono abbondanti ed economici, ma il processo di annotazione manuale è estremamente **costoso o lento**.
- **Ciclo dell'Active Learning:**
    1. Un modello iniziale esegue predizioni su un pool di dati non etichettati.
    2. Un algoritmo di campionamento (_Sampling Data_) seleziona i punti dati più informativi4.
    3. L'annotatore umano etichetta i punti scelti.
    4. I nuovi dati etichettati vengono aggiunti al dataset di training per riaddestrare e aggiornare il modello.
#### Strategie di Interrogazione (Query Strategies)

| Strategia                    | Meccanismo di Selezione                                                                                                                      | Esempio Pratico                                                                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Uncertainty Sampling**     | Seleziona gli esempi per cui il modello presenta il **minore grado di certezza** nella predizione.                                           | In un classificatore binario, un campione con probabilità predetta $0.51$ vs $0.49$ viene selezionato prima di uno con $0.99$ vs $0.01$. |
| **Query by Committee (QBC)** | Mantiene un comitato di modelli diversi. Viene selezionato l'esempio su cui si registra il **massimo disaccordo** tra i membri del comitato. | Diversi classificatori addestrati sui dati correnti votano la classe; le istanze a voto discorde vengono inviate all'annotatore.         |
| **Diversity Sampling**       | Seleziona esempi tra loro dissimili per garantire un'**ampia copertura** della distribuzione nello spazio delle feature.                     | Evita di richiedere etichette per campioni ridondanti o molto simili tra loro.                                                           |
#### Applicazioni Pratiche dell'Active Learning
- **Ambito Sanitario (Healthcare):** Etichettare risonanze magnetiche (MRI) o vetrini patologici richiede il lavoro di radiologi ed esperti medici costosi. L'Active Learning seleziona solo i casi limite e le diagnosi incerte da sottoporre agli specialisti.
- **Classificazione di Documenti:** In ambito legale, permette di inviare ai revisori umani soltanto i contratti o i documenti giuridici dai casi marginali (_borderline_).
- **Computer Vision:** Nell'Object Detection, seleziona le immagini contenenti bounding box sovrapposte o poco chiare per l'annotazione.
- **Elaborazione del Linguaggio Naturale (NLP):** Identifica frasi ambigue o espressioni slang che necessitano di chiarimento da parte di un utente umano.
---
#### Confronto Sintetico tra i Protocolli

| Protocollo          | Modalità di Inserimento Dati                    | Gestione Etichette / Costi                   | Caso d'Uso Ideale                                                      |
| ------------------- | ----------------------------------------------- | -------------------------------------------- | ---------------------------------------------------------------------- |
| **Batch Learning**  | Tutti i dati contemporaneamente                 | Richiede dataset pre-etichettato completo    | Dataset di dimensioni contenute/medie, aggiornamenti periodici         |
| **Online Learning** | Sequenziale (istanza per istanza o mini-batch)  | Riceve feedback continuo o etichette al volo | Flussi di dati in tempo reale, memoria RAM limitata, dati enormi       |
| **Active Learning** | Iterativo e strategico dai dati non etichettati | Minimizza lo sforzo di etichettatura umana   | Grandi moli di dati grezzi non etichettati e annotazione umana costosa |
### Apprendimento Induttivo e Bias Induttivo

#### I Tre Modi del Ragionamento Inferenziale

Nella logica e nell'Intelligenza Artificiale, la conoscenza viene derivata attraverso tre modalità principali di inferenza: **Deduzione**, **Induzione** e **Abduzione**.

##### Deduzione (Deduction)

- **Struttura:** Deriva una conclusione logicamente valida e necessaria a partire da presupposti generali (regole) e da un caso noto (_Top-Down_).
- **Schema Logico:** $\text{Regola} + \text{Caso} \implies \text{Conclusione}$ ($A \to B$, osservazione $A \implies B$)1.
- **Proprietà:** È **monotona** (l'aggiunta di nuove premesse non può invalidare conclusioni già dedotte) e garantisce la validità logica assoluta.
- **Esempio & Ruolo nell'IA:** _"Tutti gli uccelli hanno le ali. Tweety è un uccello_ $\implies$ _Tweety ha le ali."_ È impiegata nel ragionamento simbolico, nei sistemi esperti e nella dimostrazione automatica di teoremi.

##### Induzione (Induction)

- **Struttura:** Osserva casi particolari di causa-effetto per derivare generalizzazioni o regole ampie (_Bottom-Up_).
- **Schema Logico:** $\text{Casi Osservati} \implies \text{Regola Generale}$ ($A_1 \to B, A_2 \to B, A_3 \to B \implies A \to B$).
- **Proprietà:** È **non monotona** (nuove osservazioni possono smentire la regola) e la conclusione è **probabile o plausibile**, ma non matematicamente certa.
- **Esempio & Ruolo nell'IA:** _"Tweety ha le ali, Polly ha le ali, altri uccelli osservati hanno le ali_ $\implies$ _In generale gli uccelli hanno le ali."_ Costituisce la base fondamentale del **Machine Learning** (apprendimento da esempi).

##### Abduzione (Abduction)

- **Struttura:** Ricerca la migliore causa o spiegazione plausibile a partire dai dati osservati e da una teoria di background.
- **Schema Logico:** $\text{Regola} + \text{Effetto/Osservazione} \implies \text{Spiegazione Plausibile}$ ($C \to D$, osservazione $D \implies C$)3. Formulazione: $T \cup A \models B$ mantenendo la consistenza di $T \cup A$.
- **Proprietà:** È **non monotona** (nuove prove possono invalidare una spiegazione accettata). La conclusione è un'ipotesi esplicativa, non una conseguenza necessaria.
- **Esempio & Ruolo nell'IA:** _"Se un animale è un uccello di solito ha le ali. Tweety ha le ali_ $\implies$ _Forse Tweety è un uccello."_ Trova applicazione nella diagnosi medica, nella generazione di ipotesi e nella _Explainable AI_ (XAI) per comprendere le decisioni dei modelli.

---

#### Apprendimento di Concetti (Concept Learning)

L'**Apprendimento di Concetti** consiste nell'acquisire automaticamente la definizione generale di una classe o concetto target $c$ a partire da un insieme di esempi di addestramento etichettati come positivi (membri del concetto) o negativi (non membri).

##### Formulazione del Task

- **Scopo:** Inferire una funzione booleana $c: \mathcal{X} \to \{0, 1\}$ dai dati di training4.
- **Esempio** **EnjoySport****:** Apprendere il concetto target _"giornate in cui ad Aldo piace fare sport"_ analizzando attributi meteorologici (Sky, AirTemp, Humidity, Wind, Water, Forecast).

##### Terminologia e Definizioni Chiave

- **Copertura di un'istanza:** Un'ipotesi $h$ _copre_ l'istanza $x$ se $h(x) = 1$.
- **Ipotesi Completa:** Copre tutti gli esempi positivi ($c(x) = 1 \implies \text{copre}(h, x)$).
- **Ipotesi Consistente:** Non copre alcun esempio negativo ($c(x) = 0 \implies \neg \text{copre}(h, x)$).
- **Ipotesi Coerente (Consistent with D):** Un'ipotesi $h$ è coerente con un training set $D$ se è sia completa che consistente ($h(x) = c(x), \forall x \in D$).
- **Concept Learning come Ricerca:** L'apprendimento equivale ad effettuare una ricerca, all'interno dello spazio delle ipotesi $H$, dell'ipotesi che meglio si adatta ai dati. Lo spazio $H$ è definito implicitamente dalla rappresentazione scelta dal progettista dell'algoritmo.

##### Assunzione dell'Apprendimento Induttivo (Inductive Learning Hypothesis)

_"Ogni ipotesi trovata che approssima la funzione target_ $c$ _correttamente su un insieme di esempi sufficientemente grande approssimerà bene la funzione target anche sugli esempi non osservati."

---
#### Il Bias Induttivo (Inductive Bias)

Per un insieme finito di punti dati esistono **infinite ipotesi** teoricamente capaci di interpolarli (ad esempio, tra due punti nel piano cartesiano passano infinite curve). Senza ulteriori assunzioni, i soli dati di addestramento non sono sufficienti a giustificare le predizioni dell'algoritmo su nuove istanze.

![[Pasted image 20261012154159.png]]
##### Definizione Informale e Formale
- **Definizione Informale:** Il **bias induttivo** è l'insieme delle assunzioni a priori che un algoritmo di apprendimento utilizza per fare previsioni oltre i dati su cui è stato addestrato, riducendo lo spazio di ricerca e prioritizzando alcune ipotesi.
- **Definizione Formale:** Sia $L$ un algoritmo di apprendimento, $\mathcal{X}$ l'insieme delle istanze, $c$ il concetto target e $D_c = \{\langle x, c(x) \rangle\}$ il training set. Sia $L(x_i, D_c)$ la classificazione assegnata ad una nuova istanza $x_i$ da $L$.

L'inferenza induttiva si esprime come $(D_c \land x_i) \succ L(x_i, D_c)$. Il **bias induttivo** di $L$ è l'insieme minimo di asserzioni $B$ tale che valga la **deduzione logica**: $$(B \land D_c \land x_i) \vdash L(x_i, D_c)$$ Il bias $B$ costituisce l'insieme di premesse aggiuntive necessarie a trasformare l'inferenza induttiva in una dimostrazione deduttiva rigorosa.

##### Salto Induttivo (Inductive Leap) e Teorema No-Free-Lunch

- **Salto Induttivo:** È il passaggio generalizzante attraverso cui il modello, grazie alle proprie assunzioni a priori (bias), classifica istanze non viste.
- **Teorema No-Free-Lunch (1997):** Dimostra che **non esiste un bias induttivo universalmente ottimale** capace di generalizzare per qualsiasi compito. Assunzioni ottimali per un problema possono rivelarsi inadeguate per un altro. Questo spiega la necessità di adottare architetture e algoritmi specifici in base alla natura dei dati (es. CNN per immagini, RNN/Transformer per sequenze).

---

#### Categorie di Bias Induttivo

I bias induttivi applicati dai modelli di Machine Learning si dividono in due macro-categorie:

| Categoria                                    | Descrizione                                                                          | Meccanismo di Azione                                                             | Esempi di Algoritmi                                                                                                                                                                                                                                 |
| -------------------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Restriction Bias** _(Bias di Restrizione)_ | Limita lo spazio delle ipotesi $H$ considerate dall'algoritmo.                       | Esclude a priori intere classi di funzioni prima dell'osservazione dei dati.     | **Regressione Lineare:** limita le ipotesi alle sole relazioni lineari.<br>**Alberi Decisionali:** assumono decisioni tramite sequenze di domande binarie.<br>**k-NN:** assume che istanze vicine nello spazio delle feature abbiano output simili. |
| **Preference Bias** _(Bias di Preferenza)_   | Non limita lo spazio $H$, ma esprime una preferenza o un ordinamento tra le ipotesi. | Preferisce alcune ipotesi rispetto ad altre (es. applicando il Rasoio di Occam). | **Algoritmo ID3:** esprime una preferenza per alberi di decisione più corti e semplici rispetto ad alberi complessi.                                                                                                                                |

Esempio di Regressione Lineare:
![[Pasted image 20261012154255.png]]
---

#### Vantaggi e Sfide del Bias Induttivo

Il bilanciamento della forza del bias induttivo determina le capacità di generalizzazione e la stabilità del modello.

##### Vantaggi

1. **Apprendimento da dataset limitati:** Permette di classificare istanze noniste anche con pochi esempi di addestramento.
2. **Guida nella ricerca:** Aiuta l'algoritmo a selezionare un'ipotesi plausibile tra le innumerevoli coerenti con i dati.
3. **Prevenzione dell'Overfitting:** Impedisce al modello di modellare il rumore nei dati facendo preferire soluzioni più semplici.

##### Sfide e Compromesso Bias-Varianza

- **Bias Troppo Debole:** Il modello si adatta eccessivamente ai dati di training (_overfitting_), memorizzando il rumore e perdendo capacità di generalizzazione.
- **Bias Troppo Forte:** Il modello impone vincoli rigidi e non realistici, risultando incapace di catturare i pattern fondamentali dei dati (_underfitting_).
- **Relazione con la Quantità di Dati:** In presenza di pochi dati è necessario un bias induttivo forte; al contrario, con dataset di grandi dimensioni, un bias troppo rigido rischia di compromettere le prestazioni.

### Inquadramento e Proprietà dei Modelli ad Albero (_Tree Models_)

I **modelli basati su alberi** (_Tree Models_) costituiscono una delle famiglie di algoritmi più popolari nell'ambito dell'Apprendimento Supervisionato. Essi vengono impiegati sia per task di **classificazione** (target discreto) sia di **regressione** (target continuo), oltre a trovare applicazione nel _ranking_, nella stima di probabilità e nel _clustering_.

>[!NOTE]
>
>Definizione Formale: Modello ad Albero
>
Un albero di decisione è un modello **non lineare** e **parametrico a tratti** che partiziona ricorsivamente lo spazio delle feature $\mathcal{X}$ in regioni disgiunte, associando a ciascuna regione finale (foglia) un'etichetta di classe $c \in \mathcal{C}$ oppure un valore reale stimato $\hat{y} \in \mathbb{R}$.

#### Caratteristiche Principali

1. **Elevata Interpretabilità (****White-Box Models****)**: La struttura gerarchica dell'albero rispecchia direttamente i processi decisionali umani, rendendo il modello facilmente ispezionabile e traducibile in regole logiche _IF-THEN_.
2. **Gestione Nativa di Dati Eterogenei**: Gli alberi di decisione possono elaborare simultaneamente attributi **categorici/discreti** (es. $Color \in \{\text{red}, \text{blue}, \text{green}\}$) e **numerici/continui** (es. $Height \in \mathbb{R}$) senza richiedere preventive trasformazioni o normalizzazioni.
3. **Assenza di Assunzioni Distribuzionali**: Non presuppongono la linearità dei dati o specifiche distribuzioni di probabilità sottostanti (a differenza dei modelli lineari o della regressione logistica).

---

### Il Linguaggio Attributo-Valore e la Sintassi dell'Albero

Per formalizzare la struttura di un albero, si adotta il **Linguaggio Attributo-Valore** (_Attribute-Value Language_).

>[!INFO]
>
>Rappresentazione formale delle istanze e dei letterali
>
>Sia $\mathcal{X}$ lo spazio delle istanze. Ogni istanza $\mathbf{x} \in \mathcal{X}$ è descritta da un vettore fisso di $d$ coppie $(\text{Attributo}, \text{Valore})$: $$\mathbf{x} = (X_1 = v_1, X_2 = v_2, \dots, X_d = v_d)$$ Un **letteral** (o _test_) è un'espressione logica definita su un attributo $X_j$:
>
>- Per attributi **discreti**: espressioni di uguaglianza del tipo $X_j = v$ oppure appartenenza a un insieme $X_j \in S$.
>- Per attributi **continui**: disuguaglianze del tipo $X_j \le t$ oppure $X_j > t$, dove $t \in \mathbb{R}$ è detta soglia (_threshold_).

![[Pasted image 20261019153852.png]]
#### Elementi Costitutivi della Struttura Grafica
- **Nodo Radice (**Root Node)**: Il nodo sommitale che contiene l'intero dataset di addestramento iniziale $D$.
- **Nodi Interni / Decisionali (Decision Nodes)**: Nodi intermedi etichettati con una feature $X_j$ su cui viene effettuato un test di split.
- **Rami (Branches)**: Connessioni uscenti da un nodo decisionale, ciascuna etichettata da un letterale che rappresenta l'esito del test. L'insieme dei letterali associati alle branche uscenti da un nodo costituisce lo **split**.
- **Nodi Foglia (Leaf Nodes)**: Nodi terminali privi di figli. Ogni foglia memorizza l'output predetto: una classe $\hat{c}(\mathbf{x})$ per problemi di classificazione o un valore medio $\hat{y}$ per problemi di regressione.

---

### Segmentazione dello Spazio delle Istanze e Rappresentazione DNF

Dal punto di vista della logica matematica, esiste una corrispondenza biunivoca tra la struttura ad albero e le formule della logica proposizionale.

>[!NOTE]
>
>#### Cammino e Segmento dello Spazio delle Istanze
>
>Ogni foglia $L_k$ dell'albero corrisponde a un unico **cammino** (_path_) che parte dalla radice e la raggiunge. Questo cammino definisce una **congiunzione di letterali**: $$\phi_k(\mathbf{x}) = \bigwedge_{j \in \text{path}(L_k)} \text{literal}_j$$ L'estensione di tale congiunzione (ovvero l'insieme di istanze $\mathbf{x} \in \mathcal{X}$ che la soddisfano) è detta **segmento dello spazio delle istanze** (_instance space segment_) associato alla foglia.

![[instance_space_partition.png]]
#### Conversione dell'Albero in Forma Normale Disgiuntiva (DNF)

Un albero di classificazione per un concetto booleano $C \in \{+, -\}$ può essere convertito in un'espressione logica equivalente in **Forma Normale Disgiuntiva (DNF)** prendendo la disgiunzione ($\lor$) delle congiunzioni relative a tutte le foglie etichettate come positive ($+$):

$$DNF(T) = \bigvee_{k \in \text{Leaves}^+} \phi_k(\mathbf{x})$$

>[!EXAMPLE]
>
>Esempio Pratico: Conversione DNF del dataset _Tennis_
>
>Considerando l'albero di decisione finale sul dataset _PlayTennis_:
>
>- **Ramo 1**: $(\text{Outlook}=\text{sunny}) \land (\text{Humidity} \le 75) \implies \text{Play}=\text{Yes}$
>- **Ramo 2**: $(\text{Outlook}=\text{overcast}) \implies \text{Play}=\text{Yes}$
>- **Ramo 3**: $(\text{Outlook}=\text{rain}) \land (\text{Windy}=\text{False}) \implies \text{Play}=\text{Yes}$
>
>L'espressione DNF complessiva del concetto target $\text{PlayTennis} = \text{Yes}$ è: $$DNF = (\text{Outlook}=\text{sunny} \land \text{Humidity} \le 75) \lor (\text{Outlook}=\text{overcast}) \lor (\text{Outlook}=\text{rain} \land \text{Windy}=\text{False})$$
>
![[Pasted image 20261019154558.png]]

---

### Teorema dell'Espressività Massima e Bias Induttivo della Profondità

Perché gli alberi di decisione sono così efficaci nel separare concetti complessi e non linearmente separabili? La risposta risiede nel loro potere espressivo.

>[!NOTE]
>
Teorema dell'Espressività Massima
>
Poiché qualsiasi funzione booleana finita $f: \{0,1\}^d \to \{0,1\}$ può essere riscritta in modo equivalente in Forma Normale Disgiuntiva (DNF), segue che **gli alberi di decisione presentano la massima espressività possibile nel discreto**. L'unico insieme di dati che un albero di decisione _non_ è in grado di separare perfettamente è un dataset contenente **incoerenze** (ossia la medesima istanza $\mathbf{x}$ presente due volte con etichette $y$ opposte).

>[!WARNING]
>
Il Rischio della Memorizzazione (Overfitting Puro)
>
L'estrema espressività del linguaggio delle ipotesi costituisce un'arma a doppio taglio. Sia $\Delta$ la disgiunzione di tutti gli esempi di addestramento positivi: $$\Delta = \bigvee_{i : y_i = +1} (\mathbf{x} = \mathbf{x}_i)$$ L'ipotesi $\Delta$ è in forma DNF e copre perfettamente tutti gli esempi positivi di addestramento, ma **non generalizza affatto**: si limita a memorizzare (_memorize_) il dataset.

#### Il Bias Induttivo della Profondità (_Tree Depth_)

Per evitare che l'algoritmo si limiti a memorizzare i dati, occorre introdurre un **bias induttivo** (_inductive bias_). Negli alberi di decisione, il bias induttivo primario è rappresentato dalla **profondità dell'albero** (_tree depth_) e dalla preferenza per alberi di dimensioni ridotte (principio del Rasoio di Occam).

$${\text{Profondità dell'albero}} \iff {\text{Complessità dell'ipotesi}}$$
![[tree_depth_bias_variance.png]]

- **Profondità insufficiente**: Il modello soffre di **Underfitting** (alto bias). Le regioni dello spazio sono troppo ampie e si verifica un'eccessiva generalizzazione10.
- **Profondità eccessiva**: Il modello soffre di **Overfitting** (alta varianza). L'albero isola i singoli punti dati isolando anche il rumore casuale.

---

### L'Algoritmo Generale di Induzione: `GrowTree(D, F)`

Costruire l'albero di decisione più piccolo in assoluto coerente con un dataset è un problema **NP-completo**. Di conseguenza, gli algoritmi pratici utilizzano una strategia di ricerca locale euristica di tipo **Top-Down**, guidata dal paradigma ricorsivo _Divide-and-Conquer_.

>[!INFO]
>
Pseudocodice Formale: Algoritmo `GrowTree`
>
```
Algorithm GrowTree(D, F):
    Input: 
        D : insieme degli esempi di addestramento
        F : insieme delle feature disponibili
    Output: 
        T : albero di decisione con foglie etichettate

    1: if Homogeneous(D) then
    2:     return Leaf labeled with Label(D)
    3: end if
    4: S <- BestSplit(D, F)
    5: Partiziona D nei sottoinsiemi D_1, D_2, ..., D_m secondo i letterali in S
    6: for ciascun sottoinsieme D_i do
    7:     if D_i != NULL then
    8:         T_i <- GrowTree(D_i, F)
    9:     else
   10:         T_i <- Foglia etichettata con Label(D) # (classe maggioritaria del genitore)
   11:     end if
   12: end for
   13: return Albero con radice S e sottoalberi figli T_1, T_2, ..., T_m
```
_(Fonte: riadattato dalle slide del corso (6 - Decision Trees.pdf, pagina 20))_

#### Le Tre Funzioni Astratte Fondamentali

L'algoritmo generale si basa su tre funzioni primitive il cui comportamento specifico dipende dalla natura del task (classificazione o regressione):

1. **Homogeneous(D)**: Restituisce `TRUE` se gli esempi in $D$ sono sufficientemente puri/omogenei da giustificare l'arresto della ricorsione:
    - _Classificazione_: Gli esempi appartengono tutti (o quasi tutti) a una singola classe $c_i$.
    - _Regressione_: La varianza dei valori target $y \in D$ è inferiore a una soglia prestabilita $\epsilon$.
2. **Label(D)**: Restituisce l'etichetta da assegnare alla foglia:
    - _Classificazione_: La **classe maggioritaria** presente in $D$.
    - _Regressione_: La **media** o la **mediana** dei valori target continui in $D$.
3. **BestSplit(D, F)**: Seleziona il miglior test/letterale $S$ da porre alla radice del sottoalbero corrente per partizionare $D$ nel modo più efficace possibile.

>[!WARNING]
>
Natura Greedy dell'Algoritmo Top-Down
>
La procedura `GrowTree` è un algoritmo **greedy** (miope): ad ogni passo ricorsivo sceglie lo split localmente ottimale sulla base dell'informazione al momento disponibile, **senza effettuare mai alcun backtracking**. Questa scelta euristica consente di costruire alberi accurati in tempo computazionale contenuto, ma non garantisce il raggiungimento dell'ottimo globale (ossia dell'albero complessivamente più piccolo).

---

### Sintesi e Pro & Contro del Modello ad Albero

| Dimensione        | Analisi Dettagliata                                                                                                                                                                                                                                                                                                                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Vantaggi (+)**  | • **Interpretabilità diretta**: Convertibile in regole logiche DNF leggibili dall'uomo.<br>• **Eterogeneità dei dati**: Gestisce nativamente attributi categorici e numerici senza bisogno di normalizzazione.<br>• **Velocità di Inferenza**: La classificazione di un'istanza richiede tempo $O(\text{profondità}) = O(\log_2 \|L\|)$, dove $\|L\|$ è il numero di foglie (per un albero bilanciato).          |
| **Svantaggi (-)** | • **Mancanza di Backtracking**: Gli errori di split commessi ai livelli alti dell'albero non possono essere corretti nei livelli sottostanti.<br>• **Propensione all'Overfitting**: Se lasciato crescere senza vincoli, l'albero adatta il rumore memorizzando i dati.<br>• **Instabilità (Alta Varianza)**: Piccole variazioni nel training set possono modificare radicalmente l'intera struttura dell'albero. |
### Il Concetto di Omogeneità e la Formalizzazione dell'Impurità

Durante il processo ricorsivo di induzione di un albero di decisione (`GrowTree`), il problema fondamentale risiede nella funzione `BestSplit(D, F)`: **come selezionare l'attributo migliore su cui effettuare lo split ad ogni nodo?**

L'obiettivo geometrico ed informativo dello split è partizionare un insieme di dati eterogeneo $D$ in sottoinsiemi $D_1, D_2, \dots, D_n$ via via più **puri** ( od **omogenei**), ovvero nodi in cui le istanze appartengano prevalentemente (o esclusivamente) a una singola classe $c_j \in \mathcal{C}$.

![[node_impurity_split.png]]

>[!NOTE]
>
Definizione Formale: Probabilità Empirica e Nodo Puro
>
Sia $D$ un insieme di $N = |D|$ esempi di addestramento attribuiti a $k$ classi disgiunte $\{c_1, c_2, \dots, c_k\}$. La **probabilità empirica** che un'istanza estratta casualmente da $D$ appartenga alla classe $c_j$ è definita come la frequenza relativa: $$P(c_j) = p_j = \frac{|D_{c_j}|}{|D|}, \quad \text{con } \sum_{j=1}^{k} p_j = 1$$ Un nodo (o sottoinsieme $D$) si definisce **perfettamente puro** se la massa di probabilità è concentrata interamente su una singola classe $c_i$: $$\exists \, c_i : P(c_i) = 1 \quad \implies \quad P(c_j) = 0 \quad \forall j \neq i$$

#### Requisiti Matematici per una Misura di Impurità $I(D)$

Una generica funzione di impurità $I(D) = f(p_1, p_2, \dots, p_k)$ deve soddisfare tre proprietà fondamentali:

1. **Minimo Assoluto (**$I(D) = 0$**)**: Raggiunto se e solo se il nodo è perfettamente puro ($\exists p_i = 1$).
2. **Massimo Assoluto (**$I(D) = I_{\max}$**)**: Raggiunto quando le classi sono perfettamente equiprobabili e distribuite in modo uniforme: $$p_1 = p_2 = \dots = p_k = \frac{1}{k}$$
3. **Concavità e Simmetria**: La funzione deve essere simmetrica rispetto alle permutazioni delle probabilità $p_j$ e decrescere in modo continuo man mano che ci si allontana dalla condizione di massima incertezza.

>[!INFO]
>
Misura Elementare: Errore della Classe Minoritaria (_Minority Class Error_)
>
La misura di impurità più semplice corrisponde al tasso di errore di misclassificazione ottenuto assegnando al nodo l'etichetta della classe maggioritaria. Nel caso binario ($k=2$, con $p_+ = p$ e $p_- = 1-p$): $$E(D) = \min(p_+, 1-p_+)$$ Sebbene intuitivo, l'errore di misclassificazione presenta limiti matematici (mancanza di stretta concavità) che lo rendono poco efficace nel guidare la ricerca guidata dallo split rispetto all'Entropia e all'Indice di Gini.

---

### Entropia di Shannon e Guadagno di Informazione (_Information Gain_)

L'**Entropia** è la misura fondamentale mutata dalla Teoria dell'Informazione di Shannon (1948) per caratterizzare l'incertezza o l'impurità contenuta in una collezione di dati.

>[!NOTE]
>
Definizione Formale: Entropia di Shannon $H(D)$
>
Sia $C$ una variabile casuale discreta che rappresenta la classe di un'istanza selezionata casualmente con probabilità uniforme dal dataset $D$. L'**Entropia** $H(D)$ della distribuzione delle classi in $D$ è definita come: $$H(D) = H(C) = -\sum_{j=1}^{k} P(c_j) \log_2 P(c_j)$$ Convenzione analitica: $0 \log_2 0 \equiv 0$ (poiché $\lim_{p \to 0^+} p \log_2 p = 0$).

![[entropy_shannon_curve.png]]

>[!INFO]
>
Caso Particolare: Entropia Binaria e Valori Limite
>
Per una classificazione booleana ($k=2$) con proporzione di positivi $p_+$ e negativi $p_- = 1 - p_+$: $$H(D) = -p_+ \log_2 p_+ - (1 - p_+) \log_2 (1 - p_+)$$
>
>- **Purezza Massima (**$p_+=1$ **oppure** $p_+=0$**)**: $H(D) = -1 \log_2 1 - 0 \log_2 0 = 0 \text{ bit}$. Nessuna incertezza.
>- **Massima Impurità (**$p_+=0.5$**,** $p_-=0.5$**)**: $H(D) = -0.5 \log_2(0.5) - 0.5 \log_2(0.5) = 0.5 + 0.5 = 1 \text{ bit}$.
>- **Caso Generale (**$k > 2$ **classi)**: L'entropia massima è pari a $H_{\max}(D) = \log_2 k$, ottenuta per la distribuzione uniforme $P(c_j) = \frac{1}{k}, \forall j$.

Interpretazione Teorico-Informativa

L'entropia $H(D)$ specifica il **numero medio minimo di bit di informazione** necessari per codificare, senza perdita, la classe di un membro arbitrario estratto da $D$.

- Se $p_+ = 1$, il ricevitore sa già che l'esempio estratto è positivo: non occorre trasmettere alcun messaggio ($0 \text{ bit}$).
- Se $p_+ = 0.5$, occorre esattamente $1 \text{ bit}$ (es. `0` per negativo, `1` per positivo).

---

Guadagno di Informazione (_Information Gain_)

Per valutare l'efficacia di un test di split basato su un attributo candidato $X$, si misura la riduzione di entropia da esso prodotta.

>[!MATH]
>
Formule dell'Entropia Condizionata e dell'Information Gain
>
Sia $X$ un attributo con $n$ possibili esiti che partiziona il dataset $D$ nei sottoinsiemi $D_1, D_2, \dots, D_n$.
>
>1. **Entropia Residua / Pesata dei Figli (**$H_X(D)$**)**: L'entropia attesa dopo il partizionamento tramite $X$ è la media pesata dell'entropia di ciascun sottoinsieme $D_i$: $$H_X(D) = \sum_{i=1}^{n} \frac{|D_i|}{|D|} H(D_i)$$
>2. **Information Gain (**$Gain(D, X)$**)**: Definito come la differenza tra l'entropia del nodo padre e l'entropia ponderata dei nodi figli: $$Gain(D, X) = H(D) - H_X(D) = Entropy_{parent} - Entropy_{children}$$
>
_Significato fisico_: $Gain(D, X)$ rappresenta il numero di bit risparmiati nella codifica della classe target grazie alla conoscenza del valore dell'attributo $X$. L'algoritmo **ID3** seleziona ad ogni nodo l'attributo $X$ che massimizza $Gain(D, X)$.

>[!EXAMPLE]
>
Calcolo Passo-Passo dell'Information Gain (Dataset _PlayTennis_)
>
Consideriamo il dataset _PlayTennis_ contenente $N = 14$ esempi ($9$ Positivi `P`, $5$ Negativi `N`).
>
**Passo 1: Entropia del Nodo Padre** $H(D)$ $$H(D) = H(9+, 5-) = -\frac{9}{14} \log_2 \left(\frac{9}{14}\right) - \frac{5}{14} \log_2 \left(\frac{5}{14}\right) \approx 0.940 \text{ bit}$$
>
**Passo 2: Valutazione del Test sull'Attributo** $X = \text{Windy} \in \{\text{False}, \text{True}\}$**$**
>
>- Ramo $\text{Windy} = \text{False} \implies D_F = [6+, 2-]$ ($|D_F| = 8$): $$H(D_F) = -\frac{6}{8}\log_2\left(\frac{6}{8}\right) - \frac{2}{8}\log_2\left(\frac{2}{8}\right) \approx 0.811 \text{ bit}$$
>- Ramo $\text{Windy} = \text{True} \implies D_T = [3+, 3-]$ ($|D_T| = 6$): $$H(D_T) = -\frac{3}{6}\log_2\left(\frac{3}{6}\right) - \frac{3}{6}\log_2\left(\frac{3}{6}\right) = 1.000 \text{ bit}$$
>- Entropia pesata $H_{\text{Windy}}(D)$: $$H_{\text{Windy}}(D) = \frac{8}{14} \cdot H(D_F) + \frac{6}{14} \cdot H(D_T) = \frac{8}{14}(0.811) + \frac{6}{14}(1.000) \approx 0.892 \text{ bit}$$
>- Guadagno di Informazione per $Windy$: $$Gain(D, \text{Windy}) = 0.940 - 0.892 = 0.048 \text{ bit}$$
>
**Passo 3: Valutazione del Test sull'Attributo** $X = \text{Outlook} \in \{\text{sunny}, \text{overcast}, \text{rain}\}$**$**
>
>- $D_{\text{sunny}} = [2+, 3-] \, (|D_{\text{sunny}}|=5) \implies H(D_{\text{sunny}}) \approx 0.971 \text{ bit}$
>- $D_{\text{overcast}} = [4+, 0-] \, (|D_{\text{overcast}}|=4) \implies H(D_{\text{overcast}}) = 0.000 \text{ bit}$ (Nodo Puro!)
>- $D_{\text{rain}} = [3+, 2-] \, (|D_{\text{rain}}|=5) \implies H(D_{\text{rain}}) \approx 0.971 \text{ bit}$
>- Entropia pesata $H_{\text{Outlook}}(D)$: $$H_{\text{Outlook}}(D) = \frac{5}{14}(0.971) + \frac{4}{14}(0.000) + \frac{5}{14}(0.971) \approx 0.694 \text{ bit}$$
>- Guadagno di Informazione per $Outlook$: $$Gain(D, \text{Outlook}) = 0.940 - 0.694 = 0.246 \text{ bit}$$
>
**Confronto e Decisione alla Radice**:$$ \begin{aligned} \text{Gain}(D, \text{Outlook}) &= 0.246 \text{ bit} \quad \star \text{ (Massimo)} \\ \text{Gain}(D, \text{Humidity}) &= 0.152 \text{ bit} \\ \text{Gain}(D, \text{Windy}) &= 0.048 \text{ bit} \\ \text{Gain}(D, \text{Temperature}) &= 0.029 \text{ bit} \end{aligned} $$ L'algoritmo seleziona l'attributo **Outlook** come radice dell'albero di decisione.

---

### Limiti dell'Information Gain e Correzione tramite Gain Ratio (C4.5) 

Nonostante la solidità teorica, l'Information Gain soffre di una grave patologia strutturale.

>[!WARNING]
>
L'Anomalia degli Attributi ad Alta Cardinalità (_High-Cardinality Bias_)
>
Si ipotizzi di includere nel dataset un attributo identificativo univoco (es. _ID Paziente_, _Nome Studente_, oppure la data esatta _Day_ID_). Poiché tale attributo assume un valore distinto per ogni istanza, esso genererà $N$ rami contenenti ciascuno **un singolo esempio** ($|D_i| = 1$).
>
>- Poiché ogni figlio contiene una sola istanza, esso è **perfettamente puro**: $H(D_i) = 0, \forall i$.
>- L'entropia pesata risultante sarà **nulla**: $H_X(D) = \sum \frac{1}{N} (0) = 0$.
>- L'Information Gain raggiungerà il suo massimo teorico assoluto: $$Gain(D, \text{ID}) = H(D) - 0 = H(D)$$
>
L'algoritmo **ID3 sceglierà inevitabilmente l'ID come radice**, creando un albero "piatto" a $N$ rami che memorizza il training set senza apprendere alcuna regola generalizzabile.

---

#### Soluzione di Quinlan (C4.5): Split Information e Gain Ratio

Per correggere questa distorsione, J. R. Quinlan (1993) ha introdotto l'algoritmo **C4.5**, che penalizza i test che partizionano i dati in un numero elevato di rami.

>[!NOTE]
>
Definizione Formale: Split Information ($SplitInfo$)
>
La **Split Information** (o $H(X)$) misura l'entropia della distribuzione delle istanze tra i rami generati dall'attributo $X$, **indipendentemente dalle etichette di classe**: $$SplitInfo(D, X) = H(X) = -\sum_{i=1}^{n} \frac{|D_i|}{|D|} \log_2 \left( \frac{|D_i|}{|D|} \right)$$ dove $p_i = \frac{|D_i|}{|D|}$ rappresenta la frazione di esempi inviata al ramo $i$-esimo.

#### Significato di $SplitInfo(D, X)$

$SplitInfo$ risponde alla domanda: _"Se seleziono un'istanza a caso da_ $D$_, quanto è incerto il ramo che essa seguirà?"_

- **Partizione Bilanciata vs Sbilanciata**: Su $100$ esempi divisi su $2$ rami:
    - Divisione bilanciata ($50/50$): $SplitInfo = -0.5 \log_2 0.5 - 0.5 \log_2 0.5 = 1.0 \text{ bit}$.
    - Divisione sbilanciata ($90/10$): $SplitInfo \approx 0.469 \text{ bit}$.
- **Dipendenza dal Numero di Rami**: Per $n$ rami equiprobabili ($|D_i| = \frac{|D|}{n}$): $$SplitInfo(D, X) = -\sum_{i=1}^{n} \frac{1}{n} \log_2 \left(\frac{1}{n}\right) = \log_2(n)$$ All'aumentare del numero di rami $n$, la $SplitInfo$ cresce in modo logaritmico (es. $2$ rami $\implies 1 \text{ bit}$, $4$ rami $\implies 2 \text{ bit}$, $8$ rami $\implies 3 \text{ bit}$).

>[!MATH]
>
Formulazione del Rapporto di Guadagno (_Gain Ratio_)
>
Il **Gain Ratio** normalizza il Guadagno di Informazione dividendolo per la $SplitInfo$ dell'attributo: $$GainRatio(D, X) = \frac{Gain(D, X)}{SplitInfo(D, X)}$$
>
>- **Effetto Correttivo**: Un attributo con molti valori distinti produrrà un denominatore $SplitInfo$ molto alto, riducendo drasticamente il valore complessivo del $GainRatio$ e prevenendo la selezione di chiavi/ID univoci.
>- **Intervallo di Validità**: Definito per $SplitInfo(D, X) > 0$. Il valore risultante soddisfa $0 \le GainRatio(D, X) \le 1$.

>[!EXAMPLE]
>
Calcolo del Gain Ratio su _PlayTennis_ ($N = 14$)
>
**1. Attributo** $Windy$ **(**$2$ **rami:** $D_{\text{False}}=8, D_{\text{True}}=6$**)** $$SplitInfo(D, \text{Windy}) = -\frac{8}{14} \log_2\left(\frac{8}{14}\right) - \frac{6}{14} \log_2\left(\frac{6}{14}\right) \approx 0.985 \text{ bit}$$ $$GainRatio(D, \text{Windy}) = \frac{Gain(D, \text{Windy})}{SplitInfo(D, \text{Windy})} = \frac{0.048}{0.985} \approx 0.049$$
>
>**2. Attributo** $Outlook$ **(**$3$ **rami:** $D_{\text{sunny}}=5, D_{\text{overcast}}=4, D_{\text{rain}}=5$**)** $$SplitInfo(D, \text{Outlook}) = -\frac{5}{14}\log_2\left(\frac{5}{14}\right) - \frac{4}{14}\log_2\left(\frac{4}{14}\right) - \frac{5}{14}\log_2\left(\frac{5}{14}\right) \approx 1.577 \text{ bit}$$ $$GainRatio(D, \text{Outlook}) = \frac{Gain(D, \text{Outlook})}{SplitInfo(D, \text{Outlook})} = \frac{0.246}{1.577} \approx 0.156$$

| Attributo       | Information Gain ($Gain$) | Split Information ($SplitInfo$) | Gain Ratio ($GainRatio$)        |
| --------------- | ------------------------- | ------------------------------- | ------------------------------- |
| **Outlook**     | **0.247**                 | **1.577**                       | **0.156** $\star$ (Selezionato) |
| **Humidity**    | 0.152                     | 1.000                           | 0.152                           |
| **Wind**        | 0.048                     | 0.985                           | 0.049                           |
| **Temperature** | 0.029                     | 1.362                           | 0.021                           |

---

>[!WARNING]
>
La Salvaguardia di C4.5 per Evitare la Divisione per Zero
>
Un attributo con uno split estremamente sbilanciato (es. una branca con $N-1$ elementi e una con $1$ solo elemento) avrà una $SplitInfo$ vicina a zero. Questo potrebbe far schizzare il $GainRatio$ a valori elevati **non perché l'attributo sia utile, ma semplicemente perché il denominatore è piccolissimo**.
>
Per ovviare a questo problema, l'algoritmo **C4.5** adotta un'euristica a due fasi (Quinlan, 1986):
>
>1. Calcola l'Information Gain di **tutti** gli attributi disponibili.
>2. Filtra gli attributi scartando quelli con un $Gain$ **inferiore al Guadagno medio** calcolato su tutte le feature.
>3. Tra i soli attributi sopravvissuti (con $Gain$ sopra la media), seleziona quello che massimizza il $GainRatio$.

---

### L'Indice di Gini (CART)

L'**Indice di Gini** (_Gini Impurity_) è la misura di impurità utilizzata dall'algoritmo **CART** (_Classification And Regression Trees_, Breiman et al., 1984). Esso misura la frequenza con cui un elemento del dataset verrebbe etichettato in modo errato se la sua classe venisse assegnata casualmente in base alla distribuzione delle classi nel nodo.

>[!NOTE]
>
Definizione Formale: Indice di Gini
>
Per un dataset $D$ con $k$ classi e distribuzioni di probabilità empiriche $P(c_j) = p_j$, l'**Indice di Gini** è definito come: $$Gini(D) = 1 - \sum_{j=1}^{k} P(c_j)^2 = 1 - \sum_{j=1}^{k} p_j^2$$
>
Per una classificazione binaria ($k=2$, con $p_+ = p$ e $p_- = 1-p$): $$Gini(D) = 1 - p^2 - (1 - p)^2 = 2p - 2p^2 = 2p(1 - p)$$

>[!INFO]
>
Interpretazione Probabilistica dell'Indice di Gini
>
L'Indice di Gini ammette due derivazioni probabilistiche formali ed equivalenti:
>
**1. Estrazione di due campioni indipendenti**: Estraiamo due esempi da $D$ in modo indipendente. La probabilità che appartengano entrambi alla classe $c_j$ è $P(c_j)^2$. La probabilità che appartengano alla **stessa classe** è $\sum_{j=1}^{k} P(c_j)^2$. Di conseguenza: $$P(\text{Classi diverse}) = 1 - \sum_{j=1}^{k} P(c_j)^2 = Gini(D)$$
>
**2. Assegnazione casuale delle etichette (Classificatore Casuale)**: Se assegniamo a un'istanza appartenente alla vera classe $c_j$ una classe predetta estratta a sorte secondo la distribuzione del nodo, la probabilità di sbagliare è $(1 - P(c_j))$. Sommando su tutte le classi pesate per la loro probabilità reale: $$P(\text{Errore}) = \sum_{j=1}^{k} P(c_j) (1 - P(c_j)) = \sum_{j=1}^{k} P(c_j) - \sum_{j=1}^{k} P(c_j)^2 = 1 - \sum_{j=1}^{k} P(c_j)^2 = Gini(D)$$

#### Valori Limite dell'Indice di Gini

- **Minimo (**$Gini(D) = 0$**)**: Nodo perfettamente puro (tutte le istanze appartengono a una singola classe).
- **Massimo (**$Gini_{\max}(D) = 1 - \frac{1}{k}$**)**: Ottenuto per la distribuzione uniforme $p_j = \frac{1}{k}$: $$Gini_{\max}(D) = 1 - \sum_{j=1}^{k} \left(\frac{1}{k}\right)^2 = 1 - k \cdot \frac{1}{k^2} = 1 - \frac{1}{k}$$
    - Per $k = 2$ classi: $Gini_{\max} = 1 - \frac{1}{2} = 0.5$.
    - Per $k = 3$ classi: $Gini_{\max} = 1 - \frac{1}{3} \approx 0.667$.

---

Riduzione dell'Impurità di Gini ($\Delta Gini$) nell'Algoritmo CART

Nell'algoritmo **CART**, lo split ottimale è quello che massimizza la **riduzione dell'impurità di Gini** ($\Delta Gini$).

>[!MATH]
>
Formule per la Riduzione dell'Impurità di Gini
>
Sia $X$ un attributo che partiziona $D$ nei sottoinsiemi $D_1, D_2, \dots, D_n$.
>
>1. **Impurità di Gini del Partizionamento (**$Gini_X(D)$**)**: $$Gini_X(D) = \sum_{i=1}^{n} \frac{|D_i|}{|D|} Gini(D_i)$$
>2. **Riduzione dell'Impurità (**$\Delta Gini(D, X)$**)**: $$\Delta Gini(D, X) = Gini(D) - Gini_X(D)$$
>
>L'algoritmo CART seleziona ad ogni nodo l'attributo (o il punto di taglio) che **massimizza** $\Delta Gini(D, X)$ (ovvero minimizza la somma pesata $Gini_X(D)$).

---

### Confronto Matematico e Geometrico: Entropia vs Indice di Gini

Sebbene l'Entropia e l'Indice di Gini provengano da ambiti teorici differenti (Teoria dell'Informazione la prima, Statistica/Probabilità il secondo), il loro comportamento nella costruzione degli alberi di decisione è **estremamente simile**.

![[entropy_vs_gini_comparison.png]]

#### Tabella Comparativa Sintetica delle Misure di Impurità

|Proprietà / Misura|Entropia di Shannon $H(D)$|Indice di Gini $Gini(D)$|Errore di Misclassificazione $E(D)$|
|---|---|---|---|
|**Formulazione per** $k$ **Classi**|$-\sum p_j \log_2 p_j$|$1 - \sum p_j^2$|$1 - \max_j(p_j)$|
|**Formulazione Binaria (**$p_+$**)**|$-p_+ \log_2 p_+ - (1-p_+) \log_2(1-p_+)$|$2 p_+ (1 - p_+)$|$\min(p_+, 1-p_+)$|
|**Valore Minimo (Nodo Puro)**|$0.0$|$0.0$|$0.0$|
|**Valore Massimo (**$k=2$**)**|$1.0 \text{ bit}$ (a $p_+=0.5$)|$0.5$ (a $p_+=0.5$)|$0.5$ (a $p_+=0.5$)|
|**Natura Matematica**|Concava, misura logaritmica trascendente|Concava, misura quadratica polinomiale|Lineare a tratti|
|**Costo Computazionale**|Maggiore (richiede calcolo dei $\log_2$)|Minore (solo operazioni algebriche)|Minimo|
|**Algoritmo di Riferimento**|ID3, C4.5|CART|Impiegato principalmente nel Pruning|

---

>[!INFO]
>
Perché si preferiscono Entropia e Gini all'Errore di Misclassificazione?
>
A differenza dell'errore di misclassificazione $E(D)$, l'Entropia e l'Indice di Gini sono funzioni **strettamente concave**. La concavità fa sì che le modifiche apportate alla distribuzione delle classi nelle zone vicine alla purezza ($p_+$ vicino a $0$ o $1$) vengano **penalizzate o premiate in modo molto più marcato** rispetto alle zone intermedie ($p_+$ vicino a $0.5$). Di conseguenza, Entropia e Gini tendono a **favorire gli split che creano almeno un nodo figlio estremamente puro** (_pure branch_), proprietà fondamentale per la crescita efficace dell'albero.

---

### Quadro Riassuntivo delle Quantità e delle Distribuzioni Considerate

Per evitare confusioni durante l'esame tra le varie metriche introdotte da Quinlan, la tabella seguente sintetizza le quantità, le distribuzioni e le domande a cui ciascuna risponde:

|Quantità Matematica|Formula|Distribuzione Considerata|Domanda Guida|Dipende dalle Etichette di Classe?|
|---|---|---|---|---|
|**Entropia delle Classi** $H(D)$|$-\sum P(c_j) \log_2 P(c_j)$|Distribuzione della variabile target $C \in D$|_"Quanto è impuro/incerto il nodo attuale?"_|**SÌ**|
|**Information Gain** $Gain(D, X)$|$H(D) - H_X(D)$|Distribuzione target prima e dopo lo split|_"Quanto spazio informativo guadagno sulla classe valutando_ $X$_?"_|**SÌ**|
|**Split Information** $SplitInfo(D, X)$|$-\sum \frac{\|D_i\|}{\|D\|} \log_2 \left(\frac{\|D_i\|}{\|D\|}\right)$|Distribuzione delle istanze tra le branche uscenti di $X$|_"Quanto è incerta o frammentata la branca seguita da un'istanza?"_|**NO** (dipende solo dalle partizioni di $X$)|
|**Gain Ratio** $GainRatio(D, X)$|$\frac{Gain(D, X)}{SplitInfo(D, X)}$|Rapporto tra guadagno sulla classe ed entropia dello split|_"Qual è il guadagno di classe normalizzato rispetto alla complessità della partizione?"_|
### Discretizzazione Dinamica degli Attributi Continui

Nei dataset reali, i predittori non sono sempre variabili categoriche discrete (come $\text{Outlook} \in \{\text{sunny}, \text{overcast}, \text{rain}\}$), ma includono spesso **attributi numerici e continui** $X \in \mathbb{R}$ (es. _Temperatura_, _Umidità_, _Pressione_, _Reddito_)12.

A differenza di un attributo discreto con $n$ valori che produce un partizionamento $n$-ario naturale, un attributo continuo ammette un numero potenzialmente infinito di valori distinti. Per incorporare attributi continui in un albero di decisione senza esplosione della combinatoria, gli algoritmi di induzione (come **C4.5** e **CART**) convertono la variabile continua in un **test booleano binario** mediante la tecnica del **midpoint thresholding**.

![[continuous_feature_discretization.jpg]]

>[!NOTE]
>
Definizione Formale: Test di Binarizzazione
>
Sia $X$ un attributo continuo e $c \in \mathbb{R}$ una soglia reale (_threshold_). Il test applicato al nodo decisionale partiziona il dataset $D$ in due sottoinsiemi disgiunti: $$ D_1 = { \mathbf{x} \in D \mid X(\mathbf{x}) \le c }, \quad D_2 = { \mathbf{x} \in D \mid X(\mathbf{x}) > c } $$

---

Algoritmo per la Selezione della Soglia Ottimale $c^*$

Per determinare la soglia $c$ che massimizza il guadagno informativo (o minimizza l'impurità di Gini), l'algoritmo esegue una procedura di discretizzazione dinamica organizzata nei seguenti passaggi operativi:

1. **Ordinamento del Dataset**: Si ordinano le $N$ istanze del dataset di addestramento in modo crescente rispetto ai valori assunti dall'attributo continuo $X$: $$ v_1 < v_2 < \dots < v_m \quad (m \le N) $$
2. **Identificazione dei Punti di Cambio Classe (****Cut-Point Candidates****)**: Si scansionano i valori ordinati e si isolano le coppie di esempi adiacenti $v_i$ e $v_{i+1}$ che appartengono a **classi target differenti** ($y_i \neq y_{i+1}$).
3. **Calcolo dei Punti Medi (****Midpoint Thresholds****)**: Per ogni coppia di valori adiacenti con cambio di classe, si calcola la soglia candidata come valore medio tra i due: $$ c_i = \frac{v_i + v_{i+1}}{2} $$
4. **Valutazione dell'Euristiche di Split**: Per ciascuna soglia candidata $c_i$, si valuta l'impurità dello split binario risultante $X \le c_i$ mediante l'Information Gain: $$ \text{Gain}(D, X \le c_i) = H(D) - \left( \frac{|D_{\le c_i}|}{|D|} H(D_{\le c_i}) + \frac{|D_{> c_i}|}{|D|} H(D_{> c_i}) \right) $$
5. **Selezione del Test Ottimale**: L'algoritmo seleziona la soglia $c^*$ che garantisce il **massimo Guadagno di Informazione** (o il massimo $GainRatio$ / riduzione di $\Delta Gini$).

---

>[!EXAMPLE]
>
Esempio Pratico: Discretizzazione dell'Attributo `Temperature` (_PlayTennis_)
>
Consideriamo le temperature ordinate per i 14 esempi del dataset _PlayTennis_67:
>
| Istanza       | D8     | D11    | D13    | D5     | D14    | D10    | D4     | D6     | D1     | D12    | D2     | D9     | D7     | D3     |
| ------------- | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| **Temp (°F)** | **64** | **65** | **68** | **69** | **70** | **71** | **72** | **72** | **75** | **75** | **80** | **81** | **83** | **85** |
| **Classe**    | **P**  | **N**  | **P**  | **P**  | **P**  | **N**  | **N**  | **P**  | **P**  | **P**  | **N**  | **P**  | **P**  | **N**  |
>
**Identificazione delle Soglie Candidate (**$c_i$**)**7:
>
>- Tra $64$ ($\text{P}$) e $65$ ($\text{N}$): $c_1 = \frac{64 + 65}{2} = 64.5 \implies$ Test: $\text{Temperature} \le 64.5$7.
>- Tra $65$ ($\text{N}$) e $68$ ($\text{P}$): $c_2 = \frac{65 + 68}{2} = 66.5 \implies$ Test: $\text{Temperature} \le 66.5$7.
>- Tra $70$ ($\text{P}$) e $71$ ($\text{N}$): $c_3 = \frac{70 + 71}{2} = 70.5 \implies$ Test: $\text{Temperature} \le 70.5$.
>- Tra $72$ ($\text{N}$) e $75$ ($\text{P}$): $c_4 = \frac{72 + 75}{2} = 73.5 \implies$ Test: $\text{Temperature} \le 73.5$.
>- Tra $75$ ($\text{P}$) e $80$ ($\text{N}$): $c_5 = \frac{75 + 80}{2} = 77.5 \implies$ Test: $\text{Temperature} \le 77.5$.
>- Tra $80$ ($\text{N}$) e $81$ ($\text{P}$): $c_6 = \frac{80 + 81}{2} = 80.5 \implies$ Test: $\text{Temperature} \le 80.5$.
>- Tra $83$ ($\text{P}$) e $85$ ($\text{N}$): $c_7 = \frac{83 + 85}{2} = 84.0 \implies$ Test: $\text{Temperature} \le 84.0$.
>
>L'algoritmo calcola l me misura di impurità su ciascuna di queste soglie candidate ed elegge la soglia $c^*$ con la massima riduzione di entropia.

---

### Trattamento dei Dati Mancanti (_Unknown Attribute Values_) in Fase di Addestramento

Nelle applicazioni pratiche, i dati raccolti possono presentare **valori mancanti** (_missing/unknown values_), indicati convenzionalmente con `?` o `NaN`. Ad esempio, un'istanza medica o meteorologica potrebbe essere registrata come $e = \langle \text{Outlook}=?, \text{Temp}=72, \text{Humidity}=90, \text{Windy}=\text{True}, \text{Class}=\text{P} \rangle$.

I modelli ad albero di decisione (in particolare l'algoritmo **C4.5**) gestiscono i valori mancanti senza ricorrere all'imputazione banale (come la sostituzione con la media o la moda globale), adottando un **approccio probabilistico a pesi frazionari** sia nella selezione dello split sia nella partizione del dataset.

---

#### Calcolo delle Euristiche di Split con Valori Mancanti

Sia $D$ il dataset corrente ed $X$ un attributo candidato. Sia $K \subseteq D$ il sottoinsieme delle istanze per le quali il valore dell'attributo $X$ è **noto**.

>[!MATH]
>
Penalizzazione del Guadagno di Informazione (C4.5)
>
L'algoritmo C4.5 assume che la distribuzione delle classi tra gli esempi con valore sconosciuto rispecchi la distribuzione osservata nell'insieme $K$ degli esempi noti10.
>
L'**Information Gain** calcolato sull'attributo $X$ viene penalizzato moltiplicandolo per la proporzione di esempi con valore noto in $D$: $\text{Gain}(D, X) = \frac{|K|}{|D|} \times \Big( H(K) - H_X(K) \Big)$ dove:
>
>- $H(K)$ è l'entropia del dataset limitata ai soli esempi con $X$ noto.
>- $H_X(K) = \sum_{i=1}^{n} \frac{|K_i|}{|K|} H(K_i)$ è l'entropia residua calcolata sui sottoinsiemi noti $K_i$.
>- Il fattore di penalizzazione $\frac{|K|}{|D|}$ riduce l'attrattività degli attributi che presentano un numero elevato di valori omessi.

[!EXAMPLE]

Esempio Numerico: Modifica dell'istanza D6

Ipotizziamo che l'istanza D6 di _PlayTennis_ non abbia la variabile `Outlook` nota ($\text{Outlook}=?$)9. Il dataset originario ha $N = 14$ esempi; l'insieme degli esempi con `Outlook` noto è $|K| = 13$ (8 Positivi, 5 Negativi):

1. **Entropia di** $K$: $H(K) = -\frac{8}{13} \log_2\left(\frac{8}{13}\right) - \frac{5}{13} \log_2\left(\frac{5}{13}\right) \approx 0.961 \text{ bit}$
2. **Entropia Condizionata** $H_{\text{Outlook}}(K)$12: Calculata sui sottoinsiemi noti $K_{\text{sunny}} (5)$, $K_{\text{overcast}} (3)$, $K_{\text{rain}} (5) \implies H_{\text{Outlook}}(K) = 0.747 \text{ bit}$.
3. **Guadagno Penalizzato**12: $\text{Gain}(D, \text{Outlook}) = \frac{13}{14} \times (0.961 - 0.747) = 0.928 \times 0.214 = 0.199 \text{ bit}$ _(Si noti come il guadagno scenda da_ $0.246 \text{ bit}$ _a_ $0.199 \text{ bit}$ _a causa della penalizzazione dovuta alla presenza dell'istanza mancante_12_).

---

#### Partizionamento Ricorsivo tramite Pesi Frazionari (_Fractional Weights_)

Durante la suddivisione del dataset $D$ lungo i rami dell'attributo selezionato $X$, come si assegna un'istanza $e$ che presenta $X = ?$ ?

![[fractional_weights_missing_data.jpg]]

>[!NOTE]
>
Assegnazione Probabilistica delle Istanze Incomplete
>
Ad ogni istanza $e \in D$ viene associato un **peso reale** $w(\mathbf{x})$, inizialmente pari a $1.0$ alla radice dell'albero:
>
>- **Se il valore di** $X$ **è noto (**$X = v_i$**)**: L'istanza $e$ viene inviata esclusivamente al ramo $D_i$ mantenendo il proprio peso integro $w$ (mentre assume peso $0$ sugli altri rami).
>- **Se il valore di** $X$ **è mancante (**$X = ?$**)**: L'istanza $e$ viene **duplicata e propagata a TUTTI i sottoinsiemi figli** $D_i$, scalando il suo peso originale $w$ per la frequenza relativa della branca $i$-esima stimata sul sottoinsieme $K$: $w_i = w \times P(v_i) = w \times \frac{|K_i|}{|K|}$ dove $K_i$ è il numero di esempi in $K$ che assumono il valore $v_i$.

---

#### Rappresentazione delle Foglie Finali $C(A/B)$

L'assegnazione di pesi frazionari fa sì che alle foglie dell'albero finale non giunga più un numero intero di istanze, ma una **somma ponderata di pesi**.

C4.5 annota ciascuna foglia con la sintassi $C \, (A / B)$:

- $C$: La classe maggioritaria assegnata alla foglia.
- $A$: La **somma totale dei pesi** degli esempi che hanno raggiunto la foglia.
- $B$: La **somma dei pesi degli esempi errati** (ossia appartenenti a classi diverse da $C$) assegnati a quella foglia.

>[!EXAMPLE]
>
Interpretazione delle Notazioni di C4.5
>
>- **P (3.2)**: La foglia è etichettata come Positiva; la somma dei pesi di tutte le istanze pervenute è $3.2$ (es. 3 istanze intere con peso $1.0$ e un'istanza frazionaria con peso $0.2$), e **tutte** appartengono alla classe $P$ ($B = 0$).
>- **N (3.4 / 0.4)**: La foglia è etichettata come Negativa; la somma dei pesi totali arrivate alla foglia è $3.4$. Di questi $3.4$, un peso pari a $0.4$ appartiene in realtà alla classe $P$ (misclassificato, $B = 0.4$), mentre un peso pari a $3.0$ appartiene alla classe corretta $N$.

---

### Classificazione di Istanze Incomplete durante l'Inferenza

Come si classifica un'istanza non vista $e$ in fase di test quando uno o più attributi richiesti dai nodi decisionali risultano **sconosciuti**16?

Se l'istanza $e$ possiede tutti i valori noti, essa percorre un unico cammino fino ad una foglia $l$, ottenendo la probabilità di appartenenza alla classe: $P(C = c_j \mid e) = \frac{A - B}{A}$

Se invece l'istanza presenta valori mancanti lungo il percorso, non è possibile seguire un singolo ramo. L'algoritmo applica il **Teorema della Probabilità Totale** esplorando l'albero in modo probabilistico.

![[missing_value_inference.jpg]]

---

>[!MATH]
>
Formale Combinazione Probabilistica delle Foglie Raggiunte
>
Sia $T$ un nodo decisionale relativo ad un attributo $X$ il cui valore è sconosciuto nell'istanza $e$16. L'istanza esplora tutti i sottoalberi uscenti $D_i$, ripartendo il proprio peso iniziale $w$ (pari a $1$) in pesi frazionari $P(l \mid e)$ determinati dalla proporzione delle istanze di addestramento che attraversano ciascun ramo.
>
Sia $L$ l'insieme di tutte le foglie terminali raggiunte dalle varie frazioni dell'istanza. La probabilità finale che l'istanza incompleta $e$ appartenga alla classe $c_j$ viene calcolata sommando le probabilità condizionate di ogni foglia $l \in L$ ponderate per la frazione di peso $P(l \mid e)$ che ha raggiunto tale foglia: $P(c_j \mid e) = \sum_{l \in L} P(c_j, l \mid e) = \sum_{l \in L} P(c_j \mid l) \times P(l \mid e)$ dove:
>
>- $P(l \mid e)$ è la frazione di peso dell'istanza $e$ arrivata alla foglia $l$.
>- $P(c_j \mid l) = \frac{A_{l, c_j}}{A_l}$ è la frequenza relativa della classe $c_j$ stimata all'interno della foglia $l$ durante l'addestramento.

---

>[!EXAMPLE]
>
Calcolo Passo-Passo dell'Inferenza con Valore Mancante18
>
Sia dato il seguente albero decisionale addestrato su dati meteorologici:
>
>```
Outlook = sunny
|   Humidity <= 75 : P (2.0)
|   Humidity > 75  : N (3.4 / 0.4)
>```
>
Si vuole classificare la nuova istanza di test $e = \langle \text{Outlook}=\text{sunny}, \text{Temp}=70, \text{Humidity}=?, \text{Windy}=\text{False} \rangle$.
>
**1. Traversamento dell'Albero**:
>
>- Il nodo radice legge $\text{Outlook} = \text{sunny} \implies$ si imbocca il sottoalbero `sunny`.
>- Il nodo figlio richiede il test su $\text{Humidity} \le 75$, ma nell'istanza $e$ l'attributo $\text{Humidity}$ è **mancante** (`?`).
>- Non potendo scegliere un unico ramo, l'istanza si divide e segue **entrambi i rami** assegnando i pesi pesati sui dati arrivate alle foglie ($2.0 + 3.4 = 5.4$ peso totale): $P(l_{\le 75} \mid e) = \frac{2.0}{5.4} \approx 0.37, \quad P(l_{> 75} \mid e) = \frac{3.4}{5.4} \approx 0.63$
>
**2. Calcolo delle Distribuzioni di Classe nelle Foglie (**$P(c_j \mid l)$**)**:
>
>$$ \begin{aligned} P(\text{P} \mid e) &= P(\text{P} \mid l_1) P(l_1 \mid e) + P(\text{P} \mid l_2) P(l_2 \mid e) \\ &= (1.00 \times 0.37) + (0.12 \times 0.63) = 0.37 + 0.0756 = 0.4456 \quad (\approx 44\%) \end{aligned} $$ $$ \begin{aligned} P(\text{N} \mid e) &= P(\text{N} \mid l_1) P(l_1 \mid e) + P(\text{N} \mid l_2) P(l_2 \mid e) \\ &= (0.00 \times 0.37) + (0.88 \times 0.63) = 0.00 + 0.5544 = 0.5544 \quad (\approx 56\%) \end{aligned} $$
>
>- **Foglia** $l_1$ **(**$\text{Humidity} \le 75$**, etichetta** **P (2.0)**): $P(\text{P} \mid l_1) = \frac{2.0}{2.0} = 100%, \quad P(\text{N} \mid l_1) = 0%$
>- **Foglia** $l_2$ **(**$\text{Humidity} > 75$**, etichetta** **N (3.4 / 0.4)**): Delle $3.4$ unità di peso, $0.4$ appartengono a $\text{P}$ e $3.0$ appartengono a $\text{N}$: $P(\text{N} \mid l_2) = \frac{3.0}{3.4} \approx 88%, \quad P(\text{P} \mid l_2) = \frac{0.4}{3.4} \approx 12%$
>
**3. Valutazione Finale della Classe Condizionata ($P(c_j \mid e)$):
>
**Decisione Finale**: Poiché $P(\text{N} \mid e) = 56\% > P(\text{P} \mid e) = 44\%$, l'istanza incomplete viene classificata come **Negativa (N)**.

---

#### Tabella di Sintesi: Confronto delle Strategie di Gestione dei Dati Continui e Mancanti

| Problema / Fase                           | Strategia Adottata                                                                                       | Algoritmo di Riferimento | Impatto Computazionale / Formale                                            |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------ | --------------------------------------------------------------------------- |
| **Discretizzazione Continua**             | Midpoint Thresholding su coppie adiacenti con cambio di classe ($c_i = \frac{v_i + v_{i+1}}{2}$).        | C4.5, CART               | Richiede l'ordinamento preventivo dei valori ($O(N \log_2 N)$ per feature). |
| **Selezione Split con Dati Mancanti**     | Penalizzazione del Guadagno tramite la proporzione di esempi noti: $\frac{\|K\|}{\|D\|} \times Gain(K)$. | C4.5                     | Evita la selezione artificiale di attributi con molti valori assenti.       |
| **Partizionamento con Dati Mancanti**     | Duplicazione dell'istanza su tutte le branche con pesi frazionari $w_i = w \times P(v_i)$.               | C4.5                     | Le foglie memorizzano pesi reali non interi sotto forma $C \, (A / B)$.     |
| **Classificazione di Istanze Incomplete** | Somma pesata sulle foglie raggiungibili: $P(c_j \mid e) = \sum_l P(c_j \mid l) P(l \mid e)$.             | C4.5                     | Restituisce una stima di probabilità calibrata sull'evidenza disponibile.   |
### La Ricerca Hill-Climbing nello Spazio delle Ipotesi e il Rasoio di Occam

L'induzione degli alberi di decisione (attuata da algoritmi quali **ID3** e **C4.5**) può essere formalizzata come una ricerca all'interno dello spazio delle ipotesi $H$.

>[!NOTE]
>
Proprietà dello Spazio delle Ipotesi $H$
>
Poiché qualsiasi funzione booleana finita su variabili discrete può essere rappresentata da un albero di decisione (in Forma Normale Disgiuntiva - DNF), **lo spazio delle ipotesi** $H$ **esplorato da C4.5 è** **completo**. Esso è garantito contenere la vera funzione target sconosciuta.
>
![[hill_climbing_hypothesis_space.jpg]]

#### Caratteristiche della Ricerca in C4.5
Nonostante la completezza dello spazio $H$, gli algoritmi di induzione **non eseguono una ricerca esaustiva**, ma adottano una strategia euristica di tipo **Hill-Climbing** (scalata della chine) guidata dalla misura del Guadagno di Informazione:

1. **Ricerca dal Semplice al Complesso**: La ricerca parte dall'ipotesi più semplice in assoluto (l'albero vuoto o un singolo nodo) e prosegue verso ipotesi via via più complesse aggiungendo nodi decisionali1.
2. **Mantenimento di un'Unica Ipotesi**: A differenza degli algoritmi a spazio di ricerca completo (es. _Candidate-Elimination_), C4.5 mantiene un'**unica ipotesi corrente** lungo l'intero processo.
3. **Assenza di Backtracking**: L'esplorazione è di tipo _greedy_ (miope); le decisioni di split prese ai nodi superiori non vengono mai messe in discussione o riesaminate nei livelli sottostanti.

---

#### Preference Bias (Search Bias) vs Restriction Bias

Per comprendere la strategia di generalizzazione degli alberi di decisione, occorre distinguere le due famiglie di bias induttivi:

| Tipo di Bias                                         | Meccanismo di Funzionamento                                                          | Presenza in C4.5                                                    |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| **Restriction Bias** _(Bias di Restrizione)_         | Limita a priori la famiglia di funzioni rappresentabili (es. solo funzioni lineari). | **Assente**: $H$ comprende tutte le funzioni discrete finite.       |
| **Preference Bias** _(Bias di Preferenza / Ricerca)_ | Non limita $H$, ma definisce un ordinamento di preferenza tra le ipotesi coerenti.   | **Presente**: C4.5 predilige alberi corti rispetto a quelli estesi. |

>[!INFO]
>
Il Bias Induttivo di C4.5 (Mitchell, 1997)
>
La politica con cui C4.5 generalizza dai dati di addestramento a nuove istanze non viste si riassume in due preferenze:
>
>1. **Preferenza per alberi corti** rispetto ad alberi più profondi e complessi.
>2. **Preferenza per alberi che collocano vicino alla radice gli attributi con il maggior Guadagno di Informazione**.

---

#### Il Rasoio di Occam (_Occam's Razor_)

Perché dovremmo preferire un'ipotesi più corta e semplice a una più complessa che descrive ugualmente bene i dati di training?

>[!NOTE]
>
Principio del Rasoio di Occam (Guglielmo di Occam, 1320)
>
_"Entia non sunt multiplicanda praeter necessitatem"_ (Non moltiplicare gli elementi senza necessità): tra più ipotesi coerenti con le osservazioni, **occorre scegliere la più semplice**.
>
**Giustificazione Statistico-Informativa**: Nel linguaggio di rappresentazione esistono pochissime ipotesi brevi rispetto alle innumerevoli ipotesi lunghe e articolate. Di conseguenza, è estremamente improbabile che un'ipotesi corta si adatti per pura coincidenza casuale ai dati di addestramento; se lo fa, è molto probabile che abbia catturato una regolarità reale e generalizzabile.

---

### Definizione e Cause dell'Overfitting

Quando un albero di decisione viene lasciato crescere ricorsivamente fino a classificare perfettamente ogni singolo esempio di addestramento, il modello cade nel fenomeno dell'**Overfitting** (sovradattamento).

>[!WARNING]
>
Definizione Formale di Overfitting
>
Sia $H$ lo spazio delle ipotesi. Un'ipotesi $h \in H$ si dice affetta da **overfitting** se esiste un'ipotesi alternativa $h' \in H$ tale che: $\text{Error}_{\text{train}}(h) < \text{Error}_{\text{train}}(h')$ $\text{Error}_{\text{test}}(h) > \text{Error}_{\text{test}}(h')$ In altri termini, l'ipotesi $h$ registra un errore inferiore sul training set rispetto ad $h'$, ma produce un errore **maggiore** sulle istanze non viste (test set).
>
![[overfitting_accuracy_curve.jpg]]


---

#### Le Due Cause Principali dell'Overfitting

L'overfitting nei modelli ad albero di decisione è scatenato principalmente da due fattori distinti:

1. **Presenza di Rumore nei Dati (Noise & Mislabeled Examples)**: Se il dataset di addestramento contiene errori di misurazione o istanze etichettate in modo errato (es. un'istanza positiva registrata per errore come negativa), l'albero creerà sottoalberi ed eccezioni articolate per "spiegare" il dato errato. L'ipotesi risultante adatterà il rumore e commetterà errori su nuovi dati corretti.
2. **Piccola Dimensione del Dataset (Small Sample Size)**: Man mano che la ricorsione prosegue nei nodi profondi dell'albero, il numero di esempi che raggiungono ciascun ramo si riduce a poche unità. Su campioni ridotti possono manifestarsi **regolarità coincidentali** (_coincidental regularities_): attributi irrilevanti o non correlati con la classe target possono partizionare perfettamente gli esempi per puro caso, venendo selezionati come nodi decisionali.

---

### Strategie di Controllo della Complessità: Pre-pruning vs Post-pruning

Per contrastare l'overfitting e limitare la complessità dell'albero si adottano due strategie fondamentali:

| Strategia                                | Meccanismo Operativo                                                                                                                | Vantaggi e Svantaggi                                                                                                                                                                                          |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Pre-pruning** _(Arresto Anticipato)_   | Interrompe la crescita dell'albero **prima** di raggiungere la perfetta classificazione dei dati di training.                       | **Pro**: Computazionalmente economico.<br>**Contro**: Rischio di arresto prematuro (_Horizon Effect_): uno split con guadagno nullo o ridotto potrebbe consentire uno split successivo altamente informativo. |
| **Post-pruning** _(Potatura Successiva)_ | Lascia crescere l'albero alla sua massima dimensione (fittando i dati), e lo **pota successivamente** rimuovendo i rami ridondanti. | **Pro**: Molto più efficace in pratica nel trovare la dimensione ottimale.<br>**Contro**: Richiede il calcolo dell'albero completo in prima fase.                                                             |

---

#### Criteri per Determinare la Dimensione Ottimale dell'Albero

Indipendentemente dalla strategia adottata, la determinazione della dimensione finale dell'albero può basarsi su tre approcci teorici principali:

1. **Approccio Training & Validation Set**: Si suddivide il dataset disponibile in un _Training Set_ (per addestrare l'albero) e un _Validation Set_ indipendente (per valutare l'effetto della potatura).
2. **Test di Significatività Statistica (es.** $\chi^2$**)**: Si utilizzano tutti i dati per l'addestramento e si applica un test statistico di indipendenza (es. test del Chi-Quadro, Quinlan 1986) per valutare se uno split apporta un miglioramento statisticamente significativo rispetto alla distribuzione casuale.
3. **Principio di Lunghezza Minima di Descrizione (MDL - Minimum Description Length)**: Si definisce una funzione di costo esplicita che bilancia la dimensione di codifica dell'albero e la dimensione di codifica degli errori di classificazione; la crescita si arresta quando la dimensione totale di descrizione è minimizzata.

---

### Algoritmi di Potatura: Reduced Error Pruning e Rule Post-Pruning (C4.5)

#### Reduced Error Pruning (Quinlan, 1987)

L'algoritmo **Reduced Error Pruning** utilizza un dataset di validazione (_Validation Set_) separato per guidare la potatura dei nodi.

![[reduced_error_pruning.jpg]]

>[!MATH]
>
Procedura Operativa del Reduced Error Pruning
>
>1. Si suddivide il dataset in **Training Set** e **Validation Set**.
>2. Si costruisce l'albero di decisione completo sui soli dati di training.
>3. Per ciascun nodo interno dell'albero, si valuta l'impatto sul Validation Set derivante dalla sua **sostituzione con una singola foglia** etichettata con la classe maggioritaria degli esempi di addestramento che appartengono a quel nodo.
>4. Si elimina il nodo la cui potatura produce il **massimo incremento dell'accuratezza** sul Validation Set (o che non ne riduce le prestazioni).
>5. La procedura viene iterata ricorsivamente finché qualsiasi ulteriore potatura comporterebbe un calo di accuratezza sul Validation Set.

>[!WARNING]
>
Limite del Reduced Error Pruning
>
Il principale limite del _Reduced Error Pruning_ risiede nella disponibilità dei dati15. In contesti applicativi in cui il numero complessivo di esempi è ridotto, sottrarre una porzione di dati per costituire il Validation Set riduce ulteriormente la quantità di informazioni disponibili per la fase di addestramento.

---

#### Rule Post-Pruning (C4.5 / Quinlan, 1993)

L'algoritmo **C4.5** adotta la tecnica del **Rule Post-Pruning**, che converte l'albero di decisione in un insieme di regole logiche prima di procedere alla semplificazione.

>[!NOTE]
>
Fasi dell'Algoritmo Rule Post-Pruning in C4.5
>
>1. **Crescita Completa dell'Albero**: L'albero viene addestrato sul training set permettendo il verificarsi dell'overfitting.
>2. **Conversione in Regole IF-THEN**: Ciascun cammino dalla radice a una foglia viene convertito in una regola logica. I test sui nodi interni diventano **antecedenti** (precondizioni) in congiunzione, mentre la classe nella foglia diventa il **conseguente**.
>3. **Potatura Indipendente delle Regole**: Per ciascuna regola, vengono eliminati uno ad uno gli antecedenti la cui rimozione **non riduce l'accuratezza stimata della regola**.
>4. **Ordinamento e Selezione Finale**: Le regole potate vengono ordinate in base alla loro accuratezza stimata e consultate in tale sequenza durante la classificazione di nuove istanze.

![[rule_post_pruning.jpg]]

Perché Convertire l'Albero in Regole Prima di Potare?

La conversione dell'albero in regole offre tre importanti vantaggi teorici e pratici:

- **Svincolo dalla Gerarchia dell'Albero**: Potare un nodo all'interno di un albero elimina l'intero sottoalbero sottostante. Lavorare sulle regole permette invece di **rimuovere una condizione specifica alla radice senza distruggere i test sottostanti** associati a quel cammino.
- **Rimozione della Distinzione di Contesto**: Ciascuna regola possiede una propria stima di accuratezza indipendente; una condizione può essere rimossa da una regola e mantenuta in un'altra.
- **Maggiore Leggibilità**: Le regole logiche risultano notevolmente più trasparenti e intelligibili per gli utenti umani rispetto a un albero profondo.

---

>[!EXAMPLE]
>
Caso di Studio Reale: Il Dataset `vote` (Congresso degli Stati Uniti)
>
Il dataset `vote` contiene le votazioni dei membri del Congresso USA su 16 leggi (target: _democrat_ vs _republican_).

**Confronto tra Albero Originario e Albero Potato (C4.5)**:

- **Valutazione sul Training Set (300 istanze)**:
    - _Prima della Potatura_: Dimensione = 25 nodi, Errori = 8 ($2.7\%$).
    - _Dopo la Potatura_: Dimensione = 7 nodi, Errori = 13 ($4.3\%$).
- **Valutazione sul Test Set Inedito (135 istanze)**:
    - _Prima della Potatura_: Dimensione = 25 nodi, Errori = 7 ($5.2\%$).
    - _Dopo la Potatura_: Dimensione = 7 nodi, Errori = 4 ($3.0\%$).

>[!EXAMPLE]
**Analisi del Risultato**: Come atteso dalla teoria, l'albero potato registra un errore leggermente superiore sui dati di addestramento ($4.3\%$ vs $2.7\%$), ma riduce significativamente l'errore sui dati di test inediti ($3.0\%$ vs $5.2\%$), dimostrando il successo della potatura nel contrastare l'overfitting.

---

### Analisi della Complessità Computazionale

L'analisi della complessità computazionale dell'algoritmo **C4.5** nel caso peggiore dipende dalla natura degli attributi presenti nel dataset.

>[!MATH]
>
Formule della Complessità Temporale dell'Addestramento
>
Siano:
>
>- $A$: Il numero complessivo di attributi (feature) disponibili.
>- $N$: Il numero di esempi presenti nel training set ($N = |D|$).
>- Assunzione: Un attributo discreto viene utilizzato al massimo una volta lungo ciascun cammino.
>- **C4.5 con soli Attributi Discreti**: $\mathcal{O}(A^2 N)$
>- **C4.5 con Attributi Continui**: $\mathcal{O}(A^2 N \log_2 N)$

---

>[!INFO]
>
Origine della Complessità $\mathcal{O}(A^2 N \log_2 N)$
>
Per ciascuno dei nodi dell'albero (la cui profondità massima è proporzionale ad $A$):
>
>1. Per ogni attributo continuo occorre ordinare le $N$ istanze in base ai valori assunti. L'ordinamento richiede tempo $\mathcal{O}(N \log_2 N)$.
>2. La scansione dei punti di cambio classe e il calcolo del guadagno di informazione richiedono tempo lineare $\mathcal{O}(N)$.
>
Di conseguenza, la presenza dell'ordinamento introduce il fattore moltiplicativo $\log_2 N$, rendendo l'addestramento su attributi continui leggermente più oneroso computazionalmente rispetto al solo caso discreto.

---

### Quadro Riassuntivo delle Strategie di Controllo della Complessità

| Metodo di Potatura           | Fase di Esecuzione                             | Criterio di Valutazione                                     | Gestione dei Dati Scarsi                       |
| ---------------------------- | ---------------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------- |
| **Pre-pruning**              | Durante la crescita dell'albero                | Soglie minime su $Gain$, numero minimo di esempi per foglia | Ottima (non richiede validation set)           |
| **Reduced Error Pruning**    | Dopo la crescita completa                      | Accuratezza su Validation Set indipendente                  | Critica (sottrae dati all'addestramento)       |
| **Rule Post-Pruning (C4.5)** | Dopo conversione dell'albero in regole IF-THEN | Stima dell'accuratezza delle singole regole                 | Elevata (sfrutta al meglio i dati di training) |
### Adattamento degli Alberi a Variabili Target Continue (Regression Trees)

Fino a questo momento abbiamo analizzato gli alberi di decisione applicati a task di **classificazione**, in cui la variabile target è discreta o categorica ($y \in \{c_1, c_2, \dots, c_k\}$)12. Quando la variabile target da predire è **continua e reale** ($y \in \mathbb{R}$), la struttura ad albero viene adattata definendo i cosiddetti **Alberi di Regressione** (_Regression Trees_).

![[regression_tree_structure.jpg]]

>[!NOTE]
>
Definizione Formale: Albero di Regressione
>
Un albero di regressione partiziona lo spazio delle feature $\mathcal{X}$ in $M$ regioni disgiunte $R_1, R_2, \dots, R_M$. A ciascuna regione terminale (foglia) $R_m$ viene associata una **costante reale predetta** $\hat{y}_m$, producendo una funzione di stima **costante a tratti** (_piecewise constant estimator_): $\hat{f}(\mathbf{x}) = \sum_{m=1}^{M} \hat{y}_m , I(\mathbf{x} \in R_m)$ dove $I(\cdot)$ è la funzione indicatrice che vale $1$ se l'istanza $\mathbf{x}$ cade nella regione $R_m$, $0$ altrimenti3.

---

Adattamento delle Primitive Algoritmiche (`GrowTree`)

L'algoritmo ricorsivo di induzione $GrowTree(D, F)$ viene adattato al contesto della regressione modificando le sue funzioni fondamentali4more_horiz:

1. **Etichettatura della Foglia (Label(Y))**: In una foglia contenente un sottoinsieme $Y = \{y_1, y_2, \dots, y_n\}$ di valori target continui, il valore ottimale predetto che minimizza lo scarto quadratico medio è la **media aritmetica** $\bar{y}$ (oppure la **mediana**, se si adotta una perdita in valore assoluto $L_1$): $\bar{y} = \text{Label}(Y) = \frac{1}{|Y|} \sum_{y \in Y} y$
2. **Condizione di Omogeneità (Homogeneous(Y)**)**: Un nodo viene considerato omogeneo (e quindi la ricorsione si arresta) quando la **varianza** dei valori target in $Y$ scende al di sotto di una soglia prefissata $\epsilon \ge 0$, oppure quando il numero di istanze $|Y|$ è inferiore a un valore minimo consentito: $\text{Homogeneous}(Y) = \text{TRUE} \iff \text{Var}(Y) \le \epsilon$

---

### Criterio di Impurità per la Regressione: Varianza e Riduzione della Varianza

Nei problemi di classificazione le euristiche di split misurano l'impurità mediante l'Entropia o l'Indice di Gini. Nei problemi di regressione, l'impurità di un insieme di valori reali $Y$ viene misurata tramite la **Varianza** (o la Somma dei Quadrati dei Residui - SSR).

>[!MATH]
>
Definizione Formale: Varianza del Nodo
>
La varianza $\text{Var}(Y)$ di un insieme di valori target $Y$ calcolata rispetto alla loro media $\bar{y}$ è espressa come la distanza quadratica media dalla media: $\text{Var}(Y) = \frac{1}{|Y|} \sum_{y \in Y} (y - \bar{y})^2$ Sviluppando il quadrato e applicando la linearità della sommatoria, la varianza si riscrive analiticamente come: $\text{Var}(Y) = \left( \frac{1}{|Y|} \sum_{y \in Y} y^2 \right) - \bar{y}^2$

---

#### La Massimizzazione della Media Pesata dei Quadrati delle Medie

Quando un attributo candidato partiziona l'insieme $Y$ del nodo padre in $l$ sottoinsiemi disgiunti $\{Y_1, Y_2, \dots, Y_l\}$, la varianza media ponderata dei nodi figli è definita come:

$$\text{Var}(\{Y_1, \dots, Y_l\}) = \sum_{j=1}^{l} \frac{|Y_j|}{|Y|} \text{Var}(Y_j) $$

Sostituendo la formulazione analitica della varianza per ciascun figlio $Y_j$, otteniamo la seguente identità fondamentale:

$$\sum_{j=1}^{l} \frac{|Y_j|}{|Y|} \left( \frac{1}{|Y_j|} \sum_{y \in Y_j} y^2 - \bar{y}_j^2 \right) = \frac{1}{|Y|} \sum_{y \in Y} y^2 - \sum_{j=1}^{l} \frac{|Y_j|}{|Y|} \bar{y}_j^2 $$

>[!NOTE]
>
Teorema di Equivalenza per la Selezione dello Split Ottimale
>
Poiché il primo termine $\frac{1}{|Y|} \sum_{y \in Y} y^2$ rappresenta la somma totale dei quadrati dei dati nel nodo padre ed è **costante per qualsiasi split considerato**, segue che:
>
**Minimizzare la varianza pesata dei figli** $\text{Var}(\{Y_1, \dots, Y_l\})$ **equivale esattamente a massimizzare la media pesata dei quadrati delle medie dei figli**: $\text{BestSplit}(Y) = \arg\max_{X} \sum_{j=1}^{l} \frac{|Y_j|}{|Y|} \bar{y}_j^2$

---

>[!EXAMPLE]
>
Esempio Pratico: Stima del Prezzo d'Asta per Auto Usate
>
Si consideri il dataset di 9 aste online con target il prezzo di vendita $Y$ (`Price`):

| #   | Modello | Condizione | Leslie | Prezzo ($y$) |
| --- | ------- | ---------- | ------ | ------------ |
| 1   | B3      | excellent  | no     | 4513         |
| 2   | T202    | fair       | yes    | 625          |
| 3   | A100    | good       | no     | 1051         |
| 4   | T202    | good       | no     | 270          |
| 5   | M102    | good       | yes    | 870          |
| 6   | A100    | excellent  | no     | 1770         |
| 7   | T202    | fair       | no     | 99           |
| 8   | A100    | good       | yes    | 1900         |
| 9   | E112    | fair       | no     | 77           |
>[!EXAMPLE]
**Valutazione dei Tre Split Candidati alla Radice**:

1. **Split su** **Model** (5 rami: A100, B3, E112, M102, T202):
    - Medie dei figli: $\bar{y}_{\text{A100}} = 1574$, $\bar{y}_{\text{B3}} = 4513$, $\bar{y}_{\text{E112}} = 77$, $\bar{y}_{\text{M102}} = 870$, $\bar{y}_{\text{T202}} = 331$.
    - Media pesata dei quadrati delle medie: $\mathbf{3.21 \times 10^6}$.
2. **Split su** **Condition** (3 rami: excellent, good, fair):
    - Medie dei figli: $\bar{y}_{\text{exc}} = 3142$, $\bar{y}_{\text{good}} = 1023$, $\bar{y}_{\text{fair}} = 267$.
    - Media pesata dei quadrati delle medie: $2.68 \times 10^6$.
3. **Split su** **Leslie** (2 rami: yes, no):
    - Medie dei figli: $\bar{y}_{\text{yes}} = 1132$, $\bar{y}_{\text{no}} = 1297$.
    - Media pesata dei quadrati delle medie: $1.55 \times 10^6$.
>[!EXAMPLE]
**Decisione**: L'attributo **Model** massimizza la media pesata dei quadrati delle medie ($3.21 \times 10^6$), minimizzando la varianza residua; viene quindi eletto come radice dell'albero di regressione.

---

### L'Algoritmo CART: Split Binarizzati e Modelli Multivariati

Sviluppato da Leo Breiman, Jerome Friedman, Richard Olshen e Charles Stone nel 1984, **CART** (_Classification And Regression Trees_) è uno degli algoritmi pietre miliari del Machine Learning moderno.

![[cart_axis_aligned_vs_oblique_split.jpg]]

---

#### Proprietà Distintive dell'Algoritmo CART

1. **Alberi Rigorosamente Binari**: A differenza di ID3 e C4.5 (che possono generare split $n$-ari per attributi categorici a $n$ valori), CART produce **esclusivamente alberi binari**. Per un attributo categorico con $n$ valori, CART esamina tutte le $2^{n-1} - 1$ possibili partizioni binarie dei valori in due sottoinsiemi disgiunti.
2. **Supporto Nativo per Classificazione e Regressione**:
    - _Classificazione_: Utilizza la riduzione dell'impurità dell'**Indice di Gini** ($\Delta Gini$).
    - _Regressione_: Utilizza la riduzione della **Varianza** o la minimizzazione della Somma dei Quadrati dei Residui (SSR).
3. **Split Univariati vs Multivariati (****Oblique Decision Trees****)**:
    - **Univariati (Axis-Aligned)**: Ciascun test valuta una singola feature ($X_j \le t$). I confini di decisione nello spazio delle istanze sono iperpiani ortogonali agli assi delle feature.
    - **Multivariati (Oblique Trees)**: CART supporta test combinati definiti da combinazioni lineari di più feature: $\sum_{j=1}^{d} w_j X_j \le t$ Questo permette di separare efficacemente dati con correlazioni diagonali attraverso confini decisionali inclinati (_oblique splits_).

---

### Selezione delle Feature e Calcolo della Feature Importance

Gli alberi di decisione eseguono un'implicita **Feature Selection** incorporata nel processo di addestramento: gli attributi irrilevanti o ridondanti non vengono selezionati per gli split e rimangono esclusi dall'albero.

>[!NOTE]
>
Principi per il Calcolo della Feature Importance
>
Nei modelli basati su alberi (inclusi i metodi di ensemble come _Random Forest_ e _GBDT_), l'importanza relativa di ciascuna feature $X_j$ viene calcolata sommando le riduzioni di impurità ponderate prodotte da tutti i nodi in cui la feature $X_j$ viene utilizzata per effettuare lo split.

>[!MATH]
>
Formulazione della Messa a Punto dell'Importanza delle Feature
>
Per un albero di decisione $T$, l'**Importanza della Feature** $X_j$ ($FI(X_j)$) è definita come: $FI(X_j) = \sum_{N \in \text{InternalNodes}(T) : \text{split}(N) = X_j} \frac{|D_N|}{|D|} \Delta I(N, X_j)$ dove:
>
>- $D_N$ è il sottoinsieme di esempi che raggiungono il nodo interno $N$.
>- $|D|$ è il numero totale di esempi del dataset di addestramento.
>- $\Delta I(N, X_j)$ è la riduzione di impurità ottenuta nello split del nodo $N$ (ovvero $\Delta Gini$ per la classificazione o $\Delta \text{Var}$ per la regressione).
>
I valori risultanti vengono normalmente normalizzati affinché la somma delle importanze di tutte le feature sia pari a $1.0$ ($100\%$).

---

### Panoramica Storica, Algoritmi e Strumenti Software

La tabella seguente riassume la cronologia, gli autori e le implementazioni software dei principali algoritmi di induzione di alberi di decisione:

| Algoritmo | Anno / Autore                                  | Criterio di Split                                         | Tipo di Albero                                                                           | Implementazione Software di Riferimento                                  |
| --------- | ---------------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **ID3**   | 1986 — J. R. Quinlan17                         | Information Gain (Entropia)                               | $n$-ario, solo categorici discreti                                                       | Implementazioni storiche accademiche                                     |
| **CART**  | 1984 — L. Breiman et al.11                     | Indice di Gini (classificazione) / Varianza (regressione) | Rigorosamente Binario (Univariato o Multivariato)                                        | **scikit-learn** in Python (`DecisionTreeClassifier` / `RegressionTree`) |
| **C4.5**  | 1993 — J. R. Quinlan17                         | Gain Ratio (con correzione/penalizzazione)                | $n$-ario e binario (gestisce continui e dati mancanti)                                   | **J48** all'interno dell'ambiente di Data Mining **Weka** (Java)         |
| **C5.0**  | Evoluzione di C4.5 da parte di J. R. Quinlan17 | Gain Ratio ottimizzato                                    | Stessi modelli di C4.5 ma molto più rapido, multithread e con minore impronta di memoria | Commerciale ed estensioni open-source in R / C                           |

---

### Compromesso Bias-Varianza nei Modelli ad Albero

In sintesi, le proprietà statistiche fondamentali degli alberi di decisione rispetto al trade-off tra Bias e Varianza si riassumono come segue:

- **Bias Basso / Nullo (**$\text{Bias} \approx 0$**)**: Un albero fatto crescere senza vincoli di profondità o di potatura può interpolare perfettamente qualsiasi training set privo di incoerenze, azzerando l'errore di addestramento.
- **Varianza Elevata (**$\text{Variance} \gg 0$**)**: Gli alberi di decisione sono modelli fortemente **instabili**: piccole modifiche o fluttuazioni casuali nel training set possono alterare lo split alla radice, cambiando radicalmente l'intera struttura dell'albero e le sue predizioni su nuovi dati.

Per abbattere l'elevata varianza mantenendo il bias ridotto, nel Machine Learning moderno si ricorre alle tecniche di **Ensemble Learning** basate su alberi, quali _Random Forest_ (Bagging) e _Gradient Boosted Decision Trees_ (XGBoost, LightGBM, CatBoost).

### Modelli di Processo

Nei sistemi distribuiti, l'entità computazionale fondamentale per l'esecuzione del codice è il **processo**. A seconda di come i processi interagiscono e condividono le informazioni, si distinguono due modelli di riferimento:

1. **Modello ad ambiente locale** (a scambio di messaggi), ad esempio i processi Unix (che comunicano mediante IPC).
2. **Modello ad ambiente globale** (a memoria comune), ad esempio Thread Java, thread .NET ecc.

---

### 1. I Due Modelli di Riferimento
![[modelli_processo_ambiente_locale_globale_v2.jpg]]

| Caratteristica              | Modello ad Ambiente Locale                                        | Modello ad Ambiente Globale                                              |
| --------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Astrazione Hardware**     | **Multicomputer** a memoria distribuita (_distributed memory_).   | **Multiprocessore** a memoria condivisa (_shared memory_).               |
| **Modalità di Interazione** | Solo tramite **scambio di messaggi** su canali di comunicazione.  | Tramite **variabili ed oggetti condivisi** in memoria comune.            |
| **Entità Tipica**           | Processi pesanti Unix/Linux.                                      | **Thread** (processi leggeri) all'interno dello stesso processo.         |
| **Risorse**                 | Ogni processo ha spazio di indirizzamento e memoria privati.      | Spazio di indirizzamento, codice, dati e file descriptor sono condivisi. |
| **Scalabilità**             | Scala naturalmente oltre la singola macchina (su cluster e reti). | Limitato alla **singola macchina** (multi-core / multiprocessore)68.     |

---

### 2. Modello ad Ambiente Globale: Threads

In questo modello le applicazioni concorrenti sono strutturate come **multi-threaded**. 
![[Pasted image 20261110174915.png]]

Ogni thread possiede un proprio **Program Counter**, **registri CPU** e **Stack privato**, ma condivide con gli altri thread dello stesso processo il **codice**, i **dati globali** e le **risorse di sistema** (es. file descriptor).
#### Pro e Contro del Multithreading

- **Vantaggi (+):**
    - **Context switching rapido:** Il cambio di contesto tra thread non richiede il cambio della tabella delle pagine o dello spazio di memoria6.
    - **Basso consumo di risorse:** Creare un thread richiede molta meno memoria rispetto a un processo pesante.
    - **Comunicazione immediata:** Scambio dati ad altissima velocità tramite puntatori e memoria condivisa.
    - **Sfruttamento naturale del multi-core:** Parallelismo hardware effettivo68.
- **Svantaggi e Sfide (−):**
    - **Sincronizzazione complessa:** Richiede primitive avanzate (Semafori di Dijkstra, Monitor di Hoare/Hansen) per prevenire race condition ed accessi concorrenti scorretti810.
    - **Non scala oltre la singola macchina:** Non può essere esteso nativamente su nodi fisicamente separati.

![[Pasted image 20261110175036.png]]

#### Applicazioni Tipiche

- **Client Web Multithreaded:** Per mascherare la latenza di rete, i browser aprono connessioni concorrenti verso i server (scaricando testo, immagini e script in parallelo) con thread dedicati al rendering grafico.
- **Server Multithreaded:** Sfruttamento intensivo di CPU multicore, sovrapposizione tra calcolo e I/O bloccante, condivisione delle cache in memoria.

---

### 3. L'Illusione della Distributed Shared Memory (DSM)

Dato che programmare ad ambiente globale (memoria condivisa) è molto più semplice rispetto allo scambio di messaggi, in passato si è tentato di simulare un unico spazio di indirizzi condiviso su macchine distinte collegate in rete (**Distributed Shared Memory**).

![[dsm_page_fault_schema.jpg]]


#### Le Alternative Moderne

- **Tuple Space (es. Linda, JavaSpaces):** Accesso a dati condivisi tramite operazioni esplicite e ristrette (`read`, `write`, `take`), senza simulare puntatori diretti7.
- **RDMA (Remote Direct Memory Access):** Condivisione assistita da hardware ultra-veloce, ma limitata rigorosamente all'interno del singolo **rack** (dove le latenze sono di pochi microsecondi e il dominio di guasto è condiviso).
- **Filosofia "Shared Nothing":** Al di fuori del rack, il modello vincente nei sistemi distribuiti è che **ogni nodo possiede esclusivamente i propri dati** e comunica unicamente scambiando messaggi.

---

### 4. Modello ad Ambiente Locale e Tipologie di Server

Nel modello locale non esistono risorse condivise direttamente: o la risorsa è incapsulata in un **processo servitore**, oppure viene trasferita esplicitamente tramite **messaggi** (es. pipe, socket IPC).
![[Pasted image 20261110180104.png]]
![[Pasted image 20261110180124.png]]
#### Tassonomia dei Server (Classificazione di Stevens)

![[tipologie_di_server_tassonomia.jpg]]

1. **Iterative Server:** Gestisce una sola richiesta alla volta in modo sequenziale.
2. **Concurrent Server (One-fork-per-client):** Il processo padre accetta la connessione (`accept`) e genera un processo figlio (`fork`) dedicato a servire il client. Garantisce ottimo isolamento ma alto sovraccarico di memoria e CPU.
3. **Concurrent Server (One-thread-per-client):** Il server alloca un thread per ciascuna connessione. Il codice è lineare e leggibile, ma **non scala con 10.000+ connessioni simultanee**, poiché il collo di bottiglia diventa l'occupazione di memoria dello stack dei thread (problema _C10K_).
4. **Single-process Concurrent Server (Event-driven):** Un unico thread gestisce migliaia di connessioni concorrenti impiegando **I/O non bloccante** e primitive di notifica del kernel (come `select`, `poll`, `epoll`)12. È il modello reattivo moderno più performante ed efficiente in memoria (es. Node.js, NGINX).

---

#### 5. Processi e Virtualizzazione

Virtualizzare significa dare a ciascun utilizzatore l'illusione di disporre di una risorsa hardware dedicata, partizionando in realtà una singola infrastruttura fisica sottostante.

![[confronto_virtualizzazione_vm_container.jpg]]

#### Confronto: Macchine Virtuali vs Container

| Parametro             | (b) Macchina Virtuale                           | (c) Container                                                                             |
| --------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Elemento Aggiunto** | **Hypervisor** + un intero Kernel per ogni VM.  | **Nessun livello extra**; sfrutta le feature del kernel host.                             |
| **Sistemi Operativi** | Diversi ed eterogenei (anche Windows su Linux). | **Uno solo**: condivide il kernel Linux della macchina host.                              |
| **Tempo di Avvio**    | Ordine dei **secondi** o minuti.                | Ordine dei **millisecondi**.                                                              |
| **Peso (Footprint)**  | **Centinaia di MB** o Gigabyte.                 | Pochi **MB**.                                                                             |
| **Meccanismo Base**   | Emulazione hardware tramite hypervisor.         | **Processo isolato** tramite `namespaces` (vista ristretta) e `cgroups` (limiti risorse). |

>[!quote] Eseguibile vs Immagine
>
>- **Eseguibile** $\rightarrow$ **Processo:** Per partire, un eseguibile richiede che l'ambiente host sia già configurato con librerie, percorsi, cartelle e permessi compatibili14.
>- **Immagine** $\rightarrow$ **Container:** L'immagine impacchetta l'applicazione e l'intero ecosistema di dipendenze; il container è semplicemente un processo che si porta dietro il proprio ambiente di esecuzione standardizzato14.

>[!tip] La Vera Vittoria dei Container I container non si sono imposti primariamente per il vantaggio computazionale/prestazionale rispetto alle VM, ma per la **semplicità e riproducibilità del deployment**: l'ambiente di esecuzione resta identico sul computer dello sviluppatore, nelle fasi di test e nei server di produzione.

---

#### La Terza Via: Oltre il Compromesso Isolamento vs Leggerezza

Il trade-off classico tra l'**isolamento forte (ma pesante) delle VM** e la **velocità (ma con kernel condiviso) dei container** è stato risolto con nuove tecnologie architetturali intermedie:

1. **MicroVM (es. AWS Firecracker):** Macchine virtuali minimali, prive di BIOS e dispositivi legacy, capaci di avviarsi in circa **100 ms** pur mantenendo un **kernel indipendente dedicato**.
2. **Sandbox a livello Kernel (es. Google gVisor):** Container protetti da un kernel applicativo in _user space_ che intercetta tutte le chiamate di sistema (_syscall_), evitando l'esposizione diretta del kernel dell'host.

>[!note] Il Fondamento del Serverless (FaaS) Le microVM e i sistemi sandboxed costituiscono l'infrastruttura sottostante dei moderni ambienti **Serverless / Function-as-a-Service (FaaS)**: il cosiddetto _cold start_ di una funzione corrisponde esattamente al loro tempo di avvio istantaneo.

### Paradigmi di Comunicazione

Nei sistemi distribuiti ad ambiente locale, i processi cooperano e si sincronizzano esclusivamente mediante lo **scambio di messaggi**.

- **Messaggio:** Unità di dati composta da un **header** (a lunghezza fissa con metadati di controllo e indirizzamento) e da un **corpo** (_payload_, a dimensione variabile) inviato da un mittente a uno o più destinatari.

Le primitive di comunicazione si collocano a vari livelli di astrazione: dalle **socket** (basso livello IPC), all'**invocazione remota** (RPC/RMI), fino alla **comunicazione indiretta** (MOM, Spazi di Tuple) e alle **transazioni distribuite**. In tutti i casi sorge la necessità di registrare i processi presso un **servizio di nomi** per consentire il rendez-vous iniziale.

---

#### 1. Dimensioni Fondamentali di Classificazione

I modelli di comunicazione si classificano analizzando due dimensioni ortogonali tra loro3:

1. **Designazione dei processi comunicanti:** Come mittente e destinatario si identificano e si associano.
2. **Tipo di sincronizzazione:** Quali vincoli temporali e semantici legano le azioni di mittente e destinatario.

---

#### 2. Designazione dei Processi
![[designazione_processi_comunicazione 2.jpg]]

#### A. Schemi Diretti Simmetrici

Mittente e destinatario devono **conoscersi reciprocamente per nome/identificativo**3:

- Mittente: `send(ProcessoDestinatario, messaggio)`
- Destinatario: `receive(ProcessoMittente, messaggio)`

>[!example] Esempio Unix: Scambio messaggi tramite Pipe anonima Due processi condividono per via gerarchica (ereditata con la `fork`) un canale di comunicazione nel kernel. Entrambi sanno con chi stanno parlando grazie alla parentela del processo:

```
int fd[2];
if (pipe(fd) < 0) { exit(1); }

if ((pid = fork()) == 0) { /* Processo Figlio */
    close(fd); /* Chiude lettura */
    write(fd[1], buffer, length); /* Scrive verso il padre */
    exit(0);
} else { /* Processo Padre */
    close(fd[1]); /* Chiude scrittura */
    read(fd, buffer, length); /* Legge dal figlio */
    exit(0);
}
```

#### B. Schemi Diretti Asimmetrici

Il mittente conosce esplicitamente l'identità del destinatario, ma il destinatario riceve messaggi da **chiunque**:

- Mittente: `send(ProcessoDestinatario, messaggio)`
- Destinatario: `receive(AnyProcess, messaggio)`

>[!example] Esempio Unix: Client/Server con Socket Stream (TCP)
>
>- Il **Client** conosce indirizzo IP e porta del server per invocare la `connect()`.
>- Il **Server** esegue `bind()`, `listen()` e si mette in attesa passiva sulla `accept()`. Non sa in anticipo quale client si collegherà; quando arriva una connessione, la `accept()` restituisce un nuovo socket descriptor (`ns` o `nuovo_sd`) dedicato alla sessione.
>- A seconda della gestione del nuovo descrittore si realizza un **Server Sequenziale** (gestisce il client nel ciclo principale) o un **Server Concorrente Multi-processo** (il padre delega a un figlio generato con `fork()` l'uso di `ns`).

#### C. Schemi Indiretti

Nessuno dei due processi nomina l'altro: entrambi fanno riferimento a una terza entità intermedia (chiamata **mailbox**, **coda** o **canale**) che esiste indipendentemente da loro e sopravvive ad entrambi:

- Mittente: `send(mailbox, messaggio)`
- Destinatario: `receive(mailbox, messaggio)`

---

### 3. Disaccoppiamento Spaziale e Temporale

Gli schemi indiretti consentono di realizzare due forme indipendenti di disaccoppiamento7:

- **Disaccoppiamento Spaziale (Referenziale):** Mittente e destinatario comunicano senza conoscere l'indirizzo o l'identità fisica della controparte.
- **Disaccoppiamento Temporale:** Mittente e destinatario possono comunicare senza essere contemporaneamente attivi o connessi.

>[!important] La Regola Fondamentale del Middleware
>
>- **Per il disaccoppiamento spaziale basta un livello che INSTRADA**.
>- **Per il disaccoppiamento temporale serve un livello che MEMORIZZA**.

Il Passo Minimo: Confronto tra Pipe, FIFO e Mailbox

|Proprietà|Pipe Anonima|FIFO (Pipe con nome)|Mailbox / Coda|
|---|---|---|---|
|**Come ci si trova**|Ereditata tramite `fork` (parentela stretta)5.|Nome registrato nel File System5.|Nome logico gestito dal Middleware5.|
|**Disaccoppiamento Spaziale**|**No** (si conoscono per costruzione)5.|**Sì** (nessuno nomina l'altro, entrambi aprono lo stesso file)5.|**Sì** (entrambi puntano alla coda)5.|
|**Disaccoppiamento Temporale**|**No**5.|**No** (devono essere contemporaneamente attivi)5.|**Sì** (il messaggio attende nella coda)5.|
|**Livello Intermedio**|Canale ereditato nel kernel5.|**Instrada:** fa incontrare i processi (l'apertura si blocca finché non c'è l'altro; `ls` dà dimensione 0)510.|**Memorizza:** conserva i messaggi su supporto persistente59.|

#### Matrice dei Possibili Casi di Accoppiamento

|                            | Accoppiati nel Tempo                                                                                         | Disaccoppiati nel Tempo                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| Accoppiati nello Spazio    | RPC, Socket TCP, Pipe anonima, Telefonata classica                                                           | Mailbox proprietaria, Posta Elettronica (Email)           |
| Disaccoppiati nello Spazio | Multicast IP, Bus di Eventi, FIFO (Pipe con nome) (Chi non è in ascolto in quell'istante perde il messaggio) | Publish/Subscribe con persistenza, Spazi di Tuple (Linda) |

>[!example] Esempio di Sistema Indiretto: Lo Spazio di Tuple (Tuple Space) Introdotto dal linguaggio **Linda** (e ripreso da _JavaSpaces_), è un'astrazione di memoria condivisa distribuita basata su relazioni associative:

- Una tupla è un insieme strutturato di attributi e valori: `{mittente, destinatario, corpo}`, es. `{"Antonio", "Cesare", "msg1"}`1213.
- **Primitive:**
    - `Out(tupla)`: Inserisce una nuova tupla nello spazio13.
    - `Read(pattern)`: Cerca e legge una tupla corrispondente al pattern senza rimuoverla13.
    - `In(pattern)`: Estrae (_take_) la tupla dallo spazio rimuovendola; se non ci sono tuple corrispondenti, il processo chiamante si sospende in attesa13.

---

#### 4. Sincronizzazione: Comunicazione Sincrona vs Asincrona

![[sincronizzazione_comunicazione_schemi.jpg]]

- **Comunicazione Sincrona:** L'azione comporta **l'attesa del completamento** della primitiva.
    - _Sincronizzazione alla consegna:_ Il mittente attende finché il messaggio non è stato recapitato al processo destinatario.
    - _Sincronizzazione estesa (Rendez-vous):_ Il mittente attende fino al **completamento del servizio** e alla ricezione della risposta (tipico di RPC/RMI o CSP)14.
- **Comunicazione Asincrona:** Il mittente affida il messaggio al middleware e **riprende immediatamente l'esecuzione** senza attendere alcun riscontro dal destinatario né aspettare un risultato.

>[!example] Esempio Unix: Socket Asincrone Guidate dai Segnali Rendere asincrona la comunicazione a basso livello introduce grande complessità applicativa1516:

```
signal(SIGIO, io_handler); /* Installa l'handler per I/O asincrono */

ds = socket(AF_INET, SOCK_DGRAM, 0);
bind(ds, &myaddr, sizeof(myaddr));
set_up_async(ds); /* Rende la socket asincrona via F_SETFL / O_ASYNC */

ss = socket(AF_INET, SOCK_STREAM, 0);
bind(ss, &myaddr, sizeof(myaddr));
set_up_async(ss);
listen(ss, 5);

for (;;) { pause(); } /* Il processo fa altro o dorme, risvegliato dal segnale */

void io_handler() {
    /* Deve analizzare con select() chi ha generato l'evento tra ds e ss */
    select(max + 1, &readmask, NULL, NULL, &timeout);
    if (FD_ISSET(ds, &readmask)) { recvfrom(ds, buf, ...); }
    if (FD_ISSET(ss, &readmask)) { newsock = accept(ss, ...); }
}
```

---

### 5. Sincronicità vs Blocco: Le 4 Combinazioni

Spesso si confondono "sincrono" e "bloccante". Si tratta invece di concetti distinti17:

- **Sincronicità (Proprietà Semantica di Sistema):** Quando l'operazione di invio termina, il mittente sa qualcosa sullo stato del destinatario?1718
- **Blocco (Decisione Locale di Processo):** La funzione restituisce il controllo subito o sospende il thread finché il buffer applicativo non è riutilizzabile?1719

|Combinazione|Significato Operativo|Esempio di Vita Reale|Esempio Tecnico nel Software|
|---|---|---|---|
|**Sincrona Bloccante**|Il mittente si ferma finché il destinatario non ha ricevuto o risposto17.|**La telefonata:** chiamo, aspetto che l'altro risponda e parlo11.|**RPC / RMI**, richiesta HTTP/Socket con attesa della risposta11.|
|**Sincrona Non Bloccante**|La chiamata ritorna subito, ma l'applicazione riceverà una notifica/attesa differita sull'esito della consegna1720.|**Raccomandata con ricevuta di ritorno:** non aspetto il postino, ma riceverò la ricevuta che attesta la consegna11.|**Future / Promise / async-await:** la funzione ritorna subito un oggetto promessa; il risultato si ritira successivamente11.|
|**Asincrona Non Bloccante**|Invio immediato senza attesa e senza alcuna informazione sul recapito1820.|**Imbucare una lettera ordinaria:** imbucata nella cassetta, nessuna attesa e nessuna notizia11.|`sendto()` su **UDP**, socket configurate con flag non-bloccante, `MPI_Isend`11.|
|**Asincrona Bloccante**|Il processo si sospende localmente per consegnare i dati al middleware, ma ignora se e quando il destinatario leggerà18.|**Portare un pacco allo sportello postale:** faccio la fila e aspetto allo sportello, ma so solo che l'impiegato ha preso in carico il pacco11.|**write()** **su socket TCP bloccante**11.|

>[!warning] La Trappola della `write()` su Socket TCP Quando una chiamata `write()` o `send()` su socket TCP si sblocca e ritorna con successo, **i byte sono stati semplicemente copiati nel buffer del kernel/middleware locale**! Non significa che i dati siano partiti sul cavo, né che siano arrivati a destinazione, né che l'applicazione remota abbia eseguito la propria `read()`. Per questo motivo è una **asincrona bloccante**.

---

### 6. Bufferizzazione e Gestione della Memoria

![[bufferizzazione_memoria_comunicazione.jpg]]

La gestione dei buffer influenza direttamente il grado di autonomia temporale:

- **Buffer Applicativo:** Area di memoria allocata dall'applicazione per preparare o leggere il messaggio.
    - _Domanda chiave:_ **"Quando posso riutilizzarlo?"** (appena la primitiva bloccante ritorna o la non-bloccante segnala il completamento).
- **Buffer di Sistema:** Code gestite dal middleware/sistema operativo.
    - _Domanda chiave:_ **"Quanto è grande?"**

| Dimensione Buffer di Sistema     | Quando la `send` si ferma                                | Anticipo massimo del Mittente  | Chi se ne accorge                                                                                      |
| -------------------------------- | -------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------ |
| **Nessun buffer (dimensione 0)** | **Sempre:** finché il ricevente non esegue la `receive`. | **0 passi (Rendez-vous)**.     | Il mittente ad ogni singolo invio.                                                                     |
| **Finita (capacità** $N$**)**    | Solo quando la coda del buffer è satura.                 | Al più $N$ **messaggi**.       | Il mittente solo sotto sovraccarico. Richiede **controllo di flusso** con feedback (es. finestra TCP). |
| **Illimitata**                   | **Mai**.                                                 | Numero arbitrario di messaggi. | Nessuno, finché non si esaurisce la memoria o il ritardo esplode.                                      |

---

### 7. Comunicazione Persistente vs Transiente

La classificazione riguarda il ciclo di vita del messaggio all'interno del middleware di comunicazione:

- **Comunicazione Transiente (Transitoria):** Il messaggio viene conservato in memoria solo finché mittente e destinatario sono contemporaneamente attivi e connessi. Se il destinatario è spento o la rete si interrompe, il messaggio viene scartato.
    - _Esempi:_ Socket TCP/UDP, chiamate RPC/RMI convenzionali.
- **Comunicazione Persistente:** Il messaggio viene depositato dal middleware su memoria stabile finché non può essere consegnato con certezza26. Il mittente può completare il lavoro e terminare; il destinatario può non essere ancora stato avviato al momento dell'invio.
    - _Esempi:_ Server di posta elettronica SMTP/IMAP, Message-Oriented Middleware (RabbitMQ, Apache Kafka).

![[comunicazione_persistente_vs_transiente.jpg]]

---

### 8. Comunicazione di Gruppo: Broadcast e Multicast

- **Broadcast (1 : Tutti):** Invio indiscriminato a tutti i nodi dell'ambiente27. Semplice a livello LAN ma distruttivo su larga scala (tempeste di broadcast)27.
- **Multicast (1 : Molti):** Invio controllato a un gruppo selezionato di destinatari27.
    - Ampiamente supportato a livello di rete (IP Multicast), ma difficile da implementare in modo trasparente a livello applicativo, dove richiede **reti di overlay** dedicate27.

>[!question] Come gestire le risposte a un messaggio di gruppo? Un'operazione di multicast pone delicati problemi di sincronizzazione sulla risposta:
>
>1. _Nessuna risposta attesa_ (Fire and forget).
>2. _Attesa della prima risposta_ (es. ricerca del primo server disponibile).
>3. _Attesa di un quorum / numero_ $K$ _di risposte_.
>4. _Attesa di tutte le risposte_ (critica: un solo nodo lento o in crash blocca l'intero sistema).

---

### 9. Semantica della Comunicazione e Tolleranza agli Errori

Nei sistemi distribuiti reali i messaggi possono andare persi, arrivare duplicati o giungere disordinati. A seconda di come client e server gestiscono ritrasmissioni e stato si definiscono diverse **semantiche di affidabilità**:

![[semantiche_affidabilita_comunicazione.jpg]]

|Semantica|Garanzia Fornita|Ruolo del Client e del Server|Tipologia di Operazioni Ammesse|Esempi Reali|
|---|---|---|---|---|
|**May-Be**|Il messaggio **forse** arriva; nessun tentativo di recupero o riscontro29.|**Nessuno stato:** né client né server fanno controlli29.|Tolleranti alle perdite (dati volatili)29.|**UDP**, IP29.|
|**At-Least-Once**|Se arriva, arriva **almeno una volta**; possibili duplicati29.|**Client affidabile:** il client gestisce timeout e ritrasmissioni30. Il server è _stateless_ e non riconosce le richieste già processate3031.|Solo operazioni **IDEMPOTENTI**31 (es. `lettura_saldo()`, `imposta_temperatura(20)`).|File System NFS v3, DNS query.|
|**At-Most-Once**|Se arriva, arriva **al più una volta**; niente duplicati eseguiti3132.|**Client + Server cooperativi:** il client ritrasmette su timeout; il server è **stateful** e memorizza la tabella delle richieste già eseguite per filtrare i duplicati senza rieseguire l'azione3132.|Adatta anche a operazioni **NON IDEMPOTENTI**33 (es. `bonifico_100_euro()`, `append()`).|**TCP**, invocazioni RPC avanzate33.|
|**Exactly-Once (Atomicità)**|Il messaggio è trattato **esattamente una volta** ed entrambe le parti concordano sul medesimo esito finale33.|Non è ottenibile con il solo canale di rete: richiede un protocollo applicativo di accordo atomico transazionale3334.|Operazioni critiche che richiedono la proprietà "tutto o niente"34.|**Two-Phase Commit (2PC)**, transazioni bancarie distribuite34.|

>[!danger] L'Illusione del Canale Affidabile Anche un canale perfettamente affidabile (come TCP) **non garantisce la semantica Exactly-Once applicativa**34! Se il server riceve il pacchetto, aggiorna il database e va in crash prima di inviare l'Ack applicativo, il client non sa se l'azione è avvenuta o meno e deve intervenire un protocollo di recupero a livello transazionale3334.

---

### 10. Comunicazione Orientata agli Stream

Fino ad ora il **messaggio** è stato trattato come un'unità discreta e indipendente in cui conta unicamente **se** arriva35. In uno **stream** (flusso continuo di dati multimediali o telemetrici), il fattore tempo entra nella semantica: conta **quando** arriva ciascun elemento e con quale **regolarità**35.

#### Tipologie di Flusso in Base ai Vincoli Temporali

|Modello di Flusso|Vincolo Temporale|Descrizione|Esempio Tipico|
|---|---|---|---|
|**Asincrono**|**Nessuno**35.|I pacchetti arrivano in sequenza ma senza vincoli di tempo per elemento35.|Trasferimento file via FTP/HTTP35.|
|**Sincrono**|Ritardo massimo fissato su ogni elemento preso singolarmente3536.|Ogni pacchetto deve pervenire entro una scadenza definita3536.|Flussi di telemetria, controllo di processo industriale35.|
|**Isocrono**|Ritardo massimo e minimo vincolati sulla **distanza tra elementi consecutivi**3536.|Non conta solo il ritardo del singolo pacchetto, ma la costanza di emissione (un elemento ogni $T$ millisecondi)36.|Flussi audio e video in tempo reale, VoIP3536.|

>[!note] Perché lo Stream Isocrono è Diverso In uno stream sincrono ogni frame video potrebbe arrivare entro la scadenza massima consentita, ma con intervalli irregolari che renderebbero la riproduzione scattosa e inascoltabile36. Il riproduttore esige la regolarità isocrona: **un frame ogni** $T$36. Quando si hanno flussi paralleli (es. audio e video di una videochiamata), occorre inoltre garantire il **Lip-Sync** (allineamento reciproco tra i due flussi entro poche decine di millisecondi)37.

#### Parametri di Qualità di Servizio (QoS)

La qualità di uno stream non si esprime con "affidabile / non affidabile", ma mediante 4 grandezze fondamentali36:

1. **Banda passante richiesta**36.
2. **Ritardo massimo di propagazione (Delay)**36.
3. **Jitter massimo:** Variazione del ritardo tra pacchetti successivi36.
4. **Tasso di perdita tollerato (Packet Loss Rate)**36.

#### Gestione del Jitter e Filosofia dei Protocolli di Streaming
![[buffer_playout_jitter_streaming.jpg]]

1. **Il Buffer di Playout:** Il ricevente non consuma i campioni appena arrivano dalla rete; li accumula in un buffer iniziale per poi emetterli a frequenza costante37. **Il buffer converte il jitter in ritardo puro**3738.
2. **Dimensionamento del Buffer:**
    - _Videochiamata interattiva:_ Il ritardo percepito umano tollera al massimo circa **150 ms**; di conseguenza il buffer deve essere microscopico, accettando di perdere qualche pacchetto38.
    - _Streaming video on-demand (Netflix, YouTube):_ Non essendo interattivo, può accumulare molti secondi di dati in buffer senza alcun degrado percepito, eliminando i glitch visivi38.
3. **"Un pacchetto in ritardo vale meno di un pacchetto perso":** Nei flussi isocroni in tempo reale, ritrasmettere un pacchetto perso (come farebbe TCP) è controproducente: il pacchetto ritrasmesso arriverebbe **dopo** che il frame è già stato visualizzato, risultando inutile e sottraendo banda preziosa38. Per questo motivo si impiegano protocolli senza ritrasmissione (**UDP**, **RTP**), inviando ridondanza in anticipo (**FEC - Forward Error Correction**) o mascherando l'errore per **interpolazione**38.