---
title: Raccolta Completa Domande d'Esame — Sistemi di Sicurezza Informatica
tags:
  - sicurezza-informatica
  - unife
  - esame
  - domande-esame
  - ripasso
status: da-ripassare
date: 2026-12-29
---

> [!ABSTRACT] Sintesi
> Raccolta unificata di tutte le **87 domande d'esame** estratte dai 15 moduli del corso di *Sistemi di Sicurezza Informatica*. Ogni domanda è formattata come callout collassabile Obsidian (`> [!QUESTION]-`) per permettere il ripasso attivo prima di verificare la risposta.

## Modulo 1 — Sommario, Fondamenti e Informazioni

> [!TIP] Riferimento
> Appunti completi: [[Sommario_Fondamenti_e_Informazioni]] (5 domande)

> [!QUESTION]- 1. Che cosa si intende per "attacco informatico" e quali sono i tre pilastri della Triade CIA?
> Un **attacco informatico** è qualsiasi azione che comprometta la confidenzialità, l'integrità o la disponibilità di un computer o delle informazioni contenute. La **Confidenzialità** garantisce che i dati siano accessibili solo agli autorizzati; l'**Integrità** garantisce che l'informazione sia mantenuta e trasmessa in forma inalterata; la **Disponibilità** garantisce che l'informazione sia accessibile quando previsto a chi deve fruirne.

> [!QUESTION]- 2. Cosa significa che "la sicurezza è un processo, non un prodotto" e qual è il principio dell'anello più debole?
> La frase di **Bruce Schneier** evidenzia che acquistare un singolo dispositivo o software non garantisce sicurezza: occorre un processo continuo di gestione, aggiornamento e controllo. Il principio dell'**anello più debole** stabilisce che la robustezza complessiva di un sistema di sicurezza è determinata dal suo componente o passaggio più fragile (tecnico, organizzativo o umano).

> [!QUESTION]- 3. Come si combinano fattore umano e componente tecnologica negli attacchi informatici?
> Quasi ogni attacco combina entrambe le componenti in proporzioni diverse: il **Phishing e Social Engineering** dipendono prevalentemente dal fattore umano (~80% umano), il **Ransomware e Malware** hanno una natura ibrida (~50% / 50%), mentre **Exploit e Vulnerabilità Software** sono prevalentemente tecnici (~80% tecnico). Per questo è necessario difendere entrambi i fronti.

> [!QUESTION]- 4. Qual è la differenza tra Surface Web, Deep Web e Dark Web?
> Il **Surface Web** comprende i contenuti indicizzati dai motori di ricerca. Il **Deep Web** include pagine non indicizzate e ad accesso ristretto (protette da password o raggiungibili con URL specifiche), accessibili comunque con browser standard. Il **Dark Web** utilizza reti anonimizzate (come **Tor**) e domini `.onion`, accessibili con software dedicati; ospita sia mercati illeciti sia strumenti per la libertà di parola contro la censura.

> [!QUESTION]- 5. In che modo il modello cognitivo umano (Percezione → Schema → Modello → Reazione) si collega alla misdirection e ai sistemi SOC/SIEM?
> L'essere umano elabora gli input applicando schemi ed esperienze (modelli) per reagire; attaccanti esperti sfruttano la **misdirection** per manipolare percezione e attenzione selettiva. Lo stesso flusso logico viene replicato nei **SOC** e **SIEM**, dove un sensore rileva un'anomalia, le applica uno schema di analisi, la confronta con un modello di minaccia e attiva una reazione difensiva.

## Modulo 2 — Rischio, Certificazione e Governance

> [!TIP] Riferimento
> Appunti completi: [[Rischio_Certificazione_e_Governance]] (7 domande)

> [!QUESTION]- 1. In che modo il Modello Gordon-Loeb guida le decisioni di investimento in sicurezza informatica?
> Il Modello Gordon-Loeb stabilisce che è generalmente antieconomico investire in sicurezza più del **37%** della perdita potenziale attesa. La perdita potenziale si calcola come $V \times P_{\text{attacco}} \times P_{\text{successo}}$, dove $V$ è il valore dei dati e le probabilità sono stimate tramite audit di esperti.

> [!QUESTION]- 2. Cosa si intende per asimmetria tra attaccante e difensore nella teoria del prospetto?
> A parità di valore, una perdita provoca una sofferenza $2{,}25$ volte maggiore del piacere dato dallo stesso guadagno. L'attaccante opera nel dominio dei guadagni (investe per guadagnare e gli basta avere successo una volta), mentre il difensore opera nel dominio delle perdite (investe per non perdere e deve difendersi sempre con successo), falsando le scelte strategiche.

> [!QUESTION]- 3. Cosa rappresenta il rischio residuo, come si collega allo Swiss Cheese Model e come può essere gestito?
> Il rischio residuo è la quota di rischio che permane anche dopo l'applicazione delle contromisure. Lo *Swiss Cheese Model* illustra che ogni barriera difensiva ha dei "buchi", ma sovrapponendo più controlli si riduce la probabilità che i buchi si allineino. Il rischio residuo può essere gestito tramite **trasferimento all'assicurazione**, prestando attenzione alle clausole contrattuali ("clausole in piccolo") e alla corretta stima del rischio stesso.

> [!QUESTION]- 4. Qual è la differenza tra Vulnerability Scan, Vulnerability Assessment e Penetration Test?
> Il *Vulnerability Scan* è una raccolta automatica di informazioni sulle vulnerabilità note; il *Vulnerability Assessment* è un processo semi-automatico che consolida i dati e verifica manualmente l'assenza di falsi positivi; il *Penetration Test* è un'attività manuale che tenta attivamente di sfruttare (*exploit*) le vulnerabilità per accedere ai sistemi target, richiedendo conoscenza dei sistemi e rischiando di causare disservizi.

> [!QUESTION]- 5. Perché si afferma che "senza gestione non può esserci sicurezza" e cosa si intende per separazione delle funzioni?
> Non è possibile definire policy efficaci senza conoscere ruoli, funzioni e necessità degli utenti in un perimetro complesso (smartworking, consulenti, outsourcing). La separazione delle funzioni (*Segregation of Duties*) impone di separare gerarchicamente chi implementa la sicurezza da chi la controlla/verifica per evitare conflitti di interesse, con riporto del responsabile della sicurezza molto in alto nella scala gerarchica (come richiesto dal GDPR).

> [!QUESTION]- 6. Confronta backup incrementale e differenziale in caso di corruzione di un file intermedio e illustra la regola 3-2-1-1-0.
> Il backup incrementale salva solo le modifiche dall'ultimo backup (full o incrementale) formando una catena: se un file incrementale si corrompe, si perdono i dati dei backup successivi. Il backup differenziale salva tutte le modifiche dall'ultimo full lavorando "a coppia" con esso: la corruzione di un differenziale intermedio non compromette gli altri. La regola **3-2-1-1-0** prevede: **3** copie dei dati, su almeno **2** supporti diversi, **1** copia off-site, **1** copia in un altro cloud o offline (*air gap*) e **0** errori verificati con prove periodiche di restore.

