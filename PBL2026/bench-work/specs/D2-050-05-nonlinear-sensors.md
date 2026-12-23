# D2-050-05: Nonlinear sensors: compensate, don't straighten

```yaml
id: D2-050-05-nonlinear-sensors
card: "Nonlinear sensors: compensate, don't straighten"
module: notes/Day02/050-calibration-and-maths/en.md
bench: Maths (Graph)
library: "ntc-linearise (Maths work)"
dimensions: 2D
stand_in: "one graph at a time on today's Maths Bench: the error graph, with its four curves held back by step"
optional_benches: []
real_thing: "a 10 kΩ NTC, β = 3950 K, under 10 kΩ on 3.3 V"
minutes: 2.3
card_minutes: 2.3
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F12, D1–D3)
learner_action: "none"
predictions: []
seeds: [S11]
key_variable: "the formula the firmware uses to turn volts into degrees"
time_scale: "none (states, not a process in time)"
steps: 6
```

The approved picture is this card's sketch on `bench-work/previews/u023-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> A nonlinear sensor needs a lookup table, polynomial, compensation algorithm or calibration data.
> Linearisation does not make the sensor itself linear; it compensates so that the whole system gives
> a predictable result.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench: Graph — the course's 10 kΩ NTC (β = 3950) under 10 kΩ on 3.3 V (030's divider), its voltage
>          against temperature from 0 to 100 °C with data points every 10 °C, and beside it the error in °C of the
>          temperature the firmware would report. Drive: the straight line through the end points (up to 22 °C out) →
>          the best straight line (15 °C) → a quadratic (7 °C) → the thermistor's own equation (none, in this model).
>          Look for: the curve bowing away from the line; the quadratic closer, but still up to 7 °C out when hot; the
>          thermistor's own equation or a lookup table is what firmware uses.
>          Status: needs Maths Bench: Graph work `ntc-linearise`
> HARVEST  S11 — "On Day 1 the last of the five defences against interference was mathematical correction:
>          measure the interfering variable, compensate in firmware, the smart sensor's trick. This is where it
>          lives."

- **Insight**: following the curve closely in volts is not the same as reading the temperature closely: compensate with the sensor's own law or a table.
- **Kind of knowledge**: *a contrast between states*: four formulas on one sensor; B17: one error axis for all.
- **Why this bench, and why not a still**: the error in degrees is what the user sees, and it is only visible drawn on its own scale.
- **Key variable**: the formula the firmware uses to turn volts into degrees.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 2.31 | 300 words ÷ 130 wpm |
| **Card total / of which on the bench** | **2.3 / 2.3** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 2,682 words, 20.6 min; the eleven cards come to **28.6 min** (card 3 has no bench). The brief page
said about 31, because it added time for changing benches. Reported, not trimmed.

## 3. The scene: what is on the bench

V(T) = 3.3 / (1 + e^(3950·(1/298.15 − 1/(T + 273.15)))), D1·030's divider: the NTC below, so the voltage falls as it warms.

| Part (id) | What it is |
|---|---|
| `curve`, `points` | left: V against T, 0 to 100 °C, a point every 10 °C |
| `formula` | left: the formula being tried, violet |
| `error` | right: reported − true temperature, −25 to +25 °C, rose, with the same eleven points |
| `zero` | right: the dashed line at 0 |

| Formula | T from V (volts) |
|---|---|
| ends | 42.950·(2.543 − V) |
| best line | 93.674 − 39.735 V |
| quadratic | 108.187 − 74.827 V + 13.315 V² |
| the thermistor's own | 1/(1/298.15 + ln(V/(3.3 − V))/3950) − 273.15 |

