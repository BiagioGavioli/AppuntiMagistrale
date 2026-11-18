## Building Blocks

### 1. Motivazioni: perché serve un nuovo disegno

#### 1.1 Ledger

- Un **ledger** è il luogo in cui è registrata ogni transazione di un sistema.
- Non serve solo a contare denaro: conferma **proprietà** (registri immobiliari), **identità** (anagrafe), **stato** (registro dei matrimoni), **autorità** (registri di brevetti o diritti di voto).
- **Partita doppia** (sistematizzata da Luca Pacioli nel 1494): ogni scrittura compare in almeno due conti, dare in uno e avere nell'altro, e **totale dare = totale avere**.
- Esempio: Alice paga 100 USD a Bob → 100 USD a debito di Alice e 100 USD a credito di Bob; la scrittura quadra.

#### 1.2 Terze parti fidate

I pagamenti elettronici passano oggi per istituzioni finanziarie che svolgono tre funzioni, ciascuna con un lato debole:

|Funzione|Implicazione|
|---|---|
|**Prevengono il double spending**|tutto dipende dall'intermediario|
|**Sono un single point of failure**|se si ferma lui, si ferma il sistema|
|**Mediano le dispute**|la mediazione ha un costo|

Conseguenza dichiarata: le **transazioni davvero irreversibili sono di fatto non disponibili**, perché è l'intermediario a rendere possibili storni e risoluzione delle controversie.

#### 1.3 Il problema del double spending

- Qualunque oggetto digitale si copia con un clic: il denaro digitale rischia di essere duplicato.
- Il quesito: **come può chi riceve denaro digitale essere certo che lo stesso denaro non sia stato inviato anche a qualcun altro?**

#### 1.4 L'ambizione di Nakamoto

- Nel 2008 Satoshi Nakamoto (la cui identità la pagina lascia aperta) propone un **sistema di contante elettronico peer-to-peer** che risolve il double spending con **prova crittografica anziché fiducia**.
- Due proprietà evidenziate: due parti consenzienti possono **transare direttamente**; **invertire le transazioni è computazionalmente impraticabile**.
- Bitcoin è la **prima criptovaluta a usare una blockchain**, ma le idee sottostanti **esistevano da decenni**.

> [!note] Lettura critica La sezione costruisce un argomento per sostituzione: stessi servizi (anti-double-spending, ordine delle transazioni), diversa fonte di garanzia. Il resto della lezione elenca gli ingredienti necessari.

### 2. Funzioni hash

**Definizione.** Una funzione hash accetta input di **lunghezza qualsiasi** e produce un output di **lunghezza fissa** (hash, digest, impronta), ed è **veloce da calcolare**. Ad esempio **SHA-256**, che produce sempre 256 bit.

#### 2.1 Proprietà di sicurezza

**Collision resistance**

- Nessuno riesce a trovare due input diversi `x ≠ y` con `H(x) = H(y)`.
- Le collisioni **esistono necessariamente** (gli input possibili sono molti più degli output a 256 bit), ma trovarle è impraticabile: la fonte osserva che servirebbero circa 2^130 tentativi per avere probabilità circa 100%, e che l'intera potenza di calcolo mai costruita non basterebbe in tempi realistici.
- Conseguenza pratica: se `H(x) = H(y)`, si può assumere `x = y`.

**Hiding (versione semplificata)**

- Dato solo `H(x)`, è impraticabile risalire a `x`.
- **Caveat decisivo**: vale solo se `x` è **difficile da indovinare**. Se `x` appartiene a un insieme piccolo (es. «sì»/«no»), l'avversario calcola l'hash di ogni candidato e lo confronta.

**Puzzle friendliness (versione semplificata)**

- Nessuna strategia batte il **tentativo di valori casuali** nello spazio delle soluzioni.
- Esempio: trovare un input il cui hash inizia con `000` richiede **prove ripetute**; nella sequenza mostrata dalla pagina la prima riuscita compare dopo molte migliaia di tentativi. È un singolo esempio, non una stima del costo atteso.

### 3. Hash pointer

Un **hash pointer** unisce **un puntatore ai dati** e **l'hash di quei dati**. Due operazioni:

- **Recupero**: si segue il puntatore, come per ogni puntatore.
- **Verifica**: si ricalcola l'hash dei dati recuperati e lo si confronta con quello memorizzato; una discrepanza segnala che i dati sono cambiati.

#### 3.1 Log a prova di manomissione (_tamper-evident log_)

**Struttura.** Lista collegata di blocchi; ogni blocco contiene dati e un hash pointer al blocco **precedente**. Va custodito, in un luogo che l'avversario non può alterare, **solo l'hash pointer all'ultimo blocco (la testa)**.

**Rilevamento della manomissione:**

1. **Si altera il dato di un blocco** → non corrisponde più all'hash nel puntatore del blocco successivo; per la collision resistance l'avversario non può ottenere lo stesso hash.
2. **Si aggiorna anche il puntatore del successivo** → ora quadra, ma il contenuto del successivo è cambiato, quindi cambia il _suo_ hash e si rompe il blocco dopo ancora.
3. **Si prosegue fino alla testa** → l'hash dell'ultimo blocco non coincide più con la testa custodita, che l'avversario non può modificare: la manomissione emerge.