> [!QUESTION]- 7. Qual è la differenza tra Business Continuity e Disaster Recovery, e cosa misurano RPO e RTO?
> La *Business Continuity* riguarda la continuità operativa dell'intera azienda (logistica, magazzino, linee di produzione), mentre il *Disaster Recovery* ne è un sottoinsieme focalizzato sul ripristino dell'infrastruttura IT. Rispetto all'istante del disastro, l'**RPO** (*Recovery Point Objective*) misura il tempo dall'ultimo backup valido (perdita massima di dati), mentre l'**RTO** (*Recovery Time Objective*) misura il tempo per ripristinare i sistemi operativi (tempo di fermo massimo).

## Modulo 3 — Autenticazione e Autorizzazione

> [!TIP] Riferimento
> Appunti completi: [[Autenticazione_e_Autorizzazione]] (5 domande)

> [!QUESTION]- 1. Qual è la differenza tra Identificazione, Autenticazione e Autorizzazione, e cosa distingue l'autorizzazione statica da quella dinamica?
> L'**Identificazione** risponde a *"Chi sei tu?"* verificando l'identità dichiarata (es. username). L'**Autenticazione** risponde a *"Dimostramelo!"* verificando la veridicità della prova fornita (es. password). L'**Autorizzazione** risponde a *"Cosa puoi fare?"* controllando i permessi del profilo. L'autorizzazione **statica** assegna permessi fissi al ruolo (es. accesso al software di contabilità per gli amministrativi), mentre quella **dinamica** vincola il permesso a condizioni contestuali (es. accesso consentito solo tra la timbratura di entrata e quella di uscita).

> [!QUESTION]- 2. Cosa sono i fattori di autenticazione e perché è importante il passaggio dal virtuale al fisico?
> I fattori di autenticazione si dividono in tre categorie: **qualcosa che so** (password, PIN), **qualcosa che ho** (bancomat, smartphone) e **qualcosa che sono** (biometria, come l'impronta digitale). Il passaggio dal virtuale al fisico è indispensabile per associare in modo certo uno *userid* digitale a una persona reale, ad esempio mediante verifica di un documento di identità al momento del rilascio delle credenziali.

> [!QUESTION]- 3. Che cos'è il Non Ripudio e quali fattori lo influenzano?
> Il **Non Ripudio** è un concetto giuridico che impedisce a un soggetto di negare la validità o la paternità di una propria firma elettronica. È influenzato da sei fattori: **sintassi** (verifica formale della firma), **semantica** (comprensione del contenuto firmato), **volontà** (intenzionalità dell'atto), **identificazione** (certezza sull'identità del firmatario), **tempo** (quando) e **luogo** (dove).

> [!QUESTION]- 4. Come funziona il flusso di autenticazione OAuth 2.0 e quali sono le tre parti del token?
> In **OAuth 2.0**, l'utente si autentica presso un sito senza fornirgli username e password, delegando l'autenticazione a una terza parte fidata (**IdP**). Il Server indirizza l'Utente verso l'IdP; l'Utente si autentica sull'IdP che invia poi un token di autorizzazione al Server per validare l'accesso. Il token si compone di **Header** (tipo di token e algoritmo), **Payload** (dati utente, autorizzazioni e scadenze) e **Signature** (firma di tipo hash per verificarne l'autenticità).

> [!QUESTION]- 5. Cosa indicano FAR e FRR nei sistemi biometrici e quali rischi comporta il furto di dati biometrici?
> Il **FAR** (*False Acceptance Rate*) misura i falsi positivi (accessi concessi a impostori), mentre il **FRR** (*False Rejection Rate*) misura i falsi negativi (accessi negati a utenti legittimi); migliorare il FAR con sensori più restrittivi tende a far crescere il FRR. A differenza delle password, le caratteristiche biometriche sono facili da copiare, instabili (ferite, raffreddore) e soprattutto **non possono essere cambiate o revocate** se vengono rubate da un server.

## Modulo 4 — Normativa

> [!TIP] Riferimento
> Appunti completi: [[Normativa]] (6 domande)

> [!QUESTION]- 1. Qual è la differenza tra Art. 615-ter e Art. 615-quater c.p., e quando l'accesso abusivo è procedibile d'ufficio?
> L'**Art. 615-ter c.p.** punisce l'accesso abusivo (o il mantenimento contro la volontà del titolare) in un sistema informatico protetto da misure di sicurezza (pena base fino a 3 anni), mentre l'**Art. 615-quater c.p.** punisce la detenzione o diffusione abusiva di codici di accesso o istruzioni idonee all'accesso (fino a 1 anno). L'accesso abusivo è procedibile d'ufficio quando riguarda sistemi di pubblica utilità (PA, banche, gestori telefonici, sanità); negli altri casi richiede querela di parte entro 3 mesi dalla scoperta.

> [!QUESTION]- 2. Cosa tutela il diritto d'autore nel software e perché il reverse engineering è illegale per il software proprietario?
> Il diritto d'autore (L. 633/1941) protegge l'**espressione dell'idea** (codice sorgente, commenti, architettura specifica, interfaccia utente) e nasce automaticamente alla creazione, ma **non protegge l'algoritmo o l'idea in sé**. Acquistando un software proprietario si acquisisce solo la licenza d'uso, non la proprietà del codice: pertanto, tentare di analizzarne il funzionamento interno tramite *reverse engineering* è illegale.

> [!QUESTION]- 3. Quali sono le 4 libertà fondamentali del Free Software e qual è il modello economico dell'Open Source?
> Le quattro libertà sono: **(0)** eseguire il programma, **(1)** studiare il programma e adattarlo alle proprie necessità, **(2)** distribuire copie, **(3)** migliorare il programma e rilasciare i miglioramenti al pubblico. Il modello economico dell'Open Source non si basa sulla vendita della licenza d'uso del software (che è liberamente disponibile), bensì sulla fornitura di **servizi accessori** quali supporto tecnico, manualistica e personalizzazione.

> [!QUESTION]- 4. Cosa significa che il GDPR è passato dalle "misure minime" alle "misure adeguate" e cos'è il principio di accountability?
> A differenza della normativa precedente (D.Lgs. 196/03), il GDPR indica alle aziende **COSA** devono ottenere (protezione adeguata al rischio e allo stato della tecnologia) ma non **COME** farlo tecnicamente. Il principio di **accountability** (responsabilizzazione) impone al Titolare e al Responsabile del trattamento di adottare autonomamente le misure ritenute adeguate e di essere pronti a spiegarle e giustificarle in sede di controllo.

