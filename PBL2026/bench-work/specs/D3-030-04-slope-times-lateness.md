# D3-030-04: Hardware-paced conversion is the fix

```yaml
id: D3-030-04-slope-times-lateness
card: "Hardware-paced conversion is the fix"
module: notes/Day03/030-sampling-instants/en.md
bench: Equation, then Draw
library: "slope-times-lateness (an Equation work with its graph, new); then sampling/loop-or-timer-sampling, step timer (a Draw drawing, exists)"
dimensions: 2D
stand_in: "the brief page's drawings as a still per step (`p4`, `p4b`), live there with its slider"
optional_benches: []
real_thing: "one sample of a 1 V sine taken Δt late on a 12-bit, 3.3 V converter; and a timer that starts each conversion"
minutes: 5.5
card_minutes: 5.5
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F6, D1–D4)
learner_action: checkpoint
predictions: []
seeds: [S73]
key_variable: "how late the sample is (Δt)"
time_scale: "none (Equation); slowed: 3.5 ms across the stage (Draw)"
steps: 7
```

The approved picture is this card's sketch (`p4` and `p4b`) on `bench-work/previews/u030-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Let the hardware, not the loop, pace each conversion, so the interval no longer depends on whatever
> else the code is doing. Its register-level setup is named, not simulated: there would be nothing to see.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Equation — error ≈ 2πf·A·Δt, the worst-case error of a sample taken Δt late, at the zero crossing;
>          graphed against f (0 → 1 kHz) on a logarithmic voltage scale (1 µV → 1 V) with a line at 1 LSB, Δt as the
>          slider (10 ns → 200 µs) and the exact A·sin(2πf·Δt) dashed beside it; one assumption with its "breaks when":
>          2πf·Δt small — breaks when it nears 1; worked examples at A = 1 V, f = 50 Hz: Δt = 100 µs
>          (a loop) → 31.4 mV, about 39 LSB at 12 bits on 3.3 V; Δt = 50 ns (a timer-triggered conversion) →
>          15.7 µV, about 0.02 LSB. Then the Draw timeline from the first card gains its timer-paced row: evenly
>          spaced ticks, the loop's blocks now free to take whatever time they like.
>          Look for: the error grows with both f and Δt; hardware pacing does not make the loop faster, it takes the
>          loop out of the timing.
>          Status: needs Equation: the graph on a logarithmic scale; Draw has `sampling/loop-or-timer-sampling` (its
>          timer step), asked a time scale
> ASK      checkpoint (after the statement) — "Think of a project you have built that samples from a loop. What
>          decides when its samples are taken — and what could pace them instead?"
>          items: what paces it now | how much the interval could vary | which hardware could pace it (a timer
>                 trigger, DMA) | what the error would become, from 2πf·A·Δt
>          depth: create    practice: designing solutions
> SEED     plants S73 — "An error in when becomes an error in what: the slope of the signal times how late you were.
>          Hold on to that product — in the power module it comes back as an angle."

