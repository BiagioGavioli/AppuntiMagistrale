L'MSE (*Mean Squared Error*, errore quadratico medio) misura quanto, in media, le previsioni di un modello di discostano dai valori reali. Per un insieme di $n$ esempi:
$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
dove:
- $y_i$ è il valore osservato
- $\hat{y}_i$ è il valore previsto dal modello
- $y_i - \hat{y}_i$ è il residuo dell'esempio $i$

Il residuo è la differenza tra il valore osservato e quello stimato dal modello. Elevando al quadrato, gli errori positivi e negativi non si compensano e gli errori grandi valgono di più.

**Uso nella regressione lineare**
Nella regressione lineare, l'algoritmo cerca i pesi che rendono le previsioni più vicine ai valori desiderati. Le slide descrivono questo problema come la minimizzazione della somma dei residui al quadrato:
$$\text{S} = \sum_{i=1}^{n} (\epsilon_i)^2$$
Questa quantità è strettamente collegata all'MSE: l'MSE è la sua media, cioè:
$$MSE = \frac{S}{n}$$
Il metodo dei minimi quadrati trova i parametri che minimizzano $S$; pertanto, minimizza anche l'MSE sui dati di training.

**Uso negli alberi regressori**
L'MSE viene usato per valutare l'impurità di un nodo in un albero regressore. Se l'MSE di un nodo è ritenuto accettabile, il nodo diventa una foglia e memorizza il valore di regressione, cioè un numero reale.

Quindi, in questo contesto, un MSE basso indica che i valori target degli esempi nel nodo sono vicini tra loro e possono essere rappresentati bene da un unico valore previsto.