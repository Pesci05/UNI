---
title: Crittografia Moderna
tags:
  - cyber-security
  - crittografia
  - cifrari
  - hash
  - mac
  - pki
aliases:
  - Crittografia
---

# Crittografia Moderna

> **Corso:** Cyber Security & Tecniche di Difesa — UNIMORE / UNIPR  
> **Docente:** Dario Stabili (materiale originale Prof. Luca Ferretti)

---

# 1. Introduzione e Concetti Fondamentali

La **crittografia** è tradizionalmente definita come l'arte e la scienza della scrittura segreta. Nell'ambito della sicurezza informatica moderna, essa rappresenta l'insieme delle tecniche matematiche volte a trasformare l'informazione per proteggerla da accessi non autorizzati o manomissioni su canali di comunicazione non sicuri.

### Terminologia di base
- **Crittografia**: trasformazione dei messaggi per proteggere l'informazione contenuta.
- **Steganografia**: occultamento dell'esistenza stessa del messaggio (nascondere il messaggio all'interno di un altro mezzo).
- **Crittoanalisi**: studio ed analisi dei messaggi cifrati per rivelare l'informazione nascosta senza conoscere la chiave.

### Evoluzione storica delle comunicazioni
La necessità di proteggere le informazioni si è evoluta di pari passo con la tecnologia delle comunicazioni:
- **Antichità $\rightarrow$ Rinascimento** (Greci, Romani con il Cifrario di Cesare, Arabi): uso limitato a decisioni militari e politiche di re e governi.
- **1700–1800 (Telegrafo)**: per la prima volta anche la gente comune inizia a scambiare informazioni riservate a distanza.
- **1900 (Comunicazioni Radio)**: trasmissione di dati militari critici su canali aperti e intercettabili.
- **1980–Oggi (Internet e reti globali)**: necessità pervasiva di sicurezza per transazioni, dati personali e infrastrutture critiche.

### Scenari applicativi della crittografia
1. **Dati in transito (*Data in motion*)**: protezione dei dati scambiati lungo un canale di comunicazione non protetto (es. traffico di rete Internet tra Alice e Bob).
2. **Dati a riposo (*Data at rest*)**: protezione dei dati memorizzati su supporti fisici o database (es. cifratura del disco rigido o tabelle di database).
3. **Dati in uso (*Data in use*)**: protezione dei dati mentre vengono elaborati in memoria RAM o CPU (settore di ricerca avanzato).

![[Pasted image 20261211105220.png]]

### La Triade CIA e i limiti della crittografia
I protocolli crittografici offrono garanzie fondamentali per due dei tre pilastri della sicurezza informatica (Triade CIA):
- **Riservatezza (*Confidentiality*)**: garantisce che un attaccante (*Eve*) intercettando il canale non possa ricavare alcuna informazione sul messaggio in chiaro.
- **Integrità (*Integrity*)**: garantisce che il destinatario (*Bob*) possa accorgersi se il messaggio è stato alterato o manipolato da terzi.
- **Autenticità (*Authenticity*)**: garantisce a Bob la certezza dell'identità del mittente reale (*Alice*).

> [!warning] Limiti della crittografia
> La crittografia **non risolve il problema della Disponibilità (*Availability*)**: non protegge da attacchi di Denial of Service (DoS/DDoS), né da vulnerabilità del software, bug di implementazione o malware sul dispositivo finale.

---
# 2. Cifratura Simmetrica

Nello **scenario simmetrico**, le due parti comunicanti (Alice e Bob) condividono preventivamente la **stessa chiave segreta**:

$$
k_{\text{cifratura}} = k_{\text{decifratura}} = k_{\text{segreta}}
$$

$$\text{Cifra}(k, m) \to c \qquad \text{Decifra}(k, c) \to m$$

![[Pasted image 20261211105733.png]]

---

## Cifrari storici e analisi delle frequenze

