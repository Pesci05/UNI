---
title: Automi e Macchine a Stati Finiti
tags:
  - informatica-industriale
  - automi
  - fsm
  - sistemi-embedded
  - architetture
aliases:
  - Automi e macchine a stati finiti
  - FSM
---

# Automi e Macchine a Stati Finiti

> [!info] Contesto accademico — Corso di Informatica Industriale
> Questa dispensa analizza i modelli formali per la specifica, la modellazione e il controllo di **sistemi embedded industriali** e **sistemi ciberfisici (CPS)**.  
> Vengono trattate la dicotomia tra controllo continuo e discreto, la gerarchia computazionale delle macchine di calcolo (dalle reti combinatorie fino alla Macchina di Von Neumann), i modelli operativi di **Mealy** e **Moore**, le strategie di gestione temporale degli eventi (polling sincrono vs. interrupt asincroni con architettura Top-Half/Bottom-Half) e il funzionamento dello scheduler dell'OS con le primitive di rilascio CPU (`yield`, `sleep`, `syscall`).
>
> **Riferimento principale:** [[02 - Automata and machines.pdf]]

---

## 1. Sistemi Embedded Industriali (Industrial Embedded Systems)

Nei contesti industriali, un **sistema embedded** ha il compito primario di interfacciarsi in tempo reale con un processo o impianto fisico (*plant*). Le due funzioni cardine sono:
- **Monitoraggio (Monitoring):** Acquisizione e campionamento continuo o periodico delle proprietà fisiche dell'impianto (temperatura, pressione, posizione angolare, velocità, tensione) per mezzo di **sensori**.
- **Controllo (Control):** Elaborazione dei dati acquisiti mediante algoritmi di controllo dedicati e conseguente emissione di comandi verso il processo fisico mediante **attuatori** (motori elettrici, valvole proporzionali, relè, inverter).

Nel dominio temporale, il controllo industriale può essere strutturato secondo due paradigmi fondamentali:
1. **Controllo Continuo nel tempo:** Le variabili di processo e le grandezze di comando sono funzioni continue della variabile temporale $t$.
2. **Controllo Discreto nel tempo:** L'azione di controllo viene valutata e applicata a intervalli o istanti temporali discreti, regolati da eventi o frequenze di campionamento fisse.

```
       +---------------------------------------------+
       |             Processo Fisico (Plant)         |
       +---------------------------------------------+
              |                               ^
     Grandezze fisiche                 Comandi fisici
              v                               |
        [ SENSORI ]                     [ ATTUATORI ]
              |                               ^
       Segnali di ingresso             Segnali di uscita
              v                               |
       +---------------------------------------------+
       |         Sistema Embedded di Controllo       |
       |             F: { S, I } -> { O }            |
       +---------------------------------------------+
```

---

## 2. Formulazione del Controllo Industriale (Industrial Control)

Dal punto di vista analitico, una legge di controllo generica può essere formalizzata come una funzione $F$:
$$
F: \{S, I\} \to \{O\}
$$
dove:
- $S$ rappresenta lo **spazio degli stati** interni del sistema (la memoria storica).
- $I$ rappresenta l'insieme dei segnali o simboli di **ingresso** (*Input*).
- $O$ rappresenta l'insieme delle azioni o segnali di **uscita** (*Output*).

La questione ingegneristica discriminante è: *quando e come viene calcolata la funzione $F$?*

### Controllo Continuo
- Le proprietà fisiche del processo e le risposte degli attuatori evolvono in modo continuo nel tempo.
- La funzione di controllo $F(t)$ è definita e differenziabile su tutto il continuo temporale $t \in \mathbb{R}$.
- Storicamente realizzato mediante sistemi analogici, regolatori operazionali (PID analogici) e circuiti a logica combinatoria pura.

### Controllo Discreto
- Il calcolo dell'azione di controllo $F$ avviene unicamente a istanti temporali prefissati (campionamento periodico) oppure su occorrenza di specifici **eventi** (*Event-Driven*, ad esempio scadenze di timeout o ricezione di un interrupt hardware).
- È il paradigma proprio dei sistemi digitali, dei microcontrollori industriali e delle logiche sequenziali programmabili.