**Perché basta la testa**: l'hash di ogni blocco dipende da **tutti** i blocchi precedenti, quindi ogni alterazione della storia si propaga fino alla testa. Resta una condizione: **bisogna fidarsi della propria copia della testa**, che è l'àncora di tutte le verifiche.

#### 3.2 Merkle tree

Albero binario costruito con hash pointer, dal nome di Ralph Merkle. Proprietà:

- **Tamper-evident**: ogni modifica ai dati è rilevabile dalla radice.
- **Verifica di appartenenza logaritmica**: proporzionale all'**altezza** dell'albero, non alla sua dimensione.
- **Verifica di non appartenenza**: possibile se i blocchi sono **ordinati**.

**Struttura.** Le foglie sono i blocchi di dati; ogni nodo interno contiene hash pointer ai due figli; **l'hash della radice impegna l'intero albero**, quindi basta ricordare la radice.

**Prova di appartenenza.** Il _prover_ invia il blocco e gli **hash fratelli** lungo il cammino fino alla radice; il _verifier_ calcola l'hash del blocco, lo combina in sequenza con ciascun fratello e confronta il risultato con la radice memorizzata.

**Dimensione della prova.** Con 8 blocchi servono **3 hash fratelli** (3 livelli); in generale circa **log₂(n)** hash per n blocchi. La prova cresce molto lentamente al crescere dei dati.

**Merkle tree ordinato e non appartenenza.** Per provare l'assenza di un valore, il prover mostra i cammini di appartenenza dei **due valori adiacenti** che lo precederebbero e seguirebbero. 

### 4. Firme digitali

**Obiettivi.**

- Solo il titolare della chiave può **produrre** la firma, ma **chiunque** può **verificarla**.
- Una firma valida **non può essere trasferita** da un documento a un altro.

**Fondamento.** Crittografia a **chiave pubblica (asimmetrica)**: ogni utente ha una **chiave segreta** (`sk`, privata) e una **chiave pubblica** (`pk`, condivisa). Si firma con `sk`, si verifica con `pk`.

#### I tre algoritmi

|Algoritmo|Ruolo|
|---|---|
|`generate_keys(key_size) → (sk, pk)`|genera la coppia di chiavi; `sk` resta privata|
|`sign(sk, message) → signature`|firma uno specifico messaggio|
|`verify(pk, signature, message) → is_valid`|verifica firma, chiave pubblica e messaggio|

- Poiché `verify` riceve il messaggio, la firma è **legata a quel messaggio**: cambiarlo fa fallire la verifica.
- Lettura utile: `verify(pk, signature, message)` significa «**`pk` dice `message`**». Per dire qualcosa come `pk` serve `sk`.
- **Creare un'identità** = generare una coppia di chiavi: `pk` è il nome/indirizzo pubblico, `sk` è ciò che consente di agire con quel nome.

#### 4.1 Chiavi pubbliche come identità

- L'identità è la chiave pubblica stessa o un suo hash.
- **Pseudonimia**: nessuno richiede di rivelare dati del mondo reale.
- **Pseudonimia ≠ anonimato.** Su un ledger pubblico ogni azione firmata è visibile e collegata alla stessa `pk`: se qualcuno associa `pk` alla persona reale, vede **tutto ciò che ha firmato**.
- **Controllo e perdita della chiave segreta:**
    - chi possiede `sk` controlla l'identità;
    - **perdere `sk` è definitivo**: nessuno potrà più parlare per quella `pk`;
    - **rubare `sk`** permette al ladro di agire **indistinguibilmente** dal legittimo titolare.

#### 4.2 Attacchi Sybil

- Nei sistemi peer-to-peer **nessuna autorità centrale** assegna identità: chiunque può crearne una con `generate_keys`, **gratis, subito, senza permesso**.
- Un **attacco Sybil** sfrutta questo fatto: un avversario crea molte identità per **apparire come molti partecipanti distinti**.
- Il sistema **non distingue una folla di partecipanti indipendenti da un solo attore con molte maschere**. È un problema che il consenso (§5) deve affrontare, perché deve funzionare anche con nodi malevoli.

### 5. Consenso

### Premessa: sistemi distribuiti

- Insieme di **processi (nodi) distinti, separati nello spazio, che comunicano scambiandosi messaggi**.
- Un sistema è distribuito quando il **ritardo dei messaggi non è trascurabile** rispetto al tempo fra eventi interni a un processo.
- Il **consenso** è il modo in cui i nodi si accordano su un **singolo valore**.

#### 5.1 Applicazione motivante

Database distribuito di un social network, all'arrivo di un nuovo commento:

|Esito|Accettabile?|Motivo|
|---|---|---|
|**Alcune copie lo registrano, altre no**|**No**|gli utenti lo vedono o no a seconda della copia letta|
|**Tutte lo registrano**|Sì|tutti lo vedono|
|**Nessuna lo registra**|Sì|nessuno lo vede, ma la vista è coerente|

**Lezione**: ciò che conta è che le copie **concordino tra loro**; se il commento venga memorizzato è secondario.

