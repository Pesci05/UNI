# Dispositivo mobile
Un dispositivo mobile ha **caratteristiche e funzioni diverse** rispetto a un dispositivo tradizionale come un PC/notebook, tra cui:
- **Comunicazioni** (vocali, testuali)
- **Memorizzazione dati** (rubrica, fotografie, comunicazioni scritte, agenda)
- **Cattura immagini, video e audio**
- **Navigazione internet**
- **Posta elettronica**
- **Navigatore GPS**
- **Applicazioni di terze parti** *(social network, produttività come Dropbox/Google Drive/Office, svago come radio/TV/giochi)*

Un dispositivo mobile può funzionare come:
- **Telefono cellulare**
	- **Informazioni di base**
		- IMEI
		- Versione software e hardware
		- Informazioni sulla rete
	- **Registrazione eventi**
		- Chiamate (ricevute, in uscita, perse)
		- Messaggi (inviati, ricevuti, non inviati, bozze)
		- Log accessi Wi-Fi
	- **Scheda SIM** *(MicroSIM, NanoSIM)*
		- IMSI
		- **Rubrica**
		- **SMS**
- **Rubrica**
	- **Informazioni sui contatti**
		- Nome, cognome, pseudonimo/soprannome, numero
		- Foto e suoneria personalizzata
		- Indirizzi fisici e altri campi personalizzabili (tra cui note)
		- Ultima data di modifica
	- **Gruppi**
		- Inclusione di un contatto in un gruppo
	- **Preferiti**
		- Inclusione di un contatto all'interno di una lista di selezione rapida
- **Agenda**
	- **Informazioni sugli eventi** *(descrizione, tipologia, data/ora di inizio/fine/allarme, ricorrenza, invitati)*
- **Strumento di messaggistica**
	- **Sistemi di messaggistica**
		- SMS (messaggi di testo)
		- MMS (messaggi multimediali)
		- Email
		- Chat
		- Messaggistica evoluta (WhatsApp, Telegram, ecc.)
	- **Dati rilevanti**
		- Contenuto del messaggio
		- Data e ora
		- Mittente e destinatario (eventualmente multipli)
		- Cancellazione del messaggio
- **Funzione di navigatore**
	- **Informazioni sulla navigazione**
		- Storico dei luoghi e coordinate GPS
		- Percorsi e destinazioni preferite
		- Indirizzi salvati
		- Ultima mappa visualizzata
	- **Altri luoghi rilevanti**
		- Metadati EXIF delle immagini
		- Localizzazioni in messaggistica (es. WhatsApp)
		- Localizzazioni in social network
- **Funzione di web client**
	- **Informazioni sulla navigazione web**
		- Cronologia
		- Pagine aperte e file scaricati
		- Storico ricerche sui motori di ricerca
		- Preferiti

## Dispositivi mobili vs Computer
Dal punto di vista informatico-forense, tra computer e dispositivi mobili **non c'è alcuna differenza**: il dispositivo mobile è un **sistema informatico a tutti gli effetti**. Infatti ha uno o più sistemi operativi, utilizza memorie interne (e talvolta esterne), comunica in rete e tratta dati digitali (cfr. [[04_Attendibilita_Prova_Digitale#Il dato informatico|dato informatico]] e [[06_ISO-IEC_27037#Dispositivi di memorizzazione|ISO/IEC 27037]]).

## Linea guida NIST
La Mobile Forensics consiste nell'uso di **metodi provati scientificamente** finalizzati a identificazione, raccolta, conservazione, validazione, analisi, interpretazione, documentazione e presentazione delle fonti di prova digitale *(DFRWS, 2001)*. Il riferimento metodologico principale è la linea guida **NIST SP 800-101 Rev. 1** (*Guidelines on Mobile Device Forensics*), da affiancare ai principi generali di [[05_Metodologia_Forense_NIST_ISO]].
![[Pasted image 20261207182507.png|535]]

## Modalità di trattamento
Il trattamento dei dati all'interno di dispositivi mobili può essere classificato in quattro modalità principali:

