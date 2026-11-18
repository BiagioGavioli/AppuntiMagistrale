Il *bias* è un tipo di errore sistematico che rappresenta la *tendenza del modello a favorire un certo tipo di risultati*, e si misura come la differenza tra i valori predetti e quelli reali.
$$ bias(\hat{y}) = E(\hat{y})-y=E(\hat{y}-y)$$
Il *bias* indica quanto sono lontani i valori predetti dal modello rispetto ai valori reali.
Se la media dei valori predetti è lontana dal valore reale, allora abbiamo un *alto bias*, sinonimo di un modello troppo semplice che effettua assunzioni sbagliate. 

![[Pasted image 20261118172421.png|343]]

**!!! Un alto bias generalmente causa underfitting !!!** 

Idealmente vorremo sempre che il bias avesse un valore basso, tuttavia questa misura è spesso in conflitto con il concetto di varianza ed è pertanto necessario trovare un compromesso tra le due.

- alto bias ed alta varianza $\rightarrow$ pessime performance, inaccuratezza e inconsistenza
- alto bias e bassa varianza $\rightarrow$ underfitting
- basso bias ed alta varianza $\rightarrow$ overfitting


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