> [!QUESTION]- 5. Perché indirizzi IP, Cookie e MAC address sono considerati dati personali e cosa sono i dati particolari (Art. 9)?
> Il GDPR estende la definizione di dato personale a qualsiasi informazione che possa identificare **anche potenzialmente** una persona fisica, pure in congiunzione con altri dati: per questo indirizzi IP, Cookie, RFID, MAC address e codici IMEI rientrano nella tutela. I **dati particolari** (Art. 9, equivalenti ai vecchi dati sensibili) riguardano salute, origini etniche, opinioni politiche/religiose, orientamento sessuale, iscrizione sindacale, oltre a **dati genetici e biometrici**, e richiedono un consenso specifico (salvo che siano stati resi pubblici spontaneamente dall'interessato).

> [!QUESTION]- 6. Cos'è un Data Breach, entro quanto tempo va notificato e quali sono le sanzioni previste dal GDPR e dalla L. 101/2018?
> Un **Data Breach** è una violazione di sicurezza che comporta distruzione, perdita, alterazione, divulgazione o accesso non autorizzato/accidentale a dati personali. Deve essere notificato all'autorità di controllo entro **72 ore** (e agli interessati se impatta sui loro diritti). Il GDPR prevede solo sanzioni amministrative fino a **20 milioni di € o al 4% del fatturato**, mentre la legge italiana di armonizzazione **D.Lgs. 101/2018** ha introdotto anche specifiche fattispecie di **illecito penale**.

## Modulo 5 — Crittografia

> [!TIP] Riferimento
> Appunti completi: [[Crittografia]] (6 domande)

> [!QUESTION]- 1. Che cosa stabilisce il Principio di Kerckhoffs e a quale approccio si contrappone?
> Il Principio di Kerckhoffs (1883) stabilisce che la sicurezza di un sistema crittografico deve dipendere **unicamente dalla segretezza della chiave**, assumendo che l'algoritmo di cifratura e decifrazione sia pubblico e noto anche all'attaccante. Si contrappone alla *Security by Obscurity*, che affida la sicurezza alla segretezza dell'algoritmo stesso.

> [!QUESTION]- 2. Perché nella pratica si usa un approccio crittografico ibrido invece di usare solo cifratura simmetrica o solo asimmetrica?
> La crittografia simmetrica è molto veloce e robusta, ma richiede un canale sicuro per scambiare la chiave segreta e il numero di chiavi cresce quadraticamente ($\frac{N(N-1)}{2}$). La crittografia asimmetrica risolve lo scambio chiavi e scala linearmente ($2N$), ma è computazionalmente lenta. L'approccio ibrido usa l'asimmetrica per scambiare in sicurezza la chiave di sessione e la simmetrica per cifrare il resto dei dati.

> [!QUESTION]- 3. Qual è l'impatto dei computer quantistici su RSA e cosa si intende per attacco Harvest Now, Decrypt Later (HNDL)?
> Tramite l'**Algoritmo di Shor**, un computer quantistico può fattorizzare numeri enormi in tempi brevissimi rispetto ai computer classici, rendendo vulnerabile RSA (servirebbero circa $1\text{ milione}$ di qubit per RSA-2048). L'attacco **HNDL** consiste nell'intercettare e salvare oggi comunicazioni cifrate con algoritmi tradizionali per decifrarle in futuro quando i computer quantistici saranno disponibili; per prevenirlo si stanno già introducendo algoritmi di **Crittografia Post-Quantistica (PQC)**.

> [!QUESTION]- 4. Quali sono i ruoli di RA, CA e VA in una PKI e quando viene revocato un certificato X.509?
> In una PKI, la **RA** (*Registration Authority*) identifica il richiedente; la **CA** (*Certificate Authority*) emette e firma il certificato associando la chiave pubblica al soggetto; la **VA** (*Validation Authority*) ne verifica la validità su richiesta del client. Un certificato X.509 viene revocato tramite **CRL** prima della scadenza se l'azienda cessa di esistere, se la chiave privata viene compromessa, se si perde la passphrase associata o se cambiano le informazioni del certificato.

> [!QUESTION]- 5. Cosa afferma il Paradosso del Compleanno rispetto alle funzioni di hash e come si proteggono le password sul server?
> Per il Paradosso del Compleanno, bastano 23 persone per avere il 50% di probabilità di collisione; analogamente, un hash a $N$ bit è a basso rischio di collisione solo fino a circa $2^{N/2}$ messaggi. Per proteggere le password sul server contro attacchi a dizionario e Rainbow Table si concatena un **salt** casuale unico per ogni utente prima dell'hash (`hash(password + salt)`) e si utilizzano algoritmi appositamente lenti come **bcrypt**, **scrypt** o **Argon2**.

> [!QUESTION]- 6. Come funziona la Firma Digitale e perché è necessaria la Marca Temporale (TSA)?
> Nella Firma Digitale il documento resta in chiaro: il mittente calcola l'hash del documento e cifra solo l'hash con la propria chiave privata. Il destinatario decodifica l'hash con la chiave pubblica del mittente (verificando l'identità) e lo confronta con l'hash ricalcolato sul documento (verificando l'integrità). La **TSA** (*Time Stamping Authority*) è necessaria per dare **valore legale alla data e ora** della firma (cfr. Art. 20 c.3 CAD), poiché l'orologio locale del PC del firmatario è facilmente falsificabile.

## Modulo 6 — Attacchi

> [!TIP] Riferimento
> Appunti completi: [[Attacchi]] (6 domande)

> [!QUESTION]- 1. Cos'è il doppio ricatto nel ransomware e qual è l'unica vera difesa risolutiva?
> Nel doppio ricatto, oltre a cifrare i dati della vittima chiedendo un riscatto per la chiave di decifratura, l'attaccante esfiltra preventivamente i dati sensibili e minaccia di diffonderli pubblicamente in caso di mancato pagamento (attività che richiede molto più tempo rispetto alla sola cifratura). L'unica difesa risolutiva consiste nel disporre di **buoni backup fuori linea** (*offline* / *air-gap*) e testati regolarmente con prove di ripristino.

> [!QUESTION]- 2. Come funziona un attacco DDoS basato su riflesso e amplificazione e perché sfrutta UDP?
> L'attaccante utilizza l'**IP spoofing** inviando richieste con l'indirizzo IP sorgente falsificato uguale a quello della vittima verso server terzi (riflettori) che espongono servizi **UDP**. Si usa UDP perché, a differenza del TCP, non prevede un handshake a 3 vie e quindi il server risponde direttamente all'IP della vittima senza verificare chi abbia inviato la richiesta. Sfruttando protocolli come DNS ($\times 50$), NTP ($\times 60$) o Memcached ($\times 50.000$), piccole richieste generano un flusso di risposte enormemente amplificato che satura la vittima.

> [!QUESTION]- 3. Che differenza c'è tra Privilege Escalation verticale e orizzontale?
> La *Privilege Escalation* consiste nell'ottenere privilegi superiori a quelli assegnati all'utenza sfruttando vulnerabilità o errori di programmazione. È **verticale** quando l'attaccante eleva i propri privilegi all'interno dello stesso dispositivo (es. da utente standard ad amministratore/root), mentre è **orizzontale** (movimento laterale) quando si sposta all'interno della rete aziendale compromettendo altri sistemi o account.

> [!QUESTION]- 4. Come avviene tecnicamente uno Stack Buffer Overflow?
> Quando un programma scrive in un buffer sullo stack una quantità di dati superiore alla capacità allocata senza controllare i limiti, i dati in eccesso traboccano nelle aree di memoria adiacenti. L'attaccante sfrutta questo comportamento per sovrascrivere il *Saved Frame Pointer* e il **Return Address** della funzione con l'indirizzo di un codice malevolo caricato in memoria, ottenendo l'esecuzione arbitraria di comandi (spesso con privilegi di `root`).

