# Trasformata di Fourier

> **Slide:** [[11_Trasformata di Fourier - Parte I.pdf]] | [[12_Trasformata di Fourier - Parte II.pdf]]
> **Indice:** [[IMAGE PROCESSING]]

---

## 1. Introduzione: Dominio Spaziale vs Dominio delle Frequenze

Fino ad ora le immagini digitali sono state trattate nel **dominio spaziale** come funzioni bidimensionali $f(x,y)$, rappresentate da matrici in cui le coordinate discrete $(x,y)$ indicano la posizione del pixel e il valore della matrice esprime l'intensità luminosa (o il livello di grigio).

Tuttavia, le immagini possono essere rappresentate in modo equivalente nel **dominio delle frequenze**. In questo dominio, l'immagine non è più vista come una griglia di pixel isolati, bensì come una sovrapposizione di onde sinusoidali a diverse frequenze spaziali, orientamenti e ampiezze. Questo cambio di paradigma risulta vantaggioso perché:
- Operazioni matematiche complesse nel dominio spaziale (come la convoluzione) si riducono a semplici moltiplicazioni algebriche.
- Risulta agevole isolare ed eliminare disturbi periodici e rumori a frequenze note.
- Consente compressioni efficienti dei dati eliminando le componenti ad alta frequenza poco percepibili dall'occhio umano.

---

## 2. Idea Base: Scomposizione in Basi di Funzioni

L'algebra lineare insegna che un qualsiasi vettore $\mathbf{x} = [x_1, x_2]$, espresso rispetto a una base canonica $\{\mathbf{u}_1, \mathbf{u}_2\}$, può essere espresso univocamente rispetto a una nuova base di vettori ortogonali $\{\mathbf{v}_1, \mathbf{v}_2\}$ mediante combinazione lineare:
$$
\mathbf{x}' = x'_1 \mathbf{v}_1 + x'_2 \mathbf{v}_2
$$
dove $x'_1, x'_2$ rappresentano i nuovi *coefficienti* di proiezione.

La **Trasformata di Fourier** applica esattamente lo stesso principio alle funzioni: esprime una generica funzione continua o discreta $f()$ come combinazione lineare di una **base ortogonale di funzioni sinusoidali** (seni e coseni complessi):
$$
f'(x) = c_1 \sin(x) + c_2 \sin(2x) + c_3 \sin(4x) + \dots
$$
I coefficienti $\{c_1, c_2, c_3, \dots\}$ quantificano il contributo di ciascuna frequenza nel segnale originale e costituiscono la rappresentazione della funzione nel **dominio delle frequenze**.

> **Esempio classico (Onda Quadra):**
> Un'onda quadra periodica può essere approssimata sommando armoniche sinusoidali dispari ad ampiezza decrescente:
> $$f(x) = \sin(x) + \frac{1}{3}\sin(3x) + \frac{1}{5}\sin(5x) + \frac{1}{7}\sin(7x) + \dots$$
> All'aumentare del numero di armoniche considerate, la serie converge all'onda quadra originale.

La trasformazione è **completamente invertibile**: dai coefficienti di frequenza è possibile ricostruire esattamente la funzione originale di partenza.

