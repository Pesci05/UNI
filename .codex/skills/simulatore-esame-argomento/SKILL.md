---
name: simulatore-esame-argomento
description: Genera e corregge una simulazione d'esame universitaria completa (scritta, orale o mista) coprendo un intero argomento o una cartella del vault con più note collegate, non una sola nota. Usa questa skill quando l'utente chiede una prova d'esame su un modulo, un capitolo, un argomento ampio o più file di appunti.
---

# Simulatore d'Esame Multi-Nota (Intero Argomento)

Quando l'utente chiede una simulazione d'esame su un argomento, un modulo o una cartella del vault:

## 1. Raccolta del materiale (obbligatoria)
1. **Esplora il vault** nella cartella indicata dall'utente (o cerca le note che trattano l'argomento richiesto tramite titoli, tag, frontmatter e `[[Wikilink]]`).
2. **Leggi tutte le note pertinenti** (definizioni, teoremi, ipotesi, formule LaTeX, callout `[!important]` / `[!warning]`, esempi e codice presente nella cartella). Non limitarti alla singola nota attiva.
3. Prima della traccia, elenca brevemente in massimo 1 blocco compatto le **note incluse nel perimetro d'esame** (come `[[Nome Nota]]`) e segnala se un argomento citato nei link manca o sembra incompleto.
4. Basa le domande sul materiale effettivamente presente nel vault: non introdurre argomenti estranei al programma senza segnalarlo esplicitamente.

## 2. Modalità d'esame
Adatta la prova alla richiesta dell'utente (se non specifica, usa **`misto`**):
- **`misto` (default — simulazione scritta completa da 30 punti):**
  - **Parte A — Fondamenti e ipotesi (6-8 pt):** 2 domande concise tratte da note diverse (definizioni rigorose, condizioni di validità, differenze chiave).
  - **Parte B — Applicazione / Esercizio / Codice (10-12 pt):** 1-2 problemi numerici, dimensionamenti, tracciamenti algoritmici o analisi di codice/protocollo.
  - **Parte C — Domanda trasversale / Caso limite (10-12 pt):** 1 domanda aperta che obbliga a **collegare almeno 2 note distinte** (trade-off, cosa succede se cade un'ipotesi, confronto tra due approcci).
- **`orale` (botta e risposta):** poni **una sola domanda alla volta** (partendo da un concetto base per poi stringere con domande di approfondimento e collegamenti ad altre note del modulo) fino a coprire 4-5 nuclei del programma.
- **`scritto` (solo problemi/codice):** 3 esercizi di difficoltà crescente che integrano formule e tecniche di più lezioni, con punteggio esplicito per ciascuno.

## 3. Regola anti-spoiler
- Indica il **punteggio di ogni domanda** (totale 30/30, sufficienza 18/30).
- **Fermati subito dopo aver scritto le domande**: non fornire soluzioni, formule suggerite né indizi. Attendi le risposte dell'utente.

## 4. Correzione e mappa delle lacune
Quando l'utente risponde:
1. **Valuta ogni domanda separatamente** indicando:
   - Punti corretti (sintetici).
   - Errori o omissioni tecniche/matematiche (ipotesi mancanti, segni, unità SI, casi limite ignorati, terminologia imprecisa).
   - Risposta modello rigorosa ma concisa.
   - Punteggio assegnato (es. `7 / 10`).
2. **Esito finale:** somma totale in trentesimi (`XX / 30`) e giudizio sintetico.
3. **Piano di ripasso mirato con Wikilink:** elenca esattamente quali note del vault (`[[Nome Nota]]`) ripassare e *quale specifica sezione o concetto* rivedere in base agli errori fatti.
4. **Salvataggio opzionale:** chiedi se vuole salvare la prova, le sue risposte e la correzione in un file Markdown (es. `Simulazioni/<argomento>-YYYY-MM-DD.md`) per tenere traccia degli errori ricorrenti.
