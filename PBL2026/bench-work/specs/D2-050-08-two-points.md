# D2-050-08: What two points can fix

```yaml
id: D2-050-08-two-points
card: "What two points can fix"
module: notes/Day02/050-calibration-and-maths/en.md
bench: Coding
library: "two-point (Coding work)"
dimensions: 2D
stand_in: "the same program as text on today's Coding Bench, one recorded cell per state"
optional_benches: []
real_thing: "two-point calibration in firmware of card 7's temperature system"
minutes: 4.4
card_minutes: 4.4
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F12, D1–D3)
learner_action: "predict–observe–explain, numeric answer"
predictions: []
seeds: [S21, S22, S55]
key_variable: "where the two reference points are put"
time_scale: "none (states, not a process in time)"
steps: 6
```

The approved picture is this card's sketch on `bench-work/previews/u023-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> Offset and gain errors are separately correctable; INL and DNL are not, by any pair of constants.
> Two-point calibration measures offset and gain, and the firmware stores the constants.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — `two-point`: a modelled temperature channel whose raw indication follows the table
>          (offset, a −0.4 % gain error, a small bow), plus a V_ref setting; the program takes two reference
>          points, computes and stores offset and gain, and prints corrected readings at 0, 25, 50 and 75 °C with
>          their errors; beside it, the corrected error drawn at every temperature.
>          Drive: points at 0 and 75 °C (errors 0, −0.5, −0.5, 0 °C) → points at 25 and 50 °C
>          instead (+0.5, 0, 0, +0.5 °C) → V_ref set 1 % high: every raw voltage 1 % low
>          (corrected errors −0.5, −1.3, −1.5, −1.3 °C) → recalibrate: back, both constants moved
>          (offset 1.80 → 1.29 °C, gain 0.996 → 0.986: 500 mV at 0 °C makes 1 % a shift as well as a tilt).
>          Look for: two constants removing the line's errors wherever the points are put, and the bow moving
>          to wherever they are not.
>          Status: needs Coding Bench: `two-point`
> ASK      poe (before the statement) — "How many known reference points do you need to correct an offset? And
>          an offset and a gain error?"
>          options: 1, then 2 | 2, then 2 | 1, then 3 | 2, then 4
>          answer: 1, then 2
>          reveal: the program solving for its constants
>          explain: An offset is one unknown and needs one known point, and a gain error adds a slope, so the
>          straight line needs two.
>          depth: understand    practice: developing models
> ASK      numeric (after the demo) — "Calibrate at 0 °C and 75 °C, where the system indicated 1.8 and 76.5 °C.
>          What does the corrected system read at the 50 °C reference, where it indicated 51.1 °C?"
>          answer: 49.5 °C ± 0.05 °C
>          reveal: the program's corrected column
>          explain: Gain = (76.5 − 1.8) / 75 = 0.996 with offset 1.8, so (51.1 − 1.8) / 0.996 ≈ 49.5 °C, and the
>          0.5 °C left over is the bend that two points cannot straighten.
>          depth: use    practice: computational thinking
> HARVEST  S21 — "Yesterday: offset and gain shift and tilt the line, INL and DNL bend it. Two points put the
>          line back. The bow left behind is this system's nonlinearity, the same kind of error as the
>          converter's INL, and no pair of constants removes it."
> HARVEST  S22 — "Reference error passes through one-for-one, we said: a reference 1 % high makes every reading
>          1 % low. In volts that is a pure gain error, and it holds still, so recalibrating absorbs it."
> SEED     plants S55 — "Keep this card's question for the lab: which of the errors we inject can two points
>          remove, and which will still be there afterwards?"

- **Insight**: two constants bring any straight line back, wherever the points are put; the bend only moves to where they are not.
- **Kind of knowledge**: *a contrast between states*; one error axis throughout (B17).
- **Why this bench, and why not a still**: the error curve hangs from the two points like a rope from two nails: moving them shows at once what two constants can and cannot do.
- **Key variable**: where the two reference points are put.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 2.10 | 273 words ÷ 130 wpm |
| the poe: answer window and tally | 1.00 | estimate, by D2·030's and D2·040's figures |
| the numeric: working and reveal | 1.00 | estimate, by D2·030's and D2·040's figures |
| four runs, about 5 s each | 0.35 | estimate, by D2·030's and D2·040's figures |
| **Card total / of which on the bench** | **4.4 / 4.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 2,682 words, 20.6 min; the eleven cards come to **28.6 min** (card 3 has no bench). The brief page
said about 31, because it added time for changing benches. Reported, not trimmed.