| Modalità | Caratteristiche operative | Dati recuperabili | Criticità e limiti |
| :--- | :--- | :--- | :--- |
| **Logica** | Utilizzo di un computer (via USB, Bluetooth, IrDA) o via rete, sfruttando le interfacce offerte dai produttori (es. backup). | Dati **visti** dall'utente (a condizione che i software abbiano le interfacce di comunicazione); eventualmente alcuni dati cancellati a seconda del dispositivo. | Non accede alle aree di memoria non allocate o ai dati di sistema protetti. |
| **Fisica** | Estrazione della sequenza di bit direttamente dal supporto (*bit-a-bit* o *quasi bit-a-bit*) mediante appositi strumenti hardware. | Dati grezzi dell'intera memoria, inclusi spazio non allocato e file cancellati (se non cifrati per file). | Richiede strumenti specifici per la lettura e l'interpretazione dei dati grezzi; spesso ostacolata dalla cifratura moderna. |
| **Ibrida (via *agent*)** | Installazione di un *agent* software sul dispositivo (simile a un trojan). | Numero di informazioni **maggiore** rispetto all'acquisizione logica, ma **non profondo** come quella fisica. | **Altera il reperto** (installazione di software esterno, seppur di pochi MB); possono mancare dati riservati del SO e dump della memoria. |
| **Fotografica** | Documentazione manuale tramite fotografie dello schermo del dispositivo. | Solo ciò che è visibile a schermo scorrendo il dispositivo. | Estremamente limitata, lenta e priva di metadati strutturati. |

>[!warning] In generale, **un'acquisizione di un dispositivo mobile non è una vera e propria copia forense** come nel caso della *disk forensics* (v. [[07_Acquisizione_Conservazione]]).

# Mobile forensics
Spesso i dati risultanti da un'analisi possono essere **rinvenuti** anche su **altri sistemi** (elementi di riscontro esterni, cfr. [[03_Principi_Informatica_Forense#Il ruolo del consulente tecnico|diffidenza e ricerca di riscontri]]):
- Email su computer o su server
- Elenco chiamate su tabulati telefonici
- Messaggi sui dispositivi degli interlocutori
- Geolocalizzazioni (approssimative) dai tabulati telefonici

La mobile forensics si articola in diverse fasi operative:

