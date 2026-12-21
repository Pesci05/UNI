# Ingegneria software embedded

> Nota derivata da [[Informatica industriale]] — macro-argomento: **SOLID per embedded, Design Patterns, State Pattern, HAL (Proxy & Adapter), CLEAN Architecture**.
>
> **Riferimento slide:** [[04 - Engineering embedded software.pdf]]

---

## Obiettivo e tre pilastri

Scrivere codice **"properly"** significa renderlo **scalabile, manutenibile e robusto** (lavoro da ingegnere, non solo da coder). Il modulo si appoggia su tre pilastri:

1. **SOLID programming** *(non nato per embedded)*
2. **Design patterns** *(non nato per embedded, adattato)*
3. **CLEAN code architecture**

---

## SOLID programming (adattato all'embedded)

Nato da OOP, in sistemi embedded **3 pilastri diventano critici**; gli altri due restano validi ma meno immediati in C puro:

| Principio | Domanda guida | Significato in embedded (C/C++) |
| :--- | :--- | :--- |
| **1. Single Responsibility (SRP)** | *"Cosa metto in questo modulo?"* | Un modulo (file `.c` + `.h`) ha **una sola** ragion d'essere / funzionalità. *Pro:* sai sempre dove modificare. *Contro:* più file/moduli. |
| **2. Open/Closed (OCP)** | *"Come estendo il codice?"* | Entità aperte all'estensione ma chiuse alla modifica (aggiungere comportamento senza toccare codice già testato). *In C:* non sempre immediato. |
| **3. Liskov Substitution (LSP)** | *"Quando e cosa ereditare?"* | Ogni sottotipo/modulo derivato deve poter sostituire il padre senza alterarne il comportamento (es. rettangolo vs quadrato). |
| **4. Interface Segregation (ISP)** | *"Quando creo un'interfaccia?"* | Ogni funzionalità espone un'**interfaccia stretta** (`.h` minimale); molte interfacce piccole sono meglio di una enorme. Il client non dipende da metodi che non usa. *Nota:* l'interfaccia è un **contratto** su cui costruire test automatici. |
| **5. Dependency Inversion (DIP)** | *"Come evito di impazzire con le dipendenze?"* | Moduli high-level **non dipendono** da low-level; entrambi dipendono da **astrazioni** (interfacce `.h`). Si creano wrapper attorno alle dipendenze e si iniettano in **un unico modulo** (*composition root* / `Makefile`). |

> In embedded, per tradurre i principi OOP:
> - **class** $\rightarrow$ **modulo** (`.c` + `.h`)
> - **interface** $\rightarrow$ **header file** (`.h`)

### DIP in pratica: Library-like vs Framework-like (Mocking HAL)

