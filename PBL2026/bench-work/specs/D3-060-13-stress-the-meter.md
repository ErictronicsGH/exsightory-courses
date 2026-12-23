# D3-060-13: Stress the meter

```yaml
id: D3-060-13-stress-the-meter
card: "Stress the meter"
module: notes/Day03/060-capstone/en.md
bench: Coding
library: "ac-meter (Coding work, new: one finished program, Python, profile P3; serves cards 4 to 13)"
dimensions: 2D
stand_in: "the brief page's panel (`p13`), live there"
optional_benches: []
real_thing: "firmware of a two-channel AC meter: 12-bit truncated codes, 5,000 pairs a second"
minutes: 10.1
card_minutes: 10.1
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: poe, then checkpoint
predictions: [s2, s4]
seeds: []
key_variable: "the scenario"
time_scale: "none"
steps: 11
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Switch on controlled imperfections — sensor, analog, ADC and timing errors, and changed signal
> conditions — and run the core scenarios. Watch how an error introduced early in the chain propagates
> into the final engineering value.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Coding Bench — the whole ac-meter program: front end (source and load; sensors with offset,
>          gain error and nonlinearity; bias; anti-alias filter; noise), ADC (resolution, reference, rate,
>          quantization, channel architecture and skew, jitter), and the firmware path (codes → V, A → RMS → P, S,
>          PF → Hz, calibration), with a scenario selector 1–8 and the six views as tabs. Drive: for each scenario
>          the room writes its prediction, then the presenter switches it on and opens the view where it shows:
>          1–3 View 1 and View 6; 4 View 3; 5 and 6 View 5 and the calibration; 7 View 4, the inductive load and then the distorted one; 8 View 5's instantaneous
>          power.
>          Look for: the stage each error enters at, and which final numbers it reaches — an error early in the
>          chain arriving, transformed, at the display.
>          Status: needs Coding Bench: ac-meter (full program, scenario selector, six views).
> ASK      poe (after the statement) — "Scenario 1, a resistive load. Scenario 2, inductive. Scenario 3, capacitive.
>          What will PF do, and how will real power compare with apparent power?"
>          options: PF ≈ 1 for all three | PF ≈ 1 for the resistive load, below 1 for the other two, with P < S |
>                   below 1 for the inductive load, above 1 for the capacitive
>          answer: PF ≈ 1 for the resistive load, below 1 for the other two, with P < S
>          reveal: the three loads run in turn, View 6, then View 1 for the sign of the shift
>          explain: only the part of the current in phase with the voltage carries average power, and a lead loses
>                   that part just as a lag does; the direction shows in View 1, not in the PF.
>          depth: use    practice: analysing data
> ASK      checkpoint (after the statement; predictions written before each run) — "Scenario 4, noise. 5, a sensor
>          offset. 6, a sensor gain error. 7, a reduced sampling rate. 8, a distorted current. Which numbers move,
>          and which stage would you fix?"
>          items: 4 → RMS and P scatter, and at light load the current reads high, because noise adds its own square; the
>                 filter first, averaging only for the scatter | 5 → small in RMS at full load, larger at light
>                 load; calibration | 6 → V or I, P and S off by the same fraction, PF unchanged; calibration |
>                 7 → the waveform and the frequency; on a sine the other five numbers stay right, which is why nobody
>                 notices; with a distorted current, I, S and PF go too; sample rate and anti-alias filter | 8 → PF below
>                 cos φ; nothing to repair — PF measured as P/S
>          depth: understand    practice: arguing from evidence

- **Insight**: Each fault enters at one stage and reaches only certain numbers, so the pattern of wrong numbers points back to the stage.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: the same six numbers are read eight times, and a different set moves each time.
- **Key variable**: the scenario.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.13 | 277 words ÷ 130 wpm |
| the learner action | 8.00 | estimate, from the brief's module estimate |
| driving the bench | 0.00 | inside the lines above |
| **Card total / of which on the bench** | **10.1 / 10.1** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **One finished program.** Its stages switch on one milestone at a time; the room chooses values, predicts and reads. The code of each stage opens on a click; the settings block is folded on the wall.

```python
from math import sin, pi, sqrt, floor

# ---- settings -------------------------------------------------
SCENARIO = 1            # 1 to 8, the table below
CURRENT = 4.2           # load current, amperes RMS (0.5 = light load)
SUPPLY = 50.0           # supply frequency, hertz
RATE = 5000             # samples a second on each channel
SAMPLING = "simultaneous"   # or "sequential": I comes 100 us after V
CORRECT = False         # estimate the voltage at the current's instant
WINDOW = "tracking"     # one measured period, or "fixed": 20 ms
CALIBRATE = False       # apply the two-point corrections
READINGS = 1            # restart the meter and read again, up to 6
ROWS = 0                # print the code-to-value chain of the first samples

