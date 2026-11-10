
_L'ottimalità è garantita dalla **condizione di ammissibilità** per ogni nodo: la stima euristica deve essere ottimista (non sovrastimare il costo reale), cioè $h^* (n) <= h(n)$.
### Algoritmi

### 1. Forward Checking (FC)

> "Quando assegno un valore alla variabile corrente $X$, **FC filtra esclusivamente i domini delle variabili future adiacenti a $X$** con cui condivide un vincolo diretto ($X \to Y$). Non fa alcuna propagazione tra le variabili future tra loro: si limita a garantire l'arco-consistenza tra la variabile appena assegnata e le non assegnate."

- **Frase chiave da ricordare:** _"Solo da variabile corrente verso variabili future adiacenti."_
    

### 2. Partial Look Ahead (PLA)

> "PLA fa prima Forward Checking dalla variabile corrente verso le future, e poi esegue **un solo passaggio in avanti** controllando i vincoli tra le sole variabili future secondo un ordine prestabilito (**Directional Arc Consistency - DAC**, es. $Y_i \to Y_j$ con $i < j$). Il suo limite è che se il dominio di una variabile successiva ($Y_j$) perde valori, PLA **non torna indietro** a riverificare se le variabili precedenti ($Y_i$) hanno perso supporto, perché non prevede iterazioni a ritroso."

- **Frase chiave da ricordare:** _"FC + DAC (un solo passaggio in avanti tra le future, senza feedback loops)."_
    

### 3. Full Look Ahead (FLA / MAC)

> "FLA (o Maintaining Arc Consistency) è il più completo e costoso: dopo l'assegnamento della variabile corrente, applica la **Full Arc Consistency (come AC-3) sull'intero sottografo delle variabili future**. Gestisce una coda di archi: ogni volta che il dominio di una qualunque variabile futura si riduce, tutti gli archi entranti verso di essa vengono rimessi in coda per essere riverificati a cascata, continuando a propagare finché non si raggiunge un punto fisso o un dominio vuoto."

- **Frase chiave da ricordare:** _"FC + Full AC sulle future (propagazione a cascata con coda di archi fino a punto fisso)."_

### Grafi

#### A*
Faccio costo del cammino + costo del nodo che guardo
Espando guardando i costi dal + basso al più alto fino al goal
#### Greedy Best Search
Guardo solo il costo del cammino ignorando i costi accumulati
Mi interessa solo il costo del singolo cammino più basso per il goal
#### Uniform Cost Search
Sommo i costi dei cammini
Espando in base ai costi più bassi dei cammini
#### Depth First Search
Espando andando verso il basso fino al risultato finale, non mi interessano i costi
#### Breadth First Search
Espando allargandomi di livello in livello fino al risultato finale, non mi interessano i costi.
Il risultato finale è il numero di archi più basso al risultato.
Il costo finale è determinato dalla somma dei numeri sugli archi.