- **Approccio Library-like (da evitare):** `FSM.c` include direttamente la libreria di terze parti (`GPIO.h` / `GPIO.a`). Dipendenza rigida dall'hardware.
- **Approccio Framework-like (Inversion of Control + Dependency Injection):**
  - `HAL.h` definisce il contratto (es. `void toggle_led(int led_id, bool onoff);`).
  - `FSM.c` include solo `HAL.h` (non sa nulla dell'HW).
  - `HAL.c` (reale) **o** `HAL-mock.c` (per test su PC, es. `cout << "Turning on led " << led_id`) implementano `HAL.h`.
  - È il `Makefile` / `main.c` a scegliere quale implementazione collegare.

> **Esempio motivazionale slide (Moore FSM + LED):** macchina di Moore che riconosce il linguaggio $L$ (numero pari di `a`, poi zero o più `b`, terminato da `c`) e accende un LED su GPIO diverso per stato: **Blu** (`GPIO 0`), **Rosso/errore** (`GPIO 1`), **Giallo** (`GPIO 2`), **Verde** (`GPIO 3`).

---

## Design Patterns in embedded

Nati con la *Gang of Four (GoF)* — *"Elements of Reusable Object-Oriented Software"*.

### Cosa **danno**
- **Vocabolario condiviso** tra sviluppatori
- Risolvono problemi ricorrenti **prima** che diventino debiti tecnici
- Base per **scelte di design documentate e difendibili**

### Cosa **NON danno**
- Soluzione **esatta** per ogni progetto (vanno adattati)
- Soluzione completa e automatica a qualsiasi problema di design

### Ti **forzano** a
1. Tradurre il **dominio** in codice (*ubiquitous language* / decomposizione)
2. Decidere **granularità** degli oggetti/moduli
3. Definire chiaramente **interfacce (`.h`)** e **implementazioni (`.c`/`.cpp`)**
4. Scrivere codice **riutilizzabile** e testabile (delegazione, *loose coupling*)

### Code smells (errori di design comuni)
- Dichiarazione esplicita e rigida di oggetti/moduli e chiamate dirette per operazioni high-level
- Forti dipendenze da piattaforme HW/SW specifiche
- Moduli che dipendono da dettagli interni di altri moduli (*tight coupling*)
- Uso sistematico dell'ereditarietà invece della composizione/delegazione

### Tassonomia (incompleta)

| Categoria | Pattern principali | Evidenziati nel corso |
| :--- | :--- | :--- |
| **Creational** | Factory, Singleton, Builder, Prototype | — |
| **Structural** | Bridge, Composite, Façade, Decorator, Flyweight | **Adapter**, **Proxy / HAL** |
| **Behavioral** | Chain of Responsibility, Command, Iterator, Interpreter, Mediator, Memento, Observer, Strategy, Visitor | **State** |
| **Architetturale** | — | **CLEAN Architecture** |

### Struttura di un pattern (GoF)
1. **Nomi, scopi, alias**
2. **Motivazione** (problema reale)
3. **Applicabilità** (quando usarlo e quando no)
4. **Struttura** (diagramma classi/oggetti)
5. **Partecipanti** + **Collaborazioni**
6. **Implementazione** (code snippets, trade-off)
7. **Esempi noti**, **pattern correlati**, **effetti collaterali**

---

## State Pattern — Implementare FSM pulite

> **Nota:** le FSM **non** sono un design pattern, ma esistono pattern (come lo *State Pattern*) che aiutano a implementarle in modo scalabile.

**Tipo:** Behavioral pattern (noto anche come *Object State*).

**Serve** per permettere ad un'entità di cambiare il proprio comportamento rispetto al suo **stato interno**.

**Problema:** `switch`/`if` annidati per gestire stati $\rightarrow$ codice illeggibile, fragile, difficile da estendere.

**Soluzione:**
- **Un modulo per stato** (es. `State_Idle.c`, `State_Running.c`, `State_Error.c`, oppure `S0`, `S1`, `S2`, `S3`, `ERR`)
- Ogni modulo implementa le **azioni** di quello stato (`on_entry`, `on_event`, `on_exit`, oppure `mfn()`)
- **Context** (oggetto macchina / `FSM` / `TCPConnection`) delega allo stato corrente
- Transizioni = cambio puntatore a stato

```text
  [ Context / FSM ] ----uses----> <<interface>> State
    - state: State                  + handle() / mfn()
    + request()                            ^
                                           |
                       +-------------------+-------------------+
                       |                   |                   |
                   [ State0 ]          [ State1 ]          [ StateN ]
```

**Vantaggi:**
- `main` / loop principale **ordinato** (solo `currentState->handle(event)`)
- **Struttura progetto elegante**, aperto a nuovi stati (**OCP**) e rispetto di **SRP** (lo stato è distinto dalla FSM)
- Testabilità: ogni stato testabile in isolamento

> **Altri esempi slide:** connessione TCP (`TCPConnection` con stati `TCPEstablished`, `TCPListen`, `TCPClosed`).  
> **Riferimento:** classico GoF *State Pattern*; in embedded spesso senza allocazione dinamica (stati `static const`).

---

## HAL — Hardware Abstraction Layer

> **Scopo:** separare **logicamente** software da hardware $\rightarrow$ **stesso codice applicativo** su piattaforme diverse.

### La sfida dell'embedded
- Dispositivi HW tipicamente **memory-mapped** (si lavora con registri, bit, maschere)
- Gestione esplicita della memoria (`malloc`/`free`)
- Ogni periferica ha il proprio protocollo: serve convertire comandi di basso livello (*"setta un bit"*) in operazioni di alto livello (*"attiva il braccio robotico"*).

> **Esempio motivazionale slide (F1/10 / Roboracer):** il controller motore (**VESC**) parla **PWM via Serial**, mentre il sistema di guida ROS2 parla **Ackermann** (`float speed, steering`). Servono un **Proxy** e un **Adapter** per tradurre protocolli e formati dati.

### Architettura a due livelli

```text
┌─────────────────────┐
│   Application       │  ← usa solo interfacce astratte (API)
├─────────────────────┤
│   HAL Interface     │  ← .h puri: init(), read(), write(), config()
│   (Proxy)           │     tipi opachi, nessuna dipendenza HW
├─────────────────────┤
│   HAL Implementation│  ← una per piattaforma (STM32, ESP32, Linux, …)
│   (Adapter)         │     mappa API → register map / driver vendor
└─────────────────────┘
```

| Componente | Tipo | Ruolo |
| :--- | :--- | :--- |
| **Proxy** (in HAL Interface) | Structural | Espone **API neutre** (`init()`, `disable()`, `configure()`, `access()`, `marshal_data()`/`unmarshal_data()`); definisce struct opachi (`typedef struct I2C_Handle I2C_Handle;`, `void *deviceAddr`); inoltra chiamate all'adapter |
| **Adapter** (in HAL Impl) | Structural | Implementa API per **specifico HW** adattando il formato dati (o sinc vs asinc): mappa `i2c_write()` $\rightarrow$ `HAL_I2C_Master_Transmit()` (STM32) o `Wire.write()` (Arduino) |

### Trade-off e attenzioni dell'Adapter
- Più **interfacce piccole** (ISP) sono preferibili a una sola enorme (es. separare `HAL-led.h` da `HAL-debug.h`).
- Gestire la **concorrenza** (lock, sezioni critiche) e la comunicazione HW$\rightarrow$app tramite interrupt/callback.
- La conversione di formato dati può introdurre **latenza/ritardi** (aspetto critico in real-time embedded).

### Vantaggi concreti
- **Portabilità**: cambiare MCU = riscrivere solo adapter, non app
- **Testabilità**: mock dell'interfaccia HAL $\rightarrow$ unit test su host (Linux)
- **Disaccoppiamento**: app non include header vendor (`stm32f4xx_hal.h`)

> **Riferimento slide:** ![[Pasted image 20261109152041.png]]

---

## CLEAN Code Architecture (Onion Architecture)

Pattern **architetturale** formalizzato da *"Uncle Bob"* (Robert C. Martin, 2011) per costruire software scalabile, testabile e manutenibile.
- **Compromesso:** introduce un **overhead di sviluppo di ~15–20%**, ripagato nei progetti medio-grandi.

### I 4 livelli concentrici

![[Pasted image 20261221161757.png]]

| Livello | Contenuto | Regola chiave |
| :--- | :--- | :--- |
| **1. Entities** | Modello dati del dominio (campi + operazioni base `get`/`set`) | Non dipendono da **nulla**; tutto il resto dipende da loro. |
| **2. Use Cases** | Logica applicativa derivata dai requisiti | Orchestrano le Entities; comunicano con l'esterno tramite **input/output port** (interfacce). |
| **3. Interface Adapters** | Controller, Presenter, HAL/Adapter | Traducono i dati tra formato Use Cases e formato esterno. |
| **4. Frameworks & Drivers** | DB, UI, Web, librerie vendor, hardware | Dipendenze esterne isolate e facilmente sostituibili tramite **Dependency Inversion**. |

---

## Riferimenti bibliografici

- Gamma et al., *Design Patterns – Elements of Reusable Object-Oriented Software*, Addison Wesley
- B. P. Douglass, *Design Patterns for Embedded Systems in C*, Newnes
- M. Fowler, *Refactoring: Improving the Design of Existing Code*, Addison-Wesley
- [Clean Architecture — Uncle Bob](https://blog.cleancoder.com/uncle-bob/2011/11/22/Clean-Architecture.html)
- [Refactoring Guru](https://refactoring.guru/)

---

## Collegamenti
- [[Informatica industriale]] — Indice generale
- [[Automi e macchine a stati finiti]] — Teoria FSM (Mealy/Moore) alla base dello State Pattern
- [[Concorrenza e sincronizzazione]] — Primitive per task/ISR in embedded (mutex, semafori)
- [[PLC e automazione industriale]] — Embedded reale in automazione (PLC = embedded specializzato)