> [!example] Caso di studio applicativo: L'ascensore come Macchina a Stati Finiti
> Si consideri il sistema di controllo di un ascensore, tipico esempio di controllo discreto reattivo ad eventi multipli:
> 1. Inizialmente il sistema risiede in uno stato di riposo (**Idle**).
> 2. L'utente preme il pulsante di chiamata al piano (evento `press_button`) $\to$ la cabina apre le porte.
> 3. L'utente entra e seleziona il piano desiderato (evento `select_floor`) $\to$ il sistema comanda la chiusura delle porte.
> 4. La cabina transita verso il piano di destinazione (con anello di controllo di velocità per accelerazione, crociera e frenata dolce).
> 5. Al raggiungimento del piano (sensore di prossimità `reach_floor`) $\to$ la cabina si arresta e comanda l'apertura delle porte.
> 6. Trascorsi $X$ secondi di inattività (evento di timer `timeout`) $\to$ le porte si richiudono automaticamente e il sistema si riporta in stato di Idle.
> 
> L'intero ciclo dinamico è governato in modo deterministico da una **Macchina a Stati Finiti (FSM)**.  
> *Riferimento slide:* [[02 - Automata and machines.pdf#page=5|02 - Automata and machines, pagina 5]]

---

## 3. Automi a Stati Finiti (FSA - Finite State Automata)

Un automa a stati finiti possiede una struttura matematica rigida e viene convenzionalmente rappresentato mediante un grafo orientato (*State Transition Diagram*), in cui i nodi identificano gli stati interni e gli archi orientati indicano le transizioni ammissibili.

![[Pasted image 20261219150810.png]]

### Definizione Formale di FSA
Un automa a stati finiti (riconoscitore) è formalmente definito come una quintupla:
$$
\mathcal{A} = \langle S, V, s_0, S_f, t \rangle
$$
- $S$: Insieme finito e non vuoto degli **stati** ($S \neq \emptyset$).
- $V$: **Alfabeto** di ingresso (insieme finito di simboli o eventi discreti).
- $s_0 \in S$: **Stato iniziale** da cui ha sempre inizio l'elaborazione.
- $S_f \subseteq S$: Insieme degli **stati finali** (o di accettazione).
- $t: S \times V \to S$: **Funzione di transizione di stato** (*State Transition Function*, indicata anche come $sfn$ o $\delta$), che assegna a ogni coppia (stato corrente, simbolo d'ingresso) il corrispondente stato di arrivo:
$$
t(s_x, v) = s_y \quad \Longleftrightarrow \quad s_x \xrightarrow{v} s_y
$$

### Relazione di Raggiungibilità
Dati due stati $s_x, s_y \in S$, diciamo che lo stato $s_y$ è **raggiungibile** da $s_x$ ($s_x \rightsquigarrow s_y$) se e solo se esiste una sequenza finita di transizioni valide governate da $t$ che partendo da $s_x$ conduce a $s_y$.

---

## 4. Linguaggi Formali e Riconoscimento di Stringhe

Dato un alfabeto $V$ (insieme finito di simboli), definiamo con la chiusura di Kleene $V^*$ l'insieme di tutte le possibili parole (stringhe finite) componibili utilizzando i simboli di $V$:
$$
V^* = \{\varepsilon, v, w, \dots\}
$$
dove:
- $\varepsilon$ rappresenta la **parola vuota** (stringa di lunghezza nulla, contenente zero simboli).
- Ogni parola $w \in V^*$ può essere associata a una sequenza temporale di ingressi o a combinazioni di segnali nei sistemi di controllo.

Un **linguaggio formale** $L$ definito sull'alfabeto $V$ è un qualunque sottoinsieme di $V^*$:
$$
L \subseteq V^*
$$
Un automa $\mathcal{A}$ **riconosce** (o accetta) una parola $w \in V^*$ se, consumando sequenzialmente i simboli di $w$ a partire dallo stato iniziale $s_0$, la macchina termina l'elaborazione in uno stato appartenente all'insieme degli stati finali $S_f$. Il linguaggio accettato dall'automa è indicato con $L(\mathcal{A})$.

### Esempio Pratico delle Slide (Slide 6-8)
**Problema:** Progettare l'automa che riconosce il linguaggio $L$ definito su $V = \{a, b, c\}$:
> *"Identificare sequenze contenenti un numero pari di '$a$' (inclusa la sequenza con zero '$a$'), seguite da zero, una o più '$b$', e terminate obbligatoriamente dal simbolo '$c$'."*

- **Parole appartenenti a $L$:**
  - $c \in L$ (0 lettere '$a$' $\to 0$ è pari, 0 lettere '$b$', termina con '$c$')
  - $aac \in L$ (2 lettere '$a$' $\to$ pari, 0 lettere '$b$', termina con '$c$')
  - $aabbc \in L$ (2 lettere '$a$', 2 lettere '$b$', termina con '$c$')
  - $bbbc \in L$ (0 lettere '$a$', 3 lettere '$b$', termina con '$c$')
  - $aaaac \in L$ (4 lettere '$a$', 0 lettere '$b$', termina con '$c$')
- **Parole non appartenenti a $L$:**
  - $ac \notin L$ (1 sola '$a$' $\to$ numero dispari)
  - $abbabbbc \notin L$ (una '$a$' compare dopo che sono già state lette delle '$b$')
  - $aabb \notin L$ (manca il terminatore '$c$')

### Analisi degli Stati dell'Automa
Facendo riferimento al diagramma di stato:
- **$S_0$ (Stato Iniziale):** Condizione di parità delle '$a$' verificata (0 o numero pari di '$a$'); nessuna lettera '$b$' ancora consumata.
- **$S_2$:** Rilevato un numero dispari di '$a$'. L'arrivo di una successiva '$a$' riporta la macchina nello stato $S_0$ ($S_2 \xrightarrow{a} S_0$), ripristinando la parità.
- **$S_3$:** Letta almeno una lettera '$b$'. Con ulteriori ingressi '$b$', la macchina cicla su sé stessa ($S_3 \xrightarrow{b} S_3$).
- **$S_1$ (Stato Finale, $S_f = \{S_1\}$):** Raggiunto unicamente leggendo il carattere di chiusura '$c$' dallo stato $S_0$ ($S_0 \xrightarrow{c} S_1$) oppure dallo stato $S_3$ ($S_3 \xrightarrow{c} S_1$).

> [!warning] Il Ruolo dello Stato Pozzo (Default Error State)
> Nei diagrammi formali su carta, lo **stato di errore** è sovente lasciato *implicito*: qualsiasi transizione non esplicitata (es. leggere un simbolo '$b$' o '$c$' mentre ci si trova nello stato $S_2$, oppure leggere qualsiasi simbolo dopo essere giunti nello stato finale $S_1$) porta implicitamente a una condizione di fallimento (stato pozzo non accettante).  
> Nello sviluppo di software industriale, invece, **la gestione degli errori deve essere tassativamente esplicita**: ogni input non valido deve essere intercettato (ad esempio tramite un ramo `default` negli switch di controllo o una transizione a uno stato di `FAULT`), prevenendo blocchi o comportamenti indefiniti.  
> *Riferimento slide:* [[02 - Automata and machines.pdf#page=9|02 - Automata and machines, pagina 9]]

---

## 5. Gerarchia delle Macchine di Calcolo

La teoria dei sistemi e la teoria della computazione classificano le macchine in base alla loro potenza espressiva e alla capacità della loro memoria interna.

```
       +---------------------------------------------+
       |             Macchina di Turing              | Memoria illimitata
       |       < A, S, mfn, sfn, dfn > (Nastro)      | (Read/Write bidirezionale)
       +---------------------------------------------+
                              ^
                              |
       +---------------------------------------------+
       |          FSM con Stack (PDA)                | Memoria a Stack (LIFO)
       |          < I, O, A, S, mfn, sfn >           | (Illimitata in profondità)
       +---------------------------------------------+
                              ^
                              |
       +---------------------------------------------+
       |          Finite State Machine (FSM)         | Memoria Finita
       |            < I, O, S, mfn, sfn >            | (Rappresentata dagli stati S)
       +---------------------------------------------+
                              ^
                              |
       +---------------------------------------------+
       |          Macchina Combinatoria Base         | Nessuna Memoria
       |                < I, O, mfn >                | (Stateless)
       +---------------------------------------------+
```

### 1. Macchina Combinatoria Base (Combinatorial Machine)
- **Modello formale:**
  $$
  \mathcal{M}_{\text{comb}} = \langle I, O, mfn \rangle
  $$
  - $I$: Insieme finito dei simboli di ingresso.
  - $O$: Insieme finito dei simboli di uscita.
  - $mfn: I \to O$: Funzione della macchina (*machine function*).
- **Proprietà:** È una macchina **completamente priva di memoria (stateless)**. L'uscita in un dato istante dipende unicamente ed esclusivamente dalla configurazione degli ingressi applicati nel medesimo istante.
- **Esempio:** Una porta logica elementare (es. AND logico a due ingressi):
  $$I = \{0, 1\} \times \{0, 1\}, \quad O = \{0, 1\}$$
  
| $In_1$ | $In_2$ | $Out$ ($mfn$) |
| :----: | :----: | :-----------: |
|   0    |   0    |       0       |
|   0    |   1    |       0       |
|   1    |   0    |       0       |
|   1    |   1    |       1       |


- **Limiti applicativi:** Idonea per controlli continui istantanei, ma inadeguata per processi in cui l'azione di controllo deve dipendere dalla storia pregressa del sistema. Per modellare comportamenti complessi senza memoria, occorrerebbe mappare a priori ogni singola combinazione temporale possibile.

![[Pasted image 20261219152406.png]]

---

### 2. Macchina a Stati Finiti (Finite State Machine - FSM)
- **Modello formale:**
  $$
  \mathcal{M}_{\text{FSM}} = \langle I, O, S, mfn, sfn \rangle
  $$
  - $I$: Insieme finito dei simboli di ingresso.
  - $O$: Insieme finito dei simboli di uscita.
  - $S$: Insieme finito di stati interni ($s_0 \in S$ stato iniziale).
  - $sfn: I \times S \to S$: Funzione di transizione di stato (*State Function*).
  - $mfn: I \times S \to O$ (oppure $S \to O$): Funzione delle uscite (*Machine Function*).
- **Proprietà:** Dispone di una **memoria interna finita**, concretizzata dallo stato corrente in cui la macchina risiede. Permette di memorizzare l'evoluzione storica del processo, ma con un limite intrinseco: il numero massimo di configurazioni memorizzabili è rigorosamente vincolato dalla cardinalità finita di $|S|$.

---

### 3. Macchina a Stati Finiti con Stack (Push-Down Automata - PDA)
- **Modello formale:**
  $$
  \mathcal{M}_{\text{PDA}} = \langle I, O, A, S, mfn, sfn \rangle
  $$
  - $A$: Alfabeto finito dei simboli dello **stack** (pila LIFO).
  - $sfn: I \times S \times A \to S$: Funzione di stato condizionata dal simbolo in cima alla pila.
  - $mfn: I \times S \times A \to O$: Funzione di uscita.
- **Proprietà:** Estende la FSM affiancandole una memoria ausiliaria gestita con politica **LIFO (Last In, First Out)**. La profondità dello stack è potenzialmente illimitata, consentendo di riconoscere grammatiche *context-free* (es. parentesi bilanciate, linguaggi di programmazione, parser sintattici quali GNU Bison/Yacc), pur mantenendo la limitazione che l'accesso alla memoria può avvenire esclusivamente dall'elemento in cima alla pila (*top*).

---

### 4. Macchina di Turing (Turing Machine - TM)
- **Modello formale:**
  $$
  \mathcal{M}_{\text{TM}} = \langle A, S, mfn, sfn, dfn \rangle
  $$
  - $A$: Alfabeto finito dei simboli ammissibili sul nastro (inclusi ingressi, uscite e il simbolo speciale blank).
  - $S$: Insieme finito degli stati interni (incluso lo stato speciale di terminazione `HALT`).
  - $mfn: A \times S \to A$: Funzione di scrittura sul nastro (*Machine Function*).
  - $sfn: A \times S \to S$: Funzione di transizione di stato interno (*State Function*).
  - $dfn: A \times S \to \{\text{Left}, \text{Right}, \text{None}\}$: Funzione di spostamento della testina di lettura/scrittura (*Direction Function*).
- **Proprietà:** È dotata di **memoria illimitata e ad accesso bidirezionale** (rappresentata da un nastro bidirezionale potenzialmente infinito). Le operazioni elementari eseguibili dalla testina a ogni passo sono:
  1. Leggere il simbolo sul nastro alla posizione corrente.
  2. Scrivere un nuovo simbolo sul nastro tramite $mfn$.
  3. Cambiare lo stato interno della macchina tramite $sfn$.
  4. Spostare la testina di lettura/scrittura di una cella verso sinistra, verso destra, o mantenerla ferma tramite $dfn$.

![[Pasted image 20261219153326.png|482]]

> [!info] Tesi di Church-Turing (Church-Turing Thesis)
> *"Una qualunque funzione sui numeri naturali può essere calcolata mediante un metodo effettivo (algoritmo) se e solo se è computabile da una Macchina di Turing."*  
> Questo principio stabilisce il limite teorico invalicabile di ciò che è computabile da qualsiasi calcolatore digitale esistente o concepibile.  
> *Riferimento slide:* [[02 - Automata and machines.pdf#page=12|02 - Automata and machines, pagina 12]]

---

## 6. Dalla Universal Turing Machine alla Macchina di Von Neumann

### La Macchina di Turing Universale (UTM)
Nella Macchina di Turing classica, l'algoritmo di risoluzione è cablato all'interno della definizione stessa della macchina $M$ (nelle sue tabelle $mfn, sfn, dfn$); il nastro contiene unicamente i dati di input e ospita i risultati di output. Per eseguire un algoritmo differente, è necessario costruire una macchina fisicamente diversa.

**L'intuizione fondamentale di Alan Turing:**  
Cosa accade se codifichiamo **anche le istruzioni del programma direttamente sul nastro**, accanto ai dati?
Si ottiene una macchina **programmabile general-purpose**: la **Universal Turing Machine (UTM)**. Una singola macchina hardware $U$ è in grado di simulare il comportamento di qualsiasi macchina specifica $M$, leggendone la descrizione memorizzata sul nastro.

Il ciclo operativo della UTM prefigura il moderno ciclo CPU:
$$
\text{Fetch Instructions} \;\longrightarrow\; \text{Decode \& Execute} \;\longrightarrow\; \text{Write-back}
$$

**Quali sono i limiti intrinseci dell'UTM rispetto alla realtà fisica?**
1. Il **nastro infinito** è un'astrazione matematica fisicamente impossibile da realizzare nel mondo reale.
2. L'UTM è un sistema chiuso: **manca la modellazione dell'interazione con l'ambiente esterno**. Non contempla meccanismi di ingresso/uscita in tempo reale.

---

### La Macchina di Von Neumann (The Von Neumann Machine)
Per rendere fisicamente costruibile il modello concettuale dell'UTM, è indispensabile formalizzare l'interazione con il mondo circostante: il sottosistema di **Input/Output (I/O)**. Dispositivi come sensori, attuatori, tastiere, memorie di massa secondarie (hard disk, SSD) rientrano tutti nella categoria dell'I/O.
![[Pasted image 20261219214450.png|617]]

L'architettura di Von Neumann definisce un calcolatore fisico concreto fondato su:
- **Memoria unificata:** Istruzioni di programma e strutture dati condividono lo stesso spazio di indirizzamento e lo stesso bus di sistema.
- **Unità Centrale di Elaborazione (CPU):** Composta dalla Control Unit (CU) per il prelievo (*fetch*) e la decodifica delle istruzioni, e dall'Arithmetic Logic Unit (ALU) per i calcoli.
- **Sottosistema di I/O:** Interfacce dedicate al dialogo bidirezionale con l'ambiente circostante.
---

## 7. Generazione delle Uscite nelle FSM: Modelli di Mealy e Moore

Fino a questo punto abbiamo trattato gli automi principalmente come *riconoscitori di linguaggi* (emissione implicita di un verdetto di accettazione o rifiuto). Tuttavia, nei sistemi embedded industriali, le macchine a stati finiti devono operare come **generatori di comandi per il controllo del processo**.

Esistono due modelli canonici per associare la generazione delle uscite alle transizioni e agli stati:

### 1. Macchina di Mealy
Nel modello di Mealy, **l'emissione dell'uscita avviene durante l'attraversamento di un arco di transizione**.
$$
\mathcal{M}_{\text{Mealy}} = \langle I, O, S, mfn, sfn \rangle
$$
- $sfn: I \times S \to S$ (funzione di transizione di stato)
- $mfn: I \times S \to O$ (funzione di uscita)

L'uscita prodotta dipende congiuntamente dallo **stato corrente** e dal **simbolo di ingresso attuale**:
$$
out = mfn(s_{\text{corrente}}, in)
$$
Nel diagramma a grafo, l'uscita viene etichettata direttamente sopra l'arco:  
$$\text{Arco: } in / out \quad (\text{es. } in_1 / out_A)$$
![[Pasted image 20261219214901.png]]

---

### 2. Macchina di Moore
Nel modello di Moore, **l'emissione dell'uscita è intrinsecamente legata allo stato interno in cui la macchina risiede**.
$$
\mathcal{M}_{\text{Moore}} = \langle I, O, S, mfn, sfn \rangle
$$
- $sfn: I \times S \to S$ (funzione di transizione di stato)
- $mfn: S \to O$ (funzione di uscita)

L'uscita prodotta dipende **soltanto dallo stato corrente**, indipendentemente da quale specifico ingresso abbia generato la transizione verso quello stato:
$$
out = mfn(s_{\text{corrente}})
$$
Nel diagramma a grafo, l'uscita viene indicata all'interno del nodo dello stato:  
$$\text{Nodo: } S_i / out_i \quad (\text{es. } S_0 / out_0)$$

![[Pasted image 20261219215012.png]]

---

### Confronto Architetturale ed Ingegneristico: Mealy vs Moore

```
      MODELLO DI MEALY                       MODELLO DI MOORE
    (Uscita su transizione)                 (Uscita sullo stato)

       in / out                                      in
  (S0) ----------> (S1)                     (S0/out0) --------> (S1/out1)
```

| Proprietà Analitica                  | Macchina di Mealy                                                                                                          | Macchina di Moore                                                                                                                         |
| :----------------------------------- | :------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| **Dipendenza dell'uscita**           | Dipende da **Stato corrente E Ingresso** ($I \times S \to O$)                                                              | Dipende **esclusivamente dallo Stato** ($S \to O$)                                                                                        |
| **Collocazione grafica**             | Sugli archi di transizione ($in / out$)                                                                                    | All'interno dei nodi di stato ($S_i / out_i$)                                                                                             |
| **Numero di stati ($s$)**            | **Inferiore o uguale:** consente di differenziare le uscite variando l'input senza dover moltiplicare gli stati.           | **Maggiore:** se per lo stesso stato logico servono uscite diverse in base all'input, è obbligatorio sdoppiare lo stato in nodi distinti. |
| **Reattività temporale**             | **Asincrona e immediata:** l'uscita cambia non appena varia l'ingresso, senza attendere il fronte di clock/transizione.    | **Sincrona:** l'uscita si aggiorna solo al momento dell'ingresso effettivo nel nuovo stato.                                               |
| **Stabilità del segnale (Glitches)** | **Vulnerabile ai disturbi:** transitori o rumore elettrico sugli ingressi possono propagarsi istantaneamente sulle uscite. | **Elevata immunità ai disturbi:** l'uscita rimane stabile per tutta la durata della permanenza nello stato.                               |
| **Equivalenza teorica**              | **Computazionalmente equivalente** (qualsiasi Mealy può essere convertita in una Moore equivalente e viceversa).           | **Computazionalmente equivalente** (trasformabile in Mealy).                                                                              |

> [!warning] Attenzione all'equivalenza topologica
> Sebbene ogni macchina di Mealy ammetta una macchina di Moore equivalente (e viceversa), **due macchine che presentano la medesima topologia di stati ma una con uscite di Mealy e l'altra con uscite di Moore NON sono equivalenti**. La conversione formale da Mealy a Moore richiede tipicamente l'introduzione di stati aggiuntivi per isolare le uscite.  
> *Riferimento slide:* [[02 - Automata and machines.pdf#page=20|02 - Automata and machines, pagine 20-21]]

---

### Implementazione Software di una FSM: Tabelle di Transizione e Codice C++

Nello sviluppo di sistemi industriali embedded, le FSM possono essere realizzate tramite costrutti condizionali (`switch-case`) oppure mediante **tabelle di transizione (Lookup Tables / matrici di transizione)**. La soluzione a tabella è preferita nelle applicazioni real-time poiché garantisce determinismo temporale con complessità computazionale $O(1)$.

Consideriamo l'automa di Mealy presentato nell'esercitazione (slide 22-23), implementato in `Informatica industriale/Code/automata/automata.cpp`. La macchina riceve in ingresso una sequenza di caratteri e genera in uscita specifici codici numerici:

#### Tabella delle Transizioni e delle Uscite (Mealy)
| Stato Attuale ($S$) | Ingresso ($I$) | Prossimo Stato ($sfn$) | Uscita Emessa ($mfn$) | Note |
|:---:|:---:|:---:|:---:|:---|
| $S_0$ | `'a'` | $S_2$ | 4 | Inizio sequenza $a$ (conteggio dispari) |
| $S_0$ | `'b'` | $S_1$ | 2 | Passaggio diretto a $b$ (0 '$a$' $\to$ pari) |
| $S_0$ | `'c'` | $S_3$ | 9 | Terminazione immediata (0 '$a$', 0 '$b$') |
| $S_2$ | `'a'` | $S_0$ | 5 | Seconda '$a$' (ripristino parità) |
| $S_1$ | `'b'` | $S_1$ | 1 | Ulteriore '$b$' (ciclo sullo stato $S_1$) |
| $S_1$ | `'c'` | $S_3$ | 6 | Terminazione della sequenza |
| *Qualsiasi altro* | *Qualsiasi* | **ERRORE** | — | **Stato pozzo / Uscita di emergenza** |

#### Implementazione in C++
```cpp
#include <iostream>
#include <cstdlib>

using namespace std;

// Stringa di test conforme alla grammatica (2 'a', 3 'b', terminatore 'c')
const char *input_string = "aabbbc";

// Firme delle funzioni formali dell'automa
int sfn(int oldState, char input); // State Transition Function: I x S -> S
int mfn(int oldState, char input); // Machine Output Function:   I x S -> O

int main() {
    int currentState = 0; // Inizializzazione allo stato iniziale s0

    for (int i = 0; input_string[i] != '\0'; i++) {
        char c = input_string[i];
        
        // Calcolo atomico della transizione e della relativa uscita
        int nextState = sfn(currentState, c);
        int outputValue = mfn(currentState, c);

        cout << "[FSM] Stato corrente: S" << currentState 
             << " | Ingresso: '" << c << "'"
             << " -> Nuovo stato: S" << nextState 
             << " | Uscita emessa: " << outputValue << endl;

        currentState = nextState;

        // Se raggiungiamo lo stato finale di accettazione S3 (o terminazione)
        if (currentState == 3) {
            cout << ">> Sequenza accettata con successo. Terminazione." << endl;
            return 0;
        }
    }

    cout << ">> Errore: stringa terminata prima di raggiungere lo stato finale." << endl;
    return 1;
}

// Funzione di transizione di stato: sfn(S, I) -> S
int sfn(int oldS, char i) {
    if (oldS == 0 && i == 'a') return 2;
    if (oldS == 0 && i == 'b') return 1;
    if (oldS == 0 && i == 'c') return 3;
    if (oldS == 2 && i == 'a') return 0;
    if (oldS == 1 && i == 'b') return 1;
    if (oldS == 1 && i == 'c') return 3;

    // Gestione esplicita dello stato pozzo (Error State)
    cerr << "[ERRORE] Transizione non valida dallo stato S" 
         << oldS << " con simbolo '" << i << "'!" << endl;
    exit(EXIT_FAILURE);
}

// Funzione di uscita (Modello di Mealy): mfn(S, I) -> O
int mfn(int oldS, char i) {
    if (oldS == 0 && i == 'a') return 4;
    if (oldS == 0 && i == 'b') return 2;
    if (oldS == 0 && i == 'c') return 9;
    if (oldS == 2 && i == 'a') return 5;
    if (oldS == 1 && i == 'b') return 1;
    if (oldS == 1 && i == 'c') return 6;

    cerr << "[ERRORE] Funzione di uscita indefinita per lo stato S" 
         << oldS << " e simbolo '" << i << "'!" << endl;
    exit(EXIT_FAILURE);
}
```

---

## 8. Sistemi Guidati da Eventi (Event-Driven Systems) e Sistemi Ciberfisici (CPS)

Nei **Sistemi Ciberfisici (Cyber-Physical Systems - CPS)**, il calcolatore è strettamente accoppiato al mondo fisico circostante: il software deve rispondere prontamente a **stimoli esterni** asincroni generati da sensori, attori umani o interfacce di rete.

La gestione di questi stimoli può avvenire secondo due paradigmi:
1. **Sincrono (Active Polling / Busy-Waiting):** Il software interroga attivamente e continuamente lo stato della sorgente.
2. **Asincrono (Interrupt Service Routine - ISR):** La periferica hardware notifica attivamente l'evento al processore mediante una linea di interrupt dedicata.

---

## 9. Paradigma Sincrono: Polling Attivo (Busy-Waiting)

Nel modello a polling attivo, il thread o processo esegue un ciclo infinito in cui interroga costantemente la disponibilità del nuovo dato:

```c
char c;
while (c != EXIT_VALUE) {
    c = readC(); // Interrogazione attiva continua della periferica
}
```

### Analisi Tecnica del Polling
- **Vantaggi:**
  - **Latenza minima e massima reattività:** Non appena la periferica hardware rende disponibile il dato, l'iterazione corrente lo acquisisce immediatamente. Non vi è alcun ritardo legato a cambi di contesto o commutazioni di modalità operative.
- **Svantaggi e Criticità:**
  - **Spreco devastante di risorse di calcolo:** Il core della CPU viene saturato al **100%** eseguendo istruzioni a vuoto (*busy-wait loop*). L'energia elettrica viene dissipata inutilmente sotto forma di calore (criticità inaccettabile nei sistemi embedded alimentati a batteria).
  - **Starvation:** Nei sistemi multitasking privi di prelazione aggressiva, un thread che esegue un loop di polling monopolizza il core di calcolo, affamando (*starvation*) gli altri task di sistema che rimangono bloccati.

---

## 10. Principi di Scheduling nei Sistemi Operativi

Nei moderni sistemi operativi multitasking (General-Purpose come Linux o RTOS industriali), lo **scheduler** governa l'allocazione temporale dei processi e dei thread sui core fisici di calcolo.

```
       +---------------------------------------------+
       |             READY QUEUE (Pronti)            | <-------+
       |             [ T1 ] [ T2 ] [ T3 ]            |         |
       +---------------------------------------------+         |
                             |                                 | yield() o
                       Assegnazione                            | time-slice
                       dello scheduler                         | scaduto
                             v                                 |
       +---------------------------------------------+         |
       |             CORE DI CALCOLO (CPU)           | --------+
       |             Processo in Esecuzione          |
       +---------------------------------------------+
                             |
                     sleep() | oppure
                     syscall | bloccante (I/O)
                             v
       +---------------------------------------------+
       |            BLOCKED / WAITING (Attesa)       |
       |         In attesa di Timer o Evento HW      |
       +---------------------------------------------+
                             |
                   Evento I/O verificato
                   o timeout scaduto
                             |
                             +--------------------------------->
```

### Meccanismi di Rilascio della CPU
Un thread in esecuzione su un core può cedere il controllo secondo due modalità:
1. **Rilascio Forzato (Preemptive / Enforced by Hardware/OS):**
   - Interviene tramite timer hardware periodici di sistema (*time-slice*) o circuiti di supervisione (**Watchdog Timers**).
   - **Pro:** Impedisce a un processo malfunzionante o in ciclo infinito di monopolizzare la macchina (garantisce protezione contro la starvation).
   - **Contro:** La prelazione è improvvisa e asincrona; introduce overhead computazionale dovuto al salvataggio del contesto (*Context Switch*).
2. **Rilascio Cooperativo ed Esplicito (Voluntary / Co-operative):**
   - Effettuato direttamente dallo sviluppatore a livello applicativo tramite primitive dedicate.
   - **Pro:** Il controllo della CPU viene ceduto nel punto esatto e logicamente più opportuno stabilito dal progettista.
   - **Contro:** Richiede disciplina di programmazione; un singolo thread privo di cessione volontaria blocca l'intero sistema se il kernel è di tipo cooperativo puro.

---

## 11. Primitive di Rilascio del Controllo: `yield` e `sleep`

Nel codice applicativo, le due primitive esposte dai sistemi operativi (ad esempio in ambiente GNU/Linux e standard POSIX) per cedere volontariamente il processore sono:

### 1. `yield()` (es. `sched_yield()`)
- **Comportamento:** Il thread corrente richiede all'OS di essere immediatamente deschedulato e riposizionato in coda ai processi pronti (**READY Queue**).
- Non imposta alcun ritardo temporale: se non vi sono altri thread pronti con priorità uguale o superiore, lo scheduler può riassegnargli immediatamente il core. Permette ad altri task paritetici di avanzare.

```c
char c;
while (c != EXIT_VALUE) {
    yield();     // Deschedula il thread e lo rimette nella READY Queue
    c = readC();
}
```

### 2. `sleep(long ms)` (es. `usleep()`, `nanosleep()`)
- **Comportamento:** Il thread corrente viene deschedulato e rimosso dalla Ready Queue, venendo posto in uno stato di sospensione (**BLOCKED / WAITING**).
- Il kernel attiva un timer interno: il thread **non consumerà alcun ciclo di calcolo** per tutta la durata specificata. Solo al compimento dell'intervallo temporale ($ms$) il timer del kernel risveglierà il thread, ricollocandolo nella **READY Queue**.

```c
char c;
while (c != EXIT_VALUE) {
    sleep(3000L); // Sospende il thread per 3000 ms ponendolo in stato BLOCKED;
                  // tornerà eseguibile (READY) solo al termine dell'attesa
    c = readC();
}
```

---

## 12. Chiamate di Sistema (System Calls - `syscall`)

Una fondamentale distinzione architetturale deve essere posta tra chiamate di libreria e chiamate di sistema:
- **Chiamate di Libreria (Library Calls):** Funzioni di supporto eseguite interamente nello spazio di indirizzamento dell'utente (*User Space*), senza richiedere privilegi hardware aggiuntivi (es. `strlen()`, `sqrt()`).
- **Chiamate di Sistema (System Calls):** Richieste formali di servizi inoltrate dall'applicazione utente al **Kernel** del sistema operativo per operare su risorse protette o hardware (gestione file, canali di comunicazione di rete, memoria virtuale).

```c
FILE *f;
f = fopen("fileopen", "mode"); // Apertura file: delega al Kernel l'accesso al disco (syscall)
read(f, &num, sizeof(int));    // Lettura bloccante: il thread cede la CPU in attesa dei dati fisici
write(f, 'p', sizeof(char));   // Scrittura nel buffer del kernel (syscall)
fclose(f);                     // Chiusura file e rilascio descrittore
```

### Comportamento delle Syscall di I/O
1. Provocano una transizione hardware di privilegio: dalla modalità non privilegiata (*User Mode*) alla modalità protetta (*Kernel Mode*), mediante un interrupt software o un'istruzione trap (`sysenter`/`syscall`).
2. Sono tipicamente **bloccanti**: poiché le periferiche fisiche (dischi, schede di rete) hanno tempi di risposta ordini di grandezza più lenti della CPU, il kernel sospende automaticamente il thread chiamante ponendolo in attesa asincrona (*yield/sleep implicito*), riassegnando immediatamente il core ad altri processi pronti.

---

## 13. Paradigma Asincrono: Interrupt Service Routine (ISR)

Nel modello asincrono hardware, il processore non esegue alcun ciclo di attesa; quando una periferica esterna necessita di attenzione, genera una transizione di tensione su una linea di richiesta di interrupt (**IRQ**).

Il controller delle interruzioni (**PIC - Programmable Interrupt Controller**) arbitra le priorità e segnala l'evento al core della CPU. Il processore salva temporaneamente lo stato dei registri di lavoro nello stack e devia il flusso di esecuzione verso una specifica funzione: la **Interrupt Service Routine (ISR)** o Interrupt Handler.

```
       +---------------------------------------------+
       |   Periferica HW (Tastiera, Timer, Sensore)   |
       +---------------------------------------------+
                             |
                     Segnale IRQ (Hardware)
                             v
       +---------------------------------------------+
       |   PIC (Programmable Interrupt Controller)   |
       +---------------------------------------------+
                             |
                   Segnale di Interrupt
                             v
       +---------------------------------------------+
       |                  CPU CORE                   |
       |  1. Sospensione contesto utente             |
       |  2. Esecuzione TOP-HALF (con IRQ disabilit.)|
       |  3. Schedulazione BOTTOM-HALF (IRQ riabilit)|
       +---------------------------------------------+
```

### Architettura a Due Livelli nel Kernel: Top-Half e Bottom-Half
Negli ambienti operativi moderni (come GNU/Linux), l'elaborazione dell'interrupt è rigorosamente suddivisa in due stadi:

1. **Top-Half (Hard-IRQ):**
   - Eseguita **istantaneamente** al momento della segnalazione hardware.
   - Opera a **interrupt disabilitati** (o mascherati) per garantire l'integrità del processore.
   - Esegue esclusivamente i compiti critici nel tempo che non possono essere rimandati: invio dell'acknowledgement (ACK) al controller per sbloccare la linea fisica, lettura rapida del registro hardware e memorizzazione del dato grezzo in un buffer temporaneo del kernel.
   - Si conclude nel più breve tempo possibile (frazioni di microsecondo) per non rischiare la perdita di altri interrupt concorrenti.
2. **Bottom-Half (Soft-IRQ / Tasklets / Workqueues):**
   - Schedulata dal kernel per l'esecuzione differita non appena il carico di lavoro lo consente.
   - Opera a **interrupt abilitati**.
   - Si fa carico dell'elaborazione computazionalmente onerosa: decodifica e parsing dei dati, calcolo di checksum, notifica ai socket di rete o risveglio dei thread applicativi bloccati.

### Bilancio Architetturale: Polling vs ISR
- **Vantaggi dell'ISR:** Principio **"pay-as-you-go"**. Nessun ciclo di calcolo della CPU e nessuna energia vengono sprecati quando non si verificano eventi esterni.
- **Svantaggi dell'ISR:** L'attivazione di un interrupt comporta un overhead non nullo (*Interrupt Latency*): salvataggio dei registri del processore, flush della pipeline di istruzioni, risoluzione del vettore di interrupt e context switch. Risulta pertanto meno reattivo rispetto a un ciclo di polling stretto che si trovi già in esecuzione sul core.

---

## 14. Modello Ibrido: Mix Sincrono/Asincrono (Esempio Tastiera in GNU/Linux)

Nei sistemi General-Purpose ed embedded complessi, il sistema operativo realizza un'elegante convergenza tra i due paradigmi:
- **A livello Kernel (Asincrono):** Massimizza l'efficienza hardware mediante ISR strutturate in Top-Half e Bottom-Half.
- **A livello Utente (Sincrono / Bloccante):** Offre al programmatore un'API semplice, intuitiva e priva di busy-waiting.

```
+-------------------------------------------------------------------------+
| SPAZIO UTENTE (User Space)                                              |
|                                                                         |
|   char c;                                                               |
|   cin >> c; // Invocazione di una syscall bloccante (read da stdin)     |
|   // [Il Thread applicativo viene SOSPESO e posto in stato BLOCKED]     |
|   ... (attesa ad impatto zero sulla CPU) ...                            |
|   cout << "Carattere ricevuto: " << c; // Ripresa dell'esecuzione       |
+-------------------------------------------------------------------------+
                                    |                ^
                     Chiamata read  |                | Sblocco del thread
                     bloccante      v                | (Wake-up)
+-------------------------------------------------------------------------+
| SPAZIO KERNEL (Kernel Space)                                            |
|                                                                         |
|   top_half() {                                                          |
|       // 1. Acquisizione scan-code hardware dal controller              |
|       // 2. Invio ACK alla periferica                                   |
|       // 3. Notifica della bottom-half                                  |
|   }                                                                     |
|                                                                         |
|   bottom_half() {                                                       |
|       // 1. Conversione dello scan-code in carattere ASCII              |
|       // 2. Accodamento nel buffer di terminale (tty)                   |
|       // 3. Risveglio (Unlock) del thread in attesa sulla read          |
|   }                                                                     |
+-------------------------------------------------------------------------+
```

### Il Modello ad Eventi e le Callback nello Spazio Utente
Quando l'applicazione utente deve gestire eventi asincroni senza congelare il proprio flusso principale (ad esempio intercettare la combinazione di tasti `CTRL+C` o segnali `SIGINT`), non può limitarsi a chiamate sequenziali sincrone.  
In questo scenario, il programmatore deve:
1. Registrare esplicitamente una funzione di **Callback** (o un *Signal Handler* tramite `sigaction`).
2. Oppure implementare un'architettura multithreading con standard POSIX (`pthread`), in cui un thread secondario dedicato attende gli eventi mentre il thread principale continua l'elaborazione.

---

## 15. Note di Laboratorio: Compilazione ed Esecuzione

Per compilare ed eseguire i programmi didattici relativi agli automi (quali `automata.cpp` presente nella cartella di lavoro `Informatica industriale/Code/automata/`):

```bash
# Compilazione con compilatore GNU C++ (g++) abilitando tutti i warning (-Wall)
g++ automata.cpp -o automata -Wall -lstdc++

# Esecuzione in ambiente Unix / Linux
./automata

# Esecuzione in ambiente Windows / MinGW / Cygwin
./automata.exe
```

---

## 16. Riferimenti Bibliografici

- **Alessandro Fantechi**, *«Informatica Industriale»*, Città Studi Edizioni.
- **Robert Love**, *«Linux Kernel Development»*, Pearson Education (testo di riferimento fondamentale per la gestione di Interrupt, Top-Half e Bottom-Half nel kernel).
- **GNU Bison Documentation**: *Context-Free Grammars and Push-Down Automata*, [http://dinosaur.compilertools.net/bison/bison_5.html](http://dinosaur.compilertools.net/bison/bison_5.html).
- **Prof. Paolo Burgio**, Università degli Studi di Modena e Reggio Emilia (UNIMORE) — *Materiale didattico del corso di Informatica Industriale*: [http://hipert.unimore.it/people/paolob/pub/Industrial_Informatics/index.html](http://hipert.unimore.it/people/paolob/pub/Industrial_Informatics/index.html).

---

## Collegamenti del Vault

- [[Informatica industriale]] — Indice generale e piano di studio del corso
- [[Ingegneria software embedded]] — Principi SOLID, State Pattern per FSM e architettura HAL
- [[PLC e automazione industriale]] — Controllo ciclico deterministico e sistemi no-OS
- [[Programmazione parallela]] — Modelli di parallelismo, threading e scomposizione del carico
- [[Concorrenza e sincronizzazione]] — Meccanismi di sincronizzazione, sezioni critiche, mutex e semafori
- [[Posix]] — Standard POSIX e programmazione multithread in C/C++
- [[02 - Automata and machines.pdf]] — Dispensa ufficiale delle lezioni
