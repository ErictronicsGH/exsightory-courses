```yaml
id: D2-030-04-cost-of-high-impedance
card: "The cost of high impedance"
module: notes/Day02/030-noise/en.md
bench: Maths (the Graph instrument)   # the PLAN's "Equation"; one Graph work per card (owner, 2026-12-22, D2 on the U021 brief)
library: "three-costs: one Maths work (`.benchmaths`, format 1) of three small Graph instruments shown side by side and sharing one source resistance R_s (10 kΩ to 1 MΩ): `loading` (D1·040's V_read = V_s·R_in/(R_in + R_s) into 10 MΩ, as the per cent it reads low), `settling` (D1·070's t_acq = (R_s + R_on)·C_s·ln(2^(N+1)) at 12 bits, 1 kΩ and 10 pF) and `noise` (card 3's v_n = √(4kTRB) over 10 kHz at 300 K); plus `together`, the three as multiples of their 10 kΩ values on one graph, which is the stand-in"
dimensions: 2D
stand_in: "`together`: one Graph instrument, buildable today, with the three costs as times their value at 10 kΩ on one log–log graph and R_s on one slider; the three graphs side by side on one slider do not exist on any bench yet (§12 M10, §13)"
optional_benches: []
real_thing: "a resistive source of 10 kΩ to 1 MΩ (a divider's two resistors in parallel, or a sensor's own resistance) read three ways: by a 10 MΩ meter (D1·040), by the course's switched-capacitor ADC input (R_on 1 kΩ, C_s 10 pF, 12 bits: D1·070), and as a thermal-noise source over 10 kHz at 300 K (card 3)"
minutes: 1.0                      # on the bench: s0 to s3 (§2)
card_minutes: 2.2                 # the whole card, the numeric included (§2)
status: spec-ready                # owner 2026-12-22: every recommended option (§14); the build is asked of Benches by crossing
learner_action: numeric           # the PLAN's ASK
predictions: []
seeds: []                         # none in the PLAN
key_variable: "the source resistance R_s, turned up a hundredfold: the reading falls 91 times further, the settling takes 91 times longer, the noise is 10 times larger"
time_scale: "none (no process in time): two sweeps of R_s (4 s and 6 s), a presenter's move"
steps: 4                          # s0–s3
```

