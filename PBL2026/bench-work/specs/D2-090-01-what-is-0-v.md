# D2-090-01: What is 0 V?

```yaml
id: D2-090-01-what-is-0-v
card: "What is 0 V?"
module: notes/Day02/090-ground/en.md
bench: Animation
library: "ground-return 0.1.0 (scene library, released 2026-12-23; carried by Animation Bench 0.39.0)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p1`)"
optional_benches: []
real_thing: "the course's 5 Ω load, sensor divider, 10.2 mm return track and bench meter, as D2-030-06 §3 defines them"
minutes: 4.1
card_minutes: 4.1
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1, F3–F12, D1–D4)
learner_action: "poe"
predictions: [s0]
seeds: [S23]
key_variable: "the load's current, and with it the voltage between two points both marked GND"
time_scale: "none (steady states)"
steps: 6
```

The approved picture is this card's sketch (`p1`) on `bench-work/previews/u027-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Ground is a chosen reference, not a physical zero. Copper has resistance and inductance, so "ground"
> at one point is not the same voltage as "ground" at another when current flows.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Animation — `ground-return` (first met in 030): a DMM between the supply's ground and the far end
>          of the return trace TR, where the load and the ADC's ground both land. Drive: load off (0 mV) → load
>          on, 2 A (about 20 mV) → the voltage along the track → the meter back on the sensor. Look for: a voltage
>          between two points that are both called ground.
>          Status: ready (scene library `ground-return` 0.1.0, Animation Bench 0.39.0)
> ASK      poe (before the load switches on) — "Ground right at the supply, and ground at the far end
>          where the load returns. With the load running, is it the same 0 V?"
>          options: The same 0 V | Different by millivolts | Different only with AC | Different by volts
>          answer: Different by millivolts
>          reveal: the DMM across TR with the load on
>          explain: The load's 2 A returns through the same copper, and copper has resistance, so the two ends
>          of "ground" differ by the current times that resistance.
>          depth: understand    practice: developing models
> HARVEST  S23 — "Earlier today I said return current makes a voltage in the ground path, and the converter reads
>          it as signal. Here it is: a voltage between two points we both call 0 V."

