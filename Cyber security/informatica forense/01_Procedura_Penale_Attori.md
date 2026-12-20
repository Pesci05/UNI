# Informatica in tribunale
Gli attori di un processo penale sono:
![[Pasted image 20261112235104.png]]
Gli attori di un processo penale sono **suddivisi in 4 parti**:
- ### Necessarie
	- **Pubblico Ministero (PM)**
		- È il _dominus_ e responsabile dell'azione penale.
		- Dirige le indagini preliminari (delegando la Polizia Giudiziaria) e valuta gli esiti per chiedere l'archiviazione o il rinvio a giudizio.
		- Formula l'imputazione e sostiene l'accusa in giudizio.
		- **Obbligo** di astenersi dall'iniziare e/o proseguire le indagini o l'attività d'udienza in determinate circostanze (art. 52 c.p.p., facoltà/dovere di astensione); il PM **non può essere ricusato** dalle parti (a differenza del Giudice), ma può essere sostituito dal Procuratore Generale o dal capo dell'ufficio nei casi previsti dall'art. 53 c.p.p.
	- **Giudice**
		Parte giudicante, può essere **individuale (monocratico)** o **collegiale**, è arbitro del processo e decide sulle ipotesi accusatorie del PM e su tutte le richieste delle parti processuali, stabilisce se il reato sussiste e se l'imputato l'ha commesso.
		
		**Obbligo** di astenersi (art. 36 c.p.p.) in determinate circostanze e motivi di opportunità; se non viene rispettato, le parti possono **ricusarlo** (art. 37 c.p.p.).
		
		Il giudice si distingue in base alle fasi del processo:
		- **G.I.P. (Giudice per le Indagini Preliminari):** decide sulle istanze e sulle misure cautelari/probatorie nella fase d'indagine.
		- **G.U.P. (Giudice per l'Udienza Preliminare):** valuta se l'accusa è sostenibile in giudizio o se emettere sentenza di non luogo a procedere, non è sempre presente.
		- **Giudice del Dibattimento (Monocratico o Collegiale):** conduce il dibattimento vero e proprio ed emette la sentenza finale.
	- **Imputato**
		Persona fisica a cui è attribuita la commissione di uno o più fatti penalmente rilevanti, di cui è chiamato a rispondere.
		Fino alla fase delle indagini preliminari è qualificata come **indagato**, diventa imputato nel momento in cui il P.M. esercita l’azione penale.
		Può difendersi nel processo tramite vari atti:
		- Nomina dell'**[[INFORMATICA FORENSE#^44c5ea|avvocato difensore]]** di fiducia e nomina del consulente tecnico di parte
		- Può **interloquire** **rilasciando** **spontanee dichiarazioni** (scritte o verbali) **senza** sottoporsi a esame e controesame; oppure può **sottoporsi a esame e controesame** da parte di tutti gli attori; oppure può **restare in silenzio**
		Non è obbligato a **presenziare** all'udienza, ma ci deve essere **obbligatoriamente** il difensore.
- ### Eventuali
	- **Lato accusa**
		- Parte offesa $\to$ titolare del bene giuridico leso dal reato
		- Parte civile $\to$ Soggetto/ente che ha diritto al risarcimento dei danni (danneggiato che si costituisce in giudizio)
		- Danneggiato dal reato $\to$ Soggetto che ha subito il danno dal reato pur non essendo necessariamente la persona offesa titolare della querela.
	- **Lato difesa**
		- Responsabile civile $\to$ Soggetto/ente civilmente obbligato in solido a risarcire i danni derivanti dal reato (es. assicurazione, datore di lavoro)
		- Obbligato per la pena pecuniaria $\to$ Soggetto/ente tenuto a pagare la multa o l’ammenda al cui pagamento l’imputato è condannato, qualora questi non sia in grado di pagarla
- ### Difensori delle parti
	- **Avvocato difensore**
		**Difensore di fiducia,** **nominato** dall'imputato, o d'**ufficio** assegnato dal tribunale.
		Senza il difensore non si può tenere l'udienza, e rappresenta in tutte le pratiche relative al processo l'imputato.
		^44c5ea
	- **Difensori delle altre parti:**
	    - Rappresentano la parte civile, la parte offesa o gli altri soggetti coinvolti.
- ### Ausiliari tecnici
	Nel processo penale informatico, data la natura complessa e altamente specialistica della prova digitale (_bit stream image_, acquisizione _live/dead_, analisi dei log, sequestri di server), il ruolo dei tecnici è cruciale:
	- **Perito**
		Viene nominato dal giudice quando occorre svolgere un'indagine tecnica imparziale o valutare prove informatiche particolarmente complesse.
		Il perito ha l'obbligo di astenersi [[01_Procedura_Penale_Attori#Situazioni di astensione di perito e C.T|quando vi siano cause di incompatibilità o astensione]] (art. 223 c.p.p.).
	- **Consulente tecnico**
		Nominato dalle parti (PM o parti private) per affiancarle nella ricerca, repertamento, analisi e interpretazione dei dati informatici, nonché nella definizione della strategia accusatoria o difensiva.
		Il consulente tecnico ha obbligo di astenersi [[01_Procedura_Penale_Attori#Situazioni di astensione di perito e C.T|quando previsto dalla legge e dalla deontologia]] (art. 225 c.p.p.).
	- **Polizia Giudiziaria**
	
	Hanno obbligo deontologico di astenersi anche solo in presenza di ragioni di opportunità, oltre che per le ragioni valide per Giudice e P.M.
	Se non lo fanno, le parti possono eccepire l’incompatibilità e ricusare (soltanto) il Perito del Giudice ed il C.T. del P.M.

## Situazioni di astensione di perito e C.T
- Se ha partecipato, in un ruolo opposto, in un processo vertente sulle stesse circostanze di fatto e diritto coinvolgenti le medesime persone

>[!note] 
>Es: già Consulente tecnico del P.M. in primo grado non può assumere altro ruolo in appello

- Se si è sommariamente espresso, in termini professionali, sulla vicenda sottoposta al suo esame, salvo in questo caso espressa informazione della parte processuale che gli conferisce in seguito l’incarico e previa autorizzazione dalla parte che per prima lo ha cercato

>[!note] 
>- Es: contattato inizialmente da P.M. per un accesso abusivo in un sistema informatico, può assumere la difesa dell’imputato in relazione a quel processo, solo dietro informazione all’assistito ed autorizzazione del P.M. 
>- Es: contattato inizialmente da una parte senza che poi l’incarico si sia concretizzato
>- Es: ha lavorato come dipendente nell’azienda di una delle parti e conosce informazioni riservate che possono essere rilevanti

I Consulenti Tecnici di Parte ed i Periti spesso **non sono iscritti ad un Ordine di appartenenza**, né ad un Albo professionale (a parte Albo del Tribunale). Spesso, non hanno nemmeno un Codice Deontologico da osservare (come gli avvocati, medici): ciò non vuol dire, tuttavia, che non debbano rispettare regole di:
- **Lealtà**
- **Correttezza**
- **Trasparenza**
- **Buona fede**
verso tutte le parti del processo

# Il procedimento penale
Successione di **atti e/o comportamenti** che da un evento(notizia di reato) giungono ad una decisione(giudizio).

**Notitia criminis**: denuncia, querela, referto
- Prospettazione all’Autorità Giudiziaria di uno o più fatti (o del tentativo di commetterli) che possono avere rilevanza penale
È formata da 4 fasi:
- **Indagini preliminari**
- **Udienza preliminare**
- **Dibattimento ed istruzione probatoria**
- **Decisione**
 **Sentenza finale**


![[Pasted image 20261129235442.png]]

- **Procedimento penale**
	Successione di **atti e/o comportamenti** che da un evento(notizia di reato) giungono ad una decisione(giudizio).
- **Processo penale**
	Fase del procedimento estesa dall'esercizio dell'azione penale alla sentenza
- **Giudizio**
	Fase del procedimento e del processo penale, dagli atti passando per il dibattimento ed in fine per la sentenza
- **Dibattimento**
	Fase del procedimento e del processo penale riferita all'attività istruttoria, (cuore del processo penale)

Il **processo** e il **procedimento** penale non sono la stessa cosa, anche se spesso vengono utilizzati come sinonimi.

- Il **procedimento** è **indefettibile**
- Il **processo** è **eventuale**
	Non c'è mai un processo senza procedimento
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
	- Deduzione tecniche a sostegno del fatto segnalato
	- Indirizza le indagini preliminari
	- Utili ai fini della strategia difensiva/tesi accusatoria

## Le fasi
- **Fase I** (Indagini preliminari)
	Raccogliere elementi di prova da presentare nel giudizio per fondare il capo d'imputazione
	**Evoluzione**:
	- Punto di partenza: notitia criminis
	- indagini della PG delegata dal PM
	- Sulla base delle risultanze delle indagini il PM può:
		1. Avanzare richiesta di **archiviazione**
			- La parte offesa può **fare opposizione**, facendo notare lacune investigative; in questo caso il ruolo di **consulente tecnico è fondamentale**.
			- In questo caso il G.I.P. può:
				- Emettere ordinanza di archiviazione
				- Disporre che il PM prosegua le indagini
				- Obbligare il PM a formulare l'imputazione
		2. Presentare richiesta/disporre direttamente **rinvio a giudizio** (esercizio azione penale) 
			- Si celebra direttamente il processo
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
	Esercizio della potestà statale tramite l'azione penale
	Dopo l'udienza preliminare, o in sua mancanza:
	- Atti preliminari al dibattimento
	- Adozione atti urgenti
	- Decisioni su istanze probatorie delle parti
	- Eventuale proscioglimento anticipato dell'imputato
- **Fase IV** (Giudizio)
	Formazione delle prove e decisione.
	- **Dibattimento**
		- Atti introduttivi al dibattimento
		- Apertura del dibattimento: **istruttoria dibattimentale**
		- **Discussione**
	- **Rilevanza dell'istruttoria dibattimentale**
		- Formazione, in contraddittorio, degli elementi necessari ai fini della decisione (prove): è il cuore del giudizio 
		- “Ingresso” nel giudizio di ulteriori prove: art. 507 c.p.p 

## Le prove
Sono **strumenti conoscitivi** del giudice sui fatti accaduti e sulle persone coinvolte, servono a **dimostrare** l'accadimento/non accadimento di un fatto ed a **fondare la decisione del giudice**.

Si distinguono in:
- **Mezzi di prova**
	- **Documenti** $\to$ rappresentazione di fatti/comportamenti compiuti e/o descritti da privati, tecnici o PA.
	- **Testimonianze** $\to$ dichiarazione su fatti vissuti o compiuti direttamente (diretta), o appresi da altri (indiretta o de relato)
	- **Esame/Controesame parti processuali** $\to$ dichiarazione su domande proposte dal proprio difensore/PM(esame), ovvero da un altro (controesame), a sostegno/confutazione dei reati contestati dall'imputato
	- **Confronto** $\to$ verifica tra dichiarazione contrastanti su fatti importanti
	- **Ricognizione** $\to$ riconoscimento di una persona
	- **Esperimento** $\to$ riproduzione di un fatto per verificare se e come è potuto accadere
	- **Perizia** $\to$ dichiarazione tecnica resa da un esperto con cognizioni tecniche o scientifiche.
	
	_Esame e controesame_: riguarda i periti delle parti ed il consulente del Giudice, al fine di far risaltare gli elementi tecnici a sostegno della tesi accusatoria/difensiva.
	_Esperimento_: di solito riguarda altri settori, è crescente il ricorso ad esperimenti nel settore informatico, specie quando occorre "ripristinare" un ambiente informatico, vera e propria _scena criminis_, risalente nel tempo. ^bd728d
- **Mezzi di ricerca della prova** : 
	Strumenti vengono disposti dal PM, delegando alla PG, o il giudice(GIP).
	Questi mezzi possono essere:
	- **Ispezione**
		Osservazione giudiziale immediata e può riguardare un individuo, un oggetto, o un luogo, può essere considerata come un **fotografia**.
	- **Perquisizione**
		Ricerca di eventuale corpo di reato, o delle cose al medesimo pertinenti, riguardano un individuo o un luogo.
	- **Sequestro**
		Acquisizione coatta di corpo reato a al medesimo pertinenti.
	- **Intercettazioni telefoniche**
	Questi mezzi sono attività pre-processuali, volte all'acquisizione diretta o indiretta della prova, ossia al reperimento del diretto mezzo di prova o, indirettamente, dalle sue fonti.
	**La ricerca preliminare delle fonti**:
	- **Individuano/assicurano**: al procedimento non prove, ma fonti di prova.
	- **Attività** cd. a sorpresa, per esse non è ammissibile una preventiva dialettica delle parti dinnanzi al giudice e non sono mai ripetibili

>[!note] 
>- Possono essereci mezzi di prova senza mezzi di ricerca della prova, ma **non il contrario**.
>- Corpo del reato $\to$ cosa su cui/con cui il reato è stato commesso
>- Corpo reato $\to$ da intendere in senso lato (es. chat)

## Ispezione
Consiste in un'attività volta alla **ricerca** e, in caso positivo, alla conseguenziale **acquisizione di tracce di reato o altri suoi effetti materiali** su persone, luoghi o cose (art. 244 c.p.p.).

Può essere di **3 specie**:
- **Personale**: riguarda un individuo e si distingue in:
	- *Ispezione corporale*
	- *Ispezione cadaverica*
- **Locale**: riguarda un luogo
- **Reale**: riguarda un oggetto (ad es. su sistemi informatici)

### Modalità, garanzie e forma
- **Modalità**: è un'attività volta all'**osservazione** di persone, luoghi o cose e all'accertamento di tracce o altri effetti materiali del reato (art. 244, comma 1 c.p.p.). Può essere effettuata:
	- Durante le **indagini preliminari** ad opera della **P.G.** (art. 354, comma 2 c.p.p.) o del **P.M.** (art. 364 c.p.p.)
	- Durante il **dibattimento** ad opera del **giudice**
- **Garanzie difensive**: in tutti i tipi di ispezione, il **difensore dell'inquisito** ha sempre e comunque il **diritto di assistere** (presenziare) ed ha **diritto al preavviso** per le ispezioni disposte dal giudice, **tranne nei casi di assoluta urgenza** (artt. 364 e 370 c.p.p.).
- **Forma**: l'**A.G.** provvede con **decreto motivato**, la cui copia va consegnata all'interessato solo nel caso in cui l'ispezione sia relativa a luoghi o cose (ad es. in caso di ispezioni su apparecchiature informatiche).
	- La **P.G.**, invece, quando procede di iniziativa non emette un separato provvedimento, ma questo è incorporato nello stesso **verbale di ispezione**.

### Ispezione nell'informatica forense
L'ispezione nel campo dell'informatica viene introdotta con la **L. 18 marzo 2008, n. 48** (che ha ratificato in Italia la **Convenzione di Budapest** del 23 novembre 2001 del Consiglio d'Europa), la quale ha allargato l'oggetto dei mezzi di ricerca della prova ai **“sistemi informatici o telematici”**.

- **Art. 244, comma 2 c.p.p.**: introduce la possibilità per l'autorità giudiziaria di disporre l'ispezione *«anche in relazione a sistemi informatici o telematici, adottando misure tecniche dirette ad assicurare la conservazione dei dati originali e la loro inalterabilità»*.
- **Best practices introdotte dalla L. n. 48/2008**: posto che l'attività ispettiva è diretta alla ricerca visiva tesa all'individuazione di tracce o effetti materiali del reato, la legge ha delineato una metodologia di base che miri a:
	1. Acquisire la prova **senza alterare o danneggiare** il dispositivo originale
	2. **Autenticare** il reperto e l'immagine (*bit stream image*) acquisita
	3. Garantire la **ripetibilità** dell'accertamento
	4. Svolgere un'**analisi senza modificazione** dei dati originari
	5. Mantenere la **massima imparzialità** nell'agire tecnico

#### Modalità operative: *dead* e *live* (art. 247, comma 1-bis c.p.p.)
- **Operazioni di tipo *dead*** (dispositivi rinvenuti in modalità *off*):
	- Nel caso di computer spento, gli inquirenti, qualora lo ritengano necessario, possono esaminarne preliminarmente il contenuto ed eventualmente procedere al sequestro dell'intero hard-disk o di alcune parti secondo le procedure previste.
	- Il rischio di alterabilità dei dati presenti è più basso rispetto al caso opposto, sempreché in via preliminare siano adottate le cautele previste dalle *best practices*.
- **Operazioni di tipo *live*** (dispositivi rinvenuti in modalità *on*):
	- La questione è più complessa se il dispositivo è acceso e collegato alla rete: la prescrizione dell'art. 247, comma 1-bis c.p.p. assume una rilevanza ancora più imprescindibile dato l'alto tasso di vulnerabilità del sistema dovuto alla sua dinamicità.
	- “Curiosare” all'interno di un sistema attivo è un'attività molto rischiosa e **sostanzialmente non ripetibile**. Ciò comporta il richiamo all'**art. 360 c.p.p.** (accertamenti urgenti), i quali tuttavia non sempre possono essere praticati:
		- sia per la natura stessa dell'istituto (tipico atto d'indagine a sorpresa);
		- sia per impossibilità legate al caso concreto (es. procedimento contro ignoti, quantità enorme di dati da acquisire, target rappresentato da Service Provider, istituti bancari, gestori di telefonia o casi in cui possano sorgere problemi sulla qualità del servizio reso dal soggetto interessato).

>[!note] Precisazioni dalle slide ([[L1_1 - Attori e accertamento nella procedura penale.pdf]])
>- Nella sezione generale sui mezzi di ricerca della prova (*slide 24*) questi vengono definiti attività «a sorpresa» e «mai ripetibili», mentre per l'ispezione (*slide 26-27*) sono previsti il diritto al preavviso del difensore (salvo assoluta urgenza) e *best practices* mirate alla ripetibilità dell'accertamento (fermo restando che l'analisi *live* della *slide 28* è definita sostanzialmente non ripetibile).
>- La *slide 28* (dedicata alle modalità dell'ispezione informatica) richiama l'**art. 247, comma 1-bis c.p.p.** (indicato nella *slide 31* per la perquisizione informatica) e nella nota finale fa riferimento al «soggetto interessato a perquisizione».
## Perquisizione
Attività **preordinata alla ricerca** e, in caso di esito positivo di questa, alla consequenziale **acquisizione mediante il sequestro** del corpo del reato ed in genere delle cose pertinenti al reato o persone imputate o evase (**art. 247 c.p.p.**).

### Modalità per fase processuale
- **Durante le indagini preliminari**:
	- La **P.G.** vi procede di **iniziativa** (in caso di **flagranza del reato** e di **evasione**, senza decreto del P.M.) ovvero per **delega del P.M.** in esecuzione di un suo decreto.
	- Vi procede pure il **P.M.**
- **In dibattimento**:
	- Provvede il **giudice**, eventualmente delegando la **P.G.**

### Forma e garanzie
- **Forma**: la perquisizione è disposta con **decreto motivato**.
- **Forme di garanzia**:
	- L'interessato ha diritto di farsi rappresentare/assistere da idonea persona di sua fiducia.
	- Il difensore ha sempre il diritto di assistere, ma **non ha diritto al preavviso** (trattandosi di **atto a sorpresa**).
	- Se disposto dall'Autorità Giudiziaria, il decreto di perquisizione ha forma scritta e copia va preventivamente consegnata all'interessato o eventuale congiunto.

### Classificazione
La perquisizione può essere suddivisa in base a:
- **Organo disponente**:
	- Disposta dall'**Autorità Giudiziaria con decreto motivato** (**art. 247 c.p.p.**)
	- **Compiuta** direttamente dal **P.M.** (**art. 365 c.p.p.**)
	- Compiuta dalla **Polizia Giudiziaria** per **delega del P.M.** (**artt. 352 e 370 c.p.p.**) o di **sua iniziativa compiuta direttamente** (**art. 352 c.p.p.**)
- **Modalità**:
	- **Personale** (**art. 249 c.p.p.**)
	- **Locale** (**art. 250 c.p.p.**)
	- **Informatica** (**art. 247, comma 1-bis c.p.p.**)

>[!note] Esito della perquisizione 
>Una perquisizione potrebbe anche non portare elementi utili, per:
>- assenza di elementi;
>- elementi raccolti ma **inutilizzabili** perché non sono state osservate le disposizioni di legge sulla sua acquisizione oppure perché in giudizio viene dimostrato il contrario di quanto perquisito.

## Sequestro
L'atto con cui si **acquisisce** (acquisizione coatta) il corpo di reato e le cose pertinenti al reato necessarie all'accertamento dei fatti (**art. 253 c.p.p.**), eseguito con **finalità tipicamente probatorie** ($\neq$ sequestro conservativo; $\neq$ sequestro preventivo).

### Tipologie di sequestro
Esistono **3 tipologie** di sequestro:
1. **Sequestro probatorio** (**artt. 253–263 c.p.p.**):
	- Ha una **durata necessariamente limitata nel tempo** (cessa con l'acquisizione della prova).
2. **Sequestro conservativo** (**artt. 316–320 c.p.p.**):
	- Finalità di prevenzione o cautela sostanziale.
3. **Sequestro preventivo** (**artt. 321–323 c.p.p.**):
	- Posto a garanzia patrimoniale dei crediti da reato.

### Modalità, soggetti legittimati e restituzione (sequestro probatorio)
- **Rapporto con la ricerca**: il sequestro può essere **conseguenziale alla ricerca** o **autonomo da questa**, a seconda che l'oggetto (*res*) da sequestrare necessiti o meno di essere rintracciato.
- **Soggetti legittimati a disporlo**:
	- **Giudice** procedente
	- **P.M.**
	- **Polizia Giudiziaria** (nei casi d'urgenza)
- **Modalità di adozione**:
	- Disposto dall'**A.G. con decreto**;
	- Oppure compiuto dalla **P.G. di sua iniziativa**, con successiva **convalida del P.M. con decreto**.
- **Restituzione**:
	- Disposta dal **P.M.** nelle indagini;
	- Disposta dal **Giudice** nella fase processuale.

### Sequestro di dati informatici
- **Art. 260 c.p.p.**: prevede la possibilità da parte delle autorità di assicurare le cose sequestrate anche attraverso l'**apposizione di sigilli di carattere elettronico o informatico**, idonei a indicare il vincolo imposto a fini di giustizia. Prevede inoltre la possibilità di effettuarne **copia**, che deve essere realizzata su adeguati supporti mediante procedura che assicuri **la conformità della copia all'originale e la sua immodificabilità**.
- **Art. 254bis c.p.p.** (introdotto dalla **L. n. 48 del 2008**): disciplina le modalità di acquisizione dei dati informatici presso **fornitori di servizi informatici, telematici o di telecomunicazioni**:
	- L'autorità giudiziaria, quando dispone il sequestro dei dati da questi detenuti (**compresi quelli di traffico o di ubicazione**), può stabilire, **per esigenze legate alla regolare fornitura dei medesimi servizi**, che la loro acquisizione avvenga mediante **copia** su adeguato supporto, con una procedura che assicuri la **conformità dei dati acquisiti a quelli originali** e la loro **immodificabilità**.
	- In questo caso è comunque **ordinato al fornitore dei servizi di conservare e proteggere adeguatamente i dati originali**.

## Intercettazioni
L'intercettazione è definita come la **captazione** occulta e contestuale di una **comunicazione o conversazione tra 2 o più soggetti** attuata da un **soggetto estraneo** alla stessa **mediante strumenti tecnici di percezione** tali da vanificare le cautele ordinariamente poste a protezione del suo carattere riservato (artt. 266 c.p.p. e ss.).

### Tipologia
- **Telefoniche** 
- **Ambientali**
- **Informatiche e telematiche**

### Modalità
- Atto a sorpresa
- Adottato dall'AG con **decreto motivato**

### Presupposti
- **Gravità del reato**
- **Gravi indizi di reato**

### Garanzie
- **Nel caso di urgenza,** il PM dispone l'intercettazione con decreto motivato che va comunicato immediatamente e non oltre le 24 ore al GIP, il quale deve decidere entro 48 ore se convalidarla o meno, di base la durata del decreto non **dura oltre i 15 giorni**, prorogato solo su decisione del giudice.

**Dopo le intercettazioni**
- **Entro 5 giorni** il PM deve **depositare i verbali, le registrazioni ed i decreti**.
- Scaduto il termine del deposito il GIP, su richiesta del PM o delle altri parti, dispone l'**acquisizione** delle intercettazioni indicate dalle parti e la **trascrizione** di esse in modalità di **perizia**
- Le **trascrizioni** vanno inserite nel **fascicolo del dibattimento**, verbali e registrazioni sono conservati presso l'ufficio del PM.

## Accertamenti tecnici
Sono **parentesi procedimentali** in cui sorge il **bisogno di un esperto** dotato di specifiche competenze scientifiche, tecniche o artistiche. Si collocano all'interno del procedimento penale e si sviluppano dall'avvio delle indagini preliminari fino alla discussione dibattimentale.

Questi accertamenti sono disposti dal **P.M.** o dal **Giudice** (anche su istanza delle parti) e risultano funzionali all'acquisizione di elementi di prova / prove, ovvero ad evitarne la dispersione.

Si classificano in tre grandi istituti:
1. **Accertamenti tecnici semplici/ripetibili (art. 359 c.p.p.)**
2. **Accertamenti tecnici non ripetibili (art. 360 c.p.p.)**
3. **Incidente probatorio (artt. 392 e ss. c.p.p.)**

---

### 1. Accertamenti tecnici semplici/ripetibili (art. 359 c.p.p.)
Il P.M. può nominare e avvalersi di consulenti tecnici quando deve procedere ad accertamenti, rilievi segnaletici, descrittivi o fotografici e a ogni altra operazione tecnica per cui sono necessarie specifiche competenze.

- **Dettato normativo (art. 359 c.p.p.)**:
	1. Il Pubblico Ministero, quando deve procedere ad accertamenti, rilievi segnaletici, descrittivi o fotografici e ad ogni altra operazione tecnica per cui sono necessarie specifiche competenze, può nominare e avvalersi di consulenti, i quali non possono rifiutare la loro opera.
	2. Il consulente può essere autorizzato dal Pubblico Ministero ad assistere a singoli atti di indagine.
- **Presupposti e svolgimento**:
	- **Nomina del P.M.** con formulazione del relativo **quesito**.
	- **Operazioni tecniche**: richiedono competenze specifiche (talvolta iscrizione ad albi professionali).
	- Il C.T. può farsi autorizzare ad assistere a singoli atti d'indagine.
	- **Incarico obbligatorio**: il consulente nominato non può rifiutare la propria opera, salvo cause di incompatibilità o astensione.
- **Caratteristiche e valore processuale**:
	- Sono atti **unilaterali** del P.M. e funzionali alle indagini preliminari.
	- Si svolgono **senza previo avviso ai difensori dell'indagato e della persona offesa** (non vi è contraddittorio preventivo).
	- **Valore probatorio**: gli esiti confluiscono nel fascicolo del P.M.; **non costituiscono prova per il dibattimento** (proprio perché l'atto è ripetibile e potrà essere riprodotto in contraddittorio dibattimentale tramite l'esame del consulente o perizia).

---

### 2. Accertamenti tecnici non ripetibili (art. 360 c.p.p.)
Riguardano rilievi, misurazioni o analisi su persone, luoghi o cose il cui stato è soggetto a modificazione, oppure quando l'accertamento stesso determina la modifica o la distruzione irreversibile del reperto (situazione frequentissima nell'informatica forense su sistemi *live* o memorie volatili).

- **Dettato normativo e garanzie difensive (art. 360 c.p.p.)**:
	1. Quando gli accertamenti riguardano persone, luoghi o cose il cui **stato è soggetto a modificazione**, il P.M. avvisa senza ritardo la persona sottoposta alle indagini, la persona offesa dal reato e i rispettivi difensori dell'**ora, del giorno e del luogo fissati per il conferimento dell'incarico** e della **facoltà di nominare consulenti tecnici**.
	2. I difensori e i consulenti tecnici eventualmente nominati hanno diritto di **assistere al conferimento dell'incarico**, di **partecipare agli accertamenti** e di formulare osservazioni e riserve.
	3. Prima del conferimento dell'incarico, la persona sottoposta ad indagini ha la facoltà di **formulare riserva di promuovere incidente probatorio**.
	4. Qualora l'indagato formuli tale riserva, il P.M. **dispone che non si proceda agli accertamenti**, a meno che questi, se differiti, **non possano più essere utilmente compiuti**.
	5. **Regime di inutilizzabilità**: se il P.M., malgrado l'espressa riserva formulata dall'indagato e fuori dal caso di indifferibilità/urgenza, dispone ugualmente gli accertamenti, **i risultati non possono essere utilizzati nel dibattimento**.
- **Presupposti**:
	- Nomina del P.M. e formulazione del **quesito** previo **avviso alle parti**.
	- **Comunicazione preventiva** di data, ora e luogo di conferimento e delle operazioni, con conseguente instaurazione del **contraddittorio tecnico**.
	- Incarico non rifiutabile salvo incompatibilità.
- **Caratteristiche e valore probatorio**:
	- Atto formalmente unilaterale del P.M. ma aperto alla partecipazione delle difese (contraddittorio anticipato).
	- È **alternativo all'incidente probatorio** (l'indagato può bloccare l'atto del P.M. chiedendo che sia il Giudice a gestire la perizia in incidente probatorio).
	- **Valore probatorio pieno**: data l'irripetibilità, il relativo verbale e la relazione tecnica sono destinati a confluire direttamente nel **fascicolo per il dibattimento** (art. 431 c.p.p.) e ad essere pienamente utilizzabili dal giudice per la decisione finale.

---

### 3. Incidente probatorio (artt. 392 e ss. c.p.p.)
L'incidente probatorio costituisce una vera e propria **anticipazione dell'istruzione dibattimentale** all'interno della fase delle indagini preliminari (o dell'udienza preliminare). Consente di formare la prova davanti al **G.I.P.**, nel pieno rispetto del contraddittorio tra le parti, prima del dibattimento.

- **Presupposti e casi di applicazione (art. 392 c.p.p.)**:
	- **Art. 392, comma 1, lett. f) c.p.p.**: il P.M. o la persona sottoposta ad indagini possono chiedere al G.I.P. che si proceda con **perizia** o **esperimento giudiziale** se la prova riguarda una persona, una cosa o un luogo il cui stato è **esposto a modificazione inevitabile**.
	- **Art. 392, comma 2 c.p.p.**: le parti possono altresì richiedere una perizia complessa che, se fosse disposta nel corso del dibattimento, **ne determinerebbe una sospensione superiore a 60 giorni** (es. complessa perizia informatica su architetture distribuite o ingenti moli di dati).
- **Procedimento e contraddittorio**:
	- Si instaura su **richiesta di parte** (P.M. o indagato; la persona offesa non può richiederlo direttamente, ma può chiedere al P.M. di promuoverlo).
	- Il **G.I.P.** decide con ordinanza accogliendo o rigettando la richiesta.
	- Si celebra in **camera di consiglio** con la partecipazione necessaria del P.M. e del difensore dell'indagato; il giudice nomina un **perito super partes**.
- **Valore probatorio e destinazione degli atti**:
	- La prova assunta in incidente probatorio ha la **medesima efficacia probatoria della prova formata in dibattimento**.
	- I verbali e la relazione peritale confluiscono direttamente nel **fascicolo per il dibattimento** (art. 431 c.p.p.) e sono pienamente utilizzabili dal collegio giudicante.

![[Pasted image 20261201173424.png]]

## La perizia
Effettuata durante la fase del **dibattimento**.
- **Art. 220 c.p.p.**
	1. La perizia è ammessa quando occorre svolgere indagini o acquisire dati o valutazioni che richiedono specifiche competenze.
	2. Salvo quanto previsti ai fine dell'esecuzione della pena o delle misura di sicurezza, non sono ammesse perizie per stabilire il carattere o la tendenza a delinquere del soggetto indagato

**Presupposti**:
- Conferita dal giudice
- Possono esserci modificazione di persona/cosa/luogo

**Caratteristiche**:
- Funzionali ad esigenze probatorie
- assume valore probatorio

La perizia come detto nelgi articoli **artt.220-233 cpp**, è un mezzo di prova che può essere disposto sia in dibattimento sia in siede incidente probatorio, ovvero che comporti l'esecuzione di accertamenti o prelievi su persona vivente.

**Oggetto**:
- Svolgimento di indagini che richiedono specifiche competenze
- Formulazione di giudizio o valutazione specifici
- Acquisizione di dati che presuppongono specifiche capacità

**Modalità**:
- Viene disposta con **ordinanza motivata** attraverso al quale la citazione del perito e la comparizione delle persone che dovranno essere sottoposte all'esame dal perito stesso
- Disposta la perizia, il PM e le parti private hanno la facoltà di nominare propri consulenti tecnici
- Dopo aver accertato le generalità del perito il **giudice** gli **chiede se si trova in una delle condizioni di incompatibilità**
- Si procede al **giuramento del perito**, dopo di questo il perito procede ai necessari accertamenti e risponde ai quesiti con parere raccolto nel verbale.
- L'attività del perito termina con la **perizia**, nella quale il tecnico racoglie i risultati della propria attività, la relazione deve essere depositata nella cancelleria del giudice, entro il termine indicato nel provvedimento di nomina.

**Adempiementi e poteri del perito**:
- Il perito può essere autorizzato a prendere visione degli atti prodotti da ambo le parti **soddisfando 2 condizioni**:
	1. Si deve trattare di **atti** che sono a disposizione del giudice che ha disposto la perizia
	2. Devono poter confluire nel fascicolo del dibattimento
- Può essere inoltre autorizzato ad assistere all'esame delle parti e all'assunzione di prove nonché a servirsi di ausiliari di sua fiducia per lo svolgimento di attività materiali non implicanti apprezzamenti e valutazion
