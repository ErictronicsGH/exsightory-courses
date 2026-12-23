# D2-060-03: Through the firmware to a number

```yaml
id: D2-060-03-through-the-firmware
card: "Through the firmware to a number"
module: notes/Day02/060-dc-lab/en.md
bench: Coding
library: "dc-lab (Coding work)"
dimensions: 2D
stand_in: "the same program as text on today's Coding Bench, one recorded cell per state"
optional_benches: []
real_thing: "scaling and two-point calibration in the firmware of card 1's chain"
minutes: 2.7
card_minutes: 2.7
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F11, D1–D4)
learner_action: "multi-select"
predictions: []
seeds: [S55]
key_variable: "what the firmware does with the code: scale it, calibrate it, or calibrate it and let the reference move"
time_scale: "none (states, not a process in time)"
steps: 5
```

The approved picture is this card's sketch (`draw3`) on `bench-work/previews/u024-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> The codes are carried through the firmware: scaled to engineering units and calibrated, until the
> chain produces a number, not just a code.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — `dc-lab`: row 5's code scaled by the 050 equation (1.0345 A), then a two-point
>          calibration taken through the whole chain at 0 A and 2 A (codes 12 and 2557) and applied.
>          Beside the program, the error of the reported current from 0 to 2 A.
>          Drive: scaled → calibrated (0.9996 A) → let the reference drift a further 0.5 % after calibration
>          (1.0051 A). Look for: five injected errors removed by two constants, to within one count, and a new one
>          appearing as soon as something moves after the constants were stored.
>          Status: needs Coding Bench: `dc-lab`
> ASK      multi-select (before the calibration runs) — "Which of the five injected errors can the two-point
>          calibration remove?"
>          options: Shunt tolerance | Lead resistance | In-amp offset | Incomplete settling | Reference drift
>          answer: all five, as they stood when the constants were taken
>          reveal: the calibrated reading, then the drift after calibration
>          explain: At the moment of calibration each of the five is either an offset or a proportional error,
>          so two constants absorb them all; what two constants cannot touch is a bend in the line, and no
>          calibration can touch what moves after the constants were stored.
>          depth: understand    practice: arguing from evidence
> HARVEST  S55 — "In 050 we asked which errors two points can remove. Here is the answer for this chain,
>          measured: all five, until one of them moves."

- **Insight**: two constants take out all five errors at once, to within one count, and none that arrives afterwards.
- **Kind of knowledge**: *a contrast between states*, on one error axis (B17).
- **Why this bench, and why not a still**: the error line drops flat onto zero, then tilts away again when the reference moves: a printed number shows neither.
- **Key variable**: what the firmware does with the code: scale it, calibrate it, or calibrate it and let the reference move.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 1.35 | 176 words ÷ 130 wpm |
| the multi-select: answer window and tally | 1.00 | estimate, by D2·040's and D2·050's figures |
| three runs, about 5 s each, and their reading | 0.35 | estimate, by D2·050's figures |
| **Card total / of which on the bench** | **2.7 / 2.7** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 25`): the Flow is 1,092 words, 8.4 min; the five cards come to **19.8 min**, about 3 min more with the changes of bench
(the brief's estimate): inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

| Part (id) | What it is |
|---|---|
| `firmware` | the program's first functions: `scaled`, `calibrate`, `calibrated` |
| `readout` | code, scaled, calibrated (the program's print) |
| `error` | the error of the reported current from 0 to 2 A, −80 to +80 mA (owner's D3) |
| `before` | the same error before calibration, thin grey |
| `ref-0`, `ref-2` | two teal rings on the zero line, at 0 A and 2 A |
| `now` | the reading at 1.000 A, amber, with its value |

Model line on the stage: *Modelled chain: all five errors of card 2, no noise.* · *Chaîne modélisée : les cinq erreurs de la carte 2, sans bruit.* FR: *code · mis à l'échelle · étalonné ·
erreur du courant affiché*. **Framing**: one.

**The program** `dc-lab` (38 lines; the picture reads its lists `currents`, `before`, `after`):

```python
import math

# ---- the firmware ----
def scaled(code):
    # volts at the pin, then the gain of 100, then the 10 milliohm shunt
    return code * 3.3 / (4096 * 100 * 0.010)

def calibrate(code_0, code_2):
    # two reference currents, 0 A and 2 A
    amps_per_code = 2.0 / (code_2 - code_0)
    return code_0, amps_per_code

def calibrated(code, zero, amps_per_code):
    return (code - zero) * amps_per_code

# ---- the modelled chain, all five errors in (no noise) ----
DRIFT = 1.000          # the reference since calibration: 0.995 is 0.5 % lower

def convert(amps, drift):
    millivolts = amps * (10.1 + 0.1) + 0.1             # shunt, copper, offset
    volts = millivolts * 100 / 1000
    volts = volts * (1 - math.exp(-0.35 / 0.066))      # window over time constant, us
    code = math.floor(volts / (3.267 * drift) * 4096)
    return max(0, min(4095, code))

zero, amps_per_code = calibrate(convert(0, 1.000), convert(2, 1.000))
code = convert(1, DRIFT)
print(f"references: 0 A gives {convert(0, 1.000)}, 2 A gives {convert(2, 1.000)}")
print(f"code {code}")
reading_scaled = scaled(code)
reading = calibrated(code, zero, amps_per_code)
print(f"scaled      {reading_scaled:.4f} A")
print(f"calibrated  {reading:.4f} A")

