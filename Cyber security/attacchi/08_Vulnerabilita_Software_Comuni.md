## Vulnerabilità più frequenti
Tra le classi di errore considerate nelle slide ci sono:
- **Mediazione Incompleta**
- **tempo di controllo/utilizzo**
- **Code injection**
La vulnerabilità trasversale è la **validazione dell'input** mancante o incompleta:
- **mancante**
- **incompleta**

## MEDIAZIONE INCOMPLETA
La mediazione è incompleta quando il programma non controlla correttamente i dati che usa per prendere una decisione o compiere un'operazione critica. Un utente può modificare dati intermedi che l'applicazione considera affidabili, ad esempio un parametro nella URL o un file temporaneo scritto in una cartella condivisa.

### Contromisure
- **Correggere** gli errori: validare i dati lato server prima, durante e dopo l'operazione. Il server non può distinguere un valore arrivato da un form da un parametro URL modificato dall'utente.
- **Prevenire** l'esposizione: limitare l'input a valori ammessi e progettare l'applicazione in modo da non rendere modificabili dall'utente dati intermedi o informazioni sensibili.

## Time Of Check - Time Of Use
Il **Time of Check to Time of Use (TOCTOU)** è una corsa critica causata da un problema di sincronizzazione tra controllo e uso di una risorsa. È tipica dei sistemi multiutente e multitasking, in cui un altro processo può cambiare lo stato tra le due operazioni.

Questo tipo di problemi possono essere causati:
- Un'operazione sensibile è consentita solo se una condizione è vera (per esempio, l'utente ha il permesso di scrivere un file).
- Il programma verifica la condizione.
- Prima dell'operazione, lo stato cambia e la condizione non è più vera; il programma usa comunque il risultato del controllo precedente.
![[Pasted image 20261216003236.png|556]]

### Contromisure
- Utilizzare **transazioni atomiche** (quando possibile)
- Ristrutturare la logica del programma in modo da renderlo non vulnerabile a corse critiche
![[Pasted image 20261216004623.png|435]]

### Esempi di TOCTOU nelle slide

- **Pagina web**: un utente ottiene il permesso di modificare una pagina; un amministratore la blocca prima che la modifica venga applicata, ma l'applicazione usa ancora l'autorizzazione già verificata.
- **File**: tra il controllo dei permessi e l'apertura del file, un collegamento simbolico può far puntare il nome controllato a un file diverso. Il programma finisce così per operare su una risorsa non autorizzata.

La contromisura preferibile è rendere il controllo e l'operazione atomici, quando possibile. In alternativa si ristruttura la logica in modo da non riutilizzare uno stato che può cambiare tra verifica e uso.
## CODE INJECTION
Tecnica per **iniettare** codice in un'applicazione sfruttando la mancata o incompleta validazione dell'input.

Le tecniche possono essere classificate in base al bersaglio dell'iniezione (**locale** o **globale**) e alla tecnologia dell'applicazione. Le slide usano come esempio un guestbook che salva i messaggi in un file poi interpretato dal server: se l'input viene trattato come comando, un messaggio può provocare operazioni non previste.

La causa comune è la confusione tra **dati** e **codice**, insieme a controlli insufficienti sugli input. Gli obiettivi possono includere lettura di informazioni, modifica delle pagine web, escalation dei privilegi, installazione di malware o furto di sessioni.

**Contromisure**:
- Validare lato server tutti gli input esterni: contenuto, tipo e dimensione; non fare affidamento sui soli controlli del client.
- Evitare di concatenare input non fidato a comandi o codice interpretato; preferire interfacce che mantengono separati dati e istruzioni.
- Ridurre i dati intermedi modificabili dall'utente e non esporre informazioni sensibili non necessarie.

SQL injection e Cross-Site Scripting (XSS) sono citati nelle slide come ulteriori classi di vulnerabilità applicative; richiedono controlli specifici alla tecnologia coinvolta.

## Riferimento alle slide

- [[Cyber security/slide/Attacchi e vunerabilità/6_PrivilegeEscalation_pt2.pdf]]