### 1. Cifrario a scorrimento (Shift Cipher / Cesare)
Il cifrario di Cesare è un cifrario monoalfabetico in cui ogni lettera del testo in chiaro $m$ viene sostituita da una lettera posta $k$ posizioni più avanti nell'alfabeto (modulo 26):

$$
c = (m + k) \bmod 26
$$

- **Sicurezza**: nulla. Esistono solo 25 chiavi possibili ($k \in [1, 25]$); un attaccante può eseguire una ricerca esaustiva (forza bruta) in pochi istanti. La sicurezza si basava unicamente sulla segretezza dell'algoritmo (*security through obscurity*).

### 2. Cifrario a sostituzione (Monoalfabetico)
Migliora lo scorrimento applicando una permutazione casuale generica dell'alfabeto.
- **Spazio delle chiavi**: $26! \approx 4 \cdot 10^{26}$ chiavi possibili.
- **Vulnerabilità**: sebbene sia immune alla forza bruta manuale, è **completamente insicuro** di fronte all'**analisi delle frequenze**. Essendo un cifrario deterministico, ogni lettera del testo in chiaro viene sempre cifrata nella stessa lettera del testo cifrato. In qualsiasi lingua naturale, alcune lettere (es. 'E', 'A' in italiano/inglese) compaiono con frequenze statistiche caratteristiche che si riflettono invariate nel testo cifrato.

### 3. Cifrario di Vigenère (Polialfabetico)
Utilizza una parola chiave ripetuta per selezionare uno scorrimento diverso per ciascuna lettera del messaggio. Aumenta la resistenza all'analisi delle frequenze distribuendo le lettere su più alfabeti di cifratura.

---

## Il principio di Kerckhoffs e l'operazione XOR

### Principio di Kerckhoffs (1883)
> La sicurezza di un sistema crittografico non deve dipendere dal mantenere segreto l'algoritmo. L'algoritmo deve essere pubblico; la sicurezza deve basarsi **esclusivamente sulla segretezza della chiave**.

Un cifrario moderno è progettato affinché il testo cifrato sia **indistinguibile da una sequenza casuale** (*indistinguishability*) per chiunque non conosca la chiave.

### L'operazione XOR ($\oplus$)
I cifrari simmetrici moderni lavorano su bit binari. L'operazione fondamentale è lo **XOR** (OR esclusivo, addizione modulo 2):

| Chiaro ($m$) | Chiave ($k$) | Cifrato ($c = m \oplus k$) |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

**Proprietà dello XOR:**
1. $c = m \oplus k$
2. $m = c \oplus k$ (la decifratura si effettua riapplicando lo XOR con la stessa chiave)
3. **Punto critico per la sicurezza**: se un attaccante conosce un blocco di testo in chiaro $m$ e il corrispondente testo cifrato $c$, ricava immediatamente la chiave:
   $$k = m \oplus c$$

---

## One-Time Pad (OTP)

Il **One-Time Pad** (o cifrario di Vernam) applica lo XOR bit a bit tra il messaggio $m$ e una chiave $k$:

$$
c = m \oplus k
$$

### Requisiti tassativi dell'OTP:
1. **La chiave deve essere lunga almeno quanto il messaggio**.
2. **La chiave deve essere interamente casuale** (generata da una vera sorgente di entropia).
3. **La chiave deve essere utilizzata UNA SOLA VOLTA** (*One-Time*) e mai riusata.

> [!info] Segretezza Perfetta (Perfect Secrecy / Unconditional Security)
> L'OTP è l'unico cifrario matematicamente dimostrato con **segretezza perfetta** (Shannon, 1949). Il testo cifrato non fornisce alcuna informazione sul testo in chiaro, indipendentemente dalla potenza di calcolo o dal tempo a disposizione dell'attaccante.

