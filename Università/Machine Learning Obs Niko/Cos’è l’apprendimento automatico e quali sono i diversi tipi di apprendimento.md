#### Cos’è l’apprendimento automatico e quali sono i diversi tipi di apprendimento?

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