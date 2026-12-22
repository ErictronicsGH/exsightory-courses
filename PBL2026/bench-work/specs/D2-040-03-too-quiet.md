# D2-040-03: What if the signal is too quiet?

```yaml
id: D2-040-03-too-quiet
card: "What if the signal is too quiet?"
module: notes/Day02/040-oversampling/en.md
bench: Coding
library: "oversample (Coding work), section quiet"
dimensions: n/a
stand_in: "the same program as text on today's Coding Bench"
optional_benches: []
real_thing: "256 readings of the course's 12-bit converter, averaged in firmware"
minutes: 2.1
card_minutes: 2.9
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F13, D1–D4); text proposals T1, T3 and T5 declined, the Flow stays as it is
learner_action: predict–observe–explain
predictions: []
seeds: []
key_variable: "the noise (σ) at the converter's input"
time_scale: "none (each run lands whole)"
steps: 6
```

The approved picture is this card's sketch on `bench-work/previews/u022-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> Oversampling only works if the noise is large enough to move the code: about half an LSB RMS or more.
> On a too-quiet signal it fails silently: the arithmetic runs, the bits do not appear.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Coding Bench — `oversample`: input 2047.9 LSB, N = 256, result (the average plus
>          half a step) printed to 1/100 LSB beside the true value and the error; a histogram of the raw
>          codes, and beside it the averaged result drawn for every input: a staircase with no noise, a
>          straight line with enough. Drive: σ = 1 LSB (2047.90 ± 0.07) → σ = 0, a perfectly quiet input
>          (every code 2047, result 2047.50, error 0.4 LSB however large N) → σ = 0.1 LSB (still about 0.24
>          LSB off) → σ = 0.5 LSB (within about 0.04 LSB).
>          Look for: the arithmetic running and the bits not appearing; the histogram's single bar; the
>          staircase.
>          Status: needs Coding Bench: `oversample`
> ASK      poe (before the statement) — "I am going to average 256 samples of this noise-free input. Do we
>          gain four bits?"
>          options: Yes, four bits | Two bits | None: every sample is the same code | It depends on N
>          answer: None: every sample is the same code
>          reveal: σ = 0, N = 256
>          explain: With no noise the converter returns 2047 every time, so the average never leaves
>          2047: where the input sits inside the step is lost on every sample, and averaging recovers only
>          what the samples carry.
>          depth: understand    practice: constructing explanations
> FAULT    Oversampling on a channel that is too quiet (a well-filtered reference, a ratiometric bridge at
>          rest): the extra digits never change; found by looking at the raw codes' histogram, one bar.

- **Insight**: averaging can only recover what the samples carry: with no noise every sample is the same code, and the average is a staircase however large N is.
- **Kind of knowledge**: *a relation between quantities* (the averaged result against the input) and *a contrast between states* (quiet, noisy); B17: histogram and staircase side by side.
- **Why this bench, and why not a still**: the staircase bending into a line as the noise grows is a change no still shows; the program proves that the arithmetic runs either way.
- **Key variable**: the noise (σ) at the converter's input.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the Flow outside the question | 1.52 | the card's 197 words ÷ 130 wpm, the question included |
| the poe: answer window and tally | 1.00 | estimate, by D2·030's figures |
| four runs, about 5 s each | 0.35 | estimate, by D2·030's figures |
| **Card total / of which on the bench** | **2.9 / 2.1** | the bench's share: from its first stop in use to the end of the speech it carries |

**Module check** (`targetMinutes: 40`): the Flow is 1,494 words, 11.5 min; the seven cards come to **20.8 min**. The brief page said about 26, because it
added bench time that these tables count under the speech. Reported, not trimmed.

## 3. The scene: what is on the bench

The converter is the course's (`course-accuracy.md` §3): 12 bits on 3.3 V, **truncating**, code = ⌊input in LSB⌋,
LSB = 805.66 µV. Noise is Gaussian, σ in LSB, added before the converter, each sample independent, seeded.

