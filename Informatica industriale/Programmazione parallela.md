# Programmazione parallela

> Nota derivata da [[Informatica industriale]] — macro-argomento: **Parallel computing, architetture (SMP/AMP/NUMA), legge di Amdahl, modelli di threading, data parallelism, reduction e tasking**.
>
> **Riferimento slide:** [[07 - Parallel programming.pdf]]

---

## Parallel vs Distributed Computing

| Tipo | Modello | Descrizione | Esempi |
|------|---------|-------------|--------|
| **Parallel Computing** | **Cooperativo** | Stesso computer, partizionamento su più compute engine (processi/thread) | PThreads con memoria condivisa, multi-processo locale |
| **Distributed Computing** | **Competitivo** | Più computer collegati in rete | Multi-processo con MPI, MQTT (*message passing*) |

---

## Obiettivi del parallelismo

- **Scale-out** (*Speed-up*): risolvere lo **stesso** algoritmo in meno tempo (o minor potenza) $\rightarrow$ metrica: **end-to-end latency**
- **Scale-up**: risolvere problemi **più grandi** nello stesso tempo dividendoli in sottoproblemi $\rightarrow$ metrica: **throughput**

---

## Perché si preferisce il parallelo

1. **Economico**  
   Il costo di un processore single-core più veloce cresce esponenzialmente; i multi-core offrono migliore rapporto prezzo/prestazioni.

2. **Fisico (leggi di Moore e Dennard)**  
   - **Legge di Moore**: densità transistor raddoppia ~ogni 18–24 mesi (ancora valida)
   - **Legge di Dennard** (*scaling*): riducendo le dimensioni, potenza per unità di area / performance per watt cresceva allo stesso ritmo $\rightarrow$ **non più vera** dal ~2005 (*power wall*, *frequency wall* — Herb Sutter: *"The free lunch is over"*)  
   $\rightarrow$ Aumentare il clock / ILP non scala più (troppa densità termica); serve **parallelismo**.

> **Conseguenza:** le architetture cambiano e **il programma deve sfruttarle esplicitamente**. Il programmatore **deve conoscere l'architettura target** (e programmare in parallelo è intrinsecamente difficile, soprattutto il debug — cfr. Kernighan).

---

## Legge di Amdahl

> Per quanto un programma sia parallelizzabile, esisterà sempre una **porzione seriale fissa** che limita lo speed-up massimo.

$$S_{\text{max}} = \frac{1}{(1 - p) + \frac{p}{N}}$$
- $p$ = frazione parallelizzabile  
- $N$ = numero di processori  
- $(1-p)$ = porzione seriale (collo di bottiglia)

> **Esempio numerico (slide):** programma sequenziale da $100\,\text{s}$ con $p = 95\%$ ($95\,\text{s}$ parallelizzabili, $5\,\text{s}$ seriali) su $N = 10^9$ core ($T_{\text{par}} \to 0$):  
> $$T_{\text{tot}} = 100 - 95 = 5\,\text{s} \implies S_{\text{max}} = \frac{100}{5} = 20\times$$  
> Anche con un miliardo di core, lo speed-up massimo resta **20x**.

---

## Tipi di multiprocessore

| Architettura | Memoria & Accesso | Descrizione | Schema |
|---|---|---|---|
| **Simmetrico (SMP)** | **UMA** (*Uniform Memory Access*) | Tutti i core uguali, connessi via bus condiviso alla memoria centrale | ![[Pasted image 20261005151438.png]] |
| **Asimmetrico (AMP)** | **UMA** (*Uniform Memory Access*) | Core divisi in sottosistemi (es. ARM `big.LITTLE`, NVIDIA Tegra X2), velocità/architetture diverse | ![[Pasted image 20261005151457.png]] |
| **Memoria distribuita condivisa** | **NUMA** (*Non-Uniform Memory Access*) | Ogni core ha cache locale (**L1/L2** + **SPM** *ScratchPad Memory SRAM*); interconnessione scalabile verso banchi DRAM distinti | ![[Pasted image 20261224175700.png]] |

