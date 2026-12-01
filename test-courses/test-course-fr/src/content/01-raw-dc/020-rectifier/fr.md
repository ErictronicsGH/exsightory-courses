---
targetMinutes: 25
objectives:
  - Distinguer un redresseur simple alternance d'un pont double alternance par la forme d'onde qu'il donne.
motivates: La sortie du transformateur oscille toujours dans les deux sens, et rien sur la paillasse ne fonctionne avec ça.
concepts: [rectification]
---

# Le redressement : un seul sens

Le redresseur est le premier endroit où l'alimentation d'un débutant se trompe
d'habitude, parce que deux des trois montages courants se ressemblent presque sur
le papier et se comportent très différemment sur la paillasse.

## La même entrée dans trois montages

```canvas
kind: image
src: rectifier-waveforms.png
alt: Trois courbes superposées montrant la même entrée alternative après un redressement simple alternance, en pont double alternance et à point milieu
caption: La même entrée, trois montages. Regardez où la sortie touche zéro.
```

## Simple alternance

Une diode. Elle laisse passer l'alternance positive et bloque la négative : vous
avez du courant la moitié du temps et rien l'autre moitié. C'est bon marché,
c'est simple, et cela gaspille la moitié de ce que vous avez payé pour le
transformateur.

## Pont double alternance

Quatre diodes. Les deux alternances du cycle sont utilisées, donc la sortie
touche zéro deux fois par cycle au lieu de rester à zéro la moitié du temps. Cela
double la fréquence d'ondulation, ce qui divise par deux la capacité nécessaire
en aval pour la même [ondulation](glossary:ripple).

## Ce que coûte le pont : 2V~F~ et I^2^R

Deux chutes de diode sur le chemin au lieu d'une : environ 1,4 V de perdu, donc
V~out~ ≈ V~peak~ − 2V~F~. L'enroulement paie aussi : sa perte croît en I^2^R,
donc diviser l'ondulation par deux ne divise pas la chaleur par deux.

## Jusqu'où le condensateur se charge-t-il ?

```flash
question: Un pont redresseur est alimenté par un secondaire de 12 V~RMS~. À peu près jusqu'à quelle tension continue de crête le condensateur de filtrage se charge-t-il ?
options:
  - Environ 8,6 V, V~RMS~ ÷ √2
  - Environ 12 V, V~RMS~ lui-même
  - Environ 15,6 V, V~RMS~ × √2 − 2V~F~
  - Environ 24 V, 2 × V~RMS~
correct: 2
timerSeconds: 45
```

## Imaginez une diode à pleine charge

```thought-seed
id: diode-current
text: >-
  Imaginez l'alimentation qui fournit 1 A constant, et une sonde de courant sur
  une diode du pont. Sur une demi-période du secteur, à quoi ressemble le
  courant dans cette diode ? Vaut-il jamais 1 A constant ?
```

## Un pont est un tourniquet à péage

```analogy
Un pont redresseur est un tourniquet qui envoie les gens arrivant de l'une ou
l'autre direction dans un unique couloir à sens unique. Personne n'est refoulé,
mais chacun paie un petit péage au passage, et avec un pont chacun paie deux
fois.
```

## Ce qu'il faut lire sur la fiche technique de la diode

```canvas
kind: pdf
src: diode-datasheet.pdf
page: 1
caption: La fiche technique du redresseur. Nous voulons la tension directe et le courant direct moyen.
```

## Savez-vous choisir un redresseur et le justifier ?

```quiz
title: Vérification - choisir un redresseur
number: "1"
objective: Savoir choisir une topologie de redresseur et justifier ce choix
timerSeconds: 240
questions:
  - prompt: Comparé au simple alternance, un pont double alternance produit une ondulation à...
    options:
      - La moitié de la fréquence
      - La même fréquence
      - Deux fois la fréquence
    correct: 2
  - prompt: Le principal coût d'un pont par rapport à un redresseur à point milieu est...
    options:
      - Deux chutes de diode au lieu d'une
      - Deux fois plus d'ondulation
      - Un transformateur plus gros
    correct: 0
  - prompt: La tension inverse de crête compte parce que...
    options:
      - Elle fixe la température de la diode
      - Une diode incapable de bloquer la crête inverse claquera en court-circuit
      - Elle détermine le courant de sortie
    correct: 1
```
