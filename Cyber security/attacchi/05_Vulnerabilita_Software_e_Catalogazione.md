# Vulnerabilità Software e bug
**Tutti i software possono contenere bug**. Un bug può causare un malfunzionamento; diventa una **vulnerabilità di sicurezza** quando può essere sfruttato per compromettere riservatezza, integrità o disponibilità, per esempio elevando i privilegi o causando una negazione del servizio.

## PERCHè esistono le vulnerabilità
1. I Programmatori non pensano in ottico multi-utente
2. I Programmatori **sono umani**, e molto spesso si **sceglie l'approccio più semplice e veloce al posto di un approccio più sicuro.**
3. Molti programmatori non sono buoni programmatori
4. La maggior parte dei programmatori non pensano ad un possibile attacco.
5. Molti modelli di sicurezza dei computer sono terribili
6. Presenza di molto software _legacy_ difficile da correggere
7. Agli utenti non importa abbastanza della sicurezza
8. La sicurezza comporta ad un costo extra
9. Sicurezza comporta costi di test aggiuntivi

## CICLO DI VITA DIUNA VULNERABILITÀ
1. **$𝑡_{v}$ (Vulnerability introduced):** Il fornitore rilascia un software contenente la vulnerabilità.
2. **$𝑡_{e}$ (Exploit released in the wild):** Un attaccante scopre la falla e rilascia un exploit senza avvisare il fornitore.
3. **$𝑡_{d}$(Vulnerability discovered):** Il fornitore si accorge della vulnerabilità (internamente o tramite segnalazioni).
4. **$𝑡_{0}$ (Vulnerability disclosed publicly):** La vulnerabilità viene resa pubblica.
5. **$𝑡_{s}$ (AV signatures released):** Vengono rilasciate le firme per gli antivirus/sistemi di rilevazione.
6. **$𝑡_{p}$(Patch released):** Il fornitore rilascia la patch correttiva.
7. **$𝑡_{a}$ (Patch deployment completed):** L'installazione della patch sui sistemi è completata.

![[Pasted image 20261005121047.png]]

- **zero-day attack**: Nel periodo di tempo $[t_{e},t_{0}]$, l'attacco avviene in assenza di una sua pubblica conoscenza. Si parla di attacco zero-day.
- **follow-on attack**: Nel periodo di tempo $[t_{0},t_{a}]$, l'attacco avviene in presenza di una sua pubblica conoscenza. La sua forza è notevolmente rispetto al periodo $[t_{e},t_{0}]$.

>[!note] Gli exploit hanno molto mercato, si può decidere di **segnalare** l'exploit all'azienda, oppure anche di vendere l'**exploit** ad un'azienda terza la quale deciderà lei cosa farne.
>Spesso la seconda opzione è **più remunerativa**, ma dal punto di vista etico non è il meglio

---
## CATALOGAZIONE DELLE VULNERABILITÀ
Svariati team di sicurezza scoprono e divulgano le vulnerabilità in modo indipendente.
Ciascun team di sicurezza costruisce un proprio archivio storico degli attacchi passati:
- **Enumerazione**
	Costruzione di una tupla univoca a partire dalla vulnerabilità 
- **Catalogazione**
	Inserimento della tupla in un apposito database
Ogni team manteneva un proprio catalgo, questo però poteva dare diversi problemi come:
- **Duplicazione dello sforzo**
	Vulnerabilità scoperta da più team
- **Eterogeneità del catalogo**
	Formati diversi tra loro

Per questo MITRE ha introdotto un **catalogo uniforme** delle vulnerabilità.
Questo sistema si chiama **CVE** (**Common Vulnerabilities and Exposures**) e cataloga in modo uniforme vulnerabilità ed esposizioni.
- **Vulnerabilità**
	Una debolezza nel software e/o nel firmware che, se sfruttata, viola almeno una tra confidenzialità, integrità, disponibilità
- **Esposizione**
	Un errore nel software/nella sua configurazione che permette l’accesso a funzioni ed informazioni
Ogni vulnerabilità viene identificata da un **identificatore CVE**, formata dall'anno e da un numero progressivo.
Ad ogni identificativo corrisponde a una **scheda descrittiva**:
- **Descrizione**
	Una descrizione testusale del problema
- **Riferimento**
	URL che porta ad un approfondimento del problema
- **Date entry created**
	Data di inserimento della CVE nel database,