#### 5.2 Il problema del consenso

Sistema di **N nodi**, ciascuno con un valore di input. Un protocollo deve garantire:

1. **Terminazione**: tutti i nodi corretti prima o poi decidono.
2. **Accordo**: tutti i nodi corretti decidono **lo stesso valore**.
3. **Validità**: se tutti i nodi corretti propongono lo stesso valore, è quello il valore scelto.

(I nomi sono le etichette standard della letteratura; la pagina enuncia i requisiti.) Un nodo **non corretto** può essere guasto o malevolo.

**Ipotesi di guasto e di rete** elencate dalla pagina:

- i nodi possono andare in **crash**;
- i nodi possono essere **malevoli**;
- la rete può subire **partizioni**;
- i messaggi possono essere **ritardati** (latenza non trascurabile);
- **non esiste una nozione globale di tempo**.

#### 5.3 Lo stato dell'arte prima di Bitcoin

Esistevano molti **risultati di impossibilità**. I due più noti:

- **Problema dei generali bizantini.** Con comunicazione affidabile e sincrona e messaggi **non firmati**, l'accordo è **impossibile** quando **un terzo o più** dei nodi è malevolo.
- **Risultato FLP (Fischer–Lynch–Paterson).** In un sistema **asincrono**, **nessun protocollo deterministico** può garantire il consenso se **anche un solo nodo** può andare in crash.

**Compromessi pratici: Paxos.** Sotto guasti per crash, Paxos **non produce mai risultati inconsistenti**, ma può **non fare progressi**: si preserva la **sicurezza (safety)** al prezzo della **vivacità (liveness)**.

### 6. Sintesi per concetto

|Primitiva|Che cosa garantisce|Limite o precondizione|
|---|---|---|
|**Hash function**|impronta compatta; collisioni infattibili|hiding solo con input difficili da indovinare|
|**Hash pointer / log**|rilevamento di manomissioni nella storia|serve una **testa** fidata|
|**Merkle tree**|appartenenza in O(log n); non appartenenza se ordinato|serve una **radice** fidata|
|**Firma digitale**|autenticità e non trasferibilità|segreto perso = identità persa; rubato = identità usurpata|
|**Identità = chiave**|pseudonimia, nessuna autorità centrale|non è anonimato; **Sybil**|
|**Consenso**|accordo fra copie|impossibilità (bizantini, FLP); compromessi (Paxos: safety senza liveness)|

### 7. Conclusioni

1. **Il valore del ledger sta nell'onestà, non nella contabilità**: la tecnologia serve a rendere onesto, senza intermediario, un registro condiviso.
2. **Tre primitive crittografiche, tre garanzie distinte**: hash (impegno e integrità), hash pointer/Merkle (storia e prove compatte), firme (autorità e identità). Nessuna da sola risolve il double spending.
3. **Ogni garanzia poggia su un'àncora fidata**: la testa del log, la radice dell'albero, la chiave segreta.
4. **Identità gratuite minano l'idea di «maggioranza dei partecipanti»**: per questo il consenso non può contare le identità ingenuamente.
5. **Il consenso è la parte più difficile**, e la teoria classica dice che **non esiste soluzione universale**: servono compromessi esplicitati (safety vs liveness).

------
## Bitcoin

### 1. Il ledger delle transazioni

Un ledger registra tutte le transazioni di un sistema. La lezione confronta due progetti.

#### 1.1 Ledger basato su conti (account-based)

- Ogni transazione sposta monete da un saldo a un altro. L'esempio è **Ethereum**.
- **Problema di validazione.** Se Alice vuole inviare 15 monete a David, bisogna accertare che il suo saldo basti. Con la sola lista di transazioni occorre **scorrere all'indietro tutta la storia** di Alice: lento.
- Alternativa: mantenere una **struttura dati separata dei saldi**, ma questo aggiunge contabilità da tenere sincronizzata.

#### 1.2 Ledger basato su transazioni (stile UTXO, il modello di Bitcoin)

- **Nessun conto.** Ogni transazione **spende output** di transazioni precedenti e **crea nuovi output**. Le monete non stanno in un saldo: esistono come **output non spesi** che appartengono a qualcuno.

Esempio in quattro passi:

|Passo|Transazione|Cosa succede|
|---|---|---|
|1|**Coniazione** (Tx 1)|crea monete e le assegna ad Alice (25); **nessuna firma**, perché non spende nulla|
|2|**Alice → Bob 17** (Tx 2)|input = output 0 di Tx 1. Una transazione deve **consumare interamente** gli input: le 8 monete residue tornano ad Alice come **resto** (output 1)|
|3|**Alice → David 6** (Tx 3)|Alice spende il resto di 8; la **firma** prova l'autorizzazione. Validazione = **un solo salto di puntatore**: seguire l'input, verificare che l'output sia di Alice, verificare la firma|
|4|**Pagamento congiunto → Carol 8** (Tx 4)|David e Alice spendono insieme gli output 0 e 1 di Tx 3; proprietari diversi → **due firme**|

