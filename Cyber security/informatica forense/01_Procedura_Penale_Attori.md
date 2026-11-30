# Informatica in tribunale
Gli attori di un processo penale sono:
![[Pasted image 20261112235104.png]]
Gli attori di un processo penale sono **suddivisi in 4 parti**:
- ### Necessarie
	- **Pubblico Ministero (PM)**
		- È il _dominus_ e responsabile dell'azione penale.
		- Dirige le indagini preliminari (delegando la Polizia Giudiziaria) e valuta gli esiti per chiedere l'archiviazione o il rinvio a giudizio.
		- Formula l'imputazione e sostiene l'accusa in giudizio.
		- **Obbligo** di astenersi dall'iniziare e/o proseguire le indagini di un processo in determinate circostanze, quando risulta opportuno, se non viene rispettato le parti possono ricusarle.
	- **Giudice**
		Parte giudicante, può essere **individuale** o **colleggiale**, è arbitro del processo e decide sulle ipotesi accusatorie del PM e su tette le richieste delle parti processuali, stabilisce il reato sussiste e l'imputato l'ha commesso.
		
		**Obbligo** di astenersi dall'iniziare e/o proseguire le indagini di un processo in determinate circostanze, quando risulta opportuno, se non viene rispettato le parti possono ricusarle.
		
		Il giudice si distingue in base alle fasi del processo:
		- **G.I.P. (Giudice per le Indagini Preliminari):** decide sulle istanze e sulle misure cautelari/probatorie nella fase d'indagine.
		- **G.U.P. (Giudice per l'Udienza Preliminare):** valuta se l'accusa è sostenibile in giudizio o se emettere sentenza di non luogo a procedere, non è sempre presente.
		- **Giudice del Dibattimento (Monocratico o Collegiale):** conduce il dibattimento vero e proprio ed emette la sentenza finale.
	- **Imputato**
		Persona fisica a cui è attribuita la commissione di uno o più fatti penalmente rilevanti, di cui è chiamato a rispondere.
		Fino alla fase delle indagini preliminari è qualificata come **indagato**, diventa imputato nel momento in cui il P.M. esercita l’azione penale.
		Può difendersi nel processo tramite vari atti:
		- Nomina dell'**[[INFORMATICA FORENSE#^44c5ea|avvocato diefensore]]** di fiducia e nomina del consulente tecnico di parte
		- Può **interloquire** **rilasciando** **spontanee dichiarazioni** (scritte o verbali) **senza** sottoporsi a esame e controesame; oppure può **sottoporsi a esame e controesame** da parte di tutti gli attori; oppure può **restare in silenzio**
		Non è obbligato a **presenziare** all'udienza, ma ci deve essere **obbligatoriamente** il difensore.
- ### Eventuali
	- **Lato accusa**
		- Parte offesa $\to$ titolare del bene giuridico lesa dal reato
		- Parte civile $\to$ Soggetto/ente che ha diritto al risarcimento dei danni
		- Danneggiato dal reato $\to$ Soggetto che ha subito il danno dal reato pur non essendo il soggetto che può sporgere querela.
	- **Lato difesa**
		- Responsabile civile $\to$ Soggetto/ente chiamato a risarcire i danni derivanti dal reato
		- Obbligato per la pena pecuniaria $\to$ Soggetto/ente tenuto a pagare la multa o l’ammenda al cui pagamento l’imputato è condannato, qualora questi non sia in grado di pagarla
- ### Difensori delle parti
	- **Avvocato difensore**
		**Difensore di fiducia,** **nominato** dall'imputato, o d'**ufficio** assegnato dal tribunale.
		Senza il difensore non si può tenere l'udienza, e rappresenta in tutte le pratiche realative al processo l'imputato.
		^44c5ea
	- **Difensori delle altre parti:**
	    - Rappresentano la parte civile, la parte offesa o gli altri soggetti coinvolti.
- ### Ausiliari tecnici
	Nel processo penale informatico, data la natura complessa e altamente specialistica della prova digitale (_bit stream image_, acquisizione _live/dead_, analisi dei log, sequestri di server), il ruolo dei tecnici è cruciale:
	- **Perito**
		Viene nominato dal giudicequando occorre svolgere un'indagine tecnica imparziale o valutare prove informatiche particolarmente complesse.
		Il perito ha obbligo di stenersi [[01_Procedura_Penale_Attori#Situazioni di astensione di perito e C.T|quando]]
	- **Consulente tecnico**
		Nominato dalle parti per affiancarle nella ricerca, reportamento, analisi e interpretazione dei dati informatici, nonchè nella definizione della startegia accusatoria o difensiva.
		Il consulente tecnico ha obbligo di astenersi [[01_Procedura_Penale_Attori#Situazioni di astensione di perito e C.T|quando]]
	- **Polizia Giudiziaria**
	
	Hanno obbligo deontologico di astenersi anche solo in presenza di ragioni di opportunità, oltre che per le ragioni valide per Giudice e P.M.
	Se non lo fanno, le parti possono eccepire l’incompatibilità e ricusare (soltanto) il Perito del Giudice ed il C.T. del P.M

## Situazioni di astensione di perito e C.T
- Se ha partecipato, in un ruolo opposto, in un processo vertente sulle stesse circostanze di fatto e diritto coinvolgenti le medesime persone

>[!note] Es: già Consulente tecnico del P.M. in primo grado non può assumere altro ruolo in appello

- Se si è sommariamente espresso, in termini professionali, sulla vicenda sottoposta al suo esame, salvo in questo caso espressa informazione della parte processuale che gli conferisce in seguito l’incarico e previa autorizzazione dalla parte che per prima lo ha cercato

>[!note] 
>- Es: contattato inizialmente da P.M. per un accesso abusivo in un sistema informatico, può assumere la difesa dell’imputato in relazione a quel processo, solo dietro informazione all’assistito ed autorizzazione del P.M. 
>- Es: contattato inizialmente da una parte senza che poi l’incarico si sia concretizzato
>- Es: ha lavorato come dipendente nell’azienda di una delle parti e conosce informazioni riservate che possono essere rilevant

I Consulenti Tecnici di Parte ed i Periti spesso **non sono iscritti ad un Ordine di appartenenza**, né ad un Albo professionale (a parte Albo del Tribunale). Spesso, non hanno nemmeno un Codice Deontologico da osservare (come gli avvocati, medici): ciò non vuol dire, tuttavia, che non debbano rispettare regole di:
- **Lealtà**
- **Correttezza**
- **Trasparenza**
- **Buona fede**
verso tutte le parti del processo

# Il procedimento penale
Successione di **atti e/o comportamenti** che da un evento(notizia di reato) giungono ad una decisione(giudizio).

**Notitia crminis**: denuncia, querela, referto
- Prospettazione all’Autorità Giudiziaria di uno o più fatti (o del tentativo di commetterli) che possono avere rilevanza penale
È formata da 4 fasi:
- **Indagini preliminari**
- **Udienza preliminare**
- **Dibattimento ed istruzione probatoria**
- **Decisione**
**Sentenza finale**.

![[Pasted image 20261129235442.png]]

- **Procedimento penale**
	Successione di **atti e/o comportamenti** che da un evento(notizia di reato) giungono ad una decisione(giudizio).
- **Processo penale**
	Fase del procedimento estesa dall'esercizio dell'azione penale alla sentenza
- **Giudizio**
	Fase del procedimento e del processo penale, dagli atti passando per il dibattimento ed in fine per la sentenza
- **Dibattimento**
	Fase del procedimento e del processo penale riferita all'attività istruttoria, (cuore del processo penale)

Il **porcesso** e il **procedimento** penale non sono la stessa cosa, acnhe se spesso vengono utilizzati come sinonimi.

- Il **procedimento** è **indefettibile**
- Il **processo** è **eventuale**
	Non c'è mai un processo senza procediento
- Il procedimento **contiene** il processo
- Può esserci un **procedimento senza processo**
	Quando il PM non esercita azione penale

## Notitia criminis
**Prospettazione dell'autorità giudiziaria** di uno o più fatti(o del tentativi di commetterli)  che possono avere rilevanza penale.

Si manifesta in:
- **Querela** 
	- La persona offesa dal reato chiede che si proceda contro di esso
	- La querela è revocabile
- **Richiesta di procedimento**
	- La persona offesa richiede che si proceda contro di esso
	- La richiesta di procedimento non è revocabile
- **Denuncia**
	Sposta ad un pubblico ufficiale/incaricato di pubblico servizio che abbia contezza di un fatto penalemente rilevante nell'esercizio delle sue funzioni, ovvero a causa di queste.
- **Referto**
	Tramite esercente professione sanitaria
- **Istanza di procedimento**
	Il Ministro della Giustizia chiede che si proceda contro il reato

- **Rilevanza** della notitia criminis per consulente/perito:
	- Descrizione analitica del fatto e delle sue circostanze
	- Dedizione tecniche a sostegno del fatto segnalato
	- Indirizza le indagini prliminari
	- Utili ai fini della strategia difensiva/tesi accusatoria

## Le fasi
- **Fase I** (Indagini preliminari)
	Raccogliere elementi di prova da presentare nel giudizio per fondare il capo d'imputazione
	**Evoluzione**:
	- Punto di partenza: notitia criminis
	- indagini della PG delegata dal PM
	- Sulla base delle risultanze delle indagini il PM può:
		1. Avanzare richiesta di **archiviazione**
			- La parte offesa può **fare opposizione**, facendo notere lacune investigative, inquesto caso il ruolo di **consulente tecnico è fondamentale**.
			- In questo caso il G.I.P. può:
				- Emettere ordinanza di archiviazione
				- Disporre che il PM prosegua le indagini
				- Obbligare il PM a formulare l'imputazione
		2. Presentare richiesta/disporre direttamente **rinvio a giudizio** (esercizio azione penale) 
			- Si celebra direttamente il prcesso
			- O si celebra l'udienza preliminare ove prevista
- **Fase II** (Udienza preliminare)
	Nel corso dell'**udienza preliminare**, il **GUP** emette:
	- Sentenza di **non luogo a procedere**
	- Decreto che **dispone il giudizio**
	Alcune funzioni dell'udienza preliminare:
	- Costruire un filtro di vaglio positivo sulla sostenibilità dell'accusa in giudizio e sulle necessità di un processo
	- Consentire la costituzione delle parti processuali eventuali
	- Formare il fascicolo di dibattimento
- **Fase III** (Processo)
	Esercizio della potestà statale tremite l'azione penale
	Dopo l'udienza preliminare, o in sua mancanza:
	- Atti preliminare al dibattimento
	- Adozioni atti urgenti
	- Decisioi su istanze probatorie sulle parti
	- Eventuale proscioglimento anticipato dell'imputato
- **Fase IV** (Giudizio)
	Formazione delle prove e decisione.
	- **Dibattimento**
		- Atti introduttivi al dibattimento
		- Apertura del dibattimento: **istruttoria dibattimentale**
		- **Discussione**
	- **Rlevanza dell'istruttoria dibattimentale**
		- Formazione, in contraddittorio, degli elementi necessari ai fini della decisione (prove): è il cuore del giudizio 
		- “Ingresso” nel giudizio di ulteriori prove: art. 507 c.p.p 

## Le prove
Sono **strumenti conoscitivi** del giudice sui fatti accaduti e sulle persone coinvolte, servono a **dimostrare** l'accadimento/non accadimento di un fatto ed a **fondare la decisione del giudice**.

Si ditinguono in:
- **Mezzi di prova**
	- **Documenti** $\to$ rappresentazione di fatti/comportamenti compiuti e/o descritti da privati, tecnici o PA.
	- **Testimonianze** $\to$ dichiarazione su fatti vissuti o compiuti direttamente (diretta), o appresi da altri (indiretta o de relato)
	- **Esame/Controesame parti processuali** $\to$ dichiarazione su domande proposte dal proprio difensore/PM(esame), ovvero da un altro (controesame), a sostegno/confutazione dei reati contestati dall'imputato
	- **Confronto** $\to$ verifica tra dichiarazione contrastanti su fatti importanti
	- **Ricognizione** $\to$ riconoscrimento di una persona
	- **Esperimento** $\to$ riproduzione di un fatto per verificare se e come è potuto accedere
	- **Perizia** $\to$ dichiarazione tecnica resa da un esperto con cognizioni tecniche o scientifiche.
	
	_Esame e controesame_: riguarda i periti delle parti ed il consulente del Giudice, al fine di far risaltare gli elementi tecnici a sostegno della tesi accusatoria/difensiva.
	_Esperimento_: di solito riguarda altri settori, è crescente il ricorso ad esperimenti nel settore informatico, specie quando occorre "ripristinare" un ambiente informatico, vera e propria _scena criminis_, risalente nel tempo.
- **Mezzi di ricerca della prova** : strumenti per ottenere mezzi di prova.
	Questi strumenti vengono disposti dal PM, delegando alla PG, o il giudice(GIP).
	Questi mezzi possono essere:
	- **Ispezione**
		
	- **Perquisizione**
	- **Sequestro**
	- **Interecttazioni telefoniche**
	
>[!note] Possono essereci mezzi di prova senza mezzi di ricerca della prova, ma **non il contrario**.
>


