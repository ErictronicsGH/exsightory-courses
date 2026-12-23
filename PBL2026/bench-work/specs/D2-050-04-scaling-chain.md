# D2-050-04: Scaling: from code to engineering unit

```yaml
id: D2-050-04-scaling-chain
card: "Scaling: from code to engineering unit"
module: notes/Day02/050-calibration-and-maths/en.md
bench: Maths (Graph)
library: "scaling-chain (Maths work)"
dimensions: 2D
stand_in: "the Equation block in Studio, with the PLAN's worked example"
optional_benches: []
real_thing: "a 500 mV + 10 mV/°C linear sensor on the course's 12-bit, 3.3 V converter"
minutes: 2.2
card_minutes: 2.2
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F12, D1–D3)
learner_action: "none"
predictions: []
seeds: [S1]
key_variable: "V_ref in the firmware's sum"
time_scale: "none (states, not a process in time)"
steps: 4
```

The approved picture is this card's sketch on `bench-work/previews/u023-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> A raw code means nothing until the software relates it, through the electrical quantity and the
> sensor relationship, to the physical quantity and its unit. For a simple linear system that is a
> scaling equation.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench: Graph — the scaling chain with each stage coloured to its place on the path:
>          V = code × V_ref / 4096, then T = (V − V₀) / S. Worked example: a linear sensor with V₀ = 500 mV at 0 °C and S =
>          10 mV/°C on a 3.3 V, 12-bit converter: code 1241 → 1.000 V → 50.0 °C. Drive: change V_ref from 3.3 V
>          to 3.0 V and watch the same code become a different temperature.
>          Look for: the code meaning nothing until every stage's constant is known.
>          Status: needs Maths Bench: Graph work `scaling-chain`
> HARVEST  S1 — "On Day 1 the driver from Kumasi to Accra never asked why his passengers travelled. Here is who
>          does ask: the scaling equation is where the code finally learns what it means."

- **Insight**: a code becomes a temperature only through every constant on its way; change one and the same code means something else.
- **Kind of knowledge**: *a relation between quantities*, in two linked steps.
- **Why this bench, and why not a still**: the dashed path from code to volts to degrees shows the two sums as one walk, and the wrong reference sends it somewhere else.
- **Key variable**: V_ref in the firmware's sum.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 2.16 | 281 words ÷ 130 wpm |
| **Card total / of which on the bench** | **2.2 / 2.2** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 2,682 words, 20.6 min; the eleven cards come to **28.6 min** (card 3 has no bench). The brief page
said about 31, because it added time for changing benches. Reported, not trimmed.

## 3. The scene: what is on the bench

Two graphs sharing one height, volts:

| Part (id) | What it is | Expression |
|---|---|---|
| `to-volts` | left: volts against code, 500 to 1,900 | `x*r/4096`, r = V_ref |
| `to-degrees` | right: volts against temperature, −8 to 118 °C | `0.5 + 0.01*x` |
| `walk` | a dashed teal line: up from the code, across, down to the temperature | (c, c·r/4096) → (T, V) → (T, 0.4 V) |
| `ghost` | the 3.3 V line, faint, when V_ref is moved | `x*3.3/4096` |
| `read` | *1241 → 1.000 V → 50.0 °C* | §8 |

