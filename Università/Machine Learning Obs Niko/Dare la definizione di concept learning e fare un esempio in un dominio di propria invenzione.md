#### 1. I dati: gli esempi di training
Nel concept learning si dispone di un campione di esempi positivi e negativi, etichettati come appartenenti o no al concetto. Nel problema *EnjoySport* le slide descrivono le giornate con attributi (Sky, AirTemp, Humidity, Wind, Water, Forecast) e una colonna finale con il valore del concetto (Enjoy Sport: Yes/No).

In questo caso gli esempi di training sono **serate** per le quali si sa se Luca ha guardato la televisione o no. Ogni serata è descritta da attributi, e l'ultima colonna è il valore del concetto.

#### 2. La funzione target
Il concetto da apprendere è "serate in cui Luca guarda la televisione". Nelle slide è il concetto target $c$, una funzione booleana definita sull'insieme delle istanze:
$$
c : \mathcal{X} \rightarrow \{0, 1\}, \quad c(x) = \begin{cases} 
1 & \text{Luca guarda la TV nella serata } x \\ 
0 & \text{altrimenti.} 
\end{cases}
$$
Qui $\mathcal{X}$ è l'insieme di tutte le possibili serate, ciascuna descritta dai suoi attributi. E' una funzione booleana perché il concetto vale 1 per i membri e 0 per i non membri. Le slide definiscono il compito proprio come "inferire una funzione booleana da esempi di training del suo input e del suo output".

#### 3. Descrizione formale del problema
Gli elementi formali sono:
- $\mathcal{X}$ : insieme delle istanze, qui le serate possibili
- $c$ : concetto target, la funzione appena definita
- $D = \{\langle x, c(x) \rangle\}$ : insieme degli esempi di training, cioè le serate osservate con la loro etichetta
- $H$ : spazio delle ipotesi, l'insieme delle funzioni $h:\mathcal{X} \rightarrow \{0,1\}$ che il programma di apprendimento sa rappresentare. E' definito implicitamente dalla rappresentazione scelta dal progettista

Il **compito di apprendimento** è trovare, tra le ipotesi di $H$, un'ipotesi $h$ che approssimi $c$. Idealmente si vorrebbe $h(x) = c(x)$ per ogni $x \in \mathcal{X}$, cioè un'ipotesi identica a $c$ su tutto $\mathcal{X}$. Si dispone però soltanto di $D$, non di $c$ su tutte le serate.

#### 4. Perché funziona: assunzione induttiva e bias
Il passaggio dai dati osservati alle serate nuove si basa sull'*assunzione di apprendimento induttivo*. Un'ipotesi che approssima bene $c$ su un insieme sufficientemente grande di esempi la approssimerà bene anche su quelli non osservati.

Poiché i soli esempi non bastano a determinare $h$, serve un bias induttivo, cioè delle assunzioni sulla forma delle ipotesi in $H$. Con $L$ algoritmo di apprendimento, la classificazione di una nuova serata $x_i$ è $L(x_i, D_c)$.

#### Risposta sintetica 1
I dati sono serate descritte da attributi (per esempio giorno, meteo, orario, presenza di amici), ciascuna con l'etichetta che indica se Luca ha guardato la TV: sì per gli esempi positivi, no per i negativi. La funzione target è $c : \mathcal{X} \rightarrow \{0,1\}$, con $c(x) = 1$ se in quella serata Luca guarda la TV. Il problema è un **concept learning induttivo**: dati $D= \{\langle x, c(x) \rangle\}$ e uno spazio di ipotesi $H$, cercare $h \in H$ con $h(x) = c(x)$ sugli esempi di training, cioè completa e consistente, nell'assunzione che approssimi bene $c$ anche sulle serate non osservate.

#### Risposta sintetica 2
L'apprendimento di concetti è un sottocampo dell'apprendimento induttivo, il cui obiettivo è quello di trovare una *funzione target* appresa dai dati di input con la quale *associare un concetto a ciascun esempio*.
es. se un paziente con problemi respiratori è un fumatore e ha più di 80 anni allora ha il cancro.
Nell'esempio il concetto è rappresentato dal fatto che il paziente abbia o meno il cancro.
