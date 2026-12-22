# D2-040-01: Measure many times and average

```yaml
id: D2-040-01-average-many-readings
card: "Measure many times and average"
module: notes/Day02/040-oversampling/en.md
bench: Coding
library: "oversample (Coding work), section average"
dimensions: n/a
stand_in: "the same program as text on today's Coding Bench"
optional_benches: []
real_thing: "a firmware loop averaging N readings of the course's 12-bit converter"
minutes: 1
card_minutes: 2.2
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F13, D1–D4); text proposals T1, T3 and T5 declined, the Flow stays as it is
learner_action: flash quiz
predictions: []
seeds: [S58]
key_variable: "N, the readings averaged in each result"
time_scale: "none (each run lands whole; the clouds arrive one after another)"
steps: 5
```

The approved picture is this card's sketch on `bench-work/previews/u022-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> One way to reduce the effect of random error on a practical measurement is to make the measurement a
> large number of times and average the results.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — `oversample`, first pass: the `bobble` converter (truncating) at 2047.9 LSB with
>          σ = 1 LSB; each result is the mean of N readings plus half a step (a truncated code stands for the
>          middle of its step); fifty results drawn as dots with their spread printed, the four runs side by
>          side on one scale. Drive: N = 1 → 4 → 16 → 64 (spread about 1, 0.5, 0.25, 0.125 LSB). Look for:
>          the cloud tightening round the same centre.
>          Status: needs Coding Bench: `oversample` (ADC model with σ and dither controls, N, result against
>                  truth, spread over 50 runs)
> ASK      flash (after the demo) — "What did averaging change: the value, or the spread?"
>          options: The value | The spread | Both | Neither
>          answer: The spread
>          explain: The centre stays at 2047.9 while the spread falls as 1/√N, halving with every fourfold
>          increase in N.
>          depth: understand    practice: analysing data
> HARVEST  S58 — "The INA226 had an averaging register, from 1 to 1024. This is what it does."

- **Insight**: averaging does not move the centre; it narrows the spread, by half for every fourfold in N.
- **Kind of knowledge**: *a contrast between states* (the same input at four values of N); B17: all four clouds on one scale.
- **Why this bench, and why not a still**: the four clouds must be seen growing one beside another on one axis; the program shows that the average is three lines of firmware.
- **Key variable**: N, the readings averaged in each result.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| p1–p5, spoken before the bench (*"We left the last module…"* to *"…then average the results"*) | 1.25 | the card's 163 words ÷ 130 wpm, the question included |
| p6 `[[demo]]` and the four runs, about 4 s each | 0.40 | estimate, by D2·030's figures |
| the flash question and its tally | 0.50 | estimate, by D2·030's figures |
| **Card total / of which on the bench** | **2.2 / 1** | the bench's share: from its first stop in use to the end of the speech it carries |

**Module check** (`targetMinutes: 40`): the Flow is 1,494 words, 11.5 min; the seven cards come to **20.8 min**. The brief page said about 26, because it
added bench time that these tables count under the speech. Reported, not trimmed.

## 3. The scene: what is on the bench

The converter is the course's (`course-accuracy.md` §3): 12 bits on 3.3 V, **truncating**, code = ⌊input in LSB⌋,
LSB = 805.66 µV. Noise is Gaussian, σ in LSB, added before the converter, each sample independent, seeded.

| Part (id) | What it is | Source |
|---|---|---|
| `axis` | one vertical axis in LSB, 2044.5 to 2051.3, shared by the four clouds | holds every result at N = 1 |
| `truth` | the true input, 2047.9 LSB, a dashed level across all four | the PLAN |
| `cloud-1`, `-4`, `-16`, `-64` | fifty dots each, one per result, scattered sideways only so that they can be counted | the program's `results` |
| `spread` | under each cloud: N, and the standard deviation of its fifty results | the program's `spread` |
| `half-note` | *each result = the average + half a step (this converter truncates)* · *chaque résultat = la moyenne + un demi-pas (ce convertisseur tronque)* | F2, owner 2026-12-22 |
| `model-note` | *modelled: 1 LSB of Gaussian noise, fifty seeded results each* · *modélisé : 1 LSB de bruit gaussien, cinquante résultats à graine fixe* | A6 |

**Meet the parts** (s0): the axis, the dashed level labelled *the true input: 2047.9 LSB, steady* · *l'entrée vraie : 2047.9 LSB, stable*,
and four empty places labelled N = 1, 4, 16, 64. **Colour**: dots teal, filled; the truth white and dashed. **Framing**: one, *Home*.

