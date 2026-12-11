La crittografia è **sempre stata utilizzata**, anche stroicamente, come esempio id cifratura storica si può prendere il **cifrario di Cesare**, utilizzato durante l'impero romano.
 Viene definita come **arte** e **scuienza** della scrittura segreta.

La crittografia si è **evoluta** con l' **evoluzione dei sistemi di comunicazine**:
- 1700-1800 → **telegrafo** → la gente cimune iniza a comunicare


Lo scopo della crittografia è quello di **proteggere messaggi** su un canale condiviso.
![[Pasted image 20261211105220.png]]

I messaggi ai giorni d’oggi devono **garantire**:
- **Riservatezza**
- **Integrità**
- **Disponibilità**
La crittografia però non risolve tutti i problemi, uno di questi è un attacco DoS.

# Cifratura simmetrica
## One-time Pad
(**OTP**)
- **XOR  tra chiave e messaggio in chiaro**
- **lunghezza della chiave = lunghezza del messaggio**
- **la chiave è interamente casuale** (nel caso **reale pseudo-randomica**)
![[Pasted image 20261211105733.png]]
- **Segretezza perfetta**
- **Chiave lunga almeno quanto il messaggio**

>[!warning] OTP non è sempre utilizzabile

## Sicurezza computazionale
- Uno cschema di cifratura deve essere **pratico**
	- chiavi “corte” 
	- nota la chiave, cifratura e decifratura devono essere efficienti
- Gli schemi di sicurezza computazionale si possono rompere
	- La sicurezza degli schemi pratici si basa sulla difficoltà computazionale di romperli
	- Con tempo e risorse limitati, rompere lo schema è irrealizzabile

### Come si rompe
- **Nuove scoperte**
	- Molti schemi sono stati rotti (pubblicamente) anni dopo la loro introduzione
	- Controllare sempre le raccomandazioni aggiornate
	- lasciare il lavoro agli esperti
- **Indebolire il sistema di cifratura**
	- backdoor
	- parametri abbastanza deboli o “particolari”
	- implementazioni deboli