- Il resto è l'**unico modo** di conservare il valore avanzato in assenza di conti.
- **Vantaggio**: nulla da scandire e nessuna struttura aggiuntiva; **il ledger è l'indice**.
- Nota sul passo 4: la pagina non elenca gli output di Tx 3, ma i numeri tornano se David riceve 6 e Alice trattiene 2 di resto.

#### 1.3 Il ledger di Bitcoin

![[Pasted image 20261118132145.png|383]]

- **Hash chain di blocchi**: ogni blocco punta all'hash del precedente, quindi alterare dati vecchi è rilevabile.
- **Un Merkle tree sulle transazioni di ciascun blocco**, per verificarle in modo efficiente.
- **Perché raggruppare in blocchi:**
    - **meno round di consenso**: ci si accorda su un blocco intero, quindi molte più transazioni entrano nel ledger nello stesso tempo;
    - **catena più corta**, più veloce da verificare.

### 2. La rete Bitcoin (bitcoin Network)

**Overlay P2P** sopra Internet, con tre proprietà:

- **non completamente connessa**: ogni nodo parla solo con alcuni pari, il che mantiene la rete scalabile;
- **nodi uguali**: nessuno ha uno status speciale;
- **adesione aperta**: i nodi possono unirsi in qualsiasi momento.

**Nodi vs client**

- I **nodi** conservano una copia completa del ledger; poiché le copie devono coincidere, devono **accordarsi su quali blocchi accodare**.
- I **client** (Alice, Bob, Carol, David negli esempi) **non** custodiscono il ledger: inviano transazioni a un nodo e si affidano alla rete.

#### 2.1 Gossip e mempool

- Un nodo che apprende qualcosa di nuovo lo inoltra ai vicini, che fanno lo stesso (_gossip_, detto anche _flooding_).
- Esempio: Alice invia a Bob 17 monete al nodo 3 → il nodo 3 inoltra ai nodi 1 e 4 → questi la inseriscono nel proprio **mempool** (transazioni note ma non ancora in un blocco) → la diffusione prosegue finché tutti l'hanno vista.
- Ogni nodo ha **il proprio mempool**, quindi i pool possono differire per breve tempo. Le transazioni in attesa sono candidate al blocco successivo.

#### 2.2 Consenso semplificato

Modello didattico (la scelta reale del proponente è nella sezione 5):

1. **Broadcast**: ogni nuova transazione è inviata a tutti i nodi.
2. **Raccolta**: ogni nodo raccoglie in un blocco candidato le transazioni che conosce.
3. **Proposta**: a ogni round un nodo **scelto a caso** diffonde il proprio blocco.
4. **Validazione**: gli altri lo accettano solo se **ogni transazione è valida** (nessun double spend, firme valide su ogni input).
5. **Riconoscimento**: un nodo segnala l'accettazione **includendo l'hash del blocco nel blocco successivo** che costruisce. È così che l'accettazione diventa visibile nel ledger.

Sintesi: la rete concorda su un blocco perché **un proponente lo diffonde, i pari ne verificano la validità e vi costruiscono sopra**.

### 3. Attacchi

**Modello di minaccia**: un nodo o miner malevolo che tenta di rubare monete, censurare transazioni o fare double spending.

#### 3.1 Furto di monete

- Alice rende malevolo il nodo 3 e crea una transazione che sposta 10 monete di Bob a sé, firmandola con la propria chiave.
- **Fallisce**: solo la firma di Bob può spendere monete della chiave di Bob; i nodi 1 e 4 la rifiutano e non la inoltrano. Può inviare transazioni invalide ai vicini, ma i nodi onesti le scartano.
- **Condizione**: purché la crittografia regga.

#### 3.2 Omissione di transazioni

- Bob paga 5 monete a Carol; tutti la ricevono nel proprio pool. I nodi onesti 1, 2, 4, 5 la includono nei blocchi, il nodo 3 la omette di proposito.
- Se il nodo 3 propone il blocco, la transazione non c'è; **resta in attesa presso i nodi onesti**, e prima o poi un nodo onesto la includerà.
- **Effetto**: **ritardo, non negazione permanente del servizio**, finché i nodi onesti continuano a proporre blocchi.

#### 3.3 Double spending

**Scenario.** Alice compra da Bob un software per 10 monete. Un nodo onesto inserisce il pagamento in un blocco entrato nel ledger; Bob lo vede e le consente il download.

**Attacco** (riesce se Alice è proponente del blocco successivo):

1. crea una seconda transazione che invia le **stesse 10 monete** a un'altra sua chiave;
2. la mette nel proprio blocco;
3. **ignora l'ultimo blocco**: il suo punta al blocco precedente, creando un **fork** che esclude il pagamento a Bob.

**Quale ramo vince** dipende dalle regole dei nodi onesti:

- **politica della catena più lunga**: si estende sempre la più lunga;
- **euristica del primo ascoltato**: a parità di lunghezza si estende il ramo conosciuto per primo.

Svolgimento: il nodo onesto successivo estende il ramo di Alice (lo ha sentito per primo), il successivo estende ancora quello, che ora è il più lungo. Il blocco di Bob diventa **stale**: valido ma fuori dalla catena di consenso, le sue transazioni sono trattate come mai avvenute. Alice tiene monete e software.

