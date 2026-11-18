**Generalizzazione:** la sfida centrale del machine learning è comportarsi bene su input nuovi, mai visti prima, cioè la *generalization*. 
- In fase di fitting si vuole ridurre il *training error*. 
- In fase di predizione si vuole ridurre il *generalization error* (o *test error*). 
Le prestazioni di un algoritmo dipendono da due fattori: rendere piccolo il training error e rendere piccolo il *gap* tra training error e test error.

**Underfitting:** si ha quando il modello non riesce ad ottenere un errore sufficientemente basso sul training set.  E' di solito causato da un *bias* alto, ossia il modello è troppo semplice e, ad esempio, assume che i dati siano lineari quando in verità seguono una funzione complessa. Ha errore alto sul training e test set.

**Overfitting:** si ha quando il gap tra training error e test error è troppo grande. E' causato da una *variance* alta: il modello va molto bene sul training ma ha errori alti sul test, perché rappresenta anche il rumore presente nei dati di training. 

**Capacità del modello:** si controlla la tendenza a fare overfitting o underfitting modificando la *capacity* cioè la varietà di funzioni target che il modello è in grado di apprendere.
- Con capacità bassa il modello fatica a fittare il training set
- Con capacità alta il modello può andare in overfitting, perché memorizza proprietà del training set che non servono sul test set.
- La capacità si controlla scegliendo lo spazio delle ipotesi. Ad esempio, passando da un polinomio di grado 1 ($Y=aX+b$) a uno di grado 9 ($Y = b + \sum_{i=1}^{9} a_i x^i$) si aumenta la capacità.
- Per evitare l'overfitting, i parametri stimati dai dati devono essere molto meno dei punti dati

![[Pasted image 20261118111801.png]]