**Colour**: points teal, the formula violet, the error rose. Words: *error in the temperature reported (°C)* · *erreur sur la température affichée (°C)*. **Framing**: one.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 *"For a nonlinear sensor…"*, p2 | A linear sensor would be a straight line · Un capteur linéaire serait une droite | the axes |
| s1 | p3 *"In practice, however…"* | Our thermistor bends · Notre thermistance se courbe | 11 points |
| s2 | p3 *"…the resulting measurement will contain an error"* | Read as a straight line through its ends: up to 22 °C out · Lue comme une droite par ses extrémités : jusqu'à 22 °C d'erreur | 21.8 °C |
| s3 | p4 *"Linearisation is the process…"* | The best straight line: still up to 15 °C out · La meilleure droite : encore jusqu'à 15 °C | 14.9 °C |
| s4 | p4 *"…digital processing in a microcontroller"* | A quadratic: closer, still up to 7 °C out when hot · Un polynôme du second degré : mieux, encore 7 °C à chaud | 7.3 °C |
| s5 | p5 *"The important idea is…"*, p6 | The thermistor's own equation: the sensor still bends, the reading does not · Sa propre équation : le capteur se courbe toujours, la lecture non | 0 in this model |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the points land in order, 1.5 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the line, then the error curve | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the error curve changes, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | as s3 | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | as s3; held | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the graph with its step's title, *back*, *next*, *full screen* |
| View (details) | everyone | the steps; *Formula*: ends, line, quadratic, own; the tracer |
| Edit (session only) | everyone; a student's own copy | the window, the parameters' ranges; nothing is saved to the course |
| Authoring | authors | the Graph's own authoring |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: nothing.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the largest error | the parts of §3 |
| Controls | in View and Study | each control's value | §5 |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: No activity.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the last step is held to the end of the card.
- **7d. Teacher tip** (B20; ours):
  - EN: *The sensor never changed; only the sum did. "None" is this model's answer: a real part adds its tolerance and the error of β. A lookup table with straight lines between entries is the other common choice, and needs no logarithm.*
  - FR: *Le capteur n'a jamais changé ; seul le calcul a changé. « Aucune » est la réponse de ce modèle : une vraie pièce ajoute sa tolérance et l'erreur sur β. Une table avec interpolation est l'autre choix courant, sans logarithme.*
- **7e. Explore** (B11; ours): where is the straight line through the ends worst, and why there? (near 52 °C, half way between the two ends).

## 8. Faithfulness (the quality bar)

| T (°C) | 0 | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| V | 2.543 | 2.206 | 1.836 | 1.470 | 1.143 | 0.871 | 0.657 | 0.494 | 0.372 | 0.282 | 0.215 |
| ends, error °C | 0 | 4.5 | 10.4 | 16.1 | 20.1 | **21.8** | 21.0 | 18.0 | 13.3 | 7.1 | 0 |
| best line | −7.4 | −4.0 | 0.7 | 5.2 | 8.2 | 9.0 | 7.6 | 4.1 | −1.1 | −7.5 | **−14.9** |
| quadratic | 4.0 | −2.1 | −4.3 | −3.1 | 0.0 | 3.1 | 4.8 | 4.5 | 2.2 | −1.8 | **−7.3** |

Largest over the whole range, not only at the points: 21.85 at 51.7 °C, −14.88 and −7.30 at 100 °C ✓ (the PLAN's 22, 15 and 7). The fits are least squares of T on V over the eleven points; the constants
above, rounded, give the same table. At 25 °C, V = 1.650 V, D1·040's value ✓.

**A1–A8**: A1 ✓ (above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U023's cross-reference check); A5 ✓ (no time axis); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F12 applied and
re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None. The non-ideal effect is the sensor's own curve.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the formula is named in words at every step. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step with the table of §8.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `ntc-linearise` (Maths work) | `.benchmaths` | the Benches lane, from this spec | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: window, curves with a `domain`, dashed curves, authored points, parameters on sliders, reference lines, a note, steps with `stage` and `say`; the expression parser reads `ln` and `exp`-style powers (2789).

**Asked already** (crossing 2789, answered 2026-12-22; Benches' unit MTH19c, not started): readouts of an expression with words and a unit
(M2), a marker bound to a parameter (M5), words on an authored point (M6), a step that sets parameters (M9), **graphs side by
side** (M10). A Maths work in a course card at a named step (M1) is Core's and Studio's.

**New here**: a parameter that chooses one of several curves by name (today: four curves shown by step).

**Benches answered 2800 on 2026-12-22**: this work waits on two graphs side by side (M10); its other needs join MTH19c. No date. **Keep the stand-in.**

## 13. Stand-in for the lecture

One graph at a time on today's Maths Bench: the error graph, with its four curves held back by step. It loses the side-by-side view. The stills of `u023-preview.html` are the second fallback.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- The largest errors read 21.8, 14.9 and 7.3 °C, then 0.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
