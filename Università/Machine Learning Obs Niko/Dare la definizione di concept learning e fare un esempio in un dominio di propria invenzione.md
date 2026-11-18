L'obiettivo del **Concept Learning** è acquisire automaticamente la definizione generale di una classe (concetto $c$), dato un campione di esempi positivi e negativi di training (**apprendimento induttivo**). Ossia, **inferire** una funzione booleana da esempi di training del suo input e del suo output. 
#### 1. I dati: gli esempi di training
Nel problema *EnjoySport* le slide descrivono le giornate con attributi (Sky, AirTemp, Humidity, Wind, Water, Forecast) e una colonna finale con il valore del concetto (Enjoy Sport: Yes/No).

In questo caso gli esempi di training sono **giornate** per le quali si sa se Luca ha fatto sport o no. Ogni serata è descritta da attributi, e l'ultima colonna è il valore del concetto.
#### 2. La funzione target
Il concetto da apprendere è "giornate in cui Luca pratica sport". Nelle slide è il concetto target $c$, una funzione booleana definita sull'insieme delle istanze:
$$
c : \mathcal{X} \rightarrow \{0, 1\}, \quad c(x) = \begin{cases} 
1 & \text{Luca fa sport quella giornata } x \\ 
0 & \text{altrimenti.} 
\end{cases}
$$
Qui $\mathcal{X}$ è l'insieme di tutte le possibili giornate, ciascuna descritta dai suoi attributi. E' una funzione booleana perché il concetto vale 1 per i membri e 0 per i non membri. 
#### 3. Descrizione formale del problema
Gli elementi formali sono:
- $L$ : un algoritmo di apprendimento di concetti
- $\mathcal{X}$ : insieme delle istanze, qui le giornate possibili
- $c$ : concetto target, la funzione appena definita
- $D = \{\langle x, c(x) \rangle\}$ : insieme degli esempi di training, cioè le serate osservate con la loro etichetta
- $H$ : spazio delle ipotesi, l'insieme delle funzioni $h:\mathcal{X} \rightarrow \{0,1\}$ che il programma di apprendimento sa rappresentare. Lo spazio delle ipotesi è implicitamente definito dalla rappresentazione delle ipotesi che può fare il programma.

Il **compito di apprendimento** è trovare, tra le ipotesi di $H$, un'ipotesi $h$ che approssimi $c$. Idealmente si vorrebbe $h(x) = c(x)$ per ogni $x \in \mathcal{X}$, cioè un'ipotesi identica a $c$ su tutto $\mathcal{X}$. Si dispone però soltanto di $D$, non di $c$ su tutte le serate.
#### 4. Perché funziona: assunzione induttiva e bias
Il passaggio dai dati osservati alle giornate nuove si basa sull'*assunzione di apprendimento induttivo*. Un'ipotesi che approssima bene $c$ su un insieme sufficientemente grande di esempi la approssimerà bene anche su quelli non osservati.

Poiché i soli esempi non bastano a determinare $h$, serve un bias induttivo, cioè delle assunzioni sulla forma delle ipotesi in $H$. Con $L$ algoritmo di apprendimento, la classificazione di una nuova serata $x_i$ è $L(x_i, D_c)$.
