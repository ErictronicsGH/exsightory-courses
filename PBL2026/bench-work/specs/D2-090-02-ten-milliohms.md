# D2-090-02: How much is ten milliohms worth?

```yaml
id: D2-090-02-ten-milliohms
card: "How much is ten milliohms worth?"
module: notes/Day02/090-ground/en.md
bench: Maths (Graph)
library: "ground-counts (Maths work), then ground-return 0.1.0 (Animation scene library)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p2`), live there with its three sliders"
optional_benches: [Animation]
real_thing: "the error a return current makes, in counts of the course's converter; then the same circuit measured"
minutes: 4.7
card_minutes: 4.7
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1, F3–F12, D1–D4)
learner_action: "numeric"
predictions: [s0]
seeds: [S51]
key_variable: "the return current"
time_scale: "none (steady states)"
steps: 7
```

The approved picture is this card's sketch (`p2`) on `bench-work/previews/u027-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Two amps through ten milliohms of return trace is twenty millivolts. At 12 bits on 3.3 V that is
> about twenty-five counts of pure error, in every reading taken while the load runs.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Maths Bench + Animation — Graph first: 2 A × 10 mΩ = 20 mV; 1 LSB = 3.3 V / 4096 ≈
>          0.806 mV; 20 mV ≈ 25 counts, the error in counts drawn against the current, with I, R and N on three
>          sliders side by side. Then `ground-return`: TR 10.00 mΩ (by
>          ρL/(w·t), 10.2 mm of 0.5 mm, 1 oz track), RL drawing 2 A, the sensor divider at 1.000 V against its own
>          ground, the DMM standing in for the ADC against the far end of TR, its reading also shown as the course's
>          12-bit code. Drive: compute → scene: load off, 1.0000 V, code 1241 → load on, about 0.980 V, code 1216.
>          The track's warming is said, not shown.
>          Look for: the hand number and the bench number agreeing, 20 mV of error in the reading of a sensor from a
>          load it does not measure.
>          Status: scene ready (`ground-return` 0.1.0, `counts` on) · needs Maths Bench: the graph
>                  `ground-counts`
> ASK      numeric (before the reveal) — "2 A of return current through 10 mΩ of return trace. How many counts
>          of error is that at 12 bits on 3.3 V?"
>          answer: 25 counts ± 1
>          reveal: the graph, then the DMM on the bench
>          explain: 2 A × 10 mΩ = 20 mV, and 20 mV / 0.806 mV ≈ 24.8, so about 25 counts in every reading taken
>          while the load runs.
>          depth: use    practice: computational thinking
> HARVEST  S51 — "Two amps through ten milliohms: on the INA226 earlier today that was eight thousand counts of
>          signal. Same numbers, other copper, and here every one of them is error."
> FAULT    The ADC's ground pin returned at the load end of a shared trace: readings 25 counts low only while the
>          load runs; found by measuring ground to ground under load.