>[!warning] Perché l'OTP non è praticabile nella maggior parte delle applicazioni reali?
> 1. **Gestione delle chiavi**: scambiare in modo sicuro una chiave casuale lunga quanto il messaggio originale equivale al problema di scambiare in modo sicuro il messaggio stesso!
> 2. **Vulnerabilità al riuso della chiave**: se la stessa chiave $k$ viene usata per cifrare due messaggi $m_1$ e $m_2$, un attaccante sommandoli via XOR elide la chiave:
>    $$c_1 \oplus c_2 = (m_1 \oplus k) \oplus (m_2 \oplus k) = m_1 \oplus m_2$$
>    Da $m_1 \oplus m_2$ è estremamente facile recuperare entrambi i messaggi in chiaro tramite analisi linguistica.

---
## Sicurezza Computazionale

Poiché l'OTP non è praticabile, la crittografia moderna adotta il modello di **sicurezza computazionale**:

- **Praticità**: le chiavi sono "corte" (es. 128 o 256 bit), e gli algoritmi di cifratura/decifratura sono estremamente efficienti (complessità **polinomiale** nella lunghezza della chiave).
- **Difficoltà per l'attaccante**: l'attacco di forza bruta o la rottura dello schema richiedono un tempo **esponenziale** rispetto alla lunghezza della chiave. Il sistema è sicuro se il tempo e le risorse di calcolo necessarie a romperlo superano di gran lunga la vita utile delle informazioni protette (es. "servirebbero 1.000 anni con tutti i supercomputer del mondo").

### Livelli di sicurezza e lunghezze delle chiavi
Il livello di sicurezza indica il numero di operazioni necessarie per rompere il sistema (espresso come $2^n$ operazioni):
- **Nei cifrari simmetrici**: la lunghezza della chiave corrisponde direttamente al livello di sicurezza (es. AES-128 offre ~128 bit di sicurezza; AES-256 offre ~256 bit di sicurezza).
- **Negli schemi asimmetrici**: il livello di sicurezza dipende dalla difficoltà del problema matematico sottostante (es. fattorizzazione di interi per RSA):
  - Chiave RSA 1024 bit $\rightarrow$ ~80 bit di sicurezza (oggi insicura!).
  - Chiave RSA 2048 bit $\rightarrow$ ~112 bit di sicurezza.
  - Chiave RSA 3072 bit $\rightarrow$ ~128 bit di sicurezza.

> [!tip] Raccomandazioni ufficiali
> Gli enti di standardizzazione (es. **NIST SP 800-57 Part 1**) pubblicano costantemente linee guida aggiornate sui parametri di sicurezza minimi e sugli algoritmi da deprecare.

---

## Cifrari a Flusso (Stream Ciphers)

I cifrari a flusso simulano il funzionamento dell'OTP generandone un'approssimazione pratica:

1. Si parte da una chiave corta $k$ e da un valore unico chiamato **nonce** (*number used once*).
2. Chiave e nonce formano il **seme** (*seed*) per un **Generatore Pseudo-Casuale** (**PRG** - *Pseudo-Random Generator*).
3. Il PRG espande il seme generandone un flusso di chiave (*keystream*) della lunghezza desiderata:

$$
c = m \oplus \text{PRG}(k, \text{nonce})
$$

$$
m = c \oplus \text{PRG}(k, \text{nonce})
$$

![[Pasted image 20261211111129.png]]

### Ruolo fondamentale del Nonce e vulnerabilità:
- **Perché serve il nonce?** Perché dato lo stesso seme $(k, \text{nonce})$, un PRG deterministico produrrà **sempre lo stesso identico keystream**. Se si riusa lo stesso nonce con la stessa chiave, si ricade nel disastro del riuso della chiave OTP ($c_1 \oplus c_2 = m_1 \oplus m_2$). *(Un celebre bug di questo tipo è avvenuto in vecchie versioni di Microsoft Office).*
- **Mancanza di integrità (Malleabilità)**: i cifrari a flusso non offrono alcuna garanzia di integrità. Se un attaccante modifica il $i$-esimo bit del testo cifrato ($c_i \oplus 1$), il corrispondente bit del testo decifrato in chiaro risulterà invertito ($m_i \oplus 1$).

