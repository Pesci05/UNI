# Rifrazione e lenti sottili

> [!info] Riferimento
> Contenuto revisionato sulla base di [[IMAGE FORMATION#Rifrazione e lenti sottili]].

La **rifrazione** avviene ogni volta che la luce attraversa il confine tra due mezzi con **indici di rifrazione** diversi.
- In una lente standard avviene **due volte**: quando il raggio entra nella lente e quando esce.
- Nel modello di **lente sottile** (*thin lens*), si approssima la deviazione complessiva come una **singola deviazione** al centro della lente.

![[Pasted image 20261119172637.png]]

## Convessità e indice di rifrazione
- Il caso più comune è una lente **biconvessa** immersa in un mezzo meno denso (es. aria): si osserva un comportamento **convergente** (i raggi paralleli all'asse ottico si incontrano dopo la lente).
- Una lente **biconcava** in aria ha invece un comportamento **divergente**.
- La convergenza dipende dall'**indice di rifrazione relativo** dei due mezzi (la “densità ottica”, non la densità di massa): se l'indice del mezzo esterno è maggiore di quello della lente, il comportamento si inverte rispetto al caso della lente in aria.

> [!note] Forma e materiale vanno considerati insieme
> Convessa non significa sempre convergente e concava non significa sempre divergente: il comportamento dipende dalla curvatura delle superfici e dal rapporto tra gli indici di rifrazione della lente e del mezzo circostante.

![[Pasted image 20261119172825.png|342]]
![[Pasted image 20261119172841.png|380]]

## Legge di Snell
La legge di Snell descrive come si piega la luce:

$$
n_{\text{air}} \sin\theta_{\text{air}} = n_{\text{glass}} \sin\theta_{\text{glass}}
$$

dove gli angoli sono misurati rispetto alla **normale** alla superficie.
- Se il raggio entra in un mezzo otticamente più denso ($n_{\text{glass}} > n_{\text{air}}$), l'angolo diminuisce ($\theta_{\text{glass}} < \theta_{\text{air}}$), e viceversa.

![[Pasted image 20261119175157.png]]

### Su superfici sferiche (ipotesi: lente sferica, oggetto all'infinito, angoli piccoli)
Nel modello paraxiale, con un raggio incidente parallelo all'asse ottico e altezza $h$, si ottiene la posizione $x$ in cui il raggio rifratto incontra l'asse ottico:

$$
x = \frac{n_2}{n_2 - n_1} R
$$

Poiché $x$ **non dipende da $h$**, i raggi paralleli all'asse convergono nello stesso punto: questo è il fuoco. Il risultato dipende dalle ipotesi indicate; raggi molto inclinati o lontani dall'asse possono non convergere esattamente nello stesso punto.

![[Pasted image 20261119175313.png]]

## Equazione del costruttore di lenti (Lens maker equation)
Per una lente sottile in aria, applicando la legge di Snell alle due superfici (ingresso e uscita), si ottiene:

$$
\frac{1}{f} = \left(\frac{n_{\text{glass}}}{n_{\text{air}}} - 1\right)\left(\frac{1}{R_1} - \frac{1}{R_2}\right)
$$

- Cambiando la curvatura delle superfici ($R_1, R_2$) o l'indice del materiale si cambia la lunghezza focale $f$.
- I raggi di curvatura sono grandezze con segno: occorre usare una convenzione coerente con il verso di propagazione della luce. La formula mostrata assume la convenzione adottata nelle slide e una lente sottile in aria.

![[Pasted image 20261119175413.png]]

## Distanza focale (Focal length)
Una lente convergente ha due fuochi principali, uno per ciascun verso di propagazione; la distanza tra ciascun fuoco e il centro ottico è la **lunghezza focale** $f$. I raggi incidenti paralleli all'asse ottico convergono nel fuoco sul lato immagine. Per una lente divergente, invece, emergono divergendo come se provenissero dal fuoco sul lato d'ingresso.

Per tracciare l'immagine di un oggetto si usano **3 raggi speciali**:
1. Il raggio **parallelo** all'asse ottico $\rightarrow$ passa per il fuoco $F$ dopo la lente.
2. Il raggio che **passa per il fuoco** $F$ $\rightarrow$ esce parallelo all'asse ottico.
3. Il raggio che **passa per il centro** della lente $\rightarrow$ prosegue dritto senza deviazioni (approssimazione di lente sottile).

![[Pasted image 20261119175544.png]]

> La distanza focale descrive come gli oggetti del **mondo reale** (sinistra della lente) vengono trasformati nel **mondo delle immagini** (destra della lente).

## Equazione delle lenti sottili (Thin lens equation)
Nel modello di lente sottile, i tre raggi speciali permettono di costruire geometricamente l'immagine. Per un oggetto a distanza $d_o$ dalla lente, l'immagine si forma a distanza $d_i$ e vale:

$$
\frac{1}{f} = \frac{1}{d_o} + \frac{1}{d_i}
$$

Qui si assumono distanze positive per oggetto e immagine reali, secondo la convenzione delle slide. Da questa relazione derivano gli effetti di **zoom** e **messa a fuoco**. Se l'oggetto è all'infinito, $1/d_o$ tende a zero e quindi $d_i\approx f$.

## Ingrandimento (Magnification) e Zoom
L'ingrandimento è dato da:

$$
m = -\frac{d_i}{d_o}
$$

- A parità di $d_o$, **aumentare $f$** fa aumentare $d_i$ $\rightarrow$ effetto **zoom in**: l'immagine sul sensore è più grande e, a sensore invariato, si inquadra una porzione più piccola della scena.
- A parità di $d_o$, **diminuire $f$** fa diminuire $d_i$ $\rightarrow$ effetto **zoom out**.
- Nelle fotocamere consumer si cambia lo zoom modificando la configurazione relativa delle lenti; nei setup industriali si sceglie invece direttamente la lente con la focale adatta.

![[Pasted image 20261120163218.png]]

## Messa a fuoco (Focusing)
La lunghezza focale vincola $d_o$ e $d_i$: fissata la lente, modificare la distanza tra lente e piano immagine cambia la distanza dell'oggetto che viene messo a fuoco. Con una lente biconvessa standard **non tutto può essere a fuoco contemporaneamente** (la profondità di campo è limitata):

- **Aumentiamo $d_i$** $\rightarrow$ $d_o$ diminuisce $\rightarrow$ si mette a fuoco **più vicino** alla lente.
- **Diminuiamo $d_i$** $\rightarrow$ $d_o$ aumenta $\rightarrow$ si mette a fuoco **più lontano** dalla lente.

![[Pasted image 20261120171134.png]]

## Maximum field angle
La lunghezza focale influenza anche il **maximum field angle** $\theta_{\max}$, cioè l'angolo totale del cono di scena proiettato entro il cerchio d'immagine $D_{ic}$:

$$
\theta_{\max} = 2\arctan\left(\frac{D_{ic}}{2d_i}\right)
$$

- A parità di $D_{ic}$, **aumentare $f$** (e quindi, nelle condizioni considerate, $d_i$) **restringe** il maximum field angle (zoom in, meno scena inquadrata), e viceversa. È l'angolo massimo coperto dall'ottica; il campo effettivamente acquisito dipende anche dalle dimensioni del sensore.

![[Pasted image 20261120171929.png|301]]

---
