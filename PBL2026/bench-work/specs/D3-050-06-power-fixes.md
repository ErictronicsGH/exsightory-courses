# D3-050-06: The fixes: sample together, or correct for the delay

```yaml
id: D3-050-06-power-fixes
card: "The fixes: sample together, or correct for the delay"
module: notes/Day03/050-power/en.md
bench: Coding
library: "power (a Coding Bench work, new: one program, Python, profile P3; serves cards 2, 3 and 6)"
dimensions: 2D
stand_in: "the brief page's panel (`c6`), live there"
optional_benches: []
real_thing: "firmware computing P, S and power factor from 100 pairs of 12-bit codes, V and I converted in turn 100 µs apart"
minutes: 5.7
card_minutes: 5.7
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F12, D1–D5)
learner_action: checkpoint
predictions: [s1]
seeds: []
key_variable: "the time between a voltage sample and the current it is multiplied with"
time_scale: "none"
steps: 9
```

The approved picture is this card's sketch on `bench-work/previews/u032-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> An ADC system with independent conversion engines can acquire voltage and current at the same instant.
> Where only one converter is available, the delay between the channels is known, and can be accounted
> for.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — the power program on the inductive load with the mux delay on (PF 0.527); then with the
>          correction on: the voltage interpolated to the current's instant, v_corr = v_n + (Δt/T_s)·(v_(n+1) − v_n),
>          or the order V, I, V, evenly spaced, with the two voltage samples averaged; then a simultaneous-sampling configuration
>          (two converters). Drive: delay on, correction off → on → simultaneous.
>          Look for: both fixes bring PF back to about 0.500; the interpolation needs Δt, which comes from the
>          acquisition and conversion times the firmware itself configured, and not the frequency.
>          Status: needs Coding Bench: power (mux-delay and correction switches, simultaneous mode)
> ASK      checkpoint (after the statement) — "Your MCU has one ADC and a mux. Which fix is open to you, and what do
>          you need to know to apply it?"
>          items: the fix — correct in firmware for the known delay (interpolate, or sample V, I, V, evenly spaced,
>                 and average) |
>                 what you need — the exact Δt between the two conversions, from the ADC clock, acquisition and
>                 conversion times | a fixed-angle correction also needs the frequency, and Q as well as P |
>                 the check — a known 0.50 load must read 0.500; a resistive one hides the fault
>          depth: create    practice: designing solutions

- **Insight**: The delay is known, so it can be taken out: estimate the voltage at the current's instant, and prove it on a load that can show the fault.
- **Kind of knowledge**: *a process through stages*.
- **Why this bench, and why not a still**: the same program and load print a wrong number, then the right one, with one setting changed.
- **Key variable**: the time between a voltage sample and the current it is multiplied with.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.25 | 292 words ÷ 130 wpm |
| the checkpoint: write, compare | 2.00 | estimate, from the brief's module estimate |
| three runs, then the check | 1.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.7 / 5.7** | the picture stands for the whole card |

**Module check** (`targetMinutes: 45`): the Flow is 1,920 words, 14.8 min; the six cards come to **40.6 min**, about 3 min more with the moves between them: **about 44 of 45 min, little slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**One program, its printout, and a picture of the timing.**

