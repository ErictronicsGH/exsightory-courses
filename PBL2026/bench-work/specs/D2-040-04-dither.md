# D2-040-04: Dither: adding noise on purpose

```yaml
id: D2-040-04-dither
card: "Dither: adding noise on purpose"
module: notes/Day02/040-oversampling/en.md
bench: Coding
library: "oversample (Coding work), section dither"
dimensions: n/a
stand_in: "the same program as text on today's Coding Bench"
optional_benches: []
real_thing: "a quiet input with dither added before the course's 12-bit converter"
minutes: 1.8
card_minutes: 2.7
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F13, D1–D4); text proposals T1, T3 and T5 declined, the Flow stays as it is
learner_action: predict–observe–explain
predictions: []
seeds: [S7]
key_variable: "the dither: off, or about one step of it"
time_scale: "none (each run lands whole)"
steps: 4
```

The approved picture is this card's sketch on `bench-work/previews/u022-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> When the signal is too quiet, add deliberate noise — dither — and oversampling works again. Noise,
> the enemy of the last module, becomes a resource.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — `oversample` with its dither switch: σ = 0 input plus deliberate dither, first
>          uniform ±½ LSB, then Gaussian 1 LSB RMS; input 2047.9 LSB, N = 256. Drive: dither off (2047.50) →
>          uniform dither on (2047.90 ± 0.03), its histogram 2047 and 2048 in the ratio 60 : 40 → Gaussian
>          (2047.90 ± 0.07), its histogram wider.
>          Look for: adding noise taking the error from 0.4 LSB to a few hundredths; the staircase of card 3
>          melting into a straight line.
>          Status: needs Coding Bench: `oversample` (dither control)
> ASK      poe (before the run) — "We are about to add noise to the measurement. What happens to the averaged
>          result?"
>          options: It gets noisier | It moves closer to the true value | Nothing changes | It drifts at
>          random
>          answer: It moves closer to the true value
>          reveal: dither on, the result and the histogram
>          explain: With dither the chance of reading 2048 rather than 2047 becomes proportional to where the
>          value sits between the middles of the two steps, 40 % here, so the average of many codes, plus the
>          half step, lands on 2047.9.
>          depth: understand    practice: constructing explanations
> HARVEST  S7 — "The last digit that would not sit still: in 030 it was noise. Here it is the thing that makes
>          the extra bits real."
> ANALOGY  A ruler marked only in whole centimetres, read to the nearest mark, measuring a 2.4 cm step: held
>          still it says 2 every time; jiggled at random by about a centimetre, it says 3 on about four
>          readings in ten, and the average finds the 0.4. It breaks where real dither must be independent of
>          the signal and of known size, which a hand's jiggle is not.

- **Insight**: noise added on purpose makes the share of the higher code follow the input, so the average can find where the input sits inside the step.
- **Kind of knowledge**: *a contrast between states* (dither off, on); B17 as card 3.
- **Why this bench, and why not a still**: the room has just seen the staircase; one press melts it, on the same stage and the same input.
- **Key variable**: the dither: off, or about one step of it.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the Flow outside the question | 1.42 | the card's 185 words ÷ 130 wpm, the question included |
| the poe: answer window and tally | 1.00 | estimate, by D2·030's figures |
| three runs, about 5 s each | 0.25 | estimate, by D2·030's figures |
| **Card total / of which on the bench** | **2.7 / 1.8** | the bench's share: from its first stop in use to the end of the speech it carries |

**Module check** (`targetMinutes: 40`): the Flow is 1,494 words, 11.5 min; the seven cards come to **20.8 min**. The brief page said about 26, because it
added bench time that these tables count under the speech. Reported, not trimmed.

## 3. The scene: what is on the bench

Card 3's stage, unchanged (D2-040-03 §3), with the input's own noise at 0 and one control added:

| Part (id) | What it is | Source |
|---|---|---|
| `dither` | a three-way switch: *off* · *uniform, one step wide (±½ LSB)* · *Gaussian, 1 LSB RMS*; FR *sans* · *uniforme, un pas de large (±½ LSB)* · *gaussien, 1 LSB efficace* | the PLAN |
| `dither-note` | *dither: noise we add before the converter, unrelated to the signal* · *dither : un bruit ajouté avant le convertisseur, sans lien avec le signal* | the Flow |