> **Riferimento slide:** [[07 - Parallel programming.pdf#page=20|07 - Parallel programming, pagina 20]]

### UMA vs NUMA
- **UMA:** ogni core accede a tutta la memoria condivisa con la **stessa latenza**.
- **NUMA:** lo spazio di indirizzamento è condiviso (ogni thread può accedere a ogni cella), ma il **tempo di accesso dipende dalla distanza fisica** tra core e banco di memoria (es. `0` cicli su memoria locale, `10` o `20` cicli su banchi remoti `MEM0`–`MEM3`). Tipico di sistemi many-core, acceleratori embedded e GPU.

---

## Definizioni fondamentali

| Termine | Definizione |
|---------|-------------|
| **Core** | Unità di calcolo (circuito elettronico) con ALU, registri, cache locale che esegue istruzioni |
| **Programma** | Implementazione statica di un algoritmo |
| **Processo** | Istanza in esecuzione di un programma (spazio indirizzi proprio) |
| **Thread** | Unità di esecuzione leggera dentro un processo (condivide memoria) |
| **Task** | Sottoinsieme di istruzioni / unità di lavoro assegnabile |

---

## Threading Model: Fork-Join e Master-Slave

- Thread **master** genera un team di thread **slave** tramite `fork` (`pthread_create`)
- I thread eseguono in parallelo nella **parallel region**
- `join` (`pthread_join`) funge da **barriera**: sincronizza, attende la terminazione degli slave e raccoglie i risultati
- **Fork-Join vs Master-Slave:** nel modello *Master-Slave*, durante la regione parallela anche il thread Master può eseguire lavoro utile (`other_fn()` o la stessa funzione dei worker) prima di chiamare `join`.
- Modello naturale per ricorsione parallela (es. *divide-et-impera*).

```c
// Schema tipico Fork-Join / Master-Slave in PThreads
for (int i = 0; i < NTHREADS; i++)
    pthread_create(&mythreads[i], &myattr, my_pthread_fn, args); // FORK

// PARALLEL REGION (in Master-Slave qui il master può eseguire other_fn())

for (int i = 0; i < NTHREADS; i++)
    pthread_join(mythreads[i], &returnvalue); // JOIN (barriera)
```

---

## Divisione del lavoro (Work Partitioning)

Tre strategie principali:

1. **Data Parallelism** — Stesso codice su porzioni diverse dei dati (*data/loop decomposition*, SPMD/SIMD) + **Reduction**
2. **Task Parallelism** — Codici/unità di lavoro diversi su dati diversi o con dipendenze (**Work Queue** / **Pipelining**)
3. **Offloading** — Delegare calcolo a acceleratore (GPU, FPGA, ecc.)

---

### Data Parallelism (dettaglio)

I dati (es. array, matrici/immagini) vengono divisi in **chunk** tra $T$ thread ($0 \le \text{thread}_{ID} < T$), mappando l'indice del ciclo sull'ID del thread:

1. **Caso 1 — $N$ multiplo di $T$:**
   $$chunk = \frac{N}{T}, \quad i_{\text{start}} = \text{thread}_{ID} \cdot chunk, \quad i_{\text{end}} = i_{\text{start}} + chunk$$

2. **Caso 2 — $N$ NON multiplo di $T$:**
   $$chunk = \left\lfloor \frac{N}{T} \right\rfloor + 1, \quad chunk_{\text{last}} = N \bmod chunk$$
   - L'ultimo thread (convenzionalmente $\text{thread}_{ID} = T - 1$, poiché non sappiamo quale finirà per ultimo temporalmente) riceve $chunk_{\text{last}}$ iterazioni (meno degli altri).

3. **Caso 3 — $N < T$:**
   - Più thread che elementi: alcuni thread restano senza lavoro (0 iterazioni).

> **Buone pratiche PThreads (Engineer's corner):**
> - **Boxing:** passare l'ID del thread attraverso il puntatore `void *args` di `pthread_create`.
> - **Marshaling (no variabili globali):** impacchettare in una `struct` dedicata i dati del task (`thread_id`, puntatore all'array `arr`, `istart`, `iend`).

- **Problema:** *load imbalance* → con partizionamento statico, alcuni chunk richiedono più tempo → thread che finiscono prima restano **IDLE**  
  ![[Pasted image 20261020104024.png|427]]

---

### Reduction

Tecnica per eseguire in parallelo calcoli di ricorrenza con operatori **associativi e commutativi** (es. somma o media di un array/vettore), evitando contese in scrittura sulla variabile condivisa:

1. Ogni thread crea una **copia privata locale** sul proprio stack (es. `local_sum`) e accumula il risultato parziale sul proprio chunk (`istart` $\rightarrow$ `iend`).
2. Al termine della regione parallela (dopo la `join`), i risultati parziali vengono combinati nella variabile globale condivisa (`sum`).
3. Nel marshaling della `struct` (versione *no-global-var*), si include anche il campo per restituire `local_sum`.

---

### Soluzione al Load Imbalance: Tasking e Work Queue dinamica

Per carichi dinamici o irregolari si passa al paradigma **Tasking** (modello **Producer-Consumer**):
- Il lavoro è suddiviso in **unità atomiche (task)** inserite in una **coda condivisa thread-safe** (protetta internamente da mutex/semafori).
- Primitive: `q_push` (producer, un task può anche generare e accodare altri task) e `q_pop` (consumer).
- Nessun thread resta fermo (*IDLE*) finché ci sono task disponibili in coda.
- Implementazione tipica come coda **FIFO**, ma può supportare dipendenze più complesse (es. padre-figlio $\rightarrow$ **DAG**, *Directed Acyclic Graph*).  
  ![[Pasted image 20261020104300.png|339]]

---

## Tassonomia modelli di threading e sincronizzazione

| Creational Threading | Synchronization |
|----------------------|-----------------|
| Fork-join | Barrier |
| Master-slave | Critical-section / Atomic |
| Team of threads | Locks, Semaphores, Mutexes |

| Work Partitioning | Behavioral |
|-------------------|------------|
| Data-parallelism | Producer-Consumer |
| Reduction | Collaborative (multi-thread) |
| Tasking / Queue | Competitive (multi-process) |
| Offloading | |

---

## Collegamenti
- [[Informatica industriale]] — Indice generale
- [[Concorrenza e sincronizzazione]] — Primitive di sincronizzazione, mutex, semafori, pattern
- [[GPGPU e calcolo su GPU]] — Offloading su GPU
- [[FPGA - Field Programmable Gate Arrays]] — Offloading su hardware riconfigurabile
