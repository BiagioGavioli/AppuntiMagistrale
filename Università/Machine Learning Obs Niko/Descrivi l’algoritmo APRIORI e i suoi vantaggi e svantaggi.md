#### 1. Cos'è APRIORI
APRIORI è il primo algoritmo per scoprire regole associative. Serve a risolvere il primo dei due sottoproblemi della scoperta di regole: trovare tutti gli itemset con support almeno pari al minimo (*minisup*). Dagli itemset frequenti si generano poi le regole con confidence almeno pari a *miniconf*. 

Si basa sulla proprietà del support: se un itemset ha support sotto *minisup*, tutti i suoi sovrainsiemi lo avranno sotto la soglia  e si possono ignorare.

#### 2. Funzionamento
E' un algoritmo iterativo che parte dagli itemset più piccoli, quelli con un solo item. Scandisce il database per vedere quali sono frequenti, poi costruisce gli itemset frequenti di dimensione $k$ a partire da quelli di dimensione $k-1$. Ad ogni passo si tengono solo gli itemset frequenti.

$L_k$ è l'insieme dei $k$-itemset frequenti, $C_k$ l'insieme dei candidati. Le iterazioni sono:
1. Con $k=1$ ogni itemset è un candidato; si contano le occorrenze e si ottiene $L_1$ con quelli che raggiungono *minisup*
2. Con $k=2$ si generano candidati $C_2$ combinando a coppie gli item di $L_1$ (*join*)
3. I candidati si eliminano (*pruning*) o si mantengono in base a *minisup*
4. Ci si ferma quando $C_k$ è vuoto; gli itemset più frequenti sono quelli di $L_{k-1}$ 

###### Join e pruning
Nel passo di *join* gli item sono ordinati. Un $k$-itemset nasce unendo due ($k-1$)-itemset frequenti che hanno uguali i primi $k-2$ elementi. Se $L_2 = \{\{2,3\},\{2,4\},\{2,5\}\}$, i candidati sono $C_3 = \{\{2,3,4\},\{2,3,5\},\{2,4,5\}\}$ .

Nel passo di *pruning* si elimina da $C_k$ ogni candidato che ha almeno un sottoinsieme di $k-1$ elementi non frequente, cioè non presente in $L_{k-1}$. 

##### Dalle frequenze alle regole
Per ogni itemset frequente $A$ si considerano i sottoinsiemi non vuoti di $X_i$ e si genera $X_i \Rightarrow (A-X_i)$ se la confidence è almeno *minconf*. Con $A = \{1,3\}$, la regola $\{1\} \Rightarrow \{3\}$ ha confidence $2/3$ e $\{3\} \Rightarrow \{1\}$ ha confidence $1$: entrambe superano $0{,}5$.

#### 3. Vantaggi
- E' facile da capire
- I passi di join e pruning sono semplici da implementare, anche su itemset grandi in database grandi

#### 4. Svantaggi
- Richiede molto calcolo se gli itemset sono molto grandi
- Deve scandire l'intero database: la generazione degli itemset richiede un passaggio per ogni dimensione di itemset, con conteggio degli item e memorizzazione dei sopravvissuti in una tabella hash
- La generazione delle regole richiede più test, perché per ogni sottoinsieme dell'itemset si valuta l'effetto di metterlo a destra, lasciando il resto come antecedente
Altre osservazioni:
- Il costo dipende molto dal support minimo scelto: se è molto basso, il calcolo aumenta. La confidence influisce meno, perché non cambia il numero di passaggi sul dataset
- Se il dataset è troppo grande per la memoria e sta su disco, si possono ridurre i passaggi controllando insieme itemset di due dimensioni consecutive
- Per ottenere un certo numero di regole, per esempio 50, con la massima copertura a una confidence minima prefissata, si parte da un support alto e lo si riduce rieseguendo l'intero algoritmo ogni volta