---

## Cifrari a Blocchi e Modalità Operative

A differenza dei cifrari a flusso, i **cifrari a blocchi** elaborano i dati dividendo il messaggio in blocchi di dimensione fissa (es. 128 bit per **AES**).

- **Standard attuali**: **AES** (Advanced Encryption Standard), con blocco da 128 bit e chiavi da 128, 192 o 256 bit. È ottimizzato in hardware tramite le istruzioni CPU `AES-NI`.
- **Cifrari storici/deprecati**: **DES** (blocco 64 bit, chiave 56 bit - rotta!), **3DES** (uso di tre chiavi DES, fortemente sconsigliato).

> [!warning] Un cifrario a blocchi NON è uno schema di cifratura completo!
> Un cifrario a blocchi è solo una primitiva matematica deterministica priva di IV/nonce che lavora su un singolo blocco. Per cifrare messaggi di lunghezza arbitraria occorre abbinarlo a una **modalità operativa** (*mode of operation*).

### Le Modalità Operative Principali

#### 1. ECB (Electronic Codebook) — INSICURA
Ogni blocco del messaggio in chiaro viene cifrato in modo completamente indipendente dagli altri:

$$c_i = \text{E}_k(m_i)$$

![[Pasted image 20261211111959.png]]

- **Vulnerabilità critica**: blocchi in chiaro identici producono blocchi cifrati identici. Questo lascia chiaramente visibile la struttura statistica del messaggio (es. la famosa immagine del "Pinguino di Tux" cifrata in ECB rimane perfettamente riconoscibile!).

#### 2. CBC (Cipher Block Chaining)
Ogni blocco di testo in chiaro $m_i$ viene messo in **XOR con il blocco cifrato precedente** $c_{i-1}$ prima di passare per l'algoritmo di cifratura. Il primo blocco viene messo in XOR con un **Vettore di Inizializzazione (IV)** casuale e imprevedibile:

$$c_1 = \text{E}_k(m_1 \oplus \text{IV}) \qquad c_i = \text{E}_k(m_i \oplus c_{i-1})$$

![[Pasted image 20261211112021.png]]

- In decifratura: $m_i = \text{D}_k(c_i) \oplus c_{i-1}$ (e $m_1 = \text{D}_k(c_1) \oplus \text{IV}$).
- **Proprietà**: ogni blocco cifrato dipende da tutti i blocchi in chiaro precedenti.

#### 3. CTR (Counter Mode)
La modalità CTR **trasforma un cifrario a blocchi in un cifrario a flusso**.
L'algoritmo cifra la concatenazione di un `nonce` e di un `contatore` incrementale ($0, 1, 2, \dots$) per generare il flusso di chiave:

$$c_i = m_i \oplus \text{E}_k(\text{nonce} \parallel i)$$

![[Pasted image 20261211112210.png]]

- **Vantaggi**: altamente parallelizzabile sia in cifratura che in decifratura.
- **Regola tassativa**: come per tutti i cifrari a flusso, **mai riusare la coppia (chiave, nonce)**.

---

# 3. Funzioni di Hash e MAC

## Integrità crittografica e proprietà degli Hash

Una **funzione di hash crittografica** è un algoritmo deterministico e privo di chiave che mappa un messaggio di lunghezza arbitraria in una stringa di lunghezza fissa (chiamata **digest** o *impronta digitale*):

$$H(m) \to \text{digest}$$

### Integrità non crittografica vs crittografica
- **Integrità non crittografica (Checksum/CRC/Parità)**: serve solo a rilevare alterazioni **accidentali** causate da rumore di canale o guasti di trasmissione. Non offre alcuna sicurezza contro un avversario consapevole.
- **Integrità crittografica (Hash)**: deve garantire che un avversario non possa alterare il messaggio o trovarne uno alternativo con lo stesso digest.