Le vulnerabilitò **non sono tutte uguali**, infatti possono avere effetti diverso tra loro e nei diversi sistemi, nel tempo e possono avere gravità differenti , per questo si è creato il **CVSS**(Common Vulnerability Scoring System), il quale introduce uno **scoring system**.
![[Pasted image 20261005124107.png]]

### CVSSv4
Il punteggio si basa su 4 metriche di valutazione:
- **Base**
	Misurano la gravità intrinseca della vulnerabilità, queste metrice sono:
	- **Attack Vector**: contesto dove posso sfruttare le vulnerabilità
	- **Attack Complexity**: complessità delle azioni perpetrate dall'attaccante
	- **Attack Requirements**: prerequisiti necessari per sfruttare le vulnerabilità
	- **Privilege Required**: livello di privilegio richiesto dall'attacante
	- **User Interaction**: necessità di avere qualche tipo di interazione con l'utente
	Queste metriche hanno impatto su:
	- **Confidentiality (VC/SC)**: impatto sulla confidenzialità del sistema vulnerabile (VC) e dei sistemi collegati (SC)
	- **Integrity**(VI/SI): integrità delle informazioni gestite dal sistema (VI) e dai sistemi collegati (SI)
	- **Availability**(VA/SA): disponibilità delle informazioni gestite dal sistema (VA) e dai sistemi collegati (SA)
	
- **Minaccia**
	Misurarno la probabilità di sfruttamento attuale:
	- Not Defined (X) 
	- Attacked (A) 
	- Proof-of-Concept (P) 
	- Unreported (U)
	
- **Ambiente**
	Permettono di considerare l’impatto della vulnerabilità in terms di confidenzialità/integrità/disponibilità del sistema target in base alla tipologia di servizio del sistema stesso \[Not Defined (X), High (H), Medium (M), Low (L)\],
	(requisiti `CR/IR/AR`,*[[3_StrategieSicurezzaVuln.pdf#page=83|Modified base metrics]]*, e impatto sulla  *[[3_StrategieSicurezzaVuln.pdf#page=84|Safety fisica]]* )
- **Supplementi**
	Aggiungono attributi espliciti come automatizzabilità (_Automatable_), capacità di ripristino (_Recovery_), dettagli sulla _Safety_ (Marginal, Critical, Catastrophic), _Value Density_, _Vulnerability Response Effort_ e _Provider Urgency_.

Tutte queste metriche vengono sintetizzate in una stringa testuale compatta chiamata **Vector String** (es. `CVSS:4.0/AV:N/AC:L/...`).

### ALTRI STANDARD
Oltre a CVE e CVSS, esistono altri cataloghi standard:

- **CPE (Common Platform Enumeration):** Enumera gli asset hardware e software.
- **OVAL (Open Vulnerability Assessment Language):** Definisce procedure standard per verificare la presenza di vulnerabilità.
- **CWE (Common Weakness Enumeration):** Cataloga le **debolezze** hardware e software _in modo indipendente dalla loro sfruttabilità_ (a differenza della CVE che identifica una specifica istanza in un prodotto). Ogni voce ha un `CWE-ID` (es. `CWE-121: Stack-based Buffer Overflow`) e include descrizione, modalità di introduzione, mitigazioni possibili, conseguenze comuni, esempi di codice ed esempi di CVE reali che la espongono.

## Lettura della vector string

La stringa di esempio delle slide è `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N`.

- `AV:N`: la vulnerabilità è sfruttabile dalla rete.
- `AC:L` e `AT:N`: la complessità è bassa e non sono richiesti prerequisiti aggiuntivi.
- `PR:H` e `UI:N`: sono richiesti privilegi elevati, ma non un'interazione dell'utente.
- `VC:L/VI:L/VA:N`: impatto basso su confidenzialità e integrità del sistema vulnerabile e nessun impatto sulla disponibilità.
- `SC:N/SI:N/SA:N`: nessun impatto su sistemi successivi.

Le metriche **Base** sono quelle necessarie per costruire la vector string; gli altri gruppi aggiungono contesto di minaccia, ambiente e attributi supplementari. Il punteggio va interpretato insieme al contesto del sistema, non come misura completa del rischio aziendale.
## Riferimento alle slide

- [[Cyber security/slide/Attacchi e vunerabilità/3_StrategieSicurezzaVuln.pdf]]
