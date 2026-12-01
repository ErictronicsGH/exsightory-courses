---
targetMinutes: 30
objectives:
  - Dire pourquoi le dissipateur fixe la taille du boîtier.
---

# Le boîtier, et pourquoi il n'est pas un détail

La conception mécanique d'une alimentation de laboratoire, c'est la conception
thermique sous une autre casquette. Le dissipateur est la raison pour laquelle le
boîtier a la taille qu'il a.

## La pièce autour de laquelle le boîtier est construit

```model
title: Le support du dissipateur
src: heatsink-bracket.stl
alt: Le support du dissipateur du transistor ballast, un bloc à ailettes avec deux oreilles de fixation et une plage pour le transistor.
caption: Le support du dissipateur. Chaque cote ci-dessous est mesurée sur le modèle, pas saisie.
units: mm
parts:
  - id: bracket
    name: Support
    note: Une seule pièce pliée. Les ailettes, la plage et les oreilles sont toutes le même morceau d'aluminium.
views:
  - id: pad
    name: La plage du transistor
    from: [0.2, 0.8, 0.6]
    target: bracket
    zoom: 1.6
  - id: fins
    name: Le long des ailettes
    from: [1, 0.05, 0]
measures:
  - id: height
    name: Hauteur des ailettes
    part: bracket
    of: height
  - id: envelope
    name: Encombrement total
    part: bracket
    of: bbox
tour:
  - view: iso
    note: Commencez ici. Demandez-leur dans quel sens il se monte avant de le leur dire.
  - view: fins
    note: Les ailettes doivent être verticales, sinon la cheminée ne fonctionne pas.
  - view: pad
    note: Et cette face doit être plane. Un interstice rempli d'air est un isolant.
```

## Trois contraintes qui s'opposent

Trois contraintes s'opposent dans cette pièce :

- Le transistor a besoin de **surface de contact** et d'un chemin thermique court jusqu'aux ailettes
- Les ailettes ont besoin d'**air** : du dégagement, et une orientation qui laisse agir la convection
- Le support doit **tenir le transistor à plat** : une lame d'air isole

## Le boîtier, fermé, tel qu'il arrive

```canvas
kind: model3d
src: enclosure.glb
alt: Le boîtier en tôle fermé, sans rien de nommé dessus - un modèle à retourner avant de l'ouvrir.
caption: Fermé, et sans annotation. Tournez-le ; rien à l'extérieur ne vous dit ce qu'il y a dedans.
```

Avant de le démonter, le voici fermé, tel qu'il arrive : un maillage et rien
d'autre, à retourner.

## Ouvrir le boîtier, c'est la leçon

```model
title: Le boîtier, ouvert
src: enclosure.glb
alt: Un boîtier en tôle dont le couvercle pivote vers l'arrière pour révéler la carte à l'intérieur, posée sur quatre entretoises au-dessus du fond.
caption: Montrer du doigt une boîte fermée n'apprend rien. L'ouvrir, c'est la leçon.
units: mm
ghost: true
parts:
  - id: body
    name: Corps
    match:
      - node: Enclosure/Body
      - near: [60, 30, 40]
        within: 0.05
  - id: lid
    name: Couvercle
    colour: amber
    note: Il ne porte rien, c'est pourquoi il peut faire 3 mm et être articulé plutôt que boulonné.
    match:
      - node: Enclosure/Lid
      - near: [60, 61.5, 40]
        within: 0.05
  - id: board
    name: Carte
    colour: teal
    note: Ce que cachait le couvercle, et la seule pièce ici qui chauffe.
    match:
      - node: Enclosure/PCB
      - near: [60, 14.8, 40]
        within: 0.05
  - id: standoffs
    name: Entretoises
    colour: orange
    note: Onze millimètres d'air sous la carte, son seul chemin de refroidissement.
    match:
      - node: Standoff
        all: true
views:
  - id: inside
    name: Intérieur
    from: [0.35, 0.8, 0.5]
  - id: end-on
    name: De bout
    from: [1, 0.08, 0]
joints:
  - id: lid-hinge
    type: hinge
    name: Couvercle
    parts: [lid]
    axis: [-1, 0, 0]
    origin: [0, 60, 0]
    range: [0, 110]
    home: 0
poses:
  - id: closed
    name: Fermé
    joints:
      lid-hinge: 0
  - id: open
    name: Ouvert
    joints:
      lid-hinge: 110
explode:
  groups:
    - id: board-stack
      parts: [board, standoffs]
section:
  axis: z
  offset: 0.5
measures:
  - id: standoff-air
    name: Air sous la carte
    from: [16, 3, 16]
    to: [16, 14, 16]
  - id: wall
    name: Épaisseur de paroi
    from: [0, 30, 40]
    to: [3, 30, 40]
tour:
  - pose: closed
    view: iso
    note: Voilà à quoi il ressemble sur la paillasse. Rien à voir, et c'est le but.
  - pose: open
    view: inside
    note: Cent dix degrés, c'est le maximum avant que le couvercle ne bute sur le presse-étoupe.
  - pose: open
    part: board
    note: Et voici la carte. Demandez-leur ce qui la tient au-dessus du fond avant de le leur montrer.
  - pose: open
    part: standoffs
    note: Onze millimètres. Cet espace est tout le chemin de refroidissement de la face inférieure.
  - pose: open
    explode: 0.5
    note: Démontez-le. La carte et les entretoises partent ensemble, car l'espace est une propriété de la paire - pas de l'une ou de l'autre.
  - view: end-on
    section:
      axis: z
      offset: 0.5
    note: Coupez-le. Trois millimètres de paroi partout, et vous voyez la lame d'air en coupe.
```

