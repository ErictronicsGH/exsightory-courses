# D2-040-07: What each filter costs in latency

```yaml
id: D2-040-07-filter-latency
card: "What each filter costs in latency"
module: notes/Day02/040-oversampling/en.md
bench: Coding
library: "filters (Coding work), sections step, steady, relay"
dimensions: n/a
stand_in: "the same three programs as text on today's Coding Bench"
optional_benches: []
real_thing: "three firmware filters on one stream, and D2·030's relay line fed by each"
minutes: 2.3
card_minutes: 3.2
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F13, D1–D4); text proposals T1, T3 and T5 declined, the Flow stays as it is
learner_action: predict–observe–explain
predictions: []
seeds: [S53]
key_variable: "the filter"
time_scale: "step and noise: none, drawn against the sample number; relay: the first 0.2 s of one second, drawn whole"
steps: 5
```

The approved picture is this card's sketch on `bench-work/previews/u022-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> Moving average, IIR and median filters are compared for what each costs in latency. A filter that
> steadies the number also delays it.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — `filters`: a clean step of 100 counts through a moving average of 8, an IIR with
>          α = 1/8 and a median of 5, drawn together, each with a marker where it first reaches 90 % of the
>          step; then the same three on a steady input with σ = 1 LSB noise, with the spread of each printed.
>          Then D2·030's relay: its stream (2047.9 LSB, σ = 0.3 LSB, 1,000 samples a second) through each
>          filter into `if (filtered >= 2048)`, with the switchings commanded in one second. Drive: step only
>          → noise only → the relay. Look for: the median there by sample 3, the moving average by sample 8,
>          the IIR only at sample 18; on noise the order reversed: IIR steadiest (0.27 LSB, from 1.04 raw),
>          moving average next (0.37), median least (0.61); and the relay: 466 switchings a second
>          unfiltered, about 150 with the median, almost none with the other two.
>          Status: needs Coding Bench: `filters`
> ASK      poe (before the step) — "The input makes a genuine step. Which follows it fastest: moving average,
>          IIR or median?"
>          options: Moving average of 8 | IIR, α = 1/8 | Median of 5 | All the same
>          answer: Median of 5
>          reveal: the three traces with their 90 % markers
>          explain: The median switches once three of its five values are new, the moving average needs all
>          eight, and the IIR closes in by an eighth of the gap per sample, (7/8)ⁿ falls below 0.1 at n = 18,
>          which is also why it steadies noise the most.
>          depth: understand    practice: analysing data
> HARVEST  S53 — "The relay that chattered in 030: put the moving average or the IIR in front of it and it
>          calms down. The median only thins the chatter out, to about a third. And now it switches late. The
>          steadiness and the delay are the same thing."

- **Insight**: the filter that steadies the number most is the one that follows a real change last.
- **Kind of knowledge**: *a contrast between states*: three filters, one input, one axis (B17).
- **Why this bench, and why not a still**: the same three colours finish in one order on the step and in the reverse order on the noise; the relay shows what that is worth.
- **Key variable**: the filter.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the Flow outside the question | 1.83 | the card's 238 words ÷ 130 wpm, the question included |
| the poe: answer window and tally | 1.00 | estimate, by D2·030's figures |
| three runs, about 8 s each | 0.40 | estimate, by D2·030's figures |
| **Card total / of which on the bench** | **3.2 / 2.3** | the bench's share: from its first stop in use to the end of the speech it carries |

**Module check** (`targetMinutes: 40`): the Flow is 1,494 words, 11.5 min; the seven cards come to **20.8 min**. The brief page said about 26, because it
added bench time that these tables count under the speech. Reported, not trimmed.

## 3. The scene: what is on the bench

The converter is the course's (`course-accuracy.md` §3): 12 bits on 3.3 V, **truncating**, code = ⌊input in LSB⌋,
LSB = 805.66 µV. Noise is Gaussian, σ in LSB, added before the converter, each sample independent, seeded.

| Part (id) | What it is | Source |
|---|---|---|
| `step-view` | a step of 100 counts at sample 0, and the three outputs over 30 samples; a dashed level at 90 %; a ring on each output's first sample at or above it, with its number | the PLAN; `step-run` |
| `steady-view` | four rows on one vertical scale: the raw codes, median, moving average, IIR, 120 samples each; beside each its spread, as a number and a bar on one scale | the PLAN; `steady-run` |
| `relay-view` | four rows, ON/OFF, the first 200 samples of D2·030's stream through `if (filtered >= 2048) relay = ON; else relay = OFF;`; beside each, *switchings commanded in one second* · *commutations commandées en une seconde* | owner's D4, 2026-12-22; `relay-run` |

