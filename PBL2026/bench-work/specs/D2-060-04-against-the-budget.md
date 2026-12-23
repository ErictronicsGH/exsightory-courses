# D2-060-04: Checking against the Day 1 budget

```yaml
id: D2-060-04-against-the-budget
card: "Checking against the Day 1 budget"
module: notes/Day02/060-dc-lab/en.md
bench: Maths (Graph)
library: "dc-budget (Maths work)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`draw4`)"
optional_benches: []
real_thing: "card 1's chain and its five tolerances"
minutes: 3.6
card_minutes: 3.6
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F11, D1–D4)
learner_action: "predict–observe–explain"
predictions: []
seeds: [S5]
key_variable: "how the five tolerances are combined: lined up, or as a root-sum-of-squares"
time_scale: "none (states, not a process in time)"
steps: 6
```

The approved picture is this card's sketch (`draw4`) on `bench-work/previews/u024-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> The final error should land inside an uncertainty window computed for this chain, the way Day 1 ·
> 020 computed one. Ideal against non-ideal, the gap between what the datasheet says and what the
> firmware reports is the lesson.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench: Graph — a budget for this chain, built by D1·020's method, as two bands round 1.000 A: worst case ±4.6 % (1 + 1 + 1 +
>          0.5 + 1 % plus one count) and RSS ±2.1 %; then the uncalibrated row 5 (+3.4 %), the calibrated
>          reading (−0.04 %) and the reading after post-calibration drift (+0.5 %) as points.
>          Drive: bands → row 5 → calibrated → drifted. Look for: the uncalibrated number landing between the
>          two bands.
>          Note: D1·020's own example was another chain (±3.0 %, ±1.58 %); its method is used here, not its window.
>          Status: needs Maths Bench: Graph work `dc-budget`
> ASK      poe (before the comparison) — "Stack this chain's five tolerances the Day 1 way, worst case and RSS.
>          Will the uncalibrated final error land inside your window?"
>          options: Inside the RSS band | Inside the worst-case band, outside RSS | Outside both
>          answer: Inside the worst-case band, outside RSS
>          reveal: row 5 plotted against the bands
>          explain: Four of the five errors were injected at full size and in the same direction, which is the
>          case the worst-case band is built for and the case RSS treats as unlikely.
>          depth: understand    practice: analysing data
> HARVEST  S5 — "On Day 1 you built an uncertainty budget and I asked you to keep it, and how you built it. Here
>          the method is doing its job: the number we earned either lands inside it, or tells us which assumption did not hold."