## 3. The scene: what is on the bench

**The system of cards 7, 8 and 10**: indication = 1.8 + 0.966 T + 0.0004 T² (°C). It passes exactly through the PLAN's four points
(1.8, 26.2, 51.1, 76.5), and is the one smooth curve used between them; the stage says so.
Its sensor is card 4's (500 mV at 0 °C, 10 mV/°C). No noise and no converter steps are modelled; the stage says so.

| Part (id) | What it is |
|---|---|
| `firmware` | the program's first eight lines, `calibrate` and `corrected` |
| `table` | reference, indicated, corrected, error, at 0, 25, 50, 75 °C (the program's print) |
| `constants` | *gain 0.996 · offset 1.80 °C* |
| `error-curve` | the corrected reading's error at every temperature, −2 to +2 °C, rose; the four table rows as dots |
| `before` | the uncorrected error, thin grey |
| `cal-1`, `cal-2` | two teal rings on the zero line, at the two reference points |

FR: *gain · décalage · référence · indiqué · corrigé · erreur*. **Framing**: one.

**The program** `two-point` (30 lines; it prints what the bench draws):

```python
def calibrate(ref1, ind1, ref2, ind2):
    # two known points: a straight line has two unknowns
    gain = (ind2 - ind1) / (ref2 - ref1)
    offset = ind1 - gain * ref1
    return gain, offset

def corrected(indication, gain, offset):
    return (indication - offset) / gain

# ---- the modelled channel (no noise, no converter steps) ----
POINT_1 = 0            # the two reference points, in degrees C
POINT_2 = 75
V_REF = 1.00           # the real reference, against the one the firmware uses
RECALIBRATED = True    # False: constants stored before V_REF moved

def indication(t, v_ref):
    # sensor with an offset, a gain error and a small bend: 500 mV + 10 mV per degree
    volts = 0.5 + 0.01 * (1.8 + 0.966 * t + 0.0004 * t * t)
    volts = volts / v_ref          # a reference too high reads low
    return (volts - 0.5) / 0.01    # the firmware's scaling

at_cal = V_REF if RECALIBRATED else 1.00
gain, offset = calibrate(POINT_1, indication(POINT_1, at_cal),
                         POINT_2, indication(POINT_2, at_cal))
print(f"stored: gain {gain:.3f}  offset {offset:.2f} C")
print("reference  indicated  corrected  error")
for t in [0, 25, 50, 75]:
    raw = indication(t, V_REF)
    out = corrected(raw, gain, offset)
    print(f"{t:6d} C  {raw:7.1f} C  {out:7.1f} C  {out - t:+5.1f} C")
```

The states set `POINT_1`, `POINT_2`, `V_REF` and `RECALIBRATED`; nothing else changes.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 `[[ask]]`, `[[pause]]` | An offset, then an offset and a gain: how many points? · Un décalage, puis un gain : combien de points ? | the uncorrected error only |
| s1 | p2 `[[demo]]`, p3 `[[reveal]]`, p4 | Two points, 0 and 75 °C: gain 0.996, offset 1.80 °C · Deux points, 0 et 75 °C : gain 0.996, décalage 1.80 °C | the constants; the corrected column still hidden |
| s2 | p5 `[[ask]]`, p6 *"The gain is…"* | At 50 °C it now reads 49.5: half a degree is left · À 50 °C il lit 49.5 : il reste un demi-degré | 0, −0.5, −0.5, 0 |
| s3 | p7 `[[demo]]`, p8 | Points at 25 and 50 °C: the half degree moves to the ends · Points à 25 et 50 °C : le demi-degré passe aux extrémités | +0.5, 0, 0, +0.5 |
| s4 | p9 `[[demo]]` *"Set the reference 1 % high…"* | Reference 1 % high, old constants: every reading low · Référence 1 % trop haute, anciennes constantes : tout lit trop bas | −0.5, −1.3, −1.5, −1.3 |
| s5 | p9 *"Recalibrate…"*, p10 | Recalibrate: both constants move, and only the bend is left · On réétalonne : les deux constantes bougent, il ne reste que la courbure | 0.986, 1.29; 0, −0.5, −0.5, 0 |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the rings land, the constants print | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | after the numeric: the curve drops to its new place, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the rings slide, the curve with them, 1.2 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | rings back at 0 and 75; the curve falls, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the curve returns; held for S55 | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, **Run**, *full screen* |
| View (details) | everyone | the whole program and its text output, **Run**; *First point* 0 to 35 °C and *second point* 40 to 75 °C, in 5; *Reference* 0.98 to 1.02 in 0.01 (1.00); *Recalibrated* yes or no |
| Edit (session only) | everyone; a student's own copy | the editor on this program, **Run**, **reset**, **compare**; nothing is saved to the course |
| Authoring | authors | cells, stops and titles, controls, presenter's notes, Finish |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the two constants | the parts of §3 |
| Controls | in View and Study | each control's value | §5 |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. The poe fires at s0. The numeric fires at p5, on s1, with the corrected column and curve hidden (B9); s2 reveals it.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect "2, then 2". One known point fixes one unknown. Both constants move with the reference because this sensor gives 500 mV at 0 °C: 1 % of that is a shift. Put the points far apart: close together, any small error in them tilts the whole line.*
  - FR: *Attendez-vous à « 2, puis 2 ». Un point connu fixe une inconnue. Les deux constantes bougent avec la référence car ce capteur donne 500 mV à 0 °C : 1 % de cela est un décalage. Écartez les points : trop proches, leur moindre erreur incline toute la droite.*
- **7e. Explore** (B11; ours): find the two points that make the largest error smallest (10 and 65 °C: about 0.30 °C at worst).

## 8. Faithfulness (the quality bar)

| State | Gain | Offset | Errors at 0, 25, 50, 75 °C |
|---|---|---|---|
| points 0 and 75 | 0.996 | 1.80 | 0, −0.502, −0.502, 0 |
| points 25 and 50 | 0.996 | 1.30 | +0.502, 0, 0, +0.502 |
| reference 1 % high, old constants | 0.996 | 1.80 | −0.515, −1.259, −1.507, −1.258 |
| recalibrated | 0.986 | 1.29 | 0, −0.502, −0.502, 0 |

(51.1 − 1.8)/0.996 = 49.498 → **49.5 °C** ✓. A reference 1 % high makes the volts 1/1.01 = 0.990 of their value, *"1 % low"* ✓. Offset: (0.518/1.01 − 0.5)/0.01 = 1.287 ✓. The two gains are equal because the bend is a
parabola and both pairs are centred on 37.5 °C. Explore: every pair on the sliders tried; the best is 10 and 65 °C, 0.30 °C at worst ✓. Steps: 478 to 479.

- [x] The numbers on the stage are the numbers the program prints.
- [x] **Run on the bench's own machine** (`@exsight/tools` 0.103.1, `python-p3@1`) and on **CPython**: the same output in every state (2026-12-22).
- [n/a] *Compiles for the named MCU*: a Python model; the stage says *modelled*.

**A1–A8**: A1 ✓ (above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U023's cross-reference check); A5 ✓ (no time axis); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F12 applied and
re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None in the PLAN. s4 is D1·090's reference fault, D2·060's row 5.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): before thin, after thick; the rings are shapes. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step with the table of §8.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `two-point` (Coding work) | `.codebook` format 1 | the Benches lane, from this spec | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists** (D2-030-01 §12): the work format, `label`, `reveal`, `editable`, `presenter`; the Python machine, on which this program runs unchanged; text output; stops; four views. **Asked already** (crossings 2788 and 2793): a picture drawn from the program's data, stops that set the controls, layers and locks by stop, a computed curve that redraws when a value changes (2793 (o)).

**New here**: (w) two marks on an axis that set two names in the program; (x) a yes/no control.

**Benches' answer (crossing 2799, 2026-12-22; nothing built, the stand-in stays)**: (w) a control placed on the picture's axis as a handle, dragged or moved by the arrow keys; two handles never cross: COD14c and COD14d. (x) a `switch` set to True or False: COD14c.

## 13. Stand-in for the lecture

The same program as text on today's Coding Bench, one recorded cell per state. It loses the drawn part; the numbers are all there.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- The numeric opens with no corrected value on the stage.
- s5 shows both constants changed.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
