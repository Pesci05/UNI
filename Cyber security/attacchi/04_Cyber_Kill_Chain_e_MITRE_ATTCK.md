# STRATEGIA DI SICUREZZA

## Come leggere i modelli

Un'architettura sicura, la protezione degli host e il monitoraggio sono necessari, ma da soli non esauriscono la difesa. Le slide presentano Cyber Kill Chain e MITRE ATT&CK come modelli complementari: entrambi aiutano a capire come opera l'attaccante per scegliere controlli di prevenzione, rilevamento e risposta.

## CYBER KILL CHAIN
Modello sviluppato da Lockheed Martin per descrivere le fasi di un'intrusione e individuare punti in cui prevenirla o interromperla. È ispirato al concetto militare di *kill chain*.

La Cyber Kill Chain descrive sette fasi:
- **Ricognizione**
	L'attaccante raccoglie informazioni sul bersaglio e cerca possibili punti deboli nei sistemi e nella rete.
- **ARMAMENTO**
	L'attaccante prepara uno strumento, per esempio un malware, in funzione delle vulnerabilità individuate.
- **CONSEGNA**
	Lo strumento viene consegnato al bersaglio attraverso un vettore d'attacco.
- **Esecuzione dell'exploit**
	Il codice malevolo viene eseguito sul sistema vittima sfruttando una vulnerabilità o un errore.
- **Installazione**
	Il malware installa un punto d'accesso, per esempio una **backdoor**, per mantenere la presenza nel sistema.
- **Command and Control (C2)**
	Il sistema compromesso comunica con l'infrastruttura dell'attaccante, che può impartire comandi e mantenere il controllo.
- **Azioni sugli obiettivi**
	L'attaccante persegue il proprio scopo, per esempio esfiltrare dati, distruggere risorse o cifrare file per chiedere un riscatto.

![[Pasted image 20261005111000.png]]

## MITRE ATT&CK
Il **MITRE ATT&CK** (*Adversarial Tactics, Techniques, and Common Knowledge*) è una base di conoscenza che organizza tattiche e tecniche osservate negli attacchi, comprese attività di ricognizione, accesso e persistenza.
### TATTICHE DI ATTACCO
Le procedure di attacco sono suddivise in **tattiche**. 
**Tattica**: descrive l'obiettivo operativo dell'attaccante, cioè il *perché* di una fase dell'attacco.

Ogni tattica di attacco contiene diverse **tecniche**. 
**Tecnica**: descrive un metodo concreto usato per raggiungere quell'obiettivo, cioè il *come*.

### ATT&CK MATRIX
La matrice mette in relazione le **tattiche** con le **tecniche** e, quando previste, le sotto-tecniche.
![[Pasted image 20261005111624.png]]

Esistono **3 tipi di matrici**:
- **Enterprise**
	Per sistemi tradizionali e tecnologie cloud
	Composta da 14 tattiche: [[3_StrategieSicurezzaVuln.pdf#page=23|3_StrategieSicurezzaVuln, pagina 23]]
- **Mobile**
	Per sistemi di comunicazione mobili
	Composta da 14 tattiche: [[3_StrategieSicurezzaVuln.pdf#page=24|3_StrategieSicurezzaVuln, pagina 24]]
- **ICS**
	Per sistemi di controllo industriali
	Composta da 12 tattiche: [[3_StrategieSicurezzaVuln.pdf#page=25|3_StrategieSicurezzaVuln, pagina 25]]
All'interno di ogni matrice, è possibile selezionare la piattaforma di riferimento e vedere la lista di tecniche e sotto-tecniche che possono essere applicate.

## DIFFERENZE TRA KILL CHAIN E MITRE ATT&CK
- **KILL CHAIN**
	- **Focus** sulle fasi dell'attacco dalla prospettiva dell'attaccante.
	- Alto livello
	- Fornisce una sequenza sintetica e ad alto livello delle fasi dell'intrusione.
	- Utilizzata nelle fasi iniziali della threat detection e prevention, con lo **scopo principale di identificare potenziali minacce e impedire che causino danni**
	- Sviluppata da Lockheed Martin e **aggiornata sporadicamente**
- **MITRE&CK**
	- Focus sulle tecniche usate dagli attaccanti: consente di descriverne le attività con maggiore dettaglio.
	- Fornisce riferimenti utili per sviluppare strategie di rilevamento e mitigazione.
	- Utilizzata lungo tutto il ciclo di vita di sicurezza
	- Sviluppo community-driven (mantenuto da MITRE) e **aggiornata continuamente**

---
