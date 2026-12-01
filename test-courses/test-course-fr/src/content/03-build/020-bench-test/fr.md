---
targetMinutes: 30
objectives:
  - Mettre en route une nouvelle alimentation dans un ordre qui la protège.
  - Lire l'ondulation à l'oscilloscope, en charge.
---

# La mise en route, sans laisser sortir la fumée

La première mise sous tension est le moment d'être lent et méthodique. Toute
cette sous-section suppose que l'alimentation est sur la paillasse, à vide, et
qu'on ne lui fait pas encore confiance.

## Rien de précieux sur la paillasse

```canvas
kind: image
src: test-setup.png
alt: Une disposition de banc d'essai avec l'alimentation testée, une charge fictive, un multimètre aux bornes de la sortie et une sonde d'oscilloscope sur l'ondulation
caption: Le banc de mise en route. Charge fictive, multimètre, oscilloscope - et rien de précieux branché.
```

## L'ordre qui compte

1. **Continuité, hors tension.** Pas de court-circuit entre la sortie et la masse.
2. **Continu brut seul.** Régulateur retiré ; le condensateur atteint la crête prévue.
3. **Régulateur en place, sans charge.** La sortie tient ; le ballast reste froid.

## Puis la charger, puis la limiter

4. **Charge fictive, lentement.** Montez le courant en surveillant le dissipateur.
5. **Test de limite, délibérément.** Court-circuit à travers un ampèremètre.

## Une vérification avant vol, pas un vol d'essai

```analogy
Mettre en route une alimentation, c'est une check-list avant vol, pas un vol
d'essai : chaque point dans l'ordre, chacun supposant le précédent validé.

Sautez à l'étape quatre, et l'alimentation devient testeur de fusibles.
```

## Dimensionnez la charge fictive avant de la construire

```canvas
kind: widget
src: shared/widgets/ohms-law/index.html
caption: Calculez la résistance de votre charge fictive et sa puissance avant de la construire.
```

Puis montez-la sur la plaque d'essai avant de lui confier l'alimentation.

## La même charge, montée sur une plaque d'essai

```bench
title: Monter la charge fictive sur une plaque d'essai
package: "@exsight/bench-breadboard@0.2.8"
alt: Une plaque d'essai avec l'alimentation de laboratoire, une résistance de puissance entre ses rails, et deux cordons vers le multimètre.
caption: La même charge que vous venez de dimensionner, montée et alimentée.
```

## Lire l'ondulation

Avec un oscilloscope sur la sortie à pleine charge, cherchez deux choses. Une
[ondulation](glossary:ripple) basse fréquence au double de la fréquence du
secteur, c'est le condensateur de filtrage qui parle.

Le bruit haute fréquence par-dessus vient de la boucle du régulateur, ou de la
masse de votre sonde, et les deux se confondent facilement.

## Est-ce du bruit, ou votre fil de masse

```poe
prompt: Vous voyez 200 mV de bruit sur la sortie. Rapprocher la pince de masse de la sonde des bornes de sortie le fait tomber à 20 mV. Que mesuriez-vous ?
options:
  - Une vraie ondulation de sortie que la masse plus courte a réglée
  - Surtout un artefact de mesure dû au fil de masse
  - Un régulateur défectueux qui s'est maintenant stabilisé
correct: 1
explanation: >-
  Surtout un artefact de mesure. Un long fil de masse est une boucle de fil, et
  une boucle de fil près d'une alimentation qui commute du courant par
  impulsions capte une tension qui n'a rien à voir avec votre sortie.
  L'alimentation n'a pas changé - seule la mesure a changé. Des valeurs
  d'ondulation relevées avec une longue pince de masse ne sont pas tant fausses
  que dénuées de sens.
```

## Le multimètre change la tension qu'il lit

