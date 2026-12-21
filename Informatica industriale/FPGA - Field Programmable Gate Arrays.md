# FPGA — Field-Programmable Gate Arrays

> Nota derivata da [[Informatica industriale]] — macro-argomento: **Hardware riconfigurabile, architettura FPGA (CLB, LUT, bitstream), High-Level Synthesis (HLS), SoC eterogenei (Zynq) e programmazione OpenCL / offload**.

> **Riferimento corso:** [[10 - Field-Programmable Gate Arrays.pdf]]

---

## 1. Cosa è un'FPGA e Reconfigurable Computing

Un'**FPGA** (*Field-Programmable Gate Array*) è un circuito integrato progettato per essere **configurato dall'utente o dal progettista dopo la fabbricazione** (*in-field*).

Le piattaforme FPGA permettono la **riconfigurazione di sistemi hardware** e rappresentano un **ponte tra la parte hardware e la parte software**:
- Da un lato abbiamo architetture **software** completamente programmabili (CPU single/multi-core general-purpose): massima flessibilità, ma prestazioni ed efficienza energetica limitate su compiti specifici.
- Dall'altro abbiamo blocchi **hardware dedicati** (ASIC, DSP, co-processori): prestazioni elevatissime, ma rigidi e con tempi di sviluppo molto lunghi (anni per un chip custom).

> [!important] Reconfigurable Computing (Compton & Hauck, 2002)
> Il calcolo riconfigurabile mira a colmare il divario tra hardware e software, ottenendo **prestazioni potenzialmente molto più alte rispetto al software**, mantenendo al contempo una **flessibilità molto superiore rispetto all'hardware fisso**.

### Evoluzione e utilizzi (Prototipazione vs Produzione)
- **Storia dell'integrazione:** porte logiche (anni '50–'60) $\rightarrow$ Mux, decoder e PLA (anni '60–'70) $\rightarrow$ PLD e CPLD (anni '70–'80) $\rightarrow$ **FPGA** (anni '80–'90, con densità tali da abilitare prototipazione, emulazione e accelerazione).
- **Uso tradizionale:** utilizzate soprattutto per i **prototipi** hardware (*"provare e vedere se funziona"* in minuti invece che anni).
- **Uso moderno:** impiegate attivamente anche in **produzione** e integrate all'interno di **System-on-Chip (SoC)** come acceleratori riconfigurabili. Rispetto a una GPU sono in genere meno potenti in valore assoluto, ma **più efficienti energeticamente** e molto più flessibili.

---

## 2. Come funzionano: Architettura interna

Un'FPGA è costituita da un "mare" di blocchi hardware programmabili collegati da una rete di interconnessioni configurabile dopo la produzione:

```text
┌───────────────────────────────────────────────────────────┐
│                      I/O BLOCKS (Periferia)               │
│   ┌───────┐      ┌───────┐      ┌───────┐      ┌───────┐  │
│   │  CLB  │◄────►│  SB   │◄────►│  CLB  │◄────►│  SB   │  │
│   └───▲───┘      └───▲───┘      └───▲───┘      └───▲───┘  │
│       │              │              │              │      │
│       ▼              ▼              ▼              ▼      │
│   ┌───────┐      ┌───────┐      ┌───────┐      ┌───────┐  │
│   │  SB   │◄────►│  CLB  │◄────►│  SB   │◄────►│  CLB  │  │
│   └───────┘      └───────┘      └───────┘      └───────┘  │
│                      I/O BLOCKS (Periferia)               │
└───────────────────────────────────────────────────────────┘
  CLB = Configurable Logic Block | SB = Switch Box (Routing)
```

I tre componenti strutturali fondamentali sono:
1. **Logic Blocks (CLB — *Configurable Logic Block*):** implementano logica combinatoria e sequenziale.
2. **Interconnect (Routing):** rete di fili e matrici di commutazione (*Switch Box*, SB) che collegano ingressi e uscite ai blocchi logici secondo tre livelli: *direct*, *general-purpose* e *long lines* di varie lunghezze.
3. **I/O Blocks:** blocchi speciali lungo il perimetro del chip per l'interfacciamento verso l'esterno.

