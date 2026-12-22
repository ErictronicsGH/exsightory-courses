# D2-050-10: Code, indication, corrected value, result

```yaml
id: D2-050-10-code-to-result
card: "Code, indication, corrected value, result"
module: notes/Day02/050-calibration-and-maths/en.md
bench: Figure
library: "code-to-result: a Figure of the course's own SVG, figures/d2-050-code-to-result.svg"
dimensions: 2D
stand_in: "none needed"
optional_benches: []
real_thing: "one measurement followed from its code to its result"
minutes: 2.4
card_minutes: 2.4
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F12, D1–D3)
learner_action: "predict–observe–explain"
predictions: []
seeds: []
key_variable: "the name each number deserves"
time_scale: "none (states, not a process in time)"
steps: 3
```

The approved picture is this card's sketch on `bench-work/previews/u023-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> ADC code 3102 → calculated indication 75.7 °C → calibration correction → measurement result 74.2 °C.
> The number from the ADC is not automatically the final measurement.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Figure — the chain 3102 → 75.7 °C → calibration correction → 74.2 °C, with numbered labels (code,
>          indication, corrected result) hidden until after the prediction.
>          Status: needs asset: chain SVG with three hidden labels (ours to draw)
> ASK      poe (before the labels appear) — "3102, 75.7 °C, 74.2 °C: which one is the measurement result?"
>          options: 3102 | 75.7 °C | 74.2 °C
>          answer: 74.2 °C
>          reveal: the Figure's labels
>          explain: 3102 is the code, 75.7 °C the indication scaling computes from it, and 74.2 °C what remains
>          after the calibration correction, (75.7 − 1.8) / 0.996, is applied.
>          depth: use    practice: constructing explanations

- **Insight**: three numbers, one measurement: only the last one is what you report.
- **Kind of knowledge**: *names for parts*.
- **Why this bench, and why not a still**: three boxes with question marks ask the question by themselves.
- **Key variable**: the name each number deserves.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 1.39 | 181 words ÷ 130 wpm |
| the poe: answer window and tally | 1.00 | estimate, by D2·030's and D2·040's figures |
| **Card total / of which on the bench** | **2.4 / 2.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 2,682 words, 20.6 min; the eleven cards come to **28.6 min** (card 3 has no bench). The brief page
said about 31, because it added time for changing benches. Reported, not trimmed.

## 3. The scene: what is on the bench

| Part (id) | What it is |
|---|---|
| `n1`, `n2`, `n3` | **3102** → **75.7 °C** → **74.2 °C** |
| `a1`, `a2` | the arrows' names, *scaling* and *calibration correction*, shown from s1's reveal |
| `l1`, `l2`, `l3` | the hidden labels: *code* · *indication* · *measurement result* |
| `sums` | at s2, small: *3102 / 4096 × 100* and *(75.7 − 1.8) / 0.996* |

FR: *mise à l'échelle · correction d'étalonnage · code · indication · résultat de mesure*. **Framing**: one.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1, p2 `[[ask]]`, `[[pause]]` | Three numbers from one measurement: which is the result? · Trois nombres d'une même mesure : lequel est le résultat ? | the numbers, three question marks |
| s1 | p3 *"Sensor output → …"* | Code, indication, measurement result · Code, indication, résultat de mesure | the labels |
| s2 | p4 to p6 | Each step is a sum you can do · Chaque étape est un calcul à votre portée | the two sums |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the labels appear left to right, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the sums; held | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the figure, *back*, *next*, the stop's name |
| View (details) | everyone | the stops and their notes; zoom |
| Edit (session only) | everyone; a student's own copy | not specified for the Figure Bench |
| Authoring | authors | the features, their colours, the tour |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 3 steps of §4a |
| The picture | yes | the part being named | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0, with every label and both arrow names hidden (B9).
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Let the room check both sums. This is the system of the last two cards, on a sensor whose 0 to 100 °C fills the converter's range. A full result also states its uncertainty: the lab, next, does that.*
  - FR: *Laissez la salle vérifier les deux calculs. C'est le système des deux cartes précédentes, avec un capteur dont 0 à 100 °C remplit la plage. Un résultat complet donne aussi son incertitude : le labo qui suit le fait.*
- **7e. Explore** (B11; ours): none (a figure).

## 8. Faithfulness (the quality bar)

3102/4096 × 100 = 75.732 → **75.7 °C** ✓. (75.7 − 1.8)/0.996 = 74.197 → **74.2 °C** ✓; unrounded (75.732 − 1.8)/0.996 = 74.229 → 74.2 ✓. 75.7 lies inside the calibrated range (76.5 is indicated at 75 °C) ✓. The true temperature by card 7's curve is 74.25 °C: the result is 0.02 °C low, which is the bend two points leave.

**A1–A8**: A1 ✓ (above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U023's cross-reference check); A5 ✓ (no time axis); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F12 applied and
re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): labels are words under the boxes. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `code-to-result`: a Figure of the course's own SVG, `figures/d2-050-code-to-result.svg` | SVG with named features | the course | to make |
| Stills of every step, EN and FR | PNG | the course | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: features with hidden names and a tour (`reveal: on-tour`, `tour-mode: cumulative`). **Missing**: nothing.

## 13. Stand-in for the lecture

The same SVG with today's tour.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No label or arrow name is readable before the poe closes.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