> [!warning] Condizione di successo Il double spending riesce **solo se la transazione in conflitto finisce nella catena di consenso di lungo periodo**.

**Difesa: le conferme.** Numero di blocchi dal blocco che contiene la transazione alla fine della catena, estremi inclusi:

|Conferme|Significato|
|---|---|
|**0**|Bob ha solo sentito la transazione|
|**1**|la transazione è in un blocco|
|**2**|un altro blocco estende quello che la contiene|

- La pagina afferma che la **probabilità di double spending diminuisce esponenzialmente** con le conferme, **senza derivarlo**.
- **6 conferme** è l'euristica più comune: una **convenzione, non una garanzia**.

#### 3.4 Chi ha l'autorità?

- **Nessun nodo decide** quali transazioni sono valide.
- La **crittografia** (firme) e il **consenso** proteggono contro le transazioni invalide; il consenso protegge dal double spending.
- Le garanzie sono **probabilistiche**: non c'è certezza che una data transazione finisca nella catena più lunga. Le conferme riducono il rischio; la pagina non afferma che un numero qualsiasi di conferme renda il double spending impossibile.

---

### 4. Incentivi

#### 4.1 Perché l'onestà è un problema

- **Nessuna identità reale**: chiunque genera una nuova chiave in qualsiasi momento, il protocollo non verifica chi la controlla → un proponente malevolo **non può essere penalizzato**.
- **Le monete non si possono sequestrare**: solo chi ha la chiave segreta può spendere le monete legate a quella chiave.
- **Risposta: premiare, non punire.** Poiché si possono inviare monete a chiavi pubbliche, Bitcoin **paga i creatori di blocchi nella propria valuta**, ma solo se il blocco entra nella catena di consenso di lungo periodo, il che dà ai nodi un motivo per seguire il protocollo.

#### 4.2 Block reward e transazione coinbase

- Ogni creatore di blocco include una **transazione coinbase** (di creazione di monete) che crea nuove monete a proprio favore.
- Il premio è reale **solo se il blocco non è stale**: altrimenti la coinbase non fa parte del ledger e il creatore non riceve nulla.

**Halving (cifre della pagina):**

|Elemento|Valore|
|---|---|
|Frequenza|circa ogni quattro anni, equiparata a **ogni 210.000 blocchi**|
|Ultimo halving|**aprile 2024**, blocco **840.000**|
|Premio attuale|**3,125 BTC** per blocco|
|Prossimo halving|atteso **2028**, blocco **1.050.000**|
|Offerta totale|tende a **21 milioni** di bitcoin|
|Fine dell'emissione|**intorno al 2140**|

#### 4.3 Commissioni di transazione

- La **commissione** è l'eccedenza degli input sugli output: chi crea la transazione imposta gli output leggermente sotto gli input e la differenza va al creatore del blocco che la include.
- Sono **volontarie** (come una mancia): il protocollo non le impone.
- La pagina prevede che **peseranno di più al calare del block reward**, diventando l'incentivo principale per far entrare una transazione in un blocco in tempi ragionevoli.

---

### 5. Proof of work

#### 5.1 Perché la scelta casuale del proponente non funziona

- Manca un'autorità centrale e chiunque può entrare in modo pseudonimo.
- Anche se i nodi potessero accordarsi su un'estrazione casuale, la pagina la giudica una cattiva soluzione: un attaccante potrebbe usare **molte identità (Sybil)** per essere scelto più spesso.
- **Soluzione**: pesare la selezione sulla **potenza di calcolo**. Più hash power = più probabilità di proporre il blocco; **creare identità extra non aggiunge hash power**. I nodi competono compiendo lavoro: _proof of work_.
- **Assunzione dichiarata**: nessuno può monopolizzare la potenza di calcolo; altrimenti proporrebbe la maggior parte dei blocchi e potrebbe sovvertire il consenso.

#### 5.2 Hash puzzle, nonce e target space

![[Pasted image 20261118132737.png|374]]

- Per creare un blocco si deve trovare un **nonce** tale che l'hash di (nonce + hash del blocco precedente + transazioni) cada nel **target space**, una porzione designata dello spazio di output della funzione hash.
- Il nonce si può cambiare liberamente; ogni tentativo è un'ipotesi. Con un target space dell'**1%** servono in media **circa 100 tentativi**.
- **Aggiustamento della difficoltà**: il target space è ricalcolato **ogni 2016 blocchi (circa due settimane)** per mantenere l'intervallo medio fra blocchi intorno a **10 minuti**.
- **Hash power**: la rete calcola circa **10²¹ hash al secondo** (novembre 2026). La probabilità di creare il prossimo blocco **equivale alla propria quota di hash power**: con lo 0,1%, circa **un blocco su 1.000**.

#### 5.3 Mining e catena di consenso

- **Mining** = risolvere hash puzzle; i miner lavorano in modo indipendente e continuo, e ogni tanto uno trova un nonce valido.
- È ciò che accade realmente al **passo 3** del protocollo (§2.2 è semplificato perché assume un nodo casuale).
- I miner calcolano l'hash dell'**header del blocco**, che contiene la **radice di Merkle** delle transazioni.
- **Catena di consenso di lungo periodo** = la catena valida con **più proof of work cumulato**, di norma la più lunga.
- Per essere un miner serve hardware apposito e costi energia bassi.

