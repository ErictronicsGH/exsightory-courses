# D3-020-06: Below the Nyquist limit

```yaml
id: D3-020-06-alias-sandbox
card: "Below the Nyquist limit"
module: notes/Day03/020-ac-conditioning-and-aliasing/en.md
bench: Maths (Graph)
library: "sampling-a-sine (as card 3), its alias steps, with alias-fold (Maths work, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p6`, `p6b`), live there with its controls"
optional_benches: []
real_thing: "a 5 kHz sine sampled by an ideal converter"
minutes: 4.6
card_minutes: 4.6
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D4)
learner_action: poe
predictions: [s1]
seeds: []
key_variable: "the sampling rate"
time_scale: "slowed: 2 ms across the stage"
steps: 6
```

The approved picture is this card's sketch (`p6`, `p6b`) on `bench-work/previews/u029-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> At 6 kHz sampling the Nyquist frequency is 3 kHz, so a 5 kHz signal is above it. It can appear as a
> 1 kHz component: 6 kHz − 5 kHz = 1 kHz. Sampling has created an ambiguity, not a new signal.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Maths Bench — a true sine sin(2π·f·t) (thin), its sampled-and-held staircase sin(2π·f·floor(t·fs)/fs),
>          and a dashed alias curve sin(2π·(f − fs·round(f/fs))·t), which passes through every sample. Sliders:
>          f (0 → 15 kHz, default 5 kHz) and fs (1 → 50 kHz, default 50 kHz); x from 0 to 2 ms; animate on f,
>          0 → 12 kHz, bounce. Below it, a second plot: the apparent frequency against the true one,
>          y = abs(x − fs·round(x/fs)), with fs as the slider and markers at fs/2 and fs — the fold.
>          Drive: the dashed curve on throughout; fs = 50 kHz, then 12, 10 (every sample on a zero crossing: a flat line),
>          8 and 6 kHz; read the dashed curve's period (1 ms); press animate at fs = 6 kHz — the apparent frequency climbs to
>          3 kHz and falls back to 0 at 6 kHz; read 5 kHz → 1 kHz on the second plot.
>          Look for: with fs above 10 kHz the dashed curve lies on the true sine, even at 12 kHz, where the steps look nothing
>          like it; below 10 kHz it leaves it, and still passes through every sample: a slower sine, just as smooth and
>          just as believable.
>          Status: needs Maths Bench: the graphs `sampling-a-sine` and `alias-fold`
> ASK      poe (before the statement) — "We sample our 5 kHz signal at 6 kHz. What frequency does the sampled data
>          show?"
>          options: 5 kHz | 6 kHz | 1 kHz | 11 kHz | none — it is lost      answer: 1 kHz
>          reveal: drag fs down to 6 kHz; the dashed 1 kHz curve threads every step of the staircase
>          explain: between samples a 5 kHz signal advances 5/6 of a cycle, which the samples cannot tell from
>                   slipping back 1/6 of a cycle, and that is what a 1 kHz sine does at 6 kHz.
>          depth: understand    practice: analysing data

