# Da immagine continua a digitale

> [!info] Riferimento
> Contenuto revisionato sulla base di [[IMAGE FORMATION#Da immagine continua a digitale]].

Per passare da un'immagine reale a una digitale serve un **sensore**. Un pixel è una misura **foton-to-charge** su un'area finita, in un tempo finito, pesata spettralmente, con capacità finita e rumore.

## Sensore (Spatial integration and sampling)
Il sensore è un **rettangolo** diviso in **pixel**, che definiscono tre grandezze:
- **Risoluzione** ($N_x / N_y$, numero di pixel)
- **Grandezza dei pixel** ($p_x / p_y$, di solito $p_x = p_y$)
- **Grandezza del sensore** ($W / H$)

Solo due sono indipendenti:

$$
W = N_x \cdot p_x \qquad H = N_y \cdot p_y
$$

Ogni pixel **media** (integra) l'irradianza che raccoglie sulla sua area. Avere più pixel può significare:
- un **sensore più grande** (cattura più scena a parità di dettaglio),
- **pixel più piccoli** (cattura la stessa scena con maggior dettaglio).

## Field of View
Il **[[#Maximum field angle|maximum field angle]]** è una proprietà della lente (cerchio d'immagine $D_{ic}$ e distanza $d_i$).  
Il **Field of View (FOV)** effettivo è determinato dalla combinazione **lente + sensore**, in base alla **diagonale** del sensore rispetto al cerchio d'immagine:

| Condizione | Effetto |
|---|---|
| **Diagonale < cerchio d'immagine** | Sensore tutto dentro $\rightarrow$ zona ideale |
| **Diagonale ≥ cerchio d'immagine** | Sensore sborda $\rightarrow$ **vignettamento** + spreco dimensioni |

Il FOV orizzontale si calcola come:

$$
\text{FOV}_W = 2\arctan\left( \frac{W}{2d_i} \right)
$$

*(In pratica si assume spesso messa a fuoco all'infinito, cioè $f = d_i$).*

![[Pasted image 20261122233413.png|213]]

## Pixel Density
Rapporto **mm/px** (o **px/mm**) per collegare dimensioni in pixel alle dimensioni reali. Due metodi:

1. **Magnification law**:
   $$
   |m| = \frac{d_i}{d_o} = \frac{h_i}{h_o} \qquad \text{mm/px} = \frac{\text{pixel size}}{|m|}
   $$
2. **Misura diretta**: contando i pixel di un oggetto di dimensioni note.

> La relazione **mm/px** vale solo alla distanza $d_o$ specifica (spesso fissa).

### Pixel density: più alta è meglio?

| Risposta                 | Quando                                                               | Perché                                                                                                                                             |
| ------------------------ | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NO** (*optic limited*) | Sfocatura ottica (CoC, Airy disk, aberrazioni) copre già molti pixel | Aumentare i pixel non aggiunge dettaglio utile                                                                                                     |
| **SÌ** (fino a un punto) | Dettagli periodici nella scena                                       | Teorema di **Nyquist**: serve ≥ 2× la frequenza (2 px/periodo è limite rischioso). Sotto $\rightarrow$ **aliasing** = dettagli falsi (es. *Moiré*) |
| **Bilancio ideale**      | Ottica e sensore corrispondono                                       | Abbastanza campioni per il dettaglio più piccolo utile, niente aliasing                                                                            |

## Integrazione temporale (Temporal integration and sampling)
Un pixel accumula luce durante il **tempo d'esposizione** (*exposure time*):

$$
N_{\text{photons}} \propto \text{irradiance} \cdot \text{pixel area} \cdot \text{exposure time}
$$

Per aumentare la luminosità:
- aumentare l'illuminazione,
- aumentare l'apertura (meno *depth of field*),
- usare sensore con pixel più grandi,
- aumentare **exposure time** (rischio **motion blur**).

### Exposure time vs Frame rate
- **Exposure time**: per **quanto tempo** si osserva l'oggetto in una misurazione.
- **Frame rate**: **quanto spesso** si effettua la misurazione.
- Vincolo: $\text{exposure time} < \frac{1}{\text{frame rate}}$.
- Scena ferma $\rightarrow$ frame rate non critico; oggetto in movimento $\rightarrow$ anche campionamento temporale può produrre **aliasing**.

## Shutter Type

| Tipo | Funzionamento | Artefatti |
|---|---|---|
| **Global shutter** | Tutte le righe condividono lo stesso intervallo di integrazione | Nessuno (snapshot istantaneo) |
| **Rolling shutter** | Righe integrate/lette sequenzialmente (più economico) | **Skew** (moto parallelo), **stretch/compress** (moto incidente), **wobble** (rotazione), **bande** (luce modulata) |

> [!warning] Accorciare l'esposizione riduce il motion blur *dentro* ogni riga, ma **non elimina** lo sfasamento temporale *tra* le righe (artefatti persistono).

## Radiometrica, Quantizzazione e Rumore

Non tutti i fotoni contribuiscono: **quantum efficiency** = probabilità che un fotone rilasci un **elettrone** (dipende da $\lambda$).

### Full well capacity
Pixel **non è contenitore infinito**: **full well capacity** = max elettroni accumulabili. Oltre $\rightarrow$ **saturazione** = perdita info alte luci.

### Catena CMOS (fotoni $\rightarrow$ numeri)
1. **Fotoni $\rightarrow$ Elettroni** (quantum efficiency)
2. **Elettroni $\rightarrow$ Tensione** (proporzionale via *sensing node*)
3. **Gain analogico** (amplificatore, equiv. **ISO** consumer)
4. **ADC** (quantizzazione per *bit depth*: 8/10/12/16 bit $\rightarrow$ 0–255 / 0–1023 / 0–4095 / 0–65535)

### Sorgenti di rumore

| Rumore                 | Causa                                      | Caratteristica                          |
| ---------------------- | ------------------------------------------ | --------------------------------------- |
| **Shot noise**         | Segnale fotonico (Poisson)                 | $\sigma = \sqrt{S}$, cresce col segnale |
| **Dark-current noise** | Elettroni termici                          | Cresce con tempo e temperatura          |
| **Read noise**         | Introdotta durante la lettura della carica | Rilevante a basso segnale               |
| **Quantization noise** | Introdotta dai passi finiti ADC            | Uniforme su $\pm 0.5$ LSB               |

$$
\text{SNR} = \frac{\text{mean signal}}{\text{noise standard deviation}}
$$

### Exposure vs Gain (a parità di luminosità finale)

| Strategia                          | Elettroni | SNR          | Note                                               |
| ---------------------------------- | --------- | ------------ | -------------------------------------------------- |
| **Esposizione corta + Gain alto**  | Pochi     | **Bassa**    | Domina *read noise* amplificato                    |
| **Esposizione lunga + Gain basso** | Molti     | **Migliore** | Preferibile (evitando saturazione e *motion blur*) |

> [!info] **Regola**: raccogliere più elettroni possibile (scena e applicazione permettendo).

## Selezione spettrale (Spectral selection)

> [!note] Catena di acquisizione: dove si perde informazione
> L'immagine digitale è il risultato di integrazione spaziale e temporale, risposta spettrale, conversione fotone-carica e quantizzazione. Questi passaggi limitano la misura: dettagli più fini del campionamento possono aliasare, esposizioni insufficienti aumentano il peso del rumore e saturazione/quantizzazione impediscono di rappresentare fedelmente alcuni livelli.

> [!note] Esposizione e gain
> Il gain amplifica la tensione già prodotta dal segnale; non crea fotoni né recupera il rapporto segnale-rumore che si sarebbe ottenuto raccogliendo più luce. Aumentare il tempo di esposizione può migliorare la statistica dei fotoni, ma è vincolato dal movimento e dal frame rate; va inoltre evitata la saturazione della full well capacity.
- **Luce visibile**: 380–740 nm.
- **Sensori Si**: sensibili fino a 1000–1100 nm (near-IR) $\rightarrow$ serve filtro **IR-cut**.
- **Termocamere**: sensori/ottiche diverse per far-IR.

| Tipo              | Principio                                      | Trade-off                                      |
| ----------------- | ---------------------------------------------- | ---------------------------------------------- |
| **Monocromatica** | Tutte $\lambda$ mescolate in 1 luminanza       | Max fotoni, dettagli reali                     |
| **RGB (Bayer)**   | Filtri R,G,B prima del sensore; interpolazione | Verde 2× denso (luminanza); filtri riducono QE |

---
