GMM è un algoritmo di *clustering probabilistico* in cui ciascun punto può appartenere a *più cluster con un valore di probabilità*.
in particolare GMM assume una *distribuzione Gaussiana* tra i dati, pertanto i raggruppamenti sono determinati in base ai parametri della distribuzione.
Il funzionamento si divide in due fasi principali expectation e massimization:
1. inizialmente dopo aver determinato il valore di $k$ i *parametri della distribuzione vengono inizializzati random*.
2. *E-step*: l'*appartenenza dei punti* ai singoli cluster viene determinata in base ai *valori dei parametri*.
3. *M-step*: in base all'assegnamento dei punti ai vari cluster si *ricalcolano i parametri* della distribuzione.
4. il procedimento si ripete fino al raggiungere della *convergenza* o fino al raggiungimento di un *numero massimo di iterazioni*.

GMM risulta essere un algoritmo *potente* e *versatile*, tuttavia può essere computazionalmente *costoso* e *complesso* e i risultati possono dipendere dai *valori iniziali dei parametri della distribuzione*.