### Struttura di un CLB (es. Xilinx) e LookUp Tables (LUT)
- **RAM-programmabile:** la configurazione risiede in celle di memoria RAM (quindi può essere aggiornata e riconfigurata); gli stessi blocchi possono essere usati anche come memoria.
- **Fast carry logic integrata:** per accelerare operazioni aritmetiche (sommatori, contatori).
- **LookUp Table (LUT):** contiene celle di memoria (`0` o `1`) programmate con i valori di uscita della **tabella di verità** (*Truth Table*) di una funzione logica. Gli ingressi fungono da selettori per leggere la cella corrispondente (es. una LUT a 4 ingressi implementa qualsiasi funzione booleana a 4 variabili, come una porta `AND` a 4 ingressi).

### Configuration Bitstream e definizioni chiave
- **Configuration Bitstream (Object Code):** è la sequenza binaria che implementa fisicamente la funzionalità sul chip. Deve includere la configurazione di **tutti** i CLB e di **tutte** le Switch Box, anche di quelli non utilizzati.

| Termine | Significato |
|---------|-------------|
| **Object Code (*Bitstream*)** | Implementazione fisica attiva (HW o SW) di una data funzionalità caricabile sull'FPGA. |
| **Core** | Rappresentazione specifica di una funzionalità (descritta in VHDL, C, o formato intermedio come un DFG). |
| **IP-Core** | Un *Core* descritto in HDL combinato con la propria infrastruttura di comunicazione (es. interfaccia bus). |
| **Reconfigurable Functional Unit (RFU)** | Un *IP-Core* che può essere collegato e/o scollegato **a runtime** in un'architettura già in esecuzione. |
| **Reconfigurable Region** | Porzione di area del dispositivo destinata a ospitare un core riconfigurabile. |

---

## 3. Flusso CAD e High-Level Synthesis (HLS)

Progettare un'FPGA manualmente a livello di singole LUT e fili è impraticabile per l'enorme complessità logica. Ci si affida quindi a strumenti **CAD** (*Computer-Aided Design*).

