La *varianza* rappresenta la *misura di come varia la funzione target al variare dei dati di input*.
$$variance(\hat{y}) = \sigma^2(\hat{y}) = \text{E}[(\hat{y} - \text{E}(\hat{y}))^2] = \sum_{i=1}^{N} (\hat{y}_i - \mu)2$$
La varianza di un set di numeri è la misura di quanto i valori sono sparsi rispetto al valore medio. In pratica, indica quanto le performance di un modello predittivo cambiano quando è allenato su un subset diverso dei dati di training.

![[Pasted image 20261118173809.png|352]]

**!!! Un'alta varianza generalmente causa overfitting !!!**

Un valore di *varianza alto* indica che un cambiamento nei dati di input comporta un *grande cambiamento della funzione target*, il modello raffigura anche il rumore dei dati.
Un valore di *varianza basso* invece suggerisce che il modello è consistente.

L'ideale sarebbe avere un basso bias e una bassa varianza, tuttavia queste due misure sono spesso in conflitto tra loro ed è necessario ricercare un compromesso.

- alto bias ed alta varianza $\rightarrow$ pessime performance, inaccuratezza e inconsistenza
- alto bias e bassa varianza $\rightarrow$ underfitting
- basso bias ed alta varianza $\rightarrow$ overfitting

La varianza è spesso considerata assieme al concetto di bias, un errore sistematico che misura la tendenza di un modello di preferire un certo tipo di risultati.

**Bias, varianza e rimedi**
Il legame con bias e varianza è dato dalla formula : 
$$\text{generalization error} = \text{bias}^2 + \text{variance} + \text{irreducible error}$$
L'errore irriducibile è il rumore nei dati. Si mitiga rimuovendo gli outlier e controllando le fonti dei dati, ad esempio sensori malfunzionanti.

Tra bias e varianza c'è un compromesso (*tradeoff*): ridurre l'uno può aumentare l'altra. Possibili soluzioni sono:
- Raccogliere più dati, per ridurre la varianza
- Fare feature engineering, per ridurre sia bias che varianza
- Usare la regolarizzazione (L1, L2) che aggiunge una penalità alla loss
- Semplificare il modello, ad esempio con il pruning degli alberi troppo profondi, per ridurre la varianza
- Usare modelli più complessi per ridurre il bias