---
title: Informatica Industriale - Indice di Studio
tags:
  - informatica-industriale
  - indice
  - studio
aliases:
  - Informatica Industriale
  - Indice Informatica Industriale
---

# Informatica Industriale — Indice di Studio

> [!info] Come usare questo indice
> Questa nota organizza gli argomenti del corso di Informatica Industriale 2026.
> Per ogni modulo trovi:
> - **Checkbox** (`- [ ]`) per tracciare l'avanzamento dello studio
> - **Slide**: collegamento alla dispensa teorica in PDF
> - **Lab**: collegamento al materiale pratico o note POSIX
> - **Argomenti chiave**: i concetti principali trattati nel modulo

---

## 1. Fondamenti e Software Embedded

- [x] **Automi e macchine a stati finiti**
  - Slide: [[02 - Automata and machines.pdf]]
  - Lab: [[Lab_Arduino.pdf]]
  - Argomenti chiave: Macchine a stati finiti (automi), processi sincroni (polling/busy-wait) vs asincroni (`yield`, `sleep`).

- [x] **Ingegneria software embedded**
  - Slide: [[04 - Engineering embedded software.pdf]]
  - Lab: [[Lab_Cpp.pdf]], [[Lab_STM.pdf]]
  - Argomenti chiave: Principi SOLID per embedded (SRP, ISP, DIP), Design Patterns, State Pattern per FSM e architettura HAL (Proxy + Adapter).

---

## 2. Automazione Industriale

- [x] **PLC e automazione industriale**
  - Slide: [[05 - Programmable logic controllers.pdf]], [[06 - PLC programming.pdf]]
  - Lab: [[Lab_Codesys.pdf]]
  - Argomenti chiave: Architettura hardware PLC (no-OS, determinismo), differenze con MCU/MPU, sistema I/O, attuatori e alimentazione sourcing/sinking.

---

## 3. Calcolo Parallelo e Architetture

- [ ] **Programmazione parallela**
  - Slide: [[07 - Parallel programming.pdf]]
  - Lab: [[Lab_RaspberryPi.pdf]]
  - Argomenti chiave: Parallel vs distributed computing, speed-up vs scale-up, leggi di Moore/Dennard, legge di Amdahl, modelli di threading e partitioning.

- [ ] **GPGPU e calcolo su GPU**
  - Slide: [[07 - Parallel programming.pdf]]
  - Lab: —
  - Argomenti chiave: Da grafica (OpenGL) a calcolo generico, confronto CPU vs GPU, pipeline GPU, Streaming Multiprocessor (SM), limiti SIMT e framework (CUDA, HIP, SYCL, Metal).

- [ ] **FPGA - Field Programmable Gate Arrays**
  - Slide: [[10 - Field-Programmable Gate Arrays.pdf]]
  - Lab: —
  - Argomenti chiave: Reconfigurable computing, architettura FPGA (CLB, LUT, bitstream), High-Level Synthesis (HLS), SoC eterogenei (Xilinx Zynq/UltraScale+), programmazione CAD vs OpenCL e accelerazione CNN.

---

## 4. Concorrenza e Sistemi POSIX

- [ ] **Concorrenza e sincronizzazione**
  - Slide: [[08 - Concurrency.pdf]]
  - Lab: [[Posix]], [[Lab_PThreads.pdf]]
  - Argomenti chiave: Concorrenza competitiva vs cooperativa, Message Passing (`send`/`receive`, RPC), memoria condivisa, atomicità, critical section, mutex e semafori, pattern Producer/Consumer, deadlock.

---

## 📅 Piano di Studio (8 Giorni)

> [!tip] Obiettivo del piano
> Un percorso strutturato giorno per giorno per coprire tutta la teoria del corso e collegarla con la pratica di laboratorio ([[LAB_MATERIAL]] e [[Posix]]).

- [x] **Giorno 1 — FSM e Fondamenti**: [[Automi e macchine a stati finiti]]
- [x] **Giorno 2 — Software Engineering**: [[Ingegneria software embedded]]
- [x] **Giorno 3 — Automazione e PLC**: [[PLC e automazione industriale]]
- [ ] **Giorno 4 — Parallelismo**: [[Programmazione parallela]]
- [ ] **Giorno 5 — GPU Computing**: [[GPGPU e calcolo su GPU]]
- [ ] **Giorno 6 — Hardware Riconfigurabile ed Eterogeneo**: [[FPGA - Field Programmable Gate Arrays]]
- [ ] **Giorno 7 — Concorrenza Base**: [[Concorrenza e sincronizzazione]] (Teoria e primitive)
- [ ] **Giorno 8 — Concorrenza Avanzata e POSIX**: [[Concorrenza e sincronizzazione]] + [[Posix]]

---

## Note e Materiale Correlato

- **Materiale Lab Generale:** [[LAB_MATERIAL]]
- **Standard POSIX:** [[Posix]]
