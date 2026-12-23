# D3-040-01: Accumulate squares, divide, root

```yaml
id: D3-040-01-true-rms-run
card: "Accumulate squares, divide, root"
module: notes/Day03/040-true-rms/en.md
bench: Coding
library: "true-rms (a Coding Bench work, new: one program, `true-rms-run`, Python, profile P3; serves cards 1, 2 and 6)"
dimensions: 2D
stand_in: "the brief page's panel (`c1`), live there"
optional_benches: []
real_thing: "a firmware routine computing the RMS of 20 codes from the capstone's voltage path: 50 Hz, 1.0 V peak on 1.65 V, 12 bits on 3.3 V, truncating"
minutes: 7.0
card_minutes: 7.0
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D5)
learner_action: numeric
predictions: [s4]
seeds: [S26 (harvest)]
key_variable: "the running total of the squares"
time_scale: "none (a row per sample, at the presenter’s pace)"
steps: 8
```

The approved picture is this card's sketch on `bench-work/previews/u031-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The firmware converts each code to volts, squares every sample, averages the squares and takes the
> square root. The result is the RMS voltage, in volts; the same steps on the current samples give the
> RMS current, in amperes.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — the true-RMS routine on a buffer of 12-bit codes from the capstone's voltage path (3.3 V
>          reference, bias at code 2048, 20 samples per 50 Hz cycle): code → volts → subtract the bias → square →
>          accumulate → divide by N → square root, every intermediate value printed in its own column, to three
>          decimals (a Python program; the samples and the accumulator are drawn beside the printout). Then the same
>          routine on the current buffer. Drive: step the first three samples one line at a time (after the room's
>          numeric), then run to the end of the window.
>          Look for: the accumulator grows in steps the size of the signal's square; the result is 0.707 V at the
>          pin, which the path's scale (325.3 V per volt) turns back into 230 V.
>          Status: needs Coding Bench: true-rms (code buffer, bias removal, per-step columns, window length)
> ASK      numeric (after the statement) — "The buffer starts 2048, 2431, 2777. Each sample in volts is
>          (code − 2048) × 3.3/4096. Square each one. What is the running sum after three samples?"
>          answer: 0.440 V² ± 0.005 V²
>          reveal: step the Coding Bench run through the first three samples; the accumulator column shows it
>          explain: the samples are 0, 0.309 and 0.587 V, whose squares, 0, 0.095 and 0.345 V², add to 0.440 V² —
>                   the accumulator only ever adds squares.
>          depth: use    practice: computational thinking
> HARVEST  S26 — "On Day 2 we defined RMS as equal heating. Watch what the firmware does: square, because power goes
>          as v²; average, because heat accumulates; root, to get back to volts. It is doing what the resistor does."

- **Insight**: RMS in firmware is four plain steps, square, add up, divide, root, and the total only ever grows.
- **Kind of knowledge**: *a process through stages*.
- **Why this bench, and why not a still**: the room works out the third row by hand, then watches the program print it; a finished table would give the answer away.
- **Key variable**: the running total of the squares.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.00 | 260 words ÷ 130 wpm |
| the numeric and its tally | 2.00 | estimate, from the brief's module estimate |
| stepping three rows, the window, the current buffer | 3.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **7.0 / 7.0** | the picture stands for the whole card |

**Module check** (`targetMinutes: 40`): the Flow is 1,583 words, 12.2 min; the seven cards come to **37.2 min**, about 3 min more with the moves between them: **about 40 of 40 min, no slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**One program, its printout, and two graphs drawn from its rows.** The program, with its settings:

```python
from math import sqrt

CHANNEL = "voltage"  # "voltage" or "current"
N = 20               # samples in the window (20 = one 50 Hz cycle)
START = 0            # where the window starts, in samples (1 = 18 degrees)
OFFSET = 0           # extra DC on the signal, in codes (372 codes = 0.300 V)
REMOVE_BIAS = True   # subtract the bias, code 2048, before squaring
ROWS = True          # print one row per sample

VOLTAGE = [2048, 2431, 2777, 3052, 3228, 3289, 3228, 3052, 2777, 2431,
           2048, 1664, 1318, 1043, 867, 806, 867, 1043, 1318, 1664]
CURRENT = [2048, 2354, 2631, 2851, 2992, 3040, 2992, 2851, 2631, 2354,
           2048, 1741, 1464, 1244, 1103, 1055, 1103, 1244, 1464, 1741]
LSB = 3.3 / 4096     # volts per code: 12 bits on a 3.3 V reference

buffer = VOLTAGE if CHANNEL == "voltage" else CURRENT
total = 0.0
if ROWS:
    print(" n  code       v      v*v    total")
for k in range(N):
    code = buffer[(START + k) % 20] + OFFSET
    if REMOVE_BIAS:
        v = (code - 2048) * LSB
    else:
        v = code * LSB
    total += v * v
    if ROWS:
        print("%2d  %4d  %6.3f  %7.3f  %7.3f" % (k, code, v, v * v, total))
rms = sqrt(total / N)
print("sum %.3f V2   /%d = %.4f V2   root = %.3f V at the pin" % (total, N, total / N, rms))
if OFFSET == 0 and REMOVE_BIAS and N == 20:
    if CHANNEL == "voltage":
        print("%.3f V x 325.3 V per volt = %.0f V" % (rms, rms * 325.3))
    else:
        print("%.3f V x 12.5 A per volt = %.2f A" % (rms, rms * 12.5))
```

