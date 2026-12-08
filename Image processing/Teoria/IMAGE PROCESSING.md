---
title: Image Processing - Indice di Studio
tags:
  - image-processing
  - indice
  - studio
aliases:
  - Image Processing
  - Indice Image Processing
---

# Image Processing — Indice di Studio

> [!info] Come usare questo indice
> Questa nota organizza gli argomenti del corso di Image Processing 2026.
> Per ogni modulo trovi:
> - **Checkbox** (`- [ ]`) per tracciare l'avanzamento dello studio
> - **Slide**: collegamento alla dispensa teorica in PDF
> - **Lab**: collegamento al materiale di laboratorio in [[IMAGE FORMATION]]
> - **Argomenti chiave**: i concetti principali trattati nel modulo

---

## 1. Fondamenti e Strumenti

- [ ] **Introduzione**
  - Slide: [[01 - Introduzione]]
  - Lab: [[IMAGE FORMATION]]
  - Argomenti chiave: Concetti base, immagini multidimensionali, tipi di output, obiettivi del processing.

- [ ] **Immagini Digitali**
  - Slide: [[02 - Immagini Digitali]]
  - Lab: [[IMAGE FORMATION#Da immagine continua a digitale]]
  - Argomenti chiave: Spettro EM, visione umana, campionamento spaziale/temporale, quantizzazione.

- [ ] **Introduzione a NumPy**
  - Slide: [[07 - Introduzione a NumPy]]
  - Lab: [[IMAGE FORMATION#OpenCV: frame come array NumPy]]
  - Argomenti chiave: Array, slicing, indicizzazione, viste vs copie, performance in OpenCV.

---

## 2. Elaborazione nel Dominio Spaziale

- [ ] **Istogrammi**
  - Slide: [[03 - Istogrammi]]
  - Lab: [[IMAGE FORMATION#Esposizione vs Gain (a parità di luminosità finale)]]
  - Argomenti chiave: Luminosità, contrasto, binning, istogrammi a colori.

- [ ] **Operatori Puntuali**
  - Slide: [[04 - Operatori Puntuali]]
  - Lab: [[IMAGE FORMATION#Tipi di Threshold]]
  - Argomenti chiave: Operatori omogenei, thresholding, clamping, equalizzazione istogrammi.

- [ ] **Filtri**
  - Slide: [[05 - Filtri]]
  - Lab: [[IMAGE FORMATION#CANNY edge detector: Pipeline]]
  - Argomenti chiave: Filtri lineari, convoluzione, kernel, padding, filtro gaussiano.

- [ ] **Rumore e Filtri Non Lineari**
  - Slide: [[06 - Rumore e Filtri Non Lineari]]
  - Lab: [[IMAGE FORMATION#Sorgenti di rumore]]
  - Argomenti chiave: Tipi di rumore (Salt & Pepper, Gaussiano, etc.), image restoration, filtri mediani/min/max.

- [ ] **Edge Detection**
  - Slide: [[08 - Edge Detection]]
  - Lab: [[IMAGE FORMATION#Edges to countours]], [[IMAGE FORMATION#CANNY edge detector: Pipeline]]
  - Argomenti chiave: Derivate, gradiente, Sobel, pipeline di Canny (NMS, doppia soglia, isteresi).

---

## 3. Colore, Complessità e Frequenze

- [ ] **Il Colore**
  - Slide: [[09 - Il Colore]]
  - Lab: [[IMAGE FORMATION#Selezione spettrale (Spectral selection)]]
  - Argomenti chiave: Fisica colore, teoria tristimolo, scala grigi, spazi colore (RGB, HSV, CIELAB).

- [ ] **Complessità Computazionale**
  - Slide: [[10 - Complessità Computazionale]]
  - Argomenti chiave: Analisi prestazioni, notazione Big O.

- [ ] **Trasformata di Fourier**
  - Slide: [[11 - Trasformata di Fourier]]
  - Argomenti chiave: Dominio frequenze, serie di Fourier, DFT 2D, teorema convoluzione, filtri (passa-basso/alto/notch).

---

## 📅 Piano di Studio (14 Giorni)

> [!tip] Obiettivo del piano
> Percorso strutturato per coprire teoria e pratica in [[IMAGE FORMATION]].

- [ ] **Giorno 1-2**: Fondamenti ([[01 - Introduzione|Introduzione]], [[02 - Immagini Digitali|Immagini Digitali]])
- [ ] **Giorno 3**: Strumenti ([[07 - Introduzione a NumPy|Introduzione a NumPy]])
- [ ] **Giorno 4-5**: Operazioni spaziali ([[03 - Istogrammi|Istogrammi]], [[04 - Operatori Puntuali|Operatori Puntuali]])
- [ ] **Giorno 6-7**: Filtri e Rumore ([[05 - Filtri|Filtri]], [[06 - Rumore e Filtri Non Lineari|Rumore e Filtri Non Lineari]])
- [ ] **Giorno 8-9**: Rilevamento bordi ([[08 - Edge Detection|Edge Detection]])
- [ ] **Giorno 10-11**: Gestione colore ([[09 - Il Colore|Il Colore]])
- [ ] **Giorno 12**: Performance ([[10 - Complessità Computazionale|Complessità Computazionale]])
- [ ] **Giorno 13-14**: Frequenze e filtraggio ([[11 - Trasformata di Fourier|Trasformata di Fourier]])

---

## Note e Risorse Correlate

- **Laboratorio:** [[IMAGE FORMATION]]