## Déplacer quelque chose, avec précision

La seule pièce mobile de l'alimentation qui mérite qu'on en parle n'est pas dans
le boîtier : c'est le curseur du réglage grossier. Voici donc le cas général, une
platine linéaire : sa vis-mère est le seul mécanisme du kit qui transforme un
nombre en deux mouvements.

## Une commande, deux mouvements

```model
title: Une platine linéaire
src: stage.glb
alt: Une platine linéaire - une vis-mère qui tourne dans deux paliers, un chariot qui la suit sur deux rails, et une sonde sur le chariot.
caption: Une commande, deux mouvements. Tournez la vis et le chariot se déplace ; la sonde le suit.
units: mm
parts:
  - id: base
    name: Socle
    match:
      - node: Stage/Base
      - near: [80, 4, 30]
        within: 0.05
  - id: rails
    name: Rails
    note: Il y en a deux, et l'exportateur leur a déjà donné des noms différents.
    match:
      - node: Rail
        all: true
  - id: screw
    name: Vis-mère
    colour: amber
    note: Quatre millimètres de course par tour, et c'est tout le couplage.
    match:
      - node: Stage/Leadscrew
      - near: [80, 20, 30]
        within: 0.05
  - id: carriage
    name: Chariot
    colour: teal
    note: Il suit la vis. Rien ici n'est entraîné, sauf la vis elle-même.
    match:
      - node: Stage/Carriage
      - near: [46, 22, 30]
        within: 0.05
  - id: probe
    name: Sonde
    colour: orange
    note: Et elle suit le chariot - une chaîne à trois maillons, donc la sonde bouge parce que la vis a tourné.
    match:
      - node: Stage/Probe
      - near: [46, 46, 30]
        within: 0.05
views:
  - id: along
    name: Le long de la vis
    from: [0.95, 0.2, 0.24]
  - id: over
    name: Vue de dessus
    from: [0.25, 0.9, 0.35]
joints:
  - id: screw-turn
    type: screw
    name: Vis d'avance
    parts: [screw]
    axis: [1, 0, 0]
    origin: [6, 20, 30]
    range: [0, 1080]
    home: 0
    lead: 4
  - id: carriage-ride
    type: slider
    name: Chariot
    parts: [carriage]
    axis: [1, 0, 0]
    range: [0, 12]
  - id: probe-ride
    type: fixed
    name: Sonde
    parts: [probe]
    on: carriage-ride
poses:
  - id: home
    name: Origine
    joints:
      screw-turn: 0
      carriage-ride: 0
  - id: three-turns
    name: Trois tours
    joints:
      screw-turn: 1080
      carriage-ride: 12
measures:
  - id: travel
    name: Longueur des rails
    part: rails
    of: width
  - id: stack
    name: Hauteur totale
    part: base
    of: bbox
section:
  axis: x
  offset: 0.3
tour:
  - view: iso
    pose: home
    note: Demandez-leur de combien le chariot avance pour un tour avant de le leur dire.
  - view: along
    pose: three-turns
    note: Trois tours, quatre millimètres chacun. Douze millimètres, et la sonde a suivi.
  - view: over
    part: probe
    note: La sonde ne touche jamais la vis. Elle suit le chariot, qui suit la vis.
```

Une `screw` est la seule articulation qui fait deux choses à partir d'un nombre,
comme un boulon. Le `lead` est l'avance par tour, le nombre gravé sur la pièce :
trois tours à 4 mm par tour font avancer le chariot de douze millimètres.

## La sonde bouge parce que le chariot a bougé

La sonde n'a pas de commande propre. Elle est `fixed` **sur** le chariot, donc
elle bouge parce que le chariot a bougé, et c'est à cela que sert une chaîne.

## Un dissipateur est une cheminée, pas une éponge

```analogy
Un dissipateur n'est pas une éponge qui absorbe la chaleur. C'est une cheminée.

La chaleur part dans l'air en mouvement : les ailettes ont besoin de place pour
que l'air chaud sorte et que l'air frais entre. Ailettes horizontales, c'est une
cheminée couchée.
```

## Le dimensionner honnêtement

Le pire cas de la partie 2 est de **30 W** ; chaque étape de la jonction à l'air
ajoute une résistance, en °C/W.

À 2 °C/W au total dans une pièce à 25 °C, la jonction est à
25 + (30 × 2) = **85 °C**, avec peu de marge pour une pièce chaude.

## Ce que vous apporte un meilleur dissipateur

```flash
question: Les mêmes 30 W à travers un dissipateur de 1,2 C/W, dans une pièce à 25 C. À peu près quelle température de jonction ?
options:
  - Environ 36 C
  - Environ 61 C
  - Environ 90 C
correct: 1
timerSeconds: 40
```

## Vérifiez le support avant de couper quoi que ce soit

```checkpoint
instructions: |
  Vérifiez le support par rapport au transistor que vous avez réellement, avant
  de couper quoi que ce soit. Mesurez - ne vous fiez pas au dessin.
items:
  - Vérifiez que l'entraxe des trous de fixation correspond au boîtier de votre transistor
  - Vérifiez que la plage est plane, et ébavurez-la si elle ne l'est pas
  - Vérifiez que les ailettes seront verticales dans l'orientation finale
  - Laissez au moins 20 mm de dégagement au-dessus et au-dessous des ailettes
  - Prévoyez la rondelle isolante - la languette est généralement au potentiel du collecteur
```