# ---- the picture: error of the reported current, 0 to 2 A ----
currents = [i / 200 for i in range(401)]
before = [scaled(convert(a, 1.000)) - a for a in currents]
after = [calibrated(convert(a, DRIFT), zero, amps_per_code) - a for a in currents]
```

The states set `DRIFT` only; the picture's layers are shown or held back by the step.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1, p2 `[[demo]]`, p3 *"So far the scaling…"* | Scaled as if the chain were perfect: 1.0345 A · Mis à l'échelle comme si la chaîne était parfaite : 1.0345 A | 1284; 1.0345 A; the error rising with the current |
| s1 | p4 `[[ask]]`, `[[pause]]` | Which of the five can two points remove? · Lesquelles des cinq deux points peuvent-ils éliminer ? | unchanged |
| s2 | p6 `[[demo]]` *"Two reference currents…"* | 0 A gives 12, 2 A gives 2557: two constants · 0 A donne 12, 2 A donne 2557 : deux constantes | 12; 2557 |
| s3 | p7 `[[reveal]]` | All five gone, to within one count · Les cinq ont disparu, à un pas près | 0.9996 A; the line flat on zero |
| s4 | p8 `[[demo]]`, p9 | The reference moves 0.5 % afterwards: a new error · La référence bouge de 0.5 % après coup : une nouvelle erreur | 1291; 1.0051 A |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | none | 0 | the question's words | hold | lands whole | s1 |
| s2 | the two rings land on the zero line, at 0 and 2 A | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the error line drops to zero, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the line tilts away from 0 A, 0.8 s; held | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, **Run**, *full screen* |
| View (details) | everyone | the whole program and its text output, **Run**; *Reference since calibration* 0.990 to 1.010 in 0.001 (1.000) |
| Edit (session only) | everyone; a student's own copy | the editor on this program, **Run**, **reset**, **compare**; nothing is saved to the course |
| Authoring | authors | cells, stops and titles, controls, presenter's notes, Finish |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 5 steps of §4a |
| The picture | yes | the reading at 1.000 A | the parts of §3 |
| Controls | in View and Study | each control's value | §5 |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s1, with the calibrated reading and line hidden (B9); s3 reveals it.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect "not the settling" or "not the reference". At the moment of calibration every one is an offset or a proportion. 0.9996 is not 1.0000: one count is 0.8 mA, and two constants cannot buy more steps.*
  - FR: *Attendez « pas l'établissement » ou « pas la référence ». Au moment de l'étalonnage, chacune est un décalage ou une proportion. 0.9996 n'est pas 1.0000 : un pas vaut 0.8 mA, et deux constantes n'achètent pas de pas plus fins.*
- **7e. Explore** (B11): (ours): move the reference from 0.990 to 1.010. How far may it drift before the error at 2 A passes 1 %? (About 1 %: the error follows it one for one.)

## 8. Faithfulness (the quality bar)

| State | Code at 1 A | Reading | Error over 0 to 2 A |
|---|---|---|---|
| scaled only | 1284 | 1.0345 A | +9.5 to +60.2 mA |
| calibrated (12 and 2557) | 1284 | 0.9996 A | −0.5 to +0.4 mA |
| reference 0.5 % lower afterwards | 1291 | 1.0051 A | −0.3 to +10.4 mA |

Codes: 0 A gives 0.1 mV × 100 × 0.99502 / 3.267 × 4096 = 12.5 → **12**; 2 A gives 2557.4 → **2557**; 2 / 2545 = 0.78585 mA a count; (1284 − 12) × 0.78585 = **999.61 mA** ✓, 0.39 mA low, under one
count ✓ (F8). Error ranges swept every 0.5 mA; the program's 401 points catch them to 0.1 mA. The calibrated line is a saw of one count, almost flat at this scale: that is the converter, and the tip says it.

- [x] The numbers on the stage are the numbers the program prints.
- [x] **Run on the bench's own machine** (`@exsight/tools` 0.103.1, `python-p3@1`: 60,984 steps) and on **CPython**: the same output in both states (2026-12-22).
- [n/a] *Compiles for the named MCU*: a Python model; the stage says *modelled*.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the course's models: truncating converter, 3.3 V, 12 bits; R_on 1 kΩ, C_s 10 pF); A3 ✓; A4 ✓ (U024's cross-reference check);
A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F11 applied and re-checked 2026-12-22); A8 ✓.

## 9. Faults and non-ideal behaviour

The PLAN's staged fault is s4, the reference moving after calibration. Card 2's bonus fault (050's version B) is `four-ways`' conversion; on this chain it gives 0.007 A on code 1241 and −0.005 A on code 1284.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): before is thin, after thick; the references are rings. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s4 with the table of §8.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `dc-lab` (Coding work) | `.codebook` format 1 | the Benches lane, from this spec | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists** (D2-030-01 §12): the work format, the Python machine, text output, stops, four views. **Answered already** (2788, 2793, 2799; nothing built): a picture that reads the program's names (`line`, `ring`, a value) and a control with its unit (COD14c, COD14d); layers and locks by stop, state stops (COD14e). Program text is not translated; a `.codebook` written today leaves `stage` out.

**New here**: nothing.

**Benches answered 2805 on 2026-12-22** (nothing built): a `ring` takes an x and a y anywhere on the axes; `dc-lab` joins COD14c–e. Its two points on the
program are taken (2026-12-23): `before` is built at 1.000, as calibrated, so the grey line holds still when `DRIFT` moves; the amber `now` reads the name
`reading` (`reading_scaled` before calibration). The printed output is unchanged, run again on `python-p3@1` and CPython.

## 13. Stand-in for the lecture

The same program as text on today's Coding Bench, one recorded cell per state. It loses the error line; the numbers are all there.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- The multi-select opens with no calibrated value on the stage.
- s3 reads 0.9996 A, never 1.0000.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