```circuit
title: Pourquoi le multimètre change la lecture
circuit: circuits/divider-loading.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de dix volts aux bornes de deux résistances d'un mégohm en série, avec un multimètre portable branché aux bornes de celle du bas.
caption: Un portable de 10 MΩ sur un diviseur de 1 MΩ. La lecture n'est pas la tension.
# One fence carries the author's choice of analyses (M25-14), as in en.md.
analyses: [voltage, current]
# And one question (M64h-iv), which a classroom wall says in place of the title.
question: Pourquoi le multimètre lit-il moins que ce que donne le diviseur ?
reveal:
  part: M1
  show: input_loading
predict:
  prompt: Deux résistances égales divisent dix volts. Que lit le portable aux bornes de celle du bas ?
  options:
    - Cinq volts - le diviseur est symétrique
    - Un peu moins de cinq volts
    - Un peu plus de cinq volts
    - Dix volts, car le multimètre est sur le retour de l'alimentation
  correct: 1
```

## La pince décide de quelle mesure il s'agit

```circuit
title: L'endroit où va la pince décide de ce que vous avez mesuré
circuit: circuits/divider-differential.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de dix volts aux bornes de deux résistances d'un mégohm en série. Une sonde touche le nœud du haut à angle droit du fil, et son cordon de référence va à la jonction entre les deux résistances plutôt qu'à la référence du circuit, si bien que le portable lit la chute aux bornes de la résistance du haut.
caption: Le même diviseur, le même multimètre. La pince est sur le nœud milieu, donc la lecture est celle de la résistance du haut - et c'est sur le schéma que vous pouvez le voir.
```

Déplacez la pince de référence et vous avez changé de mesure. Avec la pince sur
le nœud milieu, le multimètre est aux bornes de la résistance du haut, et son
nombre est une réponse tout à fait valable à une question que personne n'a posée.

## Dans la branche, ou autour

```circuit
title: Deux façons de lire un courant, et ce que coûte chacune
circuit: circuits/branch-current.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de dix volts qui alimente une résistance de cent ohms. Un ampèremètre est placé dans la branche entre les deux, et une pince ampèremétrique est refermée autour du même conducteur plus loin, le touchant sans le couper.
caption: Les deux instruments lisent la même branche. Un seul est dedans.
reveal:
  part: A1
  show: burden_voltage
predict:
  prompt: Faites passer le shunt de 10 mΩ à 10 Ω. Qu'arrive-t-il à la lecture ?
  options:
    - Inchangée ; l'alimentation et la résistance la fixent
    - Elle baisse ; le shunt vaut un dixième du circuit
    - Elle monte ; un plus gros shunt fait chuter plus de tension
    - Elle baisse, et la pince est d'accord
  correct: 1
```

## Le shunt de l'ampèremètre est dans le circuit

Un ampèremètre se place *dans* la branche, donc son shunt est une résistance que
vous avez ajoutée : augmentez-la et le courant baisse.

## Une pince n'ajoute rien, et paie en résolution

Une pince se place *autour* du conducteur et n'ajoute rien : résolvez le banc
avec et sans elle et chaque nombre est identique. Elle coûte en résolution : une
mâchoire de cent ampères lit par pas de dix milliampères, trop grossiers pour
voir l'erreur de l'ampèremètre.

## Une mâchoire plus fine, et la lecture apparaît

Montez la pince milliampère à la place de celle de cent ampères et rien ne bouge
dans le circuit : la lecture apparaît parce que l'instrument a changé. C'est à
nouveau la leçon des deux multimètres, vue du côté où l'instrument n'a jamais
gêné.

## Déplacer la sonde, c'est déplacer le cordon

Une sonde ne fait pas partie du circuit, vous pouvez donc la déplacer sous les
yeux de quelqu'un. L'endroit où se trouve sa pointe est le nœud que vous mesurez :
la déplacer revient à soulever un cordon d'un point de test pour le poser sur le
suivant.

## Seul le rail est honnête