#### 5.4 Assunzione di sicurezza e suoi limiti

- Gli attacchi diventano impraticabili **se i miner onesti detengono la maggioranza dell'hash power**.
- In tal caso c'è **più del 50% di probabilità** che il prossimo blocco venga da un nodo onesto.
- È una garanzia **probabilistica**, coerente con quanto detto sopra: nessuna certezza che una transazione finisca nella catena più lunga.

#### 5.5 Alternative

Proof of stake, delegated proof of stake, proof of authority, proof of elapsed time. **Ethereum** si basa su proof of stake.

---

## Beyond Bitcoin

### 1. Smart contract

#### 1.1 Contratti

- Un **contratto** è uno scambio di promesse o prestazioni: ciascuna parte dà qualcosa in cambio di qualcosa.
- **Esempio meccanico**: il distributore automatico fa rispettare un accordo (paghi → ricevi) senza che nessuno controlli lo scambio.

#### 1.2 La definizione di Szabo (1996)

Un smart contract è un insieme di promesse, in forma digitale, **inclusi i protocolli con cui le parti le eseguono**. Quattro componenti:

|Componente|Significato|
|---|---|
|**Insieme di promesse**|termini del contratto o operazioni a regole: la _business logic_|
|**In forma digitale**|esecuzione elettronica, scritta come **codice**|
|**Protocolli**|algoritmi: regole precise su come ogni parte elabora i dati|
|**Esecuzione delle parti**|**automatica**; di norma la prestazione è considerata **irrevocabile** una volta avvenuta|

### 2. Ethereum

#### 2.1 Una blockchain programmabile

- Proposta da **Vitalik Buterin nel 2014**. Caratteristica centrale: un **linguaggio di programmazione integrato, Turing-completo**, con cui si scrivono i contratti.
- **Turing-completo**: con tempo e memoria sufficienti e le istruzioni giuste, può risolvere qualsiasi problema calcolabile.
- Condivide con Bitcoin i **mattoni crittografici**, ma differisce per due scelte:
    - **ledger basato su conti** (non a transazioni come in Bitcoin).
    - **proof of stake** dal 2022.

**Smart contract in Ethereum**: un **programma che vive sulla blockchain**. Ciclo di vita in tre parti:

- **Deployment**: il codice è caricato con una transazione speciale;
- **Operazione**: sposta asset digitali secondo regole _if-then_ prestabilite;
- **Persistenza**, con tre proprietà: **stato interno** (dati che persistono fra le chiamate), **funzioni pubbliche** (chiunque le invoca con una transazione), **rilascio condizionato di valore** (sblocca gli asset al verificarsi delle condizioni).

#### 2.2 Esempio: un registro di nomi

Un contratto in cui chiunque può rivendicare un nome pagando una cifra minima.

|Riga di codice|Ruolo|Proprietà dello smart contract|
|---|---|---|
|`mapping(bytes32 => address) public registryTable;`|tabella nome → indirizzo (chiave pubblica)|**stato interno**|
|`function claimName(bytes32 name) public payable`|punto di ingresso pubblico che può ricevere ETH|**funzione pubblica**|
|`require(msg.value >= 10, ...)`|verifica un pagamento di almeno 10 wei|**condizione**|
|`if (registryTable[name] == address(0))`|verifica che il nome sia libero (indirizzo zero = voce vuota)|**condizione**|
|`registryTable[name] = msg.sender;`|assegna il nome al chiamante|**rilascio di valore**|

- `msg` trasporta i dati della transazione: `msg.sender` è il chiamante, `msg.value` l'importo.
- **10 wei** è una cifra irrisoria (1 ETH = 10¹⁸ wei): l'esempio è un **modello didattico**, non descrive commissioni reali.

#### 2.3 Gas

**Perché esiste.** Ethereum è Turing-completo, quindi ammette cicli, e un ciclo può non terminare (es. `while (true)`). **Ogni nodo esegue ogni transazione**: un ciclo infinito paralizzerebbe l'intera rete. Il gas **limita il calcolo** consentito a ciascuna transazione.

**Come funziona.** Ogni istruzione ha un costo fisso. Esempi della pagina:

|Operazione|Gas|
|---|---|
|addizione|3|
|scrittura di una parola nello stato del contratto|20.000|
|costo base di qualsiasi transazione|21.000|

Un ciclo infinito esaurisce prima o poi il gas e si ferma.

**Formula**

> commissione = gas usato × (base fee + priority fee)

- **Gas usato**: quello effettivamente consumato.
- **Base fee**: prezzo in ETH per unità di gas, fissato dal protocollo.
- **Priority fee**: mancia in ETH per unità di gas al nodo che propone il blocco.
- Il mittente imposta anche un **limite massimo di gas**.

**Transazioni fallite.** Se il gas finisce, **tutte le modifiche di stato sono annullate, ma la commissione si paga lo stesso**.

**Perché la base fee viene bruciata.** La quota gas × base fee è **distrutta**, non pagata a nessuno. La pagina spiega che così il proponente non può:

