La calibrazione della camera serve perché la proiezione di un oggetto 3D su un piano 2D porta a due problemi principali:

1. **Distorsione di proiezione (prospettica)**:
   - Oggetti distanti sembrano più piccoli.
   - Linee parallele nel mondo 3D possono convergere nell'immagine.
   - Il rapporto $\frac{\text{px}}{\text{mm}}$ dipende dalla distanza $Z$ dell'oggetto.
2. **Distorsione ottica della lente**:
   - Le lenti reali deviano la traiettoria ideale dei raggi luminosi, incurvando le linee rette della scena (distorsione radiale e tangenziale).

La calibrazione stimando i parametri della fotocamera permette di modellare ed eliminare entrambi gli effetti per effettuare misurazioni metriche accurate nel mondo reale.

![[Pasted image 20261213181156.png]]

---

# Le tre fasi della pipeline

| **1. Calibrare (offline, una sola volta)** | **2. Misurare con camera calibrata** | **3. Lavorare su un piano (Omografia)** |
| :--- | :--- | :--- |
| • Acquisire immagini di un target noto (es. scacchiera).<br>• Rilevare gli angoli (`cv2.findChessboardCorners`, `cv2.cornerSubPix`).<br>• Stimare $K$, distorsioni $(k, p)$, e le pose $R_i, t_i$ con l'algoritmo di Zhang + Levenberg-Marquardt (`cv2.calibrateCamera`).<br>• Verificare l'errore di riproiezione (`cv2.projectPoints`). | • Richiede $K$, distorsione e una dimensione reale nota.<br>• Correggere la distorsione dell'immagine o dei punti (`cv2.undistort` / `cv2.undistortPoints`).<br>• Rilevare un oggetto di dimensione nota $H$ in pixel ($w$).<br>• Calcolare la distanza reale: $$Z = f_{x} \frac{H}{w}$$ | • Correggere la distorsione (se necessario).<br>• **Rettificare e misurare**: individuare $\ge 4$ punti di posizione nota sul piano.<br>• Calcolare l'omografia $H$ e trasformare la vista (`cv2.findHomography`, `cv2.warpPerspective`) in vista dall'alto (*bird's-eye view*) misurabile in mm.<br>• **Cucire (Stitching)**: unire più immagini tramite feature matching. |

---

# Pinhole model (Modello a foro stenopeico)

Per facilitare l'analisi geometrica, si **semplifica l'ottica** passando dal modello delle **[[Image Formation - Rifrazione e lenti sottili|lenti sottili]]** al modello **Pinhole**:
- Si sostituisce l'intero sistema di lenti con un **singolo punto di proiezione** (centro ottico).
- Si assume che ogni punto 3D proietti un unico raggio visivo che passa per quel centro.
- Si ignorano aperture, profondità di campo e diffrazione: si preserva solo l'effetto di ingrandimento (*magnification*).
- È equivalente ad avere una lente infinitamente piccola. La distorsione ottica reale verrà modellata separatamente.

![[Pasted image 20261213182539.png]]

---

# Proiezione prospettica

La proiezione prospettica è il modello geometrico che mappa un punto 3D del mondo $(x, y, z)$ sul piano immagine 2D $(x', y')$.

Considerando il centro di proiezione come origine, la geometria crea due **triangoli rettangoli simili**:

![[Pasted image 20261213183859.png]]

Per similitudine tra i triangoli si ricavano le equazioni di proiezione:

$$
y' = f \cdot \frac{y}{z} \qquad x' = f \cdot \frac{x}{z}
$$

>[!note] Conseguenze fondamentali della proiezione prospettica:
> 1. **Ambiguità lungo il raggio**: qualsiasi punto lungo lo stesso raggio $(kx, ky, kz)$ con $k > 0$ viene proiettato nello stesso identico pixel $(x', y')$. Non è possibile recuperare la profondità $z$ da un singolo punto 2D senza informazioni a priori.
> 2. **Non-linearità**: la presenza della divisione per la coordinata $z$ rende la trasformazione **non lineare**. Pertanto, non può essere scritta come un semplice prodotto matriciale cartesiano standard.

---

## Coordinate omogenee

Le **coordinate omogenee** consentono di esprimere la proiezione prospettica non lineare come un **prodotto matriciale lineare**, rinviando la divisione per la coordinata di scala $z$ solo all'ultimo passaggio.

Un punto 2D $(x', y')$ viene rappresentato dal vettore 3D omogeneo $(w x', w y', w)$ con $w \neq 0$ (dove $\sim$ indica uguaglianza a meno di un fattore di scala):

$$
\begin{bmatrix} x' \\ y' \\ 1 \end{bmatrix} \sim \begin{bmatrix} w x' \\ w y' \\ w \end{bmatrix}
$$