- **Insight**: two points both marked GND differ by 19.96 mV while 1.996 A returns through the copper between them.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: the same two leads read zero, then 19.96 mV, and only the load has changed.
- **Key variable**: the load's current, and with it the voltage between two points both marked GND.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.76 | 229 words ÷ 130 wpm |
| the poe: predict, tally | 1.50 | estimate, from the brief's module estimate |
| the load off, then on, and the voltage view | 0.80 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.1 / 4.1** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 40`): the Flow is 1,058 words, 8.1 min; the four cards come to **19.7 min**, about 2 min more with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**Nothing new is drawn.** The scene is `ground-return` 0.1.0, defined in `D2-030-06-shared-impedance.md` §3 and used unchanged. V1 10.00 V; divider 90 kΩ over 10 kΩ, 1.000 V at the supply's ground; RL 5 Ω, switched by S1 through M1;
TR 0.5 mm × 10.174 mm of 35 µm copper, 10.00 mΩ. **The meter's leads move**: HI on the far end's *GND*, LO on the supply end's *GND* (`meter: ground-to-ground`, its 100 mV range).

| State | current in TR | far end | the meter |
|---|---|---|---|
| load off | 0 A | 0.00 mV | 0.00 mV |
| load on | 1.996 A | 19.96 mV | 19.96 mV |

**On the stage, always** (the scene's own): its model line and *Steady states only*. **Framing**: whole; *track* at s4; *schematic* at s5.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage | Params |
|---|---|---|---|---|
| s0 | p1; p2 `[[ask]]`; p3 `[[pause]]` | Two points, both called ground: the same 0 V? · Deux points appelés masse : le même 0 V ? | both readings behind *?* | `load: off, meter: ground-to-ground, hide: yes` |
| s1 | p4 `[[demo]]` *"Load off: zero"* | Load off: 0.00 mV · Charge à l'arrêt : 0.00 mV | 0.00 mV; 0 A | `load: off, meter: ground-to-ground, hide: no` |
| s2 | p4 *"Now the load on, two amps"* | The load is on: what does the meter read? · La charge est en marche : que lit le multimètre ? | 1.996 A; the reading behind *?* | `load: on, meter: ground-to-ground, hide: yes` |
| s3 | p5 `[[reveal]]` | 19.96 mV between two points called 0 V · 19.96 mV entre deux points appelés 0 V | 19.96 mV | `load: on, meter: ground-to-ground, hide: no` |
| s4 | p6 *"Ground is a chosen reference…"* | The voltage grows along the copper · La tension croît le long du cuivre | 0 to 19.96 mV along 10.2 mm | `load: on, meter: ground-to-ground, profile: on, frame: track` |
| s5 | p7 *"And here is why it matters…"* | The far end is the ADC's ground pin: the drop is in the reading · L'extrémité éloignée est la masse du CAN : la chute est dans la lecture | 0.9800 V | `load: on, meter: sensor, loops: on, frame: schematic` |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none, the reading arrives | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | S1's lever slides; the current's arrow arrives (the scene's own) | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | none, the reading arrives | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the voltage line draws along the track (the scene's own) | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the two loops are outlined, one after the other (the scene's own) | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; Symbols IEC \| US (IEC); EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the library's `params`, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px. `ground-return` 0.1.0's words are too small on a phone (answer 2790): there the stills stand in.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the meter's reading | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0, before any reading shows, and stays open through s2; s3 is its reveal. The PLAN says *before the load switches on*: the vote closes at s0.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over s3; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *The ADC's ground is at the far end too, so a probe there and a probe where the load returns show the same voltage: that is why the question names the supply's ground. At a fast edge the track's inductance (about 8.4 nH) adds more: 2 A in 100 ns is about 170 mV. The scene shows steady states only.*
  - FR: *La masse du CAN est elle aussi à l'extrémité éloignée : une sonde là et une sonde au retour de la charge lisent la même tension ; c'est pourquoi la question parle de la masse de l'alimentation. Sur un front rapide, l'inductance de la piste (environ 8.4 nH) ajoute davantage : 2 A en 100 ns font environ 170 mV. La scène ne montre que des régimes établis.*
- **7e. Explore** (B11): S1, by the learner's own press, after s5.

## 8. Faithfulness (the quality bar)

ρL/(wt) = 1.72 × 10⁻⁸ × 0.010174 / (0.5 × 10⁻³ × 35 × 10⁻⁶) = **10.00 mΩ**; 10/(5 + 0.010) = **1.996 A**; × 10.00 mΩ = **19.96 mV** ✓; the sensor's 1.0000 − 0.01996 = **0.9800 V** ✓. All six states were computed with the released library's own `model.js` (0.1.0): 0.00 mV and 19.96 mV ground to ground.
The tip: a straight 10.174 mm × 0.5 mm × 35 µm conductor is 0.2·l·(ln(2l/(w+t)) + 0.5 + 0.2235(w+t)/l) = **8.4 nH** (l, w, t in mm, nH), so 8.4 nH × 2 A / 100 ns = **169 mV**; an estimate, the return path's shape changes it.

**Sources**: the scene's, in `D2-030-06` §8.

- [x] Every value is computed by the scene from its settings; none is typed.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the truncating 12-bit, 3.3 V converter); A3 ✓; A4 ✓ (U027's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1, F3–F12 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

None in the PLAN. The non-ideal effect that matters, the inductance at a fast edge, is said in the Flow and in the tip, not shown.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the far end's error in rose carries its value and its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s3.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The sequence of this card (six stops over `ground-return`) | data | this project | once the course can play Animation 0.39.0 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: every setting used (`load`, `meter`, `hide`, `profile`, `loops`, `frame`), read in 0.1.0's `library.json`. **Nothing new is needed.**

Told to Benches in crossing 2880 (2026-12-23); nothing asked for this card.

## 13. Stand-in for the lecture

The brief page's stills: schematics, without the real bench. s0 and s2 are the still of the load off or on with the reading covered; s4 and s5 have no still of their own and are spoken over s3.

## 14. Findings for the owner

None open. As in D2·040 (owner, 2026-12-22: *"Leave them out"*), steps without a cue in the Flow are not given one; the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No reading shows at s0 or s2: both the meter and the far end stand behind *?*.
- s3 shows 19.96 mV on the meter and beside the far end.
- The six states were **read and computed, not played**: play the sequence once on 0.39.0 before the day.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