- riempire i blocchi di proprie transazioni gratuite per gonfiare la base fee pagata poi dagli altri;
- rimborsare di nascosto parte delle commissioni per sottoquotare il prezzo del protocollo.

Al proponente va **solo la priority fee**.

#### 2.4 Proof of stake

**Il costo del proof of work.** I miner spendono denaro reale in hardware; la pagina lo giudica un passaggio non necessario.

**L'argomento sul 51%.** L'economia di Bitcoin è molto più piccola di quella mondiale: un attaccante con grandi mezzi esterni potrebbe **comprare abbastanza mining rig** per prendere il controllo. Se dovesse invece acquistare il 51% di tutti i BTC, l'acquisto farebbe **verosimilmente** salire il prezzo, così che il costo supererebbe quello dei rig.

**Come funziona il PoS.**

![[Pasted image 20261118153011.png|339]]

- I nodi **bloccano (stake) ETH** per guadagnare il diritto di proporre e votare i blocchi.
- Un comportamento disonesto **distrugge parte dello stake**.
- La pagina lo chiama **«mining virtuale»**: il peso dipende dagli ETH in stake, non dalla potenza di calcolo. I nodi investono denaro nel sistema direttamente, non in hardware.

**Il merge.** Il **15 settembre 2022** Ethereum è passato da PoW a PoS. Consumo elettrico: da circa **21 TWh/anno** a **meno di 0,01 TWh/anno** (circa **−99,99%**).

### 3. Miti e idee sbagliate

#### 3.1 Criptovalute per i pagamenti

- **Obiezione sul throughput**: le criptovalute elaborano molte meno transazioni al secondo dei sistemi di pagamento tradizionali. La pagina lo mostra in un grafico (confronto con Visa, PayPal e dati di Blockchain.com ed Etherscan);
- **Obiezione sull'accumulo**: il tetto all'offerta rende Bitcoin scarso; chi si aspetta che il valore salga ha motivo di **tenere** la moneta, non di spenderla. Spendere presto espone al rimpianto se il prezzo continua a salire: la moneta fallisce come mezzo di pagamento.
- **Esempio, la pizza di Bitcoin**: il **22 maggio 2010** Laszlo Hanyecz pagò **10.000 BTC** per due pizze (circa 41 USD allora). A **maggio 2025** quei bitcoin valevano circa **1,1 miliardi di USD**.

#### 3.2 Selfish mining

**Convinzione comune**: il protocollo è **equo** (la probabilità di vincere il blocco è pari alla quota di hash power) e **sicuro** contro chi controlla **meno del 50%**.

**Evidenza empirica**: i miner si comportano in modo strategico. Le ricompense arrivano a intervalli rari e casuali, quindi i miner si organizzano in **pool** per smussare il reddito; il pool divide le ricompense in proporzione ai contributi.

**L'attacco, passo per passo:**

1. Un pool egoista trova **due blocchi di fila** e li **tiene segreti**: la sua catena privata diverge da quella pubblica.
2. I nodi onesti continuano a estendere la catena pubblica, che si avvicina in lunghezza a quella privata.
3. Il pool **rivela** i blocchi: la catena rivelata è ora la più lunga e, per la regola della catena più lunga, i nodi onesti vi passano.
4. Il blocco onesto su cui lavoravano diventa **stale**; il suo miner non guadagna nulla.

**Soglia di 1/3.** Oltre una certa dimensione, le ricompense del pool superano la sua quota di hash power: i miner razionali hanno interesse a unirsi e il pool può crescere verso la maggioranza. La pagina afferma che un pool con **più di 1/3** dell'hash power guadagna sempre più della propria quota; ne deriva che **almeno 2/3 dell'hash power deve essere onesto**, non una semplice maggioranza.

#### 3.3 The DAO

**Che cos'era.** Un fondo di investimento del **2016**, gestito interamente da smart contract, senza amministrazione umana diretta: gli investitori votavano come investire.

**Il codice vulnerabile.** La funzione `withdraw` verifica che il saldo del chiamante copra l'importo, **invia il denaro con una chiamata esterna** e **solo dopo** decrementa il saldo.

**Bug di re-entrancy, passo per passo:**

1. `withdraw` invia denaro al chiamante prima di aggiornare il saldo.
2. La funzione ricevente dell'attaccante **richiama subito `withdraw`** (chiamata rientrante).
3. Il controllo sul saldo passa di nuovo, perché non è ancora stato decrementato.
4. Il denaro viene inviato ripetutamente finché lo stack delle chiamate trabocca.

**Correzione.** **Decrementare il saldo prima** di inviare il denaro: se la chiamata rientra, il controllo fallisce.

**Importi e date.**

- **Giugno 2016**: sottratti circa **50 milioni di USD**.
- **Luglio 2016**: un **hard fork** sposta circa **12 milioni di ETH** dai contratti del DAO a un contratto di recupero da cui gli investitori possono prelevare.

**Implicazione.** La comunità ha annullato gli effetti del furto **cambiando la storia della catena**, il che contraddice l'idea che una transazione pubblicata non cambi mai. La pagina presenta l'inalterabilità come valida **«in condizioni normali»**: la risposta al DAO è un intervento anomalo.