```circuit
title: Déplacez la sonde, et l'erreur se déplace avec elle
circuit: circuits/probe-walk.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de dix volts aux bornes de trois résistances d'un mégohm en série, avec un point de test sur chacun des trois nœuds du haut. Une sonde touche le rail du haut à angle droit et va vers un multimètre portable.
caption: Envoyez la sonde sur IN, puis A, puis B. Idéalement 10, 6,67 et 3,33 volts ; le portable indique 10,00, 6,25 et 3,12, et seul le rail est honnête.
measure:
  probe: VP1
  question: Où le portable lira-t-il le plus en dessous de la vraie tension, en volts ?
  places: [TP1, TP2, TP3]
  correct: TP2
  timerSeconds: 30
  explanation: Les deux perdent 6,25 % à cause du multimètre, 0,42 V sur 6,67 V en A, 0,21 V sur 3,33 V en B. Le rail ne perd rien.
```

## Un multimètre tire sur le nœud où il se trouve

Un multimètre de dix mégohms sur une échelle de mégohms tire vers le bas le nœud
où il se trouve, quel qu'il soit ; sur le rail, il n'y a rien à tirer.

## Une pince, envoyée sur trois branches

```circuit
title: Une mâchoire, trois branches, trois courants différents
circuit: circuits/clamp-walk.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de dix volts à travers une résistance de cent ohms vers deux branches en parallèle - une résistance de deux cents ohms derrière un ampèremètre, et une résistance de six cents ohms à côté. Une pince est refermée autour de l'un des conducteurs sans le couper.
caption: Quarante milliampères dans l'alimentation, trente dans une branche et dix dans l'autre. La pince lit celle où vous l'envoyez ; l'ampèremètre lit la branche où il se trouve et ne peut être envoyé nulle part.
```

Une pince ne change rien quand elle se déplace, donc trois branches donnent trois
courants différents avec un seul instrument. L'ampèremètre reste là où il a été
soudé, car le déplacer oblige à ouvrir le circuit. Vous pouvez déplacer ce que
vous pouvez toucher sans couper.

## Le courant qui n'est pas là

Une diode polarisée en inverse se dessine facilement comme un interrupteur
parfait, et elle n'en est pas un. Il y a toujours un courant : invisible à côté
d'un diviseur qui tire cinq microampères, dominant sur un nœud cent fois plus
impédant.

## Bloquée, et pourtant conductrice

```circuit
title: Une diode bloquée, et pourtant conductrice
circuit: circuits/leakage.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de dix volts aux bornes de deux résistances d'un mégohm en série, avec une diode de signal branchée à l'envers aux bornes de celle du bas - cathode au point milieu du diviseur, anode à la masse.
caption: La diode est à l'envers, en parallèle avec la résistance du bas. Prévoyez ce qu'elle fait, puis révélez-le.
reveal:
  part: D1
  show: reverse_leakage
predict:
  prompt: La diode est polarisée en inverse aux bornes de la résistance du bas. Qu'est-ce qui traverse la diode ?
  options:
    - Rien du tout - une diode en inverse est un circuit ouvert
    - Quelques nanoampères
    - Quelques microampères, comme le diviseur à côté
    - Quelques milliampères
  correct: 1
```

## Ce qu'énonce réellement une puissance nominale

Presque tout le monde lit la puissance d'une résistance comme une limite
électrique. C'est une limite thermique : elle décrit le boîtier et son montage,
et c'est pourquoi deux composants qui travaillent autant l'un que l'autre peuvent
avoir soixante degrés d'écart.

## Même rail, quatre températures différentes

```circuit
title: Quatre résistances, un rail, quatre vies différentes
circuit: circuits/package-heat.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Un rail de dix volts qui alimente quatre branches de résistances distinctes - une paire en série, deux résistances seules de valeurs différentes, et une résistance de puissance de cinquante ohms en boîtier TO-220 sur un dissipateur.
caption: Chacune de celles-ci est une résistance sur le même rail. Demandez laquelle est la plus chaude avant de passer en vue infrarouge.
```

