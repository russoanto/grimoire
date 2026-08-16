+++
title = 'Mazzi memorizzati'
date = 2026-08-16T17:00:00+02:00
draft = false
category = "sistema di stack"
tags = ["stack", "memoria"]
+++

## Cos'è

Uno *stack* è un ordine specifico di carte che un mago ha memorizzato per eseguire una famiglia di effetti. Il mazzo sembra ordinario, può essere tagliato liberamente e persino mescolato in modi limitati — ma chi esegue sa dove si trova ogni carta, e questa singola informazione segreta basta a rendere impossibili routine che dall'esterno sembrano magia pura.

Gli stack si dividono in due famiglie:

- **Ciclici / basati su regola** (Si Stebbins, Eight Kings, gli stack "Eyes") — costruiti da una regola semplice e ripetitiva. Facili da imparare, ma uno spettatore attento che vede poche carte in fila può ricostruire il principio.
- **Memorizzati** (Aronson, Mnemonica, Nikola, Redford) — sembrano casuali perché essenzialmente lo sono: l'ordine è progettato per un catalogo di giochi, al costo iniziale di memorizzare 52 posizioni arbitrarie.

```mermaid
flowchart TD
    A[Mazzo memorizzato] --> B[Ciclico / basato su regola]
    A --> C[Memorizzato / ordine arbitrario]
    B --> B1[Si Stebbins]
    B --> B2[Eight Kings]
    C --> C1[Aronson]
    C --> C2[Mnemonica]
    C --> C3[Nikola]
    C --> C4[Redford]
```

## Stack famosi

- **Si Stebbins** (ciclico) — ogni carta +3 in valore mod 13, i semi ruotano F→C→P→Q. Conosci due carte adiacenti, conosci tutte e 52.
- **Eight Kings** (ciclico) — il vecchio stack dei giocatori d'azzardo. Precede Si Stebbins.
- **Nikola** (memorizzato) — Louis Nikola, 1927, costruito per un numero da palcoscenico con un'assistente che chiama le carte per numero dall'altro capo della sala.
- **Aronson** (memorizzato) — Simon Aronson, *A Stack to Remember* (1979) / *Bound to Please* (1994). Incorpora mani di poker, mani di bridge, proprietà da faro shuffle.
- **Mnemonica** (memorizzato) — Juan Tamariz, *Mnemónica* (2000/2004). Un in-faro dall'ordine di fabbrica porta allo stack in un numero noto di mescolate — si può partire da un mazzo dimostrabilmente nuovo.
- **Redford** (memorizzato) — Benjamin Earl. Meno "giochi da stack" dedicati, più un substrato invisibile sotto un lavoro di carte apparentemente improvvisato.

Quasi ogni cartomane con abbastanza esperienza finisce per costruirsi una variante privata. Questo vocabolario di sistemi di stack è esattamente ciò a cui [S.W. Erdnase]({{< ref "authors/erdnase.md" >}}) dedica parte di *The Expert at the Card Table*.

## Cosa ti permette di fare

- **Any Card At Any Number.** Conoscendo l'intero ordine e un punto di taglio, qualsiasi carta nominata alla posizione nominata è aritmetica, non destrezza.
- **Divinazione istantanea.** Un'occhiata a una carta in un pacchetto tagliato e rimesso, sai subito cosa è stato preso.
- **Dimostrazioni apparenti di abilità.** Darsi — o dare allo spettatore — qualsiasi mano di poker specificata.
- **Effetti "hands-off".** Il mazzo non lascia mai le mani dello spettatore; basta conoscere la posizione di una sola carta per ricostruire tutto il resto.

Il costo è reale: da un weekend a diverse settimane per memorizzare 52 posizioni, più una competenza separata, più lunga da rendere invisibile: mantenere lo stack tra una routine e l'altra.

## Come impararlo

L'approccio classico combina un **sistema a pioli** (peg system) con un **metodo dei loci**: si assegna a ogni carta un'immagine mnemonica fissa (spesso tramite un sistema fonetico come il Major System), si assegna a ogni posizione da 1 a 52 un luogo in un palazzo della memoria, poi si percorre il palazzo una volta per collocare tutte e 52 le immagini. Molti lavorano anche con flashcard grezze — posizione→carta e carta→posizione — finché entrambe le direzioni non diventano riflesse; la mnemotecnica porta alla padronanza, le flashcard alla velocità da esibizione.

```mermaid
flowchart LR
    S1["Sistema a pioli<br/>carta → immagine"] --> S2["Palazzo della memoria<br/>posizione → luogo"]
    S2 --> S3["Percorri il palazzo una volta<br/>colloca tutte e 52 le immagini"]
    S3 --> S4["Flashcard<br/>posizione ↔ carta"]
    S4 --> S5["Velocità da esibizione<br/>&lt; 2s in entrambe le direzioni"]
```

## Letture

- Simon Aronson, *Bound to Please* (1994)
- Juan Tamariz, *Mnemónica* (ed. italiana disponibile)
- Roberto Giobbi, *Magia delle carte* (edizione italiana di *Card College*), voll. 1–5
- Michael Close, serie *Workers*
- Denis Behr, *Handcrafted Card Magic*
- Louis Nikola, *The Nikola Card System* (1927), ristampato nell'*Encyclopedia of Card Tricks* di Hugard

## Consigli pratici

Se non hai mai imparato uno stack: scegli Mnemonica o Aronson, impegnati e non cambiare — lo stack che memorizzi davvero vale infinitamente più di quello "migliore" che leggi e non finisci mai. Parti da un sistema a pioli, esercitati con dieci carte al giorno, e non esibirti con materiale da stack finché non sai nominare la carta a qualsiasi posizione (o la posizione di qualsiasi carta) in meno di due secondi in entrambe le direzioni.