**Meet the parts** (s0): the step alone, and three names in their colours. **Colour**: as D2-040-06 §3. **Framing**: one per view.

**The programs.** `step-run` (28 lines):

```python
def moving_average(last8):
    return sum(last8) / 8

def median(last5):
    return sorted(last5)[2]

def iir(y, x):
    return y + (x - y) / 8

def run(codes, start):
    # each filter starts settled on the value before the first reading
    window = [start] * 8
    y = start
    out = []
    for x in codes:
        window = window[1:] + [x]
        y = iir(y, x)
        out.append((moving_average(window), median(window[3:]), y))
    return out

out = run([100] * 30, 0)    # a clean step of 100 counts

names = ["moving average of 8", "median of 5", "IIR, 1/8"]
for k in [1, 0, 2]:
    n = 0
    while out[n][k] < 90:
        n += 1
    print(names[k], "reaches 90 % on sample", n + 1, "at", f"{out[n][k]:.1f}")
```

`steady-run` (46 lines):

```python
def moving_average(last8):
    return sum(last8) / 8

def median(last5):
    return sorted(last5)[2]

def iir(y, x):
    return y + (x - y) / 8

def run(codes, start):
    # each filter starts settled on the value before the first reading
    window = [start] * 8
    y = start
    out = []
    for x in codes:
        window = window[1:] + [x]
        y = iir(y, x)
        out.append((moving_average(window), median(window[3:]), y))
    return out

import math
import random

def noise():
    # one sample of Gaussian noise, standard deviation 1
    u = 1.0 - random.random()
    v = random.random()
    return math.sqrt(-2.0 * math.log(u)) * math.cos(2.0 * math.pi * v)

def read_adc():
    return max(0, min(4095, math.floor(level + sigma * noise())))   # the converter truncates

random.seed(156)
level = 2047.9      # a steady input, in steps (LSB)
sigma = 1.0         # its noise, in LSB
codes = [read_adc() for n in range(1000)]
out = run(codes, 2047)[50:]     # the first 50 readings let the filters settle

def spread(values):
    m = sum(values) / len(values)
    return math.sqrt(sum((v - m) ** 2 for v in values) / len(values))

print("raw codes          ", f"{spread(codes[50:]):.2f}", "LSB")
print("median of 5        ", f"{spread([o[1] for o in out]):.2f}", "LSB")
print("moving average of 8", f"{spread([o[0] for o in out]):.2f}", "LSB")
print("IIR, 1/8           ", f"{spread([o[2] for o in out]):.2f}", "LSB")
```

`relay-run` (47 lines). Its stream is `noise-bobble`'s, sample for sample (seed 673):

