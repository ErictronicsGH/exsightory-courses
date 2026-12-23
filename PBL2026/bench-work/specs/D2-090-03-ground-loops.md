# D2-090-03: Ground loops

```yaml
id: D2-090-03-ground-loops
card: "Ground loops"
module: notes/Day02/090-ground/en.md
bench: Animation
library: "ground-loop (a new 2D scene library)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p3`)"
optional_benches: []
real_thing: "two bench instruments joined by a 2 m signal cable, each able to be bonded to earth"
minutes: 4.7
card_minutes: 4.7
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1, F3–F12, D1–D4)
learner_action: "poe"
predictions: [s0]
seeds: [S57]
key_variable: "the number of paths to earth"
time_scale: "none (drawn as DC; the real effect is mostly at mains frequency, and the stage says so)"
steps: 7
```

The approved picture is this card's sketch (`p3`) on `bench-work/previews/u027-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> A ground loop is two paths to earth forming a closed circuit. Ground-loop voltage drop and
> ground-plane noise are a significant source of measurement error in some circuits.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Animation — new scene `ground-loop`: instrument A (a sensor at 1.000 V) and instrument B (the ADC) joined
>          by a 2 m signal cable whose return is 0.168 Ω. A runs on its battery, B is bonded to earth. An example
>          100 mV, marked as an example, stands between the two earth points, and the earth wiring is 0.2 Ω in all.
>          Drawn as DC. Drive: one earth (1.000 V) → A bonded to earth too (271 mA round the loop, 1.046 V) → the
>          general picture, two mains leads, the loop shaded → the drop along the return → the protective earth
>          crossed out, never → an isolator in the signal path (1.000 V).
>          Look for: current in a wire that carries no signal, and the reading moving by
>          that current times the cable's resistance.
>          Status: needs Animation: scene library `ground-loop` (stand-in: the brief page's drawings as stills)
> ASK      poe (before the second earth connection) — "I am adding one wire: a connection from the first
>          instrument to earth. What happens to the reading?"
>          options: Nothing: ground is ground | A current circulates and the reading shifts | The reading goes
>          to zero | The reading becomes more accurate
>          answer: A current circulates and the reading shifts
>          reveal: the second earth connection added, the current named on the cable's return
>          explain: Two connections to earth at points that are not at the same potential close a loop, a
>          current flows round it, and part of that loop is the signal's own return, so its drop ends up in the
>          reading.
>          depth: understand    practice: developing models
> HARVEST  S57 — "In the last module the optocoupler gave its two sides two different grounds. That is one way out
>          of a loop: break the path, keep the information."

- **Insight**: a second path to earth lets a current flow in the signal's own return, and the way out is to break the signal path, never the protective earth.
- **Kind of knowledge**: *a contrast between states*.
- **Why this bench, and why not a still**: the room sees one wire arrive, a current appear in a conductor that carries no signal, and the reading move.
- **Key variable**: the number of paths to earth.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.04 | 265 words ÷ 130 wpm |
| the poe: predict, tally | 1.50 | estimate, from the brief's module estimate |
| the seven states | 1.20 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.7 / 4.7** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 40`): the Flow is 1,058 words, 8.1 min; the four cards come to **19.7 min**, about 2 min more with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**The scene `ground-loop`, 2D, defined here.** Two instruments on one stage at one stated scale, realistic and unbranded, with the IEC 60617 schematic of the same circuit linked to it, as `ground-return` does.

| Part | Value | Source |
|---|---|---|
| Instrument A: the sensor | 1.000 V against its own ground; runs *on its battery* or *from the mains* | the course's sensor |
| Instrument B: the converter | reads the signal against its own ground; from the mains, earthed | — |
| Signal cable | 2 m, AWG 24 (0.2047 mm²); return conductor **0.168 Ω** | §8 |
| The two earth points | **100 mV** apart, A above B | an example, marked as one |
| Earth wiring | 0.2 Ω in all | an example, marked as one |
| Isolator | in the signal path; ideal | D2·080's barrier |

**On the stage, always**: *Drawn as DC. In a real building the difference is mostly at mains frequency, so the reading hums.* · *Dessiné en continu. Dans un vrai bâtiment, la différence est surtout à la fréquence du secteur : la lecture ronfle.*
**Beside the 100 mV and the 0.2 Ω**: *example values* · *valeurs d'exemple*. The values, the words and each state are parameters. FR: *point de terre, conducteur de protection, retour du signal, isolateur, sur sa batterie.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage | State |
|---|---|---|---|---|
| s0 | p1; p2 `[[demo]]`; p3 `[[ask]]`; p4 `[[pause]]` | One path to earth: the reading is right · Un seul chemin vers la terre : la lecture est juste | A on its battery; B earthed; 1.000 V; no current | `one-earth` |
| s1 | p5 `[[reveal]]` | A second earth: a current flows, the reading shifts · Une deuxième terre : un courant circule, la lecture se décale | 271 mA; 1.046 V | `two-earths` |
| s2 | p6 `[[demo]]` *"Here is the picture…"* | Two mains leads and a signal cable make a loop · Deux cordons secteur et un câble de signal forment une boucle | the loop shaded; both on the mains | `two-earths`, loop shaded |
| s3 | p7 *"Two earth points are rarely…"* | The current's drop along the return is in the reading · La chute le long du retour est dans la lecture | 100 mV between the earths; 271 mA × 0.168 Ω = 45.7 mV | `two-earths`, the return marked |
| s4 | p8 *"On a real installation…"* | In a building, it hums · Dans un bâtiment, cela ronfle | the note on mains frequency at full ink | `two-earths` |
| s5 | p9 *"And never by disconnecting an instrument's protective earth…"* | Never lift the protective earth · Ne jamais couper le conducteur de protection | the earth lead crossed out, *never*; no reading shown | `earth-lifted` |
| s6 | p9 *"Break the loop in the signal path…"* | Break the signal path: both earths stay · Couper dans le chemin du signal : les deux terres restent | the isolator; no loop current; 1.000 V | `isolated` |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the wire from A to earth draws in; then the current's arrow and the reading arrive together | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the shade fades in, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | none, a change of tone | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the cross arrives | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | the isolator slides into the cable, 0.8 s; the current leaves | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s6 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; Symbols IEC \| US (IEC); EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the library's `params`, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | instrument B's reading | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0, over the correct reading; s1 is its reveal.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over s3; S57 is harvested at s6.
- **7d. Teacher tip** (B20; ours):
  - EN: *The 100 mV is an example: a real difference depends on the building. An instrument whose earth is lifted may still read correctly, which is exactly why the trick is dangerous. The loop also picks up any mains magnetic field that passes through it, so keep the cable close to the earth wiring or break the loop.*
  - FR: *Les 100 mV sont un exemple : la différence réelle dépend du bâtiment. Un appareil dont la terre est coupée peut encore lire juste, et c'est ce qui rend l'astuce dangereuse. La boucle capte aussi tout champ magnétique du secteur qui la traverse : gardez le câble près des conducteurs de terre, ou ouvrez la boucle.*
- **7e. Explore** (B11): the difference between the earth points, 0 to 100 mV, in s1's state. Never a control that lifts the protective earth.

## 8. Faithfulness (the quality bar)

Return: 1.7241 × 10⁻⁸ Ω·m / 0.2047 mm² = 84.2 mΩ/m; × 2 m = **0.168 Ω**. Loop: 100 mV / (0.168 + 0.200) Ω = **271 mA**; the drop on the return 271 mA × 0.168 Ω = **45.7 mV**; the reading 1.000 + 0.0457 = **1.046 V** (A's ground stands above B's); 45.7 mV / 0.8057 mV = 56.7 counts ✓.
With one earth, or an ideal isolator, no loop current and **1.000 V** ✓.

**Sources**: copper, IEC 60028 (1.7241 × 10⁻⁸ Ω·m at 20 °C); AWG 24, 0.2047 mm². **Not sourced, and marked as examples**: the 100 mV and the 0.2 Ω. They are ours; no typical figure is claimed.

- [x] At s0 instrument A runs on its battery, so the scene never starts from a mains instrument without its earth.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the truncating 12-bit, 3.3 V converter); A3 ✓; A4 ✓ (U027's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1, F3–F12 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

None in the PLAN. The dangerous "fix", lifting the protective earth, is shown once, crossed out, and is never a control. No shock, person or injury is drawn.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the loop is shaded and named; the lifted earth is crossed and says *never*. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s1, s5 and s6.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `ground-loop`: the scene, bench and schematic | 2D scene library | the Benches lane, from §3 and §4 | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: scene libraries, the current as an arrow with its value, the Symbols switch (B064). **New**: the scene. `isolation-barrier` (2876) has the isolator, and `ground-return` the linked schematic: reuse them.

Asked of Benches by crossing 2880 (2026-12-23).

## 13. Stand-in for the lecture

The brief page's stills: schematics, without the real bench. Every state is on the brief page; s2 to s4 share the second one.

## 14. Findings for the owner

None open. As in D2·040 (owner, 2026-12-22: *"Leave them out"*), steps without a cue in the Flow are not given one; the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- s0 reads 1.000 V with A visibly on its battery.
- s5 shows no reading, and no control anywhere lifts the protective earth.
- Both earths stay connected at s6.
- *Example values* stands wherever the 100 mV or the 0.2 Ω shows.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