- **Insight**: 2 A through 10 mΩ is 20 mV, and 20 mV is 25 counts, whether it is computed or measured.
- **Kind of knowledge**: *a relation between quantities*, then *a contrast between two states*.
- **Why this bench, and why not a still**: the line shows that the error grows with the current, and the circuit then lands on the same number.
- **Key variable**: the return current.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.78 | 231 words ÷ 130 wpm |
| the numeric: work it out, answer | 1.50 | estimate, from the brief's module estimate |
| the graph, four steps | 0.80 | estimate, from the brief's module estimate |
| the scene: load off, load on | 0.60 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.7 / 4.7** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 40`): the Flow is 1,058 words, 8.1 min; the four cards come to **19.7 min**, about 2 min more with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**Two pictures, one after the other.** (1) **The graph**, `ground-counts`: error in counts against the return current, *n = I·R·2ᴺ / 3.3 V*, 0 to 3 A and 0 to 50 counts, a straight line from 0; one marked point at the current chosen, dropped to both axes. Beside it, three lines of arithmetic.
Three sliders **side by side** (memory `sliders-side-by-side`): *Return current (I)* 0 to 3 A, 2.0; *Track resistance (R)* 1 to 20 mΩ, 10; *Converter bits (N)* 10 to 16, 12. The vertical axis follows R and N.

| Line | Value |
|---|---|
| 2.0 A × 10 mΩ | 20.0 mV |
| 1 LSB = 3.3 V / 4,096 | 0.806 mV |
| 20.0 mV / 0.806 mV | 24.8 counts |

(2) **The scene** `ground-return` 0.1.0, unchanged, `meter: sensor`, `counts: on`: 1.0000 V, code 1241; 0.9800 V, code 1216.
FR: *courant de retour, résistance de la piste, bits du convertisseur, erreur en pas du convertisseur.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage | Bench and params |
|---|---|---|---|---|
| s0 | p1 `[[ask]]`, p2 `[[pause]]` | 2 A through 10 mΩ: how many counts? · 2 A dans 10 mΩ : combien de pas ? | 2 A, 10 mΩ, 12 bits, 3.3 V; no result, no line | Graph; sliders locked |
| s1 | p3 `[[reveal]]` *"…is twenty millivolts"* | Current × resistance = 20 mV · Courant × résistance = 20 mV | 20.0 mV | Graph |
| s2 | p3 *"One LSB at 12 bits…"* | One count is 0.806 mV · Un pas vaut 0.806 mV | 0.806 mV | Graph |
| s3 | p3 *"So twenty millivolts is about twenty-five counts…"* | About 25 counts of pure error · Environ 25 pas d'erreur pure | the line; the point at 2 A, 24.8 counts | Graph |
| s4 | p4 `[[demo]]` | The same track on the circuit, load off · La même piste dans le circuit, charge à l'arrêt | 1.0000 V; code 1241 | Scene: `load: off, meter: sensor, counts: on` |
| s5 | p5 *"On the bench the reading is about 0.980 V…"* | Load on: 25 counts lower · Charge en marche : 25 pas de moins | 0.9800 V; code 1216; 1.996 A; 19.96 mV | Scene: `load: on, meter: sensor, counts: on` |
| s6 | p6, p7, p8 (held) | The same 2 A × 10 mΩ, and here all of it is error · Les mêmes 2 A × 10 mΩ, et ici tout est erreur | as s5 | Scene: `load: on, meter: sensor, counts: on, loops: on, frame: schematic` |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the line draws from 0 to 3 A, 0.8 s, the point lands | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | S1's lever slides, the values settle (the scene's own) | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | the two loops are outlined (the scene's own) | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s6 |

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
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | 24.8 counts, then the code | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0; s1 to s3 are its reveal, one line at a time.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over s3; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *24.8 is the voltage in steps; the code moves by 25 because 1.000 V and 0.980 V land in steps 1241 and 1216. From other starting voltages the same 20 mV can move it by 24. The hand uses 2 A; the circuit gives 1.996 A, because the track is in series with the load.*
  - FR: *24.8, c'est la tension comptée en pas ; le code change de 25 parce que 1.000 V et 0.980 V tombent dans les pas 1241 et 1216. Avec une autre tension de départ, les mêmes 20 mV peuvent le changer de 24. À la main on prend 2 A ; le circuit donne 1.996 A, car la piste est en série avec la charge.*
- **7e. Explore** (B11): the three sliders, after s3.

## 8. Faithfulness (the quality bar)

2 × 0.010 = **20 mV**; 3.3/4096 = **0.8057 mV**; 20/0.8057 = **24.82** ✓. Codes, truncated: 1.0000/0.0008057 = 1241.2 → **1241**; 0.98004/0.0008057 = 1216.4 → **1216**; the difference **25** ✓. INA226: 20 mV / 2.5 µV = **8,000** ✓.
**The warming (Flow p6)**: IPC-2221, outer layer, I = 0.048·ΔT^0.44·A^0.725, A = 0.5 mm × 35 µm = 27.1 mil²: **1.447 A** at 10 °C; ΔT at 2 A = **20.9 °C**, for a long track (this one is 10 mm, cooled by the copper at each end, so it warms less). +0.393 %/°C gives 10.82 mΩ, 21.6 mV, 26.9 counts at that worst case.

**Sources**: the course's converter model (`course-accuracy.md` §3); the released scene's `model.js` 0.1.0 for both codes; the IPC-2221 formula as published widely, **the standard itself not read**; the INA226's 2.5 µV, SBOS547C.

- [x] The scene's 0.9800 V is at room temperature; the warming is said by the Flow and never drawn.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the truncating 12-bit, 3.3 V converter); A3 ✓; A4 ✓ (U027's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1, F3–F12 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

The PLAN's FAULT (verbatim in §1) is s5 itself: the converter's ground at the load end, 25 counts low while the load runs. Found by card 1's measurement, ground to ground under load.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the point and the line carry their values; the wrong reading its code. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s3 and s5.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `ground-counts`: the line, the point, the arithmetic, three sliders | a Maths work | the Benches lane, from §3 and §4 | asked by crossing |
| The sequence of the scene (three stops) | data | this project | once the course can play Animation 0.39.0 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: a graph with sliders, `from` per step and references (answer 2804); the scene's `counts`. **Used here, being built** (Benches' MTH19c): the readout of an expression, a point with words that lands at a step.

Asked of Benches by crossing 2881 (2026-12-23).

## 13. Stand-in for the lecture

The brief page's stills: schematics, without the real bench. The graph is live on the brief page, but its result shows from the start: cover it until the numeric is answered. The two scene states stand there as one table.

## 14. Findings for the owner

None open. As in D2·040 (owner, 2026-12-22: *"Leave them out"*), steps without a cue in the Flow are not given one; the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No voltage, count or line shows at s0, and the sliders are locked.
- At the defaults the graph reads 20.0 mV, 0.806 mV and 24.8 counts; the scene reads 1241, then 1216.
- The scene states were **read and computed, not played**.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