## 1. Valutazione
Come evidenziato in [[04_Attendibilita_Prova_Digitale]] e [[08_Valutazione_e_Presentazione#Valutare il reperto]], anche sui dispositivi mobili i dati possono essere **facilmente contraffatti** (motivo per cui è fondamentale cercare riscontri incrociati, ad esempio nei tabulati o sul dispositivo dell'interlocutore):
- **Applicazioni di falsificazione SMS:** es. *Fake Text Message* (Android) o *ActiveFile* (sui vecchi Symbian/Nokia), che consentono di inserire falsi messaggi in *Inbox, Sent, Draft, Outbox, Failed* impostando arbitrariamente numero del mittente, data, ora e testo.
- **Caller ID Spoofing:** servizi web/app (es. *SpoofCard*) che permettono di effettuare chiamate mascherando il numero chiamante.

## 2. Acquisizione
Nella mobile forensics esistono **5 livelli di acquisizione** (dal più superficiale al più profondo; nella pratica operativa delle slide i livelli *Logical* e *Advanced Logical* vengono spesso raggruppati insieme):
- **Esame manuale**
	- L'esaminatore scorre fisicamente il dispositivo e documenta i dati utilizzando fotografie dei contenuti.
- **Logical / [Advanced] Logical**
	- Estrazione logica dei dati visibili oppure estrazione **parziale** del file system:
		- su **iOS**: tramite backup + **AFC** (*Apple File Conduit*);
		- su **Android**: tramite backup + **MTP** (*Media Transfer Protocol*) + **ADB** (*Android Debug Bridge*).
- **Full File System (FFS)**
	- Estrazione completa del file system; richiede permessi di *root* / *jailbreak* tramite exploit costosi e spesso non pubblici.
- **Acquisizione fisica**
	- Ottenimento di tutti i dati del dispositivo, dal primo all'ultimo bit, direttamente dalla memoria.
	- Include metodi hardware invasivi/avanzati come **JTAG**, **ISP** e **chip-off**.

### Crittografia nei dispositivi mobili
Spesso la memoria è cifrata e le modalità cambiano in base al sistema operativo:
- **Android – Full Disk Encryption (FDE)**
	- Processo di codifica di tutti i dati dell'utente utilizzando una chiave crittografica (simile a BitLocker); introdotto in Android 4.4, il supporto è stato rimosso in Android 13.
	- La chiave di decrittografia è richiesta all'accensione del dispositivo.
	- Tutti i dati vengono crittografati insieme → avvio **più lento**.
- **Android – File-Based Encryption (FBE)**
	- Permette a file diversi di utilizzare **chiavi di crittografia diverse**, consentendo una codifica indipendente e avvii più rapidi (*Direct Boot*).
	- Introdotto sui dispositivi Android 10+ e supportato fino ad oggi; le chiavi sono custodite in un **Trusted Execution Environment (TEE)**.
	- Si divide in due aree/livelli:
		- **Credential Encrypted (CE):** i file sono disponibili soltanto **dopo** che l'utente ha sbloccato il dispositivo; rende il dispositivo molto sicuro e consente di gestire **più utenti** sullo stesso dispositivo (contiene i dati sensibili delle app).
		- **Device Encrypted (DE):** i file sono disponibili sia durante il **Direct Boot** sia dopo lo sblocco, rendendo le applicazioni di base disponibili immediatamente (contiene i dati di sistema essenziali).
	- **Implicazione forense critica:** il **recupero dei dati cancellati non è possibile**, poiché ogni file possiede la propria chiave di crittografia che viene eliminata nel momento stesso in cui il file viene cancellato.
- **iOS – Classi di protezione dati**
	- **Class A (Complete Protection):** la chiave è protetta con una chiave derivata dal passcode e dall'UID del dispositivo; dopo 10 secondi dal blocco del dispositivo, la chiave decrittografata viene cancellata e i dati diventano del tutto inaccessibili fino al successivo inserimento del passcode.
	- **Class B (Protected Unless Open):** se alcuni file devono essere scritti anche quando il dispositivo è bloccato, la chiave resta attiva fino a quando il **file non viene chiuso**.
	- **Class C (Protected Until First User Authentication):** si comporta come *Complete Protection*, ma la chiave decrittografata non viene rimossa dalla memoria quando il dispositivo è bloccato; è la classe predefinita per le app di terze parti.
	- **Class D (No Protection):** il file è protetto solo dall'UID del dispositivo/utente.

### Strumenti di acquisizione
- **Suite commerciali (premium):**
	- **Cellebrite INSEYETS UFED:** supporta il rilevamento automatico e flussi guidati (*Smart Flow* / *Device Wizard*). Prima di collegare un dispositivo Android sbloccato: estrarre la SIM e impostare la modalità Aereo; abilitare le *Opzioni sviluppatore* (7 tap sul *Numero di build*), attivare **Debug USB**, impostare la configurazione USB su **Trasferimento file (MTP)**, abilitare *Resta attivo* e disabilitare il blocco schermo.
	- **Oxygen Forensic Detective:** tramite *Device Extractor*, *Cloud Extractor* e *KeyScout* (permette anche di importare backup iTunes/ADB, estrazioni GrayKey, immagini fisiche/JTAG, ecc.).
- **Alternative gratuite:**
	- **Android:** **ADB** (*Android Debug Bridge*, da riga di comando) e **Android Triage** (tool basato su ADB per raccogliere info di sistema, bugreport, backup ADB, `/sdcard`, APK e dati dai *content provider*).
	- **iOS:** **iTunes / Dispositivi Apple** (generazione backup locale), **UFADE** (*Universal Forensic Apple Device Extractor*, per estrarre *Unified Logs*, *crash report*, *sysdiagnose* e *live syslogs*) e **Console su macOS** (visualizzazione dei *Unified Log* iOS).

## 3. Analisi
L'analisi dei dati estratti può essere svolta tramite suite commerciali (es. **INSEYETS UFED PA**, **Oxygen Detective**) oppure tramite strumenti gratuiti e open source:
- **ALEAPP** (*Android Logs Events And Protobuf Parser*) per acquisizioni Android.
- **iLEAPP** (*iOS Logs Events And Plists Parser*) per acquisizioni iOS.

---

# Cell site analysis
La mobile forensics si estende anche all'analisi di rete tramite la **cell site analysis**: un'analisi finalizzata alla **geolocalizzazione** dell'utente basata sulle antenne (celle) a cui il dispositivo mobile si collega. Misurando il **raggio di copertura** delle antenne, si cerca di valutare se la posizione rilevata sia **compatibile o incompatibile** con la presenza/le abitudini dell'utilizzatore abituale.

## Rete GSM: componenti
La rete GSM è strutturata in quattro macro-componenti:
1. **Stazione Mobile (Mobile Station, MS):** terminale utilizzato dall'abbonato per la richiesta di un servizio. È composta da:
	- **Terminale mobile (Mobile Equipment, ME):** comprende l'hardware e il software necessari, identificati univocamente da un numero di serie detto **IMEI** (*International Mobile Equipment Identity*).
	- **Scheda SIM (Subscriber Identity Module):** modulo con chip dotato di microprocessore e memoria; contiene i dati di **abbonamento**, gli **algoritmi** e le **chiavi** di autenticazione e cifratura. Ogni SIM ha un proprio numero di serie e può essere protetta da un **PIN** (*Personal Identification Number*).
2. **Stazione Base (Base Station Subsystem, BSS):** gestisce la parte radio, comprende l'assegnazione delle frequenze e la decisione di handover. È formata da:
	- **Base Transceiver Station (BTS):** realizza i canali di comunicazione (traffico e segnalazione) verso le MS, svolgendo tutte le funzioni trasmissive dell'interfaccia radio; in termini funzionali fornisce la copertura radio a una cella.
	- **Base Station Controller (BSC):** controlla la parte radio della rete e gestisce il BSS e le connessioni verso il sottosistema NSS.
3. **Sottosistema di rete (Network Switching Subsystem, NSS):** fa capo al Centro di Commutazione (**MSC**, *Mobile services Switching Center*) e realizza la connessione tra l'utente mobile e le altre reti (fisse e mobili).
4. **Sottosistema di esercizio e manutenzione (Operation and Support Subsystem, OSS):** adibito al corretto funzionamento e controllo operativo della rete.

## Copertura del territorio e BTS
Ogni **cella** ha una **propria estensione** geografica e una **propria forma**, determinate dalla **localizzazione** e dal **dimensionamento** di ciascuna stazione radio base, permettendo la suddivisione del territorio in **celle**.

In ogni punto fisico si possono ricevere più segnali contemporaneamente.
>[!info] È **scorretto geolocalizzare** con precisione qualcuno in un'area delimitata basandosi esclusivamente sulla connessione a **una singola antenna/cella**.

![[Pasted image 20261207210844.png]]

La copertura di ogni BTS **non è circolare a 360°**, ma copre una specifica "fetta" (settore, es. **60° o 120°**). Per garantire una copertura circolare si posizionano più BTS che si dividono le "fette".
![[Pasted image 20261207211011.png|240]]
Quando un dispositivo si aggancia a una BTS, si aggancia a una specifica fetta: questo permette quantomeno di sapere in che **rapporto di direzione** si trova rispetto alla BTS.

## Linee di handover e tipologie di handover
Esiste una **linea di handover**, cioè una linea immaginaria che indica il punto di cambio di potenza del segnale BTS (non indica un punto di passaggio automatico da una BTS all'altra).
![[Pasted image 20261207211307.png|527]]
L'uso di più linee di handover permette di definire approssimativamente la spartizione del territorio tra le BTS.

>[!Info] **Handover**: operazione di passaggio della connessione di un dispositivo mobile da una BTS all'altra.

L'handover si verifica principalmente per due ragioni, riassunte nella tabella seguente:

| Tipo di handover | Cause | Come avviene | Vantaggi | Problematiche |
| :--- | :--- | :--- | :--- | :--- |
| **Handover di salvataggio** | Deterioramento della qualità del servizio radio al di sotto della soglia di allarme *(caso tipico: viaggio/spostamento)*. | 1. Il dispositivo avverte riduzione del segnale.<br>2. Identifica una BTS con segnale più intenso.<br>3. Si aggancia alla nuova BTS. | Possibilità di proseguire la comunicazione anche in movimento. | Tempo di decisione ed esecuzione critico per la continuità; decisioni affrettate possono essere controproducenti *(es. ostacolo temporaneo)*. |
| **Handover di confinamento** | Area sovraffollata, frequente in zone densamente popolate *(caso tipico: centro città, evento sportivo/stadio)*. | 1. Il dispositivo avverte affollamento nella BTS attuale.<br>2. Identifica una BTS meno affollata.<br>3. Si aggancia alla nuova BTS (anche se non è la migliore per potenza). | Riduzione consumo energetico, riduzione interferenze, miglioramento qualità e distribuzione più omogenea del carico. | **Il dispositivo potrebbe collegarsi a BTS anche molto lontane dal luogo fisico in cui si trova.** |

### Errori comuni nell'interpretazione dei tabulati e dell'handover
- *"Un handover indica sempre uno spostamento"* → **FALSO** (es. handover di confinamento mentre si è fermi allo stadio).
- *"Trovandosi fermo nello stesso luogo, non può verificarsi handover"* → **FALSO** (può avvenire per confinamento).
- *"Il tabulato telefonico chiarisce che tipo di handover ho subito"* → **FALSO** (il tabulato indica solo la BTS a cui il dispositivo era agganciato in un dato momento; l'esame della sequenza di agganci può solo aiutare a dedurre eventuale movimento).
- *"Un handover da BTS A a BTS B indica uno spostamento da A a B"* → **DIPENDE**: occorre verificare se le direzioni di copertura di A e B hanno aree di sovrapposizione (se sì, l'utente può essere fermo o in movimento; se no, indica sicuramente uno spostamento).

## Considerazioni finali sull'analisi
- La determinazione reale delle linee di handover andrebbe eseguita sul campo tramite **misuratori di campo** e campionamenti nell'area di interesse.
- Per verificare la compatibilità degli spostamenti è utile costruire una **tabella spazio-temporale degli eventi** (con *Luogo, Evento, Orario, Percorrenza stimata*).
- **Valore probatorio:** la documentazione del traffico telefonico ha inizialmente un **mero valore indiziario**; vanno sempre individuati ulteriori elementi di riscontro (cfr. [[03_Principi_Informatica_Forense#Il ruolo del consulente tecnico]]).