### Proprietà di sicurezza fondamentali delle funzioni di hash:
1. **Unidirezionalità (*Pre-image resistance*)**: dato un digest $d$, è computazionalmente irrealizzabile trovare un messaggio $m$ tale che $H(m) = d$.
2. **Resistenza alla seconda controimmagine (*Second pre-image resistance*)**: dato un messaggio $m_1$, è computazionalmente irrealizzabile trovare un secondo messaggio diverso $m_2 \neq m_1$ tale che $H(m_1) = H(m_2)$.
3. **Resistenza alle collisioni (*Collision resistance*)**: è computazionalmente irrealizzabile trovare una qualsiasi coppia di messaggi distinti $m_1 \neq m_2$ tali che $H(m_1) = H(m_2)$.

### Algoritmi di Hash principali:
- **MD5**: 128 bit, **deprecata e completamente insicura** (collisioni trovate in pochi secondi).
- **SHA-1**: 160 bit, **deprecata** (collisioni pratiche dimostrate dal 2017).
- **SHA-2**: famiglia sicura (SHA-224, SHA-256, SHA-384, SHA-512). Molto diffusa (es. SSL/TLS, Git).
- **SHA-3 (Keccak)**: basata su architettura a spugna (*sponge construction*), standardizzata nel 2015 come alternativa indipendente a SHA-2.

---

## Hashing delle Password (Sale e Funzioni Lente)

Salvare le password degli utenti in chiaro in un database è un grave errore metodologico. In caso di *data breach*, un attaccante otterrebbe immediatamente l'accesso a tutti gli account.

Tuttavia, applicare semplicemente una funzione di hash standard (es. $H(\text{password})$) è altrettanto vulnerabile ad attacchi a dizionario o tramite **Rainbow Tables** (tabelle precalcolate di hash), consentendo di testare centinaia di milioni di password al secondo tramite GPU/ASIC.

 Per proteggere le password salvate si usano due contromisure:

### 1. Il Sale (*Salt*)
Il **sale** $s$ è una sequenza di bit casuali generata per ciascun utente e memorizzata **in chiaro** nel database insieme all'hash:

$$(\text{login}_i, \, s_i, \, H(s_i \parallel \text{password}_i))$$

- **Effetto**: vanifica le tabelle precalcolate (rainbow tables) e garantisce che due utenti con la stessa password abbiano hash completamente diversi nel database.

### 2. Funzioni Lente (*Memory-Hard Hash Functions*)
Le funzioni di hash tradizionali (es. SHA-256) sono state progettate per essere estremamente veloci in hardware. Per l'hashing delle password si utilizzano algoritmi appositamente progettati per essere **computazionalmente costosi** e impegnativi in termini di memoria RAM (*memory-hard*), impedendo l'accelerazione massiva su GPU o chip ASIC dedicati:

- **Algoritmi consigliati**: **bcrypt**, **scrypt**, **Argon2** (vincitore della Password Hashing Competition), **yescrypt**.
- **Esempio in Linux**: il file `/etc/shadow` memorizza l'hash con il prefisso del tipo di algoritmo (es. `$6$` per SHA-512 iterato, `$y$` per yescrypt).

---

## MAC e Attacchi di Replay

Un **MAC** (Message Authentication Code) è una funzione basata su una **chiave simmetrica condivisa** che garantisce sia l'**integrità** che l'**autenticità** del messaggio:

$$\text{MAC}(k, m) \to \text{tag}$$

Il mittente invia $(m, \text{tag})$. Il destinatario re-calcola $\text{MAC}(k, m)$ con la propria chiave $k$ e verifica che coincida con il tag ricevuto.