| Part (id) | What it is | Source |
|---|---|---|
| `histogram` | left: the 256 raw codes of this run, one bar per code, 2044 to 2051, its share printed above; a short mark on each at the expected share | the PLAN; the program's `codes` |
| `transfer` | right: the averaged result (+ ½) **for every input** from 2046 to 2050 LSB, the expected value, drawn as a line | owner's D2, 2026-12-22; §8 |
| `ideal` | the dashed diagonal: *a perfect converter* · *un convertisseur parfait* | — |
| `this-run` | a dot at (true input, this run's result), and a bar from it to the diagonal: the error | the program's `result` |
| `result-line` | large: *result 2047.50 · true 2047.90 · error −0.40 LSB* | the PLAN |
| `noise-now` | *noise: 0 LSB RMS* · *bruit : 0 LSB efficace* | the PLAN |
| `half-note` | *result = average + half a step: code 2047 means from 2047 up to 2048* · *résultat = moyenne + un demi-pas : le code 2047 va de 2047 à 2048* | F2 |

**Meet the parts** (s0): the state card 1 left, σ = 1 LSB, everything labelled. **Colour**: bars and the averaged line teal, solid; the expected marks amber,
short lines; the diagonal white, dashed; the dot and its error rose, a ring with a bar. **Framing**: one, *Home*.

**The program** `quiet-run` (40 lines; the first five are the firmware; card 4 uses the same cell):

```python
def one_result():
    total = 0
    for n in range(N):
        total += read_adc()
    return total / N + 0.5      # a truncated code stands for the middle of its step

# The converter, modelled: 12 bits on 3.3 V, one step (LSB) = 805.66 µV.
import math
import random

random.seed(36)   # the same noise on every run
level = 2047.9      # the steady input, in steps (LSB)
sigma = 1.0         # the input's own noise: standard deviation, in LSB
dither = "off"      # "off", "uniform" (one step wide) or "gaussian" (1 LSB RMS)
N = 256             # readings averaged in one result
codes = []

def noise():
    # one sample of Gaussian noise, standard deviation 1
    u = 1.0 - random.random()
    v = random.random()
    return math.sqrt(-2.0 * math.log(u)) * math.cos(2.0 * math.pi * v)

def added():
    if dither == "uniform":
        return random.random() - 0.5
    if dither == "gaussian":
        return noise()
    return 0.0

def read_adc():
    x = level + sigma * noise() + added()          # the input, its noise, the dither
    codes.append(max(0, min(4095, math.floor(x)))) # the converter truncates
    return codes[-1]

result = one_result()
print("result", f"{result:.2f}", " true", f"{level:.2f}", " error", f"{result - level:+.2f}", "LSB")
for code in sorted(set(codes)):
    share = 100 * codes.count(code) / N
    print(code, f"{share:5.1f} %", "#" * round(share / 2.5))
```

The states set `sigma` (and, on card 4, `dither`); nothing else changes. `transfer` is not printed by the program: the bench draws it from §8's formula.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`).

| # | Flow paragraph | What changes | Values on the stage | Presenter's control |
|---|---|---|---|---|
| s0 | before p1 (the PLAN's first drive) | With 1 LSB of noise, 256 readings find the input · Avec 1 LSB de bruit, 256 lectures retrouvent l'entrée | 2047.91, error +0.01 | Next |
| s1 | p1 `[[demo]]`, p2 `[[ask]]` | The same input with no noise at all · La même entrée, sans aucun bruit | *noise: 0*; result, bars and line hidden | Next |
| s2 | p4 `[[reveal]]` | Every reading is 2047: result 2047.50, whatever N is · Chaque lecture vaut 2047 : résultat 2047.50, quel que soit N | 2047.50, −0.40 | Next |
| s3 | p5 `[[demo]]` *"Look at the histogram…"* | One bar, and a staircase: every input inside a step gives the same average · Une seule barre, et un escalier : toute entrée dans un pas donne la même moyenne | the staircase | Next |
| s4 | p6 *"Now add a little noise…"* | A tenth of a step of noise: still a quarter of a step short · Un dixième de pas de bruit : il manque encore un quart de pas | 84.4 / 15.6 %, 2047.66, −0.24 | Next |
| s5 | p6 *"With half a step…"*, p7 | Half a step of noise: the staircase is a line, and the average lands · Un demi-pas de bruit : l'escalier devient une droite, et la moyenne tombe juste | 2047.90, error under 0.01 | Next |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the noise goes to 0; the results clear | 1 | what changed arrives at full ink; the error bar shrinks with it | hold | lands whole | s1 |
| s2 | the single bar and the result land | 1 | what changed arrives at full ink; the error bar shrinks with it | hold | lands whole | s2 |
| s3 | the staircase is drawn left to right, 1.5 s | 1 | what changed arrives at full ink; the error bar shrinks with it | hold | lands whole | s3 |
| s4 | the staircase's corners round, 0.8 s | 1 | what changed arrives at full ink; the error bar shrinks with it | hold | lands whole | s4 |
| s5 | the staircase straightens, 0.8 s; held for p7 | 1 | what changed arrives at full ink; the error bar shrinks with it | hold | lands whole | s5 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): on the wall the presenter, with Next and Back over the stops; the wall draws the stage flat, as
state, and computes nothing (the leader's device runs the program). In Study Mode and Scope the learner paces.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the card's section alone: the stage, the firmware's first lines, *back*, *play*, *next* and the step's name, **Run**, *full screen* |
| View (details) | everyone | the whole program, its text output, **Run**, *Replay*; *True input* 2046.5 to 2049.5 LSB in 0.1 (2047.9); *Noise (σ)* 0 to 1.50 LSB in 0.05 (1.00); *N* 16, 64, 256 |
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

- **7a. The PLAN's ASK**: verbatim in §1. It fires at p2 on s1, with the result, the bars and the staircase hidden (B9). s2 and s3 are the reveal.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over s3. In Study, done means the question answered and the noise moved from 0 to 0.50.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect "yes, four bits": the arithmetic does run. Ask what 256 copies of the same number can tell you. How to spot it: look at the raw codes; one bar means nothing was gained. About half an LSB RMS is enough; at 0.3 the error can still reach 0.05 of a step.*
  - FR: *Attendez-vous à « oui, quatre bits » : le calcul tourne bien. Demandez ce que 256 copies du même nombre peuvent apprendre. Pour le repérer : regardez les codes bruts ; une seule barre, rien n'est gagné. Environ un demi-LSB efficace suffit ; à 0.3, l'erreur peut encore atteindre 0.05 pas.*
- **7e. Explore** (B11; ours), after the last stop: with no noise, find the inputs where the error is zero (the middle of each step: 2046.5, 2047.5, 2048.5); then find the least noise that keeps every error under 0.05 LSB (about 0.31).

## 8. Faithfulness (the quality bar)

Share of code c for input x: Φ((c + 1 − x)/σ) − Φ((c − x)/σ). Expected result: Σ c·share + ½. Input 2047.9 LSB, N = 256.

| σ (LSB) | Expected result | Expected error | Spread of a result | The seeded run (seed 36) |
|---|---|---|---|---|
| 1 | 2047.900 | 0.000 | 0.065 | 2047.91, +0.01; six codes, 34.8 % and 30.9 % on 2047 and 2048 |
| 0 | 2047.500 | **−0.400** | 0 | **2047.50, −0.40**; 100 % on 2047 |
| 0.1 | 2047.659 | **−0.241** | 0.023 | **2047.66, −0.24**; 84.4 / 15.6 % |
| 0.5 | 2047.899 | **−0.001** | 0.036 | **2047.90**, under 0.01; 2.7 / 56.6 / 38.7 / 2.0 % |

The PLAN's *"± 0.07"*, *"0.4"*, *"about 0.24"*, *"within about 0.04"* ✓. The largest error over all inputs is close to e^(−2π²σ²)/π for σ ≥ 0.3: 0.054 LSB at 0.3,
0.0023 at 0.5, which is why the statement says *about half an LSB RMS or more* ✓. Without the half step every result would read half an LSB low.
*"A six-hundredth of a step"* for 10 kΩ: 1.287 µV over 10 kHz ÷ 805.66 µV = 1/626 ✓ (D2·030). Steps: 22,953 to 23,189.

- [x] The numbers on the stage are the numbers the program prints; the stage adds none of its own.
- [x] **Run on the bench's own machine** (`@exsight/tools` 0.103.1, profile `python-p3@1`) and on **CPython**: same output, byte
  for byte, in every state (2026-12-22).
- [n/a] *Compiles for the named MCU*: the program models the converter and runs in Python; the stage says *modelled*.

**A1–A8**: A1 ✓ (Node and the program, above); A2 ✓ (truncating throughout; the real effect beside the ideal); A3 ✓ (edge cases above); A4 ✓ (cross-references checked, U022); A5 ✓ (the time scale is
the yaml's); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

**FAULT** as in the PLAN (§1): the quiet channel; its look on the bench is s3, one bar and a printed result that never changes. The model has equal steps; a real converter's steps are uneven, so its staircase is too.

## 10. Accessibility, legibility and print

- **Wall** (C2): everything the room reads at 32 pt and 7:1; checked at 1920 × 1080 and 1024 × 768, EN and FR.
- **Reduced motion** (C3): every stop lands whole; the still and its title carry it.
- **Colour** (C4): bars solid, expected marks short lines, the ideal dashed, the run a ring. Checked under protanopia, deuteranopia and tritanopia.
- **Keyboard** (C5): Next and Back; with a control in focus the arrow keys move it one step.
- **Print** (C8): the six stills with the table of §8.
- **Languages**: titles, labels and notes in `en` and `fr` (the French is our draft). Numbers, units and program text are not
  translated (as D2-030-01, F-c1-6).

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The work `oversample` (Coding work), section `quiet`: this card's part, its stops and notes in EN and FR | `.codebook` format 1 | the Benches lane, from this spec | asked by crossing |
| Stills of every stop, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists** (D2-030-01 §12, read in source 2026-12-22): the work format, sections, code cells with `label`, `reveal`,
`editable` and `presenter`; the Python machine, on which this program runs unchanged; text output; the story's stops; four views.

**Asked already** (crossing 2788, D2-030-01 §12 (a) to (h)), and used again here: a picture on the stage drawn from the
program's data; a paced play; stops that set the controls; layers and locks by stop; running at a reveal stage; one work
serving several cards; a control's value as its decimal; a program's words in two languages.

**Missing, new here**: (o) a second panel beside the histogram: a computed curve (the expected average against the input) that redraws when σ, the dither or N changes, with a dashed diagonal, one point and its error bar. The leader computes it; the wall draws it.

**Benches' answer (crossing 2793, 2026-12-22; nothing built, the stand-in stays)**: (o) the curve is a `line` mark on two of the program's lists: COD14d, and the card Benches takes first there. The wall is sent at most a few hundred points a line, extremes kept: **enough here**, the curve covers only 2046 to 2050 LSB, four steps. The bench adds nothing to the program's figures: the half step is the program's.

## 13. Stand-in for the lecture

The program as recorded text cells, one per σ, printing the result, its error and text bars; beside it a still of the staircase from the brief page (`draw3`). It loses the melting.

## 14. Findings for the owner

**Text proposal T2 (not accuracy).** The PLAN's Drive opens at σ = 1 LSB; the Flow opens on the quiet input. s0 carries the first state silently, so nothing need change.

## 15. Acceptance: how we know it is built right

- s1 shows no result, bar or staircase before the poe is answered.
- The results print 2047.91, 2047.50, 2047.66 and 2047.90.
- The run matches §4 on the wall, the presenter's window and Study Mode, stop for stop, with §8's numbers.
- B1, B5, B6, B9, B12, B13, B16 and C1–C8 checked on the built bench; no more than two movers (B7); nothing flashes (B8).
- ExSight's definition of done (quality bar E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
