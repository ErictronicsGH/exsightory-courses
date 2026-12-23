# D3-050-05: Sequential sampling is a phase error

```yaml
id: D3-050-05-sequential-sampler
card: "Sequential sampling is a phase error"
module: notes/Day03/050-power/en.md
bench: Maths (Graph)
library: "sequential-sampler (Maths work, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p5`), live there with its three sliders"
optional_benches: [Coding]
real_thing: "a converter that samples the voltage, then the current Δt later, on a load of fixed angle"
minutes: 10.5
card_minutes: 10.5
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F12, D1–D5)
learner_action: numeric and poe
predictions: [s1, s6]
seeds: [S17 (harvest), S73 (harvest)]
key_variable: "the frequency (f)"
time_scale: "none (Demo #9)"
steps: 11
```

The approved picture is this card's sketch on `bench-work/previews/u032-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> A muxed ADC samples voltage and current sequentially. The microseconds between them are a phase
> error, and it grows with frequency. Computed live, then swept in the widget.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Maths Bench — the power factor a sequential (V, then I) sampler reports, against frequency f
>          (0 → 1 kHz): cos(φ − 360°·f·Δt), with the true cos φ dashed and the phase error, 360°·f·Δt, as a second
>          curve; above them, one cycle with a voltage sample and the current sample it is multiplied with.
>          Sliders: Δt, the gap between the V and I conversions (0 → 200 µs, default 100 µs), and φ, the
>          load's angle (−90° → +90°, default +60°: inductive, PF 0.50). Drive: Δt = 0 (simultaneous: the curves
>          coincide); Δt = 100 µs, read at 50 Hz; set φ = −60° (capacitive); then animate f.
>          Look for: at 50 Hz, 100 µs is 0.5 % of the period and 1.8°, which turns a true PF of 0.500 into 0.527 for
>          the inductive load — 509 W reported for 483 W at 230 V and 4.2 A — and into 0.473 for the capacitive one;
>          at a resistive load it barely shows (0.9995). At 400 Hz the same gap is 14.4°, at 1 kHz 36°.
>          Caption: the load's own angle is held the same at every frequency; a real inductor's grows.
>          Status: needs Maths Bench: the graph `sequential-sampler`. The Coding Bench power program with its mux delay switched on reproduces the same numbers
>                  from samples (needs Coding Bench: power, mux-delay switch).
> ASK      numeric (after the statement) — "Use the multiplexer we just met. How far apart in time are the voltage and
>          current samples of one pair, and what angle is that at 50 Hz?"
>          answer: 1.8° ± 0.1° (100 µs, 0.5 % of 20 ms)
>          reveal: Δt = 100 µs on the graph; the phase-error curve reads 1.8° at 50 Hz
>          explain: 100 µs out of a 20 ms period is 1/200 of a cycle and 360°/200 = 1.8°, so each current sample
>                   belongs to a moment 1.8° later than the voltage sample it is multiplied with.
>          depth: use    practice: computational thinking
> ASK      poe (after the statement) — "Before the sweep: what happens to that 1.8° at a higher frequency?"
>          options: it shrinks | it stays at 1.8° | it grows in proportion to the frequency | it grows with the square
>                   of the frequency      answer: it grows in proportion to the frequency
>          reveal: animate f from 50 Hz to 1 kHz; the phase-error line rises straight
>          explain: the gap is a fixed time, and a fixed time is a larger fraction of a shorter period, so the angle is
>                   360°·f·Δt.
>          depth: understand    practice: developing models
> HARVEST  S17 — "On Day 1: one capacitor, many inputs, converted at different times — and I said it would matter a
>          great deal today. Here is how much: 100 µs is 1.8° at 50 Hz, and five percent of the real power at a power
>          factor of one half."
> HARVEST  S73 — "Earlier today it was slope times lateness. Here the lateness is fixed and the slope is the
>          current's, so the error comes out as an angle: 2πf·Δt."
> FAULT    PF reads 0.53 on a 0.50 inductive load and 0.47 on an equal capacitive one; the diagnostic is that the
>          error flips sign with the direction of the phase shift and grows with frequency (wrap-up F5).

- **Insight**: A fixed delay is an angle that grows with frequency, and it lands in the power factor as if the load had changed.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the delay, the angle and the wrong reading move together as the frequency is swept; the direction flips with the load.
- **Key variable**: the frequency (f).

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 3.52 | 457 words ÷ 130 wpm |
| the numeric, and the prediction | 4.00 | estimate, from the brief's module estimate |
| three loads at 50 Hz; then the delay and the sweep | 3.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **10.5 / 10.5** | the picture stands for the whole card |

**Module check** (`targetMinutes: 45`): the Flow is 1,920 words, 14.8 min; the six cards come to **40.6 min**, about 3 min more with the moves between them: **about 44 of 45 min, little slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**Three graphs on one stage, three sliders in one row** (the centrepiece).

