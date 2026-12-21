# PLC e automazione industriale

> Nota derivata da [[Informatica industriale]] — macro-argomento: **Programmable Logic Controllers, architettura hardware, I/O, sensori/attuatori, alimentazione, standard IEC 61131-3 e programmazione PLC**.

> **Riferimenti corso:** [[05 - Programmable logic controllers.pdf]] · [[06 - PLC programming.pdf]] · Lab: [[Lab_Codesys.pdf]]

---

## 1. Cosa è un PLC

**PLC** = *Programmable Logic Controller* (nati a fine anni '60 per sostituire quadri a relè cablati).  
Controllori progettati per **stretta interazione con dispositivi elettrici**: sensori, attuatori, interruttori, relè.

### Differenze vs Microcontrollori / Microprocessori (MCU/MPU)

| Aspetto | PLC | MCU/MPU |
|---------|-----|---------|
| **Target utente** | Non informatici (elettricisti, manutentori) | Sviluppatori software |
| **Linguaggi** | Grafici (Ladder, FBD, SFC) e testuali (ST, IL) — standard IEC 61131-3 | C, C++, Rust, Python… |
| **Operazioni** | Semplici e ripetitive: aritmetica, logica, timer, contatori | Complesse, generiche |
| **Riprogrammabilità** | Online, senza sostituire HW dedicato | Richiede toolchain e riprogrammazione flash |
| **Architettura** | Semplice, **no OS**, esecuzione ciclica deterministica | RTOS / Linux / bare-metal |
| **Affidabilità** | **Più affidabili** (meno crash, watchdog HW, diagnostica/ridondanza) | Dipende da design SW e HW |
| **Ambiente** | **Robusti**: vibrazioni, -40÷70°C, umidità, disturbi EMI | Commerciale/industriale (serve protezione) |
| **I/O nativi** | **Ricchi**: digitali, analogici, relè, contatori veloci | Limitati, servono shield/espansioni |

> [!warning] Nota sulla sicurezza (Cybersecurity)
> Proprio perché hanno un'architettura semplice, **nessun sistema operativo** (e quindi spesso nessuna protezione/autenticazione avanzata) e sono sempre più **connessi in rete**, i PLC tradizionali possono essere facilmente vulnerabili ad attacchi informatici (*"can easily be hacked"*, cfr. slide 05).

---

## 2. Struttura hardware PLC

```
┌─────────────────────────────────────┐
│            CPU MODULE               │
│  ┌─────────┐  ┌─────────────────┐  │
│  │Processor│  │   Memory (I/D)  │  │
│  │  (MPU)  │  │  (RAM, Flash,   │  │
│  │         │  │   EEPROM)       │  │
│  └────┬────┘  └────────┬────────┘  │
│       │                │           │
│       └──────┬─────────┘           │
│              ▼                     │
│       ┌─────────────┐              │
│       │  Backplane  │◄── Bus dati/indirizzi/controllo
│       │   Bus       │              │
│       └──────┬──────┘              │
└──────────────┼──────────────────────┘
               │
     ┌─────────┼─────────┐
     ▼         ▼         ▼
┌────────┐ ┌────────┐ ┌────────┐
│ I/O    │ │ I/O    │ │ Comm   │
│ Digital│ │ Analog │ │ Module │
└────────┘ └────────┘ └────────┘
```

Componenti principali dell'architettura:
- **Processor (CPU)**: esegue il ciclo di scansione del programma utente e gestisce bus I/O e diagnostica.
- **Memoria I/D**: contiene programma utente, tabella immagine degli ingressi/uscite e dati interni (RAM volatile + Flash/EEPROM non volatile).
- **Moduli I/O**: interfacciano la CPU con **"the bad world"** (tensioni alte, rumore, sovratensioni, disturbi):
  - **Input module**: **isolamento** galvanico + **buffering** (campiona e stabilizza gli ingressi).
  - **Output module**: **latch** (mantiene stabile lo stato di uscita tra un ciclo e l'altro) + stadi driver/relè.
- **Communication module**: connessione verso altri PLC, SCADA/HMI, fieldbus e interfaccia di programmazione.
- **Power supply**: alimenta CPU e backplane.

> **Schema slide:** ![[Pasted image 20261117102522.png]]

---

## 3. Sistema I/O — Ingressi e Sensori

### Input — Isolamento galvanico e condizionamento
> [!important] Principio chiave dell'optoisolamento
> I segnali di campo possono avere tensioni **molto superiori** alla logica interna del PLC (da 5 V fino a 240 V) o contenere disturbi e sovratensioni pericolose.  
> **Soluzione:** **optoisolatori (optocoupler)**, trasformatori o barriere galvaniche.
> - Un segnale in ingresso pilota un **LED** interno;
> - la luce attiva un **fototransistor** sul lato logica (amplificando il segnale);
> - **non esiste collegamento elettrico diretto** (né massa in comune!) tra il campo (*"the bad world"*) e la CPU.

> **Schema slide:** ![[Pasted image 20261117102704.png]]

### Sensori (trasduttori) — Parametri di qualità
Un sensore converte una grandezza fisica in un segnale elettrico **discreto/digitale** (facile da gestire) o **analogico** (richiede conversione A/D).

| Parametro | Significato | Esempio / Nota |
|-----------|-------------|----------------|
| **Accuratezza** (*Accuracy*) | Scarto max tra valore misurato e reale (a regime) | Termometro: ±0.1 °C |
| **Range** | Intervallo min/max misurabile | Es. -10 °C ÷ +20 °C |
| **Tempo di risposta** | Ritardo per raggiungere lo *steady state* dopo una variazione | Dinamica del sensore |
| **Sensibilità** (*Sensitivity*) | $\Delta\text{output} / \Delta\text{input}$ (guadagno) | Termocoppia: $10\,\mu\text{V}/^\circ\text{C}$ |
| **Stabilità** | Deriva nel tempo / temperatura a ingresso costante | Drift |
| **Ripetibilità** | Coerenza di misure ripetute nelle stesse condizioni | Sensibilità alle variazioni ambientali |
| **Reliability** | Affidabilità nel tempo (MTTF, frequenza di guasto) | Resistenza a usura/stress |

### Tipi comuni di sensori industriali
- Interruttori meccanici e di prossimità (es. induttivi, ultrasuoni)
- Sensori fotoelettrici
- Encoder (spostamento/posizione lineare o angolare)
- Temperatura (termocoppie, RTD)
- Posizione / distanza
- Deformazione (*strain*)
- Pressione
- Livello di liquidi / portata (*fluid flow*)

### Smart Sensor (tendenza recente)
- **Condizionamento on-board**: isolamento e buffering già integrati; output sicuro e digitale.
- **Elaborazione locale**: possono includere microprocessore e piccola **EEPROM** (linearizzazione, compensazione temperatura, diagnostica).
- **Output ingegnerizzato**: dato già pronto (es. 4–20 mA scalato, Modbus, IO-Link) — il PLC evita conversioni SW.
- **Interfaccia standard**: es. **IEEE 1451.4**.

---

## 4. Sistema I/O — Uscite e Attuatori

### Latch e stadi di potenza
Il canale di uscita memorizza il valore in un **latch** (mantiene stabile l'uscita tra un ciclo di scansione e l'altro), poi pilota lo stadio di potenza verso il carico:

| Tipo di uscita | Caratteristiche | Pro / Contro | Applicazioni tipiche |
|----------------|-----------------|--------------|----------------------|
| **Relè** (elettromeccanico) | Isolamento galvanico nativo, **AC/DC**, bassa velocità (~10 Hz) | Pilota alte tensioni/correnti con segnale basso (es. 5 V → 220 V), ma ha usura meccanica | Carichi AC, commutazioni lente, sicurezza |
| **Transistor** (BJT/MOSFET) | Solo **DC**, switching veloce (kHz–MHz), **optoisolato** | Nessuna usura meccanica; **sensibile a sovracorrente** (può rompersi), serve diodo di *flyback* su carichi induttivi | PWM, motori stepper, carichi DC veloci |
| **Triac** | Solo **AC**, **optoisolato**, zero-crossing | Nessuna parte mobile; **sensibile a sovracorrente** | Resistenze, lampade, motori AC monofase |

### Richiamo sui relè
- Una **bobina (*solenoid coil*)** a bassa tensione genera un campo magnetico che commuta meccanicamente un contatto ad alta tensione/corrente.
- Due configurazioni fondamentali:
  - **NO** (*Normally Open*): aperto a riposo, si chiude quando la bobina è eccitata.
  - **NC** (*Normally Closed*): chiuso a riposo, si apre quando la bobina è eccitata.

### Attuatori tipici
- Relè/contattori (on/off carichi elettrici)
- Elettrovalvole (*solenoid valves*, apri/chiudi)
- Motori DC e AC (con convertitori/inverter)
- Motori passo-passo (*stepper*)
- Lampade, buzzer, cilindri pneumatici/idraulici

> **Schema slide:** ![[Pasted image 20261117103250.png]]

---

## 5. Alimentazione I/O — Sourcing vs Sinking

Per dispositivi DC occorre stabilire **chi fornisce la corrente** al circuito (*sourcing*) e **chi la riceve verso massa** (*sinking*).

| Modalità | Chi fornisce corrente | Schema tipico (uscita PLC) |
|----------|-----------------------|----------------------------|
| **Sourcing (PNP)** | Il modulo PLC **fornisce** corrente (`+Vdc`) al carico, collegato a GND | `PLC OUT (+Vdc) ───[LOAD]─── GND` |
| **Sinking (NPN)** | Il carico è a `+Vdc` e il modulo PLC **assorbe** corrente verso GND | `+Vdc ───[LOAD]─── PLC OUT (GND)` |

Stesso principio vale per gli **ingressi**:
- Modulo ingresso **Sourcing**: è il modulo PLC ad alimentare il sensore.
- Modulo ingresso **Sinking**: è il dispositivo esterno (sensore) a fornire la corrente verso l'ingresso del PLC.

> [!warning] Regola di compatibilità (attenzione d'esame!)
> Un dispositivo **sourcing** va accoppiato con un ingresso/modulo **sinking** (e viceversa)!  
> Esempio classico: un **sensore PNP** (*sourcing*, fornisce +24 V) richiede un **modulo di ingresso PLC sinking** (che chiude verso GND); un **sensore NPN** (*sinking*) richiede un **modulo di ingresso PLC sourcing**.

---

## 6. Standard IEC 61131 e linguaggi di programmazione

Prima dello standard **IEC 61131** (prima versione 1993, rev. 2013), ogni costruttore usava varianti proprietarie (soprattutto di Ladder).

### Struttura dello standard IEC 61131
- **Parte 1**: terminologia e concetti generali
- **Parte 2**: requisiti hardware (elettrici/meccanici) e verifica/testing
- **Parte 3**: **linguaggi di programmazione** (5 standard)
- **Parte 4**: guida a scelta, installazione e manutenzione
- **Parte 5**: comunicazione (MMS — *Manufacturing Messaging Specification*)
- **Parte 6**: comunicazione su fieldbus e standard industriali
- **Parte 7**: *fuzzy control*
- **Parte 8**: linee guida di sviluppo software

### I 5 linguaggi IEC 61131-3

| Linguaggio | Tipo | Origine / Stile |
|------------|------|-----------------|
| **LD** (*Ladder Diagram*) | Grafico | Schemi elettrici a relè (per tecnici non informatici) |
| **FBD** (*Function Block Diagram*) | Grafico | Blocchi funzionali dall'elettronica digitale |
| **SFC** (*Sequential Function Chart*) | Grafico | Stile reti di Petri / macchine a stati sequenziali |
| **IL** (*Instruction List*) | Testuale | Tipo Assembly (deprecato nella 3ª edizione) |
| **ST** (*Structured Text*) | Testuale | Procedurale, ispirato a Pascal / Basic / VB |

---

## 7. Ciclo di scansione (*Scan Cycle*)

Il PLC non esegue il programma "una volta sola", ma in un **loop deterministico infinito**:

```mermaid
flowchart LR
    A["1. Read Inputs<br/>(salva in memoria immagine)"] --> B["2. Execute Program<br/>(top-left → bottom-right)"]
    B --> C["3. Update Outputs<br/>(scrive latch di uscita)"]
    C --> A
```

- **Durata tipica**: ~**1 ms per 1 KB** di programma, quindi tipicamente **10–50 ms** per ciclo.
- Garantisce **coerenza degli ingressi**: durante tutta l'esecuzione del ciclo si legge lo stesso snapshot salvato in memoria, e le uscite fisiche vengono aggiornate solo alla fine.
- Equivalente concettuale del *super-loop* bare-metal nei sistemi embedded (cfr. [[Concorrenza e sincronizzazione]]).

---

## 8. Ladder Diagram (LD)

Rappresenta un programma come uno schema elettrico a contatti:
- **Power rails**: due linee verticali laterali (alimentazione). Il flusso logico (*power flow*) va da **sinistra verso destra** e dall'**alto verso il basso**.
- **Rung** (piolo): linea orizzontale che collega i rail. Ogni rung contiene uno o più **contatti (ingressi)** e termina con una **bobina / output (coil)**.
- **END rung**: marca la fine del programma nel ciclo di scansione.

### Simboli principali
| Simbolo | Nome | Significato |
|---------|------|-------------|
| `──\| \|──` | **NO** (*Normally Open*) | Chiude (passa segnale) quando la variabile è `TRUE` (1) |
| `──\|/\|──` | **NC** (*Normally Closed*) | Passa segnale quando la variabile è `FALSE` (0) |
| `──( )──` | **Coil** (bobina di uscita) | Assume il valore logico del rung (es. lampada, motore, relè) |
![[Pasted image 20261221172047.png]]

---

## 9. Structured Text (ST)

Linguaggio procedurale **case-insensitive**, con commenti `(* multi-linea *)`, assegnamento `:=` e terminatore `;`.

### Tipi di dato principali IEC 61131-3

| Tipo | Descrizione | Range / Formato |
|------|-------------|-----------------|
| `BOOL` | Booleano | 1 bit (`TRUE`/`FALSE`) |
| `BYTE` / `WORD` | Byte / Word (unsigned) | 8 bit / 16 bit |
| `SINT` / `INT` / `DINT` | Interi con segno | $-128\dots127$ / $-32768\dots32767$ / $-2^{31}\dots2^{31}-1$ |
| `UINT` | Intero senza segno | $0\dots2^{16}-1$ |
| `REAL` | Virgola mobile | $\pm10^{\pm38}$ |
| `STRING` | Stringa | `'My string'` |
| `TIME` | Durata | `T#10d4h38m57s12ms` |
| `DATE` | Data | `D#1989-05-22` |

Tipi personalizzati:
```iecst
TYPE Motor_State : (Stopped, Running); END_TYPE;
TYPE Pressure : REAL; END_TYPE;
```

### Indirizzamento diretto (`AT`)
Consente di mappare una variabile su un indirizzo di memoria fisico:

```iecst
Contact1 : BOOL AT %MX100;   (* Bit di memoria interna *)
Input1   : INT  AT %IW200;   (* Word di ingresso *)
Output1  : BYTE AT %QB300;   (* Byte di uscita - %OB nelle slide del corso *)
```

- **Area di memoria**: `I` (Input), `Q` (Output; nelle slide scritto `O`), `M` (Internal memory).
- **Dimensione**: `X` (1 bit), `B` (8 bit), `W` (16 bit), `D` (32 bit), `L` (64 bit).

### Operatori (in ordine di priorità)
1. `(...)` — parentesi
2. `Fun(...)` — chiamate a funzione
3. `**` — potenza
4. `-`, `NOT` — negazione unaria / booleana
5. `*`, `/`, `MOD` — moltiplicazione, divisione, modulo
6. `+`, `-` — somma, sottrazione
7. `<`, `>`, `<=`, `>=`, `=`, `<>` — confronti
8. `AND` — AND booleano
9. `XOR` — OR esclusivo
10. `OR` — OR booleano

### Costrutti di controllo e struttura `PROGRAM`

```iecst
IF Sensor1 AND NOT Sensor2 THEN
    Valve1 := TRUE;
ELSE
    Valve1 := FALSE;
END_IF;

CASE State OF
    1 : NextState := 2; ERROR := FALSE;
    2 : NextState := 3; ERROR := FALSE;
    ELSE
        NextState := 4; ERROR := TRUE;
END_CASE;

(* Cicli: FOR / WHILE / REPEAT *)
FOR i := 10 TO 0 BY -1 DO
    Output1 := i;
END_FOR;
```

Un `PROGRAM` segue il paradigma *Read (`VAR_INPUT`) – Execute – Write (`VAR_OUTPUT`)* e viene invocato dal `MainTask`.

---

## 10. Porte logiche e Latching (SR)

### Equivalenze Ladder vs Structured Text

| Funzione | Ladder | Structured Text |
|----------|--------|-----------------|
| **AND** | Contatti in **serie** | `Valve1 := S1 AND S2;` |
| **OR** | Contatti in **parallelo** | `Valve1 := S1 OR S2;` |
| **NOT** | Contatto **NC** | `Valve1 := NOT S1;` |
| **NAND** | NC in parallelo | `Valve1 := NOT S1 OR NOT S2;` |
| **NOR** | NC in serie | `Valve1 := NOT S1 AND NOT S2;` |
| **XOR** | `(A·¬B) + (¬A·B)` | `Valve1 := (S1 AND NOT S2) OR (NOT S1 AND S2);` |

### Latch SR (memorizzazione dello stato)
Fondamentale per implementare **memoria / autoritenuta** (es. pulsante di marcia/arresto motore):
- In **Ladder**: quando `A` (Start, NO) si chiude, la bobina `Out` va a `1` e chiude il proprio contatto `Out` messo in **parallelo** ad `A` (*self-holding*). Quando si rilascia `A`, `Out` resta attivo finché non si apre il contatto NC `B` (Stop).
- Con **NOR** (active-high):

| S | R | Q | Stato |
|---|---|---|-------|
| 0 | 0 | Latch | Mantiene memoria |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | — | Non valido |

- Con **NAND** (active-low): `S=1, R=1` mantiene memoria (*latch*), `S=0, R=0` è non valido.

---

## 11. Function Block Diagram (FBD) e blocchi standard

Un **Function Block (FB)** raggruppa logica riutilizzabile **con stato interno**, ingressi multipli e uscite multiple (standard o definiti dall'utente).

### Blocchi standard principali

| Blocco | Nome | Ingressi | Uscite | Funzionamento |
|--------|------|----------|--------|---------------|
| **`CTU`** | Up Counter | `CU: BOOL` (impulso)<br>`R: BOOL` (reset)<br>`PV: WORD` (valore target) | `Q: BOOL`<br>`CV: WORD` (valore corrente) | Incrementa `CV` sui fronti di `CU`; `Q` va a `TRUE` quando `CV >= PV`. Usa `WORD` (unsigned) perché un contatore negativo non ha senso. |
| **`TON`** | Timer On-Delay | `IN: BOOL`<br>`PT: TIME` (es. `T#8s`) | `Q: BOOL`<br>`ET: TIME` (tempo trascorso) | Parte sul fronte di salita di `IN`; `Q` diventa `TRUE` dopo il tempo `PT`. Si resetta sul fronte di discesa di `IN`. |

### Definizione di un Function Block custom in ST

```iecst
FUNCTION_BLOCK MyFb
VAR_INPUT
    (* ingressi *)
END_VAR
VAR_OUTPUT
    (* uscite *)
END_VAR
VAR
    (* stato interno persistente tra chiamate *)
END_VAR
    (* logica *)
END_FUNCTION_BLOCK
```

> **Collegamento con FSM:** nelle esercitazioni del corso si implementa una **macchina di Moore** (es. riconoscitore di stringhe su pulsanti `a`, `b`, `c` con LED di stato/errore) usando `CASE` / variabili di stato in ST o reti di Latch/Timer in Ladder (cfr. [[Automi e macchine a stati finiti]]).

---

> [!faq]- Domande frequenti d'esame (autovalutazione)
> 1. Perché un PLC non usa un OS general-purpose e in cosa differisce da una MCU/MPU?
> 2. Come funziona l'**optoisolamento** e perché è essenziale sul lato input?
> 3. Qual è la differenza tra uscite a **relè**, **transistor** e **triac** (velocità, AC/DC, usura, protezioni)?
> 4. Come si accoppiano sensori **PNP (sourcing)** / **NPN (sinking)** con gli ingressi PLC?
> 5. Cosa sono accuratezza, ripetibilità, stabilità, sensibilità e tempo di risposta di un sensore? Cosa aggiunge uno *smart sensor* (IEEE 1451.4)?
> 6. Descrivi il **ciclo di scansione** di un PLC e perché garantisce determinismo e coerenza degli ingressi.
> 7. Elenca i **5 linguaggi IEC 61131-3** e traduci un circuito di autoritenuta (SR latch) da Ladder a ST.
> 8. Spiega ingressi, uscite e semantica di **`CTU`** e **`TON`**.

---

## Collegamenti
- [[Informatica industriale]] — Indice generale
- [[Automi e macchine a stati finiti]] — Implementazione di macchine di Moore su PLC
- [[Ingegneria software embedded]] — PLC come embedded specializzato; HAL per astrazione I/O
- [[Concorrenza e sincronizzazione]] — Ciclo scan PLC = loop deterministico (simile a super-loop embedded)