## Au-delà de sa puissance nominale, le compte à rebours commence

```circuit
title: Montez jusqu'à ce que quelque chose cède
circuit: circuits/overpower.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de laboratoire aux bornes d'une résistance de 470 ohms en série avec une résistance de 2,2 kilohms, la sortie du diviseur étant prise à la jonction entre les deux.
caption: Lancez l'horloge et montez l'alimentation. C'est la 2k2 qui paie, et son profil dit combien de temps il lui reste.
```

## Le maximum qu'une source peut donner, et pourquoi on ne le demande jamais

Toute source est une tension derrière une résistance. La nôtre, c'est dix volts
derrière cinquante milliohms : une charge fictive de cinq ohms tire environ vingt
watts, moins de quatre pour cent de ce que cette alimentation pourrait
théoriquement produire.

## La résistance de source fixe le plafond

```circuit
title: Le maximum que cette alimentation pourrait jamais donner
circuit: circuits/power-transfer.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de laboratoire de dix volts qui alimente une unique résistance de charge de cinq ohms et vingt-cinq watts à boîtier aluminium, la borne négative de l'alimentation servant de référence au circuit.
caption: Ouvrez-le tel quel et l'alimentation est idéale - aucune résistance de sortie, donc aucun maximum, et l'affichage le dit. Activez son impédance de sortie et le théorème a des termes.
```

*Baissez* l'alimentation et la puissance fournie comme le maximum diminuent, au
même rythme, car tous deux varient comme le carré de la tension à vide. Le
pourcentage ne bouge pas : il concerne la charge, pas le bouton.

## Une bonne alimentation est énormément désadaptée

Le pic est là où la charge égale la résistance de la source : ici, 50 mΩ sous
5 V, soit 100 A, trente-trois fois son maximum absolu. **Une alimentation de
laboratoire est délibérément, énormément désadaptée : c'est ce qui la rend
bonne.**

## À la puissance maximale, la moitié est gaspillée

Au pic, la source brûle la moitié de sa puissance en interne : au transfert de
puissance maximal, le rendement vaut toujours exactement 50 %. Chez nous, cent
fois désadaptés, il est de 99 %. Puissance maximale et meilleur rendement sont
deux endroits différents.

## Les cordons font partie de la mesure

Un fil sur un schéma n'a pas de résistance, une approximation suffisante pour
presque tout sauf un thermomètre à résistance. Une Pt100 varie de 0,385 ohm par
degré, donc deux mètres d'AWG 24, environ 0,16 ohm par cordon, donnent près d'un
degré d'erreur.

## Un fil qui a une longueur fait partie de la réponse

Le banc peut promouvoir les cordons d'un réseau en éléments résolus : le fil a
désormais une longueur, une section et une résistivité, et il fait partie de la
réponse. Le dessin ne change pas ; un nombre remplace une hypothèse.

## Deux fils contre quatre sur un même capteur

```circuit
title: Les cordons font partie de la mesure, jusqu'à ce que vous cessiez de mesurer à travers eux
circuit: circuits/four-wire-sensing.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de dix volts qui alimente une résistance de dix kilohms et une sonde platine de cent ohms en série à travers deux mètres d'AWG 24 sur chaque cordon, avec un ampèremètre dans la boucle. Un multimètre est branché aux extrémités proches des cordons et un second est relié par sa propre paire de fils de mesure aux bornes mêmes de la sonde.
caption: Un milliampère dans le capteur. Divisez par lui la lecture de l'un ou l'autre multimètre et la réponse en quatre fils est 100 ohms ; la réponse en deux fils est 100,33, et le tiers d'ohm, c'est le cuivre.
reveal:
  part: WF1
  show: lead_resistance
predict:
  prompt: Allongez chaque cordon de courant à dix mètres. Quelles lectures bougent ?
  options:
    - Les deux ; les cordons sont en série avec tout
    - Aucune ; la résistance de dix kilohms fixe le courant
    - Seulement celle en deux fils, et elle monte
    - Seulement celle en quatre fils ; ses fils de mesure ont aussi rallongé
  correct: 2
```

