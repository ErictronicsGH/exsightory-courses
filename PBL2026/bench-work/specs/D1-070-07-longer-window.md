```yaml
id: D1-070-07-longer-window
card: "Fix one: a longer acquisition time"
module: notes/Day01/070-adc-input/en.md
bench: Animation                  # owner, 2026-10-20; shape settled by Benches in crossing 505. The PLAN's Equation is the card's second block (§3)
library: "adc-sampler (the scene, defined in `D1-070-02-charge-in-time.md` §3), source kind divider, played by this card's sequence library (working name `adc-longer-window`; the names are Benches'). Benches' unit B055. Beside it, card 6's Equation `max-source-impedance` with its rearrangement solved for t_acq"
dimensions: 2D
stand_in: "Plot (`sampler-charge`, card 2's block, R = 50, the window slider to 4.6), §13"
optional_benches: [Equation]      # the PLAN's SHOW: Equation and Plot
real_thing: "the 100 kΩ / 100 kΩ divider on 3.3 V (1.65 V behind 50 kΩ) read by the 12-bit MCU SAR input (R_on 1 kΩ, C_s 10 pF, 1 µs of conversion, truncating), with the firmware's sample time lengthened from 1 µs to 4.6 µs: 500 kS/s falls to 179 kS/s"
minutes: 2.1                      # the scene is up for the whole card, the numeric included (§2)
card_minutes: 2.1
status: spec-ready                # P1, P2 decided 2026-12-22 (§14); no accuracy finding
learner_action: numeric
predictions: []
seeds: []
key_variable: "the acquisition window on the firmware row: long enough for nine time constants, and what it costs in sample rate"
time_scale: "slowed 2 500 000 × at 1× (1 µs in 2.5 s): the 4.6 µs window plays in 11.5 s; stated on the stage"
steps: 5                          # s0–s4, as the approved brief page
```

**Written 2026-12-22 (U016)** to crossing 505's shape. The scene, its model, colours, strings and frame are
`D1-070-02-charge-in-time.md` §3, §5, §6, §10 and §12; the divider source is `D1-070-03-reads-low.md` §3.

## 1. What the room must understand

- **Statement** (verbatim): *If the MCU lets you configure the sampling time, give the capacitor longer to charge. You
  pay for it in conversion rate.*
- **SHOW** (verbatim from the PLAN): *Equation and Plot — as above.*
- **Status** (verbatim): *ready. Point the room at their own MCU's lever: a sample-time field in clock cycles on many
  parts; on parts without one, only the ADC clock prescaler.*
