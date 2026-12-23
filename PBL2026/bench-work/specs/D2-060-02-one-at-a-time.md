# D2-060-02: One non-ideality at a time

```yaml
id: D2-060-02-one-at-a-time
card: "One non-ideality at a time"
module: notes/Day02/060-dc-lab/en.md
bench: Animation
library: "dc-chain (card 1's scene, D2-060-01 §3), played by this card's sequence"
dimensions: 2D
stand_in: "the brief page's drawing as a still per row (`draw2`)"
optional_benches: []
real_thing: "the chain of card 1 with one real imperfection at each stage"
minutes: 7.1
card_minutes: 7.1
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F11, D1–D4)
learner_action: "predict–observe–explain ×5, flash quiz ×5"
predictions: []
seeds: [S3]
key_variable: "which one error has just been added"
time_scale: "none (steady states; the 0.35 µs window is stated, not played)"
steps: 12
```

The approved picture is this card's sketch (`draw2`) on `bench-work/previews/u024-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> Non-idealities are injected one at a time, in attributable order: shunt tolerance, lead resistance,
> in-amp offset, source impedance against acquisition time, reference drift. The reading is recorded
> after each, so every change has one cause.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Animation Bench, card 1's scene — inject in order, one row each, every row keeping the ones before:
>          (1) R_S at +1 % (10.1 mΩ) → code 1253, 1.0095 A;
>          (2) sense leads moved off the Kelvin pads, picking up 0.1 mΩ of copper (`lead_resistance` reveal) →
>              1266, 1.0200 A;
>          (3) in-amp V_os +100 µV → 1278, 1.0296 A;
>          (4) a grounded channel converted just before ours, so the capacitor starts from 0 V each time; through the
>              5.6 kΩ between in-amp and pin, the acquisition window shortened from 1 µs to 0.35 µs leaves the sample
>              0.5 % short → 1272, 1.0248 A;
>          (5) V_ref drifts 1 % low, 3.267 V, firmware still assumes 3.3 V → 1284, 1.0345 A.
>          Beside it: the recording table and the reading against row number, with the conventional true value, 1.000 A,
>          as a line. The budget bands are held back until card 4, whose question they answer. After row 5, Explore:
>          any error switched on or off alone. Look for: each row moving for one reason; row 4
>          moving the other way.
>          Status: needs Animation Bench: scene `dc-chain`
> ASK      poe (before each injection, five times) — "Which way will the reading move, and by roughly how much?"
>          options: Up about 1 % | Down about 1 % | Up about 0.5 % | Down about 0.5 % | No change
>          answer: rows 1, 2, 3, 5: up about 1 % · row 4: down about 0.5 %
>          reveal: the row's reading, added to the table and the graph
>          explain: Shunt, copper and offset each add to the voltage the in-amp sees, an unsettled sample is
>          short of its target, and a low reference makes every code larger while the firmware still divides by
>          3.3 V.
>          depth: understand    practice: analysing data
> ASK      flash (after each row) — "Where did this one enter: organ, pathway or processor?"
>          options: Organ (the sensor) | Pathway (wiring, conditioning) | Processor (ADC, reference, firmware)
>          answer: shunt → organ · leads → pathway · offset → pathway · settling → where pathway meets processor
>          (the ADC input; let the room argue it) · reference → processor
>          explain: Each row has one address on the path, which is what makes the table a diagnosis instead of a
>          list of symptoms.
>          depth: understand    practice: arguing from evidence
> HARVEST  S3 — "On Day 1 the eye gave us three places information is spoiled: the organ, the pathway, the
>          processor. Every row of this table has an address in one of them. Say which before we move on."
> FAULT    Row 1, shunt at its tolerance limit: organ.
> FAULT    Row 2, sense leads off the Kelvin pads: pathway.
> FAULT    Row 3, in-amp offset: pathway.
> FAULT    Row 4, acquisition window too short for the source: the ADC input.
> FAULT    Row 5, reference drift: processor.
> FAULT    Bonus row, firmware: 050's version B conversion in `dc-lab`: the reading collapses to a few
>          milliamps, of either sign: 0.007 A on row 0's code, −0.005 A on row 5's; processor.