In questo modo, moltiplicare un punto per uno scalare non cambia il pixel proiettato, poiché ogni punto in coordinate omogenee rappresenta l'intero raggio visivo passante per il centro della telecamera.

La proiezione prospettica espressa come prodotto matriciale in coordinate omogenee diventa:

$$
\begin{bmatrix} w x' \\ w y' \\ w \end{bmatrix} \sim \begin{bmatrix} f & 0 & 0 & 0 \\ 0 & f & 0 & 0 \\ 0 & 0 & 1 & 0 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \\ 1 \end{bmatrix} = \begin{bmatrix} f x \\ f y \\ z \end{bmatrix}
$$

Dividendo per l'ultima coordinata di scala ($w = z$) si recuperano le coordinate cartesiane ideali sul sensore:

$$
x' = \frac{f x}{z}, \qquad y' = \frac{f y}{z}
$$

In forma completa (includendo la matrice intrinseca $K$ e la posa estrinseca $[R \mid t]$ dalla scena al sensore in coordinate pixel):

$$
\lambda \begin{bmatrix} u \\ v \\ 1 \end{bmatrix} = \underbrace{\begin{bmatrix} f_x & 0 & c_x \\ 0 & f_y & c_y \\ 0 & 0 & 1 \end{bmatrix}}_{K} \underbrace{\begin{bmatrix} R_{11} & R_{12} & R_{13} & t_x \\ R_{21} & R_{22} & R_{23} & t_y \\ R_{31} & R_{32} & R_{33} & t_z \end{bmatrix}}_{[R \mid t]} \begin{bmatrix} x_w \\ y_w \\ z_w \\ 1 \end{bmatrix}
$$

$$
\lambda \mathbf{p}_{\text{pixel}} = K \cdot [R \mid t] \cdot \mathbf{P}_{\text{world}}
$$

---

## Sistemi di coordinate coinvolti

Durante il processo di formazione dell'immagine si attraversano 4 sistemi di riferimento:

- **Coordinate del mondo (World coordinates)** $(x_w, y_w, z_w)$: coordinate metriche 3D riferite alla scena reale, scelte a piacere (nella calibrazione sono fissate sul target/scacchiera). ^81975b
- **Coordinate della camera (Camera coordinates)** $(x_c, y_c, z_c)$: coordinate metriche 3D con origine nel centro ottico della camera: ^fe13fb
  - $Z$: asse ottico diretto lungo la direzione di puntamento.
  - $X$: asse orizzontale parallelo al piano immagine.
  - $Y$: asse verticale parallelo al piano immagine.
- **Coordinate del sensore/immagine** $(x', y')$: coordinate metriche 2D sul piano immagine reale, con origine nel punto principale (*principal point*). Non si osservano mai direttamente. ^d3a329
- **Coordinate dei pixel** $(u, v)$: coordinate discrete/continue 2D nell'immagine finale, con origine nell'angolo in alto a sinistra (top-left), asse $u$ verso destra e asse $v$ verso il basso. ^ee3957

Questi sistemi si collegano tramite due gruppi di parametri:

