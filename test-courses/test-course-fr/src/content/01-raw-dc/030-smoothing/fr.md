---
targetMinutes: 25
motivates: Une tension redressée est toujours positive, et tombe pourtant à rien cent fois par seconde.
concepts: [ripple, reservoir-capacitor]
objectives:
  - Expliquer pourquoi une alimentation qui paraît propre à vide peut être très sale en charge.
  - Dimensionner un condensateur réservoir pour un courant de charge et une ondulation donnés.
---

# Le filtrage : échanger de la taille contre de la stabilité

Le redresseur vous donne une tension toujours positive mais loin d'être stable.
Le rôle du condensateur de filtrage est de soutenir la tension pendant les creux. {concept=ripple}

## Un condensateur est un réservoir sur le toit

```analogy
Un condensateur est un château d'eau : la pompe marche par à-coups, la cuve
comble les creux, le robinet coule sans à-coups.

Grande cuve, peu de variation ; robinet ouvert, davantage. Propre à vide, une
alimentation peut être sale en charge.
```

## Les composants que vous avez dimensionnés, sur une vraie carte

```figure
concepts: [reservoir-capacitor]
title: La carte elle-même, et les composants que vous avez dimensionnés
image: psu-board.jpg
alt: Une photographie de la carte d'alimentation d'une platine cassette. Deux gros condensateurs électrolytiques bruns se dressent au premier plan, un dissipateur à ailettes en aluminium s'élève derrière eux, un fusible à cartouche en verre est à gauche, un condensateur de filtrage secteur bleu est à droite, et une rangée de petites diodes de redressement court le long du bas.
caption: Tout ce que la partie 1 a décrit jusqu'ici, sur une carte que quelqu'un a réellement construite.
aspect: 1.5
labels: numbers
spotlight: blur-dim
leader-weight: normal
leader-tail: ring
effect: glow
motion: steady
provenance:
  origin: system
  licence: free
references:
  - title: Marantz SD-60 power supply board
    author: Wikimedia Commons user Retired electrician
    url: https://commons.wikimedia.org/wiki/File:Marantz_SD-60_power_supply_board_02.jpg
    year: '2016'
    note: Domaine public (CC0). Photographiée telle quelle, sans qu'aucun composant soit déplacé pour la photo.
scale:
  from: [0.216, 0.655]
  to: [0.326, 0.655]
  length: 25
  unit: mm
features:
  - id: reservoir
    poly: [[0.216, 0.292], [0.326, 0.284], [0.331, 0.618], [0.222, 0.633]]
    label: Condensateur réservoir
    note: Celui que vous venez de dimensionner. C'est le plus gros élément de la carte, et ce n'est pas un hasard - l'ondulation que vous êtes prêt à accepter fixe sa taille, et sa taille fixe son prix.
    colour: teal
    emphasis: spotlight
    effect: draw
    effect-on: both
    motion: slow
    on-click: zoom
  - id: second-rail
    poly: [[0.344, 0.406], [0.445, 0.400], [0.449, 0.655], [0.348, 0.672]]
    label: Le réservoir du second rail
    effect: march
    note: Une alimentation à deux rails en a besoin de deux. Même équation, courant de charge différent - c'est pourquoi ils n'ont pas la même taille.
    colour: amber
  - id: regulator
    rect: [0.375, 0.066, 0.089, 0.356]
    label: Dissipateur du régulateur
    note: Le régulateur jette, sous forme de chaleur, la différence entre ce que tient le condensateur et ce que veut le circuit. Chaque volt d'ondulation que vous n'avez pas filtré est un volt que celui-ci doit brûler.
    colour: violet
    weight: heavy
    effect: pulse
    effect-on: area
  - id: mains-filter
    ellipse:
      centre: [0.596, 0.773]
      radii: [0.055, 0.059]
    label: Condensateur de filtrage secteur
    effect: pulse
    note: Ce n'est pas un réservoir. Il est placé sur le secteur entrant pour arrêter le bruit de commutation, et c'est un composant de classe X - il lâche en circuit ouvert, car un condensateur sur le secteur qui lâche en court-circuit, c'est un incendie.
    colour: azure
    line: dotted
    weight: heavy
  - id: fuse
    point: [0.200, 0.723]
    label: Fusible 1,25 A
    leader-weight: heavy
    leader-colour: amber
    note: Dimensionné pour le primaire, pas pour le secondaire. C'est le piège que tend le rapport de transformation, et c'est pourquoi celui-ci vaut un quart du courant que tire réellement la charge.
    colour: rose
    on-click: tour
  - id: charge-path
    arrow:
      from: [0.395, 0.760]
      to: [0.310, 0.665]
    label: D'où vient la charge
    tail: ring
    head: arrow
    effect: chase
    motion: quick
    note: Les diodes de redressement sont le long du bord inférieur. Deux fois par période du secteur, elles rechargent le réservoir, par une impulsion bien plus courte et bien plus haute que le courant constant que tire la charge.
    colour: lime
  - id: heatsink-height
    span:
      from: [0.500, 0.070]
      to: [0.500, 0.422]
    label: Hauteur du dissipateur
    tail: dot
    head: dot
    leader-tail: bar
    note: Mesurée sur l'image, pas saisie. C'est la surface des ailettes qui décide combien le régulateur peut brûler avant de se couper.
    colour: orange
zoom:
  - id: reservoir
    feature: reservoir
    label: Le réservoir, de près
  - id: bottom-edge
    rect: [0.15, 0.62, 0.40, 0.30]
    label: Le redresseur et le fusible
tour:
  - feature: charge-path
    zoom: bottom-edge
    note: Commencez en bas. Les diodes livrent la charge, et elles ne le font qu'au voisinage des crêtes.
  - feature: reservoir
    zoom: reservoir
    note: Voici ce qui soutient la tension entre ces livraisons. Lisez la valeur imprimée dessus et comparez-la au nombre que vous avez calculé.
  - feature: regulator
    note: Et voici ce qui paie l'ondulation que vous avez laissée. Tout ce que le condensateur n'a pas filtré arrive ici sous forme de chaleur.
  - feature: fuse
    note: Enfin, le composant que personne ne dimensionne avec soin. Il est au primaire, donc il vaut un cinquième du courant auquel vous pourriez vous attendre.
```

