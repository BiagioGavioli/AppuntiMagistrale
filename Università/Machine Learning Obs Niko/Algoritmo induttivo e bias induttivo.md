**Che cos’è un algoritmo di apprendimento induttivo**
Un algoritmo di apprendimento induttivo parte da esempi particolari di training per ricavare un'ipotesi generale, utilizzabile anche su istanze mai osservate. Il passaggio è quindi:$$\text{esempi particolari} \longrightarrow \text{ipotesi generale}$$L'induzione procede dal particolare al generale, cioè $bottom-up$. A differenza della deduzione, le sue conclusioni non sono logicamente certe: nuove osservazioni possono portare a modificarle.

Nel caso dell'apprendimento di concetti:
- Si dispone di un insieme di esempi positivi e negativi
- Si cerca un'ipotesi $h$ che approssimi il concetto target $c$
- La ricerca avviene in uno spazio delle ipotesi $H$, definito dalla rappresentazione che l'algoritmo può utilizzare.
- L'ipotesi appresa viene poi utilizzata per classificare nuove istanze

Per esempio, nel problema $EnjoySport$, si osservano giornate per le quali è noto se ad Aldo è piaciuto fare sport e si cerca una definizione generale delle giornate che gli piacciono.

**L’assunzione dell'apprendimento induttivo è**
L'assunzione secondo cui un'ipotesi che approssima correttamente la funzione target su un'insieme sufficientemente grande di esempi approssimerà bene la funzione target anche sugli esempi non osservati. E' un'assunzione alla base della generalizzazione, non una garanzia derivante dai soli dati di training.

**Che cos'è il bias induttivo**
Il bias induttivo è l'insieme di **assunzioni** che un algoritmo utilizza per effettuare previsioni oltre i dati sui quali è stato addestrato. 

Serve perché gli stessi esempi possono essere compatibili con più ipotesi, che però producono previsioni diverse su nuovi dati. Esempio di due punti nel piano: possono essere descritti da una retta, ma anche da infinite curve. I soli punti osservati non stabiliscono quale andamento adottare al di fuori di essi.

Il bias orienta quindi l'apprendimento, stabilendo quali ipotesi considerare o quali preferire. Non è necessariamente un difetto: rende possibile il "salto induttivo" dai dati osservati ai casi non osservati. Se però le assunzioni sono inadeguate al problema, possono compromettere la generalizzazione.

**Formalizzazione**
- $L$: l'algoritmo di apprendimento
- $D_c$: gli esempi di training relativi al concetto target $c$
- $x_i$: una nuova istanza
- $L(x_i,D_c)$: la classificazione prodotta dall'algoritmo
- $B$: le assunzioni che costituiscono il bias induttivo

Il bias induttivo di un algoritmo di apprendimento $L$ è un **qualsiasi insieme minimo di asserzioni** B tale che, per ogni concetto target $c$, per il corrispondente insieme di esempi di addestramento $D_c$ e per tutte le nuove istanze $x_i$, valga:
$$(B \wedge D_c \wedge x_i) \vdash L(x_i, D_c)$$
Dove il simbolo $\vdash$ significa "è deducibile logicamente". Il senso è che i soli dati e la descrizione della nuova istanza non bastano, in generale, a giustificare la previsione: aggiungendo le assunzioni $B$, la conclusione dell'algoritmo può essere giustificata deduttivamente. Ciò non rende automaticamente vere le assunzioni sul fenomeno reale.

**Alcuni esempi di bias induttivo**
**Bias di restrizione (restriction bias):** Limita l’insieme delle ipotesi che l’algoritmo può considerare.
**Bias di preferenza (preference bias):** Favorisce alcune ipotesi rispetto ad altre.

**Vantaggi del bias induttivo:**
1) Apprendere da dataset limitati: permette la generalizzazione
2) Guidare l'apprendimento: tra innumerevoli ipotesi che possono adattarsi a un dataset permette di scegliere quella più plausibile
3) Prevenzione dell'overfitting: senza assunzioni il modello potrebbe adattarsi troppo ai dati di training; il bias gli permette di preferire modelli più semplici