- **Top**: one cycle of voltage (azure) and current (amber), a voltage sample and the current sample it is multiplied with, the delay between them shaded (rose).
- **Middle**, against f from 0 to 1,000 Hz, axis −0.2 to 1.0: the power factor reported, cos(φ − 360°·f·Δt) (rose); the true one, cos φ (teal, dashed).
- **Bottom**, on the same axis: the phase error, 360°·f·Δt (violet), 0 to 75°.
- **Sliders**: *Delay from V to I (Δt)*, 0 to 200 µs, default 100; *The load's own angle (φ)*, −90° to +90°, default +60°; *Frequency (f)*, 10 to 1,000 Hz, default 50.
- **Readings**: the delay as part of a cycle and as an angle; true and reported power factor; *real power at 230 V, 4.2 A*, as *509 W for 483 W*.
- **Caption** (F11), whenever the curves are up: *The load's own angle is held the same at every frequency; a real inductor's grows.* · *L'angle propre de la charge est maintenu constant à toute fréquence ; celui d'une vraie inductance augmente.*
- **Until s7 the middle and bottom graphs hold only the point at 50 Hz**: a line would answer the prediction.

FR: *retard de V à I (Δt), angle propre de la charge (φ), fréquence, erreur de phase, facteur de puissance indiqué, réel.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 to p5 | Voltage, then current · La tension, puis le courant | the top graph, the two samples; no number |
| s1 | p6 `[[ask]]`, p7 `[[pause]]` | How far apart, and what angle? · Quel écart, et quel angle ? | held; no number |
| s2 | p8 `[[reveal]]` | Half a percent of a cycle: 1.8° · Un demi pour cent de période : 1,8° | 100 µs, 0.5 %, **1.8°** |
| s3 | p9, p10 | A resistive load: 0.9995 · Une charge résistive : 0,9995 | φ = 0: one point, 0.9995 for 1.000 |
| s4 | p10 | Inductive: 0.527 for 0.500 · Inductive : 0,527 pour 0,500 | φ = +60°: **0.527**; 509 W for 483 W |
| s5 | p10 | Capacitive: 0.473 for 0.500 · Capacitive : 0,473 pour 0,500 | φ = −60°: **0.473**; the error has turned round |
| s6 | p11 `[[ask]]`, p12 `[[pause]]` | What happens to that 1.8°? · Que deviennent ces 1,8° ? | back to +60°, 50 Hz; held; **no curve until the answers are in** |
| s7 | p13 `[[demo]]` | No delay: the curves coincide · Sans retard, les courbes se confondent | Δt = 0: both curves, one on the other; phase error 0 |
| s8 | p13 | 100 µs · 100 µs | Δt = 100 µs: the curves part; f = 50 Hz |
| s9 | p13, p14 `[[reveal]]` | The angle grows in proportion · L’angle croît en proportion | f runs to 400 Hz, **14.4°**, then 1 kHz, **36°** |
| s10 | p15 | An error in when, an error in what · Une erreur d’instant, une erreur de valeur | held; *2πf × Δt* |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | the named slider runs to its stop, 1.5 s (the sweep 4 s); the samples and the markers move with it; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, pictures of several parts stacked; Back and Next at 44 px.
- **Locked**: the controls and every result while the question is open (s1 and s6).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 11 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the numeric fires at s1 (revealed by s2), the prediction at s6 (revealed by s9). Quoted verbatim in §1.
- **7b. Prediction points on the bench**: s1, s6, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means both answered and s9 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *Ask for the angle, not the power-factor error: that one is 0.027 at 50 Hz and 0.200 at 400 Hz, seven times and not eight, and on a resistive load it starts out with the square of the frequency.*
  - FR: *Demandez l’angle, pas l’erreur sur le facteur de puissance : celle-ci vaut 0,027 à 50 Hz et 0,200 à 400 Hz, sept fois plus et non huit, et sur une charge résistive elle commence comme le carré de la fréquence.*
- **7e. Explore** (B11): after s10: the three sliders. At −60° and 1 kHz the reading goes negative, and the stage says *the load would seem to supply power*.

## 8. Faithfulness (the quality bar)

| load, 100 µs | 50 Hz (1.8°) | 400 Hz (14.4°) | 1 kHz (36.0°) |
|---|---|---|---|
| +60°, true 0.500 | **0.527** (509 W for 483 W) | 0.700 | 0.914 |
| −60°, true 0.500 | **0.473** (456 W; the program prints the same) | 0.269 | −0.105 |
| 0°, true 1.000 | **0.9995** | 0.969 | 0.809 |

966 × 0.52696 = 509.0 W, 5.4 % over 483 ✓. The program of D3-050-06, with truncated 12-bit codes, prints 0.5269, 0.4725 and 0.9995 ✓.

- [x] **Simplification, and what the room is told**: the load's own angle is held (the caption); ideal converter, no settling error.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U032's brief. No open finding.

## 9. Faults and non-ideal behaviour

The PLAN’s FAULT, 0.53 and 0.47 on equal loads, is s4 and s5; its test, does it flip with the load and grow with frequency, is s5 and s9. D3·070’s fault 5 reuses this graph.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the graph work `sequential-sampler`: three graphs, three sliders, eleven steps | Maths (Graph) | the Benches lane, from §3 | asked by crossing 2907 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Three graphs, two of them sharing the f axis; a curve that shows only its point until a step releases it; three sliders in one row.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p5`), live there with its three sliders. English only.

## 14. Findings for the owner

None open. F2 (the angle, not the error), F3 (harmonics cost nothing with a clean voltage), F10, F11 (the caption) applied; D1: Maths Bench.

## 15. Acceptance: how we know it is built right

- No curve before the second answer is in: points only.
- The caption is on the stage whenever the curves are.
- The resistive reading has four decimals: 0.9995, never 1.000.
- The reading may go below zero; the axis allows it.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
