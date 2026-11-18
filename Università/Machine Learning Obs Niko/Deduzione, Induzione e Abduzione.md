**Deduzione:** ragionamento da presupposti generali e da un caso noto per derivare conclusioni *logicamente valide*
$$Regola + Caso \Rightarrow Conclusione$$ 
- A implica B ($A \rightarrow B$), dove A è l'*osservazione* e B è l'*implicazione*
- Top-down, monotona: aggiungere nuove premesse non può invalidare conclusioni già dedotte

**Induzione:** ragionamento basato su osservazioni ripetute e particolari di cause ed effetti (casi) per derivare *generalizzazioni più ampie*
$$ Casi \Rightarrow Regola\text{ }Generale$$
- Casi osservati: $(A_1 \rightarrow B, A_2 \rightarrow B, A_3 \rightarrow B)$ $\Rightarrow$ Generalizzazione: $(A \rightarrow B)$ 
- Bottom-up, non monotono: l'aggiunta di nuove informazioni può revocare conclusioni già tratte (la conclusione induttiva è **probabile/plausibile**)

**Abduzione:** coinvolge la ricerca di ipotesi esplicative $A$ che, unite a una teoria di background $T$, producono i dati osservati $B$:  
$$T \cup A \models B,$$mantenendo la consistenza ($T \cup A$ è consistente). L'abduzione cerca la *migliore* spiegazione per i dati.
$$Regola + Caso \Rightarrow Spiegazione/Causa\text{ }plausibile\text{ }(A)$$
- $C \rightarrow D$. Osservazione: $D \Rightarrow C$
	(C implica D; accade D, quindi **potrebbe** essere accaduto C *spiegazione plausibile*) 
- Non monotona: nuove prove possono invalidare una spiegazione precedentemente accettata