Fuzzy C-means è un algoritmo di clustering appartenente alla categoria di *overlapping clustering*, in cui *più punti possono appartenere a più cluster* sulla base di un *grado di appartenenza* (degree of membership) associato a ciascun punto.
Il grado di appartenenza *varia da 0 a 1* e la somma dei gradi di appartenenza di tutti i punti uguali deve essere pari a 1.
Il funzionamento è il seguente:
1. dopo aver determinato il valore di $k$ si *inizializzano i primi cluster*, e si assegnano i gradi di appartenenza.
2. Si calcola la *vicinanza di ciascun punto al centro* e si *ricalcolano i cluster* aggiornando anche i gradi di appartenenza.
3. il processo termina al raggiungimento della *convergenza* o fino al raggiungimento del numero massimo di iterazioni.