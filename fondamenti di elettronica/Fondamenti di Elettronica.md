# FONDAMENTI DI ELETTRONICA — Indice

> **Corso:** Fondamenti di Elettronica — UNIMORE  
> **Appunti e Dispense:** [[LABORATORIO]] · [[Dispense del Corso - Fondamenti di Elettronica.pdf]] · [[Esempi circuiti risolti]]

---

## Argomenti del corso

| # | Argomento | Slide | Collegamenti Lab |
|---|---|---|---|
| 01 | [[Analisi dei circuiti - Leggi fondamentali]] | [[01 - Nuts and Bolts of Electronics.pdf]] | [[Esempi circuiti risolti]] |
| 02 | [[Componenti passivi - R, C, L e impedenza]] | [[01 - Nuts and Bolts of Electronics.pdf]] | [[Esempi circuiti risolti]] |
| 03 | [[Dispositivi a semiconduttore - Diodi e Transistor]] | [[01 - Nuts and Bolts of Electronics.pdf]] | [[Esempi circuiti risolti]] |
| 04 | [[Amplificatori operazionali]] | [[01 - Nuts and Bolts of Electronics.pdf]] | — |
| 05 | [[Elettronica digitale]] | [[02 - Digital Electronics.pdf]] | [[LABORATORIO]] |
| 06 | [[Sensori e trasduttori]] | [[03 - Sensors and Actuators.pdf]] | [[Lezione_Lab_1.pdf]], [[Lezione_Lab_Magnetometro_Protocollo_I2C.pdf]] |
| 07 | [[Sistemi embedded e microcontrollori]] | [[05 - A-D and D-A Conversion.pdf]], [[06 - Wired Protocols.pdf]] | [[LABORATORIO]], [[Lezione_Lab_1.pdf]] |
| 08 | [[Potenza, termica e affidabilità]] | [[04 - Power Supply.pdf]] | [[LABORATORIO]] |
| 09 | [[Esempi circuiti risolti]] | [[Dispense del Corso - Fondamenti di Elettronica.pdf]] | — |

---

## Mappa rapida dei contenuti

- **Fondamenti Analogici:** [[Analisi dei circuiti - Leggi fondamentali]] $\rightarrow$ [[Componenti passivi - R, C, L e impedenza]] $\rightarrow$ [[Dispositivi a semiconduttore - Diodi e Transistor]] $\rightarrow$ [[Amplificatori operazionali]]
- **Elettronica Digitale e Controllo:** [[Elettronica digitale]] $\rightarrow$ [[Sistemi embedded e microcontrollori]]
- **Interfaccia con il Mondo Fisico:** [[Sensori e trasduttori]] $\rightarrow$ [[LABORATORIO]]
- **Alimentazione, Termica e Pratica:** [[Potenza, termica e affidabilità]] $\rightarrow$ [[Esempi circuiti risolti]]

---

## 📅 Piano di Studio in 10 Giorni

Un percorso strutturato giorno per giorno per coprire tutta la teoria del corso e collegarla con gli esercizi e la pratica di laboratorio ([[LABORATORIO]] e [[Esempi circuiti risolti]]):

| Giorno | Argomento Principale | Obiettivi e Contenuti |
|:---:|---|---|
| **Giorno 1** | [[Analisi dei circuiti - Leggi fondamentali]] | Leggi di Kirchhoff (KCL, KVL), legge di Ohm, serie/parallelo, sovrapposizione degli effetti, teoremi di Thevenin e Norton, convenzioni di potenza. |
| **Giorno 2** | [[Componenti passivi - R, C, L e impedenza]] | Resistori (partitori), condensatori ($I=C\,dV/dt$), induttori ($V=L\,dI/dt$), segnali AC/DC, analisi di Fourier, impedenza complessa e fasori. |
| **Giorno 3** | [[Dispositivi a semiconduttore - Diodi e Transistor]] | Diodi (PN/Shockley, Zener, LED, fotodiodo, Schottky) e BJT (NPN/PNP, regioni cut-off/saturazione/attiva, $\beta$, switch, curve $I_C-V_{CE}$). |
| **Giorno 4** | [[Dispositivi a semiconduttore - Diodi e Transistor]] *(Approfondimento)* | MOSFET (4 terminali, $V_{TH}$, $V_{OD}$, triode/saturazione, curve $I_D-V_{DS}$), confronti BJT vs MOSFET e comportamento termico. |
| **Giorno 5** | [[Amplificatori operazionali]] | Op-amp ideale vs reale, comparatore, retroazione negativa (*virtual short*), configurazioni base (invertente, non-invertente, buffer, sommatore, integratore/derivatore) e limiti reali (slew rate, GBW). |
| **Giorno 6** | [[Elettronica digitale]] | Porte logiche, ALU, encoder/decoder, MUX/DEMUX, logica combinatoria vs sequenziale, flip-flop JK, registri a scorrimento, FSM e confronto MPU vs MCU. |
| **Giorno 7** | [[Sensori e trasduttori]] | Temperatura (termocoppie, Pt100, termistori), forza/coppia (estensimetri, piezo), posizione (encoder, resolver), accelerazione (MEMS), magnetici (Hall) e corrente (shunt Kelvin, Rogowski). |
| **Giorno 8** | [[Sistemi embedded e microcontrollori]] | Architettura MCU (Harvard, SRAM/FLASH, memory-mapped I/O), clock/PLL, protocolli seriali (UART, SPI, I²C, USB, CAN), low-power e toolchain ([[LABORATORIO]]). |
| **Giorno 9** | [[Potenza, termica e affidabilità]] | Perdite di potenza, rete termica ($R_{th}$) e dissipatori, SOA, second breakdown, derating, affidabilità (MTBF/FIT, Arrhenius) e protezioni (TVS, eFuse, ESD, watchdog). |
| **Giorno 10** | [[Esempi circuiti risolti]] | Esercizi svolti su carica/scarica di un condensatore RC ($\tau = RC$) e dimensionamento completo di un regolatore a diodo Zener con e senza carico. |