## Un multimètre lit la boucle, l'autre le capteur

Un multimètre est aux bornes de raccordement, une mesure en deux fils. L'autre a
ses propres fils de mesure jusqu'aux bornes du capteur, ne tire aucun courant, et
lit le capteur, pas la boucle. Allongez les cordons de courant et regardez lequel
bouge.

## Des fils de mesure qui ne portent aucun courant

Les fils de *mesure* peuvent faire vingt mètres sans que la lecture bouge, car
rien n'y circule ; les cordons de *courant* sont la mesure. Le quatre fils vaut
bien ses quatre fils, sauf sur une thermistance de dix kilohms, où un tiers
d'ohm n'est que du bruit.

## Le fil est un composant, et il a lui aussi une valeur nominale

Un schéma dessine un fil comme un trait, et un trait n'a pas de propriétés. Alors
*quelle épaisseur doit-il avoir* se demande d'ordinaire dans un autre logiciel,
par une autre personne, des semaines plus tard.

## Demander ce que chaque réseau doit être

Activez le **mode NetClass** et l'analyse demande ce que chaque *réseau* doit
être. À partir du courant résolu, de l'échauffement admis et de la couche,
externe ou interne, elle donne la section minimale de l'IPC-2221, et à partir de
l'épaisseur de cuivre la piste la plus étroite.

## Même cuivre, une demande plus grande

```circuit
title: La piste n'a jamais bougé. Ce qu'elle doit être, si.
circuit: circuits/net-sizing.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de laboratoire de dix volts qui alimente une charge de huit virgule deux ohms par deux pistes de circuit imprimé d'un demi-millimètre, avec un point de test sur le rail. Les deux réseaux sont déclarés dans la classe de réseau signal.
caption: Un milliampère n'a besoin d'aucun cuivre et un ampère en demande un millimètre. La piste est la même dans les deux cas ; ce qui a changé, c'est ce qu'on lui demande.
reveal:
  part: TR1
  show: ir_drop
predict:
  prompt: Cent millimètres de cette piste font environ vingt-cinq milliohms. Au courant de la charge, que perd le rail le long de la piste ?
  options:
    - Rien qui vaille un nombre - le cuivre est un conducteur
    - Environ trente millivolts
    - Environ un dixième de volt
    - Environ un demi-volt
  correct: 2
```

## La lecture baisse quand le courant monte

Le rail est une piste d'un demi-millimètre en cuivre d'une once, déclarée réseau
`signal` : dix degrés d'échauffement, comme la plupart des cartes. Montez
l'alimentation et regardez sa lecture passer sous 100 %, sans que rien ne bouge
sur le schéma.

## Un conducteur manquant ne vaut pas validation

Un réseau **sans conducteur choisi** dit ce dont il a besoin, et que rien n'est
choisi. Il ne se déclare pas conforme : déclarer conforme un fil absent, c'est le
nombre faux le plus coûteux. Un réseau d'un milliampère dit **l'échauffement ne
dimensionne pas ce réseau**.

## Une piste est un bout de fil tant que le front n'est pas assez rapide

Le rail ci-dessus a été dimensionné par la chaleur qu'il peut atteindre : la
seule question qu'un banc en continu peut poser au cuivre, et pas celle autour de
laquelle on conçoit une carte rapide.

## Déclarer l'empilement et les temps de montée

Deux déclarations de plus en font une vue haute vitesse. Un **empilement** dit
de quoi est faite la carte, car l'impédance dépend de l'espace entre
conducteurs. Les composants déclarent leurs **fronts**, `t_r`, d'après leurs
fiches ; rien de déclaré, rien de supposé.

