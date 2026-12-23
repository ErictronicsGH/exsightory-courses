# D2-050-07: Calibration: compare with a known reference

```yaml
id: D2-050-07-calibration-line
card: "Calibration: compare with a known reference"
module: notes/Day02/050-calibration-and-maths/en.md
bench: Maths (Graph)
library: "calibration-line (Maths work)"
dimensions: 2D
stand_in: "one graph at a time on today's Maths Bench: the error graph (points, the best line, then what is left)"
optional_benches: []
real_thing: "a temperature system indicating 1.8, 26.2, 51.1 and 76.5 °C at references of 0, 25, 50 and 75 °C"
minutes: 3.4
card_minutes: 3.4
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F12, D1–D3)
learner_action: "predict–observe–explain"
predictions: []
seeds: [S2]
key_variable: "what has been taken out of the error"
time_scale: "none (states, not a process in time)"
steps: 5
```

The approved picture is this card's sketch on `bench-work/previews/u023-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> Calibration establishes or verifies the relationship between an instrument's indication and a known
> reference, repeated at several points across the range. Plotted against the inputs, the results form
> the calibration curve.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Maths Bench: Graph — the calibration table as a data series, reference 0, 25, 50, 75 °C against
>          indication 1.8, 26.2, 51.1, 76.5 °C, with the ideal line y = x as a curve, then a linear fit with R²,
>          then the residuals (indication − fit) as a second series on their own axis.
>          Drive: points → ideal line (every point above it) → linear fit (offset 1.55 °C, slope 0.996,
>          R² = 0.9999) → residuals (+0.25, −0.25, −0.25, +0.25 °C).
>          Look for: offset and gain read straight off the fitted line, and a bow left over that no straight
>          line can take out.
>          Status: needs Maths Bench: Graph work `calibration-line`
> ASK      poe (before the fit is drawn) — "Work out the error on each row. Is it a constant offset, or does it
>          change across the range?"
>          options: A constant offset | It grows steadily across the range | It changes, but not steadily |
>          There is no real error
>          answer: It changes, but not steadily
>          reveal: the linear fit, then its residuals
>          explain: The errors are +1.8, +1.2, +1.1 and +1.5 °C; a straight line takes out about 1.55 °C of
>          offset and a −0.4 % gain error and leaves ±0.25 °C that bends, which is nonlinearity.
>          depth: understand    practice: analysing data
> HARVEST  S2 — "On Day 1 the child saw sugar, and someone said 'this is called sugar'. Recognition was learnt by
>          association. Each row of this table is that moment for our system: what it indicates, paired with
>          what a reference says it is."

- **Insight**: an error table splits into a shift, a tilt and a bend, and a straight line can only ever take out the first two.
- **Kind of knowledge**: *a relation between quantities*; B17: the error on its own scale beside the two readings.
- **Why this bench, and why not a still**: against 0 to 75 °C the errors are invisible; on their own scale the shift, the tilt and the bend are three shapes.
- **Key variable**: what has been taken out of the error.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 2.42 | 314 words ÷ 130 wpm |
| the poe: answer window and tally | 1.00 | estimate, by D2·030's and D2·040's figures |
| **Card total / of which on the bench** | **3.4 / 3.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 2,682 words, 20.6 min; the eleven cards come to **28.6 min** (card 3 has no bench). The brief page
said about 31, because it added time for changing benches. Reported, not trimmed.

## 3. The scene: what is on the bench

**The system of cards 7, 8 and 10**: indication = 1.8 + 0.966 T + 0.0004 T² (°C). It passes exactly through the PLAN's four points
(1.8, 26.2, 51.1, 76.5), and is the one smooth curve used between them; the stage says so.

| Part (id) | What it is | Expression |
|---|---|---|
| `readings` | left: indication against reference, four points | the card's table |
| `ideal` | left: the dashed diagonal; right: the dashed zero | `x`; `0` |
| `best` | the best line, amber, on both graphs | `1.55 + 0.996*x`; right `1.55 − 0.004*x` |
| `errors` | right: indication − reference, four points with a stem to zero | + 1.8, + 1.2, + 1.1, + 1.5 °C |
| `left-over` | right, s4: indication − best line, four points | + 0.25, − 0.25, − 0.25, + 0.25 °C |
| `bend` | right, s4: dotted, *one smooth curve through the four points* · *une courbe lisse par les quatre points* | `0.25 − 0.03*x + 0.0004*x^2` |

