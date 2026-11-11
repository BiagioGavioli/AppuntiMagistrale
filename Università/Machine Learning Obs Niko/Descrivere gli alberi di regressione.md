Un albero regressore è un albero decisionale utilizzato per prevedere una variabile target numerica continua, anziché una classe. Ogni foglia contiene quindi un valore numerico e identifica una regione dello spazio degli input nella quale le istanze hanno valori del target simili.

La differenza fondamentale rispetto a un albero di classificazione riguarda l'output:
- Un albero di classificazione assegna una classe, per esempio "positivo" o "negativo"
- Un albero regressore restituisce un numero, per esempio il prezzo previsto di un oggetto

**Struttura e previsione di una nuova istanza**
La struttura è quella di un albero decisionale: i nodi interni eseguono test sulle features, i rami rappresentano i possibili esiti e le foglie forniscono la previsione. Per una nuova istanza si parte dalla radice, si seguono i rami corrispondenti alle condizioni soddisfatte e si restituisce il valore della foglia raggiunta.

Il valore assegnato a una foglia è la **media** dei valori target degli esempi di training che vi appartengono. Se $Y$ è l'insieme dei valori target della foglia, la previsione è quindi: 
$$ \hat{y} = \bar{y} = \frac{1}{|Y|} \sum_{y \in Y} y $$
Di conseguenza, tutte le nuove istanze che raggiungono la stessa foglia ricevono la stessa previsione numerica.

**Come viene costruito**
Durante l'apprendimento, l'algoritmo suddivide progressivamente gli esempi in gruppi con valori target sempre più omogenei. Per la regressione, l'impurità viene misurata mediante la varianza dei valori target, cioè la distanza quadratica media dalla loro media:
$$ \operatorname{Var}(Y) = \frac{1}{|Y|} \sum_{y \in Y} (y - \bar{y})^2 $$
Una varianza bassa indica che i valori target del gruppo sono vicini tra loro e possono essere rappresentati bene da un unico valore medio.

Se uno split divide il gruppo di sottoinsiemi $Y_1,...,Y_\ell$, si valuta la media ponderata delle varianze dei gruppi ottenuti:
$$ \operatorname{Var}_{\text{split}} = \sum_{j=1}^{\ell} \frac{|Y_j|}{|Y|} \operatorname{Var}(Y_j)$$
Si sceglie lo split che minimizza questa quantità: il peso $|Y_j|/|Y|$ tiene conto del numero di esempi presenti in ciascun gruppo. Quando la varianza è nulla o inferiore a una soglia sufficientemente bassa, il gruppo viene considerato omogeneo e può diventare una foglia.