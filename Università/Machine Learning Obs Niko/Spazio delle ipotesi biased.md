**Spazio delle ipotesi biased**
Uno spazio delle ipotesi è *biased*, nel senso di una restrizione della rappresentazione, quando consente di esprimere soltanto una parte dei concetti potenzialmente apprendibili. Alcune soluzioni vengono quindi escluse a priori (*restriction bias* o *language bias*).

Per esempio, se si ammettono soltanto ipotesi espresse come congiunzioni di condizioni, non si possono rappresentare tutti i possibili concetti.

La conseguenza importante è che il concetto target potrebbe non essere contenuto in $H$: in quel caso, nessuna ricerca all'interno di quello spazio non può trovare una rappresentazione del target. E' per questo che la scelta dello spazio delle ipotesi è fondamentale.

**Spazio delle ipotesi ubiased**
In questo confronto, uno spazio *unbiased* è uno spazio completo dal punto di vista della rappresentazione: non esclude a priori nessuno dei concetti del dominio considerato (*complete hypothesis space*).

Nel caso di un insieme finito di istanze $\mathcal{X}$ e di concetti booleani, ogni concetto corrisponde a un sottoinsieme di $\mathcal{X}$, quello delle istanze positive. Uno spazio capace di rappresentarli tutti corrisponde quindi all'insieme delle parti:
$$H=\mathcal{P}(\mathcal{X})$$
**Attenzione: spazio completo non significa algoritmo senza bias**
Anche se lo spazio può rappresentare tutti i concetti, l'algoritmo può comunque preferire alcune ipotesi rispetto ad altre: questo è un *preference bias* o *search bias*).

**Esempio C4.5**
- Opera in uno spazio delle ipotesi completo
- Preferisce alberi più corti
- Preferisce collocare vicino alla radice gli attributi con maggior information gain

C4.5 può generalizzare grazie al suo bias di ricerca, pur non escludendo concetti attraverso il linguaggio di rappresentazione.

| Aspetto                 | Spazio biased per restrizione                  | Spazio unbiased nella rappresentazione                               |
| ----------------------- | ---------------------------------------------- | -------------------------------------------------------------------- |
| Ipotesi rappresentabili | Soltanto una parte dei concetti possibili.     | Tutti i concetti del dominio considerato.                            |
| Presenza del target     | Non è garantita.                               | Il target è rappresentabile.                                         |
| Bias dell’algoritmo     | Può derivare dalla restrizione del linguaggio. | Può comunque derivare dalle preferenze e dalla strategia di ricerca. |