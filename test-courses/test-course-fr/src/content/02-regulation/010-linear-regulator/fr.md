---
targetMinutes: 30
objectives:
  - Calculer la chaleur que brûle un régulateur linéaire à partir de son entrée, de sa sortie et du courant de charge.
  - Dire ce qu'est la tension de décrochage, et pourquoi elle fixe la tension que doit donner le transformateur.
motivates: Le filtrage laisse une ondulation, et une charge veut une tension qui ne bouge pas du tout.
concepts: [linear-regulation]
---

# Le régulateur linéaire, et ce qu'il coûte

Un régulateur linéaire maintient sa sortie stable en brûlant la différence.
Cette phrase est tout le compromis de conception, et tout le reste de cette
sous-section en découle.

## Comment la boucle de rétroaction tient la sortie

```canvas
kind: svg
src: regulator-schematic.svg
alt: Un transistor ballast monté en série, avec un diviseur de rétroaction, un amplificateur d'erreur et une référence, qui alimente une charge
caption: Le régulateur classique à ballast en série. Le transistor est une résistance variable que la boucle de rétroaction ajuste.
```

L'amplificateur d'erreur compare une fraction de la sortie à une référence fixe
et pilote le transistor ballast pour les maintenir égales. Si la sortie baisse,
l'amplificateur fait davantage conduire le transistor. Si elle monte, il relâche.

## Le prix de rester éveillé

La boucle de rétroaction fonctionne que quelque chose soit branché ou non, et
c'est ce que vous dit le [courant de repos](glossary:quiescent-current) d'une
fiche technique : le prix pour garder le régulateur éveillé, payé en continu.

## Où va la chaleur

Le transistor ballast encaisse la différence entre l'entrée et la sortie tout en
portant tout le courant de charge. C'est une puissance réelle, et elle part en
chaleur :

**P = (V_in − V_out) × I_load**

## Trente watts brûlés pour en fournir dix

Une alimentation réglée sur 5 V à 2 A depuis un rail de 20 V dissipe
(20 − 5) × 2 = **30 W** pour en fournir 10 : trois fois ce qui atteint la charge.
Son dissipateur doit convenir au pire cas.

## Évacuer la chaleur du transistor

```drawing
title: Par où sort la chaleur du régulateur
src: shared/drawings/pass-transistor-heatsink.benchdrawing
alt: Un dissipateur à ailettes vu de profil, avec la languette métallique d'un transistor ballast boulonnée à plat contre le dessous de sa base, et deux flèches qui montent le long des ailettes pour montrer la chaleur qui s'en va vers le haut.
caption: Construit en quatre étapes, comme vous le dessineriez au tableau.
```

## Tournez le bouton et regardez la chaleur

```plot
title: Où va la puissance quand vous tournez le bouton
xLabel: Tension de sortie réglée (V)
yLabel: Puissance (W)
domain: [0, 24]
parameters:
  - name: vin
    label: Rail d'entrée
    min: 8
    max: 30
    default: 20
    step: 0.5
    unit: V
  - name: i
    label: Courant de charge
    min: 0
    max: 3
    default: 2
    step: 0.1
    unit: A
curves:
  - expression: (vin - x) * i
    label: Brûlée dans le ballast
    colour: amber
    fill: true
  - expression: x * i
    label: Fournie à la charge
    colour: teal
markers:
  - at: 5
    label: Réglage 5 V
animate:
  parameter: vin
  seconds: 7
  mode: bounce
  autoplay: true
caption: >-
  Appuyez sur lecture, ou faites glisser le rail vous-même. La zone ambre est la
  chaleur que détruit le régulateur : regardez-la respirer pendant que le rail
  balaie.
```

## Que brûle-t-il à 15 V ?

```flash
question: Même alimentation, réglée maintenant sur 15 V à 2 A depuis le même rail de 20 V. Que dissipe le transistor ballast ?
options:
  - 10 W
  - 30 W
  - 40 W
correct: 0
timerSeconds: 30
```

## Au plus chaud au réglage le plus bas

La dissipation est maximale quand la sortie est réglée *bas*, à l'opposé de ce
que la plupart des gens attendent. Une alimentation de laboratoire est au plus
chaud quand elle fournit 1 V à une charge exigeante, pas 30 V à une charge facile.

## Un robinet, pas une boîte de vitesses

```analogy
Un régulateur linéaire est un robinet sur une conduite sous pression : le débit
voulu, l'excès de pression détruit en chaleur et en bruit.

Un régulateur à découpage est une boîte de vitesses : il convertit l'excès au
lieu de le détruire ; plus froid, mais plus bruyant.
```

## Décrochage et marge

Un régulateur a besoin de marge. La [tension de décrochage](glossary:dropout-voltage)
est la différence minimale entre l'entrée et la sortie ; en dessous, la sortie
suit l'entrée vers le bas, ondulation comprise.

L'ondulation grignote votre [marge](glossary:headroom). L'entrée au **fond de
chaque creux** doit dépasser le décrochage, pas seulement la moyenne.

## Celui-ci régule-t-il proprement ?

```poe
prompt: Un régulateur dont la tension de décrochage est de 2 V doit sortir 12 V. Son entrée vaut 14,5 V en moyenne avec 2 V crête à crête d'ondulation. Régule-t-il proprement ?
options:
  - Oui - la moyenne dépasse 14 V
  - Non - les creux de l'ondulation passent sous le décrochage
  - Seulement au-dessus de la demi-charge
correct: 1
explanation: >-
  Non. La moyenne est de 14,5 V, mais l'ondulation oscille de +/- 1 V autour,
  donc les creux descendent à 13,5 V. Le décrochage exige 12 + 2 = 14 V, donc
  pendant une partie de chaque cycle le régulateur ne régule pas et l'ondulation
  passe tout droit en sortie. Concevez pour le creux, jamais pour la moyenne.
```

## Vos questions sur le régulateur

```qa
scope: subsection
```

## Qu'est-ce qui augmente la dissipation ?

```multi-select
question: Lesquels de ces changements augmentent la dissipation dans le transistor ballast d'un régulateur linéaire ?
options:
  - Augmenter la tension d'entrée
  - Augmenter le courant de sortie
  - Augmenter la tension de sortie
  - Ajouter un plus gros condensateur de filtrage
correct: [0, 1]
explanation: >-
  La dissipation vaut (Ve - Vs) x Is. Augmenter Ve élargit la chute, et augmenter
  le courant la multiplie. Augmenter Vs réduit la chute et la diminue. Le
  condensateur change l'ondulation, pas la dissipation moyenne.
```
