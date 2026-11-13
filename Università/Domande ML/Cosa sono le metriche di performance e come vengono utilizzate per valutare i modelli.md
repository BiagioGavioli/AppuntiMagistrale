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