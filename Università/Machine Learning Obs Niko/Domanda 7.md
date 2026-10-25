Lo spazio ROC è un grafico che mette il **TP rate** (cioè la recall) sull'asse $y$ e il **FP rate** sull'asse $x$. Serve a mostrare il compromesso tra benefici (veri positivi) e costi (falsi positivi) di un classificatore binario.
$$
\text{TPR} = \frac{TP}{TP + FN}, \quad \text{FPR} = \frac{FP}{FP + TN}.
$$
Un classificatore che restituisce solo un'etichetta, detto $discreto$, produce una singla matrice di confusione e quindi un solo punto $(\text{FPR},\text{TPR})$. Punti e regioni da ricordare:
- Un punto è migliore di un altro se sta più a nord-ovest, cioè con TPR più alto, FPR più basso, o entrambi.
- Il punto $(0,1)$ rappresenta la classificazione perfetta.
- La diagonale $y=x$ rappresenta l'indovinare a caso. Un classificatore che predice "positivo" la metà delle volte, a caso, sta nel punto (0,5; 0,5).
- I punti nel triangolo in basso a destra sono peggiori nel caso.