**Written 2026-12-22 (U021)** after the owner's choices on the U021 brief (*"Apply all recommended"*): **F6** (applied: the
Flow's ask now reads *"Given what the equation just showed us, …"*) and **D2** (*one Graph work per card: … card 4 three
graphs sharing R*). The accepted sketch is the brief page's card 4 (`bench-work/previews/u021-preview.html`, `draw4`): three
small graphs in a row on one resistance slider, each with its value and *"× … since 10 kΩ"*. Everything here beyond the
PLAN is marked **Proposal** and listed in §14. What the Maths Bench's Graph offers, as read in source on 2026-12-22, is
set out at the head of `D2-030-03-thermal-noise-floor.md`; the facts that decide this card: **a work shows one instrument
at a time** (a step's `instrument`), **each graph's parameters are its own**, and **the Readings card has no readout of an
expression of the parameters**.

## 1. What the room must understand

- **Statement** (verbatim): *Because the floor is set by resistance, high-impedance nodes are noisy by physics. That is one
  more cost of Day 1's choices.*
- **SHOW** (verbatim from the PLAN): *Equation — the centrepiece Equation with R stepped from 10 kΩ to 1 MΩ, beside D1·040's
  loaded divider and D1·070's settling time, the same R on all three.*
- **Drive** (verbatim): *R × 100 on all three together.*
- **Look for** (verbatim): *one resistor, three costs, all growing with it.*
- **Status** (verbatim): *ready*. It is not: no bench shows three graphs on one slider today (§12).
- **Bench and library.** The **bench** is the Maths Bench (its Graph instrument, Steps, Parameters, play bar). The
  **library** is this card's work, `three-costs` (§3).
- **Insight**: *the megohm I chose on Day 1 is charged three times: the meter or input reads further low, the sampling
  capacitor needs longer, and now the node is noisier, all from the one resistance.*
- **Kind of knowledge**: *a relation between quantities*, three times over, and *a contrast between two states* (10 kΩ,
  1 MΩ). B17 applies (the three side by side, sharing one R_s). B15 applies in a small way: the noise graph alone first,
  then the three together.
- **Why this bench, and why not a still**: the point is that **one** move worsens three things. A slider shared by three
  graphs makes that a single gesture with three results; a still would show two columns of numbers.
- **Key variable**: R_s.

**The three equations are the room's own** (A4: it must recognise what it saw):

| Cost | The equation, as its card wrote it | Where the room met it | Its numbers there |
|---|---|---|---|
| Loading | V_read = V_s·R_in/(R_in + R_s) | D1·040 card 6, *High in, low out* (the PLAN's SHOW); card 5's divider | two 1 MΩ on 10 V under a 10 MΩ handheld read **4.76 V**; the knee *"where R_s reaches about a hundredth of R_in — a 1 % error"* |
| Settling | t_acq = (R_s + R_on) × C_s × ln(2^(N+1)) | D1·070 card 6, *The maximum source impedance* (its Flow); card 2 | R_on 1 kΩ, C_s 10 pF, 12 bits, a 1 µs window: at most **10.1 kΩ**; at 10 kΩ *"Only just"* |
| Noise | v_n = √(4kTRB) | this module, card 3 | 10 kΩ, 300 K, 10 kHz: **1.29 µV**; 1 MΩ: **12.9 µV** |

## 2. Time

The card's Flow is **150 words** in one fence (`wc.mjs` and `para.mjs`, 2026-12-22: p1 29, p2 14, p3 0, p4 31, p5 42, p6 34).
p2 is the numeric's question, counted in the activity: **136 words are spoken outside it = 1.05 min**.

| Beat | Minutes | Source of the number |
|---|---|---|
| p1 *"On Day 1 we met high source impedances…"* (29), with the numeric's card up | 0.22 | 29 ÷ 130 |
| The numeric (before the statement): p2 the question (14), the answer window, the tally (p3 `[[pause]]`) | ≈ 1.0 | the U021 brief's figure for a numeric |
| s0 the noise graph, R_s swept: p4 *"[[reveal]] Noise. Thermal noise grows as the square root…"* (31), the sweep (4 s) | 0.31 | 31 ÷ 130 + 4 s |
| s1, s2 the three side by side, R_s swept: p5 *"[[demo]] Here are the three costs side by side…"* (42), the sweep (6 s) | 0.42 | 42 ÷ 130 + 6 s |
| s3 held: p6 *"So a high-impedance node is noisy by physics…"* (34) | 0.26 | 34 ÷ 130 |
| **Card total / of which on the bench** | **2.2 / 1.0** | 2.21 / 0.99 |

**Module check** (D2·030 `targetMinutes: 35`): the Flow is 1,149 words = 8.8 min; the brief estimated ≈ 24 min for the
module. This card is **2.2 min**; with card 3 (4.5) the two are 6.7 min. Nothing overruns; nothing is trimmed.

## 3. The scene: what is on the bench

**One resistance, named honestly** (A6). The three equations share the **source resistance R_s** (card 3's R). For a
divider it is its two resistors in parallel: D1·040's two 1 MΩ are a 500 kΩ source. The slider is labelled *Source
resistance (R_s)*, and the note says what that is for a divider.

**Units on the bench**: kΩ on every x axis; per cent, µs and µV on the three y axes (the Graph draws numbers in the
alias's unit: prefixed ticks are asked for with card 3, its M3).

**One scale for the three** (memory *visual accuracy: same scale*): every x axis spans the same two decades, 10 to
1 000 kΩ, and every y axis the same 2.60 decades from half its 10 kΩ value's decade up (a factor of 400). A steeper line
is then a faster-growing cost: loading and settling climb almost one decade per decade, noise half a decade per decade.

### 3a. Shared by the three graphs

| Field | Content | Source |
|---|---|---|
| `scale` | `{ x: log, y: log }` | the sketch |
| `window.x` | `[10, 1000]` | the PLAN's 10 kΩ to 1 MΩ |
| `params.r` (the one shared resistance: §12 M10) | `{ value: 10, min: 10, max: 1000, step: 10, unit: "kΩ" }` | steps of 10 kΩ reach 100, 500 and 1 000 exactly |
| `aliases.x`, `aliases.r` | *Source resistance* (kΩ) · FR *Résistance de source* | D1·040's and D1·070's R_s |
| the marker (two dashed curves, as card 3) | `at-r`: `x = r`, label *R_s on the slider* · FR *R_s sur le curseur*; and a level at the cost's value at `r` (below) | card 3's marker (its M5) |
| `play` | `{ kind: sweep, param: r, from: 10, to: 1000, seconds: 6, marks: [100] }` (4 s on `noise` alone at s0) | the Drive |
| `numbers` | `{ places: 2 }` | the sketch's digits |
| `panels.off` | `[table, whatif]` (three graphs in a row have no room for them) | — |

### 3b. The three graphs

| | `loading` | `settling` | `noise` |
|---|---|---|---|
| Title (EN · FR) | *Loading* · *Charge* | *Settling* · *Établissement* | *Noise* · *Bruit* |
| The cost's curve (curve 1) | `low`: `100*x/(x + 10000)` | `settle`: `(x + 1)*0.01*ln(2^13)` | `floor`: `sqrt(4*k*t*x*b/100000)` |
| Its label (the key) | *Reads low by, into a 10 MΩ meter (%)* · FR *Lecture trop basse, sur un appareil de 10 MΩ (%)* | *Time to settle to ½ LSB: 12 bits, full-scale step (µs)* · FR *Temps pour s'établir à ½ LSB : 12 bits, échelon pleine échelle (µs)* | *Thermal noise over 10 kHz at 300 K (µV RMS)* · FR *Bruit thermique sur 10 kHz à 300 K (µV efficaces)* |
| Where it comes from | 1 − V_read/V_s = R_s/(R_in + R_s), R_in = 10 MΩ = 10 000 kΩ, × 100 for per cent | (R_s + R_on)·C_s in µs is (x + 1) kΩ × 10 pF = (x + 1) × 0.01; × ln(2^(N+1)), N = 12 | card 3's expression, unchanged |
| Held parameters | — | — | `k` 1.380649, `t` 300, `b` 10, each `hold: true` |
| The level at `r` (curve 3) | `100*r/(r + 10000)` | `(r + 1)*0.01*ln(2^13)` | `sqrt(4*k*t*r*b/100000)` |
| `aliases.y` | *Reads low by* (%) · FR *Lecture trop basse de* | *Settling time needed* (µs) · FR *Temps d'établissement requis* | *Thermal noise, RMS* (µV) · FR *Bruit thermique, efficace* |
| `window.y` | `[0.05, 20]` | `[0.5, 200]` | `[0.5, 200]` |
| `references` (**Proposal**) | `{ id: one-percent, axis: y, at: 1, label: { en: "1 %: source = input ÷ 100 (D1·040)", fr: "1 % : source = entrée ÷ 100 (D1·040)" } }` | `{ id: window, axis: y, at: 1, label: { en: "the 1 µs window (D1·070)", fr: "la fenêtre de 1 µs (D1·070)" } }` | none |
| `points` (**Proposal**) | `A (500, 4.76)`: D1·040's own divider | none | none |
| At 10 kΩ → at 1 MΩ | **0.10 % → 9.09 %** (× 91) | **0.99 µs → 90.20 µs** (× 91) | **1.29 µV → 12.87 µV** (× 10) |

**The note** (`panels.note`, on each graph; **Proposal**): EN *R_s is the source's own resistance: for a divider, its two
resistors in parallel. Loading: a 10 MΩ meter. Settling: a 1 kΩ switch and 10 pF, 12 bits. Noise: 10 kHz at 300 K. Point A
is Day 1's divider, two 1 MΩ: a 500 kΩ source, 4.76 % low.* · FR *R_s est la résistance propre de la source : pour un
diviseur, ses deux résistances en parallèle. Charge : un appareil de 10 MΩ. Établissement : un interrupteur de 1 kΩ et
10 pF, 12 bits. Bruit : 10 kHz à 300 K. Le point A est le diviseur du jour 1, deux résistances de 1 MΩ : une source de
500 kΩ, 4.76 % trop bas.* (240 and 314 characters; the limit is 400.)

**Each graph's value and "× since 10 kΩ"** (the sketch's two figures under each graph; §12 M2): *reads low by 9.09 %* ·
*× 91.0 since 10 kΩ*; *needs 90.2 µs* · *× 91.0 since 10 kΩ*; *adds 12.9 µV RMS* · *× 10.0 since 10 kΩ*, live under the
slider. FR *lecture trop basse de 9.09 %* · *× 91.0 depuis 10 kΩ*; *il faut 90.2 µs*; *ajoute 12.9 µV efficaces*. Until the
bench has such readouts, each step's `say` carries the two ends (§4a).

**Meet the parts** (B3): s0 is the noise graph alone, the one the room has just used; s1 is the row of three, still, at
10 kΩ, each titled, each with its marker at the left edge.

**Values beside their element** (B14, B16): under each graph its value and its factor; the reference labels at their
right ends; the slider's value at its right.

**Colours and their second channel** (C4): one cost line per graph, so hue carries nothing: each graph is told by its
title, its y axis's name and unit, and its place in the row (loading, settling, noise: the order the Flow says them in).
The markers are dashed; the reference lines neutral, dashed, labelled.

**Key views**: the row of three; *Home* is the bench's Reset (R_s back to 10 kΩ).

### 3c. `together`: the stand-in, and a fourth view in Study

One Graph instrument, buildable today: `window: { x: [10, 1000], y: [0.5, 200] }`, log–log; `aliases.y` *Times its value
at 10 kΩ* · FR *Fois sa valeur à 10 kΩ*; curves `loading-x` `(x/(x + 10000))/(10/10010)` (label *Loading: reads low, into
10 MΩ* · FR *Charge : lecture trop basse, sur 10 MΩ*), `settling-x` `(x + 1)/11` (label *Settling time: 12 bits, 1 kΩ,
10 pF* · FR *Temps d'établissement : 12 bits, 1 kΩ, 10 pF*), `noise-x` `sqrt(x/10)` (label *Thermal noise* · FR *Bruit
thermique*), `at-r` `x = r` dashed; `params.r` and `play` as §3a; `references`: `{ id: x91, axis: y, at: 91, label: { en:
"× 91", fr: "× 91" } }` and `{ id: x10, axis: y, at: 10, label: { en: "× 10", fr: "× 10" } }`. Each curve is its cost
divided by its own value at 10 kΩ (0.0999 %, 0.9912 µs, 1.2872 µV). The loading and settling lines start and end together
(1 and 91.0) and are never more than 0.033 decades apart between (9.91 against 9.18 at 100 kΩ): they read as one line,
which the labels say.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

The card on the wall: the numeric (before the statement) · the Graph work, s0 to s3. The one fence becomes two, no word
changed: p1–p3 after the numeric, p4–p6 after the work (F-c4-4).

| # | id (`stage`) | What is shown | Flow paragraph (first words) | What changes (the step's `say`, EN · FR) | Presenter's control |
|---|---|---|---|---|---|
| — | the numeric | — | p1 *"On Day 1 we met high source impedances…"*, p2 *"[[ask]] Given what the equation just showed us…"*, p3 `[[pause]]` | (§7a) | the activity |
| 0 | `s0-noise-tenfold` (apply) | `noise` alone | p4 *"[[reveal]] Noise. Thermal noise grows as the square root of the resistance…"* | *From a 10 kΩ source to 1 MΩ: 1.29 µV to 12.87 µV, ten times the noise over the same bandwidth.* · *D'une source de 10 kΩ à 1 MΩ : de 1.29 µV à 12.87 µV, dix fois le bruit sur la même bande passante.* | Play (R_s 10 → 1 000, 4 s) |
| 1 | `s1-side-by-side` (formalise) | the row of three, R_s back at 10 kΩ | p5 *"[[demo]] Here are the three costs side by side, all driven by the same resistor…"* | *At 10 kΩ: a 10 MΩ meter reads 0.10 % low, the sampling capacitor needs 0.99 µs, the noise is 1.29 µV.* · *À 10 kΩ : un appareil de 10 MΩ lit 0.10 % trop bas, le condensateur d'échantillonnage demande 0.99 µs, le bruit vaut 1.29 µV.* | Next |
| 2 | `s2-hundredfold` (apply) | the row of three, R_s swept | p5 *"Turn R up a hundredfold and all three get worse together."* | *At 1 MΩ: 9.09 % low, 90.20 µs, 12.87 µV. Loading and settling are 91 times worse; noise is 10 times worse.* · *À 1 MΩ : 9.09 % trop bas, 90.20 µs, 12.87 µV. Charge et établissement sont 91 fois pires ; le bruit, 10 fois.* | Play (R_s 10 → 1 000, 6 s, pausing at 100) |
| 3 | `s3-pay-three-times` (reflect) | the row of three, held at 1 MΩ | p6 *"So a high-impedance node is noisy by physics…"* | *One resistance, three costs: loading, acquisition time, noise.* · *Une résistance, trois coûts : charge, temps d'acquisition, bruit.* | held |

### 4b. Motion, cues and stills

| # | Motion | Movers (≤ 2) | Cue and its second channel | Hold | Reduced motion (C3) | Still |
|---|---|---|---|---|---|---|
| 0 | the sweep on `noise`: the upright crosses two decades, the level rises one, 4 s | 2, linked | the dashed marker; the `say`'s two values | hold at 1 MΩ | lands at 1 MΩ | s0 |
| 1 | none (two graphs arrive beside the first; R_s returns to 10 kΩ) | 0 | three titles; three markers at the left edge | hold | same | s1 |
| 2 | the sweep on all three at once, 6 s, pausing at 100 kΩ (0.99 %, 9.10 µs, 4.07 µV) | three markers driven by one parameter: one linked motion (B7: the reason for three is the card's point) | each level rising, two steeply and one half as fast; the three factors | hold at 1 MΩ | lands at 1 MΩ; the `say` gives the three ends | s2 |
| 3 | none | 0 | the laser along the three levels | hold | same | (s2's) |

Three stills, EN and FR. At the pause the loading graph's level sits on its *1 %* line (0.99 % at 100 kΩ): D1·040's knee,
seen again.

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): on the wall the presenter (the step and the play bar's state drawn flat; the wall following the
slider is MTH12, planned). In Study Mode and Scope the learner.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the row of three at 10 kΩ; no controls |
| View (details) | everyone | Steps; one slider, *Source resistance (R_s)*, 10 to 1 000 kΩ in steps of 10 (default 10), free from s1 (`may: [r]`); Play / Pause; the tracer on the graph under the pointer; Reset |
| Edit (session only) | everyone; a student's own copy | the bench's own (functions typed in place, Undo); the three graphs' curves locked (`locks: [window, curves]`) |
| Authoring | authors | the work's desks |

- **The presenter's strip** (B20): each step's `say`, the teacher tip (§7d); keys: Next / Back, Space for Play.
- **Study and Scope**: the slider free after s0; `together` as a fourth view (**Proposal**, §7e).
- **Phone** (C6): the three graphs stacked, one per row, the slider under the hand and fixed while they scroll; at 320 px
  each graph is ≈ 280 px wide, 140 px a decade.
- **Locked for this card**: the work opens only after the numeric is answered (B9); at s0 the slider is held until the
  sweep has played (`may: []`).

## 6. The frame

| Tile / panel | Used? | Selected item | List / contents |
|---|---|---|---|
| Steps and the step card | yes | *Step n of 4 · {stage}* | the four `say` sentences |
| Parameters | yes | *Source resistance (R_s)*, its value | one slider |
| Readings | yes | each graph's value and its factor since 10 kΩ (§12 M2) | the key: each cost's label |
| Table, What if | off | — | — |
| Play bar | yes (s0, s2) | — | the sweep of R_s |
| The author's note | yes | — | §3b's note |
| Ink (laser) | yes (s3) | — | the presenter's |

Title of the work: *Three costs of one resistance* · FR *Trois coûts d'une seule résistance*.

## 7. Thinking, not watching

- **7a. The PLAN's ASK** (verbatim): *numeric (before the statement) — "A 1 MΩ source instead of 10 kΩ, same bandwidth. How
  many times more thermal noise?" · answer: 10 ± 0 · reveal: the R dial stepped from 10 kΩ to 1 MΩ · explain: Noise
  voltage goes as √R and √(1 MΩ / 10 kΩ) = 10, so the high-impedance node pays in loading, in settling time and now in
  noise. · depth: use · practice: computational thinking.* It fires at p2, **before the statement** and before the work
  appears; **s0 reveals it** (the noise graph's sweep), s2 shows the explain's three costs.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal**: the explain. In Study, done means the numeric answered and R_s moved on the row of three.
- **7d. Teacher tip** (**Proposal**; presenter only): *Expect "the megohm divider costs three times the same" (the three
  do not grow alike: loading and settling 91 times, noise 10) and "use a higher-impedance meter and the cost is gone"
  (that removes the loading only). Ask: which of the three would a buffer remove? (Loading and settling, as D1·040 and
  D1·070 showed; the resistor's noise stays, and the buffer adds its own.) Numbers to have ready: the loading figures
  are for a 10 MΩ meter; an ADC input's own loading is the settling cost. At 1 MΩ the capacitor needs 90 µs, and in the
  course's 1 µs window it would cover under a tenth of a full-scale step (3,707 codes short of 4,096). A capacitor across
  the input helps the settling and narrows the noise bandwidth, at the price of the source's own speed.*
- **7e. Explore** (**Proposal**; Study, after s3): (1) *Find the R_s at which the meter reads 1 % low. What is it as a
  fraction of 10 MΩ?* (≈ 100 kΩ: a hundredth); (2) *Find the largest R_s that still settles inside 1 µs.* (10 kΩ; exactly
  10.1 kΩ, D1·070's answer); (3) on `together`: *two of the three lines are almost one. Which, and why?* (both go as R_s
  itself; noise goes as its square root).

## 8. Faithfulness (the quality bar)

**Arithmetic** (Node, 2026-12-22; `calc.mjs` and `calc2.mjs` in the session scratchpad):

- **Loading** (D1·040 card 6's equation, R_in = 10 MΩ): reads low by R_s/(R_in + R_s). 10 kΩ: 10⁴/1.001 × 10⁷ = **0.0999 %**
  (V_read/V_s = 0.99900); 100 kΩ: **0.990 %**; 500 kΩ: **4.762 %** (0.95238); 1 MΩ: 10⁶/1.1 × 10⁷ = **9.091 %** (0.90909).
  Factor 9.0909/0.0999 = **91.0**. The bench's `100*x/(x + 10000)` at x = 10, 100, 500, 1 000: 0.0999, 0.9901, 4.7619,
  9.0909 ✓.
- **Against D1·040's own numbers** (A4): card 5's divider, two 1 MΩ on 10 V under a 10 MΩ meter: 1 MΩ ∥ 10 MΩ = 909.09 kΩ,
  10 V × 909.09/1 909.09 = **4.7619 V** (*"4.76 V"* ✓). As a source it is 5 V behind 500 kΩ: 5 × 10/10.5 = 4.7619 V, the
  same reading, **4.76 % low**: point A (500, 4.76) is that divider ✓. Card 6's Look for, *"the knee where R_s reaches
  about a hundredth of R_in — a 1 % error"*: exactly 1 % at R_s = R_in/99 = **101.0 kΩ**; at 100 kΩ 0.990 % ✓ (the `1 %`
  line and the pause at 100 kΩ).
- **Settling** (D1·070 card 6's equation; the course's model: R_on 1 kΩ, C_s 10 pF, ½ LSB of 12 bits after a
  **full-scale** step): ln(2¹³) = 13 ln 2 = **9.01091** time constants. 10 kΩ: 11 kΩ × 10 pF × 9.01091 = 110 ns × 9.01091 =
  **0.9912 µs**; 100 kΩ: 101 × 0.01 × 9.01091 = **9.101 µs**; 1 MΩ: 1 001 × 0.01 × 9.01091 = **90.20 µs**. Factor
  1 001/11 = **91.0**. The bench's `(x + 1)*0.01*ln(2^13)` gives the same ✓.
- **Against D1·070's own numbers** (A4): card 6, the largest source for a 1 µs window: 1 µs ÷ 9.01091 ÷ 10 pF − 1 kΩ =
  **10.098 kΩ** (*"10.1 kΩ"* ✓): the settling line crosses the `1 µs window` level there. Card 2: at 10 kΩ, τ = 110 ns and
  the window *"holds about nine of them"* (9.09 against the 9.01 needed), *"Only just"* ✓ (0.46 LSB left of a full-scale
  step). At 1 MΩ after 1 µs: 4 096 × e^(−1/10.01) = **3,707 codes short** (the tip).
- **Noise** (card 3; k = 1.380649 × 10⁻²³ J/K, 300 K, 10 kHz): 10 kΩ **1.2872 µV**, 100 kΩ **4.0704 µV**, 1 MΩ **12.872 µV**;
  factor √100 = **10** exactly ✓ (the numeric's *10 ± 0*; the Flow's *"ten times the noise voltage over the same
  bandwidth"* ✓, and at the same temperature).
- **The Flow's "all three get worse together"** ✓: × 91.0, × 91.0, × 10. The two 91s are the same number, not a
  coincidence of rounding: 100 × 10 010/11 000 = 1 001/11.
- **The windows**: each y axis spans log₁₀(20/0.05) = log₁₀(200/0.5) = **2.602 decades**; every value drawn lies inside
  (0.0999 to 9.09 %; 0.99 to 90.2 µs; 1.29 to 12.87 µV); both reference levels are inside (1 % and 1 µs).
- **`together`**: at 100 kΩ loading 0.99010/0.09990 = 9.911, settling 101/11 = 9.182, noise √10 = 3.162; at 1 MΩ 91.0,
  91.0, 10.0; the first two 0.033 decades apart at most.
- **Standing current** (for F-c4-1): on 3.3 V, two 1 MΩ draw 3.3/2 MΩ = **1.65 µA**; two 10 kΩ draw **165 µA**.

**Section D: Equation and Plot rows**
- [x] Symbols as their own cards': V_read, V_s, R_in, R_s (D1·040); t_acq, R_on, C_s, N (D1·070); v_n, k, T, R, B (card 3),
  with R = R_s said in the note; units carried (kΩ; %, µs, µV).
- [x] Every value recomputed above to the digits shown.
- [x] Slider range real: 10 kΩ to 1 MΩ, the PLAN's; the meter (10 MΩ), the input (1 kΩ, 10 pF, 12 bits) and the noise
  bandwidth (10 kHz, 300 K) are the course's own.
- [x] Each expression is its card's physics, rearranged only as stated in §3b; no artefact (smooth curves on log axes).
- [x] One worked value at a stated point: R_s = 500 kΩ → 4.76 % low (D1·040's divider).

**A1–A8** (on the owner's current text, and on this spec):
- **A1** ✓ 10 ± 0; √(1 MΩ/10 kΩ) = 10. **A2** ✓ the settling rule is the full-scale one, (N + 1)·ln 2, as the course's
  model and D1·070 card 6 state; the input is the course's (1 kΩ, 10 pF).
- **A3** ✓ at 10 kΩ the settling is 0.99 µs, just inside the 1 µs window, as D1·070 says; at the knee the loading is
  0.99 %, not yet 1 %.
- **A4** ✓ *"in loading (040) and in acquisition time (070)"*: both cards exist and their numbers are above; *"the loaded
  divider from 040"* is on the graph as point A; *"the noise from the last card"* is card 3's expression unchanged; F6
  applied (*"the equation"*).
- **A5** ✓ the three mechanisms; a divider's source resistance is its two resistors in parallel, said on the bench, so
  *"the same resistor"* and *"one resistor"* are read as one resistance (the factors are the same either way).
- **A6**: *"over the same bandwidth"* ✓. **One finding: *"to save a few microamps"* (F-c4-1, accuracy).**
- **A7** ✓ the three equations from their own cards; k SI 2019. **A8** ✓ Section D above.

**Simplifications and their on-bench labels** (A6): the note (§3b: what R_s is; the meter, the input and the bandwidth each
cost is computed for); the settling label's *"full-scale step"*; `together`'s axis, *Times its value at 10 kΩ*.

**Our own error fixed before sending**: the brief page's sketch drew each small graph on its own stretch of decades
(each scaled to its own curve), which made the noise line look as steep as the other two; here the three y axes span the
same 2.60 decades.

## 9. Faults and non-ideal behaviour

**PLAN FAULT**: none in the PLAN. The non-ideal the bench states: the loading is a 10 MΩ meter's (a 10 GΩ bench meter
reads 0.01 % low at 1 MΩ; said in the tip if asked); the settling is for a full-scale step from 0 V (a capacitor left near
its last value needs less: D1·070's own fault line); the noise is thermal only, over 10 kHz (card 3's note). **Proposal**,
said if asked: at 1 MΩ the input's own capacitance (10 pF: a 16 kHz corner) already narrows the bandwidth.

## 10. Accessibility, legibility and print

- **Wall** (C2): three graphs across 1920 px leave ≈ 560 px each; nothing under 43 px on the bench's wall. To check at
  1920 × 1080 and 1024 × 768: the two reference labels (34 and 24 characters; 36 and 27 in French) fit a 560 px plate at
  wall size, else they shorten to *1 % (D1·040)* and *1 µs (D1·070)*; the three keyed labels (up to 54 characters, 67 in French; the bench's limit is 90) wrap
  under their graphs; at 1024 × 768 the row stays three across or becomes the stacked phone layout, never a scroll.
- **Reduced motion** (C3): both sweeps land at 1 MΩ; the `say` gives the ends.
- **Colour** (C4): titles, axis names and place (§3b). **Keyboard** (C5): Next / Back; Space; the slider's arrows (10 kΩ a
  press).
- **Print** (C8): the three stills with their `say`, the note, and the six end values.
- **Languages**: every title, `say`, label, alias and the note `{en, fr}`; the French is our draft, for the owner's review;
  units and symbols are not translated. The decimal sign in the bench's own French numbers is to settle, as card 3 §10.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `three-costs` (§3, §4a), EN and FR, with `together` | a `.benchmaths` work | the Benches lane, from this spec, by crossing | to ask (the row of three: §12 M10) |
| The card's block in `en.md` and the split of the fence in two (F-c4-4) | the course's block for a Maths work | the author | waits for card 3's M1 |
| The numeric as an activity block (the PLAN's ASK), before the statement | YAML in `en.md` | the author | to write |

## 12. Bench capabilities this needs

**Exists** (read in source 2026-12-22; listed in full in `D2-030-03` §12): log axes, curves with labels and dashes, a level
and an upright as curves, a parameter with `step`, `aliases`, one authored point, reference lines, a sweep with `marks`,
the note, `numbers.places`, steps with `instrument` and `may`. **`together` needs nothing else.**

**Planned**: the wall following the presenter's parameter and play (MTH12).

**To confirm when the work is written**: `ln` and `2^13` in a curve's expression (both are in the parser's function and
operator lists; not driven here); the points (a) to (c) of `D2-030-03` §12.

**Missing: to ask of the Benches lane by crossing** (with card 3's list; the lead writes the crossing):

- **M10. Several Graph instruments of one work shown side by side, sharing one parameter**: here three, each with its
  own window, y axis, key, reference lines and marker, one slider and one play bar driving all three; a step naming which
  graphs it shows (one at s0, three from s1); stacked on a phone. Today a work shows one instrument at a time and each
  graph's parameters are its own.
- **M2 (card 3's), used three times here**: a readout of an expression of the parameters with words and a unit (*reads
  low by 9.09 %*, *needs 90.2 µs*, *adds 12.9 µV RMS*) and the same expression divided by its value at a named parameter
  value (*× 91.0 since 10 kΩ*).
- **M3, M4, M5 (card 3's)**: prefixed quantities (*10 kΩ*, *1 MΩ*, *90.2 µs*); a slider and a sweep even in decades (10 kΩ
  to 1 MΩ linearly spends nine tenths of its travel above 100 kΩ); a marker bound to the parameter.
- **M6 (card 3's)**: words of its own on an authored point (*D1·040's divider*), which today is a letter and its
  coordinates, explained in the note.

**Not this card's**: the circuits themselves (D1·040's divider and D1·070's sampler are their own cards' scenes: this card
shows their equations, as its PLAN says).

**Benches' answer (crossing 2789, 2026-12-22)**: the work is buildable today as the stand-in; the missing features wait for their unit MTH19c. `ln` and `2^13` are read by the parser; `settling` itself was not drawn. `max(a, x)` stopped a graph at its first sweep and is fixed in ES-Tools 0.122.2, not yet in a release.

## 13. Stand-in for the lecture

Until M10 exists, the wall shows **`noise` alone at s0 and `together` from s1** (both buildable on the Graph today, §3c):
one graph, three lines as multiples of their 10 kΩ values, one slider, levels at × 10 and × 91. It shows every step of
§4a. It loses: the three separate pictures (two of the three lines nearly coincide, so *"side by side"* becomes *"on one
graph"*); each cost's own unit on an axis (the values 0.10 % → 9.09 %, 0.99 → 90.20 µs, 1.29 → 12.87 µV are then only in
the `say`); D1·040's 1 % line, point A and D1·070's 1 µs line. It keeps B17 (one scale) and B6. The Flow's *"Here are the
three costs side by side"* would be said as *"Here are the three costs on one graph"* (a proposal; the Flow is not
edited). If a Maths work cannot be shown at all on the day: three Equation blocks in a row cannot share a slider either,
so the presenter shows card 3's Equation block (its stand-in) at its 10 kΩ and 1 MΩ examples and says the other two
costs' figures from this spec's §8. `together` stays in the work afterwards as the Study view of §7e: nothing is made
twice.

## 14. Findings for the owner

**Decided, 2026-12-22** (owner in the chat: *"Apply all recommended"*; the brief page's boxes left empty). F-c4-1 (a) applied (*"…to get the standing current down to a few microamps…"*); F-c4-2 (a), F-c4-3 (a), F-c4-4 (a): two fences, no word changed, the bridging line on the strip; F-c4-5 (a), the PLAN's Status now *"needs the Maths Bench's Graph: three graphs on one slider (crossing)"*. Where the text below says *open*, *awaits* or *nothing is changed until the owner answers*, read it as the record of what was asked: `en.md` now carries every decision, and nothing in this section is open.

- **F-c4-1 (accuracy, A6) — "to save a few microamps".** p6: *"When you choose a megohm divider to save a few microamps,
  you do not pay once."* On the card's own comparison (10 kΩ against 1 MΩ) the megohm divider does not save a few
  microamps: on 3.3 V two 10 kΩ draw 165 µA and two 1 MΩ draw 1.65 µA, a saving of 163 µA. What is *a few microamps* is
  what the megohm divider still **draws**. A learner sizing a divider from this sentence would under-value the saving a
  hundredfold. Options: (a) *"When you choose a megohm divider to get the standing current down to a few microamps, you
  do not pay once."* (+6 words) (**recommended**: true on 3.3 V to 12 V, 1.65 to 6 µA); (b) *"…to save a little
  current…"*; (c) keep.
- **F-c4-2 (proposal) — What the loading graph plots.** D1·040 drew V_read falling as R_s grows; the card says *"all three
  get worse together"*. Options: (a) the per cent it reads low, 1 − V_read/V_s, rising like the other two, the equation
  named in its label and note (**recommended**, and as the accepted sketch); (b) V_read/V_s falling, as D1·040's own
  graph (one line falls while two rise).
- **F-c4-3 (proposal) — Three graphs side by side, and what plays until they exist.** D2 chose three graphs sharing R;
  no bench shows that today. Options: (a) ask Benches for it (§12 M10) and play `together` until it lands, then keep
  `together` as a Study view (**recommended**); (b) make `together` the card's picture for good: one graph, buildable now,
  one scale for the three costs (two of its lines nearly coincide); (c) the three graphs one at a time under p5 (three
  steps for 42 words, and never seen together).
- **F-c4-4 (proposal) — The card as two showings, and the two questions at p2.** The numeric comes before the statement
  and the work after it, so the one fence becomes two, no word changed (p1–p3; p4–p6). At p2 the presenter asks an open
  question (*"what else did those high resistances cost?"*) while the numeric's card asks *"How many times more thermal
  noise?"*, which names the answer to the first. Options: (a) keep both: the presenter asks, lets the room say *noise*,
  then points at the card's question (a line for the strip: *"And how much more? Put a number on it."*) (**recommended**);
  (b) p2 gains the numeric's question (*"…what else did those high resistances cost, and how many times over, from 10 kΩ
  to 1 MΩ?"*, +11 words); (c) keep, with no line on the strip.
- **F-c4-5 (proposal) — The rest of what this spec adds**: R_s named as the source's resistance, with the divider's
  parallel pair in the note; the same 2.60 decades on the three y axes; D1·040's divider as point A and its 1 % line;
  D1·070's 1 µs window as a line; R_s in steps of 10 kΩ and a pause at 100 kΩ; the four `say` sentences and all French
  drafts; the teacher tip (§7d) and the explore tasks (§7e); the PLAN's Status to read *"needs the Maths Bench's Graph:
  three graphs on one slider (crossing)"*. Options: (a) all (**recommended**); (b) all but the reference lines and
  point A (three bare curves, as the sketch); (c) say which.
- **F-c4-6 — Time, reported only**: the card 2.2 min, 1.0 on the bench; the module ≈ 24 of 35 min by the brief. Nothing
  is trimmed.

## 15. Acceptance: how we know it is built right

- The work passes the bench's checker and schema with no refusal; every label is within its length in both languages.
- At R_s = 10 the three graphs read **0.10 %**, **0.99 µs**, **1.29 µV**; at 100, **0.99 %**, **9.10 µs**, **4.07 µV**; at
  1 000, **9.09 %**, **90.20 µs**, **12.87 µV**; the factors read **91.0**, **91.0**, **10.0**. One slider and one Play
  move all three markers; Reset returns all three to 10 kΩ.
- The loading line meets its 1 % level at 101 kΩ and passes through A (500, 4.76); the settling line meets its 1 µs level
  at 10.1 kΩ; the three y axes each span 2.60 decades.
- `together`: its three lines read 1, 1, 1 at 10 kΩ and 91.0, 91.0, 10.0 at 1 MΩ; the two reference levels are at 10 and 91.
- The numeric fires before the statement and before the work appears; s0 reveals it.
- B1 one change per step; B2 only the markers move; B3 the noise graph alone, then the row still; B4 three stills; B5 each
  `say`; B6 the dashed markers and the levels; B7 one linked motion (reason given, §4b); B9 the reveal waits; B10 the
  explain; B11 R_s one slider away; B12 the wall flat; B13 values and key terms only; B14 values under their graphs; B15
  one graph, then three; B16 picture, values, slider; B17 three on one R_s and one scale; B20 the strip and the tip.
- C2 at 1920 × 1080 and 1024 × 768 (§10); C3 the sweeps land; C4 titles and place; C5 keys; C6 stacked at 320 px; C8 the
  print form. D rows as §8. E1–E6 in both themes, English and French.
- The stand-in (`together`, §13) driven on the lecture laptop before the day.
- **Six gates (this spec, 2026-12-22)**: (1) realism: the course's own meter, ADC input and noise model, a real range of
  source resistances ✓; (2) science: three mechanisms, each from its own card, their conditions on the stage (the note) ✓;
  (3) maths: every value and factor recomputed in Node and checked against D1·040's 4.76 V and 1 % knee, D1·070's 10.1 kΩ
  and "only just", card 3's 1.29 and 12.9 µV (§8) ✓; (4) visualization: one move, three results; equal decades so the
  slopes compare truthfully; the room's own numbers marked ✓; (5) consistency: each equation written as its card wrote
  it, R_s named once, the same marker and units as card 3; **one accuracy finding raised (F-c4-1)**; our own slip fixed
  (the sketch's unequal scales, §8); (6) design: one slider, three titled graphs, labels within the bench's limits with a
  shorter fallback (§10), EN and FR drafted ✓ on paper, to check on the built work. **Spec-ready (2026-12-22)**: every finding and proposal of §14 is decided and applied; the build is asked of the Benches lane by crossing.