#            phi   h3   noise  offset I  gain V  rate
SCENES = {1: (0,   0.0, 0.0,   0.0,      1.0,    0),    # resistive
          2: (60,  0.0, 0.0,   0.0,      1.0,    0),    # inductive
          3: (-60, 0.0, 0.0,   0.0,      1.0,    0),    # capacitive
          4: (0,   0.0, 0.020, 0.0,      1.0,    0),    # noise, 20 mV RMS
          5: (0,   0.0, 0.0,   0.050,    1.0,    0),    # current-sensor offset
          6: (60,  0.0, 0.0,   0.0,      1.02,   0),    # voltage-sensor gain
          7: (60,  0.0, 0.0,   0.0,      1.0,    60),   # slow sampling
          8: (0,   0.8, 0.0,   0.0,      1.0,    0)}    # distorted current
PHI, H, NOISE, OFFSET_I, GAIN_V, SLOW = SCENES[SCENARIO]
DISTORT = False         # scenario 7 again, with the distorted current
if DISTORT:
    PHI, H = 0, 0.8
if SLOW:
    RATE = SLOW

# ---- the front end and the converter (simulated) --------------
V_SENSOR = 1.0 / 325.3          # volts out per volt on the mains
I_SENSOR = 0.8 / (5 * sqrt(2))  # 5 A RMS gives 0.8 V peak
BIAS = 1.65
LSB = 3.3 / 4096                # 12 bits on a 3.3 V reference
TS = 1.0 / RATE
DT = 100e-6 if SAMPLING == "sequential" else 0.0
I_PEAK = CURRENT * sqrt(2) / sqrt(1 + H * H)
seed = 7

def noise():                    # near-normal, repeatable
    global seed
    if NOISE == 0:
        return 0.0
    total = 0.0
    for j in range(12):
        seed = (seed * 1103515245 + 12345) % 2147483648
        total += seed / 2147483648
    return NOISE * (total - 6)

def convert(x):                 # bias added, then truncated to a code
    code = floor((BIAS + x + noise()) / LSB)
    return max(0, min(4095, code))

def v_code(volts_in):
    return convert(volts_in * V_SENSOR * GAIN_V)

def i_code(amperes_in):
    return convert(amperes_in * I_SENSOR + OFFSET_I)

def v_line(t):
    return 230 * sqrt(2) * sin(2 * pi * SUPPLY * t)

def i_line(t):
    a = 2 * pi * SUPPLY * t
    return I_PEAK * (sin(a - PHI * pi / 180) - H * sin(3 * a))

# ---- the firmware ---------------------------------------------
def pin(code):                  # code -> volts, a FIXED bias taken off
    return (code + 0.5 - 2048) * LSB   # a code stands for its middle

v_off, v_gain, i_off, i_gain = 0.0, 1.0, 0.0, 1.0

def to_volts(code):
    return (pin(code) / V_SENSOR - v_off) / v_gain

def to_amperes(code):
    return (pin(code) / I_SENSOR - i_off) / i_gain

def average(read, x):           # sixteen codes of a steady reference
    return sum([read(x) for k in range(16)]) / 16

if CALIBRATE:                   # two known values on each channel
    lo = pin(average(v_code, -330.0)) / V_SENSOR
    hi = pin(average(v_code, 330.0)) / V_SENSOR
    v_gain, v_off = (hi - lo) / 660.0, (hi + lo) / 2
    lo = pin(average(i_code, -9.0)) / I_SENSOR
    hi = pin(average(i_code, 9.0)) / I_SENSOR
    i_gain, i_off = (hi - lo) / 18.0, (hi + lo) / 2

def frequency(t0):              # five periods between rising zeros
    armed, count, first, before, k = False, 0, 0.0, 0.0, 0
    while True:
        v = pin(v_code(v_line(t0 + k * TS)))
        if v < -0.2:
            armed = True
        if armed and before < 0 and v >= 0:
            at = (k - 1 + before / (before - v)) * TS
            if count == 0:
                first = at
            if count == 5:
                return 5 / (at - first)
            count += 1
            armed = False
        before = v
        k += 1