**Meet the parts** (s0): card 3's quiet state (s3 there) with the switch at *off*. **Colours and framing**: card 3's.

**The program** is `quiet-run` (D2-040-03 §3) with `sigma = 0.0` and `dither` set to `"off"`, `"uniform"` or `"gaussian"`.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`).

| # | Flow paragraph | What changes | Values on the stage | Presenter's control |
|---|---|---|---|---|
| s0 | p1 `[[ask]]` | The quiet input again: result 2047.50, 0.4 of a step short · L'entrée silencieuse : 2047.50, il manque 0.4 pas | −0.40 | Next |
| s1 | p3 `[[demo]]`, p4 `[[reveal]]` | Add dither one step wide: the average lands on the input · Un dither d'un pas de large : la moyenne tombe sur l'entrée | 2047.91, +0.01 | Next, after the poe |
| s2 | p5 *"Look at the histogram…"* | 2047 on about 60 % of the readings, 2048 on about 40 % · 2047 sur environ 60 % des lectures, 2048 sur environ 40 % | 59.4 / 40.6 % | Next |
| s3 | p6 *"The dither has to be…"*, p7 | Gaussian dither works too, over more codes · Un dither gaussien marche aussi, sur plus de codes | 2047.89, −0.01 | Next |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the switch moves; the staircase straightens, 0.8 s; the error bar closes | 1, a chain | the switch, then the line, then the error bar: cause before effect | hold | lands whole | s1 |
| s2 | the histogram lit, the rest quieted | 1 | the switch, then the line, then the error bar: cause before effect | hold | lands whole | s2 |
| s3 | the histogram widens; held for p7 | 1 | the switch, then the line, then the error bar: cause before effect | hold | lands whole | s3 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): on the wall the presenter, with Next and Back over the stops; the wall draws the stage flat, as
state, and computes nothing (the leader's device runs the program). In Study Mode and Scope the learner paces.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the card's section alone: the stage, the firmware's first lines, *back*, *play*, *next* and the step's name, **Run**, *full screen* |
| View (details) | everyone | the whole program, its text output, **Run**, *Replay*; *Dither* (three-way, default off); *True input* as card 3 |
| Edit (session only) | everyone; a student's own copy | the editor on this card's cell, **Run**, **reset**, **compare**; nothing is saved to the course |
| Authoring (Course Studio) | authors | cells, stops and their titles, controls, presenter's notes, `allow`, Finish (runs recorded, publish) |

- **The presenter's strip** (B20): the next stop's title (§4a) and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait: the stage first, full width, its panels stacked; then the controls one per line; the step's
  title; Back and Next at 44 px. One finger scrolls the page. Fallback: the stills with their titles.

## 6. The frame

The Coding Bench draws no chrome of its own; the views draw the keys and steps it declares.

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| The play bar | yes | the stop's title | the stops of §4a |
| The stage | yes | the result and its error | the histogram, the averaged result for every input |
| The controls' row | in View and Study | each control's value | §5 |
| The outline (View) | yes | — | the work's sections |
| Edit's tools | in Edit | — | run, reset, compare |
| The trace | no | — | the runs pass the trace's 10,000 steps |

Run states: *recorded*, *running*, *done*. Nothing sits over the stage.

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at p1 on s0, before the switch moves (B9). s1 and s2 are the reveal.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over s2. In Study, done means the question answered and the input moved with the dither on.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect "it gets noisier": each reading does; the average does not. Ask where 40 % comes from: 2047.9 sits four tenths of the way from the middle of one step (2047.5) to the middle of the next (2048.5). Too little dither leaves the staircase; too much only costs more samples.*
  - FR: *Attendez-vous à « plus bruité » : chaque lecture, oui ; la moyenne, non. Demandez d'où viennent les 40 % : 2047.9 est aux quatre dixièmes du chemin entre le milieu d'un pas (2047.5) et celui du suivant (2048.5). Trop peu de dither laisse l'escalier ; trop coûte des échantillons.*
- **7e. Explore** (B11; ours), after the last stop: uniform dither on, move the input from 2047.5 to 2048.5: what does the share on 2048 do? (it runs from 0 to 100 %, in proportion).

## 8. Faithfulness (the quality bar)

Uniform dither ±½ LSB at input x between 2047.5 and 2048.5: the share on 2048 is x + ½ − 2048 = **0.40** at 2047.9; on 2047, **0.60** ✓. Mean code
2047.40, plus ½ = **2047.90** ✓. The expected result equals the input at every input: the line is exactly straight.

| Dither | Expected result | Spread of a result, N = 256 | The seeded run (seed 36) |
|---|---|---|---|
| off | 2047.500 | 0 | 2047.50, −0.40 |
| uniform ±½ LSB | 2047.900 | √(0.6 × 0.4) ÷ 16 = **0.031** | **2047.91, +0.01**; 59.4 / 40.6 % |
| Gaussian 1 LSB | 2047.900 | 1.041 ÷ 16 = **0.065** | **2047.89, −0.01**; seven codes, 34.8 and 28.1 % on 2047 and 2048 |

The PLAN's *"± 0.03"*, *"± 0.07"*, *"60 : 40"* ✓. The ruler: 2.4 cm read to the nearest centimetre with a uniform ±½ cm jiggle reads 3 on 40 % ✓. Steps: 22,744 to 32,196.

- [x] The numbers on the stage are the numbers the program prints; the stage adds none of its own.
- [x] **Run on the bench's own machine** (`@exsight/tools` 0.103.1, profile `python-p3@1`) and on **CPython**: same output, byte
  for byte, in every state (2026-12-22).
- [n/a] *Compiles for the named MCU*: the program models the converter and runs in Python; the stage says *modelled*.

**A1–A8**: A1 ✓ (Node and the program, above); A2 ✓ (truncating throughout; the real effect beside the ideal); A3 ✓ (edge cases above); A4 ✓ (cross-references checked, U022); A5 ✓ (the time scale is
the yaml's); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None in the PLAN. Shown by the tip: dither related to the signal, or of the wrong size, leaves an error. A triangle wave (the Flow's example) works when it sweeps whole steps and is not in step with the sampling; it is not modelled here.

## 10. Accessibility, legibility and print

- **Wall** (C2): everything the room reads at 32 pt and 7:1; checked at 1920 × 1080 and 1024 × 768, EN and FR.
- **Reduced motion** (C3): every stop lands whole; the still and its title carry it.
- **Colour** (C4): as card 3; the switch says its state in words. Checked under protanopia, deuteranopia and tritanopia.
- **Keyboard** (C5): Next and Back; with a control in focus the arrow keys move it one step.
- **Print** (C8): the four stills with the table of §8.
- **Languages**: titles, labels and notes in `en` and `fr` (the French is our draft). Numbers, units and program text are not
  translated (as D2-030-01, F-c1-6).

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The work `oversample` (Coding work), section `dither`: this card's part, its stops and notes in EN and FR | `.codebook` format 1 | the Benches lane, from this spec | asked by crossing |
| Stills of every stop, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists** (D2-030-01 §12, read in source 2026-12-22): the work format, sections, code cells with `label`, `reveal`,
`editable` and `presenter`; the Python machine, on which this program runs unchanged; text output; the story's stops; four views.

**Asked already** (crossing 2788, D2-030-01 §12 (a) to (h)), and used again here: a picture on the stage drawn from the
program's data; a paced play; stops that set the controls; layers and locks by stop; running at a reveal stage; one work
serving several cards; a control's value as its decimal; a program's words in two languages.

**Missing, new here**: (p) a three-way choice bound to a name in the program (`dither`), beside sliders.

**Benches' answer (crossing 2793, 2026-12-22; nothing built, the stand-in stays)**: (p) the three-way choice is in the format; its reader is COD14c. The curve as D2-040-03 §12.

## 13. Stand-in for the lecture

As D2-040-03 §13, with three recorded cells (`off`, `uniform`, `gaussian`).

## 14. Findings for the owner

None open. F7 is applied: the 60 : 40 histogram is read under the uniform dither.

## 15. Acceptance: how we know it is built right

- The switch moves only after the poe.
- The histogram reads 59.4 / 40.6 % under the uniform dither.
- The run matches §4 on the wall, the presenter's window and Study Mode, stop for stop, with §8's numbers.
- B1, B5, B6, B9, B12, B13, B16 and C1–C8 checked on the built bench; no more than two movers (B7); nothing flashes (B8).
- ExSight's definition of done (quality bar E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
