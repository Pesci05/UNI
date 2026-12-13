# Come acquisire un'immagine (OpenCV + UVC)

> [!info] Riferimento
> Contenuto revisionato sulla base di [[IMAGE FORMATION#Come acquisire un'immagine (OpenCV + UVC)]].

> [!note] Controllo dell'acquisizione
> Prima di interpretare i frame, verifica risoluzione, formato, frame rate ed esposizione effettivamente negoziati dal dispositivo: la richiesta inviata a OpenCV o al driver non garantisce che la camera l'abbia accettata. Controlla inoltre il tipo e l'ordine dei canali dell'array, così da evitare conversioni di colore errate.

> [!note] Video e parametri geometrici
> Per un video, dimensioni dei frame e frame rate del `VideoWriter` devono corrispondere ai frame passati alla scrittura. Nella stima di focale/FOV, misura distanze tra piani di riferimento coerenti e allinea camera e target; disallineamento, autofocus e dimensioni effettive del sensore possono spiegare scarti rispetto alle specifiche dichiarate.

Per acquisire un'immagine il componente più importante è la **telecamera**; per elaborarla servono algoritmi: useremo **OpenCV**.

## Scelta della telecamera
Applicazioni diverse $\rightarrow$ setup diversi. Criteri principali:
- **Costo**
- **Robustezza** (*ruggedness*)
- **Qualità d'immagine**
- **Zoom & Focus** (fissi, manuali, autofocus)
- **Parametri impostabili** via software
- **Forma e dimensioni** (meccanica)

> Tutte condividono gli stessi principi di **image formation** e **image processing**.

## OpenCV: frame come array NumPy
OpenCV collega 3 moduli: **I/O** (file, camere), **Immagini/Frame** (array), **Algoritmi** (trasformano array). Disponibile in C++ e Python (prototipazione Python, deploy C++).

```python
ok, frame = cap.read()
print(frame.shape)   # (H, W, C)
print(frame.dtype)   # solito uint8
blue, green, red = frame[r, c]
```

> **Cose vitali dal giorno 1:**
> - **Origin**: top-left (x → destra, y → giù)
> - **Indexing**: `frame[r, c]` 0-based
> - **Channel order**: **BGR** (non RGB)
> - **Typical range**: 0–255 (uint8)

### Lavorare in float (operazioni custom)
```python
frame_float = frame.astype(np.float32) / 255