> [!QUESTION]- 5. Quali sono le 7 fasi della Cyber Kill Chain e cosa distingue un attacco APT?
> Le 7 fasi della *Cyber Kill Chain* sono: 1. *Reconnaissance* (OSINT, Sniffing, Port Scanning), 2. *Weaponization*, 3. *Delivery*, 4. *Exploitation*, 5. *Installation*, 6. *Command & Control (C2)* e 7. *Action on Objectives*. Un attacco **APT** (*Advanced Persistent Threat*) si distingue perché è complesso e non cerca un guadagno immediato, ma mira a installarsi stabilmente nella rete (*Installation*) mantenendo la persistenza e muovendosi orizzontalmente per esfiltrare dati nel lungo periodo o restare latente.

> [!QUESTION]- 6. Quali strumenti si usano nella fase di Reconnaissance e qual è il rischio del Port Scanning?
> Nella fase di *Reconnaissance* si utilizzano tecniche passive come l'**OSINT** e lo **Sniffing** (analisi del traffico di rete tramite *Wireshark*) e tecniche attive come il **Port Scanning** (scansione di host, porte aperte, servizi e vulnerabilità tramite *Nmap*). Il rischio del *Port Scanning* è che, generando traffico anomalo verso il bersaglio, espone l'attaccante alla possibilità di essere rilevato dai sistemi di difesa.

## Modulo 7 — Protezione delle Reti

> [!TIP] Riferimento
> Appunti completi: [[Protezione_Reti]] (6 domande)

> [!QUESTION]- 1. Quali sono gli attori e le fasi del protocollo 802.1X e come differiscono EAP-MD5, EAP-TLS ed EAP-TTLS?
> Gli attori sono il **Supplicant** (client), l'**Authenticator** (switch o AP) e l'**Authentication Server** (RADIUS/Diameter). Il Supplicant viene isolato su una VLAN separata e scambia messaggi **EAPOL** con l'Authenticator, che li inoltra via RADIUS al server centrale; solo ad autenticazione avvenuta il client accede alla LAN. **EAP-MD5** usa username/password ed è debole (solo LAN); **EAP-TLS** usa certificati digitali su entrambi i lati; **EAP-TTLS** usa un certificato per autenticare il server e username/password per autenticare il client.

> [!QUESTION]- 2. Qual è la differenza tra WPA2-Personal, WPA2-Enterprise e WPA3?
> **WPA2-Personal** usa una chiave condivisa a $256\text{ bit}$ (*PSK*) derivata da una passphrase ed è pensata per reti domestiche, mentre **WPA2-Enterprise** si appoggia a **802.1X** e a un server RADIUS per reti aziendali. **WPA3** (chiavi a $128\text{ bit}$ Personal e $192\text{ bit}$ Enterprise) introduce una gestione dinamica delle password che rende inutili gli attacchi offline e semplifica il setup di dispositivi senza schermo tramite QR code.

> [!QUESTION]- 3. Come funziona l'HSTS e cosa distingue l'HTTPS Inspection Inbound da quella Outbound?
> **HSTS** è un header restituito dal server web (`max-age` in secondi) che istruisce il browser a trasformare automaticamente ogni richiesta `http://` verso quel sito in `https://` su TLS, prevenendo attacchi MITM. L'**HTTPS Inspection** apre il traffico cifrato sul firewall: in modalità **Inbound** protegge i server aziendali terminando la connessione sul firewall con il certificato del server; in modalità **Outbound** spezza la connessione in uscita con un certificato del firewall (accettato dai client aziendali) e apre una sessione proxy verso il server remoto.

> [!QUESTION]- 4. Confronta Stateless Firewall, Stateful Firewall e Application Level Gateway (Proxy).
> Lo **Stateless Firewall** (*Packet Filter*) analizza ogni pacchetto singolarmente senza memoria delle connessioni precedenti, con logging povero e nessuna autenticazione. Lo **Stateful Firewall** mantiene una *State Table* delle comunicazioni attive, generando regole dinamiche (es. tra `TCP SYN` e `FIN`) e proteggendo da *half-sessions* malevole, a costo di maggiore CPU e memoria. L'**Application Level Gateway** elimina il routing diretto tra rete interna ed esterna obbligando il traffico a passare per un proxy applicativo (es. HTTP, FTP).

> [!QUESTION]- 5. Cos'è il modello Zero Trust e come opera nell'architettura BeyondCorp?
> **Zero Trust** (John Kindervag, 2010) supera la difesa perimetrale ("modello del castello") equiparando rete interna ed esterna: autentica ogni utente, dispositivo e flusso applicando microsegmentazione e tunnel applicativi. Nell'architettura **BeyondCorp**, il **Web Application Access Proxy** apre il collegamento cifrato solo dopo che l'**Access Control Engine** ha verificato l'utente (2FA + SSO), il certificato e lo stato di aggiornamento del dispositivo (patch, antivirus) e il livello di *trust*; tutto il resto riceve `DENY`.

> [!QUESTION]- 6. Quali sono le differenze tra i protocolli IPsec (AH vs ESP) e tra Transport Mode e Tunnel Mode?
> In **IPsec**, **AH** (*Authentication Header*) autentica soltanto l'header del pacchetto, mentre **ESP** (*Encapsulating Security Protocol*) incapsula il pacchetto proteggendone riservatezza e integrità. Nella **Transport Mode** viene protetto il payload lasciando l'header IP originale, mentre nella **Tunnel Mode** l'intero pacchetto IP originale viene incapsulato e cifrato all'interno di un nuovo pacchetto IP (tipico delle VPN Site-to-Site).

## Modulo 8 — Fattore Umano

> [!TIP] Riferimento
> Appunti completi: [[Fattore_Umano]] (6 domande)

> [!QUESTION]- 1. Perché si preferisce parlare di "misunderstanding" e "harm reduction" invece di "human error" nella sicurezza informatica?
> Perché tecnologie e utenti utilizzano spesso modelli e linguaggi differenti: colpevolizzare chi sbaglia spinge l'utente a nascondere gli errori impedendo di analizzarli, mentre le regole basate sulla paura non cancellano i comportamenti rischiosi (senso di immortalità). L'approccio *harm reduction* consiste nell'informare e supportare l'utente con soluzioni pratiche e usabili (come i Password Manager) senza colpevolizzarlo.

> [!QUESTION]- 2. Cosa distingue lo Shadow IT dal BYOD e quali rischi comportano?
> Lo **Shadow IT** indica l'uso di software consumer (cloud personali, social, messaggistica), chiavette USB o acquisti extra-IT non autorizzati né controllati dal reparto IT, scelti perché più comodi o veloci. Il **BYOD** (*Bring Your Own Device*) è la pratica di utilizzare dispositivi personali (PC, smartphone, tablet) per lavorare. Entrambi ampliano la superficie di attacco e portano i dati aziendali fuori dal perimetro di controllo.

> [!QUESTION]- 3. Come si prepara un attacco di Social Engineering e quali leve psicologiche sfrutta?
> Un attacco di Social Engineering richiede un'accurata fase preliminare di raccolta dati (*OSINT* su siti, social e metadati tramite strumenti come FOCA, trape o theHarvester), perché dimostrare conoscenza dell'organizzazione genera fiducia nella vittima. Sfrutta 12 leve psicologiche: coerenza, curiosità, validazione sociale, liking, autorità, scarsità, altruismo, reciprocità, senso di colpa, paura, ignoranza e avidità.

