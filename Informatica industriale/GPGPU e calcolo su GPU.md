# GPGPU e calcolo su GPU

> Nota derivata da [[Informatica industriale]] — basata su [[09 - General-Purpose GPUs.pdf]] (Prof. Paolo Burgio, UNIMORE).  
> Macro-argomento: **GP-GPU, paradigma SPMD, architettura SM, gerarchia NUMA, programmazione CUDA/OpenCL e limiti lockstep/SIMT**.

---

## 1. Da grafica a calcolo general-purpose (GP-GPU)

Le GPU nascono negli anni '70–'90 come co-processori dedicati esclusivamente al **rendering grafico 3D** (pipeline fissa: *vertex → raster → fragment*). Con l'avvento degli **shader programmabili** (inizio anni 2000), l'enorme potenza di calcolo parallelo pensata per elaborare milioni di pixel viene aperta anche al calcolo generico: nasce il paradigma **GP-GPU (*General-Purpose computing on GPUs*)**.

### Tappe storiche principali (dalle slide)
- **Anni '70 / '90**: prime schede grafiche dedicate e diffusione del 3D nei videogiochi (**OpenGL**, 1992).
- **1999**: NVIDIA GeForce 256 (*"World's first GPU"*).
- **2001**: NVIDIA GeForce 3 con **shader programmabili** → prima forma di GP-GPU.
- **2008**: NVIDIA GeForce 8800 GTX (architettura **Tesla**) con supporto nativo **CUDA**.
- **2009–2013**: nascita ed evoluzione di **OpenCL** (1.0 su Mac OS X Snow Leopard → 1.1/1.2 → 2.0).
- **2010–2014+**: evoluzione architetture NVIDIA (**Fermi** → **Kepler** → **Maxwell** → **Pascal** → **Volta**…).
- **2017–2019**: diffusione nei sistemi embedded/automotive ad alte prestazioni (es. **NVIDIA Drive PX2**, **Pegasus** per *Self-Driving Cars*).

### Domini applicativi e modalità di calcolo
Le GP-GPU non sono limitate al rendering o ai data center, ma coprono tutte le principali modalità di calcolo:
- **G-P (*General Purpose Computing*)**: workstation, elaborazione multimediale.
- **HPC (*High-Performance Computing*)**: supercalcolo, simulazioni scientifiche, AI training/inference.
- **EC (*Embedded Computing*)**: sistemi industriali, visione artificiale su piattaforme compatte.
- **RT (*Real-Time Computing*)**: **automotive** (guida autonoma), **medicale**, **avionica**.

### Vendor principali e portabilità
| Vendor / Piattaforma | Ecosistema / Stack | Note |
|---|---|---|
| **NVIDIA** | **CUDA** (proprietario) | Standard *de facto* in ambito HPC/AI e riferimento principale del corso |
| **AMD** (ex ATI) | **ROCm / HIP** | Stack aperto su Linux; HIP consente porting da CUDA (`hipify`) |
| **Intel** | **oneAPI / SYCL** | Approccio C++ single-source su CPU, GPU (Xe/Arc) e FPGA |
| **Apple** | **Metal** | API proprietaria con *unified memory* su Apple Silicon |
| **ARM** | Mali / Vulkan Compute | GPU mobile ed embedded |
| **Khronos Group** | **OpenCL / Vulkan** | Standard aperti cross-vendor (OpenCL è trattato nel corso come alternativa aperta a CUDA) |

> [!note] Portabilità vs Performance
> Ogni vendor espone modelli e ottimizzazioni specifiche (CUDA ≠ OpenCL ≠ HIP ≠ Metal). Per la portabilità cross-vendor si usano standard aperti (OpenCL, SYCL, Vulkan Compute) o layer di astrazione (Kokkos, RAJA), spesso accettando una maggiore verbosità o un compromesso sulle ottimizzazioni spinte.

---

## 2. Perché usare la GPU? CPU vs GPU e paradigma SPMD

