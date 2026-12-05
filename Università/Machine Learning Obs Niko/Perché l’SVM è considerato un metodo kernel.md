L'SVM è considerato un metodo **kernel** perché nel suo problema di ottimizzazione e nella sua funzione di decisione i dati compaiono solo attraverso prodotti scalari. Questi prodotti si possono sostituire con una funzione kernel, che calcola il prodotto scalare in uno spazio di feature a dimensione più alta senza costruirlo esplicitamente. In questo modo l'SVM ottiene confini non lineari.

#### **Perché i prodotti scalari sono centrali**
L'SVM lineare usa l'ipotesi $h(\textbf{x})=\textbf{w}^T\textbf{x}+b$ e cerca l'iperpiano a margine massimo. Nella forma duale si risolve il problema:
$$
\max_{\boldsymbol{\alpha}} \sum_{i} \alpha_i - \frac{1}{2} \sum_{i,j} \alpha_i \alpha_j y_i y_j \mathbf{x}_i^T \mathbf{x}_j
$$
con vincoli $\sum_{i} \alpha_i y_i = 0 \quad \text{e} \quad 0 \leq \alpha_i \leq C$.

La classificazione di un nuovo punto avviene con:
$$
f(\mathbf{x}) = \sum_{i} \alpha_i y_i \mathbf{x}_i^T \mathbf{x} + b.
$$
Gli esempi con $\alpha_i \neq 0$ sono i support vector. Il problema è definito interamente dai prodotti scalari tra coppie di istanze di training. Questo è il punto che rende possibile la generalizzazione ai kernel.

#### **Il caso non lineare**
Se i dati non sono separabili da un iperpiano, si può mappare lo spazio di input in uno spazio di feature di dimensione maggiore:
$$
\Phi : \mathbf{x} \rightarrow \varphi(\mathbf{x}).
$$
Nel nuovo spazio il training set può diventare linearmente separabile. Il classificatore è un iperpiano nello spazio trasformato, ma risulta non lineare nello spazio originale.

Calcolare esplicitamente $\varphi(\mathbf{x})$ può però essere molto costoso, perché lo spazio di feature ha dimensione elevata e può essere infinito. Il **kernel trick** evita questo passaggio. Poiché i dati compaiono solo nei prodotti scalari, basta una funzione:
$$
K(\mathbf{x}_i, \mathbf{x}_j) = \varphi(\mathbf{x}_i)^T \varphi(\mathbf{x}_j).
$$
Una funzione kernel equivale quindi a un prodotto scalare in qualche spazio di feature e permette di lavorare lì senza calcolare le coordinate.

Nel caso non lineare le equazioni diventano:
$$
\begin{aligned}
\max_{\boldsymbol{\alpha}} \sum_{i} \alpha_i - \frac{1}{2} \sum_{i,j} \alpha_i \alpha_j y_i y_j K(\mathbf{x}_i, \mathbf{x}_j) \\[10pt]
f(\mathbf{x}) = \sum_{i} \alpha_i y_i K(\mathbf{x}_i, \mathbf{x}) + b.
\end{aligned}
$$
Gli algoritmi che trovano gli $\alpha_i$ restano gli stessi.

##### **Esempio**
Per vettori bidimensionali, il quadrato del prodotto scalare nello spazio originale coincide con il prodotto scalare in uno spazio di feature quadratico. Basta aggiungere una terza feature $\sqrt{2}xy$. Si ottiene così il prodotto scalare nel nuovo spazio senza costruire i vettori trasformati.

#### **Quali funzioni sono kernel**
Controllare direttamente che $K(\mathbf{x}_i, \mathbf{x}_j) = \varphi(\mathbf{x}_i)^T \varphi(\mathbf{x}_j)$ può essere macchinoso. Per questo può tornare utile il teorema di Mercer: ogni funzione simmetrica semidefinita positiva è un kernel. La matrice di Gram, o matrice kernel, ha elementi $G_{ij}=K(\mathbf{x}_i, \mathbf{x}_j)$ ed è simmetrica e semidefinita positiva.

I kernel presentati sono:
- Lineare: $K(\mathbf{x}_i, \mathbf{x}_j) = \mathbf{x}_i \cdot \mathbf{x}_j$.
- Polinomiale: $K(\mathbf{x}_i, \mathbf{x}_j) = (\mathbf{x}_i \cdot \mathbf{x}_j)^p$, oppure $(\mathbf{x}_i \cdot \mathbf{x}_j + 1)^p$. Un grado più alto dà un confine più flessibile.
- Gaussiano o RBF, basato sulla distanza euclidea al quadrato. Valori grandi del parametro $\gamma$ rendono il confine molto flessibile e possono portare a overfitting.
- Sigmoide: $K(\mathbf{x}_i, \mathbf{x}_j) = \tanh(k \mathbf{x}_i \cdot \mathbf{x}_j + q).$ Non soddisfa la condizione di Mercer per tutti i valori dei parametri.

La scelta del kernel e dei parametri non ha una regola fissa: è una fase da fare per tentativi, anche con un validation set. Un kernel non lineare, se mal regolato, può causare overfitting.