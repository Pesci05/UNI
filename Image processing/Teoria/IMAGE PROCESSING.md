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
  - Slide: [[01_Introduzione.pdf]]
  - Lab: [[IMAGE FORMATION]]
  - Argomenti chiave: Concetti base, immagini multidimensionali, tipi di output, obiettivi del processing.

- [ ] **Immagini Digitali**
  - Slide: [[02_Immagini_Digitali.pdf]]
  - Lab: [[IMAGE FORMATION#Da immagine continua a digitale]]
  - Argomenti chiave: Spettro EM, visione umana, campionamento spaziale/temporale, quantizzazione.

- [ ] **Introduzione a NumPy**
  - Slide: [[07_Introduzione_Numpy.pdf]]
  - Lab: [[IMAGE FORMATION#OpenCV: frame come array NumPy]]
  - Argomenti chiave: Array, slicing, indicizzazione, viste vs copie, performance in OpenCV.

---

## 2. Elaborazione nel Dominio Spaziale

- [ ] **Istogrammi**
  - Slide: [[03_Istogrammi.pdf]]
  - Lab: [[IMAGE FORMATION#Esposizione vs Gain (a parità di luminosità finale)]]
  - Argomenti chiave: Luminosità, contrasto, binning, istogrammi a colori.

- [ ] **Operatori Puntuali**
  - Slide: [[04_Operatori puntuali.pdf]]
  - Lab: [[IMAGE FORMATION#Tipi di Threshold]]
  - Argomenti chiave: Operatori omogenei, thresholding, clamping, equalizzazione istogrammi.

- [ ] **Filtri**
  - Slide: [[05_Filtri.pdf]]
  - Lab: [[IMAGE FORMATION#CANNY edge detector: Pipeline]]
  - Argomenti chiave: Filtri lineari, convoluzione, kernel, padding, filtro gaussiano.

- [ ] **Rumore e Filtri Non Lineari**
  - Slide: [[06_Rumore e filtri non lineari.pdf]]
  - Lab: [[IMAGE FORMATION#Sorgenti di rumore]]
  - Argomenti chiave: Tipi di rumore (Salt & Pepper, Gaussiano, etc.), image restoration, filtri mediani/min/max.

- [ ] **Edge Detection**
  - Slide: [[08_Edge detection.pdf]]
  - Lab: [[IMAGE FORMATION#Edges to countours]], [[IMAGE FORMATION#CANNY edge detector: Pipeline]]
  - Argomenti chiave: Derivate, gradiente, Sobel, pipeline di Canny (NMS, doppia soglia, isteresi).

---

## 3. Colore, Complessità e Frequenze

- [ ] **Il Colore**
  - Slide: [[09_Colore.pdf]]
  - Lab: [[IMAGE FORMATION#Selezione spettrale (Spectral selection)]]
  - Argomenti chiave: Fisica colore, teoria tristimolo, scala grigi, spazi colore (RGB, HSV, CIELAB).

- [ ] **Complessità Computazionale**
  - Slide: [[10_Introduzione_complessita_computazionale.pdf]]
  - Argomenti chiave: Analisi prestazioni, notazione Big O.

- [ ] **Trasformata di Fourier**
  - Slide: [[11_Trasformata di fourie_I.pdf]], [[12_Trasformata di Fourier - Parte II.pdf]]
  - Argomenti chiave: Dominio frequenze, serie di Fourier, DFT 2D, teorema convoluzione, filtri (passa-basso/alto/notch).

---

## 📅 Piano di Studio (14 Giorni)

> [!tip] Obiettivo del piano
> Percorso strutturato per coprire teoria e pratica in [[IMAGE FORMATION]].

- [ ] **Giorno 1-2**: Fondamenti ([[Introduzione]], [[Immagini Digitali]])
- [ ] **Giorno 3**: Strumenti ([[Introduzione a NumPy]])
- [ ] **Giorno 4-5**: Operazioni spaziali ([[Istogrammi]], [[Operatori Puntuali]])
- [ ] **Giorno 6-7**: Filtri e Rumore ([[Filtri]], [[Rumore e Filtri Non Lineari]])
- [ ] **Giorno 8-9**: Rilevamento bordi ([[Edge Detection]])
- [ ] **Giorno 10-11**: Gestione colore ([[Il Colore]])
- [ ] **Giorno 12**: Performance ([[Complessità Computazionale]])
- [ ] **Giorno 13-14**: Frequenze e filtraggio ([[Trasformata di Fourier]])

---

## Note e Risorse Correlate

- **Laboratorio:** [[IMAGE FORMATION]]
