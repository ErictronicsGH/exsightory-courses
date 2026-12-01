---
targetMinutes: 30
objectives:
  - Expliquer comment une limite de courant transforme une sonde en court-circuit en simple contretemps.
  - Distinguer la limitation à courant constant de la limitation à repli par sa courbe.
motivates: Une alimentation régulée pousse tout le courant qu'une erreur sur la paillasse lui demande.
concepts: [current-limiting]
---

# La limitation de courant : la fonction qui sauve la carte

Une alimentation de laboratoire sans limite de courant est un appareil qui
transforme les petites erreurs en erreurs coûteuses. La limite est ce qui fait
d'une sonde en court-circuit un simple contretemps plutôt qu'un prototype détruit.

## Deux façons de limiter le courant

```canvas
kind: image
src: limit-curves.png
alt: Deux courbes de sortie - la limitation à courant constant, qui maintient le courant à plat pendant que la tension s'effondre, et la limitation à repli, où le courant baisse à mesure que le défaut s'aggrave
caption: Courant constant contre repli. La différence compte surtout dans un court-circuit franc.
```

## Courant constant

Sous la limite, l'alimentation est une source de tension ; à la limite, une
source de courant, et la tension baisse pour s'adapter à la charge. Réglez 1 A
dans un court-circuit : 1 A sous presque 0 V.

Sûr pour la charge, mais c'est le **pire cas du régulateur** : dissipation maximale.

## Essayez la limite sur une plaque d'essai

```bench
title: Réglez la limite, puis chargez-la
package: "@exsight/bench-breadboard@0.2.8"
work: shared/benches/bench-supply.breadboard
alt: Une alimentation de laboratoire sur une plaque d'essai, réglée sur 5 V avec sa limite de courant à 0,1 A, et une charge entre ses bornes.
caption: La limite que vous réglez est le maximum que la charge peut tirer, quoi qu'elle demande.
```

## Éclairez le chemin

```challenge
title: Éclairez le chemin
package: "@exsight/bench-breadboard@0.2.8"
work: shared/benches/ldr-current.breadboard
alt: Une alimentation de laboratoire à 5 V à côté d'une plaque d'essai vide, et une photorésistance à placer pour que l'alimentation y fasse passer 0,35 mA.
caption: Une charge bien en dessous de la limite ne tire que ce dont elle a besoin, et la limite n'agit jamais.
```

## Que se passe-t-il dans un court-circuit franc ?

```poe
prompt: Une alimentation réglée sur 20 V avec une limite de 1 A est court-circuitée à ses bornes de sortie. Le rail d'entrée est à 25 V. Que dissipe maintenant le transistor ballast ?
options:
  - Environ 5 W, comme avant
  - Environ 20 W
  - Environ 25 W
correct: 2
explanation: >-
  Environ 25 W. En court-circuit, la sortie est proche de 0 V, donc le transistor
  ballast encaisse la totalité des 25 V d'entrée pendant que la limite tient le
  courant à 1 A. Cela fait 25 W - bien plus que les 5 W qu'il dissipait en
  régulation normale. Un court-circuit est le moment le plus dur pour le
  régulateur, pas le plus facile, et c'est précisément pour cela que le repli
  existe.
```

## Le repli

Le [repli](glossary:foldback) abaisse la limite à mesure que la sortie baisse, si
bien qu'un court-circuit franc consomme *moins* qu'une légère surcharge, ce qui
garde le transistor ballast dans sa zone de fonctionnement sûre.

Un fort appel de courant ressemble à un défaut : l'alimentation se replie et ne
démarre jamais. Les lampes et les charges capacitives en souffrent le plus.

## Quelle limite chauffe le moins ?

```flash
question: On place un court-circuit franc en sortie. Quel type de limite laisse le transistor ballast le plus froid ?
options:
  - Le courant constant, maintenu à la pleine limite
  - Le repli, qui abaisse la limite quand la tension de sortie baisse
  - Aucun des deux, car un court-circuit ne consomme aucun courant
correct: 1
timerSeconds: 30
onWrong: relearn
relearnFrom: 02-regulation-current-limit
why: Qu'est-ce qui vous a fait choisir celle-là ?
```

## Réglez notre limite et prouvez-la

```checkpoint
instructions: |
  Réglez la limite de l'alimentation que nous construisons, et prouvez qu'elle fonctionne.
  Utilisez une charge fictive résistive, pas une vraie carte.
items:
  - Réglez la sortie sur 12 V, sans charge
  - Réglez la limite de courant sur 500 mA
  - Chargez-la jusqu'à ce que l'alimentation entre en limitation, et notez la tension à laquelle cela arrive
  - Court-circuitez la sortie à travers un ampèremètre et vérifiez que le courant tient à la limite
  - Calculez la dissipation du transistor ballast à ce moment-là
```

## Une limite vous a-t-elle déjà sauvé ?

```poll
question: Sur votre propre paillasse, combien de fois une limite de courant vous a-t-elle vraiment sauvé ?
options:
  - Jamais - je n'en utilise pas
  - Une ou deux fois
  - Plus souvent que je ne veux l'admettre
```

## Ce que notre alimentation brûle dans un court-circuit

```numeric
question: L'alimentation est réglée sur 12 V en sortie et tient une limite de 500 mA dans un court-circuit franc. Le continu brut à l'entrée du transistor ballast est de 18 V. Que dissipe le transistor, en watts ?
correctAnswer: 9
tolerance: 0.5
unit: W
explanation: >-
  Dans un court-circuit, la sortie est à 0 V, donc les 18 V entiers sont aux
  bornes du transistor pendant que la limite tient le courant à 500 mA.
  P = 18 x 0,5 = 9 W. C'est le pire cas, et c'est pourquoi la limite et le
  dissipateur sont une seule et même décision.
```
