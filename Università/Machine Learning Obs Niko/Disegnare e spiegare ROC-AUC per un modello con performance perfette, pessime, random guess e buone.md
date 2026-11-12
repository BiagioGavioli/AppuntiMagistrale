La curva ROC mette il TP rate sull'asse $y$ e il FP sull'asse $x$. Ogni soglia sullo score del classificatore dà un punto. La curva parte da $(0,0)$ con soglia $+\infty$ e termina in $(1,1)$ con soglia $-\infty$.

L'**AUC** è l'area sotto questa curva. E' uguale alla probabilità che il classificatore assegni uno score più alto a un positivo scelto a caso che a un negativo scelto a caso. Indica quanto il modello sa distinguere le classi, con valori da 0 a 1.

![[Pasted Image 20261110.png]]

Breve spiegazione dei vari casi:
- **Perfetto**: le due distribuzioni sono separate, senza FP né FN.
- **Buono**: le distribuzioni si sovrappongono solo in parte.
- **Random Guess**: le distribuzioni coincidono, il modello non distingue gli esempi
- **Pessimo**: distingue perfettamente, ma assegna le etichette sbagliate

##### Come leggere i punti nello spazio ROC
- Un punto è migliore di un altro se sta più a nord-ovest, cioè con TPR più alto o FPR più basso
- Il punto $(0,1)$ è la classificazione perfetta
- La diagonale rappresenta l'ipotesi casuale. Un classificatore che indovina "positivo" il 70% delle volte sta in $(0,7;0,7)$
- I punti sotto alla diagonale sono peggiori del caso
Un'AUC più alta indica prestazioni medie migliori, ma non garantisce di essere migliore in ogni regione.

##### Precision-Recall nei casi limite
