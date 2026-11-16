**Generalizzazione:** la sfida centrale del machine learning è comportarsi bene su input nuovi, mai visti prima, cioè la *generalization*. In fase di fitting si vuole ridurre il *training error*, cioè l'errore misurato sui dati di training. In fase di predizione si vuole ridurre il *generalization error* (o *test error*). Le prestazioni di un algoritmo dipendono da due fattori: rendere piccolo il training error e rendere piccolo il *gap* tra training error e test error. Questi due fattori corrispondono alle due sfide centrali, underfitting e overfitting.

**Underfitting:** si ha quando il modello non riesce ad ottenere un errore sufficientemente basso sul training set. Nel grafico dell'errore in funzione della capacità, è il regime in cui training error e generalization error sono entrambi alti. E' di solito causato da un *bias* alto, ossia il modello è troppo semplice e, ad esempio, assume che i dati siano lineari quando in verità seguono una funzione complessa. Ha errore alto sul training e test set.

**Overfitting:** si ha quando il gap tra training error e test error è troppo grande. Nel regime di overfitting, il gap di generalizzazione supera la riduzione del training error. E' causato da una *variance* alta: il modello va molto bene sul training ma ha errori alti sul test, perché rappresenta anche il rumore presente nei dati di training. 

**Capacità del modello:** si controlla la tendenza a fare overfitting o underfitting modificando la *capacity* cioè la varietà di funzioni target che il modello è in grado di apprendere.
- Con capacità bassa il modello fatica a fittare il training set
- Con capacità alta il modello può andare in overfitting, perché memorizza proprietà del training set che non servono sul test set.
- La capacità si controlla scegliendo lo spazio delle ipotesi. Ad esempio, passando da un polinomio di grado 1 a uno di grado 9 si aumenta la capacità.
- Per evitare l'overfitting, i parametri stimati dai dati devono essere molto meno dei punti dati

**Bias, varianza e rimedi**
Il legame con bias e varianza è dato dalla formula delle slide: 
$$\text{generalization error} = \text{bias}^2 + \text{variance} + \text{irreducible error}$$
L'errore irriducibile è il rumore nei dati. Si mitiga rimuovendo gli outlier e controllando le fonti dei dati, ad esempio sensori malfunzionanti.

Tra bias e varianza c'è un compromesso (*tradeoff*): ridurre l'uno può aumentare l'altra. Possibili soluzioni sono:
- Raccogliere più dati, per ridurre la varianza
- Fare feature engineering, per ridurre sia bias che varianza
- Usare la regolarizzazione (L1, L2) che aggiunge una penalità alla loss
- Semplificare il modello, ad esempio con il pruning degli alberi troppo profondi, per ridurre la varianza
- Usare modelli più complessi per ridurre il bias

