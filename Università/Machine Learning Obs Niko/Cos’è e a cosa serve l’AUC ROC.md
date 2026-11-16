Lo spazio ROC (*Receiver Operating Characteristic*) è un grafico che mette il **TP rate** (cioè la recall) sull'asse $y$ e il **FP rate** sull'asse $x$. Serve a mostrare il compromesso tra benefici (veri positivi) e costi (falsi positivi) di un classificatore binario.
$$
\text{TPR} = \frac{TP}{TP + FN}, \quad \text{FPR} = \frac{FP}{FP + TN}.
$$
Un classificatore che restituisce solo un'etichetta, detto $discreto$, produce una singla matrice di confusione e quindi un solo punto $(\text{FPR},\text{TPR})$. Punti e regioni da ricordare:
- Un punto è migliore di un altro se sta più a nord-ovest, cioè con TPR più alto, FPR più basso, o entrambi.
- Il punto $(0,1)$ rappresenta la classificazione perfetta.
- La diagonale $y=x$ rappresenta l'indovinare a caso. Un classificatore che predice "positivo" la metà delle volte, a caso, sta nel punto (0,5; 0,5).
- I punti nel triangolo in basso a destra sono peggiori nel caso.

#### **Come si costruisce la curva**
Molti modelli, come Naive Bayes o le reti neurali, restituiscono uno **score** o una probabilità. Fissando una soglia, "sopra la soglia = positivo", il modello diventa un classificatore discreto. Ogni soglia produce un punto diverso nello spazio ROC.

Si immagina di far scendere la soglia da $+\infty$ a $-\infty$:
- Con soglia $+\infty$ nessuna istanza è classificata positiva e si parte da $(0,0)$.
- Abbassando la soglia, al curva sale e va verso destra.
- Con soglia $-\infty$ tutto è classificato positivo e la curva termina in $(1,1)$.

##### **Esempio delle slide** 
Un test set ha 20 istanze, 10 positive e 10 negative, ordinate per score. Le soglie considerate sono $1,0.9,0.8,...,0.1$.

| Soglia    | Evento                                                  | Punto $(\mathrm{FPR},\mathrm{TPR})$ |
| --------- | ------------------------------------------------------- | ----------------------------------- |
| $+\infty$ | Nessun positivo predetto                                | $(0,0)$                             |
| 0,9       | La prima istanza è classificata positiva e lo è davvero | $(0;0{,}1)$                         |
| 0,8       | Anche la seconda è un vero positivo                     | $(0;0{,}2)$                         |
| 0,7       | La terza è classificata positiva ma è negativa          | $(0{,}1;0{,}2)$                     |
Una ROC costruita da un insieme finito di istanze è una funzione a gradini, che tende alla curva vera quando le istanze aumentano.

##### **Insensibilità allo sbilanciamento**
Le curva ROC non cambiano se varia la proporzione tra positivi e negativi nel test set. TPR e FPR sono rapporti calcolati ciascuno su una sola colonna della matrice di confusione. Accuracy, precision e F1 usano invece valori di entrambe le colonne, quindi dipendono dalla distribuzione delle classi

#### **L'AUC** 
L'AUC riduce la curva a un solo numero, utile per confrontare classificatori. E' l'area sotto la curva ROC ed equivale alla probabilità che il classificatore dia uno score più alto a un positivo scelto a caso che a un negativo scelto a caso. Indica quando il modello sa distinguere le classi.

| Valore | Significato |
| :--- | :--- |
| $\text{AUC} = 1$ | Caso migliore: le classi sono distinte senza errori. |
| $0{,}5 <$<br>$\text{AUC} < 1$ | Le distribuzioni degli score si sovrappongono; per esempio 0,8 significa circa 80% di probabilità di distinguere correttamente. |
| $\text{AUC} = 0{,}5$ | Classificatore non informativo, equivalente a un'ipotesi casuale. |
| $\text{AUC} = 0$ | Distingue perfettamente le classi, ma con etichette invertite. |
Se due classificatori hanno AUC diversa, quello con area maggiore ha in media prestazioni migliori. Un classificatore con AUC più alta può però andare peggio in una regione specifica dello spazio ROC.

#### **ROC o Precision-Recall**
La curva Precision-Recall (PR) mette la recall sull'asse $x$ e la precisione sull'asse $y$. Il punto ideale è l'angolo in alto a destra.

Con dati molto sbilanciati la ROC può sembrare ottima. Il FPR ha al denominatore un gran numero di veri negativi, quindi molti falsi positivi spostano poco la curva. La PR non usa i veri negativi e si concentra sulla classe minoritaria.

Per un classificatore casuale l'AUC ROC resta $0{,}5$, mentre la linea di base PR dipende dalla proporzione di positivi. Le ROC vanno usate con classi circa bilanciate e le PR con sbilanciamento da moderato a forte.

#### Risposta sintetica
ROC è una metrica di valutazione per algoritmi di classificazione che *misura la capacità del modello di distinguere correttamente tra positivi e negativi*.
Utilizza le misure *TPR* e *FPR* per definire le coordinate di ciascun punto nel grafico, generando una curva che parte dall'origine e termina nell'angolo in alto a destra.
Per ottenere un *valore numerico si calcola l'area sotto la curva* AUC-ROC, il cui risultato può essere interpretato come segue:
- un valore *AUC=1* indica che il modello distingue perfettamente tra le classi e la curva si trova nell'angolo in alto a sinistra
- un valore *1 < AUC < 0.5* indica che il modello commette degli errori, e più si avvicina a 1 e migliori sono le prestazioni
- un valore *AUC <= 0.5* indica delle performance pessime del modello in quanto la distinzione tra le classi avviene in maniera casuale
- un valore *AUC = 0* indica un caso particolare in cui il modello distingue perfettamente tra le classi ma ne inverte le etichette