- **Insight**: a window is only as good as its assumption: errors pushed the same way belong to the worst case, not to the RSS.
- **Kind of knowledge**: *a relation between quantities*: three readings against two bands on one axis (B17).
- **Why this bench, and why not a still**: the bands stand first, empty; where the reading lands is the answer to the question.
- **Key variable**: how the five tolerances are combined: lined up, or as a root-sum-of-squares.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 1.56 | 203 words ÷ 130 wpm |
| the room stacks five tolerances, then the poe's tally | 2.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **3.6 / 3.6** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 25`): the Flow is 1,092 words, 8.4 min; the five cards come to **19.8 min**, about 3 min more with the changes of bench
(the brief's estimate): inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

One horizontal axis: *error of the reading, % of 1.000 A* · *erreur de la lecture, % de 1.000 A*, −5 to +5.

| Part (id) | What it is |
|---|---|
| `tolerances` | the list to stack: shunt 1 % · leads 1 % · offset 1 % · settling 0.5 % · reference 1 % · one count 0.08 % |
| `worst` | the band ±4.58 %, labelled *worst case ± 4.6 %* · *pire cas* |
| `rss` | the band ±2.06 %, inside it, labelled *RSS ± 2.1 %* · *somme quadratique (RSS)* |
| `true` | a dashed line at 0, *1.000 A* |
| `row-5`, `calibrated`, `drifted` | three points, at +3.4, −0.04 and +0.5 % |

**Colour**: the wide band azure, the narrow one violet, each named on it; the points differ by name and height. **Framing**: one.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 *"On Day 1 (020)…"*, p2 `[[ask]]`, `[[pause]]` | Five tolerances and one count: stack them · Cinq tolérances et un pas : combinez-les | the list; no band, no point |
| s1 | p4 `[[demo]]` *"Worst case…"* | All lined up: ± 4.6 % · Toutes dans le même sens : ± 4.6 % | ± 4.6 % |
| s2 | p4 *"Root-sum-of-squares…"* | Independent and random: ± 2.1 % · Indépendantes et aléatoires : ± 2.1 % | ± 2.1 % |
| s3 | p5 `[[reveal]]` | Uncalibrated, + 3.4 %: between the two · Non étalonnée, + 3.4 % : entre les deux | +3.4 % |
| s4 | p6 *"The calibrated reading…"* | Calibrated, − 0.04 %: well inside both · Étalonnée, − 0.04 % : bien à l'intérieur des deux | −0.04 % |
| s5 | p6 *"The reading after the drift…"*, p7 | After the drift, + 0.5 %: inside, and we know why · Après la dérive, + 0.5 % : à l'intérieur, et on sait pourquoi | +0.5 % |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the list's words | hold | lands whole | s0 |
| s1 | the wide band opens from 0, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the narrow band opens inside it, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the point lands | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the point lands | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the point lands; held | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the graph with its step's title, *back*, *next*, *full screen* |
| View (details) | everyone | the steps; the tracer |
| Edit (session only) | everyone; a student's own copy | the window; nothing is saved to the course |
| Authoring | authors | the Graph's own authoring |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the last reading's error | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0, before any band or point (B9). The bands (s1, s2) are the room's own sums checked; s3 is the reveal.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Someone will bring Day 1's ± 3.0 % and ± 1.58 %: that was another chain, and + 3.4 % falls outside both. Budgets do not travel; the method does. Four errors here were pushed the same way on purpose, which RSS calls unlikely.*
  - FR: *Quelqu'un reprendra les ± 3.0 % et ± 1.58 % du premier jour : c'était une autre chaîne, et + 3.4 % sort des deux. Un budget ne se transporte pas ; la méthode, si. Quatre erreurs ont été poussées exprès dans le même sens, ce que la RSS juge peu probable.*
- **7e. Explore** (B11): none (the sums are the work).

## 8. Faithfulness (the quality bar)

Worst case: 1 + 1 + 1 + 0.5 + 1 + 0.0806 = **4.58 %** ✓. RSS: √(1 + 1 + 1 + 0.25 + 1 + 0.0065) = √4.2565 = **2.06 %** ✓. One count is 0.80566 mA, 0.0806 % of 1 A ✓.
Readings: +3.447 % (the Flow's *"+3.4 %"* ✓), −0.039 %, +0.511 % ✓. Day 1's own example: ±3.0 % and ±1.58 %, a different chain (F2).

- [x] Plot rows: one axis, named, with its unit; every point computed by card 3's program; the bands from the list on the stage.
- [x] The bands are symmetric; the errors injected are not, and the card says why.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the course's models: truncating converter, 3.3 V, 12 bits; R_on 1 kΩ, C_s 10 pF); A3 ✓; A4 ✓ (U024's cross-reference check);
A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F11 applied and re-checked 2026-12-22); A8 ✓.

## 9. Faults and non-ideal behaviour

None. s3 is what the worst case is for.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the bands and points carry their names and values. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s5 with the list and the two sums.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `dc-budget` (Maths work) | `.benchmaths` | the Benches lane, from this spec | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: a window, reference lines, authored points, a note, steps with `stage` and `say`. **Asked already** (2789, Maths' unit MTH19c, not started): words on an authored point (M6). A Maths work in a course card at a named step (M1) is Core's and Studio's.

**New here**: a shaded, labelled band between two values of the axis, that can sit inside another; an axis read alone, with no quantity on y.

**Benches answered 2804 on 2026-12-22**: both bands are possible today, as curves `x^2 <= 4.58^2` and `x^2 <= 2.06^2`; the readings only as named uprights, whose
words overlap. Dots with words (M6) and an axis read alone join MTH19c. Benches' advice, taken: **the stills stay the stand-in**.

## 13. Stand-in for the lecture

The still of each step from the brief page. Nothing is computed live in this card, so little is lost.

## 14. Findings for the owner

**F12, open**: the heading still says *"the Day 1 budget"*; since F2 the card uses Day 1's method on this chain's own tolerances. Recommended: *"Checking against an uncertainty budget"*. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No band shows at s0, and no point before s3.
- +3.4 % is drawn between ±2.06 and ±4.58 %.
- Day 1's ±3.0 and ±1.58 % appear nowhere on the stage.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
