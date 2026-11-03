
_L'ottimalità è garantita dalla **condizione di ammissibilità** per ogni nodo: la stima euristica deve essere ottimista (non sovrastimare il costo reale), cioè $h^* (n) <= h(n)$.
### Algoritmi

#### Forward Checking (FC)
Parola chiave da ricordare: "Solo verso il futuro immediato"Come descriverlo:Ogni volta che una variabile $X$ viene istanziata a un valore, l'algoritmo controlla esclusivamente i vincoli diretti tra $X$ e ciascuna variabile futura non istanziata $Y$ collegata ad essa. Rimuove dal dominio di $Y$ tutti i valori incompatibili con l'assegnamento di $X$.
Cosa NON fa: Non controlla i vincoli tra le variabili future non ancora assegnate ($Y_i$ e $Y_j$).
Costo: Minimo costo computazionale per nodo, ma individua solo fallimenti a raggio 1.

#### Partial Look Ahead (PLA)
Parola chiave da ricordare: "Direzionale in avanti (una sola passata)"Come descriverlo:Applica prima il Forward Checking rispetto alla variabile istanziata. Successivamente, impone una forma parziale di consistenza d'arco (nota come Directional Arc Consistency - DAC) tra le variabili future, valutandole solo in avanti lungo un ordine prefissato (es. alfabetico o di indicizzazione $Y_i \to Y_j$ con $i < j$).
Cosa NON fa: Effettua un solo passaggio "usa e getta". Se la riduzione di un dominio futuro $Y_j$ rende incompatibile un valore in una variabile precedente $Y_i$, PLA non torna indietro a ri-propagare.
Costo: Intermedio: filtra più di FC mantenendo un costo limitato grazie all'assenza di cicli di riverifica.

#### Full Look Ahead (FLA) / MAC (Maintaining Arc Consistency)
Parola chiave da ricordare: "Bidirezionale a catena fino al punto fisso"
Come descriverlo:Applica prima il Forward Checking e poi impone la piena Arc Consistency (AC) su tutto il sottografo delle variabili future ancora non assegnate. I controlli avvengono in entrambe le direzioni ($Y_i \to Y_j$ e $Y_j \to Y_i$) e vengono propagati a catena (in loop): ogni volta che un valore viene eliminato da un dominio, tutti gli archi incidenti vengono riesaminati finché nessun dominio può più essere ridotto (stato di punto fisso o svuotamento di un dominio).
Costo: È il più costoso a ogni passo di propagazione, ma è il più potente nel ridurre lo spazio di ricerca e rilevare vicoli ciechi prima del backtracking.
#### Arc Consistenza
Un arco $X \to Y$ è consistente se per ogni valore in $D_X$ esiste almeno un valore in $D_Y$ che soddisfa il vincolo (altrimenti quel valore viene rimosso da $D_X$).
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
