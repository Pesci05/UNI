# Looking for Objects

> [!info] Riferimento
> Contenuto revisionato sulla base di [[IMAGE FORMATION#Looking for Objects]].

> [!note] Scelta del metodo in base alle ipotesi
> Labeling e connettività sono adatti a separare regioni binarie; template matching cerca una somiglianza locale con un modello; Hough accumula evidenza per una famiglia parametrica di forme; RANSAC stima un modello da dati con outlier. Non sono metodi intercambiabili: la scelta dipende dalla rappresentazione disponibile, dalle trasformazioni attese e dal tipo di rumore.

> [!note] Validare i candidati
> Una correlazione elevata o un modello geometrico stimato non dimostrano da soli che l'oggetto sia stato riconosciuto correttamente. Verifica candidati con vincoli del problema (dimensione, forma, colore, posizione o coerenza tra più indizi); priors troppo rigidi possono scartare oggetti validi.

## Labeling
Il **labeling** è un'operazione in cui si assegna ad ogni pixel un'**etichetta** (label) che identifica l'oggetto a cui il pixel appartiene. È noto anche come:
- **Connected components** (*componenti connessi*) $\rightarrow$ utilizzato su **immagini binarie**.
- **Segmentation** (*segmentazione*) $\rightarrow$ termine utilizzato più in generale per immagini **RGB / grayscale**.

Input: immagine binaria $\rightarrow$ Output: immagine con un'etichetta per ogni pixel. È un'alternativa a `cv2.findContours`.

Molto spesso *contours* e *labels* rappresentano lo stesso problema e danno risultati equivalenti, **ma non sempre**. Le differenze principali che distinguono i contorni dal labeling sono:
- **Codifica la topologia** (*foreground has holes*): con i contorni si ottiene una descrizione topologica dell'oggetto, distinguendo il **bordo esterno** dagli eventuali **buchi interni**; con il labeling si ottiene invece solo una maschera di pixel appartenenti allo stesso oggetto.
- **Codifica la gerarchia** (*foreground inside foreground*): i contorni possono essere organizzati in una struttura ad albero (genitore-figlio), consentendo di sapere se un oggetto si trova **all'interno di un altro oggetto** e mantenendo traccia dell'annidamento.
- **Possono essere approssimati per semplificare la forma**: un contorno è rappresentato come una sequenza ordinata di punti; applicando **algoritmi di approssimazione poligonale** si può ridurre il rumore lungo i bordi e semplificare la geometria dell'oggetto riducendo il numero di vertici.

> [!note] In OpenCV queste funzionalità dei contorni sono controllate tramite gli argomenti `mode` e `method` di `cv2.findContours`. Il labeling invece dice solo quali pixel appartengono a quale oggetto (è possibile passare dalle label ai contorni, ma servono algoritmi aggiuntivi).

## Connectivity
Per un pixel di **foreground** alle coordinate $(x, y)$, definiamo due tipi di **vicinato** (*neighborhood* / intorno):

$$
N_{4} = \{(x-1,y),(x+1,y),(x,y-1),(x,y+1)\} \\
N_{8} = N_{4} \cup \{(x-1,y-1),(x-1,y+1),(x+1,y-1),(x+1,y+1)\}
$$

![[Pasted image 20261209172843.png|268]]

Nei due tipi di vicinato il risultato cambia:
- Con **$N_4$** (4-connectivity), il contatto diagonale **non** connette due regioni $\rightarrow$ si ottengono **2 oggetti distinti**.
- Con **$N_8$** (8-connectivity), il contatto diagonale **connette** le regioni $\rightarrow$ si riconosce **un solo oggetto**.

Nessuna delle due convenzioni è universalmente corretta: dipende da cosa significa "adiacenza" nel problema specifico. La connettività riguarda sia i contorni che il labeling.

### Algoritmo (two-pass)
1. **Scansione**: scansiona l'immagine binaria e ispeziona i vicini **già visitati**:
   - Assegna una nuova label provvisoria se nessun vicino connesso ha già una label.
   - Riusa la label del vicino se è presente una sola label.
   - Registra un'**equivalenza** quando si incontrano label provvisorie diverse.
2. **Risoluzione**: rimpiazza le label provvisorie equivalenti con un'unica label finale per ogni componente.

*(Esistono algoritmi molto più efficienti che sfruttano la struttura a griglia del problema).*

```python
count, labels, stats, centroids = cv2.connectedComponentsWithStats(
    mask, connectivity=4
)
```

- `labels[y, x]`: identificatore intero della componente per ogni pixel (`0` = background; `1, ..., count - 1` = oggetti di foreground).
- `stats[i]`: `LEFT`, `TOP`, `WIDTH`, `HEIGHT`, `AREA` per la label $i$ (bounding box allineato agli assi, in pixel).
- `centroids[i]`: coordinate $(x_i, y_i)$ del centroide nell'immagine (possono essere *float*).

### Requisiti per una label valida (filtraggio distrattori)
Dopo aver effettuato il *labeling* si possono usare `stats` e `centroids` per filtrare ed eliminare i distrattori. Ad esempio, per i tasselli di una *color checkerboard*, ci aspettiamo che ogni candidato abbia:
- **Area plausibile** (né rumore troppo piccolo, né regioni troppo grandi).
- **Centroide** all'interno della regione attesa.
- **Rapporto d'aspetto** (*aspect ratio*) compatibile con la forma cercata (es. quadrato).
- **Alto grado di riempimento** (*fill ratio*): l'area dell'oggetto deve occupare gran parte del suo bounding box, evitando forme sottili o frammentate.

> [!tip] Quando la distanza tra telecamera e oggetto può variare, usare **misure relative** (es. rispetto alla dimensione del tabellone) anziché soglie fisse in pixel.

## Priors: la risorsa più preziosa nell'Image Processing
> Usare **conoscenze a priori** (*priors*) sul problema è ciò che fa la differenza tra un sistema che funziona nel mondo reale e una semplice demo.

Se conosciamo caratteristiche dell'oggetto cercato, dobbiamo sfruttarle per ragionare sui dati:
- **Forma** (cerchio, ellisse, quadrato, ecc.)
- **Colore**
- **Dimensione**
- **Posizione**
- **Numero** di oggetti attesi

### Simple shape priors in OpenCV

| Shape prior | Metodo OpenCV | Cosa restituisce | Tipo |
| :--- | :--- | :--- | :--- |
| **Rectangle** | `cv2.minAreaRect` | Bounding box orientato di area minima | Enclosing shape |
| **Circle** | `cv2.minEnclosingCircle` | Centro + raggio del cerchio minimo che racchiude | Enclosing shape |
| **Triangle** | `cv2.minEnclosingTriangle` | Triangolo di area minima che racchiude | Enclosing shape |
| **Line** | `cv2.fitLine` | Direzione dominante della retta + un punto sulla retta | Fitted model |
| **Ellipse** | `cv2.fitEllipse` | Centro, assi e orientamento approssimati | Fitted model |
| **Convex polygon** | `cv2.convexHull` | Invilluppo convesso più piccolo della regione | Unknown enclosing shape |
| **Simplified polygon** | `cv2.approxPolyDP` | Approssimazione poligonale del contorno | Unknown enclosing shape |

> [!warning] Questa lista è raramente sufficiente da sola: forme complesse e rumore rompono ciascuno di questi metodi.

## Template Matching
Quando è impossibile descrivere l'oggetto con semplici *shape priors*, si usa una **rappresentazione diretta** dell'oggetto stesso, chiamata **template** ($T$, di dimensioni $w \times h$). In OpenCV si usa `cv2.matchTemplate` (applicabile sia a immagini **binarie** che **grayscale**).

A differenza dei metodi precedenti, non si passa una singola regione ma l'**intera immagine / maschera**, e l'algoritmo restituisce una **score map** ($R$):

$$
R(x, y) = s(T, I(x, y))
$$

1. **Output ($R$)**: non è una rilevazione binaria (sì/no), ma una mappa di punteggi (simile a una mappa di calore).
2. **Decisione**: per individuare l'oggetto serve comunque una **regola di decisione** (es. massimo globale o soglia). In presenza di strutture ripetute si avranno più picchi simili.
3. **Funzioni di punteggio principali**:
   - **Sum of Squared Differences (SSD)**: misura la *distanza* pixel per pixel; punteggi più **bassi** indicano una corrispondenza migliore.
   - **Mean-subtracted Normalized Cross-Correlation (NCC)**: misura la *somiglianza* normalizzata rispetto alla luminosità media; punteggi più **alti** indicano una corrispondenza migliore.

### Limiti del Template Matching
Un **template raster fisso** assume che oggetto e template abbiano condizioni quasi identiche. Nel mondo reale fallisce a causa di:
- **Scala e rotazione nel piano**: se l'oggetto si avvicina/allontana o ruota, i pixel non coincidono più.
- **Punto di vista e deformazioni locali**: cambi di prospettiva o deformazioni alterano la geometria rispetto al template rigido.
- **Visibilità e contesto di sfondo**: occlusioni parziali o cambi di sfondo alterano la correlazione (il template include anche lo sfondo intorno ai bordi).
- **Illuminazione spaziale, risposta della telecamera e clipping**: variazioni di luce o saturazione (pixel bianchi/neri) modificano i valori di intensità.

> [!note] Cercare su molti template ruotati e scalati aumenta drasticamente **costo computazionale, memoria, discretizzazione e falsi positivi**. Per scene complesse si passa a rappresentazioni su bordi/feature o a metodi di **fitting parametrico robusto** (*prossima lezione*).

## Color Calibration (Lab Primer)
Ogni telecamera acquisisce i colori in modo diverso a causa di: **luce ambientale**, **sensibilità spettrale del sensore**, **filtri** e **ISP custom** della telecamera.

Usando una *color checkerboard* di riferimento (di cui conosciamo i colori veri), possiamo imparare una **trasformazione lineare** (matrice $3 \times 3$ $M$) che corregge i canali RGB:

$$
X \cdot M = Y
$$

dove:
- $X \in \mathbb{R}^{N \times 3}$ contiene i colori RGB **misurati** delle $N$ patch (una per riga, convertiti in *float* in $[0, 1]$).
- $Y \in \mathbb{R}^{N \times 3}$ contiene i colori **ground truth** di riferimento nello stesso ordine.
- In questo modello semplice non c'è termine di offset (il nero mappa sul nero) e servono colori diversi per vincolare tutte e tre le direzioni dello spazio RGB.

### Risoluzione ai minimi quadrati (Least Squares)
Scegliamo $M$ per minimizzare la somma dei residui quadratici RGB. Invece di invertire esplicitamente $(X^T X)^{-1} X^T Y$ (operazione numericamente instabile), si usa il solver robusto di NumPy:

```python
matrix, _, rank, _ = np.linalg.lstsq(measured_rgb, reference_rgb, rcond=None)
```

> [!warning] Questa correzione è **empirica** e vale solo a parità di impostazioni della telecamera e illuminazione.
## Con immagini rumorose
Quando si cercano degli oggetti in un’immagine si deve affrontare anche il **rumore**, perè non esiste un solo tipo di rumore ma anche:
- Rumore che i **[[IMAGE FORMATION#Simple shape priors in OpenCV|Simple shape priors in OpenCV]]** possono **gestire**
- Rumore che i modelli possono gestire
	- **Outliers**
	- **Structured clutter**
- Rumore che **nessun modello** può gestire

### Hough transform
La trasformata di hough è un metodo per torvare forme come:
- linee
- cerchi
- etc …
In immagini che presentano rumore.

Se si prende in esame una retta si deve avere come punti $(x_{i},y_{i})$, e di voler trovare una retta con forma:
$$
y = mx +c
$$
Considerando un solo punto dell’immagine avente per coordinate $(x_{k},y_{k})$, se questo punto appartiene ad una retta, la sua retta deve valere:
$$
y_{k} = mx_{k} + y_{k}
$$
O
$$
c = -x_{k}m + y_{k}
$$

Questa equazione descrive una retta nello **spazio dei aparametri**(m,c). Ad ogni equazione corrisponde una retta nello spazio di Hough.
![[Pasted image 20261211182205.png]]
Se i punti appartenenti ad una retta dell’immagine producono una retta nello spazio di Hough, questi n punti producono n rette, che se questi punti sono posti sulla stessa retta si **intersecano** nello stesso punto.

In pratica viene effettuato in:
1. Suddividere lo spazio di Hough in celle discrete
2. Si inizializza a 0 un **accumulatore**, una matrice di voti
3. Per ogni punto dell’immagine, si aggiunge un voto alle celle compatibili con quel punto
4. Si cercano i picchi nell’accumulatore
Questo procedimento permette di **trovare più rette** contemporaneamente, e **tollera occlusioni e frammentazioni**, i segmenti di una retta non devono essere perfettamente congiunti, possono essere coperti o addirittura separati l’uno dall’altro.

Questa idea non si ferma soltanto alle rette, ma può essere esteso anche per le circonferenze.
$$
(x-x_{c})^2 + (y-y_{c})^2 = r^2
$$
Se assumiamo di sapere il raggio, si devono trovare soltanto 2 parametri $(x_{c},y_{c})$ cioè il centro.
**Applicando** anche nel caso delle circonferenze o **spazio generatore di Hough**, essendo che sappiamo il raggio, possiamo generare n circonferenze per ogni punto che si trova nell’immagine, se questi punti sono posti su una circonferenza, queste si **intersecheranno** in un unico punto, che sarà il centro della circonferenze che stiamo cercando.

Però se non sappiamo il raggio, i parametri da cercare diventano 3 $(x_{c},y_{c},r)$, questo significa che lo **spazio di Hough passa da un piano ad uno spazio 3D**.
Il problema in questo caso è la **dimensionalità**, questo rende il lavoro molto più difficile essendo che l’**accumulatore** richiede **più memoria e calcolo**, inoltre, nello spazio più grande i **voti** possono diventare **radi e difficili da aggregare**.

![[Pasted image 20261211184937.png]]

## RANSAC
Neormalmente i filtri di ricerca come quelli che abbiamo visto che utilizzano un finestra di grandezza R, **non si può distingure** i punti che fanno parte della forma che stiamo cercando(**inliers**), **da** quelli spazzatura (**outliers**).

Però un metodo per sapere quali punti sono inliers e quali outliers, è quelo **RANSAC**, il quale **ipotizzando** un modello.

Ransac non risponde a:
- *Quali punti tra questi 10.000 sono inlier?*
ma risponde a:
- _Qual è il modello migliore tra una serie di ipotesi generate a caso?_

### Funzionamento
Prendendo in esame un sottoinsieme di punti finito, e applicare a questo insieme l’instanza del modello da cercare. all’interno dell’immagine.
>[!info]
>Es:
>Per cercare una retta su un’immagine con milioni di punti, ne **bastano solo 2**(una retta è formata da soli 2 punti), punti + istanza di modello viene definita **ipotesi**.
>Se i 2 punti che abbiamo preso per tracciare la retta, fanno esattamente parte della retta ipotesi questa è la retta che cercavamo.

![[Pasted image 20261213173830.png]]

Perché RANSAC è così amato nell'industria moderna? Perché potete fittare **qualsiasi cosa**:  
Non siete legati a rette o cerchi. Vi basta definire tre funzioni:
1. Come costruire un'ipotesi da 𝑠 punti;
2. Come calcolare la distanza geometrica punto-ipotesi;
3. Come fare il fit finale (OLS) sull'insieme di consenso.

Nelle slide il professore cita modelli geometrici reali come:
- 6 rette parallele;
- Parabole parallele;
- Rettangoli (2 rette parallele e 2 perpendicolari);
- Il modello di una chiave inglese (_wrench model_, con 𝑠 =7: 2 punti per una retta, 1 per la retta parallela, 2 punti per ciascun cerchio).

E conclude con una riflessione attualissima: oggi RANSAC si usa spessissimo **a valle di modelli di Deep Learning**. La rete neurale fornisce le predizioni grezze (punti chiave, bordi, feature) che sono inevitabilmente piene di rumore e falsi positivi; RANSAC prende quei dati "sporchi", cerca il consenso geometrico ed estrae il modello pulito e perfetto.
### Limiti di RANSAC
1. **Non gestisce istanze multiple in un colpo solo**:  
    A differenza della Trasformata di Hough (che nell'accumulatore mostrava più picchi contemporaneamente), RANSAC trova **un solo modello alla volta** (quello con massimo consenso). Se avete 3 rette, dovete lanciare RANSAC per la prima, rimuovere i suoi inlier, e poi rieseguire RANSAC sui punti rimanenti (_Sequential RANSAC_).  
    _Il problema?_ All'inizio, i punti delle altre due rette vengono visti come outlier della prima, abbassando drasticamente 𝑤 e aumentando le iterazioni necessarie.
2. **La soglia di inlier è critica**:  
    Se la soglia di distanza è troppo stretta, scartate inlier rumorosi; se è troppo larga, accettate outlier nel consenso.
3. **Costo esponenziale con la dimensione del modello (𝑠)**:  
    Se il modello richiede molti punti minimi (es. 𝑠 =7 o più), il termine 𝑤𝑠 crolla e il numero di iterazioni necessarie 𝑁 esplode.

### In OpenCV

```C++
def fit_line_robust(points):
    best_mask = None
    best_inliers = 0
    for _ in range(RANSAC_TRIALS):
        sample = rng.choice(len(points), 2, replace=False)  # Sottoinsieme minimo (2 punti)
        a, b, c = line_through(points[sample])              # Ipotesi
        distances = abs(a*x + b*y + c) / sqrt(a*a + b*b)    # Distanza geometrica
        inlier_mask = (distances <= threshold)              # Voto / Consenso
        if inlier_mask.sum() > best_inliers:
            best_inliers = inlier_mask.sum()
            best_mask = inlier_mask
            
    # Raffinamento finale OLS solo sui sopravvissuti
    line = cv2.fitLine(points[best_mask], ...)
    return line, best_mask
```

### Algoritmo
       ┌────────────────────────────────────────────────────────┐
       │ 1. Campiona casualmente un sottoinsieme minimo di punti │
       │    (es. 2 punti per una retta)                        │
       └───────────────────────────┬────────────────────────────┘
                                   │
                                   ▼
       ┌────────────────────────────────────────────────────────┐
       │ 2. Calcola il modello analitico (la tua IPOTESI)       │
       └───────────────────────────┬────────────────────────────┘
                                   │
                                   ▼
       ┌────────────────────────────────────────────────────────┐
       │ 3. Misura la distanza di TUTTI gli altri punti         │
       │    rispetto a questa ipotesi                           │
       └───────────────────────────┬────────────────────────────┘
                                   │
                                   ▼
       ┌────────────────────────────────────────────────────────┐
       │ 4. Conta il CONSENSO:                                  │
       │    punti con distanza ≤ soglia sono INLIER.            │
       │    punti con distanza > soglia sono OUTLIER.           │
       └───────────────────────────┬────────────────────────────┘
                                   │
                                   ▼
       ┌────────────────────────────────────────────────────────┐
       │ 5. Se il consenso attuale è il più alto mai visto,     │
       │    salvalo come "best model". Ripeti per N volte.      │
       └───────────────────────────┬────────────────────────────┘
                                   │
                                   ▼
       ┌────────────────────────────────────────────────────────┐
       │ 6. Raffinamento finale:                                │
       │    Prendi TUTTI gli inlier del modello migliore e fai  │
       │    un OLS finale (es. cv2.fitLine).                    │
       └────────────────────────────────────────────────────────┘


---
## 🔗 Link utili
- [OpenCV Docs](https://docs.opencv.org/)
- [v4l2-ctl man page](https://manpages.ubuntu.com/manpages/jammy/man1/v4l2-ctl.1.html)
- [USB Video Class Spec](https://www.usb.org/video)
- [Image Processing @ DeepVisionConsulting](https://image-processing.deepvisionconsulting.com/)