```python
def moving_average(last8):
    return sum(last8) / 8

def median(last5):
    return sorted(last5)[2]

def iir(y, x):
    return y + (x - y) / 8

def run(codes, start):
    # each filter starts settled on the value before the first reading
    window = [start] * 8
    y = start
    out = []
    for x in codes:
        window = window[1:] + [x]
        y = iir(y, x)
        out.append((moving_average(window), median(window[3:]), y))
    return out

import math
import random

def noise():
    # one sample of Gaussian noise, standard deviation 1
    u = 1.0 - random.random()
    v = random.random()
    return math.sqrt(-2.0 * math.log(u)) * math.cos(2.0 * math.pi * v)

def read_adc():
    return max(0, min(4095, math.floor(level + sigma * noise())))   # the converter truncates

random.seed(673)    # the stream of the noise module, sample for sample
level = 2047.9
sigma = 0.3
codes = [read_adc() for n in range(1000)]   # one second at 1,000 samples a second
out = run(codes, 2047)

def switchings(values):
    # if (value >= 2048) relay = ON; else relay = OFF;
    relay = [v >= 2048 for v in values]
    return sum(1 for a, b in zip(relay, relay[1:]) if a != b)

print("no filter          ", switchings(codes))
print("median of 5        ", switchings([o[1] for o in out]))
print("moving average of 8", switchings([o[0] for o in out]))
print("IIR, 1/8           ", switchings([o[2] for o in out]))
```

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`).

| # | Flow paragraph | What changes | Values on the stage | Presenter's control |
|---|---|---|---|---|
| s0 | p1 `[[ask]]` | The input makes a genuine step of 100 counts · L'entrée fait un vrai saut de 100 points | the step, the three names | Next |
| s1 | p3 `[[demo]]`, p4 `[[reveal]]` | 90 % of the way: median at sample 3, moving average at 8, IIR at 18 · 90 % du chemin : médiane à 3, moyenne glissante à 8, IIR à 18 | 3 · 8 · 18 | Next, after the poe |
| s2 | p5 `[[demo]]`, p6 *"That is the trade…"* | On noise the order turns round: IIR steadiest, median least · Sur le bruit, l'ordre s'inverse : l'IIR est le plus calme, la médiane le moins | 1.04 → 0.61 · 0.37 · 0.27 LSB | Next |
| s3 | p7 *"Remember the relay…"* | The relay: 466 switchings a second; 148 behind the median; none behind the other two · Le relais : 466 commutations par seconde ; 148 après la médiane ; aucune après les deux autres | 466 · 148 · 0 · 0 | Next |
| s4 | p7 *"And now it switches late…"*, p8 `[[transition]]` | And it switches late: a real change waits for the filter · Et il commute en retard : un vrai changement attend le filtre | median 3, moving average 6, IIR 9 | Next |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the three outputs advance together, 30 samples in 6 s; each ring lands as its output passes 90 % | 3, linked by one sample clock | the three filters keep their colours through all the views; the fastest or the steadiest is lit as it is named | hold | lands whole | s1 |
| s2 | the rows land one after another, 1 s apart | 1 | the three filters keep their colours through all the views; the fastest or the steadiest is lit as it is named | hold | lands whole | s2 |
| s3 | as s2 | 1 | the three filters keep their colours through all the views; the fastest or the steadiest is lit as it is named | hold | lands whole | s3 |
| s4 | the input jumps from 2044.9 to 2050.9 with no noise; each row turns ON at its own sample | 1 | the three filters keep their colours through all the views; the fastest or the steadiest is lit as it is named | hold | lands whole | s4 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): on the wall the presenter, with Next and Back over the stops; the wall draws the stage flat, as
state, and computes nothing (the leader's device runs the program). In Study Mode and Scope the learner paces.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the card's section alone: the stage, the firmware's first lines, *back*, *play*, *next* and the step's name, **Run**, *full screen* |
| View (details) | everyone | the whole program, its text output, **Run**, *Replay*; *window of the moving average* 2 to 32 (8); *IIR, α* 1/2, 1/4, 1/8, 1/16 (1/8) |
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
| The stage | yes | the current view's three figures | the three views of §3 |
| The controls' row | in View and Study | each control's value | §5 |
| The outline (View) | yes | — | the work's sections |
| Edit's tools | in Edit | — | run, reset, compare |
| The trace | no | — | the runs pass the trace's 10,000 steps |

Run states: *recorded*, *running*, *done*. Nothing sits over the stage.

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at p1 on s0, before any output is drawn (B9). s1 is the reveal.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over s1. In Study, done means the question answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect "the moving average". The median waits for a majority, not for all. The median only thins the relay's chatter because its output is still a whole code, 2047 or 2048. If the filtered value itself sits on the set point, any filter still chatters: the cure is hysteresis, two set points instead of one.*
  - FR: *Attendez-vous à « la moyenne glissante ». La médiane attend une majorité, pas la totalité. Elle ne fait qu'éclaircir le claquement du relais, car sa sortie reste un code entier, 2047 ou 2048. Si la valeur filtrée est elle-même sur le seuil, tout filtre claque encore : le remède est l'hystérésis, deux seuils au lieu d'un.*
- **7e. Explore** (B11; ours), after the last stop: set α to 1/16: how many samples to 90 % now? (36), and how steady? (0.18 of the input's spread).

## 8. Faithfulness (the quality bar)

**The step.** Median of 5: three new values of five, sample **3** ✓. Moving average of 8: 7/8 = 87.5 % on sample 7, 100 % on **8** ✓. IIR: 1 − (7/8)ⁿ = 89.7 % at 17,
**91.0 %** at **18** ✓. For α = 1/16: (15/16)ⁿ < 0.1 first at n = 36 (35.7) ✓.

**The noise** (2047.9 LSB, σ = 1 LSB, on the codes):

| | Rule for smooth noise | Long run on codes (400,000 samples) | The seeded run (seed 156, 950 samples) |
|---|---|---|---|
| raw codes | 1 | 1.041 LSB | **1.04** |
| median of 5 | 0.536 | 0.613 | **0.61** |
| moving average of 8 | 1/√8 = 0.354 | 0.369 | **0.37** |
| IIR, α = 1/8 | √(α/(2 − α)) = 0.258 | 0.269 | **0.27** |

For α = 1/16 the rule gives √(0.0625/1.9375) = 0.180 ✓.

**The relay** (2047.9 LSB, σ = 0.3 LSB, 1,000 a second, `>= 2048`): the seeded second gives **466, 148, 0, 0**; the long run (a million samples) 466, 151, 0.5, 0. The
median analytically: a sample is ON with p = 0.369, and the median changes when the four shared samples hold exactly two ONs and the leaving and arriving ones differ:
2 × 6p²(1 − p)² × p(1 − p) × 1,000 = **152 a second** ✓. *"About a third"*: 148 ÷ 466 = 0.32 ✓. On the stage the second's own counts are shown, so the other two read 0.

**Late**: codes 2044 → 2050 with no noise: median ON at sample 3; moving average 2044 + 6n/8 ≥ 2048 at **6**; IIR 2050 − 6 × (7/8)ⁿ ≥ 2048 at **9** (2048.20) ✓; unfiltered at 1.

Steps: 2,369, 180,670 and 218,636. The counter counts the firmware's commands; a mechanical relay could not follow 466 of them (D2-030-02).

- [x] The numbers on the stage are the numbers the program prints; the stage adds none of its own.
- [x] **Run on the bench's own machine** (`@exsight/tools` 0.103.1, profile `python-p3@1`) and on **CPython**: same output, byte
  for byte, in every state (2026-12-22).
- [n/a] *Compiles for the named MCU*: the program models the converter and runs in Python; the stage says *modelled*.

**A1–A8**: A1 ✓ (Node and the program, above); A2 ✓ (truncating throughout; the real effect beside the ideal); A3 ✓ (edge cases above); A4 ✓ (cross-references checked, U022); A5 ✓ (the time scale is
the yaml's); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None in the PLAN. The harvest's fault is D2·030's chatter. Non-ideal effects shown: the converter's step in the 0.61, and the median's failure to calm the relay.

## 10. Accessibility, legibility and print

- **Wall** (C2): everything the room reads at 32 pt and 7:1; checked at 1920 × 1080 and 1024 × 768, EN and FR.
- **Reduced motion** (C3): every stop lands whole; the still and its title carry it.
- **Colour** (C4): each output carries its name; the rings carry their sample numbers. Checked under protanopia, deuteranopia and tritanopia.
- **Keyboard** (C5): Next and Back; with a control in focus the arrow keys move it one step.
- **Print** (C8): the five stills with §8's two tables.
- **Languages**: titles, labels and notes in `en` and `fr` (the French is our draft). Numbers, units and program text are not
  translated (as D2-030-01, F-c1-6).

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The work `filters` (Coding work), sections `step`, `steady`, `relay`: this card's part, its stops and notes in EN and FR | `.codebook` format 1 | the Benches lane, from this spec | asked by crossing |
| Stills of every stop, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists** (D2-030-01 §12, read in source 2026-12-22): the work format, sections, code cells with `label`, `reveal`,
`editable` and `presenter`; the Python machine, on which this program runs unchanged; text output; the story's stops; four views.

**Asked already** (crossing 2788, D2-030-01 §12 (a) to (h)), and used again here: a picture on the stage drawn from the
program's data; a paced play; stops that set the controls; layers and locks by stop; running at a reveal stage; one work
serving several cards; a control's value as its decimal; a program's words in two languages.

**Missing, new here**: (t) several outputs advancing together against the sample number, with a ring and a number at a crossing; (u) a two-valued row per filter with its count (2788's (i), four rows here); (v) a section that reads another work's seeded stream (`noise-bobble`), or the same seed, as `relay-run` does today.

**Benches' answer (crossing 2793, 2026-12-22; nothing built, the stand-in stays)**: (t) several lines in one paced play, each crossing found by the bench from the data, and (u) four step rows with four tiles: COD14d. (v) **the same program text with seed 673**: no work reads another's data.

## 13. Stand-in for the lecture

The three programs' text output carries every figure; or the three stills from the brief page (`draw7`).

## 14. Findings for the owner

**Text proposal T5 (not accuracy): declined** (owner, 2026-12-22: *"Leave them out"*); the presenter speaks these moments unscripted. The record: The relay's run (D4) has no cue in the Flow. Proposed: a bare `[[demo]]` before *"Remember the relay chattering…"*; no word changes.

## 15. Acceptance: how we know it is built right

- The rings land on 3, 8 and 18; the spreads print 0.61, 0.37 and 0.27; the relay counts print 466, 148, 0 and 0.
- `relay-run`'s stream equals `noise-bobble`'s, sample for sample.
- The run matches §4 on the wall, the presenter's window and Study Mode, stop for stop, with §8's numbers.
- B1, B5, B6, B9, B12, B13, B16 and C1–C8 checked on the built bench; no more than two movers (B7); nothing flashes (B8).
- ExSight's definition of done (quality bar E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
