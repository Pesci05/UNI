---
title: Fondamenti di Elettronica - Indice di Studio
tags:
  - elettronica
  - indice
  - studio
aliases:
  - Fondamenti di Elettronica
  - Indice Fondamenti di Elettronica
---

# Fondamenti di Elettronica — Indice di Studio

> [!info] Come usare questo indice
> Questa nota organizza gli argomenti del corso di Fondamenti di Elettronica 2026.
> Per ogni modulo trovi:
> - **Checkbox** (`- [ ]`) per tracciare l'avanzamento dello studio
> - **Slide**: collegamento alla dispensa teorica in PDF
> - **Lab/Esercizi**: collegamento al materiale pratico o note con circuiti risolti
> - **Argomenti chiave**: i concetti principali trattati nel modulo

---

## 1. Fondamenti Analogici

- [ ] **Analisi dei circuiti — Leggi fondamentali**
  - Slide: [[01 - Nuts and Bolts of Electronics.pdf]]
  - Lab/Esercizi: [[Esempi circuiti risolti]]
  - Argomenti chiave: Leggi di Kirchhoff (KCL, KVL), legge di Ohm, serie/parallelo, sovrapposizione degli effetti, teoremi di Thevenin e Norton, convenzioni di potenza.

- [ ] **Componenti passivi — R, C, L e impedenza**
  - Slide: [[01 - Nuts and Bolts of Electronics.pdf]]
  - Lab/Esercizi: [[Esempi circuiti risolti]]
  - Argomenti chiave: Resistori (partitori), condensatori ($I=C\,dV/dt$), induttori ($V=L\,dI/dt$), segnali AC/DC, analisi di Fourier, impedenza complessa e fasori.

- [ ] **Dispositivi a semiconduttore — Diodi e Transistor**
  - Slide: [[01 - Nuts and Bolts of Electronics.pdf]]
  - Lab/Esercizi: [[Esempi circuiti risolti]]
  - Argomenti chiave: Diodi (PN, Zener, LED, fotodiodo, Schottky), BJT (regioni, $\beta$, switch), MOSFET (termini, $V_{TH}$, $V_{OD}$, triode/saturazione).

- [ ] **Amplificatori operazionali**
  - Slide: [[01 - Nuts and Bolts of Electronics.pdf]]
  - Lab/Esercizi: —
  - Argomenti chiave: Op-amp ideale vs reale, retroazione negativa, configurazioni base (invertente, non-invertente, buffer), limiti reali (slew rate, GBW).

---

## 2. Elettronica Digitale e Sistemi

- [ ] **Elettronica digitale**
  - Slide: [[02 - Digital Electronics.pdf]]
  - Lab/Esercizi: [[LABORATORIO]]
  - Argomenti chiave: Porte logiche, ALU, encoder/decoder, MUX/DEMUX, logica combinatoria vs sequenziale, flip-flop, registri, FSM.

- [ ] **Sistemi embedded e microcontrollori**
  - Slide: [[05 - A-D and D-A Conversion.pdf]], [[06 - Wired Protocols.pdf]]
  - Lab/Esercizi: [[LABORATORIO]], [[Lezione_Lab_1.pdf]]
  - Argomenti chiave: Architettura MCU (Harvard, SRAM/FLASH, I/O), clock, protocolli seriali (UART, SPI, I²C, CAN), low-power e toolchain.

---

## 3. Sensori e Power Management

- [ ] **Sensori e trasduttori**
  - Slide: [[03 - Sensors and Actuators.pdf]]
  - Lab/Esercizi: [[Lezione_Lab_1.pdf]], [[Lezione_Lab_Magnetometro_Protocollo_I2C.pdf]]
  - Argomenti chiave: Temperatura, forza/coppia, posizione, accelerazione (MEMS), magnetici, corrente.

- [ ] **Potenza, termica e affidabilità**
  - Slide: [[04 - Power Supply.pdf]]
  - Lab/Esercizi: [[LABORATORIO]]
  - Argomenti chiave: Perdite di potenza, rete termica ($R_{th}$), dissipatori, SOA, derating, affidabilità (MTBF), protezioni (TVS, eFuse, watchdog).

---

## 📅 Piano di Studio (10 Giorni)

> [!tip] Obiettivo del piano
> Un percorso strutturato per coprire teoria ed esercizi pratici ([[LABORATORIO]] e [[Esempi circuiti risolti]]).

- [ ] **Giorno 1 — Leggi Fondamentali**: [[Analisi dei circuiti - Leggi fondamentali]]
- [ ] **Giorno 2 — Passivi e Impedenza**: [[Componenti passivi - R, C, L e impedenza]]
- [ ] **Giorno 3 — Semiconduttori (BJT)**: [[Dispositivi a semiconduttore - Diodi e Transistor]]
- [ ] **Giorno 4 — Semiconduttori (MOSFET)**: [[Dispositivi a semiconduttore - Diodi e Transistor]]
- [ ] **Giorno 5 — Op-Amp**: [[Amplificatori operazionali]]
- [ ] **Giorno 6 — Elettronica Digitale**: [[Elettronica digitale]]
- [ ] **Giorno 7 — Sensori**: [[Sensori e trasduttori]]
- [ ] **Giorno 8 — Sistemi Embedded**: [[Sistemi embedded e microcontrollori]]
- [ ] **Giorno 9 — Potenza e Affidabilità**: [[Potenza, termica e affidabilità]]
- [ ] **Giorno 10 — Esercitazione Finale**: [[Esempi circuiti risolti]] (RC, Zener, ripasso generale)

---

## Note e Risorse Correlate

- **Materiale Lab:** [[LABORATORIO]]
- **Circuiti Risolti:** [[Esempi circuiti risolti]]
- **Dispense Corso:** [[Dispense del Corso - Fondamenti di Elettronica.pdf]]
