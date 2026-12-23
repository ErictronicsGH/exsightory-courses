# D3-020-05: The Nyquist limit

```yaml
id: D3-020-05-nyquist-limit
card: "The Nyquist limit"
module: notes/Day03/020-ac-conditioning-and-aliasing/en.md
bench: Maths (Graph)
library: "sampling-a-sine (as card 3), its Nyquist steps"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p5`), live there with its controls"
optional_benches: []
real_thing: "a 5 kHz component against the limit of an ideal converter"
minutes: 2.9
card_minutes: 2.9
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D4)
learner_action: flash
predictions: []
seeds: []
key_variable: "the sampling rate"
time_scale: "slowed: 0.8 ms on the small graph"
steps: 5
```

The approved picture is this card's sketch (`p5`) on `bench-work/previews/u029-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The Nyquist frequency is half the sampling frequency. The sampling frequency must be greater than
> twice the highest frequency we want to preserve, and in practice we sample above that, with margin.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — f_N = f_s / 2 on a frequency scale, with f_s as the slider and the worked example 10 kHz → 5 kHz; beside
>          it, 5 kHz sampled at exactly 10 kHz, on the peaks and on the zero crossings; one assumption with its "breaks when": "a component at exactly f_N is represented" — breaks when the samples fall on its
>          zero crossings (two cards back, 0 V → 0 V). Drive: the worked example, then slide f_s.
>          Look for: the strict inequality, f_s > 2·f_max, and the margin practical systems add above it.
>          Status: needs Maths Bench: the graph `sampling-a-sine`, its Nyquist steps
> ASK      flash (after the statement) — "To preserve a 5 kHz component, the sampling frequency must be…"
>          options: at least 5 kHz | greater than 10 kHz | exactly 10 kHz | greater than 2.5 kHz
>          answer: greater than 10 kHz
>          explain: the sample rate has to exceed twice the highest frequency kept; at exactly 10 kHz a 5 kHz
>                   component sits on the Nyquist frequency, where its sampled amplitude depends on where the
>                   samples fall.
>          depth: use    practice: computational thinking

- **Insight**: Half the sampling rate is a limit to stay below, not a frequency you can keep.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the limit slides past a fixed signal, and at the limit the signal can vanish.
- **Key variable**: the sampling rate.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.35 | 176 words ÷ 130 wpm |
| the flash: answer, tally | 1.00 | estimate, from the brief's module estimate |
| moving through the steps | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **2.9 / 2.9** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 45`): the Flow is 2,503 words, 19.3 min; the ten cards come to **41.3 min**, about 3 min more with the moves between cards: **44.3 of 45 min, with no real slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**Left**: a frequency scale, 0 to 30 kHz, shaded from 0 to *f_N = f_s / 2*, with an **open** circle at its end (*not included*) and the 5 kHz signal marked. Slider: *Sampling rate (f_s)* 2 to 30 kHz, 10. Readings: *f_N = f_s / 2 = …*; *the 5 kHz signal is* below · exactly on · above the limit. **Right**: 5 kHz sampled at exactly 10 kHz, on the peaks and on the zero crossings. Assumption: *A component must be below f_N.* Breaks when: *it sits exactly on f_N: the samples can all fall on zero crossings.* FR: *limite de Nyquist, non comprise, au-dessous, exactement sur la limite, au-dessus.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 `[[ask]]`, p2 `[[pause]]` | How fast should we sample? · À quelle cadence échantillonner ? | the scale with the 5 kHz mark; no limit, no numbers |
| s1 | p3, p4 | More than twice 5 kHz · Plus de deux fois 5 kHz | 5 kHz × 2 = 10 kHz |
| s2 | p5, p6, p7 | The limit: f_N = f_s / 2 · La limite : f_N = f_s / 2 | f_s = 10 kHz: the shaded range to 5 kHz, its open end |
| s3 | p8, p9 | Three frequencies, three names · Trois fréquences, trois noms | f_s, f_N and the signal named on the scale |
| s4 | p10 | Exactly at the limit is not enough: leave a margin · Juste à la limite ne suffit pas : gardez une marge | the right graph: on the peaks, then on the zero crossings; then f_s = 12 kHz, 5 kHz inside |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the range grows to its end, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the samples slide to the zero crossings, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |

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
- **Locked**: nothing beyond §7a.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 5 steps of §4a |
| The picture | yes | the key reading of §3, where there is one | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: After the statement: it fires at the end of s4. s0’s spoken question is the Flow’s own and is not tallied. It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's own explain or items, over the answer; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *The flash comes after the statement, once p10 is said. “Greater than twice” is necessary for the signal we keep; card 8 deals with everything else that arrives.*
  - FR: *Le quiz vient après l’énoncé, une fois p10 dit. « Plus de deux fois » est nécessaire pour le signal que l’on garde ; la carte 8 s’occupe de tout ce qui arrive d’autre.*
- **7e. Explore** (B11): the slider, after the flash

## 8. Faithfulness (the quality bar)

10/2 = 5 ✓; sin(2π·5·n/10) = sin(πn) = 0 for every n; with a 90° phase, ±1 ✓; 12/2 = 6 > 5 ✓.

**Sources**: the sampling theorem and the Butterworth response are textbook results, recomputed here; the course’s converter (12 bits, 3.3 V, truncating, 0.806 mV per LSB) is `course-accuracy.md` §3. 

- [x] **Simplification, and what the room is told**: One pure component, ideal samples.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U029's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

The assumption’s *breaks when*, at s4.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step, and of the step that asks.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| step set of `sampling-a-sine`, with the frequency scale | sampling-a-sine | the Benches lane, from §3 | asked by crossing 2889 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Asked**: a number line with a shaded range and an open end; two graphs on one stage; an assumption with its *breaks when*.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p5`), live there with its controls. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- The end of the range is open, and *not included* is written beside it.
- Nothing says that 5 kHz can be represented at 10 kHz.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