**Osservazione sulla concorrenza.** Le transazioni sono eseguite una alla volta, quindi si potrebbe credere la concorrenza irrilevante. Ma quando un contratto ne chiama un altro, il chiamato può **richiamare il chiamante prima che questo finisca**: due esecuzioni della stessa funzione in corso, come due thread. La pagina definisce il DAO un **classico bug di concorrenza** e sostiene che gli smart contract **necessitano di un modello di concorrenza**.

#### 3.4 «Di chi ti fidi?»

Bitcoin è stato proposto come sistema basato su prova crittografica e non su fiducia, ma la fiducia **resta da qualche parte**. Gli utenti si fidano di:

- **il codice**, che faccia ciò che si aspettano;
- **chi lo mantiene**, cioè gli sviluppatori che scrivono e rilasciano le correzioni;
- **la comunità**, la cui adozione di un fork decide quale versione della catena sia riconosciuta.

#### 3.5 Energia

- Stima per Bitcoin: circa **146 TWh/anno** (intervallo plausibile **78–270 TWh**), circa **0,57%** dei consumi elettrici mondiali. È una **stima**, non un dato preciso.
- **Il «circolo vizioso»**: il mining richiede calcolo e quindi energia; gli **ASIC** danno più hash per unità di elettricità; se il mining è redditizio, più miner li acquistano, aumentando la potenza e ripartendo il ciclo.
- **L'energia in più non produce più blocchi**: la difficoltà si regola per mantenere circa **un blocco ogni 10 minuti**. Compra soltanto **più competizione** fra miner.
- Bitcoin è la rete più grande fra quelle PoW, quindi assorbe più calcolo ed elettricità di Ethereum 1.0. Dopo il merge, Ethereum ha ridotto i consumi del 99,99% (vedi §2.4).

#### 3.6 Hash puzzle resistenti agli ASIC

- Bitcoin è minato soprattutto con **ASIC**, chip costruiti per un solo compito, **migliaia di volte più efficienti** dei computer generici per questi puzzle. Due problemi:
    - **centralizzazione**: il costo d'ingresso esclude la gente comune e concentra il mining in pochi attori finanziati;
    - **vantaggio nascosto**: chi trovasse hardware migliore potrebbe tenerlo segreto e dominare la rete.
- Un **puzzle resistente agli ASIC** riduce il divario fra hardware specializzato e generico, abbassando la barriera d'ingresso e sostenendo la decentralizzazione.
- **Puzzle memory-hard**: la velocità è limitata dall'**accesso alla memoria**, non da quanto veloce calcola il processore. Le prestazioni di memoria sono migliorate molto più lentamente di quelle dei processori, quindi l'hardware specializzato ha poco margine.
- **Un salto tecnologico segreto è improbabile**: un ASIC costoso contiene di solito più copie dello stesso circuito SHA-2 di uno economico, e contano anche design ed efficienza; minare più in fretta richiede più hardware, cioè più denaro. La pagina lo giudica **improbabile**, non impossibile.

### 4. Riepilogo e definizioni

#### 4.1 Due definizioni di blockchain

|                   | **Non tecnica**                                                                                 | **Tecnica**                                                                                                                                                                                     |
| ----------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Descrizione       | ledger digitale **a prova di manomissione**, distribuito, di solito **senza autorità centrale** | ledger distribuito di **transazioni firmate crittograficamente**, raggruppate in blocchi **collegati**                                                                                          |
| Condizione chiave | **in condizioni normali** nessuna transazione pubblicata può essere cambiata                    | storia **tamper-evident** (blocchi collegati); **tamper-resistant** man mano che si aggiungono blocchi; nuovi blocchi **replicati** e conflitti **risolti automaticamente** da regole stabilite |

#### 4.2 Permissionless vs permissioned

| Dimensione                 | **Permissionless**                                                                                 | **Permissioned**                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Chi pubblica i blocchi     | **chiunque**                                                                                       | solo parti **autorizzate** da un'autorità                                                             |
| Chi legge/scrive il ledger | chiunque                                                                                           | una **policy** definisce chi legge, scrive o entrambi                                                 |
| Consenso e incentivi       | spesa di risorse (PoW) o blocco di risorse (PoS); **ricompensa** in criptovaluta nativa (BTC, ETH) | spesso **Byzantine fault tolerant**, di solito senza risorse costose perché le **identità sono note** |
| Prestazioni                | più lente e costose                                                                                | tipicamente **più veloci** e meno onerose                                                             |
| Software                   | di solito open source                                                                              | aperto o chiuso                                                                                       |

#### 4.3 Modelli di consenso

Un **modello di consenso** è un processo con cui un sistema distribuito concorda sullo stato valido.

- **Proof of work**: ottiene il diritto di pubblicare il blocco chi spende tempo, energia e calcolo per risolvere un puzzle **difficile da risolvere e facile da verificare**.
- **Proof of stake**: i nodi bloccano criptovaluta come stake; chi ne ha di più pesa di più, perché ha più motivo di volere che il sistema non venga sovvertito.
- Nota: la sezione sul consenso non menziona la **penalità** vista in §2.4 (distruzione di parte dello stake), che è ciò che dà valore deterrente allo stake.