> [!warning] Differenza cruciale tra Hash e MAC
> - Le **funzioni di hash** NON usano alcuna chiave segreta (chiunque può ricalcolare l'hash di un messaggio).
> - I **MAC** usano una **chiave segreta condivisa** $k$ (solo chi possiede la chiave può generare o verificare un tag valido).

**Realizzazioni standard di MAC**:
- **HMAC**: basato su funzioni di hash (es. HMAC-SHA256).
- **CMAC / CBC-MAC**: basato su cifrari a blocchi (es. AES-CMAC).
- **Poly1305**: MAC ad altissime prestazioni comunemente abbinato a ChaCha20.

### MAC ed Attacchi di Replay (Replay Attack)
Il MAC garantisce solo che il messaggio sia stato generato da chi possiede la chiave simmetrica, ma **non impedisce a un attaccante di catturare un messaggio valido e rispedirlo più volte** al destinatario (*attacco di replay*).

> **Esempio:** Eve intercetta il messaggio cifrato e autenticato con MAC *"Accredita 1.000€ sul conto di Carl"* inviato da Alice alla banca. Eve non può modificare il messaggio né rompere il MAC, ma può rinviarlo 100 volte alla banca per far eseguire 100 bonifici distinti!

### Contromisura agli attacchi di replay:
La protezione dai riusi viene implementata nei protocolli di livello superiore (es. TLS o livello applicativo) inserendo nel messaggio un **numero di sequenza / contatore incrementale** o un **nonce/timestamp** che viene coperto dal calcolo del MAC:

$$\text{MAC}(k, \, \text{ID}_{\text{univoco}} \parallel m)$$

Il destinatario tiene traccia dell'ultimo ID ricevuto e scarta immediatamente qualsiasi messaggio recante un ID già visto o non valido.

---

# 4. Crittografia Asimmetrica

La **crittografia asimmetrica** (o a chiave pubblica) supera il vincolo della distribuzione preventiva delle chiavi simmetriche introducendo il concetto di **coppia di chiavi** sbilanciata:

- **Chiave Pubblica ($pk$)**: distribuita liberamente a tutti gli interlocutori.
- **Chiave Segreta / Privata ($sk$)**: custodita gelosamente e nota esclusivamente al proprietario.

---

## Funzioni Trapdoor e problemi matematici

La sicurezza della crittografia asimmetrica si basa sulle **funzioni trapdoor** ("a botola"): funzioni matematiche facili da calcolare in un senso, ma computazionalmente difficilissime da invertire a meno di non conoscere una specifica informazione segreta (la *trapdoor*).

- **In direzione diretta (o con la segreta $sk$)**: complessità **polinomiale** (facile).
- **Inversione senza segreto**: complessità **esponenziale** (praticamente impossibile).

### I due principali problemi matematici alla base dei cifrari asimmetrici:

1. **Fattorizzazione di interi (RSA)**:
   Dati due numeri primi grandi $p$ e $q$, calcolare il loro prodotto $n = p \cdot q$ è banale; viceversa, dato $n$, risalire ai fattori primi originali $p$ e $q$ è un problema estremamente difficile.
2. **Logaritmo Discreto (Diffie-Hellman, DSA, Curve Ellittiche)**:
   Dato un gruppo ciclico d'ordine primo $p$ con generatore $g$:
   - Calcolare $y = g^x \bmod p$ conoscendo $x$ è immediato.
   - **Problema del Logaritmo Discreto**: noto $g^y$, è computazionalmente irrealizzabile calcolare $y$.

---

## Scambio di chiavi Diffie-Hellman e attacco MitM

Il protocollo di **Diffie-Hellman (DH)** consente a due utenti (Alice e Bob) di concordare una **chiave simmetrica condivisa** comunicando su un canale insicuro, senza essersi mai incontrati prima e senza trasmettere il segreto sul canale.

### Funzionamento del protocollo Diffie-Hellman:
1. Alice e Bob concordano pubblicamente un gruppo con generatore $g$ e modulo $p$.
2. Alice sceglie un segreto casuale $a$, calcola $A = g^a \bmod p$ e lo invia a Bob.
3. Bob sceglie un segreto casuale $b$, calcola $B = g^b \bmod p$ e lo invia ad Alice.
4. Entrambi calcolano lo stesso segreto condiviso:
   - Alice calcola: $B^a = (g^b)^a = \mathbf{g^{ab}} \bmod p$
   - Bob calcola: $A^b = (g^a)^b = \mathbf{g^{ab}} \bmod p$

Un attaccante passivo (*Eve*) vede passare $g^a$ e $g^b$, ma a causa dell'ipotesi di difficoltà del problema di Diffie-Hellman (**CDH/DDH**), non può calcolare $g^{ab}$.

### Vulnerabilità: Attacco Man-in-the-Middle (MitM)
Il protocollo Diffie-Hellman base **non autentica le parti**. Un attaccante attivo (*Eve*) posizionato sul canale può intercettare le comunicazioni e sostituire i valori $g^a$ e $g^b$ con i propri valori $g^{a'}$ e $g^{b'}$, instaurando due sessioni DH separate (una con Alice e una con Bob) ed effettuando la decifratura e ri-cifratura al volo di tutto il traffico.

> [!important] Soluzione: Scambio di chiavi autenticato
> Per sconfiggere l'attacco MitM occorre **autenticare i messaggi di scambio** combinando Diffie-Hellman con le **Firme Digitali** (es. Alice e Bob firmano con la propria chiave privata $sk$ i rispettivi valori $g^a$ e $g^b$).

---

## Firma Digitale e Non Ripudio

La **firma digitale** è l'equivalente elettronico della firma autografa, realizzata tramite crittografia asimmetrica:

$$\text{Firma}(sk_{\text{Alice}}, m) \to \sigma$$

$$\text{Verifica}(pk_{\text{Alice}}, m, \sigma) \to \{\text{Vero}, \text{Falso}\}$$

![[Pasted image 20261211122233.png]]

### Garanzie della Firma Digitale:
1. **Autenticità e Integrità**: dimostra che il messaggio è stato creato da chi possiede la chiave segreta $sk$ e che non è stato alterato.
2. **Verificabilità Pubblica**: chiunque possieda la chiave pubblica $pk_{\text{Alice}}$ può verificare la validità della firma.
3. **Non Ripudio (*Non-repudiation*)**: poiché la chiave segreta $sk_{\text{Alice}}$ è custodita ed esclusiva di Alice, Alice non può negare di aver firmato quel messaggio.

---

## Cifratura Asimmetrica e Schemi Ibridi

La cifratura asimmetrica pura (es. RSA) è **molto lenta** dal punto di vista computazionale e richiede l'uso di chiavi di grandi dimensioni. Pertanto, nei sistemi reali non si cifrano mai grandi volumi di dati direttamente con la chiave pubblica.

Si utilizzano invece **Schemi di Cifratura Ibrida** (come nei Key Encapsulation Mechanisms - **KEM**):

![[Pasted image 20261211122500.png]]

1. Per inviare dati a Bob, Alice genera al volo una **chiave simmetrica temporanea** $k$ (chiave di sessione).
2. Alice cifra $k$ usando la **chiave pubblica di Bob** ($pk_{\text{Bob}}$) tramite cifratura asimmetrica.
3. Alice cifra il messaggio reale $m$ usando la chiave simmetrica $k$ (es. con AES-GCM).
4. Bob riceve il pacchetto, usa la sua **chiave privata** ($sk_{\text{Bob}}$) per decifrare $k$, e infine usa $k$ per decifrare velocemente il messaggio.

---

# 5. Infrastruttura a Chiave Pubblica (PKI)

La crittografia a chiave pubblica risolve il problema dello scambio delle chiavi, ma ne introduce uno nuovo: **Come fa Alice ad essere sicura che la chiave pubblica $pk_{\text{Bob}}$ appartenga davvero a Bob e non a un impostore?**

L'**Infrastruttura a Chiave Pubblica (PKI - Public Key Infrastructure)** è l'insieme di ruoli, politiche, hardware, software e procedure necessarie per creare, gestire, distribuire, utilizzare, archiviare e revocare **certificati digitali** in modo sicuro.

![[Pasted image 20261211123111.png]]

---

## Certificati Digitali (Standard X.509)

Un **certificato digitale** è un documento elettronico firmato da una terza parte fidata che lega in modo indissolubile l'identità di un'entità (persona, server, organizzazione) alla sua chiave pubblica.

Lo standard universale per i certificati PKI è **X.509** (attualmente nella versione 3).

### Contenuto di un certificato X.509:
- **Soggetto (*Subject / Distinguished Name - DN*)**: identifica il proprietario (Nome comune / FQDN del dominio es. `google.com`, Organizzazione, Paese).
- **Chiave Pubblica del Soggetto**: il materiale crittografico pubblico registrato.
- **Emittente (*Issuer*)**: la CA che ha rilasciato e firmato il certificato.
- **Periodo di Validità**: date limite **"Not Before"** (inizio validità) e **"Not After"** (data di scadenza).
- **Numero di Serie**: identificativo univoco assegnato dalla CA.
- **Scopo della chiave (*Key Usage*)**: specifica se il certificato serve per cifratura server, autenticazione client, firma di codice, ecc.
- **Firma Digitale della CA**: la firma applicata dall'autorità di certificazione sull'intero blocco dei dati.

---

## Autorità di Certificazione (CA) e Catena di Fiducia

Un'**Autorità di Certificazione (CA - Certificate Authority)** è una terza parte fidata (*Trust Anchor*) autorizzata a emettere certificati digitali.

### La Catena di Certificati (Certificate Chain / Hierarchy)
Far firmare tutti i certificati del mondo da un'unica CA centrale sarebbe inattuabile e rappresenterebbe un singolo punto di guasto (*Single Point of Failure*). La PKI adotta una **struttura gerarchica**:

1. **Root CA (CA Radice)**: l'autorità al vertice della piramide. Possiede un certificato **autofirmato**. Le chiavi pubbliche delle principali Root CA mondiali sono pre-installate e custodite all'interno dei sistemi operativi e dei browser web.
2. **Intermediate CA (CA Intermedie)**: certificate dalla Root CA (o da altre intermedie), hanno il compito operativo di emettere i certificati per i client ed i server finali.
3. **End-Entity Certificate**: il certificato finale del server web o dell'utente.

Per convalidare un sito web (es. HTTPS su `google.com`), il browser risale la **catena dei certificati** verificando la firma di ciascuna CA intermedia fino a raggiungere una **Root CA fidata** presente nel proprio archivio locale.

---

## Ciclo di Vita del Certificato e Revoca

### 1. Come si ottiene un certificato:
1. L'amministratore genera una coppia di chiavi sul proprio server (es. RSA 2048 bit). **La chiave segreta $sk$ non deve MAI uscire dal server**.
2. Viene creata una richiesta di firma certificato (**CSR - Certificate Signing Request**) contenente la chiave pubblica e i dati identificativi.
3. La CSR viene inviata alla CA, la quale valida l'identità del richiedente e restituisce il certificato firmato (.crt / .pem).

### 2. Revoca dei Certificati (CRL ed OCSP)
Se una chiave privata viene compromessa (es. furto del server o vulnerabilità come *Heartbleed*), il certificato deve essere invalidato **prima** della sua naturale data di scadenza.

Poiché il client non può modificare la data di scadenza del certificato, la PKI fornisce due meccanismi di revoca:

- **CRL (Certificate Revocation List)**: elenco dei numeri di serie dei certificati revocati, firmato e pubblicato periodicamente dalla CA. Il client scarica la lista aggiornata e controlla che il certificato non sia presente.
- **OCSP (Online Certificate Status Protocol)**: protocollo di rete in tempo reale in cui il client interroga direttamente il server della CA per chiedere lo stato di revoca di un singolo certificato specifico, riducendo l'uso di banda rispetto al download dell'intera CRL.
