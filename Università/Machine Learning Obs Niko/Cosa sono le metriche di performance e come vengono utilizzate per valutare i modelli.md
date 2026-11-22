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


1) Hard classification: fornisce una classificazione definitiva 
2) Soft classification: fornisce la distribuzione di probabilità su tutte le possibili classi
3) Confusion matrix: dove ci sono 2 o più classi, massimizza il numero di label corrette assegnate
4) Accuracy: proporzione tra istanze di classificazione correttamente assegnate
5) Error rate: proporzione tra istanze di classificazione erroneamente assegnate
6) True and false positive rate: proporzione di label true (false) correttamente predette come true (false)
7) Recall o Sensitivity: misura l'abilità di identificare le istanze positive correttamente
8) Specificity: proporzione di esempi false correttamente predetti come false 
9) Precision: proporzione di esempi true correttamente predetti come true
10) F - Measure o F1 - Score: media armonica tra precision e recall. Penalizza gli squilibri, quindi per avere un valore alto, precision e recall devono assomigliarsi
11) Receiver operating characteristics (ROC) space: riporta il TPR (recall, più alto è meglio) contro il FPR (più basso è meglio). Un classificatore discreto è un singolo punto. Per un modello che restituisce uno score, variando la soglia 𝑡 si ottengono molti punti (FPR, TPR) calcolati sul test set. Collegati, formano la curva ROC, che va da (0,0) a (1,1). Il punto ideale è (0,1) e la diagonale è il caso. L'AUC riassume la curva in un solo numero.
12) Area under the ROC curve (AUC ROC): probabilità che un classificatore assegni a un'istanza positiva scelta a caso un punteggio più alto rispetto a un'istanza negativa scelta a caso.
13) Precision recall (PR) curve: mostra il trade-off tra il trovare quanti più positivi effettivi possibili (Recall) e rendere affidabile la predizione di positivi. Il processo di creazione della curva è simile a quello ci creazione della curva ROC
14) Classificatori multi-classe (no-average, macro-average, micro-average)
	1) no-average: calcola *precision* e *recall* per ogni classe nel dataset, considerando la classe specifica come *positiva* e tutte le altre come *negative*
	2) macro-average: calcola *precision* e *recall* per ogni classe, dopodiché calcola la media delle *precision* e delle *recall* di tutte le classi
	3) micro-average: bisogna calcolare prima le predizioni *true positive* (TP), *false positive* (FP) e *false negative* (FP) su tutte le classi, dopodiché calcolare *precision* e *recall* utilizzando i valori calcolati
15) Mean squared error (MSE): mostra quanto le predizioni sono lontane dal valore effettivo, calcolando la media della differenza al quadrato:	$$MSE = \frac{1}{N} \sum_{i=1}^{N} (y_i - \widehat{y_i})^2$$

16) Root mean squared error (RMSE): misura la deviazione standard degli errori di predizione o residui: $$RMSE = \sqrt{\frac{1}{N} \sum_{i=1}^{N} (y_i - \widehat{y_i})^2}$$

17) Mean absolute error (MAE): calcola il valore medio assoluto delle differenze tra gli $y_i$ originali e gli $\hat{y}$ predetti su tutte le istanze nel test set: $$MAE = \frac{1}{N} \sum_{i=1}^{N} |y_i - \widehat{y_i}|$$
18) Mean absolute percentage error (MAPE): misura l'errore percentuale medio tra i valori veri e quelli predetti (sulle singole osservazioni): $$MAPE = \frac{100}{N} \sum_{i=1}^{N} \left| \frac{y_i - \widehat{y_i}}{y_i} \right|$$
19) Weighted mean absolute percentage error (wMAPE): misura l'errore percentuale medio tra i valori veri e quelli predetti (su tutte le osservazioni)
20) $R^2$ o coefficiente di determinazione: misura statistica che fornisce informazioni su quanto bene un modello fitta i data point
21) Adjusted $R^2$: tiene conto del numero di variabili predittive, aumentando solo se il miglioramento del fit del modello compensa l'aggiunta del nuovo parametro