[[11_Trasformata di Fourier - Parte I.pdf#page=11|11_Trasformata di Fourier - Parte I, pagina 11]]

---

## 3. Richiami Matematici e Proprietà delle Sinusoidi

Una sinusoide è descritta univocamente da tre grandezze indipendenti:
1. **Frequenza** $f = \frac{1}{T}$ (oppure pulsazione $\omega = 2\pi f$): numero di oscillazioni nell'unità di tempo/spazio. Nel dominio spaziale, il periodo $T$ corrisponde alla **lunghezza d'onda** $\lambda$.
2. **Ampiezza** $A$: massima oscillazione del segnale rispetto al valore medio.
3. **Fase** $\phi$ (*phase shift*): costante additiva nell'argomento della sinusoide che esprime la traslazione orizzontale dell'onda nello spazio: $\sin(2\pi f x + \phi)$.

### Numeri complessi e Formula di Eulero
In ingegneria dei segnali l'unità immaginaria è indicata con $j$ ($j^2 = -1$).
La **Formula di Eulero** lega esponenziali complessi e funzioni trigonometriche:
$$
e^{j\theta} = \cos\theta + j\sin\theta, \qquad e^{-j\theta} = \cos\theta - j\sin\theta
$$
Un numero complesso espresso in coordinate polari è:
$$
z = x + j y = r e^{j\theta} = r(\cos\theta + j\sin\theta)
$$
dove:
- **Modulo:** $|z| = r = \sqrt{x^2 + y^2}$
- **Fase (o argomento):** $\theta = \arctan\left(\frac{y}{x}\right)$

[[11_Trasformata di Fourier - Parte I.pdf#page=21|11_Trasformata di Fourier - Parte I, pagina 21]]

---

## 4. Dalla Serie alla Trasformata di Fourier Continua

### Serie di Fourier (Funzioni Periodiche)
Ogni funzione periodica $f(x)$ con periodo $T$ (che soddisfi le condizioni di Dirichlet) può essere espressa come somma infinita di sinusoidi armoniche:
$$
f(x) = \frac{a_0}{2} + \sum_{n=1}^{\infty} \left[ a_n \cos\left(\frac{2\pi n x}{T}\right) + b_n \sin\left(\frac{2\pi n x}{T}\right) \right]
$$
con i **coefficienti di Fourier** determinati analiticamente da:
$$
a_n = \frac{2}{T}\int_{-T/2}^{T/2} f(x)\cos\left(\frac{2\pi n x}{T}\right)dx, \qquad b_n = \frac{2}{T}\int_{-T/2}^{T/2} f(x)\sin\left(\frac{2\pi n x}{T}\right)dx
$$
Se una funzione è aperiodica ma confinata in un intervallo limitato $[-T/2, T/2]$, può essere comunque espressa tramite Serie di Fourier replicando l'intervallo all'infinito (**estensione periodica**).

### Trasformata di Fourier Continua (FT 1D)
Facendo tendere il periodo all'infinito ($T \to \infty$), la distanza tra le armoniche discrete tende a zero: le frequenze discrete $n/T$ diventano una variabile continua $\mu \in \mathbb{R}$, e la sommatoria converge a un integrale.

- **Trasformata di Fourier Diretta:**
  $$
  F(\mu) = \int_{-\infty}^{+\infty} f(t) e^{-j 2\pi \mu t} dt = \int_{-\infty}^{+\infty} f(t) \left[\cos(2\pi \mu t) - j\sin(2\pi \mu t)\right] dt
  $$
- **Trasformata di Fourier Inversa (IFT):**
  $$
  f(t) = \int_{-\infty}^{+\infty} F(\mu) e^{j 2\pi \mu t} d\mu
  $$
$f(t)$ ed $F(\mu)$ costituiscono una **coppia di Fourier** ($f(t) \Longleftrightarrow F(\mu)$). $F(\mu)$ è generalmente una funzione a valori complessi. Il suo modulo $|F(\mu)|$ prende il nome di **spettro di ampiezza**.

---

## 5. Discrete Fourier Transform (DFT)

Nel trattamento digitale le funzioni sono campionate discretamente.

### 1D DFT
Dato un vettore di $M$ campioni $\{y_0, y_1, \dots, y_{M-1}\}$ con $y_k = f(t_k)$:
- **DFT 1D:**
  $$
  F(m) = \sum_{k=0}^{M-1} y_k e^{-j 2\pi \frac{mk}{M}}, \qquad m = 0, 1, \dots, M-1
  $$
  La variabile discreta $m$ rappresenta l'indice di frequenza; la frequenza fisica corrispondente è $f_m = \frac{m}{M}$.
- **IDFT 1D:**
  $$
  y_k = \frac{1}{M}\sum_{m=0}^{M-1} F(m) e^{j 2\pi \frac{mk}{M}}, \qquad k = 0, 1, \dots, M-1
  $$

#### Complessità Computazionale
- Il calcolo diretto della DFT richiede $M$ sommatorie di $M$ termini, comportando un costo computazionale pari a **$O(M^2)$**.
- In pratica si impiega sempre l'algoritmo **FFT (Fast Fourier Transform)**, un metodo ricorsivo di tipo *divide-et-impera* che riduce la complessità a **$O(M \log M)$** (vedi [[10 - Complessità Computazionale]]).

---

## 6. 2D Discrete Fourier Transform (2D DFT) per Immagini

Un'immagine in scala di grigi è una funzione discreta bidimensionale $f(x,y)$ di dimensioni $M \times N$ ($M$ colonne lungo l'asse $x$, $N$ righe lungo l'asse $y$).

### Formulazione Matematica
- **2D DFT:**
  $$
  F(u,v) = \sum_{x=0}^{M-1}\sum_{y=0}^{N-1} f(x,y) e^{-j 2\pi \left(\frac{ux}{M} + \frac{vy}{N}\right)}
  $$
  per $u = 0, \dots, M-1$ e $v = 0, \dots, N-1$. Le frequenze orizzontali e verticali corrispondenti sono rispettivamente $u/M$ e $v/N$.
- **2D IDFT (Trasformata Inversa):**
  $$
  f(x,y) = \frac{1}{MN}\sum_{u=0}^{M-1}\sum_{v=0}^{N-1} F(u,v) e^{j 2\pi \left(\frac{ux}{M} + \frac{vy}{N}\right)}
  $$
  per $x = 0, \dots, M-1$ e $y = 0, \dots, N-1$.

### Il Coefficiente DC ($F(0,0)$)
Ponendo $u = 0$ e $v = 0$ nella formula della 2D DFT:
$$
F(0,0) = \sum_{x=0}^{M-1}\sum_{y=0}^{N-1} f(x,y) = MN \cdot \bar{f}
$$
dove $\bar{f}$ è la luminosità media dell'immagine. Il termine $F(0,0)$ prende il nome di **DC Coefficient** (*Direct Current*, analogia elettrica con la corrente continua/costante) e corrisponde alla somma totale delle intensità di tutti i pixel.

---

## 7. Spettro e Fase: Significato Fisico e Geometrico

Ciascun coefficiente $F(u,v)$ è un numero complesso:
$$
F(u,v) = R(u,v) + j I(u,v) = |F(u,v)| e^{j \phi(u,v)}
$$

1. **Modulo o Spettro di Ampiezza $|F(u,v)|$:**
   $$
   |F(u,v)| = \sqrt{R^2(u,v) + I^2(u,v)}
   $$
   Quantifica l'ampiezza (intensità energetica) con cui la componente oscillante alla frequenza bidimensionale $(u/M, v/N)$ è presente nell'immagine.
2. **Fase $\phi(u,v)$:**
   $$
   \phi(u,v) = \arctan\left(\frac{I(u,v)}{R(u,v)}\right)
   $$
   Esprime lo sfasamento spaziale (*phase shift*). 

> [!important] Ruolo Fondamentale della Fase
> Lo spettro di ampiezza contiene informazioni puramente quantitative sulla frequenza delle variazioni luminose, ma **non sulla loro collocazione nello spazio**.
> È la **fase** a codificare la geometria dell'immagine (bordi, contorni, forme, relazioni spaziali).
> - Se si ricostruisce un'immagine tramite IDFT forzando lo spettro costante ($|F(u,v)| = 1$) ma mantenendo la fase reale, l'immagine risultante preserva chiaramente i contorni e la semantica della scena.
> - Se invece si usa lo spettro corretto ma si azzera la fase ($\phi(u,v) = 0$), l'immagine perde completamente la propria struttura geometrica, riducendosi a un pattern indefinito.

### Proprietà Geometriche
- **Invarianza alla traslazione:** Una traslazione nello spazio $f(x - x_0, y - y_0)$ altera unicamente la fase con un fattore lineare $e^{-j 2\pi (ux_0/M + vy_0/N)}$, lasciando lo **spettro $|F(u,v)|$ completamente invariato**.
- **Rotazione:** Se l'immagine viene ruotata di un angolo $\theta$ nel dominio spaziale, anche lo spettro di Fourier ruota nel dominio delle frequenze esattamente dello stesso angolo $\theta$.

---

## 8. Centramento e Visualizzazione dello Spettro

### Centramento della DFT (*DFT Centering*)
La DFT è per natura una funzione periodica con simmetria hermitiana (coniugata):
$$
F(u,v) = F^*(-u, -v)
$$
A causa dell'indicizzazione discreta in $[0, M-1] \times [0, N-1]$, le componenti a bassa frequenza e il coefficiente DC si posizionano naturalmente ai quattro vertici della matrice.

Per raggruppare le basse frequenze e il DC al centro della matrice (facilitando l'interpretazione visiva e la progettazione di filtri simmetrici), si sfrutta la proprietà di traslazione nel dominio delle frequenze:
$$
\mathcal{F}\left\{ f(x,y) \cdot (-1)^{x+y} \right\} = F\left(u - \frac{M}{2}, v - \frac{N}{2}\right)
$$
Moltiplicando l'immagine originaria pixel per pixel per $(-1)^{x+y}$ prima di applicare la 2D DFT, lo spettro subisce uno **scambio dei quadranti diagonali**, collocando il DC esattamente in $(M/2, N/2)$. ^a5370d

![[Pasted image 20261209001927.png|495]]

### Visualizzazione dello Spettro: Compressione Logaritmica
Il coefficiente DC supera spesso di molti ordini di grandezza le componenti ad alta frequenza. Se si visualizzasse $|F(u,v)|$ direttamente riscalato in scala di grigi, si osserverebbe un singolo pixel bianco al centro su uno sfondo interamente nero.

Per comprimere l'enorme dinamica dei valori e rendere visibili le alte frequenze, si applica la trasformazione logaritmica:
$$
D(u,v) = c \cdot \log\left(1 + |F(u,v)|\right)
$$
dove $c$ è una costante di scala per la normalizzazione in $[0, 255]$.

---

## 9. Compressione di Immagini nel Dominio delle Frequenze

Uno dei principali impieghi della scomposizione in frequenza è la **compressione lossy** (con perdita di informazione).
- Il sistema visivo umano (HVS) si comporta come un filtro passa-basso: percepisce nitidamente contrasti su grandi aree (basse frequenze), ma è poco sensibile alle oscillazioni ad altissima frequenza (texture microscopiche o rumore fine).
- È possibile quantizzare grossolanamente o azzerare del tutto i coefficienti di Fourier/DCT corrispondenti alle alte frequenze, preservando quasi intatta la qualità visiva percepita a fronte di una drastica riduzione dei bit necessari alla memorizzazione.
- Questa proprietà è il principio fondante dello standard **JPEG** (che impiega la *Discrete Cosine Transform*, DCT, a coefficienti puramente reali).

![[Pasted image 20261208230543.png]]

---

## 10. Il Teorema della Convoluzione (*Convolution Theorem*)

### Legame tra 2D DFT e Convoluzione
La 2D DFT può essere formalmente interpretata come la convoluzione di un'immagine $f(x,y)$ con $M \times N$ filtri complessi $m_{u,v}(x,y)$, ciascuno avente **la stessa dimensione dell'immagine ($M \times N$)**, senza scorrimento:
$$
m_{u,v}(x,y) = e^{-j 2\pi \left(\frac{ux}{M} + \frac{vy}{N}\right)}
$$
Da questa equivalenza discende la proprietà fondamentale di **linearità** della trasformata.

### Teorema Fondamentale della Convoluzione
Siano $f(x,y)$ ed $h(x,y)$ due funzioni spaziali con trasformate di Fourier $F(u,v) = \mathcal{F}\{f\}$ ed $H(u,v) = \mathcal{F}\{h\}$. Allora:
$$
\mathcal{F}\{f * h\} = F \cdot H \qquad \Longleftrightarrow \qquad f * h = \mathcal{F}^{-1}\{F \cdot H\}
$$
$$
\mathcal{F}\{f \cdot h\} = F * H \qquad \Longleftrightarrow \qquad f \cdot h = \mathcal{F}^{-1}\{F * H\}
$$
> **Regola aurea:** La convoluzione nel dominio spaziale equivale al **prodotto punto a punto (element-wise)** nel dominio delle frequenze, e viceversa.

---

## 11. Filtraggio nel Dominio delle Frequenze

### Pipeline di Filtraggio
Sfruttando il teorema della convoluzione, l'applicazione di un qualsiasi filtro lineare su un'immagine $I(x,y)$ avviene secondo i seguenti passaggi:
1. **Pre-processing:** Moltiplicazione per $(-1)^{x+y}$ per centrare lo spettro.
2. **DFT:** Calcolo della 2D DFT per ottenere $F(u,v)$.
3. **Filtraggio:** Moltiplicazione punto a punto per la maschera del filtro $H(u,v)$ (costruita direttamente in frequenza con dimensioni $M \times N$):
   $$G(u,v) = F(u,v) \cdot H(u,v)$$
4. **IDFT:** Calcolo della 2D IDFT di $G(u,v)$.
5. **Post-processing:** Moltiplicazione del risultato per $(-1)^{x+y}$ ed estrazione della parte reale $\text{Re}\{g(x,y)\}$.

*(Nota: se si converte un kernel spaziale di piccole dimensioni $k \times k$, occorre applicare preventivamente lo **zero-padding** per portarlo alle dimensioni dell'immagine ed evitare distorsioni da convoluzione circolare).*

Definiamo la distanza euclidea di ciascun punto $(u,v)$ dal centro dello spettro $(M/2, N/2)$:
$$
D(u,v) = \sqrt{\left(u - \frac{M}{2}\right)^2 + \left(v - \frac{N}{2}\right)^2}
$$

---

### Tipologie di Filtri di Frequenza

```mermaid
flowchart TD
    ROOT["<b>Filtri nel Dominio delle Frequenze</b><br/>G(u,v) = F(u,v) · H(u,v)"]

    %% Rami Principali
    ROOT --> LP["<b>Passa-Basso (LPF)</b><br/>Attenua frequenze D(u,v) > D₀<br/><i>(Smoothing, Blurring, De-noising)</i>"]
    ROOT --> HP["<b>Passa-Alto (HPF)</b><br/>Attenua frequenze D(u,v) ≤ D₀<br/><i>(Bordi, Dettagli, Contrasto)</i>"]
    ROOT --> SEL["<b>Filtri Selettivi</b><br/>Mascherano frequenze specifiche<br/><i>(Rimozione rumore periodico)</i>"]

    %% Sottotipologie Passa-Basso
    LP --> LP_I["<b>Ideale (ILPF)</b><br/>Taglio netto a gradino<br/><i>Forte effetto ringing (Gibbs)</i>"]
    LP --> LP_G["<b>Gaussiano (GLPF)</b><br/>Decadimento esponenziale dolce<br/><i>Assenza totale di ringing</i>"]
    LP --> LP_B["<b>Butterworth (BLPF)</b><br/>Transizione regolabile<br/><i>Ordine n controlla la pendenza</i>"]

    %% Sottotipologie Passa-Alto
    HP --> HP_I["<b>Ideale (IHPF)</b><br/>H = 1 - H_ILPF<br/><i>Ringing marcato sui contorni</i>"]
    HP --> HP_G["<b>Gaussiano (GHPF)</b><br/>H = 1 - H_GLPF<br/><i>Estrazione bordi priva di ringing</i>"]
    HP --> HP_B["<b>Butterworth (BHPF)</b><br/>H = 1 / [1 + (D₀/D)<sup>2n</sup>]<br/><i>Transizione fluida parametrizzata</i>"]

    %% Sottotipologie Filtri Selettivi
    SEL --> SEL_BR["<b>Bandreject / Bandpass</b><br/>Corona circolare attorno al centro<br/><i>Filtra o isola una banda radiale</i>"]
    SEL --> SEL_NR["<b>Notch Reject / Notch Pass</b><br/>Picchi puntuali simmetrici o assi<br/><i>Elimina o isola pattern di rumore</i>"]
```

---

### 11.1 Filtri Passa-Basso (Low-Pass Filters - LPF)
Preservano il coefficiente DC e le frequenze al di sotto di una frequenza di taglio $D_0$ (*cutoff*), sopprimendo le frequenze elevate. Effetto: **sfocatura (blurring)** e attenuazione del rumore.

1. **Filtro Passa-Basso Ideale (ILPF):**
   $$
   H(u,v) = \begin{cases} 1 & \text{se } D(u,v) \le D_0 \\ 0 & \text{se } D(u,v) > D_0 \end{cases}
   $$
   Taglia istantaneamente a zero. Nel dominio spaziale corrisponde a una funzione $\text{sinc}$ con lobi secondari oscillanti: genera marcati artefatti visivi noti come **effetto Gibbs o Ringing** (ondulazioni concentriche vicino ai bordi netti).
   ![[Pasted image 20261126114348.png]]

2. **Filtro Passa-Basso Gaussiano (GLPF):**
   $$
   H(u,v) = e^{-\frac{D^2(u,v)}{2\sigma^2}} = e^{-\frac{D^2(u,v)}{2D_0^2}}
   $$
   La trasformata inversa di una gaussiana è ancora una gaussiana: non presenta oscillazioni secondarie, **eliminando completamente qualsiasi fenomeno di ringing**.

3. **Filtro Passa-Basso di Butterworth (BLPF):**
   $$
   H(u,v) = \frac{1}{1 + \left(\frac{D(u,v)}{D_0}\right)^{2n}}
   $$
   Il parametro $n$ rappresenta l'**ordine del filtro**:
   - Con $n = 1$, la transizione è dolce e simile al filtro gaussiano (nessun ringing apprezzabile).
   - All'aumentare di $n$, la transizione si fa sempre più ripida avvicinandosi al filtro ideale, reintroducendo gradualmente artefatti di ringing.

---

### 11.2 Filtri Passa-Alto (High-Pass Filters - HPF)
Attenuano o azzerano le basse frequenze ed eliminano il DC, lasciando transitare le alte frequenze. Effetto: **estrazione di contorni ed edge detection**, evidenziando i gradienti netti di intensità.

Un filtro passa-alto è il **complementare** del rispettivo filtro passa-basso:
$$
H_{\text{HP}}(u,v) = 1 - H_{\text{LP}}(u,v)
$$

1. **Filtro Passa-Alto Ideale (IHPF):**
   $$
   H(u,v) = \begin{cases} 0 & \text{se } D(u,v) \le D_0 \\ 1 & \text{se } D(u,v) > D_0 \end{cases}
   $$
2. **Filtro Passa-Alto Gaussiano (GHPF):**
   $$
   H(u,v) = 1 - e^{-\frac{D^2(u,v)}{2D_0^2}}
   $$
3. **Filtro Passa-Alto di Butterworth (BHPF):**
   $$
   H(u,v) = \frac{1}{1 + \left(\frac{D_0}{D(u,v)}\right)^{2n}}
   $$

---

### 11.3 Filtri Selettivi e Rimozione del Rumore Periodico
I filtri LPF e HPF agiscono indistintamente su tutte le direzioni e frequenze radiali. In molti contesti reali è necessario intervenire chirurgicamente solo su frequenze specifiche:

- **Bandreject e Bandpass Filters:**
  - Un *Bandreject* azzera le frequenze contenute in un anello circolare compreso tra un raggio interno ed esterno attorno al centro, lasciando inalterate le frequenze inferiori e superiori.
  - Un *Bandpass* è il suo complementare ($H_{\text{BP}} = 1 - H_{\text{BR}}$).
- **Notch Reject e Notch Pass Filters:**
  - Il **rumore periodico** (generato da interferenze elettriche, risonanze dei sensori o apparati di scansione) si manifesta nel dominio spaziale come un pattern ripetitivo a righe, mentre nello spettro di Fourier emerge sotto forma di **coppie ben visibili di picchi simmetrici** o righe/colonne ad alta energia estranee alla scena.
  - Il filtro **Notch Reject** azzera specificamente questi picchi o linee nello spettro, lasciando intatto il DC e il resto dell'immagine.
  - Il filtro **Notch Pass** ($1 - H_{\text{NR}}$) isola unicamente il rumore periodico per consentirne l'analisi quantitativa.
  *(Vedi anche [[06 - Rumore e Filtri Non Lineari#Tipi di Rumore]]).*

---

## 12. Valutazione della Complessità e Convenienza Computazionale

Perché filtrare nel dominio delle frequenze se la convoluzione spaziale fornisce il medesimo risultato teorico?

### 1. Vantaggio Modellistico
Molti disturbi (come il rumore periodico) non possono essere modellati o rimossi efficacemente nel dominio spaziale mediante maschere locali fisse, poiché la frequenza e l'orientamento dell'interferenza non sono noti a priori ma emergono chiaramente solo dall'ispezione visiva dello spettro di Fourier.

### 2. Vantaggio Computazionale (FFT vs Convoluzione Spaziale)
Consideriamo un'immagine quadrata $M \times M$ e un filtro spaziale $k \times k$:
- **Convoluzione Spaziale Diretta:**
  Per ciascuno degli $M^2$ pixel occorrono $k^2$ moltiplicazioni e somme:
  $$\text{Costo}_{\text{spaziale}} = O(M^2 k^2)$$
- **Filtraggio tramite FFT:**
  Supponendo la maschera di frequenza $H(u,v)$ precalcolata (o riutilizzabile su molti fotogrammi):
  1. 2D FFT dell'immagine: $O(M^2 \log_2 M^2) = O(2 M^2 \log_2 M)$
  2. Moltiplicazione punto a punto $F \cdot H$: $O(M^2)$
  3. 2D IDFT: $O(2 M^2 \log_2 M)$
  $$\text{Costo}_{\text{FFT}} = O\left(2 M^2 \log_2 M + M^2 + 2 M^2 \log_2 M\right) = O\left(M^2 (4 \log_2 M + 1)\right)$$
  *(Oppure, considerando la trasformata 1D separabile come nelle slide, dell'ordine di $O(M^2(2\log_2 M + 1))$).*

#### Condizione di Convenienza
Il filtraggio in frequenza risulta computazionalmente più conveniente quando:
$$
k^2 > 2\log_2 M + 1 \iff k > \sqrt{2\log_2 M + 1}
$$

> **Esempio pratico delle slide:**
> Per un'immagine di dimensioni standard $M = 300$:
> $$\log_2(300) \approx 8.23 \implies 2\log_2(300) + 1 \approx 17.46 \implies k \ge \lceil\sqrt{17.46}\rceil = 5$$
> Non appena il kernel spaziale supera dimensioni modeste ($k \ge 5 \div 6$, ad esempio un filtro Gaussiano $7 \times 7$ o superiore), **il filtraggio mediante FFT risulta nettamente più veloce rispetto alla convoluzione diretta nel dominio spaziale**.
