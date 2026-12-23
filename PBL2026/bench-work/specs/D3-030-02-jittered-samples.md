# D3-030-02: Uneven spacing looks like noise

```yaml
id: D3-030-02-jittered-samples
card: "Uneven spacing looks like noise"
module: notes/Day03/030-sampling-instants/en.md
bench: Maths (Graph)
library: "jittered-samples (Maths work, new; the engine of sampling-a-sine)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p2`), live there with its slider"
optional_benches: []
real_thing: "a 50 Hz, 1 V sine sampled at 2 kHz by an ideal converter whose sampling instants are each up to J/2 early or late"
minutes: 3.9
card_minutes: 3.9
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F6, D1–D4)
learner_action: poll
predictions: []
seeds: []
key_variable: "the spread of the timing error (J)"
time_scale: "slowed: 40 ms across the stage"
steps: 7
```

The approved picture is this card's sketch (`p2`) on `bench-work/previews/u030-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> A sample interval that varies with whatever else the loop is doing produces an error that is
> indistinguishable from noise.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Maths Bench — a 50 Hz, 1 V sine sampled at fs = 2 kHz, two staircases: at the intended instants,
>          sin(2π·50·n/fs), and at the actual ones, sin(2π·50·(n/fs + J·u(n))), with n = floor(t·fs) and
>          u(n) = mod(43758.5453·sin(12.9898·n), 1) − 0.5, a fixed pseudo-random offset for each sample; below,
>          their difference with fill. Slider: J, the spread of the timing error (0 → 200 µs). Drive: J = 0 (the
>          staircases coincide), then 50, 100 and 200 µs.
>          Caption: each sample up to half the spread early or late (at 200 µs, 100 µs: the last card's loop); the
>          average rate is held at 2 kHz. A real loop also drifts, as on the first card.
>          Look for: the error looks like noise, but it is largest where the sine is steepest (the zero crossings)
>          and almost nothing at the peaks — its size follows the slope of the signal.
>          Status: needs Maths Bench: the graph `jittered-samples` (deterministic pseudo-random u(n), so every showing is
>          the same)
> ASK      poll (after the statement) — "If you only had the numbers, and not this picture, what would you have
>          called that?"
>          options: noise | a real change in the signal | quantization | a firmware bug
>          depth: understand    practice: analysing data

- **Insight**: A sample taken a little early or late is wrong by the slope of the signal times the lateness, so the error flickers like noise and is largest where the signal is steepest.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the spread is raised in front of the room and the bars grow at the zero crossings while the peaks stay still.
- **Key variable**: the spread of the timing error (J).

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.36 | 177 words ÷ 130 wpm |
| the poll and its tally | 1.00 | estimate, from the brief's module estimate |
| moving through the steps (four settings of J) | 1.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **3.9 / 3.9** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 30`): the Flow is 990 words, 7.6 min; the four cards come to **20.3 min**, about 1.5 min more with the moves between cards: **about 22 of 30 min, some 8 min to spare**. Reported, not trimmed.

## 3. The scene: what is on the bench

**Two graphs on one stage, one slider** (the centrepiece).

- **Upper graph**, 0 to 40 ms, −1 to 1 V: the sine sin(2π·50·t), thin; the *assumed* staircase sin(2π·50·n/f_s), grey and wide; the *actual* staircase sin(2π·50·(n/f_s + J·u(n))), teal and narrow, drawn over it. n = floor(t·f_s), f_s = 2 kHz (80 samples), u(n) = mod(43758.5453·sin(12.9898·n), 1) − 0.5, with `mod` taken as x − floor(x), so that u lies in [−0.5, 0.5). The same u(n) every time: every showing is identical.
- **Lower graph**, same time axis, −30 to +30 mV: *actual minus assumed*, one bar per sample (the upper graph magnified 50 times). From s6, dotted lines at the zero crossings (0, 10, 20, 30, 40 ms).
- **Slider**: *Spread of the timing error (J)*, 0 to 200 µs, step 5, default 0; named stops 0, 50, 100, 200 µs.
- **Readings**: *each sample is early or late by up to* J/2; *largest error* in mV and LSB, with where it falls; *slope × lateness: 2π · 50 Hz · 1 V · J/2*; *at a peak, a sample J/2 off is wrong by …*.
- **Caption** (F5, owner 2026-12-23): *Each sample is up to half the spread early or late; the average rate stays 2 kHz. A real loop also drifts, as on card 1.* · *Chaque échantillon est en avance ou en retard d'au plus la moitié de la dispersion ; la cadence moyenne reste 2 kHz. Une vraie boucle dérive aussi, comme sur la carte 1.*

FR: *dispersion de l'erreur de temps (J), instants supposés, instants réels, réel moins supposé, passages par zéro, erreur la plus grande.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2 `[[demo]]` | A 50 Hz sine, sampled 2,000 times a second · Une sinusoïde de 50 Hz, échantillonnée 2 000 fois par seconde | the sine and the assumed staircase |
| s1 | p3 | With no timing spread, the two coincide · Sans dispersion, les deux coïncident | J = 0: both staircases, one on the other; the lower graph flat |
| s2 | p4, *“50 µs”* | Each sample up to 25 µs off · Chaque échantillon décalé d'au plus 25 µs | J = 50 µs: largest error 7.9 mV, 9.7 LSB |
| s3 | p4, *“then 100”* | Up to 50 µs off · Jusqu'à 50 µs | J = 100 µs: 15.7 mV, 19 LSB (19.5) |
| s4 | p4, *“then 200”* | Up to 100 µs off · Jusqu'à 100 µs | J = 200 µs: 31.4 mV, 39 LSB |
| s5 | p5 `[[ask]]`, p6 `[[pause]]`, p7 | What would you have called that? · Comment auriez-vous appelé cela ? | as s4; the slider locked |
| s6 | p8 | Largest where the sine is steepest · La plus grande là où la sinusoïde est la plus raide | the zero crossings marked; *slope × lateness = 31.4 mV*; *at a peak: 0.49 mV* |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the second staircase draws, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2–s4 | J runs to its stop, 1 s; the bars grow with it | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2, s3, s4 |
| s5 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | the dotted lines arrive, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s6 |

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
- **Locked**: the slider, during the poll (s5).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the largest error, in mV and LSB | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the poll fires at s5, with the picture of s4 held; p7 answers it and s6 turns it. It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): p8, over s6; in Study, done means voted.
- **7d. Teacher tip** (B20; ours):
  - EN: *J is the whole spread: at 200 µs no sample is more than 100 µs off. That 100 µs is card 4's loop, and its 31 mV is the tallest bar here. The plot holds the average rate; card 1's loop also drifts, which this graph leaves out.*
  - FR: *J est la dispersion totale : à 200 µs, aucun échantillon n'est décalé de plus de 100 µs. Ces 100 µs sont la boucle de la carte 4, et ses 31 mV sont la plus haute barre ici. Le graphe garde la cadence moyenne ; la boucle de la carte 1 dérive aussi, ce que ce graphe laisse de côté.*
- **7e. Explore** (B11): the slider, after s6.

## 8. Faithfulness (the quality bar)

Recomputed in Node over the 80 samples shown (n = 0 to 79), with u(0) = −0.5 exactly (sin 0 = 0):

| J | each sample off by up to | largest error | in LSB (0.806 mV) | where | bound 2π·50·1·J/2 | error, RMS | at a peak (1 − cos) |
|---|---|---|---|---|---|---|---|
| 50 µs | 25 µs | 7.854 mV | 9.75 | n = 0, t = 0 | 7.854 mV | 3.28 mV | 30.8 µV |
| 100 µs | 50 µs | 15.707 mV | 19.50 | n = 0 | 15.708 mV | 6.57 mV | 123 µV |
| 200 µs | 100 µs | 31.411 mV | 38.99 | n = 0 | 31.416 mV | 13.17 mV | 493 µV |

At J = 200 µs the other tall bars are at 0.5, 1, 18, 18.5, 20.5, 30.5, 31.5 and 39.5 ms (23.7 to 28.2 mV), all within 2 ms of a zero crossing; the samples at 5, 15, 25 and 35 ms (the peaks) are off by 0.4, 0.5, 0.1 and 0.0 mV ✓ (*“almost nothing at the peaks”*). The largest shift, 100 µs, is a fifth of the 500 µs interval, so the samples keep their order. 19.50 LSB is shown as 19.5.

**Sources**: computed; the course's converter is `course-accuracy.md` §3.

- [x] **Simplification, and what the room is told** (F5): each sample is moved about its own instant and the average rate is held; the caption says so. Ideal samples: no width, no quantization.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models: 12 bits on 3.3 V, 0.806 mV per LSB); A3 ✓; A4 ✓ (U030's cross-reference check: D3·020's hand-off, the 13:20 break, S17, D2·040, S73); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F5 applied 2026-12-23: the Flow unchanged, the caption and the tip say what is modelled); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN.* Left out and said on the stage: the drift of a real loop (card 1).

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s4 and of s6.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the graph work `jittered-samples`: two graphs, one slider, seven steps | Maths work | the Benches lane, from §3 | asked by crossing 2895 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Asked already** (crossing 2889, for `sampling-a-sine`): `floor` in a curve with upright steps; two graphs on one stage with a shared slider; a slider with named stops. **New here**: `sin` of a large argument and a fractional part (x − floor(x)) in an authored curve, evaluated in double precision so that u(n) is the same on every device; a bar per sample in the lower graph; a reading that is the largest value over the samples shown (or authored values for the four stops, §8).

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p2`), live there with its slider. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open. F5 (owner, 2026-12-23): the Flow is unchanged; the caption and the teacher tip state the model. D2: a Maths Bench work, not Plot.

## 15. Acceptance: how we know it is built right

- At J = 0 the two staircases coincide and the lower graph is flat.
- At the stops the largest error reads 7.9, 15.7 and 31.4 mV (9.7, 19.5 and 39 LSB), at t = 0.
- u(n) gives the same bars on every device and in every showing.
- The caption of §3 is on the stage from s1.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
