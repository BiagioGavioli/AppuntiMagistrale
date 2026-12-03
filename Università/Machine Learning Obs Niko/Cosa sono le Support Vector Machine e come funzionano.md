Le SVM sono un tipo di algoritmo di machine learning *supervisionato* utilizzabili per *classificazione* e *regressione*, che fanno parte dei *modelli geometrici*.
Lo scopo delle SVM è di trovare un *separatore* (decision boundry) che *meglio separi le classi* nel grafico. 
Quando si ha a che fare con uno spazio bidimensionale il separatore è una retta, nel caso di spazi a dimensioni maggiori si parla di iperpiano.
*Maggiore è la distanza* tra il separatore e i punti dati più vicini (chiamati vettori di supporto), *migliore sarà la separazione*, questa distanza si chiama *margine*.
Si può distinguere tra *Hard Margin*, quando non si ammettono errori nella ricerca del separatore, e *Soft Margin*, quando vogliamo ammettere una certa tolleranza agli errori.
La tolleranza può essere controllata da un *iperparametro di regolarizzazione* $C$ il cui valore determina la quantità di errori ammessi, maggiore è il valore e minore sarà la tolleranza.
Le SVM fanno uso di *kernel function* per trovare separatori lineari anche quando la relazione tra i dati non è lineare.
Le kernel function trasformano, *scalano i dati* dallo spazio di dimensioni di partenza in uno *spazio di dimensioni maggiori*, senza tuttavia mappare realmente i dati nel nuovo spazio ma calcolandone solo i prodotti scalari guadagnando in efficienza.
Esistono vari tipi di di kernel function a seconda delle relazioni nei dati e dal risultato che si vuole ottenere, es. funzioni polinomiali, sigmoidi o radiali. 
In generale SVM sono algoritmi *potenti* ed *efficaci*, tuttavia possono soffrire di *problematiche come curse of dimensionality* e dipendono molto dalla *qualità dei dati*.