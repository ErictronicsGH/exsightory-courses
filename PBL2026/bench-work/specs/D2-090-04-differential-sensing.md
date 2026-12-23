# D2-090-04: Differential sensing: the structural fix

```yaml
id: D2-090-04-differential-sensing
card: "Differential sensing: the structural fix"
module: notes/Day02/090-ground/en.md
bench: Animation
library: "ground-return 0.1.0 (scene library), then single-or-differential (a Figure of our own SVG)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p4`)"
optional_benches: [Figure]
real_thing: "the same circuit, only the meter's low lead moved; then a 16-bit converter's input pair and its allowed range"
minutes: 6.2
card_minutes: 6.2
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1, F3–F12, D1–D4)
learner_action: "checkpoint"
predictions: []
seeds: [S16]
key_variable: "where the low lead sits"
time_scale: "none (steady states)"
steps: 10
```

The approved picture is this card's sketch (`p4`) on `bench-work/previews/u027-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Differential sensing measures the difference between two inputs rather than one input against
> ground, so the ground difference is rejected rather than read. That is one reason an external ADC's paired
> inputs exist.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Animation — `ground-return` again: the DMM's high lead stays on the sensor output, its low lead
>          moves from the far end of TR to the
>          sensor's own ground. Drive: single-ended, load on (about 0.980 V) → differential, load on and off
>          (1.000 V both times). Then Figure: the same sensor wired single-ended and differentially across the
>          drop, the ADS1115's AIN0–AIN1 pair, and its allowed input range beside each.
>          Look for: the drop leaving the reading without anything in the copper changing.
>          Status: scene ready (`ground-return` 0.1.0) · needs asset: single-ended against
>                  differential SVG (`single-or-differential`, ours to draw)
> ASK      checkpoint (before the statement's explanation) — "Where on the path have we already met a difference
>          measured instead of a level against ground?"
>          items: D1·050 Kelvin sense leads | D1·060 the in-amp and CMRR | D2·020 the ADS1115's input pairs |
>          D2·020 the INA226's shunt inputs
>          depth: understand    practice: constructing explanations
> HARVEST  S16 — "Differential gain ignores what both inputs share; on Day 1 that was CMRR. The ground drop is
>          shared by both of our wires, so a differential input ignores it. That is one reason an external ADC
>          gives you paired inputs."
> FAULT    A ground difference large enough to push one input outside the converter's allowed input range
>          (for the ADS1115, anything below its own ground or above its supply; a few tenths of a volt beyond,
>          its protection diodes conduct: SBAS444E): the reading can no longer be trusted.

- **Insight**: measure against the sensor's own ground and the drop leaves the reading; but both inputs must still lie inside the converter's allowed range.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: one lead moves, nothing else does, and the error is gone.
- **Key variable**: where the low lead sits.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.56 | 333 words ÷ 130 wpm |
| the checkpoint | 2.00 | estimate, from the brief's module estimate |
| the scene: the lead moved, the load off and on | 0.80 | estimate, from the brief's module estimate |
| the figure | 0.80 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **6.2 / 6.2** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 40`): the Flow is 1,058 words, 8.1 min; the four cards come to **19.7 min**, about 2 min more with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**Two pictures, one after the other.** (1) **The scene** `ground-return` 0.1.0, unchanged: `meter: sensor` (LO at the far end), then `meter: differential` (LO at the supply end's *GND*, the sensor's own ground).

| State | the meter |
|---|---|
| single-ended, load on | 0.9800 V |
| differential, load on | 1.0000 V |
| differential, load off | 1.0000 V |

(2) **The figure** `single-or-differential`, one SVG: the same sensor and shared track, wired to an ADS1115 two ways. **Left**, single-ended: AIN0 on the sensor, read against the converter's ground at the far end. **Right**, differential: AIN0 on the sensor, AIN1 on the sensor's own ground.
Beside each, a strip of the converter's input range measured **from its own ground**: *allowed, from its ground to its supply*, and *below ground: not allowed*. A third state moves the converter's ground to the sensor's end.

| Figure state | AIN0 | AIN1 | difference | allowed? |
|---|---|---|---|---|
| single-ended, converter's ground at the far end | 0.980 V | — | 0.980 V read | yes, and wrong by the drop |
| differential, converter's ground at the far end | 0.980 V | **−19.96 mV** | 1.000 V | **no** |
| differential, converter's ground at the sensor's end | 1.000 V | 0.00 mV | 1.000 V | yes |

**On the figure**: *The strip is not to scale: millivolts below, volts above.* · *Bande non à l'échelle : des millivolts en bas, des volts en haut.* The chip keeps its name (it is the card's subject, as in D2·020). FR: *asymétrique, différentiel, plage d'entrée autorisée, sous la masse : interdit.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage | Bench and params |
|---|---|---|---|---|
| s0 | p1 `[[ask]]`, p2 `[[pause]]` | Where have we measured a difference before? · Où avons-nous déjà mesuré une différence ? | the scene, meter parked; no reading | Scene: `load: on, meter: parked` |
| s1 | p3 | Four places on the path, met already · Quatre endroits du parcours, déjà vus | as s0; the checkpoint's four items, in its own answer panel | Scene: `load: on, meter: parked` |
| s2 | p4 `[[demo]]` | Against the far end: the drop is in the reading · Par rapport à l'extrémité éloignée : la chute est dans la lecture | 0.9800 V; far end 19.96 mV | Scene: `load: on, meter: sensor` |
| s3 | p4 *"Now move its reference lead…"* | The low lead moves to the sensor's own ground · Le cordon bas passe à la masse propre du capteur | the reading behind *?* | Scene: `load: on, meter: differential, hide: yes` |
| s4 | p5 `[[reveal]]` *"1.000 V…"* | The drop has left the reading · La chute a quitté la lecture | 1.0000 V; far end still 19.96 mV | Scene: `load: on, meter: differential` |
| s5 | p5 *"…load on or off"* | Load off: the same reading · Charge à l'arrêt : la même lecture | 1.0000 V; far end 0.00 mV | Scene: `load: off, meter: differential, written: 2` |
| s6 | p6 | What both wires share is ignored · Ce que les deux fils partagent est ignoré | the same sensor wired both ways | Figure, both wirings, no strip |
| s7 | p7 *"On the ADS1115, wire the sensor's output to AIN0…"* | AIN0 to the sensor, AIN1 to its own ground · AIN0 au capteur, AIN1 à sa propre masse | AIN0 0.980 V; difference 1.000 V | Figure, stop on the pair |
| s8 | p7 *"Check the sign…"* | Here AIN1 is 20 mV below the converter's ground: not allowed · Ici AIN1 est 20 mV sous la masse du convertisseur : interdit | the strip; −19.96 mV | Figure, the strip |
| s9 | p7 *"There, move the converter's ground…"*; p8 (held) | Move the converter's ground, and both inputs are allowed · Déplacez la masse du convertisseur : les deux entrées sont permises | AIN0 1.000 V; AIN1 0.00 mV | Figure, third state |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the low lead moves (the scene's own) | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | none, the reading arrives | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | S1's lever slides | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s6 |
| s7 | none, a tour stop | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s7 |
| s8 | none, the strip arrives | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s8 |
| s9 | none, the ground's wire changes place | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s9 |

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
| Steps | yes | the step's title | the 10 steps of §4a |
| The picture | yes | the meter's reading, then AIN1 | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0. The Flow answers with two of its four items (the in-amp, the ADS1115's pairs); the checkpoint's own panel shows all four at s1.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): S16 is harvested at s6; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *The bench meter floats, so it has no allowed range to break; a converter shares a ground with the circuit, so it has. With the converter's ground at the sensor's end the drop would be gone single-ended too: the pair earns its place when you cannot choose where the converter sits.*
  - FR: *Le multimètre de table est flottant : il n'a pas de plage à respecter ; un convertisseur partage une masse avec le circuit, il en a une. Avec la masse du convertisseur côté capteur, la chute disparaîtrait aussi en asymétrique : la paire est utile quand on ne choisit pas où se trouve le convertisseur.*
- **7e. Explore** (B11): the lead's two places and S1 on the scene; the three figure states, by click.

## 8. Faithfulness (the quality bar)

1.0000 − 0.01996 = **0.9800 V**; differential **1.0000 V** load on and off ✓ (the released library's `model.js` 0.1.0). From the converter's ground at the far end: AIN0 = 1.000 − 0.01996 = **0.980 V**; AIN1 = 0 − 0.01996 = **−19.96 mV**; the difference **1.000 V** ✓.
What a real pair lets through: 90 dB at the widest range (typical, dc) turns 19.96 mV into 0.63 µV, far under one step: *ignores* is fair.

**Sources**, read in the ADS1115 data sheet, SBAS444E (December 2024): §5.3, each input from GND to VDD; §7.3.1, equation 3, the protection diodes from GND − 0.3 V to VDD + 0.3 V; §9.1.1, no negative voltage on either input, though the difference may be negative; §9.1.2; CMRR in §5.5.

- [x] The figure never shows −19.96 mV as allowed, and never calls ±0.3 V an operating range.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the truncating 12-bit, 3.3 V converter); A3 ✓; A4 ✓ (U027's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1, F3–F12 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

The PLAN's FAULT (verbatim in §1) is s8: an input below the converter's ground. No wrong reading is invented for it: the data sheet does not say what the converter would then report.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): *allowed* and *not allowed* are written on the strip. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s4 and s9.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `single-or-differential`: the two wirings, the range strip, the third state | SVG, EN and FR words as Figure labels | the Benches lane, from §3 | asked by crossing |
| The sequence of the scene (six stops) | data | this project | once the course can play Animation 0.39.0 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: every scene setting used, read in 0.1.0; a figure with a `tour` and labels `{en, fr}`. **Nothing new is needed** of either bench; the drawing is.

Asked of Benches by crossing 2882 (2026-12-23).

## 13. Stand-in for the lecture

The brief page's stills: schematics, without the real bench. The scene states are on the brief page, s3 with the reading covered. The figure is there only as the range strip (s8); s6, s7 and s9 are spoken over it.

## 14. Findings for the owner

None open. As in D2·040 (owner, 2026-12-22: *"Leave them out"*), steps without a cue in the Flow are not given one; the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No reading shows at s0, s1 or s3.
- Between s2 and s4 only the low lead and the reading change.
- AIN1 at −19.96 mV is marked *not allowed*; no text calls it a small or safe excess.
- The scene states were **read and computed, not played**.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