## Trois parties détachées de la carte

```figure
title: Trois zones, détachées de la carte
aspect: 1.5
alt: Trois zones découpées dans la photographie de la carte - une paire de condensateurs électrolytiques debout, les gros condensateurs à côté de leur dissipateur, et la rangée basse de petits composants - disposées à l'écart les unes des autres sur un fond vide.
caption: La même photographie, découpée en parties et réarrangée. Il n'y a pas d'image derrière celles-ci ; chacune est son propre fichier.
labels: numbers
spotlight: dim
leader-weight: normal
provenance:
  origin: system
  licence: free
references:
  - title: Marantz SD-60 power supply board
    author: Wikimedia Commons user Retired electrician
    url: https://commons.wikimedia.org/wiki/File:Marantz_SD-60_power_supply_board_02.jpg
    year: '2016'
    note: Domaine public (CC0). Les trois parties ci-dessous sont des recadrages de cette photographie, découpés selon les formes tracées par un auteur.
features:
  - id: electrolytics
    image: board-part-electrolytics.png
    rect: [0.06, 0.12, 0.2292, 0.2806]
    label: Une paire d'électrolytiques
    note: Découpée en rectangle, ce qui est le moins qu'une découpe puisse affirmer - elle dit « cette zone » et rien du contour de ce qu'elle contient.
    colour: rose
  - id: capacitors
    image: board-part-capacitors.png
    poly: [[0.42, 0.1693], [0.5395, 0.0908], [0.6698, 0.15], [0.72, 0.2894], [0.6399, 0.4095]]
    smooth: true
    corners: [2]
    label: Les gros condensateurs et leur dissipateur
    note: Un contour tracé avec un coin. La courbe ajustée arrondit chaque point qu'on lui donne, donc le seul endroit où le contour tourne vraiment doit le dire.
    colour: orange
  - id: low-row
    image: board-part-low-row.png
    poly:
      - [0.2702, 0.6696]
      - [0.3757, 0.7016]
      - [0.4156, 0.7177]
      - [0.4408, 0.7337]
      - [0.4481, 0.7433]
      - [0.4496, 0.7497]
      - [0.4487, 0.7555]
      - [0.4459, 0.7609]
      - [0.4342, 0.7715]
      - [0.4259, 0.7769]
      - [0.3994, 0.7894]
      - [0.343, 0.8089]
      - [0.2702, 0.8298]
    smooth: true
    label: La rangée basse
    note: Tracée à main levée puis simplifiée. Treize sommets là où le pointeur en a émis quatre cents - assez peu pour être relus dans un diff, et lisse parce que la courbe est ajustée à travers eux au lieu de les relier.
    colour: magenta
```

