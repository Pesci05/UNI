# RACCOLTA, TRASPORTO, ACQUISIZIONE, CONSERVAZIONE
Il dato in informatica forense viene trattato:
![[Pasted image 20261203002359.png]]
- **Raccolta**
	Dopo l'**identificazione**, la prova deve essere raccolta in maniera corretta.
	
	Non c'è bisogno di prendere il PC, ma bastano i singoli bi contenuti in esso, infatti deve essere preso solo il **supporto di memorizzazione**(sequenza di bit all'interno della memoria).
	
	Va **impedita** qualsiasi forma di **contaminazione**.
	Va garantita la **catena di custodia**.
- **Trasporto**
	I supporti informtici devono essere trasportati in un adeguato luogo per la conservazione, evitare tutti i problemi legati al trasporto.
- ### Acquisizione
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
	La cancellazione di dati può spresentarsdi in forme diverse:
	- I file cancellati di solito vengono spostati in un'**altra cartella**, di solito il cestino
	- Viene modificata l’informazione relativa all’occupazione di un insieme di settori che compongono il file
	- I settori su cui è scritto il file vengono sovrascritti
	Per fare un copia **forense** si utilizza:
	- Direttamente la macchin oggetto indagine, solo quando è **necessario analizzare la RAM**, in caso contrario il dispositivo va **spento**
	- Utilizzare **write block**
	- Scrivere su dispositivi di destinazione vergini
	- Utilizzare Windows solo con protezioni(write block) oppure fare uso di **Forensic CD**
	- Utilizzare hardware dedicato alla copia
	Gli strumenti per attualizzare un'acquisizione sono:
	- **Strmenti tecnici di informatica forense**
		- Computer
		- Copiatori HW
		- Write blocker
		- Dongle
		- etc...
	- **Strumenti tecnici**
		- Chiacciaviti
		- Matite, penne ...
		- Macchina fotografica
		- Guanti patterie e pile
	- **Trasporto**
		- Buste per reperti
		- Etichette
		- catena di custodia
		- Valigie e borse
	![[Pasted image 20261203173835.png|551]]
	
	Un'acqisizione può essere fatto quando il sistema è **acceso** o **spento**, queste pratiche si chiamano:
	- **Acquisizione live**
		- Acquisizione della RAM
		Deve verificare anche:
		- Ora di sistema
		- Cifratura
		- Registri
		- Prcessi in esecuzione
		- Connessioni attive
		- Porte aperte
	- **Acquisizione Post-Mortem**
		L'acquisizione post mortem permette la **Copia bit-stream**, la quale è una copia bit per bit del supporto originario in un supporto destinatario.
		Invece l'**Immagine bit-stream** è una copia forense bit a bit su un gruppo di file, del supporto originario, questa modalità permette anche di prendere solo una parte del supporto originario.
	
	Il **tempo** di un'acquisizione è definita da:
	- Tipo di copia
	- Dimensio supporto origine
	- SE è presente compressione e il suo fattore
	- Velocità di comunicazione delle interfacce
	- Velocità nativa del supporto
Tabella sui tipi di copie che possono essere utilizzate per fare un'acquisizione:

|               | **Imaggine Forense fisica**                                                                                                                                           | **Immagine forense logica**                                                                                                               | **Copia di file**                                                                                         |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Scopo**     | Estrazione di una copia di<br>tutti i dati di un dispositivo di <br>memorizzazione:<br>- Dati cancelllati<br>- Frammenti di file<br>- Informazioni riservate<br>- ... | Estrazione di una copia dei<br>file rilevanti salvati in un <br>dispositivo di memorizzazione:<br>- File di word<br>- Fotografie<br>- ... | Estrazione dei file e cartelle specifiche:<br>- Tutta la cartella fotografie<br>- File "Clienti"<br>- ... |
| **Integrità** | Dati salvati in formato clone o "immagine". Verificabile tramite **algoritmi di hash**                                                                                | Dati salvati in formato **immagine**.Verificabile tramite **algoritmi di hash                                                             | Dati salvati così come sono. Rischio di **manipolazione**, con **perdita di informazioni**.               |
| **Note**      | Relativamente lenta, ma è la **soluzione più idonea**                                                                                                                 | **Più volece** della copia frense fisica, ma comporta ad una **perdita di informazioni**, viene accettata solo in alcuni contesti         | **Molto rapida**, ma comporta a **perdiat di informazione** e **alterazione di informazioni**             |
Tabella di quando fare un'acquisizione:

|            | **Post Mortem**                                                                                                                                                     | **Live**                                                                                                                                                        |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scopo**  | Dati raccolti dopo lo <br>spegnimento del sistema.                                                                                                                  | Dati raccolti a sistema in esecuzione                                                                                                                           |
| **Metodo** | 1. Spegnimento del sistema<br>2. Connessione del dispositivo ad<br>apposite hardware forense o uso di distribuzione forensi<br>3. Copia su dispositivo destinazione | 1. Esecuzione di software di acquisizione live <br>2. Connessione del dispositivo destinazione al sistema da acquisire <br>3. Copia su dispositivo destinazione |
| **Note**   | Soluzione **ideale**, però si **perdono** i dati **volatili**, e si corre il rischio di <br>**inaccessibilità** con cifratura                                       | Piccola perdita di datima ottimale in situazioni critiche                                                                                                       |
![[Pasted image 20261204183817.png|545]]

- **Conservazione**
	Deve **impedire qualsiasi forma di contaminazione**, si deve garantire la catena di custiodia, adottando misuree idonee basate sul sistema da conservare.
	- **Catena di custodia**
		- **Single evidence form** $\to$ Un doumento per ogni reperto informatico
		- **Multi evidenze form** $\to$ Un documento per tutti i reperti informatici
		La catena di custodia è una pratica di conservazione che permette sempre di sapere chi, dove e quando, sono le prove.
		Serve anche per catalogare tutte le prove raccolte.
- 

## HASH
L'hsah è un **algoritmo** che elabora una qualunque mole di bit e restituisce in output una stringa di bit di dimensione fissa, l'output viene detto **digest**.

Il digest è una stringa che è unica per documento, infatti ne è anche l'identificatore.

L'algoritmo **non è invertibile**, dalla stringa di output non è possibile ricavare il documento.


