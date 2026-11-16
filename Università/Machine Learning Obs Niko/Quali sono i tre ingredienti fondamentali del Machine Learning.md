
#### Quali sono i tre ingredienti fondamentali del Machine Learning?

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