## L'ondulation croît avec la charge et décroît avec la capacité

```canvas
kind: image
src: ripple-vs-load.png
alt: Une courbe de l'ondulation crête à crête en fonction du courant de charge pour trois valeurs de condensateur, montrant une ondulation qui croît linéairement avec le courant
caption: L'ondulation croît avec la charge et décroît avec la capacité. Rien ici n'est gratuit.
```

## La règle empirique, et où elle cède

Pour un redresseur double alternance sur du 50 Hz, le condensateur a environ
10 ms pour combler chaque creux. Cela donne une estimation exploitable.

## Quelle taille doit avoir le condensateur réservoir

```equation
title: Dimensionner le condensateur réservoir
statement: C = I / (2 * f * Vr)
caption: Chaque symbole ici est une décision de conception sauf un, et celui-là, c'est le redresseur que vous avez choisi.
source: N'importe quel ouvrage sur les alimentations ; cette forme est l'approximation de la décharge linéaire.
references:
  - title: The Art of Electronics
    author: Horowitz, P. and Hill, W.
    publisher: Cambridge University Press
    year: '2015'
    locator: 3rd ed., section 1.7.16
    note: L'estimation de l'ondulation qu'utilise ce bloc, avec la même hypothèse de décharge linéaire énoncée explicitement.
  - title: Linear and Switching Voltage Regulator Fundamentals
    author: Texas Instruments
    year: '2011'
    url: https://www.ti.com/lit/an/snva558/snva558.pdf
    locator: SNVA558
    note: Un dimensionnement déroulé face à la tension de décrochage d'un vrai régulateur, d'où vient la limite ci-dessous.
  - title: Mesures sur paillasse, Fenwick Institute
    year: '2026'
    note: Les points de la courbe ondulation-charge plus loin dans cette sous-section. Un réservoir de 4700 uF sur un pont à 50 Hz.
symbols:
  - name: C
    label: Capacité du réservoir
    unit: F
    note: Ce que vous cherchez. Le nombre que vous emportez dans un catalogue.
  - name: I
    label: Courant de charge
    unit: A
    note: Ce que tire le circuit en aval. L'ondulation lui est proportionnelle, donc une alimentation qui paraît propre à vide peut être très sale à pleine charge.
  - name: f
    label: Fréquence du secteur
    unit: Hz
    note: Fixée par la prise murale, pas par vous. 50 Hz ici, 60 Hz ailleurs, et la différence vaut environ 20 pour cent de votre condensateur.
  - name: Vr
    label: Ondulation que vous accepterez
    unit: V
    note: Un budget que vous fixez. La diviser par deux double le condensateur, donc c'est là que se trouve le coût.
  - name: Q
    label: Charge prélevée entre les crêtes
    unit: C
    note: N'apparaît que dans la démonstration. C'est le pont entre l'équation du condensateur et la charge.
  - name: t
    label: Temps entre les crêtes
    unit: s
    note: Le temps pendant lequel le condensateur est livré à lui-même. Le redressement double alternance le divise par deux, et c'est toute la raison pour laquelle le double alternance vaut ses diodes supplémentaires.
  - name: Vpeak
    label: Tension redressée de crête
    unit: V
    note: Le sommet de la dent de scie. Elle n'apparaît que dans la limite — l'équation elle-même n'en a jamais besoin, et c'est exactement pourquoi la limite mérite d'être énoncée.
highlights:
  - coefficient: f
    label: Le 2 du double alternance
    note: Un redresseur double alternance recharge le condensateur deux fois par période du secteur, qui n'a donc à tenir que moitié moins longtemps. Remplacez-le par un simple alternance et ce 2 disparaît — et le condensateur nécessaire double pour exactement la même ondulation.
  - term: 2 * f * Vr
    label: Tout ce par quoi vous divisez le courant
    note: Lisez la formule comme une seule division et elle cesse d'être quatre symboles. Plus de recharges par seconde, ou plus d'ondulation permise, et le condensateur rapetisse.
assumptions:
  - text: Le condensateur se décharge linéairement entre les crêtes.
    breaksWhen: La charge représente une grande part de ce que le condensateur peut fournir, si bien que l'affaissement est une courbe plutôt qu'une rampe.
    severity: simplifying
  - text: L'impulsion de charge est entièrement ignorée.
    breaksWhen: Vous dimensionnez le transformateur ou les diodes, qui voient l'impulsion et non la moyenne.
    severity: limiting
  - text: L'ondulation est petite devant la tension de crête.
    breaksWhen: Vr dépasse environ un cinquième de la crête — au-delà, ce n'est plus une approximation, c'est la mauvaise équation.
    severity: limiting
derivation:
  - statement: Q = C * Vr
    note: La relation qui définit un condensateur, appliquée à l'affaissement que vous êtes prêt à tolérer plutôt qu'à la tension entière.
  - statement: Q = I * t
    note: Pendant ce temps, la charge retire des charges à un rythme constant. Sur un creux, c'est le courant multiplié par le temps.
  - statement: C * Vr = I * t
    note: La même charge, comptée deux fois. Égaler les deux expressions est la seule étape qui fasse vraiment le travail.
  - statement: t = 1 / (2 * f)
    note: Un redresseur double alternance culmine deux fois par période, donc chaque creux dure une demi-période. C'est de là que vient le 2.
  - statement: C = I / (2 * f * Vr)
    note: Substitué et réarrangé pour ce que vous devez acheter.
rearrangements:
  - solveFor: Vr
    note: Donc si le condensateur est ce que vous avez et l'ondulation ce que vous voulez connaître.
  - solveFor: I
    note: Dans l'autre sens encore — quelle charge un condensateur donné supportera pour une ondulation fixée.
examples:
  - label: Typique
    note: Divisez par deux l'ondulation que vous acceptez et ce nombre double. C'est là que se trouve le coût.
    values:
      - name: I
        value: 1
      - name: f
        value: 50
      - name: Vr
        value: 1
  - label: Pire cas
    note: Pleine charge sur un secteur à 50 Hz, le cas le plus lent et donc le plus dur, et un budget d'ondulation qu'un régulateur linéaire tolérera vraiment.
    values:
      - name: I
        value: 3
      - name: f
        value: 50
      - name: Vr
        value: 0.4
boundaries:
  - when: Vr < 0.2 * Vpeak
    label: L'approximation de la décharge linéaire tient
    note: Sous un cinquième de la crête, l'affaissement est assez proche d'une rampe pour qu'on puisse se fier à cette équation.
    kind: valid
graph:
  against: Vr
  domain: [0.1, 3]
  markExamples: true
  hold:
    - name: I
      min: 0.1
      max: 5
      default: 1
    - name: f
      min: 40
      max: 400
      default: 50
  compare:
    name: f
    values: [50, 60, 100, 400]
simulate:
  drive: I
  waveform: square
  amplitude: 1.2
  offset: 1.5
  frequency: 0.4
  seconds: 10
  note: Une charge qui s'allume et s'éteint — et le condensateur qu'il vous faudrait, qui la suit.
```

