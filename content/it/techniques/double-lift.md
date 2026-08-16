+++
title = 'Double Lift'
date = 2026-08-16T18:00:00+02:00
draft = false
category = "sleight"
tags = ["controllo", "cartomagia"]
+++

## Cos'è

Mostrare (o dare) due carte come se fossero una — quasi sempre usata per mostrare la seconda carta dall'alto lasciando credere allo spettatore di aver visto la carta in cima. È il motore invisibile dietro la maggior parte degli effetti "la carta cambia / risale / si trasforma", incluso [Ambitious Card]({{< ref "effects/ambitious-card.md" >}}).

## Una diteggiatura comune

Esistono molte varianti pubblicate — dove si prende la rottura (break), quale mano fa perno, se è un *lift* (mostrata inclinata) o un *turnover* (girata a filo) cambia da maestro a maestro. La diteggiatura qui sotto (break tenuto dal mignolo sinistro, carte fatte perno dalla mano destra) è una base standard da cui partire.

<svg viewBox="0 0 520 260" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Schema della diteggiatura del double lift: presa e break a sinistra, movimento di sollevamento a destra" style="width:100%;height:auto;font-family:inherit;">
  <style>
    .dl-card { fill: currentColor; fill-opacity: 0.06; stroke: currentColor; stroke-width: 1.5; }
    .dl-card2 { fill: currentColor; fill-opacity: 0.12; stroke: currentColor; stroke-width: 1.5; }
    .dl-label { fill: currentColor; font-size: 12px; }
    .dl-caption { fill: currentColor; font-size: 13px; font-weight: 600; }
    .dl-leader { stroke: currentColor; stroke-width: 1; stroke-dasharray: 2 2; fill: none; opacity: 0.7; }
    .dl-arrow { stroke: currentColor; stroke-width: 2; fill: none; }
    .dl-dot { fill: currentColor; }
  </style>

  <!-- divider -->
  <line x1="260" y1="10" x2="260" y2="250" stroke="currentColor" stroke-opacity="0.2" />

  <!-- ===== Panel A: grip + break (top-down view) ===== -->
  <text x="130" y="24" text-anchor="middle" class="dl-caption">1. Presa e break</text>
  <text x="130" y="245" text-anchor="middle" class="dl-label" opacity="0.7">vista dall'alto</text>

  <!-- deck -->
  <rect x="75" y="40" width="110" height="160" rx="8" class="dl-card" />
  <text x="130" y="52" text-anchor="middle" class="dl-label" opacity="0.7">lato esterno (spettatore)</text>
  <text x="130" y="196" text-anchor="middle" class="dl-label" opacity="0.7">lato interno (mago)</text>

  <!-- left little-finger break, inner-right corner -->
  <path d="M 178 176 L 192 172" class="dl-arrow" />
  <circle cx="178" cy="176" r="3" class="dl-dot" />
  <path d="M 192 172 L 210 172" class="dl-leader" />
  <text x="214" y="176" class="dl-label">break al mignolo</text>
  <text x="214" y="190" class="dl-label" opacity="0.7">(sotto le prime 2 carte)</text>

  <!-- left thumb, left edge -->
  <circle cx="75" cy="150" r="3" class="dl-dot" />
  <path d="M 75 150 L 40 150" class="dl-leader" />
  <text x="6" y="145" class="dl-label">pollice</text>
  <text x="6" y="158" class="dl-label">sinistro</text>

  <!-- right thumb, inner-left corner -->
  <circle cx="80" cy="185" r="3" class="dl-dot" />
  <path d="M 80 185 L 40 205" class="dl-leader" />
  <text x="0" y="220" class="dl-label">pollice</text>
  <text x="0" y="233" class="dl-label">destro</text>

  <!-- right fingers, outer end -->
  <circle cx="115" cy="42" r="3" class="dl-dot" />
  <circle cx="145" cy="42" r="3" class="dl-dot" />
  <path d="M 130 42 L 130 16" class="dl-leader" />
  <text x="130" y="12" text-anchor="middle" class="dl-label">indice/medio destri</text>

  <!-- ===== Panel B: the lift (side/perspective schematic) ===== -->
  <text x="390" y="24" text-anchor="middle" class="dl-caption">2. Sollevare come una</text>

  <!-- rest of deck -->
  <rect x="335" y="140" width="110" height="60" rx="6" class="dl-card" />
  <text x="390" y="215" text-anchor="middle" class="dl-label" opacity="0.7">resto del mazzo</text>

  <!-- two cards pivoting up together -->
  <g transform="translate(390,140) rotate(-38)">
    <rect x="-55" y="-56" width="110" height="56" rx="6" class="dl-card2" />
    <rect x="-55" y="-60" width="110" height="56" rx="6" class="dl-card2" transform="translate(-3,-3)" />
  </g>

  <!-- pivot marker -->
  <circle cx="335" cy="140" r="3" class="dl-dot" />
  <text x="330" y="132" text-anchor="end" class="dl-label" opacity="0.7">perno</text>

  <!-- rotation arrow -->
  <path d="M 300 100 A 60 60 0 0 1 335 60" class="dl-arrow" marker-end="url(#dl-arrowhead-it)" />

  <defs>
    <marker id="dl-arrowhead-it" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto">
      <path d="M0,0 L8,4 L0,8 Z" fill="currentColor" />
    </marker>
  </defs>

  <text x="390" y="235" text-anchor="middle" class="dl-label">lo spettatore vede una carta — sono due, a filo</text>
</svg>

1. **Prendi il break.** Con il mazzo in presa da distribuzione nella mano sinistra, ottieni un break sotto le prime due carte, tenuto dalla punta del mignolo sinistro all'angolo interno destro (di solito impostato con una riffle del pollice).
2. **Copri dall'alto.** La mano destra si avvicina al mazzo dall'alto: pollice all'angolo interno sinistro, indice e medio all'estremità esterna.
3. **Solleva come un'unità.** La mano destra solleva tutto ciò che sta sopra il break — le prime due carte, a filo — e le gira come un unico blocco per mostrare la faccia della seconda carta. Per lo spettatore, è stata mostrata solo "la carta in cima".
4. **Rimetti e squadra.** Le due carte vengono girate di nuovo a faccia in giù insieme e squadrate a filo sul mazzo, riportando la carta originale in cima alla sua posizione — la stessa carta, o una sostituta, a seconda di cosa richiede la routine subito dopo.

## Perché sembra una sola carta

Due carte squadrate danno lo stesso indizio di spessore visibile di una sola, a distanza e velocità normali di visione; il tradimento sta nel tempo e nella gestione, non nel bordo della carta. La maggior parte delle esposizioni deriva dal segnalare il sollevamento (esitare, guardare il mazzo) più che dalla meccanica in sé.

## Letture

- Roberto Giobbi, *Magia delle carte* vol. 1 — il double lift classico (o "originale") e il turnover, con varianti.
- Darwin Ortiz, *Strong Magic* — sul perché la *copertura narrativa* attorno al lift conta quanto la meccanica.
- Video didattici di Daniel Garcia / Bill Malone — diteggiature moderne focalizzate sul tempo.
