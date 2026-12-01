---
targetMinutes: 25
motivates: La prise murale offre 230 volts alternatifs, et le circuit sur la paillasse veut quelques volts continus que vous avez choisis.
concepts: [step-down]
objectives:
  - Choisir le rapport de transformation d'un transformateur pour la tension dont une alimentation a besoin.
---

# Pourquoi la prise murale n'a pas la bonne tension {size=huge color=primary}

Une alimentation de laboratoire existe pour vous donner une tension que vous avez
[choisie]{color=amber}, à un courant que vous avez [fixé]{color=amber}, à partir
d'une prise qui n'offre ni l'un ni l'autre. Toute la partie 1 consiste à passer
de l'une à l'autre sans rien mettre en feu.

```flow
Commencez par la prise murale derrière vous, et montrez-la du doigt.

[[ask]] Qui ici a déjà branché quelque chose et l'a senti avant de le voir ?

[[pause]]
```

## Quatre étages entre la prise et votre circuit

```canvas
kind: svg
src: block-diagram.svg
alt: Quatre étages en série - transformateur, redresseur, condensateur de filtrage, régulateur - avec la forme d'onde esquissée sous chacun
caption: Toute l'alimentation en quatre étages. Chacun règle exactement un problème.
references:
  - title: Redessiné pour ce cours
    author: Fenwick Institute for Applied Electronics
    year: '2026'
    note: Les noms des étages suivent l'ordre dans lequel on construit une alimentation, pas l'ordre dans lequel un manuel les présente habituellement.
  - title: IEC 60617 graphical symbols for diagrams
    publisher: International Electrotechnical Commission
    url: https://std.iec.ch/iec60617
    note: Les conventions de symboles que suivent les esquisses de formes d'onde.
```

Gardez [le schéma fonctionnel](svg:block-diagram.svg) ouvert pendant que nous
avançons étage par étage.

## Abaisser, redresser, filtrer, réguler

Le secteur fournit une tension alternative élevée ; votre circuit veut une
tension continue, basse et stable. Quatre choses se passent, dans l'ordre :

- **Abaisser** avec un transformateur
- **Redresser**, pour que le courant circule dans un seul sens
- **Filtrer** les passages par zéro
- **Réguler**, pour que la tension tienne quand la charge change {color=muted}

## Un transformateur est une boîte de vitesses pour la tension

```analogy
Une boîte de vitesses ne crée pas de couple : elle troque vitesse contre force,
à puissance égale, moins la chaleur.

Un transformateur troque volts contre ampères : moitié moins de tension, deux
fois plus de courant. Pas de chevaux gratuits.
```

```flow
La boîte de vitesses est l'image à retenir : **la puissance entrante est la puissance sortante**, moins la chaleur.

[[transition]] Passons maintenant au rapport lui-même, et à ce qu'il coûte de l'autre côté.
```

## Ce que le rapport de transformation vous apporte vraiment

```canvas
kind: svg
src: block-diagram.svg
alt: L'étage transformateur du schéma fonctionnel, mis en évidence
caption: Le premier étage, et le seul qui change la tension.
focus: 0.04 0.10 0.24 0.75
```

Le rapport d'un transformateur est fixé par ses enroulements : un primaire de
230 V et un secondaire de 24 V donnent environ 9,6 : 1. Le rapport des courants
va dans l'autre sens, ce que l'on oublie quand on protège le mauvais côté par un
fusible.

## Quel côté porte le plus grand courant ?

```poe
prompt: Un transformateur abaisse 230 V à 23 V. La charge tire 2 A du secondaire. En négligeant les pertes, quel courant circule à peu près dans le primaire ?
options:
  - Environ 0,2 A
  - Environ 2 A
  - Environ 20 A
correct: 0
explanation: >-
  La puissance entrante égale la puissance sortante. Le secondaire fournit
  23 V x 2 A = 46 W, donc le primaire doit fournir les mêmes 46 W sous 230 V,
  soit 0,2 A. La tension a été divisée par dix, donc le courant a été multiplié
  par dix - du côté secondaire. Un fusible choisi pour 2 A et monté au primaire
  ne fondrait jamais.
```

## Avez-vous déjà bobiné un transformateur ?

```poll
question: Avant de continuer - avez-vous déjà bobiné ou rebobiné un transformateur vous-même ?
options:
  - Jamais
  - Une ou deux fois
  - Régulièrement
live: true
```
