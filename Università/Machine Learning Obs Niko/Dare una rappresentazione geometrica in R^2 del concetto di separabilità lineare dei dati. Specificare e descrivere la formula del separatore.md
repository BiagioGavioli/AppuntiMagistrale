**Rappresentazione Geometrica**
Un insieme di dati appartenenti a due classi si dice linearmente separabile se esiste una retta che divide completamente le due classi: tutti i punti di una classe si trovano in un semipiano e tutti quelli dell'altra classe nel semipiano opposto, senza errori di classificazione. In $\mathbb{R}^2$, ogni esempio è un punto $x$ = ($x_1$, $x_2$), le cui coordinate rappresentano le due features.
![[Pasted image 20261016170244.png|682]]
La retta è il **separatore**, cioè il confine decisionale tra le due classi. Se non esiste alcuna retta capace di separarle completamente, i dati non sono linearmente separabili nello spazio delle features considerato.

In due dimensioni l'equazione generale è: 
$$w_1x_1+w_2x_2+b=0$$
oppure, in forma vettoriale:
$$\textbf{w}^T\textbf{x}+b=0$$
Dove:
- $x_1, x_2$: valori delle due features dell'esempio
- $w_1, w_2$: pesi delle features; il vettore $\textbf{w}=(w_1, w_2)$, diverso da zero, è perpendicolare alla retta e ne determina l'orientamento
- $b$: termine noto, detto *bias* che determina la posizione della retta rispetto all'origine, a parità di $\textbf{w}$  
Se $w_2 \neq 0$, possiamo riscriverla nella forma familiare $x_2 = mx_1 + q$: 
$$x_2​=\frac{−w1}{​w2​}​x1​−\frac{b}{w2}​$$ Quindi il coefficiente angolare è $m = -w1/w2$ e l'intercetta è $q = -b/w2$. Questa forma si ottiene semplicemente isolando $x2$ nell'equazione del separatore. 

**Come si assegna la classe** 
Per classificare un punto si calcola:
$$s(x) = w_1x_1+w_2x_2+b$$
E il segno del risultato indica da quale parte della retta si trova il punto:
$$\hat{y} = \begin{cases} +1 & \text{se } s(\mathbf{x}) > 0, \\ -1 & \text{se } s(\mathbf{x}) < 0. \end{cases}$$
Se $s(x)=0$, il punto si trova esattamente sulla retta e serve una convenzione per assegnargli una classe. Nel caso di separazione stretta dei dati di training, nessun esempio si trova sul separatore.

**Esempio**
Il classificatore antispam usa la regola:
$$4x_1+4x_2>5$$
Il confine tra le decisioni è quindi la retta:
$$4x_1+4x_2-5=0$$
In questo esempio i pesi sono $w_1=w_2=4$ e il bias è $b=-5$: i punti che superano la soglia vengono classificati come spam.