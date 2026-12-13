# Aperture

> [!info] Riferimento
> Contenuto revisionato sulla base di [[IMAGE FORMATION#Aperture]].

L'apertura (o **diaframma**) **limita** il cono di luce che passa attraverso la lente e raggiunge il piano dell'immagine.

- **Primo effetto**: si può **controllare la luminosità** dell'immagine (meno raggi $\rightarrow$ immagine più scura).
- Nel modello ideale di lente sottile, l'apertura **non influenza** il maximum field angle.
- Viene espressa tramite l'**f-number**:

$$
N = \frac{f}{D}
$$

dove $D$ è il diametro della pupilla/apertura. Gli **f-stops** variano tipicamente a passi di $\sqrt{2}$: aumentare $N$ di un fattore $\sqrt{2}$ **dimezza** l'irradianza, diminuirlo di $\sqrt{2}$ la **raddoppia**.

![[Pasted image 20261120174617.png]]
![[Pasted image 20261120174628.png]]

## Depth of focus
- **Secondo effetto** di un'apertura più piccola: i raggi divergono più lentamente lontano dal piano dell'immagine ($d_i$).
- Quando un punto è fuori fuoco, la luce non converge in un punto ma in un disco chiamato **circle of confusion (CoC)**.
- La **depth of focus** è l'intervallo nello spazio immagine in cui il diametro della sfocatura rimane sotto una soglia accettabile di CoC.
- Aumenta con aperture più piccole e quando si mette a fuoco **più vicino** alla lente ($d_i$ più grande).

![[Pasted image 20261120230256.png|291]]

## Depth of field
- È l'intervallo attorno a $d_o$ nello spazio oggetto in cui la luce converge in un CoC accettabile.
- Aumenta con aperture più piccole e quando si mette a fuoco **più lontano** dalla lente ($d_o$ più grande).
- Depth of focus e depth of field sono due facce della stessa medaglia, legate dall'equazione delle lenti sottili.

![[Pasted image 20261120235136.png|277]]

## Diffrazione e Airy disk
- Ridurre l'apertura all'infinito non produce un'immagine perfetta a causa della **diffrazione** (diffusione dell'onda luminosa attraverso un'apertura finita).
- L'interferenza dei raggi crea l'**Airy disk**, che rappresenta il limite fisico di nitidezza del sistema ottico:

$$
d_{\text{Airy}} = 2.44\,\lambda\,N
$$

- Gli effetti della diffrazione e della depth of focus/field si combinano insieme.

> [!note] Interpretazione pratica
> Chiudere il diaframma (aumentare $N$) riduce la luce raccolta e allarga l'intervallo di fuoco accettabile, ma oltre un certo punto la diffrazione allarga l'Airy disk e riduce il dettaglio. L'apertura ottimale è quindi un compromesso tra esposizione, profondità di campo e risoluzione.

> [!note] Fuoco nello spazio immagine e nello spazio oggetto
> La **depth of focus** descrive quanto può spostarsi il piano del sensore mantenendo la sfocatura entro il CoC ammesso; la **depth of field** descrive l'intervallo di distanze della scena che appare sufficientemente nitido con sensore fissato. Le due quantità sono collegate dalla relazione delle lenti, ma non sono la stessa misura.

---