| Setting | Values (default first) | Used on |
|---|---|---|
| `CHANNEL`, *Buffer* | voltage · current | card 1 |
| `N`, *Samples in the window* | 20 · 25 · 30 · 40 · 60 (1, 1¼, 1½, 2, 3 cycles) | card 2 |
| `START`, *Where the window starts* | 0 to 19 samples, 18° each | card 2 |
| `OFFSET`, *DC offset* | 0 · 372 codes (0.300 V) | card 2 |
| `REMOVE_BIAS`, *Bias removed* | on · off | card 6 |

- **Upper graph**: the 20 samples, bias removed, −1 to 1 V, each a stem; the ones already added are teal.
- **Lower graph**: the accumulator, 0 to 10 V², a staircase that grows by one square per row (amber).
- **Result line**: *÷ 20 = 0.5001 V² · √ = 0.707 V · × 325.3 = 230 V*.
- **The wall highlights** `total += v * v`, `total / N` and `sqrt` as the Flow names them; the settings block is folded.
- **Note on the stage**: *The buffer is a fixed list of codes: what our truncating converter gives for this wave. 12.5 A per volt is an example current scale (10 A peak on 0.8 V).* · *Le tampon est une liste fixe de codes : ce que donne notre convertisseur à troncature pour cette onde. 12,5 A par volt est un exemple d'échelle de courant (10 A crête pour 0,8 V).*

FR: *échantillon, tension, carré, total ; l'accumulateur n'ajoute que des carrés.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1–p5 | The samples have arrived: twenty codes, one cycle · Les échantillons sont là : vingt codes, un cycle | the buffer as codes; graphs empty; nothing run |
| s1 | p6–p8 | Square, average, root · Élever au carré, moyenner, extraire la racine | the program; the three lines lit in turn |
| s2 | p9–p11 | The same steps for current · Les mêmes étapes pour le courant | *Buffer: current* named; nothing run |
| s3 | p12 `[[demo]]` | The firmware’s sandbox · Le bac à sable du micrologiciel | back to the voltage buffer; the empty table with its headings |
| s4 | p13 `[[ask]]` | What is the running sum after three? · Quelle est la somme après trois échantillons ? | codes 2048, 2431, 2777 lit; **nothing runs until the answers are in** |
| s5 | the numeric’s reveal | Three rows · Trois lignes | the run pauses after its third row: totals 0.000, 0.095, **0.440 V²** |
| s6 | the PLAN’s *“run to the end of the window”* | The whole window · Toute la fenêtre | 20 rows; 10.003 V²; 0.707 V; 230 V |
| s7 | the PLAN’s *“the current buffer”* | The current buffer: amperes · Le tampon de courant : des ampères | 0.566 V at the pin; 7.07 A |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | at s5 and s6 one row prints as one stem lights and the staircase climbs; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: the controls and every result while the question is open (s4).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 8 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the numeric fires at s4 and is revealed by s5. Quoted verbatim in §1.
- **7b. Prediction points on the bench**: s4, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means the numeric is answered and s6 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *The first code, 1.65 V, sits exactly on the edge between 2047 and 2048; the list says 2048. If someone answers 0.442, they rounded the codes to the nearest: right method, another converter.*
  - FR: *Le premier code, 1,65 V, tombe exactement entre 2047 et 2048 ; la liste dit 2048. Qui répond 0,442 a arrondi les codes au plus proche : bonne méthode, autre convertisseur.*
- **7e. Explore** (B11): after s7: the settings of §3.

## 8. Faithfulness (the quality bar)

| Run | Output |
|---|---|
| rows 0 to 2 | 2048 → 0.000, 0.000, 0.000 · 2431 → 0.309, 0.095, 0.095 · 2777 → 0.587, 0.345, **0.440** |
| the window | sum 10.003 V², /20 = 0.5001 V², root = **0.707 V**; × 325.3 = **230 V** |
| current | sum 6.399 V², /20 = 0.3200 V², root = **0.566 V**; × 12.5 A per volt = **7.07 A** |

The codes are ⌊(1.65 + A·sin(2πn/20))/LSB⌋, A = 1.0 V (voltage) and 0.8 V (current), the capstone's levels. The program ran on the bench's own machine (`@exsight/tools` 0.129.0, `code/python-machine`, profile **P3**; P1 refuses `import math`) and on CPython 3.15.0: the same output in the ten states cards 1, 2 and 6 use; at most 1,178 steps.

- [x] **Simplification, and what the room is told**: 20 samples per cycle, so that a cycle fits on the wall; the capstone samples faster.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U031's brief. No open finding.

## 9. Faults and non-ideal behaviour

None in the PLAN.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the Coding work `true-rms`: program, settings, two graphs, eight steps | Coding | the Benches lane, from §3 | asked by crossing 2901 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

A run that **pauses after its third printed row** (else a recorded partial run); two graphs drawn from the program’s own data; settings with named values; code lines lit by a step.

## 13. Stand-in for the lecture

The brief page's panel (`c1`), live there. English only.

## 14. Findings for the owner

None open. F1 (truncated codes), F2 (3.3 V over 4096), F9 applied; D1: Python, three decimals.

## 15. Acceptance: how we know it is built right

- Nothing runs before the numeric is in.
- Row 3 reads 0.440 V²; the window 10.003 V², 0.707 V, 230 V; the current buffer 0.566 V, 7.07 A.
- Cards 2 and 6 use the same work, not a copy.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