## Deux réseaux, deux questions différentes

```circuit
title: Une piste est un bout de fil tant que le front n'est pas assez rapide.
circuit: circuits/controlled-impedance.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de dix volts qui alimente une résistance de drain de vingt-deux ohms et un MOSFET canal N en commutation par deux pistes d'un demi-millimètre. Le rail est un réseau contrôlé de cinquante ohms et le réseau de drain est un signal rapide sans cible d'impédance.
caption: Deux réseaux, deux questions, une lecture chacun. Au rail on demande ce qu'il est par rapport à ce qu'on lui a demandé d'être ; au drain, s'il faut seulement lui poser la question.
```

Les deux pistes font un demi-millimètre de large sur un diélectrique de deux
cents microns, et cinquante ohms sur cet empilement correspondent à environ un
tiers de millimètre, donc la piste la plus large a une impédance *plus faible* :
la plupart des gens devinent d'abord l'inverse.

## Un réseau se dimensionne sur son exigence la plus sévère

Le rail est un réseau `50 Ω controlled`. Une piste d'un demi-millimètre sur cet
empilement fait trente-sept ohms, donc il affiche la comparaison, pas la marge
d'échauffement : un réseau se dimensionne sur son exigence la **plus sévère**,
ici hors tolérance d'un quart.

## Assez longue pour être une ligne de transmission

Le réseau de drain pose l'autre question : la liaison est-elle assez longue, pour
ce front, pour que cela compte ? Tant qu'elle est courte, la lecture est sa marge
d'échauffement ; au-delà de quatre mètres, elle devient `2.4× critical length`,
une ligne de transmission désormais.

## Le seul nombre ici qui ne relève pas de la physique

Le diviseur de ce jugement ne relève **pas** de la physique : la littérature en
cite neuf valeurs différentes, et les propres ressources d'Altium jugent la règle
inutile. Il est donc déclaré dans la classe de réseau, avec une citation, là où
un auteur peut le contester.

## Une référence est une valeur, et un modèle est une capacité

Une 1N4148W et une 1N4001 : sur un schéma, une diode est sa référence.

Seules ces deux-là ont un modèle SPICE du fabricant, donc le banc montre le
recouvrement inverse. La 1N4148 n'en a pas ; l'inspecteur le dit.

## Recouvrement inverse, un facteur 750 d'écart

```circuit
title: Deux diodes, une inversion, et un facteur 750
circuit: circuits/recovery.benchcircuit
libraries:
  - parts/baseline/library.json
alt: Une alimentation de laboratoire de cinq volts qui alimente deux branches en parallèle, chacune une résistance de 470 ohms en série avec une diode vers la masse - une 1N4148W dans une branche et une 1N4001 dans l'autre.
caption: Baissez l'alimentation jusqu'à zéro et regardez quelle diode continue de conduire. Les temps de transit diffèrent d'un facteur 750.
```

## La mettriez-vous en route sans risque

```quiz
title: Vérification de mise en route
number: "2"
objective: Savoir mettre en route une carte inconnue sans la détruire
timerSeconds: 180
questions:
  - prompt: Le premier contrôle sur une alimentation tout juste construite devrait être...
    options:
      - La tension de sortie à pleine charge
      - La continuité et les courts-circuits, sans tension appliquée
      - L'ondulation à l'oscilloscope
    correct: 1
  - prompt: Le transistor ballast chauffe le plus quand la sortie est réglée...
    options:
      - Bas, à fort courant
      - Haut, à fort courant
      - Cela ne dépend pas du réglage
    correct: 0
  - prompt: L'ondulation doit être mesurée...
    options:
      - À vide, pour la lecture la plus propre
      - À pleine charge, avec une masse de sonde courte
      - Avec la charge qui s'allume et s'éteint
    correct: 1
```