- **Insight**: each row moves for one reason and has one address on the path, so the table is a diagnosis and not a list of symptoms.
- **Kind of knowledge**: *a contrast between states*, five times on one circuit (B17: one reading axis throughout).
- **Why this bench, and why not a still**: the cause turns rose on the circuit while the reading steps beside it: which part, which way, how much.
- **Key variable**: which one error has just been added.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 2.61 | 339 words ÷ 130 wpm |
| five predictions and five "where did it enter?" | 4.50 | the brief's estimate |
| **Card total / of which on the bench** | **7.1 / 7.1** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 25`): the Flow is 1,092 words, 8.4 min; the five cards come to **19.8 min**, about 3 min more with the changes of bench
(the brief's estimate): inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**The scene is card 1's** (`D2-060-01-build-the-chain.md` §3). Beside it, this card adds:

| Part (id) | What it is |
|---|---|
| `table` | the script panel's recording table: row · what was injected · code · reading · change from the previous row (in points of 1.000 A) · where it entered |
| `graph` | the reading against the row number, 0.99 to 1.04 A, with a dashed line at *1.000 A, conventional true value* |

**No budget band here** (owner's D2): the bands answer card 4's question, so they wait for it. Each row keeps the ones before. A fault is rose, with its row number in a ring on
the part. In row 4 the stage shows channel A's 0 V conversion just before ours, and *window 0.35 µs*. FR: *ligne · défaut injecté · code · lecture · écart · où il est entré*.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1, p2 `[[ask]]`, `[[pause]]`, the table | One change at a time, from row 0 · Un seul changement à la fois, depuis la ligne 0 | row 0: 1241; 0.9998 A; rows 1 to 5 empty |
| s1a | *"Row 1: …"* | Row 1: the shunt at + 1 %. Which way? · Ligne 1 : shunt à + 1 %. Dans quel sens ? | 10.1 mΩ; every voltage, the code and the reading blank |
| s1b | `[[reveal]]` | +0.97 % of 1.000 A since the row before · +0.97 % de 1.000 A depuis la ligne précédente | 1253; 1.0095 A |
| s2a | *"Row 2: …"* | Row 2: 0.1 mΩ of copper in the sense leads. Which way? · Ligne 2 : 0.1 mΩ de cuivre dans les fils de mesure. Dans quel sens ? | 0.1 mΩ; every voltage, the code and the reading blank |
| s2b | `[[reveal]]` | +1.05 % of 1.000 A since the row before · +1.05 % de 1.000 A depuis la ligne précédente | 1266; 1.0200 A |
| s3a | *"Row 3: …"* | Row 3: 100 µV of offset. Which way? · Ligne 3 : 100 µV de décalage. Dans quel sens ? | +100 µV; every voltage, the code and the reading blank |
| s3b | `[[reveal]]` | +0.97 % of 1.000 A since the row before · +0.97 % de 1.000 A depuis la ligne précédente | 1278; 1.0296 A |
| s4a | *"Row 4: …"* | Row 4: the window cut to 0.35 µs, after a grounded channel. Which way? · Ligne 4 : fenêtre réduite à 0.35 µs, après une voie à la masse. Dans quel sens ? | 0.35 µs; every voltage, the code and the reading blank |
| s4b | `[[reveal]]` | −0.48 % of 1.000 A since the row before · −0.48 % de 1.000 A depuis la ligne précédente | 1272; 1.0248 A |
| s5a | *"Row 5: …"* | Row 5: reference 1 % low. Which way? · Ligne 5 : référence 1 % trop basse. Dans quel sens ? | 3.267 V; every voltage, the code and the reading blank |
| s5b | `[[reveal]]` | +0.97 % of 1.000 A since the row before · +0.97 % de 1.000 A depuis la ligne précédente | 1284; 1.0345 A |
| s6 | p *"After each row…"*, p *"That is the eye…"* | Every error has an address: organ, pathway or processor · Chaque erreur a une adresse : organe, voie ou processeur | the five places |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the table's headings | hold | lands whole | s0 |
| s1a | the faulty part changes, 0.6 s | 1 | the part turns rose and takes its number | hold | lands whole | s1a |
| s1b | code, reading, then the row and its point on the graph | 2 | a chain: cause before effect; the step's sign is written | hold | lands whole | s1b |
| s2a | the faulty part changes, 0.6 s; the previous row's place lands | 2 | the part turns rose and takes its number | hold | lands whole | s2a |
| s2b | code, reading, then the row and its point on the graph | 2 | a chain: cause before effect; the step's sign is written | hold | lands whole | s2b |
| s3a | the faulty part changes, 0.6 s; the previous row's place lands | 2 | the part turns rose and takes its number | hold | lands whole | s3a |
| s3b | code, reading, then the row and its point on the graph | 2 | a chain: cause before effect; the step's sign is written | hold | lands whole | s3b |
| s4a | the faulty part changes, 0.6 s; the previous row's place lands | 2 | the part turns rose and takes its number | hold | lands whole | s4a |
| s4b | code, reading, then the row and its point on the graph | 2 | a chain: cause before effect; the step's sign is written | hold | lands whole | s4b |
| s5a | the faulty part changes, 0.6 s; the previous row's place lands | 2 | the part turns rose and takes its number | hold | lands whole | s5a |
| s5b | code, reading, then the row and its point on the graph | 2 | a chain: cause before effect; the step's sign is written | hold | lands whole | s5b |
| s6 | row 5's place lands, then row 4's; held | 1 | words, not colour | hold | lands whole | s6 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's transport (Previous, Play, Replay, Reset, Next, Speed, Autoplay); Symbols IEC \| US (IEC); EN \| FR (hidden when hosted); the hardware's own controls (§3) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the library's `params`, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 12 steps of §4a |
| The picture | yes | the reading | the parts of card 1, the table, the graph |
| Controls | in View and Study | each control's value | §5 |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. The poe fires at each s*n*a, with the voltages, code, reading and graph point hidden (B9); s*n*b reveals it. The flash fires after each s*n*b; the row's place is written as the next row opens. Row 4's stays *?* until s6, so the room can argue it.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Row 4 is the trap: expect "up" out of habit. It works only because a grounded channel is read first; converted alone, the capacitor keeps its charge and the error is gone by the second reading (D1·070). Bonus: switch the firmware to 050's version B and the reading collapses to a few milliamps, negative on row 5's code.*
  - FR: *La ligne 4 est le piège : attendez « plus haut » par habitude. Elle ne marche que parce qu'une voie à la masse est lue avant ; seule, la voie garde sa charge et l'erreur disparaît dès la deuxième lecture (D1·070). Bonus : avec la version B du 050, la lecture tombe à quelques milliampères, négative sur le code de la ligne 5.*
- **7e. Explore** (B11): after s6, any of the five switched on or off alone (owner's D4), on the parts themselves. Alone they read 1253, 1253, 1253, 1235 and 1253. Try: which two cancel best? (Row 4 and any other: half of it.)

## 8. Faithfulness (the quality bar)

| Row | At the in-amp's input | At the capacitor | Code (before truncation) | Reading | Change, points of 1.000 A |
|---|---|---|---|---|---|
| 0 | 10.00 mV | 1.0000 V | 1241 (1241.2) | 0.9998 A | — |
| 1 | 10.10 mV | 1.0100 V | 1253 (1253.6) | 1.0095 A | +0.97 |
| 2 | 10.20 mV | 1.0200 V | 1266 (1266.0) | 1.0200 A | +1.05 |
| 3 | 10.30 mV | 1.0300 V | 1278 (1278.4) | 1.0296 A | +0.97 |
| 4 | 10.30 mV | 1.0249 V | 1272 (1272.1) | 1.0248 A | −0.48 |
| 5 | 10.30 mV | 1.0249 V | 1284 (1284.9) | 1.0345 A | +0.97 |

Row 4: τ = 6.6 kΩ × 10 pF = 66 ns; e^(−0.35 / 0.066) = **0.498 % short** ✓ (*"0.5 %"*), from 0 V each time. With the same channel converted again and again it is 1278, no change: hence the
grounded channel. Row 2's extra count is rounding: 1266.04 has just reached its code. 0.1 mΩ of copper is about 1.2 mm of AWG 24 wire (84.2 mΩ/m). Version B on codes 1241 and 1284
(16-bit `int`): 7 mV and −5 mV at the pin, **0.007 A and −0.005 A** ✓.

- [x] Animation: every stop's mechanism and value recomputed; the model line of card 1 stays on the stage.
- [x] Every sign and size matches the PLAN's answers: up about 1 %, four times; down about 0.5 % in row 4.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the course's models: truncating converter, 3.3 V, 12 bits; R_on 1 kΩ, C_s 10 pF); A3 ✓; A4 ✓ (U024's cross-reference check);
A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F11 applied and re-checked 2026-12-22); A8 ✓.

## 9. Faults and non-ideal behaviour

The PLAN's six FAULTs, verbatim in §1: rows 1 to 5 are s1 to s5. The bonus row belongs to card 3's program (version B in place of the conversion) and is the presenter's to
show or skip: it has no step here.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): a fault is told by its number and its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s6: the circuit with five numbers and the full table.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| This card's sequence, the table and the graph | in `dc-chain` | the Benches lane | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

As card 1's §12. **New here**: a recording table and a small graph that fill row by row with the scene; faults that add up or stand alone; a value hidden until its step.

**Benches, 2026-12-23 (2803, 2865)**: `dc-chain` **0.1.0** is released and Animation Bench **0.39.0** carries it. Every setting §4a needs exists (`panel: record`, `row`, `hide`, `places`, `faults: free`); words are from 14 px on a 1920 stage, and it does not run on a phone (a tablet plays it). The stand-in stays until Studio and Scope have 0.39.0.

## 13. Stand-in for the lecture

One still per row from the brief page, with the room's own table on the script panel. It loses the change happening; the numbers are all there.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- The six codes are 1241, 1253, 1266, 1278, 1272, 1284.
- No budget band is visible at any step.
- No code, reading or point shows before its reveal; row 4's place stays open until s6.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
