- Le trasmissioni in chiaro possono essere intercettate → necessità di **crittografare il messaggio**
- Le trasmissioni possono essere intercettate e sostituite → necessità di garantire la **conformità** del messaggio

# Protocolli principali
## HTTPS
È un protocollo del **tutto differente** da HTTP, questo protocollo utilizza la porta 443, la port 80 (quella di HTTP), viene utilizzata **solo per reindirizzare** su HTTPS.

la **S** in HTTPS indica che i dati tra client e server, utilizza **TLS**.
TLS è uno **schema ibrido**:

A lato server va installlato un certificato emesso da una CA.
- Può essere gratuito e automatico
- La durata del certificato non è motlo elevata.

Se il **server non viene verificato** da una CA verifixara dai client, significa che i client per proseguire alla comunicazione dovranno accettare il **rischio di MitM**.

Il client non deve per forza essere autenticato.

HTTP **resta del tutto stateless**, ma TLS sotto di lui **è stateful**:
- Client e server devono manenere le **chiavi di sessione** per tutta la sessione
- TLS comleta l’handshake in **un solo giro**
- A livello HTTP il concetto di sessione viene emulato dai **cookies**

Browser e sistema operativo contengono i certificati di CA note.

Una volta instaurata una connessione sicura, le interazioni sono **protette da**:
- **IP spoofing**
- **Masquerading**
Ogni record è cifrato e autenticato con la chiave di sessione, quindi un pacchetto falso o modificato viene scartato.

## SSH
Protocollo utilizzato per l’accesso remoto ad un host, stabilendo un tunnel cifrato tra un client e un server SSH.

1. Instaurazione d una connessione tra gli host
	2 host devono **creare un canale di comunicazione sicuro**, prima dell’autenticazione dell’utente.
	In questa fase **non ci deve essere** alcuna informazione del’utente.
	Ogni host genera una **coppia di chiavi**(pubblica/privata).
	**Utilizza uno scambio di chiavi Diffie-Hellman**.
2. Autenticazione dell’utente al server
	Una volta il canale sicuro è stato instaurato, il server deve verificare le credenziali del client.
	Metodi di autenticazione:
	- Nome utente e password
	- **Chiave utente** → generata da un comando
```bash
	ssh-keygen -t ed25519
```
3. 
4. 

# Firewall
Dispositivo di sicurezza che si **interpone tra 2 reti diverse** per controllare e limitare il traffico.
Il **firewall** deve essere l’**unico punto di contatto tra la rete interna e la rete esterna**.
Solo il traffico non vietato o limitatto deve passare attraverso il firewall.

Ogni fire deve avere delle **policy**, che definiscono il traffico da limitare e quale no.

Esistono diverse policy le quali sono:
- Negazione implicita
	Solo il 
- Accesso implicito
	Solo il traffico esplicitamente vietato viene bloccato dal firewall. Tutto il trafficonon vietato esplicitamente può attraversare il firewall.
	- **Garantisce la massima usabilità**
	- **È più facile da gestire**
	- **Espone la rete a rischi**
>[!note]
>Favorisce l’**usabilità** alla **sicurezza**	

## Tassonomia dei firewall
- **Livello di esecuzione**
- **Ambito di azione**
- **Realizzazione**

## Funzionalità dei firewall
- **Packet filter**
	Firewall di rete, che gestisce la commutazione dal livello più alto a quallo più basso dello stack ISO/OSI.
	
	**Bloccano o lasciano passare il traffico** che attraversa il firewall definendo i protocolli, possono **selezionare** **porte e indirizzi IP** da bloccare o no.
	
	Il packet filter può essere:
	- **Static packet filter**
	- **Stateful packet filter**
	
- **Application gateway**
	Composti da un insieme di firewall che esaminano il contenuto dei pacchetti a livello applicativo.
	**Proxy**: applicazione di rete che agisce da intermediario tra client e server.
	Esistono 2 tipi di proxy:
	- 
	- 
	**Vantaggio**
	Consente di analizzare **tutta** la comunicazione, analizzando completamente il protocollo.
	**Svantaggi**:
	- Però è **meno performante del packet filtering**
	
- **Next Generation Firewall**(**NGFW**)
	Anch se a livello commerciale viene venduta come un altra tipologia di firewall