> [!QUESTION]- 4. Quali sono le differenze tra Phishing di massa, Spear Phishing e Whaling, e quali difese tecniche e umane si adottano?
> Il **Phishing di massa** lancia esche generiche su milioni di utenti e si contrasta con filtri ML, SPF, DKIM, DMARC, greylisting e formazione. Lo **Spear Phishing** colpisce singoli individui o gruppi mirati con elevato tasso di successo, mentre il **Whaling** prende di mira i vertici aziendali (CEO/CIO). Per gli attacchi mirati non esiste una difesa puramente tecnologica: è fondamentale la consapevolezza (*awareness*) dell'utente, affiancata da campagne di phishing simulate e dalla verifica diretta tramite bookmark.

> [!QUESTION]- 5. Perché imporre password corte e "complesse" è controproducente e quali sono le principali regole NIST SP 800-63B?
> Imporre maiuscole, numeri e simboli su password corte crea password difficili da ricordare per l'uomo ma facili per il computer, e riduce lo spazio di ricerca nel brute-force (ad esempio, su 3 caratteri alfanumerici l'obbligo di avere almeno una lettera e un numero riduce le combinazioni da $42.875$ a $26.250$, ovvero del 40%). Le regole NIST privilegiano la **lunghezza** (minimo 8, fino a 64 caratteri, ammettendo spazi e simboli), vietano il cambio periodico forzato e le domande di recupero, consentono il copia-incolla, raccomandano la 2FA tramite app e l'archiviazione lato server con `hash + salt + iterazioni`.

> [!QUESTION]- 6. Come funziona la 2FA basata su TOTP, quali attacchi può subire la 2FA e perché le Passkey sono più sicure?
> Nel **TOTP**, client e server condividono una *Secret Key* tramite QR code e calcolano ogni 30 secondi lo stesso codice a 6 cifre a partire da `Secret Key + Timestamp`. La 2FA può subire attacchi di **SIM Swapping** (se basata su SMS) o **MFA Fatigue** (invio ossessivo di notifiche push). Le **Passkey** (FIDO2/WebAuthn) usano la crittografia asimmetrica: la chiave privata resta sul dispositivo protetta da biometria/PIN e sul server viene salvata solo la chiave pubblica, eliminando password da rubare e resistendo al phishing.

## Modulo 9 — Privacy e Diritti Online

> [!TIP] Riferimento
> Appunti completi: [[Privacy_e_Diritti_Online]] (6 domande)

> [!QUESTION]- 1. Qual è la differenza concettuale tra Sicurezza, Privacy e Reputazione Online?
> La **sicurezza** riguarda ciò che viene fatto *contro* la volontà dell'utente; la **privacy** riguarda azioni che *eludono* la volontà dell'utente; la **reputazione online** riguarda ciò che accade secondo una volontà *involontaria* dell'utente (mentre se è guidata da volontà volontaria costituisce *branding*).

> [!QUESTION]- 2. In che modo uno smartphone può rivelare la posizione e le abitudini dell'utente anche senza essere connesso a una rete Wi-Fi o tramite foto?
> Quando il Wi-Fi è attivo, lo smartphone trasmette periodicamente **probe request** contenenti gli SSID delle reti conosciute (casa, lavoro, palestra), che possono essere intercettati e incrociati con database di *wardriving* (come WiGLE) per localizzare l'abitazione. Inoltre, sistemi indoor **IEEE 802.11az** localizzano il dispositivo al chiuso con precisione centimetrica, mentre le foto scattate con geolocalizzazione attiva salvano le coordinate GPS esatte nei metadati **EXIF**.

> [!QUESTION]- 3. Cosa sono i "punti di interscambio" nel tracciamento indoor e cosa dimostra lo studio di Latanya Sweeney sull'anonimato?
> I **punti di interscambio** sono momenti in cui un dato teoricamente anonimo viene correlato a un evento identificativo reale (es. pagare alla cassa con carta di credito mentre una sonda Wi-Fi rileva il dispositivo davanti alla cassa), rompendo l'anonimato. Allo stesso modo, lo studio di **Sweeney** dimostra che l'anonimato assoluto di fatto non esiste: incrociando dataset diversi, l'**87%** della popolazione USA è identificabile univocamente con soli tre dati (**CAP, data di nascita e sesso**).

> [!QUESTION]- 4. Come funzionano i Third-Party Cookies e quali obblighi impone il Provvedimento 231/2021 del Garante Privacy?
> Poiché HTTP è *stateless*, i cookie mantengono lo stato della sessione. I **Third-Party Cookies** sono impostati da domini terzi (es. reti pubblicitarie incorporate in più siti) che riescono così a tracciare la navigazione dell'utente attraverso siti diversi. Il Provvedimento n. 231/2021 del Garante (esteso anche al *fingerprinting*) impone informative chiare, la possibilità di rifiutare i cookie non tecnici con un solo click, il divieto di silenzio-assenso e di *"cookie wall"*.

> [!QUESTION]- 5. Cos'è il Browser Fingerprinting e perché i Dark Patterns compromettono la validità del consenso?
> Il **Browser Fingerprinting** identifica univocamente un utente senza ricorrere ai cookie, aggregando attributi tecnici del browser come User Agent, risoluzione schermo, font, plugin, fuso orario e lingua. I **Dark Patterns** compromettono il consenso libero poiché manipolano l'interfaccia (colori asimmetrici, link nascosti, caselle preselezionate, assenza del tasto "Rifiuta" al primo livello) portando solo il $2{,}18\%$ degli utenti a raggiungere il rifiuto effettivo.

> [!QUESTION]- 6. Cosa comporta tecnicamente la deindicizzazione su Google rispetto al diritto all'oblio e quali sono le principali contromisure anti-tracciamento?
> La rimozione dai risultati di ricerca di Google nasconde i link dalle ricerche effettuate sul motore, ma **non cancella i dati originali** dal sito web sorgente. Le principali contromisure per mitigare il tracciamento online includono il blocco dei cookie di terze parti e dei tracker (es. uBlock Origin, Privacy Badger), l'uso di motori di ricerca privati (DuckDuckGo), la rimozione dei metadati EXIF, la protezione della webcam e l'uso di distribuzioni live basate su **Tor** come **Tails**.

## Modulo 10 — Chi Sono i Cattivi

> [!TIP] Riferimento
> Appunti completi: [[Chi_Sono_i_Cattivi]] (6 domande)

> [!QUESTION]- 1. Qual è la differenza tra attaccanti Influence-oriented e Resource-oriented nello scenario dei rischi emergenti?
> Gli attaccanti **Influence-oriented** (agenzie governative e hacktivisti) agiscono per motivi politici, diplomatici, etici o ideologici, conducendo attacchi ad alta complessità ma con frequenza relativamente bassa ($< 1/10$). Gli attaccanti **Resource-oriented** (crimine organizzato e spionaggio industriale) agiscono per profitto economico o vantaggio competitivo, con una frequenza molto più elevata ($> 1/5$) attraverso attacchi mirati o campagne massive "a strascico".

> [!QUESTION]- 2. Cosa si intende per Crime-as-a-Service e cosa sono i "Fullz"?
> Il **Crime-as-a-Service** è il modello in cui criminali "per conto terzi" non eseguono direttamente gli attacchi, ma vendono o noleggiano ad altri criminali gli strumenti per attaccare (es. servizi di botnet DDoS con pacchetti e pannelli web). I **Fullz** sono pacchetti completi di dati personali, bancari, fiscali e medici di una persona venduti nei mercati neri per compiere furti di identità, frodi finanziarie e *account takeover*.

