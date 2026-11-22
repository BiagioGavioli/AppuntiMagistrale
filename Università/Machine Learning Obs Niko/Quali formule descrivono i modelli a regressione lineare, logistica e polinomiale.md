##### **Regressione lineare** 
Un regressore è una funzione f: 𝒳 → ℝ, cioè con target a valori reali. Nel caso semplice (una sola variabile indipendente) il modello è $$\hat{y} = g(x) = w_0 + w_1x.$$
![[{ECC3FD92-B7F5-4891-A79B-E105350E6908}.png|427]]
Qui w₁ è la pendenza e w₀ l'intercetta. Nel caso multiplo il modello è $$ŷ = g(x) = w₀ + w₁x₁ + w₂x₂ + … + wₖxₖ.$$Ogni wᵢ è il coefficiente di regressione della variabile i-esima. Un esempio delle slide è $$heartdisease = 15 − 0.2·biking + 0.178·smoking.$$![[{91252FE1-DDDE-42FB-8D76-B76ADA6B9DC0}.png|425]]
##### **Regressione polinomiale (grado k)**
Il modello è $$ŷ = wᵀx = w₀ + w₁x + w₂x² + … + wₖxᵏ.$$È un modello non lineare in $x$ ma lineare nei parametri, quindi è un caso speciale di regressione lineare multipla. Permette di catturare le **curve** dei trend tra i dati, aumentando la flessibilità. Ogni potenza $x^j$ è trattata come una nuova feature derivata da $x$. 
Il caso con $k = 2$ è: $$ŷ = w₀ + w₁x + w₂x².$$
![[{D1070538-7E74-4BB9-A034-9806C6702F3B}.png|439]]

Un polinomio di grado $k$ ha $k+1$ parametri. Per evitare overfitting conviene scegliere un grado il più basso possibile.

##### **Regressione logistica** 
Il modello è $$ŷ = σ(wᵀx).$$Si calcola prima $$z = wᵀx + w₀,$$che è un valore continuo. Poi si applica la funzione logistica (sigmoide) $$σ(z) = \frac{1}{(1 + e^{-z})},$$sempre compresa tra 0 e 1. Il risultato si interpreta come probabilità: $$P(y=1|x) = σ(z) \quad \text{ e } \quad P(y=0|x) = 1 − σ(z).$$La classe si ottiene con una soglia, di solito 0.5: $σ ≥ 0.5 \text{ dà la classe 1, altrimenti la classe 0}.$ Nell'esempio sul voto, $z = 4 − 0.08·Salary$ 

A differenza della regressione lineare, che predice valori continui, la regressione logistica predice la probabilità che un input appartenga ad una classe specifica.

##### **Apprendimento dei pesi**

- **Lineare e polinomiale:** si usano i minimi quadrati. Si minimizza $$S = \sum{\varepsilon_i^2},$$con residui $$\varepsilon_i = y_i − \hat{y}_i.$$
- **Logistica:** si usa la massima verosimiglianza condizionata. La verosimiglianza è $$L(w) = \prod_{i=1}^n p_i^{y_i} (1−p_i)^{(1−y_i)}.$$ La log-verosimiglianza è $$CLL(w) = \sum[y_iz_i − ln(1+e^{z_i})].$$
  Il problema dell'apprendimento dei parametri diventa: $$\hat{w}=\text{arg max}_w \text{ CLL}(w).$$
- **Ottimizzazione della logistica:** non esiste una soluzione in forma chiusa, ma CLL è concava. Si usa quindi la salita del gradiente, o la discesa del gradiente sulla log-verosimiglianza negativa.