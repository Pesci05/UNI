# BUFFER OVERFLOW
Di solito viene considerato come un **semplice bug**, ma se viene sfruttata in un certo modo diventa una **vulnerabilità**.

Ci sono diversi tipi di buffer overflow, in base al tipo di memoria e al modo di allocazione:
- **Stack segment**
- Heap segment
- **Format string**: errore di formattazione che può consentire letture o scritture non previste; è una tipologia distinta dallo stack e dall'heap.

**BUFFER**: spazio contiguo di memoria contenente di solito, dati dello stesso tipo
**BUFFER OVERLFLOW**: riempire un array con un insieme di dati che supera la dimensione dell’array stesso
### STACK SEGMENT
La memoria viene allocata per ogni singolo processo in esecuzione, per memorizzare codice e dati.
Questo spazio è organizzato in aree principali, la cui disposizione dipende da sistema operativo e compilatore:
- **Stack** → Per variabili locali
- **Heap** → Per memoria dinamica
- **Data**
	- **.bss** → variabili globali non inizializzate
	- **.data** → variabili globali inizializzate
- **Code**

Noi prendereme in esame soprattutto lo **stack**, che è una sequenza di record di attivazione(uno per ogni chiamata a funzione).
La **struttura** e l’**organizzazione** dello stack dipendono dal SO e dai compilatori utilizzati.
Per esempio nei sistemi x86 lo stack cresce verso il basso.
Lo **stack pointer** punta alla prima locazione di memoria libera.

Ogni record di attivazione contiene:
- **Argomenti della funzione**
- **Variabili locali**
- **Copie dei registri** che devono essere ripristinare al termine dell’esecuzione
	- Indirizzo di ritorno
	- Previous frame pointer

L’**indirizzo di partenza** delle variabili locali è dato dal **Base Pointer**.

![[Pasted image 20261216224300.png]]

# Contromisure ad attacchi di tipo stack-overflow
Le **contromisure** che sono implementate a **livello di sistema** sono:
- **Address space layout randomization**
	- Gli indirizzi iniziali di heap, stack e del codice delle librerie in memoria sono ran- domizzati ad ogni esecuzione del binario
- **Control-flow Enforcement technology**
	- Difese a livello architettura hardware per la forzatura del corretto funzionamento del programma a tempo di esecuzione

**Contromisure a livello binario**:
- Non executable stack(NX)
	Toglie i permessi di esecuzione, a tutto quello che viene inettato all'interno dello stack, però a quasta soluzione esiste un **bypass**, che consiste di sfruttare il codice già presente nel binario per **modificare il flusso** delle operazioni, queste non sono vulnerabilità ma **tecniche di evasione**.
- Position-Indipendent Executable
	Eseguibili a prescindre dalla loro posizione in memoria, però richiedono il supporto del SO per **randomizzare la memoria**, impedendo attacchi basati sulla conoscenza dell’offset del codice eseguibile in memoria. 
	**Efficace contro ROP**
	Anche in questa soluzione il **bypass** è **possibile**, ma devono essere **presenti dei prerequisiti:**
	- Il **codice** deve permettere di **ottenere gli indirizzi di memoria in runtime** ← **format string vulnerabilities**
	- Il **binario** deve permettere il **calcolo dell’offset della memoria in maniera statica** ← **ebugger o altri tool di analisi binaria**
	- Si deve riuscire a **calcolare gli indirizzi a runtime** ← **pwntools o altri CTF frame- work tools simili**	
- Stack canaries
	**Permette di monitorare i buffer overlow**.
	Il bypass è fattibile se è possibile **leggere** lo **stack** o se ci sono funzione che permettono di leakare i dati inseriti nello stack.
	In caso in cui il programma invochi una fork() è possibile cercare di forzare il canary sul figlio osservando eventuali crash per trovare il canary.
- FORTIFY_SOURCE
	Macro di compilazione per sopperire alle mancanze del programmatore, rimpiazzando le **funzioni insicure** con le relative controparti che **implementano un controllo dei limiti dei buffer**.
	Nel caso l’attaccante provi a copiare più buffer, il programma viene terminato.
- Relocatable Read-Only
	Si basa sulle tabelle:
	- **Global Offset Table(GOT)**
		Tabella di lookup utilizzata per risolvere dinamicamente, i simboli presenti nel binario, che contiene la **PLT**.
		Contiene diversi dati utilizzati in diverse parti del programma, per questo deve essere **allocata ad un indirizzo statico noto.**
	- **Procedure Linkage Table(PLT)**
		Tabella che contiene i riferimenti alle funzioni di librerie condivise esterne.
		Deve essere in una **posizione fissa**, generalmente in offset rispetto alla sezione .text 
	
	Un programma quando deve caricare un libreria non lo fa **completamente**, ma la carica in modalità **lazy binding**, cioè carica solo le funzioni che vengono chiamate all'iterno del programma. Per lazy binding la GOT deve essere **scrivibile in runtime**.
	
	- **Relocatable Read Only** → È un metodo che permette di evitare la **sovrascrittura** in tempo di esecuzione della GOT, così da permettere l’esecuzione di codice arbitrario, essendo che la sua locazione in memoria è predefinito.
	  Per prevenire questa eventualità la **RELRO** forza il linker a risolvere tutte le funzioni all’inizio dell’esecuzione, per poi rendere a GOT read-only.
	  La RELRO può essere:
		- **Parziale**
			La parte non PLT della GOT viene impostata **Read Only**, e spostata prima della sezione dei dati scrivibili, mentre la parte PLT rimane RW.
			**Qualsiasi tentativo di modificare i dati presenti nella GOT casua crash**, solo se non riguarda simboli esterni.
		- **Completa**
		  **Tutta la GOT viene popolata, impostata a RO** a spostata prima della sezione dei dati scrivibili. **Qualsiasi tentativo di modifica causa crash**
	
- Verificabili sul binario tramite i comandi

## Laboratorio Phoenix

Le slide usano la macchina virtuale **Phoenix** per mostrare in un ambiente didattico come un buffer overflow possa alterare dati o flusso di esecuzione. La macchina è intenzionalmente vulnerabile: i risultati del laboratorio non descrivono il comportamento predefinito dei sistemi moderni.

Le sfide sono organizzate per tema: overflow su stack, format string, overflow su heap, ordinamento dei byte e prove finali. I livelli illustrano una progressione concettuale:

- **Stack Zero e Stack One**: un input oltre la capacità del buffer può modificare una variabile adiacente; Stack One mostra inoltre che l'ordine dei byte dipende dall'endianness.
- **Stack Three e Stack Four**: l'overflow può raggiungere un puntatore a funzione o l'indirizzo di ritorno, alterando il flusso del programma.
- **Stack Five**: le slide mostrano l'esecuzione di shellcode e discutono come layout della memoria, indirizzi e variabili d'ambiente influenzino l'esperimento.

Le contromisure illustrate in precedenza — ASLR, NX, PIE, canary, FORTIFY_SOURCE e RELRO — rendono questi passaggi più difficili o impediscono alcune condizioni necessarie; vanno considerate insieme e non come garanzia assoluta.
## Riferimento alle slide

- [[Cyber security/slide/Attacchi e vunerabilità/6_PrivilegeEscalation_pt2.pdf]]