```python
from math import sin, pi, sqrt, floor

LOAD = "inductive"      # "resistive", "inductive", "capacitive" or "distorted"
SAMPLING = "sequential" # "sequential" (V, then I) or "simultaneous"
CORRECT = False         # estimate the voltage at the current's instant
H = 0.8                 # third harmonic of the distorted load
ROWS = 0                # print the first pairs, one row each

F = 50.0                # supply frequency, hertz
TS = 200e-6             # from one voltage sample to the next: 5,000 a second
DT = 100e-6 if SAMPLING == "sequential" else 0.0
N = 100                 # pairs in the window: one whole 50 Hz cycle
LSB = 3.3 / 4096        # volts per code: 12 bits on a 3.3 V reference
KV = 325.3              # volts on the mains per volt at the pin
KI = 12.5               # amperes in the load per volt at the pin
PHI = {"resistive": 0, "inductive": 60, "capacitive": -60, "distorted": 0}[LOAD]
h = H if LOAD == "distorted" else 0.0
I_PIN = 4.2 * sqrt(2) / KI / sqrt(1 + h * h)   # 4.2 A RMS, whatever the shape

def convert(x):         # the converter: 1.65 V bias, truncated to 12 bits
    return floor((1.65 + x) / LSB)

def volts(code):        # the firmware: the bias comes off first
    return (code - 2048) * LSB

def code_v(k):
    return convert(1.0 * sin(2 * pi * F * k * TS))

def code_i(k):
    a = 2 * pi * F * (k * TS + DT)
    return convert(I_PIN * (sin(a - PHI * pi / 180) - h * sin(3 * a)))

sum_vi = sum_vv = sum_ii = 0.0
if ROWS:
    print(" k      v      i     v*i")
v_next = volts(code_v(0))
for k in range(N):
    v = v_next
    v_next = volts(code_v(k + 1))
    i = volts(code_i(k))
    if CORRECT:
        v = v + DT / TS * (v_next - v)
    sum_vi += v * i
    sum_vv += v * v
    sum_ii += i * i
    if k < ROWS:
        print("%2d %6.3f %6.3f %7.4f" % (k, v, i, v * i))
P = sum_vi / N * KV * KI
S = sqrt(sum_vv / N) * KV * sqrt(sum_ii / N) * KI
print("%s, %s%s" % (LOAD, SAMPLING, ", corrected" if CORRECT else ""))
print("P = %.0f W   S = %.0f VA   PF = %.4f" % (P, S, P / S))
```

| Setting | Values (default first) | Used on |
|---|---|---|
| `LOAD`, *Load* | inductive (0.50) · resistive · capacitive (0.50) · distorted | cards 2, 3, 6 |
| `SAMPLING`, *Sampling* | sequential (V, then I, 100 µs) · simultaneous | cards 2 and 3 use simultaneous |
| `CORRECT`, *Corrected* | off · on | card 6 |
| `H`, *Third harmonic* | 0.8 · 0.5 | card 3 |
| `ROWS`, *Rows to print* | 0 · 3 | card 2, if asked |

- **The timing picture**: the voltage over the first 400 µs after its zero, 0 to 41 V, its samples at 0, 200 and 400 µs; each current's instant as a line. *Delay on*: a level line carries the earlier voltage to the current's instant. *Corrected*: the point halfway between two voltage samples. *Simultaneous*: the lines stand on the samples.
- **The results table**, filled as runs are made: four loads by three ways of sampling, four decimals.
- **The corrected voltage is used in V_RMS as well as in P** (`sum_vv`): with the raw one a corrected resistive load would still print 0.9995.
- **The wall highlights** `v = v + DT / TS * (v_next - v)`, then `P / S`; the settings block is folded.