> [!QUESTION]- 3. Cos'è il Breakout Time degli attaccanti e quali errori di OPSEC ne consentono l'identificazione?
> È il tempo medio necessario a un attaccante per passare dal primo punto di ingresso (es. apertura di una mail di phishing) al controllo amministrativo della rete: varia dai $19$ minuti degli attaccanti russi alle circa $2$-$5$ ore di nordcoreani, cinesi e iraniani, fino a quasi $10$ ore per i cybercriminali orientati al profitto. Anche i professionisti vengono scoperti per errori di **OPSEC** (*Operational Security*), come la scarsa compartimentazione delle identità, tracce non cancellate, errori linguistici, gestione tracciabile dei flussi di denaro, fretta e desiderio di riconoscimento.

> [!QUESTION]- 4. Perché è errato chiedersi "Perché dovrebbero attaccare proprio me?" e qual è la domanda corretta?
> La "sindrome del non essere un bersaglio" ignora che ogni utente possiede dati di valore personale (passibili di riscatto) e che il proprio dispositivo può essere compromesso come **"sponda"** per attaccare un'azienda o altri obiettivi senza far riconoscere l'attaccante. La domanda corretta da porsi è: *"Tramite me a cosa possono accedere, chi possono attaccare?"*.

> [!QUESTION]- 5. Quali sono le 5 fasi della dinamica criminale secondo Marco Strano e qual è il punto chiave per la difesa?
> Le cinque fasi sono: 1) Pulsione/motivazione; 2) Fantasia criminale; 3) **Anticipazione mentale degli effetti dell'azione** (bilancio tra PRO e CONTRO); 4) Eventuale progettazione del crimine; 5) Eventuale esecuzione. Il **punto chiave su cui agire per difendersi** è la **Fase 3**, poiché rafforzando la percezione del rischio di essere scoperti, la paura della sanzione e l'empatia verso la vittima si può bloccare il passaggio all'azione.

> [!QUESTION]- 6. In che modo l'intermediazione tecnologica modifica la dinamica criminale e perché crea confusione sulla pirateria digitale?
> L'intermediazione tecnologica elimina il contatto fisico tra autore, vittima e oggetto del reato: ciò riduce l'empatia, accelera il gesto e comprime la Fase 3 di analisi dei pro e dei contro (favorendo anche l'odio online e un falso senso di impunità). Inoltre, poiché l'oggetto digitale è **non rivale**, **non esclusivo** e ha **costo marginale zero**, viene spesso confuso con un "bene pubblico", portando erroneamente a ritenere lecita la pirateria digitale nonostante resti un reato a tutti gli effetti.

## Modulo 11 — Security Operation e Gestione Incidenti

> [!TIP] Riferimento
> Appunti completi: [[Security_Operation_e_Gestione_Incidenti]] (6 domande)

> [!QUESTION]- 1. Qual è la differenza tra IDS e IPS e qual è il limite principale dei soli IDS?
> Un **IDS** (NIDS o HIDS) rileva passivamente attività anomale o firme di attacco generando solo *log* e *alert*, senza poter fermare l'intrusione (come un guardiano che suona l'allarme ma lascia entrare il ladro). Un **IPS** (NIPS, HIPS, WIPS, NBA) unisce al rilevamento la capacità di **prevenzione attiva** in tempo reale, bloccando porte o indirizzi MAC, terminando processi o isolando il traffico su VLAN dedicate.

> [!QUESTION]- 2. Come funziona un NIDS a tre livelli e quali sono le modalità di cattura del traffico?
> Un **NIDS** (come Snort o Suricata) cattura il traffico di rete tramite scheda in **Promiscuous Mode** o collegandosi a una porta di **mirroring** dello switch. Elabora i pacchetti su tre livelli: **1. Filtro** (selezione traffico tramite regole/campionamento), **2. Analizzatore** (*pattern matching* o analisi statistica rispetto a una baseline), **3. Modulo di segnalazione** (*logging* e *alerting*).

> [!QUESTION]- 3. Cos'è un SIEM e quali sfide pone la gestione centralizzata dei log?
> Un **SIEM** (es. Wazuh) integra IPS, gestione centralizzata dei log e logica di correlazione per offrire aggregazione dati, *alerting*, *dashboard*, supporto alla *compliance*, *retention* e analisi forense. La gestione dei log richiede sincronizzazione accurata tramite **timestamp**, protezione dei log dagli attaccanti, rispetto della privacy degli utenti e definizione di una *baseline* di normalità.

> [!QUESTION]- 4. Quali sono le 6 fasi della gestione di un incidente e chi compone l'Incident Response Team (IRT)?
> Le 6 fasi sono: **1. Preparazione**, **2. Identificazione**, **3. Contenimento** (*Damage Control*), **4. Risanamento** (eliminazione cauta della minaccia), **5. Ripristino** in produzione e **6. Follow-up** (analisi e lezioni apprese). L'IRT è multidisciplinare e include *IT & Security*, *Consulenti esterni*, *Executive Management*, *Compliance/Legal* (per l'obbligo GDPR di notifica entro **72 ore**), *Business Operations*, *Human Resources*, *Public Relations* e *Vendors/ISP*.

> [!QUESTION]- 5. Qual è la differenza tra Honeypot, Sandbox e Canary nella difesa attiva?
> Sono tutti strumenti di difesa attiva **legali** (a differenza del contrattacco, che è illegale): l'**Honeypot** (es. Portspoof) è un ambiente trappola isolato che attira, distrae e permette di studiare l'attaccante; la **Sandbox** è un ambiente isolato dove eseguire allegati o link sospetti per osservarne il comportamento; il **Canary** (es. OpenCanary) è un'esca semplice che non fa analisi ma genera immediatamente un allarme se compromessa.

> [!QUESTION]- 6. Cosa si intende per Catena di Custodia nella Digital Forensics e quali sono i tre livelli di estrazione da smartphone?
> La **Catena di Custodia** è il processo (raccolta, gestione, conservazione) e il relativo registro che traccia tutti i soggetti entrati in contatto con la prova digitale per garantirne l'integrità legale, evitando contaminazioni (es. mettendo gli smartphone in **modalità aereo** anziché spegnerli). I tre livelli di estrazione mobile sono: **Logical** (SMS, contatti, call log, media, dati app), **File System** (aggiunge file e file nascosti) e **Physical** (aggiunge i **dati cancellati**).

## Modulo 12 — Sicurezza del Software

> [!TIP] Riferimento
> Appunti completi: [[Sicurezza_del_Software]] (6 domande)

> [!QUESTION]- 1. Qual è la differenza tra XSS (Cross-Site Scripting) e CSRF (Cross-Site Request Forgery)?
> Nell'**XSS** l'applicazione emette output HTML non verificato contenente input client, permettendo l'esecuzione di codice attivo (es. JavaScript) nel browser della vittima per rubare cookie di sessione o manipolare la pagina (si sfrutta la fiducia dell'utente verso il sito). Nel **CSRF** il server si fida ciecamente delle richieste inviate dal browser già autenticato tramite cookie di sessione, permettendo all'attaccante di far eseguire alla vittima azioni amministrative o di modifica a sua insaputa tramite link o form malevoli.