**Colour**: readings teal, errors rose, the best line amber, the ideal white and dashed. **Framing**: one.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 to p4, the table | Four references, four indications · Quatre références, quatre indications | the four points, left |
| s1 | p5 `[[ask]]`, `[[pause]]` | Work out the error on each row · Calculez l'erreur de chaque ligne | the right axis, empty |
| s2 | the poe's reveal | Every reading is high, by an amount that changes · Tout est trop haut, d'une quantité qui change | +1.8 +1.2 +1.1 +1.5 |
| s3 | p6 *"The differences … tell us something…"* | The best line: 1.55 °C of offset, a gain of 0.996 · La meilleure droite : 1.55 °C de décalage, un gain de 0.996 | R² 0.9999 |
| s4 | p6 *"…apply an appropriate correction"*, p7 to p9 | Take the line out: a bend is left · On retire la droite : il reste une courbure | ±0.25 °C |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | the points land | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the ideal line | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the four errors rise from zero, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the amber line | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the points move to their residuals, 0.8 s; held | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the graph with its step's title, *back*, *next*, *full screen* |
| View (details) | everyone | the steps; the tracer on both graphs; *best line* on or off; the tracer |
| Edit (session only) | everyone; a student's own copy | the window, the parameters' ranges; nothing is saved to the course |
| Authoring | authors | the Graph's own authoring |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 5 steps of §4a |
| The picture | yes | offset and gain of the best line | the parts of §3 |
| Controls | in View and Study | each control's value | §5 |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s1, with the error graph empty (B9). s2 to s4 are the reveal.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect "a constant offset": they are all positive. Ask how much a single shift would leave. The next card finds an offset of 1.8, not 1.55: that line goes exactly through two points, this one passes nearest to all four. Both are right.*
  - FR: *Attendez-vous à « un décalage constant » : tout est positif. Demandez ce qu'un seul décalage laisserait. La carte suivante trouve 1.8 et non 1.55 : sa droite passe par deux points exactement, celle-ci au plus près des quatre. Les deux sont justes.*
- **7e. Explore** (B11; ours): subtract only 1.8 °C from every reading: which row is worst? (50 °C, − 0.7).

## 8. Faithfulness (the quality bar)

Errors: 1.8, 1.2, 1.1, 1.5 ✓. Least squares: slope Σ(x − 37.5)(y − 38.9)/3125 = 0.996, offset 38.9 − 0.996 × 37.5 = **1.55** ✓; residuals **+0.25, −0.25, −0.25, +0.25** ✓; R² = **0.99992** ✓. The bend:
1.8 + 0.966x + 0.0004x² − (1.55 + 0.996x) = 0.25 − 0.03x + 0.0004x²: at 25, 0.25 − 0.75 + 0.25 = −0.25 ✓; lowest −0.3125 at 37.5 °C. Explore: 1.1 − 1.8 = −0.7 ✓.

**A1–A8**: A1 ✓ (above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U023's cross-reference check); A5 ✓ (no time axis); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F12 applied and
re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None. The non-ideal effect is the bend.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): errors have stems, residuals a dotted curve, the best line is named. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `calibration-line` (Maths work) | `.benchmaths` | the Benches lane, from this spec | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: window, curves with a `domain`, dashed curves, authored points, parameters on sliders, reference lines, a note, steps with `stage` and `say`; the expression parser reads `ln` and `exp`-style powers (2789).

**Asked already** (crossing 2789, answered 2026-12-22; Benches' unit MTH19c, not started): readouts of an expression with words and a unit
(M2), a marker bound to a parameter (M5), words on an authored point (M6), a step that sets parameters (M9), **graphs side by
side** (M10). A Maths work in a course card at a named step (M1) is Core's and Studio's.

**New here**: a stem from a point to an axis; a step that moves points from one value to another.

**Benches answered 2800 on 2026-12-22**: this work waits on two graphs side by side (M10); its other needs join MTH19c. No date. **Keep the stand-in.**

## 13. Stand-in for the lecture

One graph at a time on today's Maths Bench: the error graph (points, the best line, then what is left). It loses the side-by-side view. The stills of `u023-preview.html` are the second fallback.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- The poe opens on an empty error graph.
- s4 reads + 0.25, − 0.25, − 0.25, + 0.25.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