**Meet the parts** (s0): the two graphs and their axes. **Colour**: code to volts violet, volts to degrees amber, the walk teal.
Words: *ADC code* · *code du CAN*; *temperature (°C)* · *température (°C)*. **Framing**: one.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 *"Suppose an ADC produces…"*, p2 (the driver) | A code, and a temperature: what joins them? · Un code et une température : qu'est-ce qui les relie ? | both axes, no lines |
| s1 | p3 *"The software therefore needs to know…"* | First, volts: code × V_ref / 4096 · D'abord des volts : code × V_ref / 4096 | 1241 → 1.000 V |
| s2 | the chain, p4 | Then the sensor: 500 mV at 0 °C, 10 mV per degree · Puis le capteur : 500 mV à 0 °C, 10 mV par degré | 1.000 V → 50.0 °C |
| s3 | p5 *"The important lesson is…"*, p6 | The same code with V_ref taken as 3.0 V: 40.9 °C · Le même code avec V_ref à 3.0 V : 40.9 °C | 0.909 V, 40.9 °C |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the violet line, then the walk's first half | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the amber line, then the walk's second half | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the violet line turns; the walk follows; held | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the graph with its step's title, *back*, *next*, *full screen* |
| View (details) | everyone | the steps; *Code* 621 to 1,861 (1241); *V_ref used by the firmware* 3.00 to 3.60 V in 0.01 (3.30); the tracer |
| Edit (session only) | everyone; a student's own copy | the window, the parameters' ranges; nothing is saved to the course |
| Authoring | authors | the Graph's own authoring |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: nothing.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 4 steps of §4a |
| The picture | yes | the temperature | the parts of §3 |
| Controls | in View and Study | each control's value | §5 |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: No activity. The PLAN's Drive is s1 to s3.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the last step is held to the end of the card.
- **7d. Teacher tip** (B20; ours):
  - EN: *The 75.7 °C the Flow ends on belongs to another sensor, one whose 0 to 100 °C fills the range: 3102/4096 of 100. On the sensor drawn here 3102 would be 200 °C. That is the lesson: the code alone does not say.*
  - FR: *Le 75.7 °C de la fin vient d'un autre capteur, dont 0 à 100 °C remplit la plage : 3102/4096 de 100. Avec le capteur dessiné ici, 3102 vaudrait 200 °C. C'est la leçon : le code seul ne dit rien.*
- **7e. Explore** (B11; ours): keep the code at 1241 and find the V_ref that makes it read 60 °C (3.63 V is outside the slider: 3.60 V gives 59.1 °C).

## 8. Faithfulness (the quality bar)

1241 × 3.3 / 4096 = 0.99983 V → (0.99983 − 0.5)/0.01 = 49.98 → **50.0 °C** ✓. With 3.0 V: 0.90894 V → 40.89 → **40.9 °C**. With 3.6 V: 1.09072 V → 59.07 → 59.1 °C.
60 °C needs 1.1 × 4096/1241 = 3.631 V. The Flow's 3102 on a 0 to 100 °C range: 3102/4096 × 100 = 75.73 → **75.7 °C** ✓ (3102/4095 gives 75.75, shown as 75.8: the course divides by 4096). On this
sensor 3102 is 2.49917 V → 199.9 °C. Half a step (D2·040) is 0.04 °C: below the display, and calibration takes it out with the offset.

**A1–A8**: A1 ✓ (above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U023's cross-reference check); A5 ✓ (no time axis); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F12 applied and
re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None. A wrong V_ref in the firmware is D1·090's fault, seen here as s3.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the two lines are on two graphs; the walk is dashed. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `scaling-chain` (Maths work) | `.benchmaths` | the Benches lane, from this spec | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: window, curves with a `domain`, dashed curves, authored points, parameters on sliders, reference lines, a note, steps with `stage` and `say`; the expression parser reads `ln` and `exp`-style powers (2789).

**Asked already** (crossing 2789, answered 2026-12-22; Benches' unit MTH19c, not started): readouts of an expression with words and a unit
(M2), a marker bound to a parameter (M5), words on an authored point (M6), a step that sets parameters (M9), **graphs side by
side** (M10). A Maths work in a course card at a named step (M1) is Core's and Studio's.

**New here**: two graphs that share one axis, with a path drawn across both (part of M10).

**Benches answered 2800 on 2026-12-22**: this work waits on two graphs side by side (M10); its other needs join MTH19c. No date. **Keep the stand-in.**

## 13. Stand-in for the lecture

The Equation block in Studio, with the PLAN's worked example. It loses the side-by-side view. The stills of `u023-preview.html` are the second fallback.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- 1241 reads 1.000 V and 50.0 °C; at 3.0 V, 40.9 °C.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