- **Insight**: A sample taken Δt late is wrong by up to the slope of the signal times Δt; a timer takes the loop out of Δt, and the error falls from tens of LSB to a fraction of one.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: Δt is dragged from a loop's 100 µs to a timer's 50 ns and the error is seen crossing the 1 LSB line and falling three decades below it.
- **Key variable**: how late the sample is (Δt).

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.54 | 330 words ÷ 130 wpm |
| the checkpoint | 2.00 | estimate, from the brief's module estimate |
| moving through the steps | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.5 / 5.5** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 30`): the Flow is 990 words, 7.6 min; the four cards come to **20.3 min**, about 1.5 min more with the moves between cards: **about 22 of 30 min, some 8 min to spare**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The equation** *error ≈ 2πf · A · Δt*, each part named: *f*, the signal's frequency; *A*, its amplitude (1 V); *Δt*, how late the sample is; *2πf·A*, the steepest slope of the sine, at its zero crossing. One assumption with its *breaks when* (F6, owner 2026-12-23): *2πf·Δt is small* — *breaks when it nears 1* · *2πf·Δt est petit* — *ne tient plus quand il approche de 1*.

**Its graph** (D4): frequency 0 to 1 kHz across, linear; error up, **logarithmic**, 1 µV to 1 V, a gridline per decade. The rule 2πf·A·Δt, solid; the exact A·sin(2πf·Δt), dashed beside it; a horizontal line at **1 LSB (0.806 mV)**; a marker at 50 Hz and, from s3, one at 1 kHz.

- **Slider**: *How late the sample is (Δt)*, 10 ns to 200 µs on a logarithmic track, default 100 µs; named stops *a loop: 100 µs* and *a timer-triggered conversion: 50 ns*.
- **Readings**: *a sample this late*; *at 50 Hz it can be wrong by* (volts and LSB); *at 1 kHz, by the same rule*.

**Then the drawing** `sampling/loop-or-timer-sampling` at its step `timer` (spec `D3-030-01` §3 for its parts and time scale): the row *Paced by a timer*, ticks every 0.61 ms, above the loop's passes, which are as long and as uneven as on card 1; the note *The timer starts each conversion; the loop only collects it* is the drawing's own.

FR: *retard de l'échantillon (Δt), une boucle, une conversion déclenchée par un temporisateur, cadencé par un temporisateur.*

**Framing**: the equation above its graph; then the drawing, whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2 `[[demo]]` | The error of one late sample: slope times lateness · L'erreur d'un échantillon en retard : pente fois retard | the equation, its parts named; the graph's axes and the 1 LSB line |
| s1 | p3, first sentence | A loop, 100 µs late: 31 mV · Une boucle, 100 µs de retard : 31 mV | Δt = 100 µs: the line; at 50 Hz **31.4 mV, 39 LSB** |
| s2 | p3, second sentence | A timer, 50 ns: 16 µV · Un temporisateur, 50 ns : 16 µV | Δt = 50 ns: the line falls below 1 LSB; at 50 Hz **15.7 µV, 0.02 LSB** |
| s3 | p3, *“And notice the f”* | The same lateness costs twenty times more at 1 kHz · Le même retard coûte vingt fois plus à 1 kHz | the marker at 1 kHz: 314 µV, twenty times 15.7 µV |
| s4 | p4 `[[demo]]`, p5 | The timer paces the samples; the loop only collects them · Le temporisateur cadence les échantillons ; la boucle ne fait que les recueillir | the drawing's `timer` step |
| s5 | p6 `[[ask]]`, p7 `[[pause]]` | What paces your samples? · Qu'est-ce qui cadence vos échantillons ? | the checkpoint's four items beside the drawing |
| s6 | p8, p9 `[[transition]]` | An error in when becomes an error in what · Une erreur sur le moment devient une erreur sur la valeur | as s4, with the equation back beneath it |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the line draws, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | Δt runs 100 µs → 50 ns, the line sinks through the 1 LSB line, 2 s | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the second marker arrives | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the timer row draws, then its ticks, 1.5 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5, s6 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5, s6 |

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
- **Locked**: nothing.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The equation | yes | the error at 50 Hz, in volts and LSB | its parts and its assumption |
| The picture | yes | — | the graph; then the drawing |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the checkpoint fires at s5, with the timer row on the stage. It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): the checkpoint's fourth item uses the equation: *what the error would become, from 2πf·A·Δt*; in Study, done means the four items filled.
- **7d. Teacher tip** (B20; ours):
  - EN: *The rule is for a small product: at 1 kHz and 100 µs it reads 628 mV where the exact error is 588 mV, and the dashed curve shows it. A timer trigger adds a fixed delay of a few converter clock periods, which is not jitter: what wanders is at most about one period, 71 ns at 14 MHz. Hardware pacing does not make the loop faster; it takes the loop out of the timing. S73 fits on s6.*
  - FR: *La règle vaut pour un petit produit : à 1 kHz et 100 µs elle donne 628 mV là où l'erreur exacte est de 588 mV, et la courbe en tirets le montre. Un déclenchement par temporisateur ajoute un retard fixe de quelques périodes d'horloge du convertisseur, qui n'est pas de la gigue. Le cadencement matériel ne rend pas la boucle plus rapide ; il la retire du cadencement. S73 se place à s6.*
- **7e. Explore** (B11): the slider, after s6.

## 8. Faithfulness (the quality bar)

LSB = 3.3 ÷ 4096 = 0.80566 mV. At A = 1 V, f = 50 Hz: 2π·50·1·100 µs = **31.416 mV** = 38.99 LSB (*“31 mV, about 39 LSB”* ✓); 2π·50·1·50 ns = **15.708 µV** = 0.0195 LSB (*“about 16 µV, a fiftieth of an LSB”* ✓: 1/51). 1 kHz ÷ 50 Hz = 20 (*“twenty times”* ✓): 314.16 µV at 50 ns.

**The rule against the exact error** (F6): A·sin(2πf·Δt). At 50 Hz and 100 µs: 31.411 mV (the rule is 0.02 % high). At 1 kHz and 100 µs: rule 628.3 mV, exact 587.8 mV (7 % high; the ratio to 50 Hz is then 18.7, not 20). The rule is 10 % high where 2πf·Δt = 0.75. At the slider's end, 200 µs and 1 kHz, 2πf·Δt = 1.26 and the rule passes A: the dashed curve is what holds there. At 50 ns the two agree to every digit shown at any frequency on the graph.

**Sources**: the slope of a sine at its zero crossing, 2πf·A, is computed. *“Tens of nanoseconds”* for a timer-triggered conversion is the owner's order of magnitude (*“might”*): a common 32-bit microcontroller's datasheet gives a regular-trigger latency of 2 periods of the converter's clock, 0.143 µs at 14 MHz, so one period, the most a resynchronised trigger can wander, is 71 ns (ST, STM32F103x8/xB datasheet, ADC characteristics, t_latr; **read on third-party copies of the datasheet, not on ST's own PDF**). No maker's name goes on the stage.

- [x] **Simplification, and what the room is told**: worst case, a sample at the zero crossing; elsewhere the error is smaller (card 2). The assumption and its *breaks when* are on the stage.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models: 12 bits on 3.3 V, 0.806 mV per LSB); A3 ✓; A4 ✓ (U030's cross-reference check: D3·020's hand-off, the 13:20 break, S17, D2·040, S73); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F6 applied 2026-12-23: the Flow unchanged, the exact curve and the assumption on the stage; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN.* Non-ideal, and in the tip: a trigger's fixed latency, and its resynchronisation to the converter's clock.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s2 and of s4.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the Equation work `slope-times-lateness`: the equation, its assumption, its graph and four steps | Equation work | the Benches lane, from §3 | asked by crossing 2897 |
| `loop-or-timer-sampling`, step `timer`, with the time scale | .benchdrawing | the Benches lane | exists; the scale asked by crossing 2894 (spec `D3-030-01`) |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Asked already**: an authored reference line on an equation's graph (crossings 506 and 526). **New here**: a logarithmic value axis on that graph; a slider on a logarithmic track with named stops; a second, dashed curve beside the equation's own; readings in a unit that changes with the size (µV, mV, V) and in LSB; one card that goes from an Equation work to a Draw drawing (two `bench` blocks, or one sequence). If the Equation Bench's graph cannot take a logarithmic axis, a Maths Bench graph serves equally.

## 13. Stand-in for the lecture

The brief page's drawings as a still per step (`p4`, `p4b`), live there with its slider. Schematics of the finished works, in English only.

## 14. Findings for the owner

None open. F6 (owner, 2026-12-23): the Flow is unchanged; the exact curve and the assumption are on the stage. D4: a logarithmic voltage scale with the 1 LSB line. For D3·050's unit: its S73 harvest says *“This morning”*, and the time of day depends on where each person is.

## 15. Acceptance: how we know it is built right

- At the two stops the readings are 31.4 mV, 39 LSB and 15.7 µV, 0.02 LSB.
- The line at 100 µs lies above the 1 LSB line at 50 Hz, and the line at 50 ns below it across the whole graph.
- The dashed curve leaves the rule only where 2πf·Δt is no longer small (visible at 100 µs towards 1 kHz).
- The timer row's ticks are evenly spaced and the loop's passes are those of card 1, unchanged.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
