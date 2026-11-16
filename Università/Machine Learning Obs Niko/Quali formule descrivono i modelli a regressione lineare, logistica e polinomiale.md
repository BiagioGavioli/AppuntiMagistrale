**PDF 3**
Un regressore lineare è un modello di apprendimento supervisionato che prevede un valore target numerico a partire da una o più caratteristiche dell'istanza, assumendo una relazione lineare tra gli input e gli output. L'apprendimento parte da esempi $(x_i, y_i)$, nei quali sono noti sia le caratteristiche, sia il valore target, e cerca una funzione $g$ che ne approssimi la relazione. 

Lo scopo non è necessariamente passare esattamente per tutti i punti di training: i dati possono contenere rumore e il modello deve catturare l'andamento generale del fenomeno.

**Formula e rappresentazione geometrica**
- **Regressione lineare semplice**: Quando si utilizza una sola feature $x$, il modello è  $$\hat{y}=g(x)=w_0+w_1x$$  dove:
	- $\hat{y}$ è il valore previsto
	- $x$ è il valore della feature
	- $w_0$ è l'intercetta, cioè il valore previsto quando $x=0$ 
	- $w_1$ è il coefficiente angolare: indica di quanto cambia la previsione quando $x$ aumenta di un'unità 
	Geometricamente, il modello è una retta nel piano $(x,y)$. I due parametri $w_0$ e $w_1$ ne determinano rispettivamente la posizione e la pendenza.

**Regressione lineare multipla**
Se l'istanza è descritta da più features, il modello diventa: $$\hat{y}=g(x)=w_0+w_1x_1+...+w_kx_k$$
Ogni coefficiente $w_j$ indica la variazione della previsione per un incremento unitario della feature $x_j$ mantenendo costanti le altre. Geometricamente, con due features, il modello è un piano nello spazio $(x_1,x_2,y)$; con più features si generalizza a un iperpiano.

**Come viene appreso: il metodo dei minimi quadrati**
L'addestramento consiste nel trovare i pesi che rendono le previsioni il più possibile vicine ai valori osservati. Per ogni esempio di definisce il residuo:
$$\epsilon_i=y_i-\hat{y_i}$$
cioè la differenza tra valore reale e valore previsto. Il metodo dei minimi quadrati sceglie i parametri minimizzando la somma dei residui al quadrato:
$$S(\mathbf{w}) = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
Nella regressione semplice, questo significa minimizzare:
$$S(w_0, w_1) = \sum_{i=1}^{n} \left[ y_i - (w_0 + w_1 x_i) \right]^2$$
*Procedimento (provare a farlo su carta): si calcolano le derivate parziali rispetto ai parametri, si pongono uguali a zero e si risolve il sistema ottenuto. Una volta appresi i pesi, si effettua una previsione sostituendo nella formula le features della nuova istanza.*

**Esempio** 
Modello che stima la percentuale di persone con malattie cardiache in funzione delle percentuali di persone che vanno al lavoro in bicicletta e che fumano:
$$\overline{\text{heartdisease}} = 15 - 0{,}2 \cdot \text{biking} + 0{,}178 \cdot \text{smoking}$$
E' una regressione lineare multipla perché combina due features per prevedere un unico valore numerico. A parità dell'altra feature, il coefficiente di *biking* è negativo, mentre quello di *smoking* è positivo.

#### Risposta sintetica
Il modello di *regressione lineare* assume una *relazione lineare tra i dati*, nel piano viene rappresentata come una retta la cui distanza dai punti rappresenta l'errore di predizione.
La formula di regressione lineare è: $$y = w_0 + w_1x_1$$
Il modello di *regressione polinomiale* invece assume una *relazione non lineare tra i dati* e si rappresenta nel grafico come una curva che varia in base al grado del polinomio.
La formula di regressione polinomiale è: $$y=w_0 + w_1x + w_2x^2 + \ldots + w_kx^k$$
La *regressione logistica* invece utilizza una *funzione sigmoide* per la predizione in cui ciascun valore è compreso nell'intervallo 0 e 1 e appartiene ad una classe se supera una certa soglia, solitamente 0.5.
La formula di regressione logistica è: $$y=\sigma(w^Tx)$$
dove $\sigma$ rappresenta la funzione sigmoide ovvero: $$\sigma = \frac{1}{1+e^{-x}}$$ 