for reading in range(READINGS):
    t0 = 0.00323 + reading * 0.1037   # started at another moment
    f = frequency(t0)
    n = round(RATE / f) if WINDOW == "tracking" else round(0.020 * RATE)
    sum_vv = sum_ii = sum_vi = 0.0
    v_next = v_code(v_line(t0))
    for k in range(n):
        cv = v_next
        t = t0 + k * TS
        ci = i_code(i_line(t + DT))
        v_next = v_code(v_line(t + TS))
        v = to_volts(cv)
        i = to_amperes(ci)
        if CORRECT:
            v = v + DT / TS * (to_volts(v_next) - v)
        sum_vv += v * v
        sum_ii += i * i
        sum_vi += v * i
        if reading == 0 and k < ROWS:
            print("code %4d  %.3f V  bias off %6.3f V  %7.1f V" % (cv, pin(cv) + BIAS, pin(cv), v))
    V = sqrt(sum_vv / n)
    I = sqrt(sum_ii / n)
    P = sum_vi / n
    S = V * I
    print("%5.1f V  %4.2f A  %5.2f Hz  %3.0f W  %3.0f VA  PF %.4f" % (V, I, f, P, S, P / S))
```


| Setting | Values (default first) | Used on |
|---|---|---|
| `SCENARIO`, *Scenario* | 1 to 8 | cards 4, 7, 8, 10 to 13 |
| `CURRENT`, *Load current* | 4.2 · 0.5 · 3.21 A | 10, 12, 13, 14 |
| `SUPPLY`, *Supply* | 50 · 49.5 Hz | 11 |
| `RATE`, *Samples a second* | 5000 · 500 | 7 |
| `SAMPLING`, *Sampling* | simultaneous · sequential (100 µs) | 8 |
| `CORRECT`, *Corrected* | off · on | 8 |
| `WINDOW`, *Window* | tracking · fixed 20 ms | 11 |
| `CALIBRATE`, *Calibrated* | off · on | 12, 13 |
| `READINGS`, *Readings* | 1 · 6 | 11, 13 |
| `ROWS`, *Rows to print* | 0 · 3 | 10 |
| `DISTORT`, *With the distorted current* | off · on | 7, 13 (Scenario 7) |

- **The meter panel**: the six readings, true beside measured; what moved carries the word *moved*; a scatter is shown as a range over the six readings.
- **Six views as tabs**: 1 source, 2 sensor output, 3 conditioned signals, 4 ADC, 5 digital processing, 6 final measurement. **The twelve milestones** along the top edge, the current one lit.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | Switch the faults on · Introduire les défauts | the five families of fault, each at its stage |
| s1 | p2 | Eight scenarios · Huit scénarios | the list; nothing run |
| s2 | p3 `[[ask]]`, p4 `[[pause]]` | 1 to 3: what will PF do? · 1 à 3 : que fera le FP ? | held; no result |
| s3 | p5 `[[reveal]]` | Resistive, inductive, capacitive · Résistive, inductive, capacitive | 1.000; 0.500; 0.500; View 1 shows lag or lead |
| s4 | p6 `[[ask]]`, p7 `[[pause]]` | 4 to 8: which numbers move? · 4 à 8 : quels nombres bougent ? | held; predictions written |
| s5 | p8 `[[reveal]]` | 4, noise · 4, bruit | six readings scatter; at 0.5 A the current reads 0.52 to 0.55 A |
| s6 | p8 | 5, a sensor offset · 5, décalage | 4.22 A; at 0.5 A **0.67 A** and PF 0.749 |
| s7 | p8 | 6, a gain error · 6, erreur de gain | 234.6 V, 493 W, 985 VA; PF still 0.500 |
| s8 | p8 | 7, slow sampling · 7, échantillonnage lent | 10.00 Hz, five right; then distorted: 3.30 to 4.95 A |
| s9 | p8 | 8, a distorted current · 8, courant déformé | 754 W of 966 VA: 0.781 |
| s10 | p9 `[[ask]]` | Milestone 11 · Étape 11 | which stage would you fix? |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | what is named draws in or its value changes, 0.8 s; a program's result lands whole; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink and the settings; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, pictures of several parts stacked; Back and Next at 44 px.
- **Locked**: every scenario’s result, until its prediction is written.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 11 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: s2 and s4, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means eight predictions, eight runs, and a stage named for 4 to 7.
- **7d. Teacher tip** (B20; ours):
  - EN: *Keep the load small for 4 and 5: at 4.2 A both faults hide. Scenarios 1 to 3 and 8 have nothing to repair. If time runs short, 7 has been seen already on its own card.*
  - FR: *Gardez une faible charge pour 4 et 5 : à 4,2 A les deux défauts se cachent. Les scénarios 1 à 3 et 8 n’ont rien à réparer. Si le temps manque, le 7 a déjà été vu sur sa carte.*
- **7e. Explore** (B11): every setting; two faults at once.

## 8. Faithfulness (the quality bar)

The program’s own lines, one reading each:

| State | Printed |
|---|---|
| Scenario 1 | `230.0 V  4.20 A  50.00 Hz  966 W  966 VA  PF 1.0000` |
| Scenario 2 | `230.0 V  4.20 A  50.00 Hz  483 W  966 VA  PF 0.5000` |
| Scenario 3 | `230.0 V  4.20 A  50.00 Hz  483 W  966 VA  PF 0.4999` |
| Scenario 4 | `230.5 V  4.21 A  49.95 Hz  969 W  970 VA  PF 0.9988` |
| Scenario 5 | `230.0 V  4.22 A  50.00 Hz  966 W  971 VA  PF 0.9945` |
| Scenario 6 | `234.6 V  4.20 A  50.00 Hz  493 W  985 VA  PF 0.4999` |
| Scenario 7 | `230.1 V  4.20 A  10.00 Hz  483 W  966 VA  PF 0.4998` |
| Scenario 8 | `230.0 V  4.20 A  50.00 Hz  754 W  966 VA  PF 0.7808` |
| 4, at 0.5 A | `230.5 V  0.53 A  49.95 Hz  116 W  122 VA  PF 0.9485` |
| 5, at 0.5 A | `230.0 V  0.67 A  50.00 Hz  115 W  154 VA  PF 0.7493` |
| 5, at 0.5 A, calibrated | `229.9 V  0.50 A  50.00 Hz  115 W  115 VA  PF 1.0000` |
| 6, calibrated | `230.0 V  4.20 A  50.00 Hz  483 W  966 VA  PF 0.4999` |
| 2, sequential | `230.0 V  4.20 A  50.00 Hz  509 W  966 VA  PF 0.5270` |
| 3, sequential | `230.0 V  4.20 A  50.00 Hz  456 W  966 VA  PF 0.4725` |
| 1, sequential | `230.0 V  4.20 A  50.00 Hz  966 W  966 VA  PF 0.9995` |
| 2, sequential, corrected | `229.9 V  4.20 A  50.00 Hz  483 W  966 VA  PF 0.5001` |

Six readings, Scenario 7 with the distorted current:

```
230.1 V  3.30 A  10.00 Hz  754 W  759 VA  PF 0.9940
230.0 V  3.41 A  10.00 Hz  755 W  783 VA  PF 0.9635
229.9 V  3.88 A  10.00 Hz  754 W  892 VA  PF 0.8448
230.0 V  4.44 A  10.00 Hz  754 W  1021 VA  PF 0.7383
230.0 V  4.84 A  10.00 Hz  754 W  1114 VA  PF 0.6772
230.0 V  4.95 A  10.00 Hz  754 W  1138 VA  PF 0.6628
```

The current runs from 3.28 to 4.95 A over every start; the real power stays right.

The program ran on the bench’s own machine (`@exsight/tools` 0.129.0, `code/python-machine`, profile **P3**) and on CPython: **the same output in all 31 states** the cards use, 5,672 to 1,584,200 steps (the highest: noise with six readings; one reading takes at most 274,620). The noise is a fixed sequence, so every run prints the same digits.

- [x] **Simplification, and what the room is told**: the program makes its own codes (no mains); noise, offset and gain are examples of ours; the nonlinear load is one harmonic; amplifier, reference, jitter and temperature faults of p1 are named, not simulated.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

All eight scenarios are the faults.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the Coding work `ac-meter`: the program, eleven settings, six views, the milestone strip, the readings panel | Coding | the Benches lane, from §3 | asked by crossing 2912 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Settings with named values; a step budget of 3,000,000 for the noise runs with six readings (the default 1,000,000 stops them); six views; two runs kept side by side; code opened stage by stage.

## 13. Stand-in for the lecture

The brief page’s panel (`p13`), live there with all eight scenarios. English only.

## 14. Findings for the owner

None open. F1, F3, F7 and D1 applied.

## 15. Acceptance: how we know it is built right

- No result before its prediction is written.
- The program is one work, not a copy per card.
- Scenario 7 runs with the inductive load, then the distorted one.
- With `READINGS` 6 the noise runs end; none is stopped by the budget.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
