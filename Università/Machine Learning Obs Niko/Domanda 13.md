
| Tipo di apprendimento  | Scopo predittivo                                                                                                    | Scopo descrittivo                                                                                                                                                                             |
| :--------------------- | :------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Supervisionato**     | Classificazione e regressione: si utilizzano esempi con target noto per imparare a prevederlo su nuove istanze.     | Subgroup discovery: si utilizzano dati etichettati per individuare sottogruppi che si comportano in modo diverso rispetto al target, senza avere come obiettivo principale la sua previsione. |
| **Non supervisionato** | Predictive clustering: si individuano cluster con l’intenzione di utilizzarli per assegnare etichette a nuovi dati. | Clustering, scoperta di regole associative e decomposizione di matrici: si cerca una struttura nei dati senza disporre di target noti per gli esempi.                                         |
La matrice incrocia due criteri **distinti**:
- **Supervised / unsupervised:** 
  - Nell'apprendimento supervisionato sono disponibili esempi con input e output corretto: $(\textbf{x}_i,y_i)$. 
  - Nell'apprendimento non supervisionato sono disponibili soltanto gli input $\textbf{x}_i$, senza i corrispondenti output corretti.
  Questo asse riguarda quindi le informazioni fornite durante l'apprendimento.
- **Predictive / descriptive:**
  - Un task predittivo mira a prevedere una variabile target a partire dalle features.
  - Un task descrittivo mira a individuare e comprendere la struttura sottostante ai dati.
  Questo asse riguarda quindi ciò che vogliamo ottenere dal modello.

Le altre due combinazioni possibili sono:
- **Supervisionato e descrittivo: subgroup discovery**
  E' possibile utilizzare dati con target noto non per prevedere principalmente quel target, ma per identificare sottogruppi di dati che presentano un comportamento particolare rispetto ad esso. E' quindi supervisionato per i dati utilizzati, ma descrittivo per lo scopo.
- **Non supervisionato e predittivo: predictive clustering**
  Si raggruppano i dati senza etichette notte, ma con l'intenzione di utilizzare i cluster per assegnare etichette a nuove istanze. E' quindi non supervisionato nella fase di apprendimento, ma predittivo nell'utilizzo del modello.