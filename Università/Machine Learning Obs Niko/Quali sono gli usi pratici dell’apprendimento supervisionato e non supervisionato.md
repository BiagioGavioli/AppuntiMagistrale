
L'apprendimento supervisionato si usa quando si dispone di esempi con input e target corretto ($\textbf{x}_i, y_i$), e si vuole prevedere il target di nuove istanze. Le slide indicano come casi tipici la classificazione, quando il target è una classe, e la regressione, quando il target è un valore numerico.

Alcuni esempi possono essere:
- Filtro antispam: classificare un'email come spam oppure non spam
- Medicina e nuovi farmaci: prevedere, a partire dalle caratteristiche di un paziente, se reagirà bene o male a un nuovo farmaco.
- Diagnosi dei guasti: individuare il problema di un sistema a partire dai dati disponibili
- Computer vision: analizzare o classificare immagini
- Approvazione del credito da parte di una banca: si impara un modello dai dati dei clienti per effettuare previsioni su nuovi clienti

**Uso pratico dell'apprendimento non supervisionato**
L'apprendimento non supervisionato si usa quando si dispone soltanto degli input, senza output corretti, e si vuole individuare una struttura o una regolarità nei dati.

Alcuni esempi possono essere:
- Clustering di articoli: raggruppare articoli in base agli argomenti
- Analisi di segnalazioni del traffico: individuare aree pericolose a partire da dati di traffico con posizione
- Rilevamento di anomalie: analizzare i log di una rete per generare allarmi di intrusione
- Riduzione della dimensionalità: rappresentare gli oggetti con un insieme più piccolo di features, mediante selezione o estrazione delle features

In questo caso non si prevede una classe o un valore target noto in fase di apprendimento: si cerca di descrivere la struttura presente nei dati.