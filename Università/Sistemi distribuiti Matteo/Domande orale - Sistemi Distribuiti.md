

> [!info] Legenda
> - **×n** = in quanti orali è uscita la domanda.
> - **ded.** = orale senza professore indicato: la domanda è attribuita per argomento.
> - Le domande su consenso e miner del 17/06, scritte sotto Stefanelli, sono attribuite a Fogli perché riguardano la blockchain.
> - Per ogni professore, argomenti e domande sono in ordine di frequenza.

---

## Poltronieri — Web Services, RPC, CORBA

### REST
- REST: definizione e descrizione generale dei servizi RESTful — **×4** (1 ded.)
- Web services RESTful vs RPC-based: dove stanno la *method information* e la *scoping information* — **×2**
- Metodi HTTP ed elaborazione delle interfacce — **×1**
- Esempio applicativo con la risorsa `/books` — **×1**

### Web services, SOAP e WSDL
- SOAP — **×2** (1 ded.)
- WSDL — **×2** (1 ded.)
- Web services in generale — **×1**

### RPC e gRPC
- RPC — **×2**
- gRPC — **×2**

### CORBA
- CORBA: componenti fondamentali — **×2**
- Collegate: ORB e Object Adapter, chiesti da Stefanelli (sezione Middleware)

---

## Fogli — Blockchain

### Consenso
- Proof of Work — **×4**
- Consenso nella blockchain — **×3** (3 ded.)
- Proof of Stake e differenze con la PoW — **×2** (1 ded.)

### Incentivi e miner
- Rewards: block reward e transaction fees — **×4** (1 ded.)
- Il miner: chi è e perché conviene diventarlo — **×2** (1 ded.)

### Attacchi e identità
- Double spending attack: cos'è, con l'esempio di Alice e Bob da fare su carta — **×3** (1 ded.)
- Cos'è un'identità e Sybil attack — **×2**
- Perché con la PoW il Sybil attack non conviene — **×1**

### Funzioni hash
- Funzione hash e sue proprietà — **×3** (1 ded.)
- Hash puzzle — **×1**

### Piattaforme
- Hyperledger Fabric — **×1**

---

## Stefanelli — Architetture, guasti, nomi, middleware

### Tolleranza ai guasti
Appunti: [[8 - Tolleranza ai Guasti]]
- Tolleranza ai guasti e dependability (in generale) — **×4** (2 ded.)
- Differenza tra affidabilità e disponibilità — **×2**
- Tipi di fault — **×1**
- MTBF — **×1**
- Ridondanza — **×1**

### DHT e sistemi P2P
Appunti: [[5 - Architetture Software e Architetture di Sistema]] · [[9 - Nomi e Servizi di Nomi]]
- DHT (Distributed Hash Table) — **×4** (2 ded.)
- Come viene distribuita la DHT — **×1**
- A cosa servono le DHT (possono memorizzare qualunque risorsa?) — **×1**
- Funzione hash nei sistemi P2P — **×1**
- GUID — **×1**
- Chord — **×1**

### Middleware
Appunti: [[12 - Middleware]] · [[7 - Paradigmi di Comunicazione]]
- MoM (Message-Oriented Middleware) — **×2** (1 ded.)
- Cosa fanno in pratica i middleware, con esempi (scambio di messaggi, servizi di nomi, …) — **×1**
- Middleware di comunicazione indiretta (in generale) e di comunicazione di gruppo (nello specifico) — **×1**
- ORB (Object Request Broker) — **×1**
- OA (Object Adapter) — **×1**

### Nomi e servizi di nomi
Appunti: [[9 - Nomi e Servizi di Nomi]]
- Nomi e servizi di nomi — **×1**
- Spazio dei nomi — **×1**
- Binding dei nomi — **×1**
- DNS in generale — **×1**

### Directory e discovery
Appunti: [[10 - Directory e Discovery]]
- Differenza tra discovery service e directory service — **×2**

### Scalabilità
Appunti: [[3 - Obbiettivi dei sistemi distribuiti]]
- Scalabilità e centralizzazione (una volta chiesta insieme alla MoM) — **×2** (2 ded.)

### Architetture software
Appunti: [[5 - Architetture Software e Architetture di Sistema]]
- Architettura REST — **×1** (REST lo chiede soprattutto Poltronieri)
- SOA e microservizi — **×1** (1 ded.)
