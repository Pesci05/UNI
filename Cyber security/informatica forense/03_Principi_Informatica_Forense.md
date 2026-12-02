# RACCOLTA, TRASPORTO, ACQUISIZIONE, CONSERVAZIONE
Il dato in informatica forense viene trattato:
![[Pasted image 20261203002359.png]]
- **Raccolta**
	Dopo l'**identificazione**, la prova deve essere raccolta in maniera corretta.
	
	Non c'è bisogno di prendere il PC, ma bastano i singoli bi contenuti in esso, infatti deve essere preso solo il **supporto di memorizzazione**(sequenza di bit all'interno della memoria).
	
	Va **impedita** qualsiasi forma di **contaminazione**.
	Va garantita la **catena di custodia**.
- **Raccolta**
	I supporti informtici devono essere trasportati in un adeguato luogo per la conservazione, evitare tutti i problemi legati al trasporto.
- **Acquisizione**
	- **Catena di custodia**
		- Comprendere se i processi di acquisizione sono corretti
		- Acquisizione di dati volatili
		- Acquisizione di dati non volatili
	![[Pasted image 20261203003046.png|500]]
	L'acquisizione può essere:
	- **Clone**
		- Un supporto di destinazione per un supporto origine
		- Copia 1 a 1, senza compressione
		- Necessità di un write blocker per la consultazione della destinazione
	- **Immagine**
		- In un supporto di destinazione possono inserire più copie
		- Copia 1 a 1 con compressione (formto dd no compressione, formato ewf consente compressione)
		- Non occorre un write blocker per a consultazione
		- Possibilità di creare ulteriori copie con un banale copia-incolla del file immagine
	**L'acquisizione deve essere completa**.
	Però nei tribunali accade che la Polizia Giudiziaria acquisisca:
	- Solo le proprietà del documento, invece che il documento stesso
	- fax composto di tre frammenti delle istruzioni di un programma che a detta del PM è un “demone”
	- Stampa di email
	- Stampa di fotografie
	- File prodotti con copia e incolla
	Un **copia e incolla**(drag & drop) non sono considerabili copie forense, invece la **Bit stream image**: è una copia **bit a bit** di un supporto originale:
	- Una copia forense deve includere anche lo spazio non allocato
	- File Cancellati
	- Slack space
	- Spazio libero
	- Alterazione dei dati temporali
	La copia forense deve essere **accuratamente documentata**, per dare garanzia dei principi esaminati, **operazione eseguite** devono essere documentate, meglio se si utilizza dispositivi che registrano automaticamente quando viee eseguito.
	La memorizzazione dei dispositivi digitali avviene su 2 livelli:
	- **Livello Fisico**
	- **Liello Logico**
		- Dati organizzati in partizioni, tracce, settori, ...
		- **Le modalità con cui un dispositivo gestisce i dati a livello logico ha implicazioni dirette su qualunque analisi forense**
		- Diversi file system utilizzano lo spazio dei dispositivi in modo differente, questo comporta a tecniche di analisi diverse
		- I dati di un file system solitamente non sono **contigui**, ma vengono gestiti tramite un sistema di indirizzamento
- 
- 