FR: *charge, échantillonnage : successif ou simultané, corrigé, puissance active, puissance apparente, facteur de puissance.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | One engine, or two · Un convertisseur, ou deux | the timing picture, both arrangements named; nothing run |
| s1 | p2 `[[ask]]`, p3 `[[pause]]` | Which fix is open to you? · Quelle correction vous est possible ? | held through the checkpoint; no fix shown |
| s2 | p4 | Sample together · Échantillonner ensemble | the current’s lines move onto the voltage samples |
| s3 | p5 | Or correct for the known delay · Ou corriger le retard connu | the halfway point between two voltage samples; *Δt ÷ T_s = 100 ÷ 200* |
| s4 | p6 `[[demo]]` | Delay on: 0.527 · Avec le retard : 0,527 | inductive, sequential: P 509 W, PF **0.5269** |
| s5 | p6 | Corrected: about 0.500 · Corrigé : environ 0,500 | P 483 W, PF **0.4999** |
| s6 | p6 | Simultaneous: 0.500 · Simultané : 0,500 | PF **0.5000** |
| s7 | p7 | Check it on a 0.50 load · Vérifier sur une charge à 0,50 | the table: resistive, delay on, **0.9995**, beside inductive, 0.5269 |
| s8 | p8 `[[transition]]` | Every stage of the AC path · Toutes les étapes du trajet alternatif | held |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | one line or point moves, 0.8 s; the printout lands whole; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, pictures of several parts stacked; Back and Next at 44 px.
- **Locked**: the controls and every result while the question is open (s1).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 9 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the checkpoint fires at s1; s2, s3 and s7 answer its items. Quoted verbatim in §1.
- **7b. Prediction points on the bench**: s1, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means the checkpoint written and s7 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *The delay is not the only phase error: the anti-alias filter of D3·020 turns 50 Hz by 2.9°, more than this. It cancels only if both channels have the same filter. And in a four-input scan the current is not halfway: use Δt/T_s = 100/400, not the average.*
  - FR: *Le retard n’est pas la seule erreur de phase : le filtre anti-repliement de D3·020 tourne le 50 Hz de 2,9°, davantage encore. Elle ne s’annule que si les deux voies ont le même filtre. Et dans un balayage de quatre entrées, le courant n’est pas à mi-chemin : prenez Δt/T_s = 100/400, pas la moyenne.*
- **7e. Explore** (B11): after s8: the settings of §3.

## 8. Faithfulness (the quality bar)

| Power factor printed | inductive | capacitive | resistive | distorted, h = 0.8 | distorted, h = 0.5 |
|---|---|---|---|---|---|
| sequential | **0.5269** | 0.4725 | **0.9995** | 0.7806 | 0.8940 |
| sequential, corrected | **0.4999** | 0.4999 | 1.0000 | 0.7810 | 0.8944 |
| simultaneous | **0.5000** | 0.5001 | 1.0000 | 0.7810 | 0.8945 |

P, simultaneous: 483, 483, 966, 754 and 864 W; sequential: 509, 456, 966, 754, 864 W; S = 966 VA throughout. The 0.0001s are the 12-bit codes' own. The program ran on the bench's own machine (`@exsight/tools` 0.129.0, `code/python-machine`, profile **P3**) and on CPython 3.15.0: the same output in all 15 states above and with `ROWS = 3`; at most 14,927 steps of the default 1,000,000.

The filter tip: arctan(50/1000) = 2.86° for a first-order 1 kHz filter ✓. Averaging in a four-input scan, 100 µs too late: cos 61.8° = 0.473 ✓.

**Sources (never on a surface)**: two converters that sample together: STMicroelectronics, *AN3116, STM32’s ADC modes and their applications*, Rev 1, March 2010, dual regular simultaneous mode, whose own example is instantaneous power, u(t) × i(t) (read in st.com’s search excerpt; the PDF itself was not opened). Calibrating phase at a power factor near 0.5: Analog Devices, *AN-1118* (search excerpt only: the site refuses automated reading). F1 does not rest on it: it rests on the numbers above.

- [x] **Simplification, and what the room is told**: the program makes its own codes (the bench has no mains); 12.5 A per volt is the example scale of D3·040; T_s = 200 µs because only two inputs take turns.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U032's brief. No open finding.

## 9. Faults and non-ideal behaviour

The delay itself; the test that finds it is a load of known low power factor (F1).

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the Coding work `power`: program, five settings, the timing picture, the results table, nine steps | Coding | the Benches lane, from §3 | asked by crossing 2910 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Settings with named values; a table that keeps each run's result; a picture beside the printout, drawn from authored values; code lines lit by a step.

## 13. Stand-in for the lecture

The brief page's panel (`c6`), live there. English only.

## 14. Findings for the owner

None open. F1 (a known 0.50 load), F9 (evenly spaced), F12 (Q as well) applied; D4: Python, four decimals; D5: the filter as a teacher tip.

## 15. Acceptance: how we know it is built right

- 0.9995 is printed with four decimals, on the wall.
- The fixes stay away until the checkpoint is written.
- Cards 2 and 3 use this same work, not a copy.
- With *Corrected* on, the resistive load prints 1.0000.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