Ouvrez le banc : l'exemple résolu le calcule, et le volet Hypothèses dit quand
s'en méfier.

## L'impulsion de charge est ce qui mord

Cette équation explique pourquoi les alimentations de laboratoire contiennent de
gros condensateurs.

Le condensateur ne tire du courant qu'au voisinage des crêtes, donc il en tire
*beaucoup* pendant peu de temps. Votre transformateur et vos diodes voient des
courants de crête plusieurs fois supérieurs à la moyenne.

## Retour à la diode à pleine charge

```reveal
seed: diode-current
text: >-
  Cette diode ne conduit rien pendant la majeure partie de la demi-période, puis
  une courte impulsion près de la crête, plusieurs fois la charge de 1 A, pendant
  que le condensateur se recharge. Cette impulsion explique pourquoi sa fiche
  technique donne un courant de crête répétitif à côté du courant moyen.
```

## La pente de l'affaissement est le courant de charge {layout=split}

```plot
title: La tension du condensateur et sa pente
xLabel: Temps sur un cycle d'ondulation (ms)
yLabel: Tension du condensateur (V)
domain: [0, 20]
variable: t
parameters:
  - name: sag
    label: Affaissement en charge
    min: 0
    max: 6
    default: 3
    step: 0.25
    unit: V
curves:
  - expression: 24 - sag * (t / 10 - floor(t / 10))
    label: Tension du condensateur
    tangent: true
markers:
  - at: 10
    label: La crête suivante le recharge
caption: >-
  Faites glisser le curseur le long de la courbe. La tangente est la vitesse de
  décharge, et i = C dV/dt fait du courant de charge cette pente multipliée par
  C : la pente est la lecture.
readout: true
```