### Flusso tradizionale basato su HDL
1. **Descrizione HDL** (*Hardware Description Language*, es. Verilog, VHDL): specifica ad alto livello del comportamento hardware.
2. **Logic Synthesis:** compilazione del codice HDL in porte logiche e flip-flop.
3. **Validation:** simulazione ad alto livello (errori di specifica) e a basso livello (pin-out, temporizzazione, prestazioni).
4. **Technology Mapping:** mappatura delle porte logiche sulle risorse reali del chip (es. LUT per FPGA Xilinx).
5. **Placement & Routing:** assegnazione fisica dei CLB e tracciamento delle connessioni sui fili disponibili.
6. **Partitioning & Constraining:** suddivisione su più chip (se il progetto eccede l'area) e gestione dei *critical path* per rispettare i vincoli temporali.
7. **Bitstream Generation:** produzione del file binario di configurazione.

### High-Level Synthesis (HLS)
L'**HLS** permette di partire da un algoritmo scritto in **C / C++** per generare automaticamente una descrizione **RTL** (*Register Transfer Level*), che segue poi il flusso hardware tradizionale (`RTL` $\rightarrow$ `Logic Synthesis` $\rightarrow$ `Gate-level netlist` $\rightarrow$ `Layout` / `GDSII` o bitstream FPGA).  
In questo modo si possono sintetizzare rapidamente acceleratori hardware (es. FFT) o interi processori (**soft-cores**).

> [!warning] Synthesizable C Subset (cosa è ammesso in HLS)
> Un sintetizzatore HLS si comporta come un compilatore verso hardware fisico, quindi impone vincoli precisi sul codice C/C++:
> - **NO puntatori** non risolubili staticamente (**gli array sono ammessi**).
> - **NO chiamate a funzioni di libreria standard** (`printf`, `scanf`, `fopen`, `malloc`, …).
> - **SÌ chiamate a funzioni** utente (possono essere messe *inline* o sintetizzate come unità dedicate).
> - **Tipi di dato:** quasi tutti ammessi, ma sono fortemente incoraggiati tipi **bit-accurate** e **fixed-point** (es. `ac_fixed<16, 12, true, AC_RND, AC_SAT>`).

#### Trasformazioni ad alto livello (ottimizzazioni HLS)
- **Cicli (Loops):** *loop pipelining*, *loop unrolling*, *loop merging*, *loop tiling*.
- **Array:** mappati su banchi di memoria (BRAM), sintetizzati come registri, oppure come pura logica combinatoria (se `const`).
- **Funzioni:** *inlining* oppure sintesi come operatore/unità funzionale dedicata (sequenziale o pipelined).

#### Le 5 fasi dell'HLS
```mermaid
flowchart LR
    A["1. Compilation<br/>(IR / DFG)"] --> B["2. Selection<br/>(scelta operatori da lib.)"]
    B --> C["3. Allocation<br/>(numero unità HW)"]
    C --> D["4. Scheduling<br/>(assegnazione ai cicli/stadi)"]
    D --> E["5. Binding<br/>(operazioni, registri, mux)"]
    E --> F["RTL Architecture<br/>(Controller FSM + Datapath)"]
```

1. **Compilation:** traduce la specifica C in una rappresentazione intermedia (*Intermediate Format* / grafo delle operazioni).
2. **Selection:** sceglie i tipi di operatori dalla libreria (es. sommatore *CLA* vs *RCA*, moltiplicatore *Booth* vs *Wallace*) in base a vincoli e obiettivi.
3. **Allocation:** stabilisce quante istanze di ciascuna unità funzionale allocare.
4. **Scheduling:** assegna ogni operazione a uno specifico passo temporale / stadio di pipeline.
5. **Binding:** associa le operazioni alle unità allocate (*Operation Binding*) e i dati ai registri (*Data Binding*, es. $R_1 \dots R_6$), generando **Datapath** (registri, unità funzionali, multiplexer) e **Controller** (macchina a stati finiti, FSM).

> **Tooling Xilinx:** **Vivado / Vivado HLS** consente di partire da C o RTL, sintetizzare l'IP-Core sull'FPGA e generare automaticamente anche i **driver software** per farlo comunicare con il processore host.

---

## 4. Sistemi Eterogenei e SoC FPGA

Nei sistemi moderni, l'FPGA opera spesso come acceleratore affiancato a una CPU general-purpose (**modello Host + Accelerator**):

| Modello | Connessione | Comunicazione dati | Esempio |
|---------|-------------|--------------------|---------|
| **Acceleratore discreto** | Bus esterno (**PCI Express**) | Trasferimenti espliciti tra memoria Host e memoria Device | GPU dedicate su PC/server |
| **Acceleratore integrato (SoC)** | **System Bus** interno (es. **AMBA AXI**) | **Memoria condivisa** (no PCIe): l'host fa *pull* dalla propria RAM, l'FPGA fa *push* sulla propria **BRAM** | iGPGPU, **Xilinx Zynq** |

Su un'FPGA integrata è possibile istanziare **centinaia di piccoli acceleratori hardware** (es. cifratura/decifratura, codifica/decodifica) oppure interi **soft-core** usati come co-processori.

### Esempio di riferimento: Xilinx Zynq e famiglia UltraScale+
- **Xilinx Zynq-7000:** integra sullo stesso chip:
  - **Processing System (PS):** CPU host **ARM Cortex-A9 dual-core** con cache L1/L2, memoria on-chip (SPM) e controller DDR esterno.
  - **Programmable Logic (PL):** matrice FPGA con Logic Cells, **Block RAM (BRAM)** e **DSP Slices**.
  - **Interconnessione:** bus **AMBA AXI** scalabile e porta **ACP** (*Accelerator Coherency Port*) per la coerenza di cache.
  - **Schede / ecosistemi didattici:** **Zedboard** (kit completo per prototipazione rapida), **UltraZed** (System-On-Module), **PYNQ** (framework open-source per programmare Zynq usando **Python**).

| Famiglia Xilinx | Architettura PS + PL | Ambiti applicativi tipici |
|-----------------|----------------------|---------------------------|
| **Zynq UltraScale+ CG** | Dual Cortex-A53 + Dual Cortex-R5 (real-time) + PL | Controllo motori industriali, *sensor fusion*, Industrial IoT |
| **Zynq UltraScale+ EG** | Quad Cortex-A53 + Dual Cortex-R5 + GPU Mali-400 + PL | Infrastrutture 5G, cloud computing, Aerospace & Defense |
| **Zynq UltraScale+ EV** | Piattaforma EG + Video Codec Unit (H.264 / H.265) | Multimedia, automotive ADAS, videosorveglianza, embedded vision |
| **Versal (ACAP)** | *Adaptive Compute Acceleration Platform* | Nuova generazione eterogenea adattiva |

---

## 5. Programmazione di Sistemi Eterogenei (CAD vs OpenCL)

Per sfruttare efficacemente un SoC FPGA occorrono meccanismi per:
- Caricare il bitcode in modo efficiente, anche a runtime tramite **DPR (*Dynamic Partial Reconfiguration*)**.
- Invocare gli acceleratori dall'host tramite subroutine semplici (*offloading*).
- Cross-compilare il codice per eventuali *soft-core*.

Esistono due approcci principali:

### 1. Approccio Custom / CAD (es. Vivado)
1. **Step 1 (Vivado HLS):** genera il bitcode dell'acceleratore (IP) a partire da C/C++.
2. **Step 2 (Vivado):** integra l'IP nel sistema insieme al processore ARM, interconnessioni e memorie.
3. **Step 3 (Build):** genera il bitstream finale, le mappe di memoria e i **driver C** per far dialogare l'host con l'IP.

### 2. Approccio Offload-based (OpenCL)
Modello standard cross-platform (mantenuto dal *Khronos Group*, inizialmente avviato da Apple) per programmare CPU, GPU, DSP e FPGA:
- **Host code (C):** gestisce contesto (`clCreateContextFromType`), coda di comandi (`clCreateCommandQueue`), allocazione buffer su device (`clCreateBuffer`), passaggio argomenti (`clSetKernelArg`), lancio (`clEnqueueNDRangeKernel`), sincronizzazione (`clWaitForEvents`) e lettura risultati (`clEnqueueReadBuffer`).
- **Device code (Kernel SPMD):** unità di calcolo parallelo eseguita in $N$ *work-item* (su GPU) oppure tradotta in pipeline hardware e pilotata tramite driver IP (su FPGA).

```c
// Esempio di kernel OpenCL (vettore somma)
__kernel void vadd(__global const float *a,
                   __global const float *b,
                   __global float *result) {
    int id = get_global_id(0);
    result[id] = a[id] + b[id];
}
```

> **Framework di ricerca (Hercules):** astrae l'hardware eterogeneo sottostante (host big/little, GPU, many-core, FPGA) offrendo un modello di programmazione unificato sopra i runtime specifici (CUDA, firmware, IP hardware).

---

## 6. Caso applicativo: Reti Neurali Convoluzionali (CNN) su FPGA

Le **CNN** (*Convolutional Neural Networks*, ispirate al modello multistrato di Hubel-Wiesel con *simple cells* e *complex cells*) sono costituite da strati successivi di **convoluzioni** e **pooling / subsampling**.
- La **convoluzione** è un'operazione *computation-intensive* e altamente regolare/parallela, quindi ideale per essere accelerata in hardware su FPGA.
- In fase di progettazione si dimensionano i parametri della rete direttamente sull'architettura hardware: topologia (numero e dimensione dei layer/sublayer), tipo di dato (`int` / `float` / fixed-point) e schema di pooling.

---

> [!faq]- Domande frequenti d'esame (autovalutazione)
> 1. Perché le FPGA rappresentano un ponte tra hardware e software? Qual è la differenza rispetto ad ASIC, CPU e GPU?
> 2. Cosa contiene un **CLB** e come funziona una **LookUp Table (LUT)** per implementare una funzione logica?
> 3. Cosa si intende per **Configuration Bitstream**, **IP-Core** e **Dynamic Partial Reconfiguration (DPR)**?
> 4. Descrivi le fasi principali del flusso **HLS** (Compilation, Selection, Allocation, Scheduling, Binding) e quali costrutti C **non** sono sintetizzabili.
> 5. Come è strutturato un SoC **Xilinx Zynq** (PS, PL, BRAM, AMBA AXI) e in cosa differisce dal modello di offload via PCIe delle GPU discrete?
> 6. Confronta la programmazione di FPGA tramite flusso **CAD (Vivado)** rispetto al modello **OpenCL**.

---

## Collegamenti
- [[Informatica industriale]] — Indice generale
- [[Programmazione parallela]] — Parallelismo, modello host-device e acceleratori
- [[GPGPU e calcolo su GPU]] — Confronto architetturale con le GPU e modello OpenCL/CUDA
- [[Ingegneria software embedded]] — Hardware Abstraction Layer (HAL) e interfacciamento con l'HW
- [[PLC e automazione industriale]] — Controllo industriale deterministico e logiche digitali
