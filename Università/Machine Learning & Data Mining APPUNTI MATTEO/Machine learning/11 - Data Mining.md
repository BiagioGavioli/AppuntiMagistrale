---
indice: "[[Index - Machine Learning]]"
lezione precedente: "[[10 - Clustering]]"
tags:
  - "#1°Anno"
  - "#1°Semestre"
  - "#LM"
  - "#ML"
link:
  - https://classroom.google.com/u/1/
Date: 09-12-2024
Time: 18:06
info: gli appunti fanno riferimento al corso di ML dell'anno 2024/25
---
>IL Data Mining è progettato per estrarre regole da grandi quantità di dati, è un passaggio del processo di Knowledge Discovery in Databases KDD.

# Knowledge Discovery in Databases (KDD)
>**KDD.** è il processo di identificare pattern in dati che siano validi, nuovi, utili e comprensibili.

- **Dati**: un insieme di record F in un database.
- **Pattern**: un'espressione E in un linguaggio L che descrive fatti in un sottoinsieme FE di F. E è chiamato pattern se è più semplice dell'enumerazione dei fatti di FE.

#### Processo KDD

Alcune proprietà dei pattern di KDD sono:
- **validità:** trovare pattern che siano applicabili a nuovi dati
- **nuovi:** trovare pattern che non siano precedentemente conosciuti
- **utilità:** devono poter servire ad azioni utili
- **comprensibilità:** i pattern devono facilitare la comprensione dei dati

Il processo di applicazione di KDD si divide in varie fasi:
1. Comprensione del dominio dei dati
2. Consolidamento dei dati
3. Selezione e preprocessing dei dati
4. Scelta del task di data mining: 
	1. *es. clustering, ecc.*
5. Scelta dell'algoritmo di data mining
6. **Data mining: applicazione dell'algoritmo**
7. Interpretazione e valutazione dei pattern, (effettuare nuove iterazioni sugli step 1...6 se necessario)
8. Consolidamento della conoscenza trovata: 
	1. *es. integrare la conoscenza in nuovi sistemi*

## Data Mining
>**Data Mining è uno step del processo di KDD** che consiste nell'applicare **algoritmi che estraggano pattern** dai dati. 

***Ricerca di Regole Associative:*** trovare regole che descrivano relazioni nei dati 

### Regole Associative
Caratteristiche:
- descrivono correlazioni tra eventi e possono essere viste come regole probabilistiche
- due eventi sono correlati quando compaiono spesso assieme
- **una regola associativa è una implicazione dalla forma** $X \implies Y$ **dove** $X$ **e** $Y$ **sono gruppi di eventi disgiunti** ($X \cap Y = \emptyset$)
- *es. database di transazioni di vendita in un supermercato,* le regole associative descrivono quali oggetti sono spesso acquistati assieme $$Panettone \implies vino$$
#### Metriche per Regole Associative
>**Support.** *misura la frequenza di un insieme di elementi* (o itemset) *nel dataset.* 
>È utile per identificare quanto una regola sia rilevante nel contesto generale dei dati.

Formula: $$Support = \frac{freq(A,B)}{N}$$ dove:
- $freq(A,B)$ indica il numero di transazioni contenenti sia $A$ che $B$
- $N$ indica il numero totale di transazioni

>**Confidence.** misura quanto sia probabile che l'insieme $B$ venga acquistato dato che l'insieme $A$ è già stato acquistato. 
>*È una misura della forza della relazione tra* $A$ *e* $B$*.*

Formula: $$Confidence = \frac{freq(A,B)}{freq(A)}$$ dove:
- $freq(A,B)$ indica il numero totale di transazioni contenenti sia $A$ che $B$
- $freq(A)$ indica il numero di transazioni contenenti $A$

###### Problema: minimi accettabili
>Per determinare se una regola associativa viene considerata valida o meno abbiamo bisogno di determinare dei **valori soglia di supporto e confidenza al di sotto della quale tutte le regole trovate vengono scartate.**

I *minimi vengono determinati arbitrariamente* in base ad una serie di fattori:
- numero di regole da ottenere
- dimensione del dataset
- potenza di calcolo disponibile

### APRIORI algorithm
>L'**algoritmo Apriori** è uno degli algoritmi più famosi utilizzati per trovare regole associative e pattern frequenti nei dataset transazionali. 

>[!idea] MAIN CONCEPT
> un sottoinsieme di itemset frequenti deve anch'esso essere un itemset frequente

- **Itemset Frequente:** è un itemset il cui valore di support è maggiore del valore di soglia

##### Funzionamento:
L'algoritmo Apriori opera in tre fasi principali:

1. **Generazione degli itemset frequenti**
	Trova gli insiemi di elementi che soddisfano una soglia minima di **supporto** ($min\_support$).
	1. **Crea il primo insieme di itemset candidati (C1):**
	    - Lista di singoli elementi presenti nel dataset.
	    - Calcola il supporto di ciascun elemento e rimuove quelli con supporto inferiore a $min\_support$.
	1. **Iterazione per generare itemset più grandi:**
	    - Usa i *k-itemset frequenti* ($L_k$​) per generare i candidati ($k+1$)-itemset ($C_{k+1}$).
	    - Filtra i candidati eliminando quelli i cui sottoinsiemi non sono tutti frequenti
	    - Calcola il supporto di ciascun candidato e rimuove quelli con supporto inferiore a $min\_support$.
    
    Questo processo continua finché non ci sono più candidati da generare.
2. **Generazione delle regole associative**
	Una volta trovati gli itemset frequenti, vengono generate regole del tipo $A \rightarrow B$ per ogni itemset $I$ con almeno due elementi ($I = A \cup B$).
	- Calcola la **confidenza** per ogni regola candidata.
	- Mantieni solo le regole che soddisfano una soglia minima di confidenza ($min\_confidence$).
 
 3. **Output**
	- Itemset frequenti con i rispettivi supporti.
	- Regole associative con supporto e confidenza.

![[es_apriori.png]]
*l'immagine mostra parte del funzionamento dell'algoritmo APRIORI, in particolare lo step 1 iindicato sopra*

