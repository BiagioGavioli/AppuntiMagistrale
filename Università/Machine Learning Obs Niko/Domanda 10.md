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
e che le misure osservate siano leggermente disturbate dal rumore. Usiamo questi 11 punti inventati:
$$
\begin{align*}
(x_1, y_1) &= (-1{.}0, -2{.}00) \\
(x_2, y_2) &= (-0{.}8, -1{.}05) \\
(x_3, y_3) &= (-0{.}6, -0{.}43) \\
(x_4, y_4) &= (-0{.}4, 0{.}17) \\
(x_5, y_5) &= (-0{.}2, 0{.}85) \\
(x_6, y_6) &= (0{.}0, 0{.}78) \\
(x_7, y_7) &= (0{.}2, 1{.}25) \\
(x_8, y_8) &= (0{.}4, 1{.}40) \\
(x_9, y_9) &= (0{.}6, 1{.}82) \\
(x_{10}, y_{10}) &= (0{.}8, 2{.}14) \\
(x_{11}, y_{11}) &= (1{.}0, 2{.}00)
\end{align*}
$$
I dati possono essere rumorosi e il modello deve cogliere l'andamento generale, non necessariamente riprodurre ogni oscillazione osservata.

Per ciascun modello si apprendono i coefficienti minimizzando la somma dei residui al quadrato:
$$S(\mathbf{w}) = \sum_{i=1}^{n} [y_i - g(x_i)]^2$$

**Come interpretare i tre grafici**
- **Un parametro: underfitting**:
  Il modello può scegliere soltanto una costante:  $$\hat{y}=w_0$$ Sui punti inventati, il valore appreso è:  $$\hat{y}=0,63$$Il grafico è una retta orizzontale: non riesce a seguire né la crescita né la curvatura dei dati.

  Questo è un esempio di underfitting: il modello ha la capacità insufficiente e non riesce a ottenere un errore basso neppure sui dati di training. Questa situazione è associata a un modello troppo semplice e a bias elevato
  
- **Sei parametri: buon compromesso**
  Il modello è un polinomio id grado massimo 5:
$$\hat{y}=w_0+w_1x+w_2x^2+w_3x^3+w_4x^4+w_5x^5$$
  Per i nostri dati, la curva appresa è approssimativamente: $$\hat{y}=0,920+1,185x−0,289x^2+2,245x^3−0,614x^4−1,437x^5$$
  Nel grafico segue l'andamento dei punti senza dover passare esattamente per ciascuno di essi. In questo specifico confronto rappresenta un buon compromesso tra adattamento e generalizzazione.

- **Undici parametri: overfitting**
  Il modello è un polinomio di grado massimo 10:  $$\hat{y}=w_0+w_1x+...+w_{10}x^{10}$$
  Con 11 punti aventi ascisse distinte, un polinomio di grado al massimo 10 può interpolarli tutti: l'errore di training diventa praticamente nullo. Questo applica la proprietà richiamata nelle slide secondo cui $n$ punti possono essere interpolati con un polinomio di grado al massimo $n-1$.

  In questo caso, però, tra i punti la curva presenta oscillazioni marcate e si allontana dall'andamento reale. Il modello sta riproducendo anche il rumore delle osservazioni.

  Questo indica l'overfitting: un ottimo andamento di training non si traduce in buone previsioni su nuovi input. Si viene a creare un divario eccessivo tra errore di training e errore di generalizzazione

**Grafici** 

![[Pasted image 20261019100125.png]]

Passando da 6 a 11 parametri, l'errore di training migliora, ma quello sui nuovi input peggiora.