- **Insight**: Below twice the signal’s frequency, a slower sine passes through every sample just as well, and it is the one the data shows.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the dashed sine lies on the true one until the limit is crossed, then leaves it, while still meeting every sample.
- **Key variable**: the sampling rate.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.12 | 146 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 2.00 | estimate, from the brief's module estimate |
| moving through the steps | 1.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.6 / 4.6** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 45`): the Flow is 2,503 words, 19.3 min; the ten cards come to **41.3 min**, about 3 min more with the moves between cards: **44.3 of 45 min, with no real slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

The module’s **centrepiece**. **`sampling-a-sine`**: *sin(2π·f·t)* thin, samples and staircase, and the dashed curve *sin(2π·(f − f_s·round(f/f_s))·t)*, over 2 ms. Sliders **side by side**: *Signal frequency (f)* 0 to 15 kHz, 5; *Sampling rate (f_s)* 1 to 50 kHz, 50. Readings: *Nyquist limit*, *the samples show*, *period of the dashed sine*. **`alias-fold`** below: *|x − f_s·round(x/f_s)|* against the true frequency, 0 to 15 kHz, marks at f_s/2 and f_s, a point at f. FR: *les échantillons montrent, période de la sinusoïde en tirets, fréquence vraie, fréquence apparente.*

| f_s | Limit | 5 kHz shows as | The dashed curve |
|---|---|---|---|
| 50 kHz | 25 kHz | 5 kHz | on the sine |
| 12 kHz | 6 kHz | 5 kHz | on the sine; the steps look nothing like it |
| 10 kHz | 5 kHz | depends on the phase; here a flat 0 | not drawn |
| 8 kHz | 4 kHz | 3 kHz | has left it |
| 6 kHz | 3 kHz | **1 kHz**, period 1 ms | has left it |

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2, p3 | At 6 kHz the limit is 3 kHz, and the signal is above it · À 6 kHz, la limite est 3 kHz, et le signal est au-dessus | the 5 kHz sine only; *limit 3 kHz* |
| s1 | p4 `[[ask]]`, p5 `[[pause]]` | What frequency will the samples show? · Quelle fréquence les échantillons montreront-ils ? | as s0; sliders locked |
| s2 | p6 `[[demo]]` | 50 kHz: the dashed sine lies on the true one · 50 kHz : la sinusoïde en tirets est sur la vraie | f_s = 50 kHz, dashed curve on |
| s3 | p6, going down | 12 kHz: rough steps, and still the right sine · 12 kHz : des marches grossières, et toujours la bonne sinusoïde | f_s = 12, then 10 (a flat line, on the limit), then 8 kHz (3 kHz) |
| s4 | p7 `[[reveal]]`, p8 | 6 kHz: the samples show 1 kHz · 6 kHz : les échantillons montrent 1 kHz | f_s = 6 kHz; period 1.00 ms; 6 − 5 = 1 |
| s5 | p9, p10 | The fold: 5 kHz reads as 1 kHz · Le repliement : 5 kHz se lit 1 kHz | `alias-fold` below; the point climbs to 3 kHz and falls to 0 at 6 kHz |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the staircase draws, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | f_s runs down, held at each, 3 s | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | f_s runs 8 → 6 kHz, 1 s | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | f runs 0 → 12 kHz and back to 5, 6 s | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: the sliders, until the prediction is in (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the key reading of §3, where there is one | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: It fires at s1; s2 to s4 are its reveal. It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's own explain or items, over the answer; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *At 12 kHz the steps look wrong and nothing is lost: judge by the dashed curve, not by the steps. The dashed 1 kHz sine starts downwards, because a 5 kHz signal steps back a sixth of a cycle each time. At 10 kHz these samples are all zero; with another phase they would not be.*
  - FR: *À 12 kHz, les marches ont l’air fausses et rien n’est perdu : jugez avec la courbe en tirets, pas avec les marches. La sinusoïde de 1 kHz part vers le bas, car un signal de 5 kHz recule d’un sixième de cycle à chaque fois. À 10 kHz, ces échantillons sont tous nuls ; avec une autre phase, ils ne le seraient pas.*
- **7e. Explore** (B11): both sliders and the fold, after s5

## 8. Faithfulness (the quality bar)

|5 − 6·round(5/6)| = **1 kHz** ✓; at 8: 3 ✓; at 12 and 50: 5 ✓; sin(2π·5n/6) = −sin(2πn/6), checked to 10⁻¹³ over 50 samples ✓; the fold peaks at f_s/2 = 3 kHz and returns to 0 at 6 kHz ✓.

**Sources**: the sampling theorem and the Butterworth response are textbook results, recomputed here; the course’s converter (12 bits, 3.3 V, truncating, 0.806 mV per LSB) is `course-accuracy.md` §3. 

- [x] **Simplification, and what the room is told**: Ideal samples; a single pure sine.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U029's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN.*

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step, and of the step that asks.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the centrepiece step set and `alias-fold` | sampling-a-sine | the Benches lane, from §3 | asked by crossing 2889 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Asked**: as card 3, plus a value that runs through named stops (50, 12, 10, 8, 6), an animated f, and a second graph tied to the same two sliders.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p6`, `p6b`), live there with its controls. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- No 1 kHz, and no dashed curve, shows before s2.
- At 12 kHz nothing says that the steps follow the sine.
- At 10 kHz no dashed curve is drawn.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
