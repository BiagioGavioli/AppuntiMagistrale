---
title: Domande e Risposte d'Esame — Sicurezza dei Sistemi Informatici
tags:
  - sicurezza-informatica
  - unife
  - esame
  - domande-esame
  - qa
status: da-studiare
date: 2026-12-30
---

> [!ABSTRACT] Sintesi
> Raccolta completa di **Domande e Risposte (Q&A)** basata sugli argomenti del file `Domande.md` e rigorosamente fondata sui materiali del corso di *Sistemi di Sicurezza Informatica*. Copre tutti i **46 argomenti** suddivisi nei **6 moduli**, formattati come callout collassabili Obsidian (`> [!QUESTION]-`) per facilitare il ripasso attivo prima dell'orale.

## Modulo 1: Crittografia, Autenticazione e Gestione delle Identità

> [!TIP] Riferimenti nel vault
> Approfondimenti completi in [[Crittografia]] e [[Autenticazione_e_Autorizzazione]].

> [!QUESTION]- 1. Firma digitale: cos'è, come funziona e quali garanzie offre?
> La **firma digitale** utilizza crittografia asimmetrica, certificati digitali e funzioni di hash per firmare un documento garantendone autenticità, integrità e non ripudio:
> - **Generazione (mittente):** il documento non viene cifrato; si calcola l'**hash** del documento e lo si cifra con la **chiave privata** del mittente (custodita su un dispositivo sicuro, es. smart card, chiavetta USB o telefono protetto da PIN).
> - **Verifica (destinatario):** il destinatario decifra l'hash firmato usando la **chiave pubblica** del mittente (verificandone l'**identità**) e lo confronta con l'hash ricalcolato localmente sul documento ricevuto; se coincidono, è garantita l'**integrità**.
> - **Non ripudio e valore temporale:** la firma digitale vale come **non ripudio** (con le necessarie cautele giuridiche su volontà, consapevolezza, sintassi, semantica, identificazione, tempo e luogo). Per associare una data certa con valore legale, non potendosi fidare dell'orologio del PC locale, si utilizza il **Time Stamp Protocol** tramite una *Time Stamping Authority* (TSA).

> [!QUESTION]- 2. Principio di Kerckhoffs: enunciato e significato nella crittografia moderna
> Formulato da Auguste Kerckhoffs (*La cryptographie militaire*, 1883), afferma che: *"La sicurezza di un sistema crittografico è basata esclusivamente sulla conoscenza della chiave; in pratica si presuppone noto a priori l'algoritmo di cifratura e decifrazione."*
> - L'algoritmo non deve richiedere segretezza e non deve rappresentare un problema se cade nelle mani del nemico.
> - È l'esatto contrario della **Security by Obscurity**: la segretezza risiede unicamente nella **chiave** (es. chiavi simmetriche da 192–256 bit o asimmetriche da almeno 2048 bit per resistere ad attacchi *brute force* di complessità $2^N$).