### 1. Parametri Estrinseci ($R, t$)
Ricollegano le [[#^81975b|Coordinate del mondo]] alle [[#^fe13fb|Coordinate della camera]]. Definiscono la posizione e l'orientamento della fotocamera nello spazio rispetto al sistema di riferimento del mondo:

$$
P_c = R \cdot P_w + t
$$

- $R$: matrice di rotazione $3 \times 3$ ortogonale.
- $t$: vettore di traslazione $3 \times 1$.

### 2. Parametri Intrinseci ($K$)
Ricollegano le [[#^fe13fb|Coordinate della camera]] alle [[#^ee3957|Coordinate dei pixel]] passando per il sensore. La matrice di calibrazione intrinseca $K$ è espressa come:

$$
K = \begin{bmatrix} 
f_x & 0 & c_x \\ 
0 & f_y & c_y \\ 
0 & 0 & 1 
\end{bmatrix}
$$

dove:
- $f_x = \frac{f}{p_x}$ e $f_y = \frac{f}{p_y}$: lunghezze focali espresse in **pixel** (dove $p_x, p_y$ sono le dimensioni fisiche dei pixel in mm/px).
- $(c_x, c_y)$: coordinate in pixel del **punto principale** (*principal point*), ossia il punto in cui l'asse ottico interseca il piano del sensore (solitamente vicino al centro dell'immagine).

---

## Modello Pinhole Completo

Unendo i parametri estrinseci ed intrinseci in coordinate omogenee, l'intera catena di proiezione da un punto 3D del mondo $P_w = [x_w, y_w, z_w, 1]^T$ a un pixel $p = [u, v, 1]^T$ si riassume in una singola matrice di proiezione $3 \times 4$:

$$
\lambda \begin{bmatrix} u \\ v \\ 1 \end{bmatrix} = K \begin{bmatrix} R & \mid & t \end{bmatrix} \begin{bmatrix} x_w \\ y_w \\ z_w \\ 1 \end{bmatrix}
$$

Dopo la moltiplicazione matriciale, si divide per il terzo elemento $\lambda$ per ottenere le coordinate pixel cartesiane $(u, v)$.

---

# Distorsione ottica della lente

Nelle lenti reali, i raggi luminosi subiscono una deviazione sistematica rispetto alla proiezione ideale del modello pinhole. La distorsione viene modellata separatamente sul sensore prima della conversione in pixel:

1. **Distorsione Radiale**: causata dalla forma della lente.
   - **Barrel distortion ($k_1 < 0$)**: distorsione a barile (tipica di grandangoli).
   - **Pincushion distortion ($k_1 > 0$)**: distorsione a cuscino (tipica di teleobiettivi).
   - I coefficienti $k_1, k_2, k_3$ modellano l'intensità della distorsione all'aumentare del raggio dal centro ottico.
2. **Distorsione Tangenziale**: causata dall'imperfetto allineamento/inclinazione tra le lenti e il sensore (modellata dai coefficienti $p_1, p_2$).

---

# Cosa stima la calibrazione (Metodo di Zhang)

Per calibrare la fotocamera si osserva un **target di calibrazione planare** (scacchiera) di geometria nota ($d$ = dimensione metrica del quadrato) catturato in diverse viste $i$.

Per ogni punto del target rilevato conosciamo:
- Le coordinate 3D sul piano del target: $[i \cdot d, \; j \cdot d, \; 0]^T$ (fissando $z = 0$).
- Le coordinate 2D sub-pixel rilevate nell'immagine $(u, v)$ tramite `cv2.cornerSubPix`.

### Stima complessiva
La calibrazione (`cv2.calibrateCamera`) stima:
- La matrice dei parametri **intrinseci** $K$ (valida per tutte le immagini).
- I **coefficienti di distorsione** $[k_1, k_2, k_3, p_1, p_2]$.
- Per ogni vista $i$, i parametri **estrinseci** $(R_i, t_i)$ che descrivono la posa della scacchiera rispetto alla fotocamera.

### Algoritmo di Zhang in sintesi
1. **Semplificazione del piano**: impostando $z = 0$, la terza colonna di $R$ viene moltiplicata per 0. La trasformazione piano $\rightarrow$ immagine diventa un'**omografia** $H = \lambda K [r_1 \; r_2 \; t]$.
2. **Vincoli su $K$**: sfruttando l'ortogonalità e la norma uguale delle colonne di rotazione ($r_1^T r_2 = 0$ e $\|r_1\| = \|r_2\|$), ogni vista fornisce 2 equazioni lineari per la matrice $B = K^{-T} K^{-1}$. Servono almeno **3 viste** della scacchiera.
3. **Soluzione in forma chiusa**: si calcola $B$ ai minimi quadrati, si estrae $K$ con la decomposizione di Cholesky, e si ricavano $R_i, t_i$ per ciascuna vista.
4. **Joint Refinement (Levenberg-Marquardt)**: partendo dalla stima in forma chiusa, si ottimizzano raffinando **tutti i parametri congiuntamente** ($K$, distorsioni, $R_i, t_i$) minimizzando il **reprojection error** totale su tutti i punti e tutte le viste (`cv2.calibrateCamera`).

---

# Undistortion e Inverse Mapping

Una volta stimata la distorsione, per generare un'immagine corretta (non distorta) si applica l'**Inverse Mapping**:
- Se usassimo il *Forward Mapping* (da distorta a corretta), molti pixel di output rimarrebbero vuoti generando buchi e rendendo difficile l'interpolazione.
- Con l'**Inverse Mapping**, per ogni pixel dell'immagine ideale corretta di output, si applica il modello di distorsione per calcolare esattamente dove cadeva nell'immagine originale distorta, e si interpola la brillantezza (`cv2.undistort` o `cv2.remap`).

---

# Omografia e Bird's-Eye View

Quando i punti della scena giacciono tutti su un piano (o la camera compie solo una rotazione attorno al proprio centro ottico), la relazione tra i punti del piano e i pixel dell'immagine è descritta da una matrice $3 \times 3$ chiamata **Omografia** ($H$, 8 gradi di libertà):

$$
p_{\text{img}} \sim H \cdot p_{\text{piano}}
$$

Con $\ge 4$ corrispondenze tra punti dell'immagine e coordinate reali del piano, si stima $H$ con `cv2.findHomography` e si rettifica la scena con `cv2.warpPerspective` per ottenere una **vista dall'alto (bird's-eye view)** in cui effettuare misurazioni metriche dirette in mm.