| Caratteristica | CPU | GPU |
|---|---|---|
| **Core** | Pochi core complessi (Out-of-Order, branch prediction, cache grandi) | **Migliaia di core semplici** (in-order, supporto FP, controllo ridotto) |
| **Obiettivo progettuale** | Ottimizzata per **latenza** sul singolo thread | Ottimizzata per **throughput** su carichi *data-parallel* |
| **Memoria** | Gerarchia profonda di cache (L1/L2/L3) per ridurre i tempi di accesso | **Banda enorme** verso DRAM dedicata (GDDR/HBM), cache piccole, gestione esplicita della località |
| **Flusso di controllo** | Controllo di flusso arbitrario per ogni thread (MIMD) | Esecuzione **SIMT / Lockstep**: stessa istruzione su gruppi di thread |

### Dall'elaborazione di immagini al modello SPMD
Un caso d'uso tipico (mostrato nelle slide con una pipeline di **Face Detection**: *Color → Gray → Histogram equalization → Smoothing → Sobel filter → Canny filter → Detection*) evidenzia la struttura degli algoritmi adatti alla GPU:
- **Altamente regolari**: basati su cicli `for` con limiti noti (righe e colonne dell'immagine).
- **Massivamente paralleli**: migliaia di iterazioni indipendenti su dati adiacenti (pixel).

Consideriamo l'esempio della **binarizzazione di un'immagine** in scala di grigi (pixel `unsigned char` in $[0, 255]$):

```c
#define GRAY_THRESHOLD 100
#define WHITE 255
#define BLACK 0

void binarizeImage(const unsigned char inputImg[],
                   unsigned char outputImg[],
                   unsigned int imgDim)
{
    for (int i = 0; i < imgDim; i++) {   // <-- Multiple Data (iterazioni sui pixel)
        if (inputImg[i] >= GRAY_THRESHOLD) // <-- Single Program (stesso algoritmo)
            outputImg[i] = WHITE;
        else
            outputImg[i] = BLACK;
    }
}
```

> [!important] SPMD ≠ SIMD (concetto chiave delle slide)
> A livello di **modello di programmazione**, la GPU adotta il paradigma **SPMD (*Single Program, Multiple Data*)**: ogni thread esegue lo **stesso programma** (il corpo del ciclo) su **dati diversi** (un pixel o un sottoinsieme di dati).  
> Non va confuso con la programmazione vettoriale SIMD pura in cui il programmatore manipola registri vettoriali espliciti: in SPMD si scrive il codice scalare dal punto di vista del singolo thread; sarà poi l'hardware a raggruppare i thread in *warp* eseguendoli in **lockstep / SIMT**.

---

## 3. Architettura hardware della GPU

### Dalla pipeline multicore allo Streaming Multiprocessor (SM)
In una CPU multicore tradizionale (*MIMD*), ogni core replica l'intera pipeline: **Fetch Unit (FU)**, **Decode Unit (DU)**, **Load (LD)**, **Execute (EX)** e **Memory/Store (MEM)**.

Per integrare **migliaia di core** su un singolo chip senza sprecare area e potenza in logica di controllo, la GPU condivide le unità di front-end e di accesso alla memoria tra più unità di esecuzione (**CUDA Core**), raggruppandole in blocchi chiamati **Streaming Multiprocessor (SM)**:

```text
Pipeline CPU tradizionale (per singolo core):
[ FU ] ──▶ [ DU ] ──▶ [ LD ] ──▶ [ EX ] ──▶ [ MEM ]

Schema semplificato di uno Streaming Multiprocessor (SM):
                         ┌──▶ [ EX ] (CUDA Core 0) ──┐
[ FU ] ──▶ [ DU ] ──▶ [ LD ] ├──▶ [ EX ] (CUDA Core 1) ──┼──▶ [ MEM ]
   ▲          ▲          └──▶ [ EX ] (CUDA Core k) ──┘       ▲
   │          │                                              │
   └──────────┴── Unità condivise all'interno dello SM ──────┘
```

> [!warning] Implicazione fondamentale sulla pipeline
> Poiché **FU** e **DU** (e il **Program Counter**) sono **condivisi** tra gruppi di core nello stesso **SM** *(attenzione: non confondere SM con SMP, Symmetric Multiprocessor!)*, i core non possono eseguire flussi di istruzioni indipendenti: eseguono la **stessa istruzione** nello stesso ciclo su dati diversi (**SIMT / Lockstep**).

### Gerarchia interna di un chip GPU
Una GPU è composta da **più SM integrati sullo stesso chip**, interconnessi a una **L2 Cache condivisa** e alla memoria **Global / DRAM**:

```text
GPU Chip
┌─────────────────────────────────────────────────────────────┐
│   SM_0       SM_1       SM_2      …      SM_N               │
│ ┌───────┐  ┌───────┐  ┌───────┐        ┌───────┐            │
│ │ Core  │  │ Core  │  │ Core  │   …    │ Core  │ (CUDA Core)│
│ │ ...   │  │ ...   │  │ ...   │        │ ...   │            │
│ ├───────┤  ├───────┤  ├───────┤        ├───────┤            │
│ │Warp   │  │Warp   │  │Warp   │        │Warp   │            │
│ │Sched. │  │Sched. │  │Sched. │        │Sched. │            │
│ ├───────┤  ├───────┤  ├───────┤        ├───────┤            │
│ │RegFile│  │RegFile│  │RegFile│        │RegFile│            │
│ │L1 /   │  │L1 /   │  │L1 /   │        │L1 /   │ (Local/    │
│ │Shared │  │Shared │  │Shared │        │Shared │  Shared)   │
│ └───┬───┘  └───┬───┘  └───┬───┘        └───┬───┘            │
└─────┼──────────┼──────────┼────────────────┼────────────────┘
      └──────────┴──────────┴────────────────┘
                            ▼
                 ┌─────────────────────┐
                 │  L2 Cache condivisa │
                 └──────────┬──────────┘
                            ▼
                 ┌─────────────────────┐
                 │    GLOBAL / DRAM    │
                 └─────────────────────┘
```

- **Architettura dello SM** = definisce la **"classe"** della GPU (es. **Kepler**: 192 core/SM; **Maxwell / Pascal**: 128 core/SM).
- **Numero di SM** = definisce il **"modello"** specifico e la scala del chip (es. *Pascal GTX 1080*: 20 SM; *Pascal Drive PX1* embedded: 2 SM; *Maxwell GTX 980*: 16 SM — nelle slide citata a titolo d'esempio la famiglia Maxwell/Pascal).

#### Esempio comparativo delle risorse di memoria (dalle slide)
| Parametro | GeForce GT 640 (Kepler, CC 3.0) | GeForce GTX 980 (Maxwell, CC 5.2) |
|---|---|---|
| **Core CUDA** | 384 | 2048 |
| **Global memory** | 2047 MB | 4095 MB |
| **Constant memory** | 64 KB | 64 KB |
| **Shared memory per SM** | 48 KB | 96 KB |
| **Local memory per thread** | 512 KB | 512 KB |
| **Registri a 32-bit per SM** | 32 KB | 64 KB |
| **Interfaccia / Bus** | 128-bit DDR3 (1.8 Gbps), PCIe 3.0 | 256-bit GDDR5 (7.0 Gbps), PCIe 3.0 |

### Architetture di sistema: GPU Discrete vs Integrated GPGPUs
A livello di sistema, la GPU opera quasi sempre secondo un modello **Host (CPU) + Accelerator/Device (GPU)**, ma con due topologie fisiche distinte:

| Aspetto | Discrete GPGPU | Integrated GPGPU (SoC / Embedded) |
|---|---|---|
| **Connessione** | Bus **PCI Express** tramite Chipset | **System Bus** sullo stesso die/SoC (nessun PCIe) |
| **Memoria fisica** | **Separata**: *Host RAM* (CPU) e *Global DRAM* (GPU) | **Condivisa**: un'unica memoria fisica condivisa tra CPU e GPU |
| **Spazio di indirizzamento** | **Spazio NUMA gerarchico** (*Non-Uniform Memory Access*) con copie esplicite | Comunicazione via memoria condivisa / **CUDA Unified Virtual Memory** |
| **Esempi tipici** | Schede desktop/server (GTX, RTX, Tesla/A100/H100) | Piattaforme embedded/automotive (NVIDIA Jetson, Drive PX) |

---

## 4. Stack software e Modello di Programmazione GPU

### Stack di programmazione: OpenGL vs CUDA/OpenCL
- **Stack grafico (OpenGL)**: l'applicazione invoca una libreria ad alto livello (luci, forme, shader) che **nasconde completamente** la complessità della macchina e le ottimizzazioni di basso livello.
- **Stack GP-GPU (CUDA / OpenCL)**: il codice applicativo è esplicitamente diviso tra **Host** e **Device**. Entrambi hanno proprie **API** e **Runtime**; sul lato Host interagiscono con il sistema operativo (*OS hooks*, es. `malloc`, driver PCIe) per gestire allocazioni e lanciare i calcoli sul Device.

Un modello di programmazione GP-GPU efficace deve fornire **tre capacità fondamentali**:
1. **Simple offloading subroutines** (eseguire porzioni di codice sul device).
2. **Esposizione del parallelismo** (scrivere facilmente codice per migliaia di thread).
3. **Sfruttamento della gerarchia NUMA** (allocare e spostare dati tra gli spazi di memoria).

---

### 1) Offload-based programming
Nei modelli *offload-based* (**CUDA**, **OpenCL**, **OpenMP 4.5**), il flusso principale gira sull'**Host**, che delega al **Device** porzioni di codice computazionalmente intensive chiamate **Kernel** (tipicamente corpi di cicli regolari). Su NVIDIA ogni lancio di un kernel istanzia una **Grid** sul device.

---

### 2) Parallelismo in CUDA: Grid, Block, Thread
CUDA espone il parallelismo tramite una gerarchia a tre livelli che forma uno **work-space** logico:

- **Grid** $\rightarrow$ corrisponde al lancio di un **kernel**. Può contenere blocchi organizzati in 1D, 2D o 3D (`dim3`).
- **Block** $\rightarrow$ insieme di thread cooperanti assegnato a un **singolo SM**.
- **Thread** $\rightarrow$ unità base di esecuzione che mappa un punto nello *work-space* su un **Data item** (elemento di array, pixel, riga di matrice) o un **Job item** (funzione).

```cpp
// Configurazione 1D: 3 blocchi, 5 thread per blocco (15 thread totali)
myKernel<<<3, 5>>>();

// Configurazione 2D tramite dim3: Grid 3x2 blocchi, Block 5x3 thread (90 thread totali)
dim3 grid_size(3, 2);
dim3 blk_size(5, 3);
myKernel<<<grid_size, blk_size>>>();
```

#### Sincronizzazione: `__syncthreads()`
All'interno di un kernel (`__global__`), i thread eseguono in modo asincrono tra blocchi diversi. La barriera `__syncthreads()` sincronizza **esclusivamente tutti i thread appartenenti allo stesso Block** (tipicamente per coordinare accessi alla *Shared Memory*):

```cpp
__global__ void myKernel(int *c, const int *a, const int *b)
{
    // Fase 1: lavoro parallelo
    __syncthreads(); // Barriera valida SOLO intra-block!
    // Fase 2: lavoro successivo (sicuri che tutti i thread del blocco abbiano finito la Fase 1)
}
```

> [!warning] Limite di sincronizzazione tra Block
> Non esiste una barriera `__syncthreads()` globale tra blocchi diversi della stessa Grid: i blocchi devono poter eseguire in qualsiasi ordine (o in parallelo su SM diversi) per garantire scalabilità su GPU con diverso numero di SM. Per sincronizzare tutta la Grid si termina il kernel (`cudaDeviceSynchronize()` su Host) e si lancia un kernel successivo (oppure si usano *Cooperative Groups* in architetture recenti).

#### Esempio: dal ciclo C al Kernel CUDA (`binarizeImage`)
Nel codice parallelo sparisce il ciclo `for`: ogni thread calcola il proprio indice nel *work-space* ed elabora un singolo pixel:

```cpp
// Lancio (es. 1 blocco da imgDim thread, oppure più blocchi con indice globale):
// int thrId = blockIdx.x * blockDim.x + threadIdx.x;
__global__ void binarizeKernel(const unsigned char *inputImg,
                               unsigned char *outputImg)
{
    int thrId = threadIdx.x; // Esempio semplificato delle slide (1 blocco)
    if (inputImg[thrId] >= GRAY_THRESHOLD)
        outputImg[thrId] = WHITE;
    else
        outputImg[thrId] = BLACK;
}
```

---

### 3) Sfruttare la gerarchia NUMA in CUDA
Poiché i tempi di accesso variano drasticamente (**NUMA**), il programmatore e il runtime devono gestire esplicitamente i **quattro spazi di memoria** principali:

| Spazio di memoria | Visibilità / Scope | Allocazione in CUDA | Caratteristiche |
|---|---|---|---|
| **Host** | CPU (e Device via PCIe) | `malloc` / `cudaHostAlloc` | `cudaHostAlloc` alloca memoria *pinned* (non paginabile) per trasferimenti DMA veloci |
| **Device Global** | Tutti i thread di tutti i Block + Host | `cudaMalloc` | Grande (GB), persistente tra kernel, alta latenza (~centinaia di cicli) |
| **Device Shared** | Tutti i thread dello **stesso Block** | `__shared__` (statica o dinamica) | On-chip nello SM (decine di KB), latenza bassissima, *scratchpad* gestita dal programmatore |
| **Device Local** | Privata del **singolo Thread** | Automatica (spill registri / array locali) | Risiede fisicamente in DRAM (lenta), usata quando i registri non bastano |

#### Trasferimento dati Host $\leftrightarrow$ Device
- `cudaMemcpy(dst, src, size, direction)`: copia **sincrona** (bloccante sull'Host), tipicamente su bus PCIe.
- `cudaMemcpyAsync(dst, src, size, direction, stream)`: copia **asincrona** (permette di sovrapporre trasferimento dati e calcolo tramite *CUDA Streams*).

#### Evidenza sperimentale: Non-Uniform Access Time (dalle slide)
Il benchmark delle slide (128 thread al variare del numero di blocchi da 1 a 1024) mostra il **tempo medio di lettura per byte ($\mu\text{s/B}$, scala logaritmica)** per i tre livelli principali:
- **Shared Memory (GPU)**: $\sim 0.001\,\mu\text{s/B}$ (più veloce di **1–2 ordini di grandezza** rispetto alla Global).
- **Global Memory (GPU)**: $\sim 0.005\text{–}0.04\,\mu\text{s/B}$ (cresce con la contesa ad alto numero di blocchi).
- **Host Memory (CPU via PCIe)**: $\sim 0.1\text{–}5+\,\mu\text{s/B}$ (fino a **1000× più lenta** della Shared Memory al crescere del traffico su PCIe).

> [!tip] Regola d'oro per le prestazioni su GPU
> 1. **Minimizzare i trasferimenti Host $\leftrightarrow$ Device** sul bus PCI Express (spesso il vero collo di bottiglia).
> 2. **Riusare i dati in Shared Memory** (tiling) invece di rileggerli ripetutamente dalla Global Memory.

---

## 5. Esecuzione hardware: Warp, Lockstep e Divergenza

### Warp e Scheduling
- I thread di un Block sono suddivisi dallo SM in gruppi fissi chiamati **Warp** (**32 thread** su NVIDIA; *Wavefront* da **64 thread** su AMD).
- Il **Warp** è l'**unità minima di scheduling** sullo SM: i thread vengono schedulati e de-schedulati a blocchi di 32.
- Tutti i thread dello stesso warp condividono il *Program Counter* (Fetch/Decode condivisi) ed eseguono in **LOCKSTEP** (*SIMT*).

### Branch Divergence (esempio passo-passo dalle slide)
Cosa succede se due thread dello stesso warp prendono rami diversi di un `if-else`?  
Supponiamo `GRAY_THRESHOLD = 150`, `inputImg[0] = 200` (`thrId 0` → `true`) e `inputImg[1] = 100` (`thrId 1` → `false`):

| Ciclo / Istruzione | `thrId 0` (`inputImg[0] = 200`) | `thrId 1` (`inputImg[1] = 100`) | Effetto hardware |
|---|---|---|---|
| `int thrId = threadIdx.x;` | Esegue (`0`) | Esegue (`1`) | Esecuzione parallela |
| `if (inputImg[thrId] >= 150)` | Valuta `true` | Valuta `false` | **Divergenza!** |
| `outputImg[thrId] = WHITE;` | **Esegue** (`255`) | **`NOP`** (mascherato) | `thrId 1` inattivo |
| `else outputImg[thrId] = BLACK;` | **`NOP`** (mascherato) | **Esegue** (`0`) | `thrId 0` inattivo |

I due rami vengono **serializzati**: metà dei core resta inattiva (`NOP`) mentre l'altra metà esegue, dimezzando (o peggio, con `switch`/annidamenti) il throughput effettivo del warp.

### Altri concetti chiave per le prestazioni
- **Memory Coalescing**: quando i 32 thread di un warp accedono a locazioni **contigue e allineate** in Global Memory, il controller fonde gli accessi in un'unica (o pochissime) transazioni di memoria (es. linee da 128 B). Accessi sparsi/strided distruggono la banda effettiva.
- **Occupancy**: rapporto tra warp attivi su uno SM e massimo teorico supportato dall'hardware (limitato da registri e Shared Memory usati da ogni blocco). Un'alta *occupancy* permette allo *Warp Scheduler* di nascondere la latenza di memoria (*latency hiding*) passando istantaneamente a un altro warp pronto mentre uno attende dati dalla DRAM.

---

## 6. Confronto CUDA vs OpenCL (e altri modelli)

Nelle slide vengono messi direttamente a confronto **CUDA** (NVIDIA, estensione del C/C++) e **OpenCL** (*Open Computing Language*, standard Khronos cross-platform con approccio *library-based* più verboso).

### Mappatura concettuale e API
| Concetto | CUDA (NVIDIA) | OpenCL (Khronos) |
|---|---|---|
| **Spazio di esecuzione globale** | Grid | NDRange |
| **Gruppo cooperativo (stesso SM/CU)** | Block | Work-Group |
| **Singola unità di esecuzione** | Thread | Work-Item |
| **Qualificatore kernel** | `__global__ void ...` | `__kernel void ...` |
| **ID locale / blocco** | `threadIdx.x`, `blockIdx.x` | `get_local_id(0)`, `get_group_id(0)` |
| **Dimensione blocco / griglia** | `blockDim.x`, `gridDim.x` | `get_local_size(0)`, `get_num_groups(0)` |

### Confronto codice: Offload (Host) e Kernel (Device)

**CUDA** (compatto, estensioni sintattiche native):
```cpp
// --- Kernel (Device) ---
__global__ void helloworld()
{
    int thrId = threadIdx.x;
    int blkId = blockIdx.x;
    int thrNum = blockDim.x;
    int blkNum = gridDim.x;
    printf("[DEVICE] Hello World! Thread #%d/%d, Block #%d/%d\n",
           thrId, thrNum, blkId, blkNum);
}

// --- Offload (Host) ---
helloworld<<<3, 5>>>();
cudaDeviceSynchronize();
```

**OpenCL** (approccio *library-based*: gestione esplicita di coda, sorgente, compilazione runtime e kernel):
```c
// --- Kernel (Device) ---
__kernel void helloworld()
{
    int wiId  = get_local_id(0);
    int wgId  = get_group_id(0);
    int wiNum = get_local_size(0);
    int wgNum = get_num_groups(0);
    printf("[DEVICE] Hello World! Work-Item #%d/%d, Work-Group #%d/%d\n",
           wiId, wiNum, wgId, wgNum);
}

// --- Offload (Host) ---
command_queue = clCreateCommandQueue(context, device_id, 0, &ret);
program = clCreateProgramWithSource(context, 1, (const char **)&source_str,
                                    (const size_t *)&source_size, &ret);
ret = clBuildProgram(program, 1, &device_id, NULL, NULL, NULL);
kernel = clCreateKernel(program, "hello", &ret);
ret = clEnqueueTask(command_queue, kernel, 0, NULL, NULL);
```

### Compilazione ed esecuzione CUDA
```bash
nvcc code.cu -o myprogram
./myprogram
```

### Altri framework moderni
| Modello | Vendor / Standard | Linguaggio / Approccio | Note |
|---|---|---|---|
| **HIP** | AMD | C++ quasi identico a CUDA | Stack ROCm; conversione automatica via `hipify` |
| **SYCL / oneAPI** | Khronos / Intel | C++17 single-source con template | Target eterogeneo: CPU + GPU + FPGA |
| **Metal** | Apple | Objective-C / Swift / C++ | Unified memory su Apple Silicon |
| **Vulkan Compute** | Khronos | SPIR-V, basso livello | Cross-vendor, molto verboso |
| **OpenMP 4.5+** | OpenMP ARB | Direttive `#pragma omp target` | Offloading basato su direttive su loop |

---

## 7. Quando usare la GPU (e quando no)

| ✅ Adatto alla GPU | ❌ Non adatto alla GPU |
|---|---|
| Algebra lineare densa (GEMM, SVD) | Codice fortemente seriale o con molti *branch* complessi (alta divergenza) |
| Elaborazione immagini/video e convoluzioni (*stencil* regolari) | Strutture dati *pointer-chasing* (alberi, grafi irregolari, liste concatenate) |
| Deep Learning (training e inference) | Problemi piccoli (overhead di lancio kernel e copia PCIe > guadagno) |
| Simulazioni Monte Carlo, sistemi di particelle | Carichi a bassissima latenza su singola richiesta (< 1 ms, meglio CPU) |
| Pipeline di *Computer Vision* (*Face Detection*, filtri per-pixel) | Macchine a stati e logica di controllo complessa |

---

## Riferimenti slide (`[[09 - General-Purpose GPUs.pdf]]`)
- **Slide 2–6**: Storia GP-GPU, computing modes (GP, HPC, EC, RT), passaggio da OpenGL a calcolo generico.
- **Slide 7–10**: Pipeline *Face Detection*, `binarizeImage`, paradigma **SPMD** (*not SIMD*).
- **Slide 11–16**: Pipeline `FU → DU → LD → EX → MEM`, condivisione negli **SM**, GPU discrete (PCIe, NUMA) vs integrate (SoC, Shared Memory / UVM).
- **Slide 17–22**: Stack software (OpenGL vs CUDA/OpenCL), i 3 pilastri (Offload, `Grid/Block/Thread`, `__syncthreads()`, workspace).
- **Slide 23–24**: Esecuzione in **Lockstep**, branch divergence (`NOP`), **Warp** (32 thread) e **memory coalescing**.
- **Slide 25–29**: Spazi di memoria NUMA, tabella GT 640 vs GTX 980, API CUDA (`cudaHostAlloc`, `cudaMalloc`, `__shared__`, `cudaMemcpy`/`Async`) e benchmark tempi di accesso.
- **Slide 30–32**: Confronto **CUDA vs OpenCL** (offload + kernel) e compilazione con `nvcc`.

---

## Collegamenti
- [[Informatica industriale]] — Indice generale del corso
- [[Programmazione parallela]] — Leggi di Moore/Dennard, Amdahl, work partitioning e offloading
- [[Concorrenza e sincronizzazione]] — Primitive di sincronizzazione, barriere, modelli di memoria
