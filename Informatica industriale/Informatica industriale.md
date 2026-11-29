# INFORMATICA INDUSTRIALE — Indice

> **Corso:** Informatica Industriale 2026 — UNIMORE  
> **Materiale e Appunti Lab:** [[LAB_MATERIAL]] · [[Posix]]

---

## Argomenti del corso

| # | Argomento | Slide | Collegamenti Lab |
|---|---|---|---|
| 01 | [[Automi e macchine a stati finiti]] | [[02 - Automata and machines.pdf]] | [[Lab_Arduino.pdf]] |
| 02 | [[Ingegneria software embedded]] | [[04 - Engineering embedded software.pdf]] | [[Lab_Cpp.pdf]], [[Lab_STM.pdf]] |
| 03 | [[PLC e automazione industriale]] | [[05 - Programmable logic controllers.pdf]], [[06 - PLC programming.pdf]] | [[Lab_Codesys.pdf]] |
| 04 | [[Programmazione parallela]] | [[07 - Parallel programming.pdf]] | [[Lab_RaspberryPi.pdf]] |
| 05 | [[GPGPU e calcolo su GPU]] | [[07 - Parallel programming.pdf]] | — |
| 06 | [[Concorrenza e sincronizzazione]] | [[08 - Concurrency.pdf]] | [[Posix]], [[Lab_PThreads.pdf]] |

---

## Mappa rapida dei contenuti

- **Fondamenti e Software Embedded:** [[Automi e macchine a stati finiti]] $\rightarrow$ [[Ingegneria software embedded]]
- **Automazione Industriale:** [[PLC e automazione industriale]] $\rightarrow$ [[Lab_Codesys.pdf]]
- **Calcolo Parallelo e Architetture:** [[Programmazione parallela]] $\rightarrow$ [[GPGPU e calcolo su GPU]]
- **Concorrenza e Sistemi POSIX:** [[Concorrenza e sincronizzazione]] $\rightarrow$ [[Posix]]

---

## 📅 Piano di Studio in 7 Giorni

Un percorso strutturato giorno per giorno per coprire tutta la teoria del corso e collegarla con la pratica di laboratorio ([[LAB_MATERIAL]] e [[Posix]]):

| Giorno | Argomento Principale | Obiettivi e Contenuti |
|:---:|---|---|
| **Giorno 1** | [[Automi e macchine a stati finiti]] | Macchine a stati finiti (automi), processi sincroni (polling/busy-wait) vs asincroni (`yield`, `sleep`). |
| **Giorno 2** | [[Ingegneria software embedded]] | Principi SOLID per embedded (SRP, ISP, DIP), Design Patterns, State Pattern per FSM e architettura HAL (Proxy + Adapter). |
| **Giorno 3** | [[PLC e automazione industriale]] | Architettura hardware PLC (no-OS, determinismo), differenze con MCU/MPU, sistema I/O, attuatori e alimentazione sourcing/sinking. |
| **Giorno 4** | [[Programmazione parallela]] | Parallel vs distributed computing, speed-up vs scale-up, leggi di Moore/Dennard, legge di Amdahl, modelli di threading e partitioning. |
| **Giorno 5** | [[GPGPU e calcolo su GPU]] | Da grafica (OpenGL) a calcolo generico, confronto CPU vs GPU, pipeline GPU, Streaming Multiprocessor (SM), limiti SIMT e framework (CUDA, HIP, SYCL, Metal). |
| **Giorno 6** | [[Concorrenza e sincronizzazione]] | Concorrenza competitiva vs cooperativa, Message Passing (`send`/`receive`, RPC), memoria condivisa, atomicità, critical section, mutex e semafori. |
| **Giorno 7** | [[Concorrenza e sincronizzazione]] *(Approfondimento & Lab)* | Pattern Producer/Consumer, deadlock e prevenzione, e applicazione pratica con [[Posix]] (PThreads in [[Lab_PThreads.pdf]]). |