> [!QUESTION]- 3. Tecniche biometriche e autenticazione: fattori, FAR/FRR e criticità
> L'autenticazione può basarsi su 1, 2 o 3 fattori indipendenti: **qualcosa che so** (password, PIN), **qualcosa che ho** (token, smartphone, bancomat) e **qualcosa che sono** (**biometria**: impronta digitale, retina, vene della mano, voce).
> - **Metriche di affidabilità:**
>   - **FAR (*False Acceptance Rate*):** tasso di falsi positivi (accesso consentito a un impostore → compromette la sicurezza).
>   - **FRR (*False Rejection Rate*):** tasso di falsi negativi (accesso negato a un utente legittimo → compromette l'usabilità).
>   - Esiste un **trade-off** intrinseco: rendere il sensore più restrittivo per ridurre il FAR fa aumentare il FRR; entrambi migliorano solo aumentando i costi dei sensori.
> - **Criticità strutturali:** le caratteristiche biologiche sono instabili (ferite, raffreddore, alcol), espongono l'incolumità fisica del soggetto, sono facili da copiare (es. impronta ricavata da fotografia dal Chaos Computer Club) e **non sono revocabili** né sostituibili in caso di furto del database dal server (*"abbiamo solo 10 dita"*).

> [!QUESTION]- 4. Funzioni hash: proprietà, applicazioni, salting e algoritmi per password
> Una **funzione di hash crittografica** trasforma un testo di lunghezza arbitraria in una stringa di lunghezza fissa (*message digest*).
> - **Proprietà fondamentali:** algoritmo **unidirezionale** (non reversibile), **basso costo computazionale**, **effetto valanga** (una piccola variazione dell'input produce un output non correlabile), **assenza di collisioni** (due input diversi non devono produrre lo stesso hash; per il paradosso del compleanno un hash a $N$ bit è sicuro circa fino a $2^{N/2}$ messaggi) e distribuzione uniforme.
> - **Applicazioni:** verifica dell'integrità dei file/messaggi e salvataggio sicuro delle password lato server (senza memorizzarle in chiaro).
> - **Difesa da Rainbow Table e GPU:** contro gli attacchi a dizionario e le *rainbow table* si aggiunge un **salt** (stringa casuale univoca per ogni password). Poiché algoritmi veloci come MD5 o SHA-\* sono comunque attaccabili con hardware moderno, per le password si usano algoritmi lenti e progressivi come **bcrypt**, **scrypt** o **Argon2**, che richiedono migliaia di iterazioni rallentando esponenzialmente il cracking.

> [!QUESTION]- 5. Certificato digitale: cos'è, struttura, PKI e motivi di revoca
> Il **certificato digitale** è l'attestato che associa la **chiave pubblica** di un soggetto alla sua identità fisica o digitale (unendo mondo online e offline).
> - **Campi principali:** soggetto, chiave pubblica, nome dell'autorità emittente, periodo di validità e **firma digitale dell'autorità emittente** (più campi opzionali come scopi d'uso e nomi alternativi).
> - **Architettura PKI (*Public Key Infrastructure*):**
>   - **RA (*Registration Authority*):** identifica il soggetto e autorizza l'emissione.
>   - **CA (*Certification Authority*):** genera e firma il certificato (es. DigiCert o il servizio gratuito *Let's Encrypt*).
>   - **VA (*Validation Authority*):** verifica la validità del certificato su richiesta del client.
> - **Motivi di revoca anticipata:** cessazione dell'azienda, compromissione della chiave privata, perdita della passphrase associata alla chiave privata, modifica delle informazioni contenute nel certificato.

> [!QUESTION]- 6. Steganografia: definizione, tecniche moderne e document fingerprinting
> La **steganografia** è la "crittografia nascosta": a differenza della cifratura (dove è evidente che esista un messaggio cifrato), il suo obiettivo è **nascondere l'esistenza stessa della comunicazione**.
> - **Tecniche su media digitali:** si applica a immagini, audio, video e PDF (es. con strumenti come *OpenStego* o *OpenPuff*), modificando in modo impercettibile i bit meno significativi dei colori. È possibile cifrare i dati prima di nasconderli o lavorare a più livelli.
> - **Document fingerprinting (watermarking nascosto):** tecnica usata per inserire impronte invisibili nei documenti così da risalire all'origine di eventuali fughe di notizie, ad esempio tramite **spazi a lunghezza zero** (*zero-width characters*), sostituzione di caratteri con **omoglifi di alfabeti non latini** o minime perturbazioni tipografiche.

## Modulo 2: Protezione delle Reti, Protocolli e Difesa Perimetrale

> [!TIP] Riferimenti nel vault
> Approfondimenti completi in [[Protezione_Reti]] e [[Attacchi]].

> [!QUESTION]- 1. DHCP: funzione e attacchi principali
> Il **DHCP** (*Dynamic Host Configuration Protocol*) assegna dinamicamente ai client configurazioni di rete essenziali (indirizzo IP, subnet mask, default gateway, server DNS).
> - **Debolezza:** è un protocollo **non autenticato**, facilmente attaccabile soprattutto da un **insider** sulla rete locale.
> - **Attacchi principali:**
>   - **DHCP Shadow Server (Rogue DHCP):** un attaccante attiva un server DHCP malevolo che risponde prima di quello legittimo per causare un **DoS** oppure per configurare un **Man-in-the-Middle (MitM)** distribuendo un *default gateway* e un *DNS* controllati dall'attaccante.
>   - **Esaurimento delle risorse (DHCP Starvation):** un client malevolo invia richieste continue cambiando ogni volta il proprio MAC address per esaurire il pool di IP disponibili sul server legittimo.
>   - **Accesso non autorizzato:** qualsiasi dispositivo estraneo collegato alla rete può ottenere un IP valido se non controllato (es. con 802.1X).

> [!QUESTION]- 2. ICMP: funzione e attacchi principali
> **ICMP** (*Internet Control and Management Protocol*) è il protocollo di servizio per diagnostica e controllo degli errori nella rete IP (es. messaggi *Echo Request/Reply* usati dal comando `ping`).
> - **Debolezza:** è completamente privo di autenticazione e di stato ("storia").
> - **Attacchi principali:**
>   - **Ricognizione:** scansione della rete per individuare gli host attivi.
>   - **Ping Flood:** inondazione del target con pacchetti ICMP (`ping -f`) abbinata a **IP spoofing**.
>   - **Smurf Attack (riflesso):** l'attaccante invia un pacchetto `ping` con IP sorgente falsificato (quello della vittima) verso l'indirizzo di **broadcast** di una rete (es. `10.255.255.255`), provocando risposte multiple da tutti gli host verso la vittima.
>   - **Risposte non richieste:** un firewall *stateful* blocca risposte a ping per cui non esiste una richiesta precedente nella tabella di stato.

> [!QUESTION]- 3. IEEE 802.1X: architettura, ruoli ed EAP/EAPOL
> **IEEE 802.1X** è lo standard per il controllo degli accessi alla rete a livello di porta (*Port-Based Network Access Control*), operante a **livello 2 (MAC)**: prima di consentire il traffico, richiede l'autenticazione del dispositivo.
> - **Attori:** **Supplicant** (client), **Authenticator** (switch o Access Point) e **Authentication Server** (tipicamente **RADIUS** integrato con *Active Directory*, che gestisce AAA: *Authentication, Authorization, Accounting*).
> - **EAP ed EAPOL:** **EAP** (*Extensible Authentication Protocol*) è il framework di scambio messaggi, incapsulato su LAN tramite **EAPOL** (*EAP over LAN*). I metodi principali sono **EAP-MD5** (debole, solo LAN), **EAP-TLS** (mutua autenticazione con certificati digitali) ed **EAP-TTLS** (il server si autentica con certificato, il client con username/password).

> [!QUESTION]- 4. ARP spoofing: funzionamento e caratteristiche dell'attacco
> Il protocollo ARP associa un indirizzo IP a un indirizzo MAC sulla rete locale ed è privo di autenticazione.
> - **Meccanismo:** l'attaccante (che deve trovarsi fisicamente o logicamente sulla **stessa rete local/MAC**) risponde alle *ARP request* inviando il proprio MAC address sia al client sia al *default gateway*.
> - **Effetto:** avvelena le tabelle di cache ARP di entrambi inserendosi in mezzo come **Man-in-the-Middle (MitM)** per intercettare o modificare tutto il traffico (o anche solo in una direzione). Per non farsi scoprire al termine dell'attacco, l'attaccante deve ripristinare i MAC corretti tramite **Gratuitous ARP**.

> [!QUESTION]- 5. IDS e IPS: differenze, funzionamento e integrazione SIEM
> - **IDS (*Intrusion Detection System*):** sistema passivo di monitoraggio che analizza il traffico (es. NIDS come **Snort** o **Suricata** su scheda in *Promiscuous Mode* o porta *SPAN/mirroring* dello switch) usando *pattern matching* o analisi comportamentale per generare **alert e log**.
> - **IPS (*Intrusion Prevention System*):** evolve l'IDS posizionandosi *in-line* per **agire attivamente** in tempo reale (chiudere porte su apparati, bloccare MAC address, terminare processi o spostare traffico su VLAN isolate).
> - **SIEM (*Security Information & Event Management*):** piattaforme come **Wazuh** o **Splunk** che uniscono le capacità di IPS, raccolta centralizzata dei log (con **timestamp** sincronizzati e *baseline* di normalità), correlazione, alerting, compliance e analisi forense (spesso potenziate da algoritmi di AI/ML).

> [!QUESTION]- 6. Gestione accesso alle reti Wi-Fi: evoluzione da WEP a WPA3
> La protezione delle reti wireless si è evoluta per superare le debolezze crittografiche:
> - **WEP:** obsoleto e insicuro, da evitare assolutamente.
> - **WPA / WPA2 (IEEE 802.11i):** standard diffuso in due modalità: **WPA-Personal (PSK)** con chiave condivisa a 256 bit da passphrase (per reti domestiche) e **WPA-Enterprise (802.1X)** con server RADIUS (per aziende).
> - **WPA3 (dal 2018):** introduce chiavi a 128 bit (Personal) e 192 bit (Enterprise), **gestione dinamica delle password** (rende inutili gli attacchi di decifratura offline su traffico catturato) e onboarding semplificato via QR code per dispositivi senza schermo. Tuttavia, l'adozione sulle reti consumer resta ancora molto bassa (sotto il 4% nel 2026).

> [!QUESTION]- 7. Rogue Access Point: cos'è e come viene usato (es. WiFi Pineapple)
> Un **Rogue Access Point** è un Access Point non autorizzato installato su una rete aziendale oppure un finto AP predisposto da un attaccante per intercettare il traffico degli utenti (es. in luoghi pubblici o vicino all'azienda).
> - **Esempio pratico:** dispositivi come **WiFi Pineapple** (hardware da 100–200$ basato su Linux embedded e software *Wifiphisher*) creano una doppia rete wireless già configurata per condurre attacchi **Man-in-the-Middle**, catturare credenziali o dirottare la navigazione delle vittime che si connettono automaticamente.

> [!QUESTION]- 8. VPN: scopo, topologie e funzionamento di IPsec
> Una **VPN** (*Virtual Private Network*) crea un tunnel privato e cifrato attraverso una rete pubblica insicura (Internet), garantendo confidenzialità, integrità e autenticazione.
> - **Topologie:** **Client-to-Site** (lavoratore remoto verso rete aziendale) e **Site-to-Site** (interconnessione permanente tra due sedi).
> - **IPsec:** opera a livello di rete (IP) negoziando chiavi e *Security Association* tramite **ISAKMP/Oakley**, identificando la connessione con lo **SPI** (*Security Parameter Index*). Supporta due protocolli (**AH**, solo autenticazione dell'header; **ESP**, cifratura + autenticazione del pacchetto) e due modalità: **Transport Mode** (protegge solo il payload) e **Tunnel Mode** (incapsula e cifra l'intero pacchetto IP originale dentro un nuovo pacchetto IP).

> [!QUESTION]- 9. Canary e Honeypot: difesa attiva vs contrattacco
> Sono strumenti **legali di difesa attiva** (a differenza del contrattacco attivo, che è illegale):
> - **Honeypot:** "vaso di miele" isolato che simula un ambiente di produzione reale ma innocuo per attirare gli attaccanti, distrarli e studiare le loro tecniche (es. caselle trappola per spam, oppure **Portspoof**, che simula tutte le 65.535 porte aperte per neutralizzare Nmap e analizzare lo scan).
> - **Canary:** appliance o file esca semplici (es. *OpenCanary*) ispirati ai canarini nelle miniere: **non svolgono analisi**, ma fanno scattare immediatamente un **allarme** non appena vengono toccati o compromessi. Sono molto più facili da gestire rispetto a un honeypot completo.

> [!QUESTION]- 10. Firewall: tipologie (Stateless, Stateful, Proxy) e DMZ
> Il firewall controlla il traffico tra reti con diverso livello di fiducia (spesso isolando i server esposti in una **DMZ** – *Demilitarized Zone*):
> - **Stateless Firewall (Packet Filter):** analizza ogni singolo pacchetto isolatamente in base a IP sorgente/destinazione, porte e protocollo. Limiti: fatica a capire la direzione del colloquio, non gestisce bene i frammenti IP (privi di porte) né protocolli che negoziano porte dinamiche come FTP.
> - **Stateful Firewall:** mantiene una **tabella di stato** in memoria per analizzare i pacchetti nel contesto della sessione attiva, bloccando ad esempio *half-session* malevole o risposte non richieste.
> - **Application Level Gateway (Proxy):** disaccoppia completamente il client dal server (es. *Forward Proxy* con caching e *content filtering* per la navigazione interna, oppure *Reverse Proxy* a protezione dei web server interni).

> [!QUESTION]- 11. DNS cache poisoning e shadow server: meccanismi e mitigazioni
> Il **DNS** nasce senza meccanismi di sicurezza intrinseci ed è critico per il funzionamento di Internet.
> - **DNS Shadow Server:** un server DNS malevolo (spesso imposto tramite DHCP spoofing o compromissione) che fornisce risoluzioni IP-nome false per dirottare la vittima verso siti controllati dall'attaccante (es. phishing).
> - **DNS Cache Poisoning:** l'attaccante inietta record DNS falsi nella cache del resolver o del client — anche inviando risposte anticipate a query non effettuate — per causare DoS o reindirizzare il traffico.
> - **Mitigazioni:** **DNSSEC** (firma digitale dei record DNS, complessa da gestire), **DNS over HTTPS (DoH)**, **DNS over TLS (DoT)** e **Zero Trust DNS (ZTDNS)** lato client.

> [!QUESTION]- 12. Attacco SYN flood: funzionamento sul 3-way handshake e difese
> Il **SYN flood** sfrutta il meccanismo a 3 stati del protocollo TCP (*SYN → SYN/ACK → ACK*):
> - **Meccanismo:** l'attaccante invia un'enorme quantità di pacchetti **SYN** (spesso con IP sorgente spoofato) e **non invia mai l'ACK finale**.
> - **Effetto:** sul server rimangono aperte migliaia di **half-open sessions** che saturano la memoria e le risorse, impedendo ai client legittimi di connettersi (DoS).
> - **Difesa:** impostare dei **timeout** di chiusura per le connessioni pendenti, bilanciando con attenzione: troppo lunghi favoriscono l'attaccante, troppo corti penalizzano i client con connessioni lente.

> [!QUESTION]- 13. Protocollo TCP/IP: caratteristiche, vulnerabilità intrinseche e livelli
> La suite **TCP/IP** nasce tramite RFC per reti affidabili tra enti collaborativi, non per resistere ad attaccanti ostili: occorre distinguere tra bug di implementazione e **debolezze intrinseche** dei protocolli.
> - **Livello IP:** soffre intrinsecamente di **IP Spoofing** (il mittente può falsificare il proprio IP sorgente usando uno stack modificato, base per riflessione e DDoS).
> - **Livello TCP:** è orientato alla connessione (*stateful*) tramite *3-way handshake* (SYN, SYN/ACK, ACK), caratteristica che garantisce affidabilità ma lo espone a esaurimento dello stato (**SYN flood**).
> - **Protocolli di routing (BGP) e applicativi:** BGP è basato sulla fiducia tra operatori (esposto a dirottamenti di rotta); i protocolli applicativi in chiaro (HTTP, FTP) vanno sostituiti con versioni cifrate (HTTPS su TLS, SSH).

> [!QUESTION]- 14. Protocollo UDP: caratteristiche e ruolo negli attacchi DDoS
> **UDP** (*User Datagram Protocol*) è un protocollo di trasporto *connectionless* e *stateless*: invia datagrammi senza eseguire alcun *3-way handshake* iniziale né verificare la ricezione.
> - **Ruolo negli attacchi:** proprio perché non richiede handshake, permette facilmente l'**IP spoofing** negli attacchi **DDoS con riflesso e amplificazione**. L'attaccante invia piccole richieste spoofate (con l'IP della vittima) a server UDP aperti, che rispondono alla vittima moltiplicando i byte (es. **DNS** $\times 50$, **NTP** $\times 60$, **Memcached** $\times 50.000$).

## Modulo 3: Sicurezza del Software, Applicazioni Web e Ciclo di Vita

> [!TIP] Riferimenti nel vault
> Approfondimenti completi in [[Sicurezza_del_Software]] e [[Privacy_e_Diritti_Online]].

> [!QUESTION]- 1. XSS (Cross-Site Scripting): cos'è, tipologie e prevenzione
> L'**XSS** (CWE-79) si verifica quando un'applicazione web restituisce in output codice HTML/JS non validato contenente input dell'utente, permettendo l'esecuzione di script malevoli nel browser della vittima con l'autorità del server vulnerabile.
> - **Flusso tipico:** l'attaccante induce la vittima a cliccare un link con script malevolo; lo script viene eseguito nel browser della vittima, legge il **cookie di sessione** (`document.cookie`) e lo invia all'attaccante per impersonarla.
> - **Tipologie:** **Reflected / Non persistente** (non serve accesso in scrittura al server, il payload è nel link) e **Stored / Persistente** (il payload è salvato sul server e colpisce tutti i visitatori).
> - **Prevenzione:** non fidarsi mai dell'output generato, applicare sanitizzazione ed encoding contestuale (i semplici filtri a blacklist si aggirano, es. `<scr<script>ipt>`).

> [!QUESTION]- 2. Vulnerabilità: ciclo di vita (grafico), finestra di esposizione e disclosure
> Il **grafico rischio-tempo** (OWASP) mostra l'evoluzione del rischio di una vulnerabilità:
> 1. **Scoperta della vulnerabilità** (il rischio sale bruscamente); se non è nota al vendor è uno **Zero-Day** (*window of exposure* $= \infty$, altissimo valore strategico, specialmente se *zero-click*).
> 2. **Pubblicazione / Notifica al vendor** → rilascio della **patch** (spesso entro 24 ore dalla disclosure, es. caso CVE-2024-27198 dove i primi exploit compaiono entro poche ore dal PoC) → aggiornamento tool di sicurezza (IDS/VA) → **installazione su tutti i sistemi** (momento in cui il rischio si azzera).
> - **Disclosure:** dibattito tra **Full Disclosure** (pubblicazione immediata e totale per forzare i vendor a correggere) e **Responsible/Partial Disclosure** (segnalazione privata preventiva al vendor prima di renderla pubblica). L'AI sta accelerando sia la scoperta di vulnerabilità sia la creazione di exploit e fix.

> [!QUESTION]- 3. OWASP: ruolo, Top 10 / CWE e approccio alla sicurezza nel ciclo di vita
> **OWASP** (*Open Worldwide Application Security Project*) è l'organizzazione di riferimento per la sicurezza delle applicazioni web e, più recentemente, delle applicazioni AI (es. *OWASP Top 10 for LLM Applications*).
> - **Contributi chiave:** catalogazione delle debolezze più diffuse (insieme a **CWE Top 25**, dove dominano XSS, SQL Injection, CSRF, Missing Authorization, Path Traversal e Buffer Overflow), guide di testing (*Testing Guide*), cheat sheet per la difesa (es. prevenzione XSS/SQLi) e analisi dei rischi della **Supply Chain** software (l'80% del codice moderno deriva da librerie di terze parti, rendendo essenziale il tracciamento tramite **SBOM**).
> - **Principio guida:** integrare la sicurezza in tutto il ciclo di sviluppo (*Security by Design* fin dall'analisi dei requisiti, dove nasce il 64% dei difetti, fino a pen-test e code review).

> [!QUESTION]- 4. Schema cookie (classico/funzionali e di terze parti) e normativa
> Poiché **HTTP è stateless**, i web server mantengono lo stato della sessione utente tramite **cookie** (`Set-Cookie` nella risposta, `Cookie` nelle richieste successive).
> - **Categorie principali:** **Session** (cancellati alla chiusura del browser), **Persistent** (fino a scadenza), **Secure** (solo su HTTPS), **Preference/Functionality** (preferenze sito), **Statistics/Performance** e **Third-party**.
> - **Third-Party Cookies (TPC):** impostati da domini terzi inclusi nella pagina (es. `adv.com` dentro `example.com` e `site2.com`), permettono di tracciare la navigazione cross-site dell'utente per profilazione pubblicitaria.
> - **Normativa (Garante Privacy, provv. 231/2021):** linguaggio semplice, possibilità di rifiutare i cookie non tecnici con un clic, divieto di silenzio-assenso e di *cookie wall* rigidi, estensione delle regole anche al *browser fingerprinting*.

> [!QUESTION]- 5. CSRF (Cross-Site Request Forgery): meccanismo e differenza da XSS
> Il **CSRF** (CWE-352) sfrutta la fiducia cieca che un sito web ripone nelle richieste provenienti da un browser in cui l'utente è già autenticato.
> - **Meccanismo:** la vittima è loggata su `example.com` (possiede un cookie di sessione valido); l'attaccante la induce a visitare un sito malevolo o cliccare un link che invia una richiesta forgiata a `example.com` (es. cambio password o bonifico), eseguita involontariamente con i privilegi della vittima.
> - **Differenza da XSS:** in **XSS** si inietta ed esegue codice nel browser sfruttando la fiducia dell'utente verso il sito; in **CSRF** non si esegue codice sul sito target, ma si sfrutta la fiducia del sito verso il browser autenticato dell'utente.

> [!QUESTION]- 6. Code injection: definizione e varianti (Command, HTML, CSS, XML/CSV)
> La **Code Injection** (CWE-94 / CWE-78) consiste nell'iniettare codice o comandi non previsti all'interno di un input applicativo che viene poi interpretato ed eseguito dal sistema senza adeguata validazione (uso di metacaratteri come `; | & < > ../`).
> - **Varianti principali:**
>   - **OS Command Injection:** l'app concatena input utente in chiamate di sistema (es. `system('ls /home/' . $user)` con input `;rm -rf /`).
>   - **HTML / CSS Injection:** iniezione di markup o stili per falsificare form di login (es. finto prompt iTunes/iCloud nelle mail) o esfiltrare dati.
>   - **XML / LDAP / CSV Injection:** manipolazione di query LDAP, parser XML o fogli di calcolo.
> - **Difesa:** validazione rigorosa lato server (tipo, sintassi, lunghezza), fuzzing in fase di test e principio del **minimo privilegio**.

> [!QUESTION]- 7. SQL injection: funzionamento, esempi, estrazione dati e difese
> La **SQL Injection** (CWE-89) è l'attacco applicativo più diffuso: si verifica quando l'input dell'utente viene concatenato direttamente in una query SQL.
> - **Sfruttamento classico:** inserendo in un form di login `a' or 1=1 --`, la condizione diventa sempre vera bypassando l'autenticazione; oppure con `a'; drop table users; --` si possono cancellare tabelle.
> - **Blind SQL Injection / Enumerazione:** con query booleane (`AND 1=1`, `AND USER_NAME()='dba'`, controlli ASCII carattere per carattere) l'attaccante sonda la struttura del DB.
> - **Difese fondamentali:** usare sempre **Prepared Statements** (query parametrizzate), applicare il principio del **minimo privilegio** sull'utente DB (inibire `DROP TABLE` se non necessario) e non esporre messaggi d'errore SQL dettagliati.

## Modulo 4: Criminologia Informatica, Vettori di Attacco e Forensics

> [!TIP] Riferimenti nel vault
> Approfondimenti completi in [[Chi_Sono_i_Cattivi]], [[Attacchi]], [[Fattore_Umano]], [[Privacy_e_Diritti_Online]] e [[Security_Operation_e_Gestione_Incidenti]].

> [!QUESTION]- 1. Google Dorks: cosa sono, operatori e rischi
> I **Google Dorks** (o *Google Hacking*) consistono nell'uso di **operatori di ricerca avanzati** sui motori di ricerca per individuare informazioni sensibili indicizzate per errore online (file di log, credenziali, webcam esposte, bucket cloud S3 aperti).
> - **Esempi di query:** `allintext:username filetype:log`, `intitle:"webcamxp 5"`, `intext:@"gmail.com" filetype:txt site:.it`.
> - **Prevenzione:** i difensori devono usare per primi queste query (consultando database come l'*Exploit-DB Google Hacking Database*) per verificare cosa espone l'organizzazione, configurando correttamente permessi e `robots.txt` perché la *Security by URL obscurity* non funziona.

> [!QUESTION]- 2. BYOD e Shadow IT: definizione, cause e rischi per la sicurezza
> **BYOD** (*Bring Your Own Device*) è l'uso di dispositivi personali (smartphone, laptop) per lavorare, fenomeno strettamente legato allo **Shadow IT**: l'adozione autonoma da parte dei dipendenti di app consumer, servizi cloud o supporti (es. chiavette USB) non approvati dall'IT aziendale.
> - **Cause:** le app consumer sono spesso più comode, veloci e performanti dei software aziendali.
> - **Rischi:** perdita di controllo sul perimetro, esposizione di dati aziendali su servizi esterni non verificati, assenza di policy uniformi e difficoltà nell'individuazione e rimozione.

> [!QUESTION]- 3. Ransomware: meccanismo, doppio ricatto, esempi e contromisure
> Il **Ransomware** cifra i dati della vittima (PC o smartphone) prendendoli in ostaggio e chiede un riscatto in criptovaluta (Bitcoin, Monero, ecc.) per la chiave di decifratura.
> - **Doppio ricatto:** prima di cifrare, gli attaccanti **esfiltrano i dati** (operazione che richiede più tempo) per minacciarne la pubblicazione pubblica se il riscatto non viene pagato.
> - **Tipologie ed esempi:** attacchi a pioggia o mirati; tra i più noti **LockBit** (bloccato nel 2024 da operazioni di polizia) e **Rorschach** (estremamente veloce, capace di cifrare parzialmente 22.000 file in 4,5 minuti propagandosi via Group Policy).
> - **Difesa decisiva:** disporre di **backup sicuri, testati e offline (air gap)** per ripristinare i sistemi senza cedere al ricatto (considerando che anche pagando non si ha certezza di recupero).

> [!QUESTION]- 4. Spam e antispam: strumenti base e avanzati (SPF, DKIM, DMARC)
> Lo **spam** è l'invio massivo di email indesiderate (business criminale il cui anello finale è sempre l'utente). Gli strumenti **antispam** si dividono in:
> - **Strumenti base:** **filtri sui contenuti** (probabilistici, sempre un passo indietro rispetto all'attaccante), **black/white-listing** (rischio di bloccare mittenti legittimi inconsapevoli) e **greylisting** (rifiuto temporaneo della prima mail con *temporary error*: gli spammer automatici spesso non ritentano, rendendo l'attacco economicamente sconveniente).
> - **Strumenti avanzati (autenticazione email):** **SPF** (*Sender Policy Framework*, verifica incrociata dell'IP mittente tramite record DNS), **DKIM** (*DomainKeys Identified Mail*, firma crittografica con cui il dominio certifica la responsabilità del messaggio) e **DMARC** (integra SPF + DKIM + policy di gestione per bloccare i messaggi non conformi).

> [!QUESTION]- 5. Command and Control (C&C): architettura e caratteristiche
> Termine di derivazione militare che indica l'infrastruttura di server usata dagli attaccanti per **controllare a distanza** macchine infette, zombie e **botnet**.
> - **Caratteristiche:** usano architetture gerarchiche multi-server o **P2P**, si spostano rapidamente sfruttando il DNS, si appoggiano a macchine compromesse o server in paesi compiacenti, e comunicano tramite protocolli standard (**IRC**, **HTTP**, **Tor**) con **connessioni cifrate** per risultare difficili da tracciare e abbattere.

> [!QUESTION]- 6. Cyber Kill Chain: le 7 fasi di un attacco strutturato
> Modello di derivazione militare che descrive la sequenza operativa di un attacco informatico complesso:
> 1. **Reconnaissance:** raccolta informazioni sul bersaglio (OSINT, sniffing con Wireshark, port scanning con Nmap).
> 2. **Weaponization:** creazione o assemblaggio del payload malevolo.
> 3. **Delivery:** invio del carico maligno alla vittima (es. email di spear phishing, chiavetta USB).
> 4. **Exploitation:** attivazione ed esecuzione del codice sfruttando una vulnerabilità o l'utente.
> 5. **Installation:** installazione di meccanismi di **persistenza** sul sistema compromesso.
> 6. **Command and Control (C&C):** apertura del canale di comunicazione verso il centro di controllo.
> 7. **Action on Objectives:** raggiungimento dello scopo finale (esfiltrazione dati, sabotaggio, movimenti laterali/orizzontali nella rete).

> [!QUESTION]- 7. APT (Advanced Persistent Threat): definizione e modus operandi
> Un'**APT** è una minaccia persistente avanzata condotta da gruppi altamente organizzati, competenti e dotati di ingenti risorse (spesso *state-sponsored* o criminalità organizzata di alto livello).
> - **Caratteristiche:** attacchi estremamente mirati, silenziosi e prolungati nel tempo. Dopo aver superato il perimetro (es. tramite *Spear Phishing* o *zero-day*), l'APT installa **persistenza**, stabilisce un canale **C&C**, effettua **movimenti orizzontali** all'interno della rete aziendale per scalare i privilegi fino ai nodi amministrativi ed esfiltrare dati sensibili senza farsi notare.

> [!QUESTION]- 8. Digital forensics: principi, catena di custodia e limiti normativi
> La **Digital Forensics** è la disciplina scientifica ("l'anatomopatologo del mondo digitale") finalizzata a raccogliere e analizzare prove digitali valide in sede giudiziaria.
> - **Principi:** non contaminare la scena del crimine (es. mettere uno smartphone in **modalità aereo** invece di spegnerlo), garantire autenticità, integrità e **riproducibilità** delle operazioni con strumenti certificati.
> - **Catena di custodia:** registro rigoroso di tutte le fasi (**Raccolta, Gestione, Conservazione**) e di tutti i soggetti venuti a contatto con la prova.
> - **Aspetto legale (lavoratori):** in Italia occorre rispettare l'**Art. 4 dello Statuto dei Lavoratori** (e modifiche del *Jobs Act* 2015), che vieta controlli a distanza senza accordo sindacale o adeguata informativa preventiva sugli strumenti adottati.

> [!QUESTION]- 9. Ingegneria sociale: fasi, leve psicologiche e ruolo dell'AI
> L'**ingegneria sociale** (*Social Engineering*) sfrutta la partecipazione inconsapevole dell'utente per aggirare le difese tecniche, colpendo via email (phishing, *spear phishing*, *whaling*), telefono (*vishing*), SMS (*smishing*) o canali fisici.
> - **Preparazione:** richiede un'accurata fase di **studio (OSINT)** su azienda, procedure e persone per risultare credibile.
> - **Leve psicologiche sfruttate:** **Coerenza**, **Curiosità** (es. chiavetta trovata), **Validazione sociale**, **Liking** (simpatia/gentilezza), **Autorità/Autorevolezza** (sudditanza verso superiori), **Scarsità** (urgenza/offerte limitate) e **Altruismo** (desiderio di aiutare).
> - **Evoluzione AI:** l'AI viene usata per generare messaggi altamente personalizzati su larga scala, *deepfake* audio/video e campagne di phishing prive di errori grammaticali.

## Modulo 5: Governance, Rischio, Continuità Operativa e Normativa

> [!TIP] Riferimenti nel vault
> Approfondimenti completi in [[Rischio_Certificazione_e_Governance]] e [[Normativa]].

> [!QUESTION]- 1. Backup: tipologie (Full, Incrementale, Differenziale) e regola 3-2-1-1-0
> I **backup** salvano dati e sistemi critici secondo politiche di **retention** (da non confondere con l'*Archive*, copia statica perenne), proteggendoli con utenze separate, tecnologie **WORM** (*Write Once Read Many*) e test di restore frequenti.
> - **Tipologie:**
>   - **Full:** salva tutti i dati ogni volta (molto spazio/tempo; restore autonomo).
>   - **Incrementale:** salva solo le modifiche dall'ultimo backup (full o incrementale) formando una catena; richiede poco spazio/tempo, ma se un file intermedio si corrompe si perdono i dati successivi.
>   - **Differenziale:** salva tutte le modifiche dall'ultimo backup Full; spazio/tempo intermedi, lavora "a coppia" con il Full quindi la corruzione di un differenziale non compromette gli altri.
> - **Regola 3-2-1-1-0:** **3** copie dei dati (originale + 2 copie), su almeno **2** supporti/media diversi, **1** copia **off-site** (o in cloud), **1** copia in un altro cloud o offline in **air gap** (scollegata fisicamente dalla rete) e **0** errori verificati tramite prove periodiche di restore.

> [!QUESTION]- 2. Backup, Disaster Recovery vs Business Continuity (RPO e RTO)
> - **Business Continuity:** riguarda la continuità operativa dell'**intera organizzazione** e di tutte le sue funzioni primarie (logistica, magazzino, linee di produzione), non solo l'IT.
> - **Disaster Recovery (DR):** è un sottoinsieme ("un di cui") della Business Continuity focalizzato sul **ripristino dell'infrastruttura IT** a seguito di un disastro fisico o informatico, guidato dal **Piano di DR** (l'elemento più importante) e supportato da un *DR Site* e ridondanze hardware (RAID, doppia alimentazione, *hot/cold standby*).
> - **Metriche rispetto all'istante del disastro:**
>   - **RPO (*Recovery Point Objective*):** tempo trascorso tra l'ultimo stato disponibile nel backup e il disastro → misura la **perdita massima di dati** (*Data Loss*).
>   - **RTO (*Recovery Time Objective*):** tempo tra il disastro e il ritorno in operatività del sistema alternativo → misura il **tempo di fermo** (*Down Time*). Avvicinarli a zero ha costi molto elevati.

> [!QUESTION]- 3. Creative Commons: cosa sono e come funziona la licenza del corso
> Le licenze **Creative Commons (CC)** sono licenze di diritto d'autore standardizzate che consentono all'autore di condividere le proprie opere mantenendo alcuni diritti e concedendone altri in modo chiaro e gratuito.
> - **Clausole principali:** **BY** (*Attribuzione*, obbligo di citare l'autore), **SA** (*Share Alike / Condividi allo stesso modo*, le opere derivate devono mantenere la stessa licenza), **NC** (*Non Commercial*) e **ND** (*No Derivatives*).
> - **Applicazione nel corso:** tutto il materiale didattico del corso è distribuito con licenza **Creative Commons 4.0 Internazionale: Attribuzione – Condividi allo stesso modo (CC BY-SA 4.0)**, che permette di condividere e modificare il materiale citando l'autore e riapplicando la medesima licenza.

> [!QUESTION]- 4. GDPR: principi, tipologie di dati, diritti, Data Breach e sanzioni
> Il **GDPR** (*General Data Protection Regulation*, Reg. UE 2016/679, armonizzato in Italia dal D.Lgs. 101/2018) disciplina la protezione dei dati personali introducendo il principio di **Accountability** (responsabilizzazione del Titolare).
> - **Dati personali vs particolari:** distingue i dati comuni (nome, email, IP) dai **dati particolari/sensibili** (salute, orientamento politico/religioso/sessuale, dati biometrici e genetici).
> - **Misure e diritti:** impone *Privacy by Design* e *Privacy by Default*, la figura del **DPO** (*Data Protection Officer*) ove richiesta, e garantisce i diritti dell'interessato (accesso, rettifica, cancellazione/oblio, portabilità).
> - **Data Breach e sanzioni:** obbligo di notifica al Garante **entro 72 ore** dalla scoperta della violazione (e agli interessati se ad alto rischio). Le sanzioni arrivano fino al **4% del fatturato mondiale annuo** o **20 milioni di euro** (per il massimo scaglione).

> [!QUESTION]- 5. Grafico e Modello Gordon-Loeb: formula, soglia del 37% ed esempio
> Il **Modello Gordon-Loeb** determina l'investimento economico razionale massimo in sicurezza informatica in funzione della perdita attesa.
> - **Formula della Perdita Potenziale:** dato il valore dei dati $V$, la probabilità di attacco $P_{\text{attacco}}$ e la probabilità di successo $P_{\text{successo}}$ (stimate tramite audit di esperti):
>   $$\text{Perdita Potenziale} = V \times P_{\text{attacco}} \times P_{\text{successo}}$$
> - **Regola del 37%:** secondo Gordon e Loeb è generalmente antieconomico investire in sicurezza più del **37%** della perdita attesa:
>   $$\text{Investimento Massimo} = 0{,}37 \times \text{Perdita Potenziale}$$
> - **Esempio del corso:** con $V = €1.000.000$, $P_{\text{attacco}} = 15\%$ e $P_{\text{successo}} = 80\%$, la perdita potenziale è $€120.000$, quindi l'investimento massimo razionale è $€120.000 \times 0{,}37 = €44.000$. Un modello alternativo è il **ROSI** (*Return on Security Investment*).

> [!QUESTION]- 6. Grafico del rischio (Curve dei Costi) e Rischio Residuo
> Nel grafico qualitativo dei costi in funzione del livello di sicurezza adottato si incrociano due curve:
> - **$C_r$ (Costi legati al rischio):** decrescono all'aumentare delle misure di sicurezza.
> - **$C_s$ (Costi degli investimenti in sicurezza):** crescono all'aumentare del livello di protezione.
> - **Punto di ottimo:** la somma $C_{tot} = C_r + C_s$ (curva tratteggiata) presenta un **punto di minimo** che rappresenta il miglior compromesso economico (poiché stimare il costo di una mancata protezione è più facile che stimare il ROI esatto della prevenzione).
> - **Rischio Residuo:** anche nel punto di ottimo o applicando molte misure (come nello *Swiss Cheese Model*) permane una quota di **rischio residuo** non azzerabile, che si gestisce tramite **trasferimento all'assicurazione** (prestando attenzione alle clausole contrattuali).

> [!QUESTION]- 7. Art. 615-ter c.p. (domanda per la lode): fattispecie, pena e procedibilità
> L'**Art. 615-ter del Codice Penale** punisce l'**accesso abusivo a un sistema informatico o telematico** con la **reclusione fino a 3 anni**.
> - **Due condotte alternative previste dalla norma:**
>   1. Chiunque **abusivamente si introduce** in un sistema informatico o telematico **protetto da misure di sicurezza**.
>   2. Chiunque **vi si mantiene** contro la **volontà espressa o tacita** di chi ha il diritto di escluderlo (anche se l'ingresso iniziale era autorizzato, es. accesso fuori orario o per scopi estranei al mandato).
> - **Procedibilità e prescrizione:** richiede **querela di parte** entro **3 mesi** dal momento in cui la vittima si è accorta del fatto; è invece **procedibile d'ufficio** quando riguarda sistemi di pubblica utilità (PA, banche, sanità, gestori telefonici, ecc.). La prescrizione varia dai **6 ai 10 anni**. *(Connesso all'Art. 615-quater c.p., detenzione/diffusione abusiva di codici di accesso, fino a 1 anno).*

## Modulo 6: Sicurezza Fisica, IoT, OT ed Automotive Security

> [!TIP] Riferimenti nel vault
> Approfondimenti completi in [[Sicurezza_Fisica]] e [[IoT_e_Sicurezza]].

> [!QUESTION]- 1. IoT (Internet of Things): differenze con IT, vulnerabilità e casi reali (Mirai)
> Il mondo **IoT/OT** ribalta le priorità della sicurezza rispetto all'IT tradizionale:
> - **Priorità CIA invertite:** nell'IT vale $C > I > A$ (Confidenzialità prioritaria), mentre in **OT/IoT** vale **$A > I > C$** (**Disponibilità** e continuità fisica al primo posto, perché un fermo o un errore può causare danni fisici o alla vita umana).
> - **Fragilità strutturali:** dispositivi a basso costo e ciclo di vita lunghissimo, impossibilità di installare antivirus, assenza di meccanismi di patching/aggiornamento automatico, **credenziali di default** uguali per tutti i dispositivi e riuso massivo di librerie vulnerabili di terze parti (es. stack TCP/IP *Treck*).
> - **Caso Mirai (2016):** botnet nata per faide tra server *Minecraft* che ha compromesso oltre **600.000 dispositivi IoT** (telecamere IP, DVR, router) tramite 62 coppie di credenziali hardcoded su Telnet/SSH, generando attacchi DDoS diretti record (**623 Gbps** su Krebs, **1 Tbps** su OVH, blackout **Dyn DNS**). Dopo il leak del sorgente (30/09/2016), varianti su CWMP hanno compromesso **900.000 router Deutsche Telekom**.
> - **Contromisure normative:** leggi come la California SB-327 e la normativa UK vietano le password di default sui dispositivi IoT.

> [!QUESTION]- 2. Sicurezza nelle autovetture: architettura CAN Bus, vettori e contromisure
> Un'autovettura moderna contiene oltre un centinaio di centraline/processori (ECU) interconnessi tramite uno o più **CAN Bus** (*Controller Area Network*, nato nel 1987 a 500 Kb/s, nei trattori *ISOBUS*).
> - **Debolezza di base:** il CAN Bus nasce semplice, economico e **non crittografato** per garantire latenze minime (es. attivazione airbag), basandosi su un modello di fiducia implicita tra i nodi.
> - **Nuova superficie di attacco:** dal novembre 2020 tutte le auto UE hanno connettività Internet obbligatoria (**eCall**), oltre a VPN per aggiornamenti OTA, Wi-Fi, Bluetooth, accesso fisico alla porta OBD o smontaggio dei fari (*CAN injection*).
> - **Casi reali:** controllo remoto di una *Jeep Cherokee* in autostrada (2015), tracker GPS cinese vulnerabile (*Micodus MV720*, 1,5 milioni di dispositivi in grado di tagliare il carburante da remoto) e rischio di **fleet-wide hack** compromettendo i server centrali (es. Tesla).
> - **Evoluzione e standard:** nuovi bus con sicurezza integrata e anti-spoofing hardware (**CAN HG** a 10 Mb/s con IPS integrato, **CAN FD**, **Automotive Ethernet**) e lo standard di processo **ISO/SAE 21434** che integra la cybersecurity nella *safety* dell'autoveicolo.

> [!QUESTION]- 3. ISA/IEC 62443 (domanda per la lode): ambito, struttura e obiettivi nei sistemi OT/IACS
> La serie di standard **ISA/IEC 62443** (sviluppata dal comitato ISA99 e adottata dalla Commissione Elettrotecnica Internazionale **IEC**) è lo standard di riferimento internazionale per la sicurezza informatica nei **sistemi di automazione e controllo industriale (IACS — *Industrial Automation and Control Systems*)** e nelle **infrastrutture critiche**.
> - **Obiettivo:** fornisce un quadro flessibile e basato sul consenso di esperti globali per affrontare e mitigare le vulnerabilità attuali e future dei componenti e dei sistemi di controllo industriale (OT/ICS), dove la sicurezza digitale è direttamente legata alla **safety** fisica e alla continuità operativa.
> - **Applicazione:** specifica le funzionalità e i requisiti di sicurezza per i componenti del sistema di controllo (PLC, SCADA, reti di impianto), guidando la segmentazione delle reti industriali (es. separazione tra rete Office, Plant DMZ, rete di controllo e Fieldbus con monitoraggio passivo su porta SPAN) e la gestione del rischio lungo l'intero ciclo di vita dell'impianto.
