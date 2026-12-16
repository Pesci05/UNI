# PRIVILEGE ESCALATION
Nei sistemi UNIX può capitare che un processo debba eseguire con privilegi elevati (tipicamente `root`), ad esempio per leggere/modificare `/etc/shadow`, interagire con periferiche (`/dev/sda`) o inviare datagrammi tramite *raw socket*.

>[!note]
>- Eseguibile su un file → si può eseguire
>- Eseguibile su una cartella → si può aprire


## ELEVAZIONE DEI PRIVILEGI: MANUALE VS AUTOMATICA
Esistono due modalità per eseguire un comando da superuser:
- **Elevazione manuale**: l'utente si identifica prima come amministratore e poi esegue il comando.
```bash
user@localhost ~ % su -
Password:
root@localhost ~ # passwd bros
```

>[!warning]
>**Problemi**: diffusione delle credenziali privilegiate (rischio per la [[03_Principi_e_Architetture_di_Sicurezza#PRINCIPI FONDAMENTALI|Triade CIA]]) e scomodità d'uso.
>- **Elevazione automatica**: l'utente esegue direttamente il comando e il SO eleva i privilegi all'utente opportuno (spesso `root`).

```bash
user@localhost ~ % passwd bros
```

>[!warning]
>- Nei sistemi UNIX moderni è la modalità usata per i programmi di sistema, ma va gestita rispettando il [[03_Principi_e_Architetture_di_Sicurezza#PRINCIPIO DEL MINIMO PRIVILEGIO|Principio del Minimo Privilegio]].

Un sistema operativo UNIX è **organizzato in gurppi e utenti**.
- **Utente**
	Può essere automatizzato o umano, ed è fornito di un **username** e un **User ID**
- **Gruppo**
	Astrazione di un insieme di utenti.
	È formato da:
	- **groupname** (stringa) ed un **Group ID** (intero)
	- Un utente → più gruppi
	- Più utenti → un gruppo

## PERMESSI UNIX, SETUID E SETGID
In UNIX "tutto è un file" e i permessi sono divisi in tre terne (`rwx`) per **Creatore (u)**, **Gruppo (g)** e **Altri (o)**:
- **Rappresentazione ottale**: `Read = 4`, `Write = 2`, `eXecute = 1` (es. `rwxrwxr-x` = `775` / `0775`).
- **Bit speciali SETUID e SETGID**:
	- **SETUID** (ottale `4`, simbolico `s` sui permessi utente):
		Se disattivato UID = User ID di chi ha lanciato il comando.
		Se attivo, l'UID effettivo è quello del **proprietario del file**.
	- **SETGID** (ottale `2`, simbolico `s` sui permessi gruppo): 
		Se disattivato, il GID effettivo resta quello primario dell'utente che ha lanciato il comando.
		Se attivo, il GID effettivo è quello del **gruppo proprietario del file**.
	- Nell'output di `ls -l` appaiono con la `s` (evidenziati in rosso per SETUID, giallo per SETGID).

```bash
# Individuazione sistematica di file SETUID/SETGID
find / -perm -6000 2>/dev/null
# Oppure singolarmente: -perm -4000 (SETUID) o -perm -2000 (SETGID)

# Impostazione SETUID / SETGID root
chown root binario && chmod u+s binario
chgrp root binario && chmod g+s binario
```

### CREDENZIALI DI UN PROCESSO (REALE, EFFETTIVO, SALVATO)
A partire da UNIX System V, il descrittore di un processo memorizza **tre coppie** di credenziali (User ID e Group ID):

- **REALE**
	- User ID reale → UID di chi ha lanciato il comando
	- Group ID reale → GID primario di chi ha lanciato il comando
- **EFFETTIVO**
	Se **SETUID e SETGID disattivati**:
	- User ID effettivo → UID di chi ha lanciato il comando
	- Group ID effettivo → GID primario di chi ha lanciato il comando
	Se **SETUID = 1**:
	- User ID effettivo → UID del proprietario del file
	Se **SETGID = 1**:
	- Group ID effettivo → GID del gruppo proprietario del file
>[!note]
>- **SETUID/SETGID = 0, Reale = Effettivo**
>- **SETUID/SETGID = 1, File = Effettivo**
- **SALVATE**
	Contengono una copia della coppia delle credenziali Effettive

| **Tipologia** | **Significato** |
| :--- | :--- |
| **Reale (RUID / RGID)** | ID di chi ha lanciato il comando |
| **Effettivo (EUID / EGID)** | ID usato per il controllo dei permessi; se `SETUID/SETGID = 1`, assume l'ID del file (`File = Effettivo`) |
| **Salvato (SUID / SGID)** | Copia delle credenziali effettive all'avvio del processo, usata per il ripristino |

Per verificare gli ID di un processo in esecuzione:
```bash
ps -p $(pgrep -n passwd) -o ruid,rgid,euid,egid
```

## DEBOLEZZE DELL'ELEVAZIONE AUTOMATICA E MITIGAZIONI
Un processo SETUID/SETGID `root` ottiene **pieni poteri** e li mantiene per **tutta la durata dell'esecuzione** ([[5_PrivilegeEscalation_pt1.pdf#page=26|5_PrivilegeEscalation_pt1, pagina 26]]). Da sola non è una vulnerabilità, ma unita ad altri bug può avere conseguenze devastanti come:
- Esecuzione automatica con diritti elevati
- Elevazione per la durata dell’esecuzione è considerata una **vera e propria debolezza**
- Il **conferimento** dei **poteri di root** è un’altra **debolezza**

>[!note]
>In se non sono vulnerabilità, se il programma è scritto bene, ma se l’elevazione è unita insieme ad altri bug, questo può essere una minaccia per la sicurezza.

Le **mitigazioni** principali sono:
1. **Abbassamento e ripristino dei privilegi** (*privilege drop* / *privilege restore*): abbassare i privilegi a quelli dell'utente reale quando non servono operazioni critiche e ripristinarli solo quando necessario ([[5_PrivilegeEscalation_pt1.pdf#page=31|5_PrivilegeEscalation_pt1, pagina 31]]).
2. **Destrutturazione dei diritti di `root`** tramite **capabilities** (`man 7 capabilities`), dividendo i poteri di `root` in capacità granulari.

### GESTIONE DEI PRIVILEGI IN C (API DI SISTEMA)
- **Recupero ID**: `getuid()` (reale), `geteuid()` (effettivo), `getresuid(&ruid, &euid, &suid)` (tutti e tre).
- **Abbassamento permanente** (non più ripristinabile a `root`):
```c
setuid(getuid());          // Imposta RUID, EUID e SUID a uid (se privilegiato)
setresuid(uid, uid, uid);  // Equivalente esplicito su Linux (LSB/POSIX)
```
- **Abbassamento temporaneo e ripristino**:
	- `seteuid(uid)` modifica **solo** l'EUID (lascia intatti RUID e SUID, ma il SUID resta "opaco" all'utente).
	- `setresuid(u, e, s)` permette controllo completo su tutti e tre gli ID (`-1` lascia invariato il campo):
```c
uid_t uid = getuid();
uid_t priv_uid = geteuid(); // Salvo EUID iniziale (es. 0 = root)

/* Abbassamento temporaneo */
setresuid(-1, uid, -1);     // Equivalente a seteuid(uid)

/* Ripristino temporaneo */
setresuid(-1, priv_uid, -1);
```
*(Per il bit SETGID si applicano le stesse logiche sostituendo `u` con `g`, es. `setresgid()`).*

## INIBIZIONE DEL MECCANISMO SETUID/SETGID
Per impedire l'esecuzione di shell o programmi con pieni poteri di `root`:
- **Opzione di mount `nosuid`**: alcuni file system (es. virtuali o temporanei) sono montati con `nosuid`, inibendo SETUID/SETGID (`mount | grep nosuid`).
- **Abbassamento privilegi di BASH**: shell moderne come `bash` ignorano i bit SETUID/SETGID abbassando automaticamente EUID/EGID all'utente invocante (a meno di non usare esplicitamente l'opzione `bash -p` in *privilege mode* su un binario già reso SETUID `root` dall'amministratore).
- **Tracciamento di processi**: debugger (`gdb`) e tracciatori (`strace`, `ltrace`, `ptrace`) non possono agganciarsi a processi con privilegi superiori, e un processo avviato sotto tracciamento non può elevare i propri privilegi tramite SETUID/SETGID.
- **Linguaggi di scripting dinamici**: i bit SETUID/SETGID sugli script vengono ignorati (bisognerebbe rendere SETUID `root` l'interprete stesso, pratica estremamente pericolosa).

---