> [!QUESTION]- 2. Cosa mostra l'analisi dei costi e dell'origine dei difetti nel ciclo di vita del software (SDLC) e cosa significa Security by Design?
> Il 64% dei difetti nasce nella fase di analisi dei requisiti e design (36% in implementazione), mentre il costo relativo di correzione passa da $1\times$ in Design a $6{,}5\times$ in Implementation, $15\times$ in Testing e $100\times$ in Maintenance. **Security by Design** (richiesta anche dal GDPR) significa integrare la sicurezza fin dall'inizio in tutto il ciclo di vita del progetto anziché aggiungerla alla fine come componente separato.

> [!QUESTION]- 3. Come funziona un attacco di SQL Injection e perché il principio dei minimi privilegi limita i danni?
> La **SQL Injection** avviene quando l'input dell'utente viene concatenato direttamente nella query SQL senza validazione o parametrizzazione, consentendo di alterarne la logica (es. tramite `'`, `--` o probing booleano `AND 1=1`) fino a eseguire comandi arbitrari come `DROP TABLE`. Applicando il principio dei **minimi privilegi**, l'applicazione si connette al database con un'utenza priva di permessi superflui (es. senza diritti di `DROP` o di amministrazione), contenendo l'impatto dell'eventuale injection.

> [!QUESTION]- 4. Cos'è la Dependency Confusion e qual è il ruolo dello SBOM nella sicurezza delle librerie?
> Secondo OWASP, circa l'80% di un'applicazione moderna è composto da librerie di terze parti. Lo **SBOM** (*Software Bill of Materials*) è l'inventario completo a cascata di tutte le librerie e dipendenze incluse nel software. La **Dependency Confusion** (dimostrata su PayPal via `npm`) sfrutta il fatto che un gestore di pacchetti, trovando su un repository pubblico esterno un pacchetto malevolo con lo stesso nome di un pacchetto interno ma con numero di versione superiore (es. `9000.0.0`), scarica ed esegue quello esterno.

> [!QUESTION]- 5. Quali sono le 7 fasi del Patch Management e come si risponde alla domanda "To patch or not to patch?"?
> Le 7 fasi sono: 1. Baseline definition, 2. Test Environments, 3. Backout Plans, 4. Patch collection and evaluation, 5. Consolidation, 6. Deployment, 7. Reporting. La decisione di applicare una patch si prende confrontando il rischio operativo introdotto dalla patch stessa (es. fermo sistema o regressioni) con il rischio derivante dalla vulnerabilità che la patch corregge.

> [!QUESTION]- 6. Perché l'uso degli Agenti AI aggrava il problema dei privilegi eccessivi e quali limiti ha l'AI nell'audit del codice?
> Nelle aziende circa il 96% dei permessi resta inutilizzato; gli **Agenti AI** ereditano tali permessi dormienti in modo non deterministico, creando gravi rischi di sicurezza e responsabilità in caso di azioni dannose. Nell'audit del codice, l'AI individua rapidamente vulnerabilità nei sorgenti (utile soprattutto per l'Open Source), ma soffre di **allucinazioni** richiedendo verifica umana e può essere usata anche dagli attaccanti per generare exploit più velocemente.

## Modulo 13 — Sicurezza Fisica

> [!TIP] Riferimento
> Appunti completi: [[Sicurezza_Fisica]] (5 domande)

> [!QUESTION]- 1. Perché la sicurezza fisica è considerata un prerequisito per l'efficacia delle protezioni logiche?
> Perché la maggior parte delle protezioni logiche fallisce o si indebolisce se un attaccante riesce ad ottenere l'accesso fisico ai dispositivi. Per garantire la disponibilità e la protezione del dato è quindi indispensabile proteggere anche l'hardware fisico che lo contiene o lo trasporta.

> [!QUESTION]- 2. Quali sono le principali misure di sicurezza fisica per proteggere locali, rack e infrastrutture aziendali?
> Occorre adottare un controllo degli accessi stratificato su più livelli (chiavi, badge in vista, sistemi biometrici) sia per i locali aziendali sia per le sale server e gli armadi rack, prevenire il *Dumpster Diving*, proteggere gli armadi stradali contenenti fibre e linee telefoniche evitandone l'esposizione in zone di passaggio, e predisporre protezioni contro fuoco, calore, acqua, sbalzi di corrente elettrica e adeguata ventilazione/condizionamento (**HVAC**).

> [!QUESTION]- 3. Quali rischi riguardano la Supply Chain hardware e le riparazioni dei dispositivi?
> Lungo la *Supply Chain* è possibile impiantare chip spia direttamente nell'hardware prima che raggiunga l'acquirente finale (anche con costi ridotti intorno ai $200\$$), motivo per cui enti pubblici e grandi aziende devono verificare l'affidabilità dei fornitori. Analogamente, durante le riparazioni presso centri non fidati possono essere installati componenti manomessi, come schermi touchscreen di ricambio in grado di prendere il controllo dello smartphone.

> [!QUESTION]- 4. Come è possibile estrarre le password Wi-Fi salvate su un computer a cui si ha accesso fisico?
> Avendo accesso fisico a una sessione sbloccata su Windows si possono eseguire i comandi `netsh wlan show profile` e `netsh wlan show profile name="XXXXXXXX" key=clear`, mentre su macOS è possibile utilizzare il comando `security find-generic-password -wa XXXXX`.

> [!QUESTION]- 5. Confronta il funzionamento di USB Rubber Ducky, USBKILL e O.MG Cable.
> La **USB Rubber Ducky** emula una tastiera ed esegue script automatici con i privilegi dell'utente collegato per esfiltrare password e dati in circa 15 secondi. **USBKILL** sfrutta scariche ad alta tensione per distruggere fisicamente i circuiti della macchina. L'**O.MG Cable** è un cavo di ricarica con modulo Wi-Fi integrato che consente a un host remoto di prendere il controllo del dispositivo mentre è in carica, sfruttando la distrazione dell'utente che accetta la connessione dati.

## Modulo 14 — IoT e Sicurezza

> [!TIP] Riferimento
> Appunti completi: [[IoT_e_Sicurezza]] (5 domande)

> [!QUESTION]- 1. Quali sono le differenze principali tra la sicurezza in ambito IT e in ambito OT/IoT in termini di priorità e ciclo di vita?
> Nel mondo IT la priorità della triade CIA è **Confidentiality, Integrity, Availability** (protezione dei dati), mentre nel mondo OT/IoT si ribalta in **Availability, Integrity, Confidentiality** (protezione dei processi, che devono rimanere disponibili e non tollerano fermi). Inoltre, i sistemi IT hanno cicli di vita hardware di $3\text{-}5$ anni con aggiornamenti frequenti e protocolli standard, mentre i sistemi OT/IoT usano hardware/OS custom o protocolli proprietari con cicli di vita di $15\text{-}25$ anni, dove gli aggiornamenti sono difficili e spesso sostituiti dal ricambio fisico.

> [!QUESTION]- 2. Perché i dispositivi IoT consumer sono spesso vulnerabili e in che modo vengono sfruttati da botnet come Mirai?
> I dispositivi IoT consumer hanno margini di profitto bassissimi ($1\text{-}2\%$), vengono spesso realizzati da aziende prive di cultura della sicurezza e riutilizzano librerie condivise di terze parti (es. stack TCP/IP Treck) difficili da aggiornare. Inoltre, mantengono quasi sempre **credenziali di default** (`admin:admin`, `root`, `123456`) mai modificate dall'utente. Malware come **Mirai** scansionano la rete alla ricerca di queste credenziali (o *0-day* non patchabili) per arruolare milioni di dispositivi in botnet capaci di generare enormi attacchi **DDoS**.

> [!QUESTION]- 3. Che cosa sono Stuxnet, Sandworm e Pipedream e cosa dimostrano rispetto ai sistemi Cyber-Fisici?
> Dimostrano che un attacco informatico ai sistemi **CPS** (*Cyber Physical Systems*) e **SCADA-PLC** può causare distruzione fisica e blocchi di infrastrutture critiche. **Stuxnet** (2010, diffuso via USB) ha danneggiato fisicamente le centrifughe nucleari iraniane alterando i PLC; **Sandworm** ha colpito reti energetiche provocando blackout; **Pipedream** è un toolkit versatile mirato a PLC (specialmente Siemens) in impianti energetici, raffinerie e oleodotti.

> [!QUESTION]- 4. Come viene strutturata la difesa di una rete industriale OT rispetto a una rete tradizionale?
> La rete viene segmentata in livelli separati da firewall (Office Network, Plant DMZ, SCADA/DCS Network, Control Network con PLC e Fieldbus). Poiché i dispositivi OT hanno comportamenti stabili e ripetitivi ma non supportano agenti invasivi o fermi macchina, si applicano il **whitelisting dei comportamenti** e il monitoraggio passivo del traffico di controllo tramite porte **SPAN** collegate a sensori di rete specializzati, in conformità con lo standard **ISA/IEC 62443**.

> [!QUESTION]- 5. Quali sono le vulnerabilità strutturali del CAN Bus nelle autovetture e quali sono i principali vettori di attacco automotive?
> Il **CAN Bus** (1987) collega oltre cento centraline con banda ridotta ($500\text{ Kb/s}$), un meccanismo implicito di fiducia e **traffico non crittografato** per non introdurre latenza su funzioni *real-time* come gli airbag. I principali vettori di attacco includono: accesso fisico via porte diagnostiche (**OBD**) o cablaggi esterni (es. smontando i fari), compromissione remota via Internet/eCall/GPS o portali web del costruttore, app malevole sull'**Infotainment** e **Keyless Signal Extender** radio. L'evoluzione prevede **CAN HG** (con anti-spoofing e IPS integrato), **CAN FD**, **Automotive Ethernet** e l'adozione della **ISO 21434** (*Security by Design*).

## Modulo 15 — AI e Sicurezza Informatica

> [!TIP] Riferimento
> Appunti completi: [[AI_e_Sicurezza_Informatica]] (6 domande)

> [!QUESTION]- 1. Quali sono le tre soluzioni comunemente proposte contro la Prompt Injection che in realtà non funzionano, e perché?
> Non funzionano: (1) l'uso di un **LLM di supervisione**, perché un modello abbastanza potente da rilevare injection sofisticate è anche abbastanza potente da esserne compromesso; (2) il **filtraggio tramite blacklist**, perché gli LLM comprendono centinaia di lingue, codifiche `base64`, cifrari a sostituzione e riformulazioni creative (es. tradurre l'attacco in irlandese aggira i filtri); (3) la **segmentazione dei ruoli** (*system*, *user*, *assistant*), perché nel linguaggio naturale non esiste una separazione netta tra programma e dati.

