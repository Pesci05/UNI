---
title: IMAGE FORMATION - Indice di Studio
tags:
  - image-processing
  - indice
  - studio
aliases:
  - Indice Image Formation
---

# IMAGE FORMATION — Indice di Studio

> [!info] Come usare questo indice
> Questa nota organizza gli argomenti principali di [[IMAGE FORMATION]].
> Per ogni modulo trovi:
> - **Checkbox** (`- [ ]`) per tracciare l'avanzamento dello studio
> - **Dispensa**: collegamento alla dispensa teorica di laboratorio
> - **Appunti**: collegamento alla nota dedicata
> - **Argomenti chiave**: i concetti principali trattati

---

## 1. Ottica geometrica

- [ ] **Rifrazione e lenti sottili**
  - Dispensa: [[IMAGE FORMATION#Rifrazione e lenti sottili]]
  - Appunti: [[Image Formation - Rifrazione e lenti sottili]]
  - Argomenti chiave: legge di Snell, superfici sferiche, lens maker equation, lunghezza focale, equazione delle lenti sottili, ingrandimento, zoom, messa a fuoco e maximum field angle.

- [ ] **Apertura e profondità di campo**
  - Dispensa: [[IMAGE FORMATION#Aperture]]
  - Appunti: [[Image Formation - Apertura e profondità di campo]]
  - Argomenti chiave: f-number e luminosità, depth of focus, depth of field, circle of confusion, diffrazione e Airy disk.

---

## 2. Acquisizione dell'immagine

- [ ] **Da immagine continua a digitale**
  - Dispensa: [[IMAGE FORMATION#Da immagine continua a digitale]]
  - Appunti: [[Image Formation - Immagine digitale e sensori]]
  - Argomenti chiave: sensore e campionamento, FOV, densità di pixel e Nyquist, esposizione e frame rate, global/rolling shutter, quantizzazione, rumore, SNR, gain e selezione spettrale.

- [ ] **Acquisizione pratica (OpenCV + UVC)**
  - Dispensa: [[IMAGE FORMATION#Come acquisire un'immagine (OpenCV + UVC)]]
  - Appunti: [[Image Formation - Acquisizione con OpenCV e UVC]]
  - Argomenti chiave: standard UVC, frame NumPy, controlli camera, VideoCapture/Writer, stima parametri camera (FOV/focale).

---

## 3. Elaborazione e Riconoscimento

- [ ] **Edges to contours**
  - Dispensa: [[IMAGE FORMATION#Edges to countours]]
  - Appunti: [[Image Formation - Bordi e contorni]]
  - Argomenti chiave: pipeline Canny (Gaussian smoothing, gradiente, NMS, doppia soglia, isteresi), morfologia (structuring element, erosione/dilazione).

- [ ] **Ricerca di oggetti (Parte I e II)**
  - Dispensa: [[IMAGE FORMATION#Looking for Objects]]
  - Appunti: [[Image Formation - Ricerca di oggetti]]
  - Argomenti chiave: labeling e connettività ($N_4, N_8$), statistiche di regione (bounding box, centroide), priors di forma, template matching (SSD, NCC), calibrazione colore Lab e minimi quadrati, robust fitting (Hough transform, RANSAC).

- [ ] **Calibrazione, Distorsione e Omografie**
  - Dispensa: [[IMAGE FORMATION#Camera calibration, undistortion and planar homographies]]
  - Appunti: [[Image Formation - Camera calibration]]
  - Argomenti chiave: modello Pinhole, proiezione prospettica, coordinate omogenee, sistemi di riferimento, parametri estrinseci/intrinseci ($K$), distorsione (radiale/tangenziale), metodo di Zhang, errore di riproiezione, joint refinement, undistortion, omografia planare ($H$), rettificazione (*bird's-eye view*).

---

## 📅 Piano di Studio (10 Giorni)

- [ ] **Giorno 1-2**: Ottica e Aperture ([[Image Formation - Rifrazione e lenti sottili]], [[Image Formation - Apertura e profondità di campo]])
- [ ] **Giorno 3-4**: Sensori e Acquisizione ([[Image Formation - Immagine digitale e sensori]], [[Image Formation - Acquisizione con OpenCV e UVC]])
- [ ] **Giorno 5-6**: Edges, Contorni e Morfologia ([[Image Formation - Bordi e contorni]])
- [ ] **Giorno 7-8**: Oggetti e Robust Fitting ([[Image Formation - Ricerca di oggetti]])
- [ ] **Giorno 9-10**: Calibrazione e Omografie ([[Image Formation - Camera calibration]])

---

## Dispensa completa

- [[IMAGE FORMATION]]