## Le modèle correspond-il aux mesures sur paillasse ?

```plot
title: Ondulation en fonction de la capacité, mesurée et modélisée
xLabel: Courant de charge (A)
yLabel: Ondulation, crête à crête (V)
domain: [0, 3]
series:
  - label: Mesures sur paillasse, 4700 uF
    style: points
    fit: linear
    points: |
      0.25, 0.58
      0.50, 1.09
      0.75, 1.66
      1.00, 2.11
      1.50, 3.24
      2.00, 4.31
      2.50, 5.28
      3.00, 6.44
curves:
  - expression: k * x
    label: Prévu, V = I t / C
    dashed: true
parameters:
  - name: k
    label: Pente prévue
    min: 1
    max: 3
    default: 2.13
    step: 0.01
caption: >-
  Les mesures et le modèle sur une même paire d'axes. Faites glisser la pente
  prévue jusqu'à ce que la droite en pointillés se pose sur les données, puis
  comparez-la à la valeur ajustée.
```

## Que fait un plus gros condensateur aux diodes ?

```poe
prompt: Vous doublez la capacité de filtrage pour diviser l'ondulation par deux. Qu'arrive-t-il au courant de crête que les diodes de redressement doivent supporter ?
options:
  - Il est divisé par deux lui aussi
  - Il reste à peu près le même
  - Il augmente
correct: 2
explanation: >-
  Il augmente. Un plus gros condensateur se charge sur une plus courte portion de
  chaque cycle, car il ne tire du courant que lorsque la forme d'onde entrante
  dépasse la tension qu'il tient déjà - et un plus gros condensateur s'affaisse
  moins, donc cette fenêtre est plus étroite. La même charge livrée en moins de
  temps, c'est un courant de crête plus élevé. Le filtrage n'est pas gratuit ;
  vous le payez en contraintes sur les diodes et le transformateur.
```

## Dimensionnez le condensateur de notre alimentation

```checkpoint
instructions: |
  Calculez le condensateur de filtrage de notre alimentation.
  Pont double alternance sur secteur 50 Hz, charge maximale de 2 A, et au plus
  1,5 V crête à crête d'ondulation à cette charge.
items:
  - Notez le temps à combler entre les crêtes
  - Appliquez C = (I x t) / V, en microfarads
  - Arrondissez à la valeur normalisée supérieure
  - Comparez la tension nominale à la crête, pas à l'efficace
```

## Des questions avant de continuer

```qa
scope: chapter
```
