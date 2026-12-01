---
targetMinutes: 20
objectives:
  - Nommer ce que chaque étage de l'alimentation échange, et où la conception atteint ses limites.
---

# Ce que vous avez construit, et ce que vous changeriez

Vous avez maintenant une alimentation qui abaisse, redresse, filtre, régule et
protège — et, plus utile encore, vous savez ce que coûte chaque étage.

Le fil conducteur à retenir : **chaque étage échange une chose contre une autre,
et aucun n'est gratuit.**

## Ce que chaque étage cède

- Le transformateur échange des volts contre des ampères
- Le pont échange deux chutes de diode contre la moitié de la capacité de filtrage
- Le condensateur échange l'ondulation contre le courant de crête des diodes

## Et les deux derniers étages

- Le régulateur échange de la chaleur contre de la stabilité
- La limite de courant échange le fonctionnement pendant un défaut contre la survie

## L'appareil terminé, en charge

```canvas
kind: video
src: full-load-test.mp4
timestamp: 0
caption: L'appareil terminé sous un échelon de charge de 2 A, avec la sortie à l'oscilloscope.
```

Deux questions de la banque du cours suivent l'analogie, posées par référence et
fixées à la version contre laquelle ce cours a été écrit.

## Un instrument est un argument sur des compromis

```analogy
Un instrument terminé est un argument sur les compromis avec lesquels vous avez
accepté de vivre. Quelqu'un qui lira votre schéma dans cinq ans lira cet
argument, pas les composants.

Les annotations du dessin comptent donc autant que le dessin.
```

## De combien le dissipateur s'échauffe-t-il

```numeric
ref: heatsink-rise@1
```

## D'où vient la chaleur du régulateur

```multi-select
ref: regulator-heat@1
```

## Où cette conception atteint ses limites

<!-- La même liste que l'anglais : « Pas de mesure à distance » imbrique une liste, qui
     atteint le mur (M76b). La citation sous « Le rendement » n'est pas reprise ici : une
     citation dans un élément de liste n'est jamais conservée (content-not-kept, l'un des
     avertissements de l'anglais), donc la traduire ne ferait que répéter l'avertissement. -->

- **Le rendement est médiocre.** Aux réglages bas, c'est surtout un radiateur.
- **Pas de mesure à distance.** Elle régule aux bornes, pas à la charge.
  - La mesure à la charge demande deux fils de plus.
- **Une seule sortie.** Des rails symétriques demandent une autre alimentation.
- **Une limite lente.** Elle survit aux courts-circuits, pas aux transitoires.

## Construisez-la vous-même

```assignment
title: Construisez-la et mesurez-la
prompt: Construisez l'alimentation, mesurez son ondulation à 200 mA, et expliquez pourquoi elle est ce qu'elle est.
submit: file
maxMarks: 10
rubric:
  - criterion: Elle régule à 200 mA
    marks: 4
  - criterion: L'ondulation est accompagnée de son étendue
    marks: 3
  - criterion: L'explication suit
    marks: 3
due: P7D
dueFrom: subsection
```

## Des questions sur tout ce que nous avons vu

```qa
scope: all
```

## Avant de partir

```exit-survey
title: Avant de partir
questions:
  - prompt: À quel point vous sentez-vous à l'aise pour dimensionner un dissipateur pour une dissipation connue ?
    type: rating
    scaleMax: 5
  - prompt: Sur quel étage aimeriez-vous le plus passer une heure de plus ?
    type: choice
    options:
      - Le transformateur et le redresseur
      - Le filtrage et l'ondulation
      - La boucle du régulateur
      - La limitation de courant et la protection
      - La conception mécanique et thermique
  - prompt: Quelle est une chose qui a été expliquée moins clairement qu'elle n'aurait dû l'être ?
    type: text
    maxLength: 400
```