### Livello di sicurezza
Il livello di sicurezza viene definito dal **numero di parametri**/**lunghezza** della chiave.
- Nei cifrari **simmetrici** moderni la lunghezza della chiave definisce il livello di sicurezza
- Negli schemi **asimmetrici** è più complicato: dipende dal problema matematico sottostante

## Cifrari a flusso
**Molto simile** a OTP.
Questa cifratura utilizza una **chiave corta** e una **nonce**, che viene utilizzato una sola volta, per poi essere cambiata.

Chave e nonce formano il **seme**, di un generatore pseudocasuale.
![[Pasted image 20261211111129.png]]

Il nonce viene utilizzato perché:


I cifrari a blocchi, **cifrano** i dati un **blocco alla volta**:
- dimensione del blocco parametro importante di questo tipo di cifratura

>[!warning] Il cifrario a blocchi **non è uno schema di cifratura**

### Modalità operative
- Con una **modalità operativa** si **costruisce uno schema di cifratura simmetrica** a partire dal cifrario a blocchi
- Esistono molte modalità operative:
	- **CBC**
	- **CTR**
	- **GCM**
- Alcune modalità **trasformano un cifrario a blocchi in un cifrario a flusso**
- Alcune modalità autenticano anche i dati

### ECB
(**insicura**)
![[Pasted image 20261211111959.png]]


### CBC
![[Pasted image 20261211112021.png]]
- Ogni **blocco cifrato dipende da tutti i blocchi precedenti.**
- In **decifratura** si applica il **cifrario inverso** e poi lo **XOR con il blocco cifrato** precedente

### CTR
(**Counter**)
![[Pasted image 20261211112210.png]]
- Il cifrario a blocchi genera un flusso di chiave: CTR trasforma un cifrario a blocchi in un cifrario a flusso
- Stesse regole del cifrario a flusso: ==mai usare più volte il **SEED(seme)**==

# HASH
- Sono protocolli per rilevare modifiche ai dati.
- Usa un’unica funizione
	- caloca_digest(dati) → digest
- Lunghezza del digest è **esmpre fissa**, definita dal **livello di sicurezza**.

## Integrità
L’integrità dei dati viene definita da:
- Rilevare modifiche fatte da un avversario che conosce l’algoritmo di integrità
- Si consideri $H(m_{1})\to digest$
- Non deve ssere possibile avere **2 messaggi diversi** che hanno **2 digest uguali**
- resistenza alla seconda controimmagine

## Hashing per password
Nel caso le **password** vengano **salvate in chiaro**, chi le ruba può trivare pù di milioni di password al secondo.

- **Sale**
	Valore casuale per ogni utente, memorizzato in **chiaro** accanto all’hash.
	Viene memorizzato ( login,s,H(s,pwd) ) 
- **Funzione lente**
	Progettate apposta per costare tempo e memoria

## Codici di autenticazione dei messaggi (MAC)
Un **MAC** è costituito da una sola funzione.
$$
MAC(chiave,messaggio) \to tag
$$
Permette di verificare se il messaggio è stato **generato** da **un utente specifico**.
>[!warning]
>Il MAC è **diverso** da hash, 
>- MAC utilizza una chiave segreta
>- Invece hash non ha bisogno di nessuna chiave

-------
# Crittografia assimetrica
I protocolli più noti basati sulla crittografia asimmetrica:
- scambio di chiavi tra due parti 
- firma digitale 
- cifratura asimmetrica 
- scambio di chiavi autenticate

## Protocolli di scambio di chiave
In realtà non si parte dalla cifratura, ma dai protocolli di scambio delle chiavi.
2 utenti non hanno una chiave condivisa, ma vogliono comunicare su un canale insicuro.

Un protocollo di scambio delle chiavi permette loro di ottenere una chiave condivisa:
- su un canale insicuro
- senza l’aiuto di terze parti

### Funzioni trapdoor
Queste funzioni sono problemi matematici, che si costruiscono in modo tale che.
- chi **conosce il segreto calcola facilmente anche l’inversa** → difficolta **polinomiale**
- chi **non lo conosce non riesce a calcolarla** → difficolta **esponenziale**

## Firma digitale
$$
firma(sk,messaggio) \to \sigma(firma) \\
verifica(pk,messaggio,\sigma) \to \{vero,falso\}
$$
Una firma digitale **non è falsificabile**, a meno che nn si sappia la chiave segreta.
- senza un **sk**(secret key), non si può craeare un messaggio con firma digitale

Chiunque può verificare il messaggio tramite un **pk**(Public key), però l’utente deve conoscere quella chiave.

Quindi grazie a quella chiave si può garantire il **non ripudio**:
- essendo che la chiave segreta è conosciuta solo da quell’utente, chiunque può verificare che un certo utente abbia firmato quel messaggio
- L’utente non può negare di aver firmato quei dati.

![[Pasted image 20261211122233.png]]

La cirttografia assimetrica, introduce il concetto di **coppia di chiavi**, formata da:
- chiave pubblica
- chiave segreta
Ogni coppia viene associata ad un unico utente:
- la chiave segreta è **unica** e **appartiene** ad un unico utente.
![[Pasted image 20261211122500.png]]

# Infrastruttura a chiave pubblica
Ogni partecipante usa una coppia di chiavi:
- **Cifratura**
	- chaive segreta → per decifrare
	- chiave pubblica → perché gli altri possano cifrare per voi
- **Firma**
	- chiave segreta → per firmare
	- chiave pubblica → perché gli altri possano verificare i vostri messaggi

La PKI definisce come distribuire in modo sicuro le chiavi pubbliche attraverso terze parti fidate.

Le coppie di chiavi utilizzano **metadati**.

La PKI, si basa sui **certificati**.
![[Pasted image 20261211123111.png]]