**The program** `average-run` (30 lines; the first five are the firmware and are what the wall shows):

```python
def one_result():
    total = 0
    for n in range(N):
        total += read_adc()
    return total / N + 0.5      # a truncated code stands for the middle of its step

# The converter, modelled: 12 bits on 3.3 V, one step (LSB) = 805.66 µV.
import math
import random

level = 2047.9      # the steady input, in steps (LSB)
sigma = 1.0         # the noise: standard deviation, in LSB
N = 64              # readings averaged in each result
RESULTS = 50
random.seed(46 + N)

def noise():
    # one sample of Gaussian noise, standard deviation 1
    u = 1.0 - random.random()
    v = random.random()
    return math.sqrt(-2.0 * math.log(u)) * math.cos(2.0 * math.pi * v)

def read_adc():
    x = level + sigma * noise()               # the input with its noise
    return max(0, min(4095, math.floor(x)))   # the converter truncates

results = [one_result() for i in range(RESULTS)]
centre = sum(results) / RESULTS
spread = math.sqrt(sum((r - centre) ** 2 for r in results) / (RESULTS - 1))
print("N =", N, " centre", f"{centre:.2f}", " spread", f"{spread:.2f}", "LSB")
```

The four runs set `N` to 1, 4, 16 and 64; nothing else changes.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`).

| # | Flow paragraph | What changes | Values on the stage | Presenter's control |
|---|---|---|---|---|
| s0 | p1–p5 | Meet the parts: a steady input and four empty places · Les éléments : une entrée stable, quatre places vides | 2047.9 | Next |
| s1 | p6 *"average 1,…"* | One reading each: the results scatter over several codes · Une lecture chacun : les résultats s'étalent sur plusieurs codes | N = 1, spread 1.08 | Next |
| s2 | p6 | Four readings each: half the spread · Quatre lectures : la moitié de l'étalement | N = 4, 0.52 | Next |
| s3 | p6 | Sixteen readings each: half again · Seize lectures : encore la moitié | N = 16, 0.26 | Next |
| s4 | p6, then p7 `[[ask]]` | Sixty-four readings each: half again, and the centre has not moved · Soixante-quatre lectures : encore la moitié, et le centre n'a pas bougé | N = 64, 0.13 | Next |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | 50 dots land in 2 s | 1 | the arriving cloud at full ink, the earlier ones a tone back; its N and spread appear with it | hold | lands whole | s1 |
| s2 | as s1 | 1 | the arriving cloud at full ink, the earlier ones a tone back; its N and spread appear with it | hold | lands whole | s2 |
| s3 | as s1 | 1 | the arriving cloud at full ink, the earlier ones a tone back; its N and spread appear with it | hold | lands whole | s3 |
| s4 | as s1; held for the question | 1 | the arriving cloud at full ink, the earlier ones a tone back; its N and spread appear with it | hold | lands whole | s4 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): on the wall the presenter, with Next and Back over the stops; the wall draws the stage flat, as
state, and computes nothing (the leader's device runs the program). In Study Mode and Scope the learner paces.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the card's section alone: the stage, the firmware's first lines, *back*, *play*, *next* and the step's name, **Run**, *full screen* |
| View (details) | everyone | the whole program, its text output, **Run**, *Replay*; *N* as a choice (1, 4, 16, 64, 256; default 64) |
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
| The stage | yes | the current cloud's spread | the four clouds |
| The controls' row | in View and Study | each control's value | §5 |
| The outline (View) | yes | — | the work's sections |
| Edit's tools | in Edit | — | run, reset, compare |
| The trace | no | — | the runs pass the trace's 10,000 steps |

Run states: *recorded*, *running*, *done*. Nothing sits over the stage.

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires after s4, on the held stage: the four clouds are the evidence, and the question asks the room to read them.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held stage. In Study, done means the question answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect "both". Ask where the middle of each cloud is. Averaging cuts random error only: a ruler that reads short still reads short after a thousand readings. The half step is there because this converter truncates; the next cards say why.*
  - FR: *Attendez-vous à « les deux ». Demandez où est le milieu de chaque nuage. La moyenne ne réduit que l'erreur aléatoire : une règle trop courte reste trop courte après mille lectures. Le demi-pas est là parce que ce convertisseur tronque ; les cartes suivantes disent pourquoi.*
- **7e. Explore** (B11; ours), after the last stop: N = 256 (expected 0.065 LSB): what would N = 1,024 give? (0.033).

## 8. Faithfulness (the quality bar)

| N | Expected spread, σ_code ÷ √N (σ_code = 1.0408) | The seeded run (seeds 47, 50, 62, 110) |
|---|---|---|
| 1 | 1.041 | centre 2047.86, spread **1.08** |
| 4 | 0.520 | 2047.93, **0.52** |
| 16 | 0.260 | 2047.92, **0.26** |
| 64 | 0.130 | 2047.89, **0.13** |

σ_code is the standard deviation of the codes at 2047.9 LSB with σ = 1 LSB, summed over the exact share of every code; it is
close to √(1² + 1/12) = 1.041, the noise and the converter's own step combined. The PLAN's *"about 1, 0.5, 0.25, 0.125"* ✓. Mean of the codes:
2047.400; plus ½: **2047.900** ✓. A spread estimated from fifty results scatters by about 10 %, so 1.08 is an ordinary draw.
The largest run (N = 64) takes 203,367 of the machine's million steps.

- [x] The numbers on the stage are the numbers the program prints; the stage adds none of its own.
- [x] **Run on the bench's own machine** (`@exsight/tools` 0.103.1, profile `python-p3@1`) and on **CPython**: same output, byte
  for byte, in every state (2026-12-22).
- [n/a] *Compiles for the named MCU*: the program models the converter and runs in Python; the stage says *modelled*.

**A1–A8**: A1 ✓ (Node and the program, above); A2 ✓ (truncating throughout; the real effect beside the ideal); A3 ✓ (edge cases above); A4 ✓ (cross-references checked, U022); A5 ✓ (the time scale is
the yaml's); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None in the PLAN. The non-ideal effect is the converter's own step, visible as the 0.04 LSB in 1.04. Not modelled: noise correlated from sample to sample (mains hum), which averaging reduces by less than √N; the tip on card 2 says so.

## 10. Accessibility, legibility and print

- **Wall** (C2): everything the room reads at 32 pt and 7:1; checked at 1920 × 1080 and 1024 × 768, EN and FR.
- **Reduced motion** (C3): every stop lands whole; the still and its title carry it.
- **Colour** (C4): one colour of dot; the clouds are told apart by place and by their printed N. Checked under protanopia, deuteranopia and tritanopia.
- **Keyboard** (C5): Next and Back; with a control in focus the arrow keys move it one step.
- **Print** (C8): the still of s4 with the table of §8.
- **Languages**: titles, labels and notes in `en` and `fr` (the French is our draft). Numbers, units and program text are not
  translated (as D2-030-01, F-c1-6).

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The work `oversample` (Coding work), section `average`: this card's part, its stops and notes in EN and FR | `.codebook` format 1 | the Benches lane, from this spec | asked by crossing |
| Stills of every stop, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists** (D2-030-01 §12, read in source 2026-12-22): the work format, sections, code cells with `label`, `reveal`,
`editable` and `presenter`; the Python machine, on which this program runs unchanged; text output; the story's stops; four views.

**Asked already** (crossing 2788, D2-030-01 §12 (a) to (h)), and used again here: a picture on the stage drawn from the
program's data; a paced play; stops that set the controls; layers and locks by stop; running at a reveal stage; one work
serving several cards; a control's value as its decimal; a program's words in two languages.

**Missing, new here**: (n) several runs of one program kept side by side on the stage, each with its own setting and its own printed figures.

**Benches' answer (crossing 2793, 2026-12-22; nothing built, the stand-in stays)**: (n) one picture repeated over a control's values, on one scale, each run with its tiles: COD14d. The rest as D2-030-01 §12.

## 13. Stand-in for the lecture

The program as four recorded text cells, one per N, on the released bench; or the still of s4 from the brief page (`draw1`). It loses the arrival of the dots.

## 14. Findings for the owner

**Text proposal T1 (not accuracy): declined** (owner, 2026-12-22: *"Leave them out"*); the presenter speaks these moments unscripted. The record: The Flow ends on the question; nothing is scripted for the answer or for S58's harvest. A draft for the owner: *"[[reveal]] The spread. The centre never moved. Four times the readings, half the spread, every time. The INA226 had an averaging register, from 1 to 1024. This is what it does."* (30 words.)

## 15. Acceptance: how we know it is built right

- The four clouds share one axis, and the spreads print 1.08, 0.52, 0.26 and 0.13.
- The run matches §4 on the wall, the presenter's window and Study Mode, stop for stop, with §8's numbers.
- B1, B5, B6, B9, B12, B13, B16 and C1–C8 checked on the built bench; no more than two movers (B7); nothing flashes (B8).
- ExSight's definition of done (quality bar E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
