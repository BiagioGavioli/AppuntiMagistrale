**Apprendimento supervisionato**
Nell'apprendimento supervisionato si impara da esempi per i quali sono noti sia l'input sia l'output corretto. Ogni esempio è quindi una coppia:
$$(\textbf{x}_i,y_i)$$
dove $\textbf{x}_i$ è il vettore delle features e $y_i$ è il target corrispondente.
- Input per l'apprendimento: esempi con caratteristiche e target noto.
- Output: un modello che, ricevute le caratteristiche di una nuova istanza, produce una previsione $\hat{y}$.
- Scopo: prevedere il valore del target di istanze non ancora osservate.

Due casistiche principali sono:
- Classificazione: il target è una categoria, per esempio "spam" oppure "non spam".
- Regressione: il target è un valore numerico reale.

**Apprendimento non supervisionato**
Nell'apprendimento non supervisionato sono disponibili soltanto gli input:
$$\textbf{x}_1,\textbf{x}_2,...,\textbf{x}_n$$
senza i corrispondenti output corretti.
- Input per l'apprendimento: istanze descritte dalle loro features, prive i target noto.
- Output: una struttura o una rappresentazione ricavata dai dati, che dipende dal task.
- Scopo: estrarre informazioni semantiche e individuare regolarità nella struttura dei dati.

Alcuni esempi:
- Clustering: individuare gruppi di elementi simili, come articoli raggruppati per argomento
- Stima di densità: descrivere la distribuzione delle istanze nel loro dominio.
- Riduzione della dimensionalità: rappresentare gli oggetti con un insieme più piccolo di features.
- Rilevamento di anomalie: individuare istanze anomale, per esempio nei log di una rete informatica.

**Apprendimento semi-supervisionato**
Nell'apprendimento semi-supervisionato si utilizzano insieme una piccola quantità di dati etichettati e una grande quantità di dati non etichettati. Gli esempi disponibili sono quindi di due tipi:
$$(\textbf{x}_i,y_i) \hspace{1 cm} \text{e} \hspace{1 cm} \textbf{x}_j \hspace{0.25cm}\text{senza target noto}$$
Se l'obiettivo risulta essere la classificazione:
- Input per l'apprendimento: pochi esempi con output corretto e molti esempi senza output noto
- Output: un modello capace di assegnare una classe a nuove istanze
- Scopo: sfruttare anche i dati non etichettati per apprendere, limitando la necessità di etichettare manualmente molti esempi, operazione che può essere costosa.

**Apprendimento per rinforzo**
Nell'apprendimento per rinforzo un agente interagisce con un ambiente, compie azioni e riceve ricompense o penalità che indicano quanto siano desiderabili i risultati ottenuti. Non gli viene necessariamente fornita l'azione corretta da eseguire in ogni situazione.

- Input per l'apprendimento: informazioni sull'ambiente e sull'esperienza dell'agente, comprendenti le azioni compiute e le ricompense o penalità ricevute.
- Output: una strategia di comportamento, detta *policy*, che guida la scelta delle azioni.
- Scopo: imparare a scegliere sequenze di azioni che massimizzino la ricompensa cumulativa nel tempo

Il feedback può essere indiretto e ritardato: per questo non basta cercare l'azione con il vantaggio immediato, ma occorre considerare gli effetti della sequenza di azioni.

*Esempio:* un robot mobile deve imparare a raggiungere il caricabatterie quando la batteria è scarica. Dispone di sensori e può eseguire azioni come "avanza" e "gira". Nell'esempio riceve una ricompensa positiva quando si collega al caricabatterie e zero negli altri due casi: deve apprendere una policy che gli permetta di raggiungere l'obiettivo.

| Paradigma           | Input disponibili durante l’apprendimento                       | Risultato appreso e output in uso                                   | Scopo                                                                                                                       |
| ------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Supervisionato      | Esempi con input e target corretto.                             | Modello che prevede una classe o un valore numerico.                | Prevedere il target di nuove istanze. 1 - Introduction to Machine Learning.pdf                                              |
| Non supervisionato  | Input senza target corretto noto.                               | Gruppi, distribuzioni, rappresentazioni o altre strutture nei dati. | Scoprire regolarità e sintetizzare i dati. 1 - Introduction to Machine Learning.pdf                                         |
| Semi-supervisionato | Pochi esempi etichettati e molti non etichettati.               | Nelle slide, un modello di classificazione.                         | Apprendere sfruttando entrambi i tipi di dati e riducendo l’etichettatura manuale. 1 - Introduction to Machine Learning.pdf |
| Per rinforzo        | Esperienza di interazione con l’ambiente e ricompense/penalità. | Una policy utilizzata per scegliere le azioni.                      | Massimizzare la ricompensa cumulativa. 1 - Introduction to Machine Learning.pdf                                             |