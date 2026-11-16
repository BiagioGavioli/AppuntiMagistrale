#### **Che cosa sono le regole associative**
Una regola associativa descrive correlazioni tra eventi, cioè coppie attributo-valore, e può essere vista come una regola probabilistica. Due eventi sono correlati quando vengono osservati spesso insieme.

Ha la forma $X \Rightarrow Y$ dove $X$ e $Y$ sono insiemi disgiunti di eventi $(X \cap Y = \emptyset).$ Nel database di un supermercato descrive quali oggetti vengono comprati spesso insieme, per esempio $panettone \Rightarrow spumant$

I termini utilizzati sono i seguenti:
- Item: una lettera attributo = valore, come `Outlook=rainy`.
- Itemset: un insieme di item; un $k$-itemset ne contiene $k$
- Transazione $T$: un insieme di item, per esempio `{Outlook=rainy, Temp=cool, Humidity=normal, Windy=T, Play=N}`.
- Una transazione contiene un itemset $X$ se $X  \subseteq T$ 
Alcuni esempi di regole estratte dal dataset PlayTennis sono `Outlook=overcast ⇒ Play=Y` e `Windy=F ∧ Play=N ⇒ Outlook=sunny ∧ Humidity=high`.

#### **Support**
Il support di un itemset $X$ è la frazione di transazioni del database $D$ che lo contengono:
$$
\text{support}(X) = \frac{\text{\# transazioni contenenti } X}{\text{\# transazioni totali}}.
$$
E' quindi la frequenza relativa dell'itemset nel dataset.

Il Support di una regola $X \Rightarrow Y$ è il support dell'unione:
$$s(X \Rightarrow Y) = \text{support}(X \cup Y).$$
Esempio dalle slide: $s(\text{Outlook}=\text{overcast}\Rightarrow\text{Play}=Y)=4/14=0,286$.

Il valoee va da 0 a 1. Un valore alto indica che la regola riguarda una grossa parte del database; per questo il support è anche chiamato copertura.

#### **Confidence**
La confidence di $X \Rightarrow Y$ è la frazione di transazioni che contengono anche $Y$ tra quelle che contengono $X$:
$$c(X \Rightarrow Y) = \frac{s(X \cup Y)}{s(X)}$$
Stima la probabilità condizionata $P(Y|X)$. Esempio: $c(\text{Outlook}=\text{overcast} \Rightarrow \text{Play} = Y) = 4/4 = 1$

Va da 0 a 1. Un valore alto significa che, se l'antecedente X è presente, è molto probabile che ci sia anche il conseguente $Y$. Entrambe le misure possono essere espresse in percentuale.

Esempio: La regola $i_1 \land i_2 \Rightarrow i_3$ ha confidence 90% se, tra chi ha comprato $i_1$ e $i_2$, il 90% ha comprato anche $i_3$. Ha support 20% se il 20% di tutte le transazioni contiene $i_1, i_2$ e $i_3$. Il support dice quanto spesso la regola si applica, la confidence quanto è affidabile quando si applica.

#### **Come si scoprono le regole**
L'utente fissa un support minimo (*minisup*) e una confidence minima (*miniconf*). Si cercano tutte le regole che li superano, in due sottoproblemi:
1. Trovare tutti gli itemset frequenti, cioè con support almeno *minisup*. Lo risolve l'agoritmo APRIORI
2. Generare da ciascun itemset frequente le regole con confidence almeno *miniconf*.

Per il secondo passo, dato un itemset frequente A, si considerano i suoi sottoinsiemi non vuoti $X_i$ e si genera $X_i \Rightarrow (A-X_i)$ solo se la confidence è almeno *miniconf*. Con $A = \{1,3\}: \{1\} \Rightarrow \{3\}$ ha confidence $2/3 \approx 0,66$ e $\{3\} \Rightarrow \{1\}$ ha confidence $2/2 = 1$; con *minconf* $=0,5$ entrambe sono valide.

Il suppor ha una proprietà usata da APRIORI. Se $X_2 \subset X_1$, allora $\text{support}(X_1) \le \text{support}(X_2)$: se un itemset non è frequente, nessun suo sovrainsieme lo è. Il contrario non vale, perché un itemset può avere tutti i sottoinsiemi frequenti senza essere frequente.

#### Risposta sintetica
Support e Confidence sono due *metriche per la valutazione* di regole associative.
Il supporto misura l'*importanza di una regola sul totale delle transazioni*, è calcolata come segue $$support = \frac{freq(A,B)}{N}$$
La fiducia misura la *forza della relazione tra due elementi di una regola*, è calcolata come segue $$confidence = \frac{freq(A,B)}{freq(A)}$$
Entrambe queste misure vengono spesso confrontate con un *valore di soglia minimo* determinato in precedenza, al di sotto del quale *le regole che non superano la soglia vengono scartate*.
Il valore di soglia è determinato in base a quante regole vogliamo ottenere e all'importanza delle stesse.