- **The reveal** (verbatim from the PLAN's ASK): *the Equation solved for t_acq; then the centrepiece Plot with the
  window dragged to 4.6 µs, the zoom crossing the ½-LSB line.*
- **Look for**: *none in the PLAN.*
- **Insight**: *the source that could not settle in 1 µs settles in 4.6 µs: nine time constants of 510 ns. The fix costs
  nothing but speed, and a shared sample time charges every channel for it.*
- **Kind of knowledge**: *a relation between quantities* (window against shortfall and rate), shown as *a contrast* (B17:
  the 1 µs run kept as a ghost).
- **Why this bench, not a still**: the window is dragged out and the same curve, cut off at 1 µs on card 3, is allowed to
  finish; (b) reaches the ½-LSB line as the blade opens.
- **Key variable**: the acquisition window.

## 2. Time

The Flow is **161 words = 1.24 min** (p0 38, p1 25, p2 pause, p3 25, p4 23, p5 50).

| Beat | Minutes | Source |
|---|---|---|
| s0: p0 *"The first fix is to give the capacitor more time…"* (38) | 0.29 | 38 ÷ 130 |
| s1: p1 *"[[ask]] Take the 100 k divider again…"* (25) | 0.19 | 25 ÷ 130 |
| The numeric's answer window (p2 *[[pause]]*) | 0.75 | estimate, as card 6's |
| s2: p3 *"[[reveal]] The total resistance is 51 kΩ…"* (25) | 0.19 | 25 ÷ 130 |
| s3: p4 *"[[demo]] On the Plot, I drag the window out to 4.6 µs…"* (23) over the drag and the run (2 s + 14 s) | 0.18 + 0.09 | 23 ÷ 130 = 10.6 s; 5.4 s of the run not covered by speech |
| s4: p5 *"The cost is speed…"* (50), held | 0.38 | 50 ÷ 130 |
| **Card total / on the bench** | **2.1 / 2.1** | |

**Module check**: `D1-070-02-charge-in-time.md` §2.

## 3. The scene: what this card sets

`adc-sampler`, source **divider** 100 kΩ / 100 kΩ on 3.3 V (*open-circuit 1.650 V · output resistance 50 kΩ*); R_on 1 kΩ,
C_s 10 pF, t_conv 1 µs; the capacitor starts at 0 V. The plots' time axis is **0–6 µs** from s0 on, so the 1 µs run and
the 4.6 µs run share one scale. The **firmware row** changes: *acquisition window* 1 µs → 4.6 µs; *sample rate* 500 →
179 kS/s. The full-scale ghost and the ½-LSB marks are on from s3.

| id | Added by this card | Values |
|---|---|---|
| `arith` | A three-line overlay at s2, over plot (a) | *R_s + R_on = 50 kΩ + 1 kΩ = 51 kΩ* · *τ = 51 kΩ × 10 pF = 510 ns* · *9 τ ≈ 4.6 µs* (*ln 8192 = 9.01*) |
| `fw` label | The firmware row's second line, small: *sample time, in ADC clock cycles on many parts* | the PLAN's Status |
| `log` | Two rows at s4 | *1 µs window · 500 kS/s · 1759* · *4.6 µs window · 179 kS/s · 2047* |
| The Equation block | Card 6's `max-source-impedance` (`D1-070-06` §3), its rearrangement `solveFor: tacq` open, with R_s = 50 kΩ, N = 12: t_acq = 4.596 µs | the PLAN's *"the Equation solved for t_acq"* |

**Two blocks on one card.** The PLAN shows the Equation, then the Plot. Here the scene is the card's bench and carries
the Flow's three lines of arithmetic as the `arith` overlay (p3 is 25 words: no time to change benches); the Equation
block sits beside it for Study and Scope, where a learner solves for t_acq and changes R_s. **Proposal** (§14 P1).

**Added strings** (`{en, fr}`): *9 τ ≈ 4.6 µs* (same); *sample time, in ADC clock cycles on many parts* · *durée
d'échantillonnage, en cycles d'horloge du CAN sur beaucoup de composants*; *the cost: 500 → 179 kS/s* · *le coût : 500 →
179 kS/s*.

## 4. The run

### 4a. Steps

| # | id | Flow paragraph (first words) | `say` | Overlay | Control |
|---|---|---|---|---|---|
| 0 | `s0-where-we-left-it` | p0 *"The first fix is to give the capacitor more time…"* | The 100 k divider in a 1 µs window: 288 codes short, code 1759. The lever is the sample time, on the firmware row. | *1 µs · 1759* | (the scene is up) |
| 1 | `s1-how-long` | p1 *"[[ask]] Take the 100 k divider again…"*, p2 *[[pause]]* | A 50 kΩ source: how long must the window be to settle to half an LSB at 12 bits? | *50 kΩ · ½ LSB · 12 bits* | the numeric (§7a) |
| 2 | `s2-arithmetic` | p3 *"[[reveal]] The total resistance is 51 kΩ…"* | 51 kΩ × 10 pF is 510 ns per time constant; nine of them is about 4.6 µs. | the `arith` overlay | Next |
| 3 | `s3-drag-and-run` | p4 *"[[demo]] On the Plot, I drag the window out to 4.6 µs…"* | The window set to 4.6 µs: the full-scale curve reaches the half-LSB line just as the window closes. | *4.6 µs · 9.0 τ · ½ LSB* | Next (the window widens, then the run plays) |
| 4 | `s4-the-cost` | p5 *"The cost is speed…"* | A 1 µs window allowed 500,000 samples a second; a 4.6 µs window allows about 180,000. | *500 → 179 kS/s* | Next leads to card 8 |

### 4b. Motion, cues and stills

| # | Motion | Movers | Cue | Hold | Reduced motion | Still |
|---|---|---|---|---|---|---|
| 0 | none: the finished 1 µs run on the 0–6 µs axis | 0 | the code 1759 beside *ideal 2048*; (b)'s line stops at 288 LSB | hold | whole | the problem |
| 1 | none | 0 | — | hold | whole | — |
| 2 | the `arith` overlay's three lines arrive one by one | 1 | each line as p3 says it | hold | whole | the arithmetic |
| 3 | (a) the 1 µs run stays as a ghost tagged *1 µs*; the firmware row counts 1.00 → 4.60 µs and the window's shading widens across both plots (2 s); (b) the run plays (5.6 µs, 14 s): v_C rises to the input; on (b) the 1.65 V curve crosses ½ LSB at 4.24 µs and the dashed full-scale curve at 4.60 µs, as the blade opens; the code reads 2047 | 2 | the rose and violet ½-LSB marks; the blade opening on the violet mark | hold | whole | settled at 4.6 µs |
| 4 | none: the `log` appears; the rate row reads 179 kS/s | 0 | the log's two rows | hold | whole | the cost |

Four stills (s0, s2, s3, s4). Nothing flashes.

## 5. Pacing and interaction

As `D1-070-02` §5, with *stop n of 5*. **Locked**: Next at s1 until the numeric is revealed (Study and Scope).
**Explore** after s4: t_acq 0.5–5 µs on the firmware row; R1 and R2 on the divider.

## 6. The frame

As `D1-070-02` §6. *Ask*: yes, at s1 (the numeric). *Parts*: the pinned part is the firmware row. Identity bar: *Fix one:
a longer acquisition time · Holding · stop n of 5 · Slowed 2 500 000 ×*.

## 7. Thinking, not watching

- **7a. The PLAN's ASK** (verbatim): *numeric (before the reveal) — "The 100 k / 100 k divider, a 50 kΩ source. How long
  must the window be to settle to ½ LSB at 12 bits?" answer: 4.6 µs ± 0.1 µs · reveal: (§1) · explain: 51 kΩ × 10 pF is
  510 ns per time constant, and nine of them is 4.6 µs; with 1 µs of conversion that caps the rate near 180 kS/s instead
  of 500 kS/s. · depth: use · practice: computational thinking.* It fires at s1; s2 and s3 reveal it.
- **7b.** None. **7c.** The PLAN's explain; in Study, done = the numeric answered and s4 seen.
- **7d. Teacher tip** — **Proposal** (P2): *Ask the room to find the lever on their own MCU: a sample-time field in clock
  cycles on many parts; on parts without one, the ADC clock prescaler.* (the PLAN's Status, as a prompt). *And: with four
  channels sharing the sample time, one scan takes 4 × 5.6 µs = 22.4 µs: about 45,000 scans a second.*
- **7e. Explore**: §5; the Equation block in Study.

## 8. Faithfulness

**Every number, recomputed** (Node, 2026-12-22): R_s + R_on = 51 kΩ ✓; τ = 51 kΩ × 10 pF = **510 ns** ✓.

- 9 × 510 ns = 4.59 µs (*"Nine of them is about 4.6 µs"* ✓); exactly, ln 8192 × 510 ns = 9.0109 × 510 = **4.596 µs** (the
  PLAN's answer 4.6 ± 0.1 µs ✓; card 6's rearrangement gives the same, `D1-070-06` §8).
- With a 4.6 µs window (9.02 τ): the full-scale ghost ends at 4096 × e^(−9.0196) = **0.496 LSB**, crossing ½ LSB at
  4.596 µs, 4 ns before the blade opens (*"crosses the half-LSB line just as the window closes"* ✓, read on the ghost,
  F7). The divider's own 1.65 V step ends **0.248 LSB** short and crosses ½ LSB at 8.318 × 510 ns = **4.242 µs**. Code
  ⌊2048 − 0.248⌋ = **2047** (ideal 2048: 0.25 LSB short, so not *2047 or 2048*, `D1-070-02` §3c).
- At 1 µs (s0): 288.25 LSB short, **1759** (card 3 ✓).
- Rates: 1 ÷ (1 + 1) µs = **500 kS/s** ✓; 1 ÷ (4.6 + 1) µs = **178.6 kS/s** (*"about 180,000"* ✓; the PLAN's *"near
  180 kS/s"* ✓; shown 179 kS/s).
- The tip: four channels, 4 × 5.6 µs = 22.4 µs a scan = 44.6 k scans a second.
- **F7 re-checked on this card**: the crossing the Flow speaks of (4.6 µs) is the full-scale ghost's; the room's own
  curve crosses at 4.24 µs. Both are marked at s3, each with its words.
- *"Many MCUs let you set the sample time, usually as a number of ADC clock cycles. On parts without that setting, a
  slower ADC clock is the lever."* (p0, F1 applied) ✓: sources in `D1-070-01` §8 (one class sets a sample time in cycles;
  the other only an ADC clock prescaler).

**Labels** (A6): card 2's. **A1–A8**: A1 ✓ · A2 ✓ (the ½-LSB rule on the full-scale step, named) · A3 ✓ (*just as the
window closes*: 4 ns) · A4 ✓ (card 3's 1759; card 6's line) · A5 ✓ · A6 ✓ (*about 180,000*) · A7 ✓ · A8 ✓.

## 9. Faults and non-ideal behaviour

No FAULT in the PLAN. The cost is the card's own second half (s4). Not modelled, labelled: as `D1-070-02` §9; real
sample times come in steps of ADC clock cycles (Explore moves in 0.1 µs steps).

## 10–12. Accessibility, assets, capabilities

As `D1-070-02` §10 and §12. Print: the four stills with their `say`, the arithmetic and §8's values.

| Asset | Format | Made by | Status |
|---|---|---|---|
| This card's sequence (five stops) on `adc-sampler` | Animation Bench sequence library | the Benches lane (B055) | taken in 505; not built |
| The Equation block: card 6's work with `solveFor: tacq` | `en.md`, reusing `D1-070-06`'s definition | the author | to write with the course's blocks |

**Benches answered 2778 and 2781 on 2026-12-22**: this spec fits the scene `adc-sampler` (their unit B054, after `dc-chain`; not built). Every number was recomputed and
holds. The rate row follows the model from the moment the window is set (179 kS/s from s3). Taken.

## 13. Stand-in for the lecture

Card 2's Plot block, `sampler-charge`, with R = 50 and x drawn 0–6 µs: the presenter drags T from 1 to 4.6, as the Flow
says. The Equation block plays today. It loses the divider, the ghost of the 1 µs run, the firmware row and the rate (the
Flow speaks both rates).

## 14. Findings for the owner

No accuracy finding on this card: F1 and F7 are re-checked here (§8).

- **P1 — Proposal: the arithmetic as an overlay on the scene, the Equation beside it for Study.** The PLAN shows the
  Equation, then the Plot. Take the overlay (**recommended**: one bench on the wall for 25 words; the approved page did
  this), or show the Equation block on the wall at s2 and return to the scene at s3?
- **P2 — Proposal: the teacher tip** (§7d), with the four-channel scan time.
- **Carried from `D1-070-02`**: P1 (the log axis: here the two crossings, 4.24 and 4.60 µs, would be two points on two
  parallel lines) and P3 (p4's *"On the Plot, I drag the window"* on the day the scene replaces the Plot block).

**Decided 2026-12-22** (owner, in the course's chat, after seeing the ten recommendations listed: *"go with all your recommendations"*): **P1** the arithmetic is an overlay on the scene and the Equation block sits beside it for Study; **P2** the teacher tip taken. Plot (b) is card 2's log axis: the 1.65 V curve and the full-scale ghost are two parallel lines crossing ½ LSB at 4.24 and 4.60 µs. Every Proposal in this spec is now the spec.

## 15. Acceptance

- The five stops play in order with §8's values exactly: τ 510 ns; 4.6 µs; the ghost at 0.50 LSB and the 1.65 V curve at
  0.25 LSB when the blade opens; crossings marked at 4.24 and 4.60 µs; codes 1759 and 2047; 500 and 179 kS/s.
- The plots' time axis is 0–6 µs on every stop; the 1 µs run stays as a ghost from s3.
- The firmware row carries the window and the rate; nothing on the stage is a floating slider on the wall.
- B and C checks as `D1-070-02` §15; B9 the numeric before s2.

**Six gates, this spec**: (1) realism ✓; (2) science ✓; (3) maths: recomputed (§8) ✓; (4) visualization: the same curve
allowed to finish, the cost beside it ✓; (5) consistency: card 3's divider and 1759, card 6's equation ✓; (6) design:
Benches' brief; strings in both languages ✓.
