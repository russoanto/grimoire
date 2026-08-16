+++
title = 'Ambitious Card'
date = 2026-08-16T17:00:00+02:00
draft = false
category = "carte"
tags = ["plot-classico"]
+++

## L'effetto

La carta firmata (o semplicemente scelta) da uno spettatore viene inserita al centro del mazzo. Risale in cima — ripetutamente, e con audacia crescente: sepolta più in profondità, messa in tasca dal mago, incastrata tra altri due mazzi, e torna comunque in cima.

```mermaid
flowchart TD
    A[Carta scelta e firmata] --> B[Inserita al centro del mazzo]
    B --> C[Risale in cima]
    C --> D[Sepolta più in profondità]
    D --> E[Risale di nuovo in cima]
    E --> F[Messa in tasca dal mago]
    F --> G[Risale di nuovo in cima]
    G --> H[Incastrata tra due mazzi]
    H --> I[È ancora in cima]
```

## Perché funziona

La forza del plot sta nella ripetizione con condizioni crescenti. Ogni fase aumenta la difficoltà apparente (sepoltura più profonda, maggiore distanza dal mazzo, meno manipolazione) mentre il metodo diventa di solito *più semplice*, non più difficile — spesso la carta non si trova affatto dove lo spettatore crede sia stata sepolta. La versione comica (Ricky Jay, l'"ACR" di Michael Ammar — Ambitious Card Routine) gioca proprio sul divario tra il sospetto crescente del pubblico e la sicurezza crescente del performer.

## Famiglia di metodi

Non esiste un metodo unico — Ambitious Card è un *plot* che assorbe quasi qualsiasi tecnica per controllare una carta in una posizione nota e riprodurla in seguito: [double lift]({{< ref "techniques/double-lift.md" >}}), varie forme del pass classico, palm dall'alto e dal basso, carte truccate (doppio dorso, ecc.) sono tutti elementi costruttivi comuni. La maggior parte delle routine professionali è una sequenza di metodi diversi per lo stesso momento visivo, così nessuna singola mossa si ripete abbastanza da permettere al pubblico di decifrarla.

```mermaid
flowchart LR
    P["Ambitious Card<br/>(il plot)"] --> M1[Double lift]
    P --> M2[Pass classico]
    P --> M3[Palm alto / basso]
    P --> M4[Carta truccata]
    M1 --> V["Stesso momento visivo:<br/>la carta torna in cima"]
    M2 --> V
    M3 --> V
    M4 --> V
```

## Letture

- Michael Ammar, *The Very Best of the Ambitious Card* (video, 1991) — la routine di riferimento e una rassegna di metodi.
- Roberto Giobbi, *Magia delle carte* vol. 2 — una sequenza didattica strutturata per il plot.
- Darwin Ortiz, *Cardshark* — filosofia di costruzione delle routine, applicabile per costruire una sequenza di Ambitious Card.
