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