> [!QUESTION]- 2. Cosa si intende per Excessive Agency (LLM03) e quali lezioni emergono dai recenti incidenti con gli Agenti AI?
> L'*Excessive Agency* è analoga alla violazione del principio del privilegio minimo: quando un LLM o un agente può eseguire azioni dirette con i privilegi dell'utente, le sue allucinazioni diventano azioni concrete e distruttive. I casi reali (come l'agente di coding che ha cancellato database e backup in $9$ secondi o le oltre $18.000$ istanze esposte di OpenClaw) dimostrano i rischi di **agenti in cascata**, **permessi eccessivi in scrittura**, **backup sullo stesso volume della produzione** e *skill* di terze parti malevole.

> [!QUESTION]- 3. Come funziona un sistema RAG e perché è vulnerabile agli attacchi di Vector e Embedding Poisoning (LLM09)?
> In un sistema **RAG**, la domanda dell'utente viene convertita in un *embedding* numerico, cercata in un database vettoriale per recuperare i frammenti più pertinenti e infine passata all'LLM insieme al prompt per generare la risposta. L'attacco sfrutta un'enorme asimmetria: inserire appena **$5$ stringhe** malevole in un database da milioni di voci consente di controllare oltre il **$90\%$** delle risposte dell'LLM, mentre la difesa richiederebbe di verificare milioni di elementi.

> [!QUESTION]- 4. Qual è la differenza tra Adversarial Examples e strumenti difensivi come Nightshade?
> Gli **Adversarial Examples** sfruttano il fatto che il Machine Learning apprende per correlazione (*Learning by Correlation*) e non per causalità: aggiungendo un rumore impercettibile $\epsilon$ a un'immagine si induce il modello a classificarla in modo errato con altissima confidenza (es. panda $\rightarrow$ gibbone). **Nightshade** applica il principio dell'avvelenamento dei dati in chiave difensiva per proteggere le opere degli artisti dallo *scraping* non autorizzato, alterando i meccanismi di riconoscimento del modello anche sulle immagini pulite.

> [!QUESTION]- 5. Come classifica i rischi l'EU AI Act e cosa prevede l'Articolo 50?
> L'EU AI Act divide le tecnologie AI in quattro fasce: **Rischio Inaccettabile** (proibito, es. *social scoring*, riconoscimento emozioni, polizia predittiva su persone), **Rischio Alto** (consentito con valutazione di conformità, vigilanza, documentazione e supervisione umana, es. infrastrutture critiche, HR, elezioni), **Rischio Limitato** (obbligo di trasparenza) e **Rischio Minimo** (nessun obbligo). L'**Articolo 50**, in vigore dal `2/8/2026`, impone di dichiarare sempre l'uso dell'AI (con watermark, metadati firmati o etichette) per chatbot, AI generativa, deepfake e testi informativi privi di revisione umana.

> [!QUESTION]- 6. Cosa regola lo standard ISO/IEC 42001:2023 e quali nuovi problemi giuridici evidenzia la Legge italiana 132/2025?
> Lo standard **ISO/IEC 42001:2023** definisce i requisiti per un **Sistema di Gestione dell'Intelligenza Artificiale (AIMS)** lungo l'intero ciclo di vita del sistema (sicurezza, equità, trasparenza, qualità di dati e sistemi), supportato da **$39$ controlli** nell'Allegato A. La **Legge italiana 132/2025** affronta tra l'altro la sfida della tutela di **stile artistico** e **timbro vocale**, ambiti tradizionalmente non coperti dal diritto d'autore dove oggi è difficile tracciare il confine tra ispirazione e plagio automatizzato.
