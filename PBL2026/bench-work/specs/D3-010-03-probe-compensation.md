# D3-010-03: Probe compensation is a frequency-dependent divider

```yaml
id: D3-010-03-probe-compensation
card: "Probe compensation is a frequency-dependent divider"
module: notes/Day03/010-parasitics/en.md
bench: Maths (Graph)
library: "probe-compensation (Maths work, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p3`), live there with its slider"
optional_benches: [Electronics]
real_thing: "a ×10 passive probe (9 MΩ, trimmer in the tip) on a 1 MΩ input with 90 pF of cable and input capacitance"
minutes: 5.9
card_minutes: 5.9
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F11, D1–D5)
learner_action: poe
predictions: [s1]
seeds: []
key_variable: "the compensation ratio r"
time_scale: "slowed: 1.5 ms of signal drawn across the stage"
steps: 6
```

The approved picture is this card's sketch (`p3`) on `bench-work/previews/u028-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> A probe and the instrument input form a divider whose ratio depends on frequency. Adjusted correctly
> it is flat; under-compensated or over-compensated, the waveform on the screen is partly the probe's
> doing, not the circuit's.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Maths Bench — the ×10 probe and the scope input as a compensated divider: 9 MΩ ∥ C_comp in the
>          tip, 1 MΩ ∥ C_in (input plus cable, 90 pF as an example) at the instrument, driven by a 1 kHz square. One
>          curve, the trace as displayed (×10 restored): sq(t)·[1 + 2(a − 1)·exp(−mod(t, T/2)/τ)/(1 + exp(−T/(2τ)))],
>          with sq = 2·step(T/2 − mod(t, T)) − 1, a = 10r/(r + 9), τ = 0.9 MΩ·C_in·(1 + r/9) (90 µs at r = 1),
>          and the slider r = R_tip·C_comp / (R_in·C_in), from 0.3 to 3, flat at 1.
>          Drive: open on three still copies at r = 0.5, 1 and 2, unlabelled (A, B, C) for the ASK; reveal by
>          dragging r slowly 0.5 → 1 → 2 on one curve; finish with animate on r, bounce.
>          Look for: the edge is set by the capacitor ratio and the flat top by the resistor ratio, and only at
>          r = 1 do they agree (C_comp 10 pF; the node then sees 9 pF). At r = 2 the edge jumps to about 2.6× the settled level and droops back; at
>          r = 0.5 it starts near zero and creeps up.
>          Status: needs Maths Bench: the graph `probe-compensation`. Ideal on-circuit version → needs Electronics: square-wave source, oscilloscope instrument
>                  with C_in, probe class with tip capacitance and a C_comp trimmer dial (probe-x10 today has only
>                  r_series), transient solve. Optional needs asset: real scope screenshots of the three cases for a
>                  Figure compare.
> ASK      poe (after the statement) — "One of these is flat. Which one? And what is wrong with the other two?"
>          (A has a rounded leading corner, B is square, C spikes at each edge and droops.)
>          options: B is flat; A's C_comp is too small and C's too large | B is flat; A's C_comp is too large and
>                   C's too small | A is flat; B and C are over-compensated | C is flat; its spike is the circuit's
>                   own overshoot
>          answer: B is flat; A's C_comp is too small and C's too large
>          reveal: drag r from 1 to 2 on the graph — the spike and droop of C grow out of the flat trace; drag to 0.5
>                  and A's rounded corner appears
>          explain: the capacitive half of the divider sets how much of a fast edge gets through and the resistive
>                   half sets where it settles, so a large C_comp passes the edge at more than a tenth and then
>                   relaxes to the tenth.
>          depth: understand    practice: developing models
> FAULT    an over-compensated probe adds an overshoot the circuit does not have (or an under-compensated one hides
>          a real one under a rounded corner) — "is this the circuit or the probe?" (wrap-up reserve; checklist
>          line 19).

- **Insight**: The capacitors set the edge and the resistors set the flat top; only when the two ratios agree is the picture the circuit’s.
- **Kind of knowledge**: *a contrast between two states*, then *a relation between quantities*.
- **Why this bench, and why not a still**: dragging r makes the spike grow out of the flat trace, so the cause is seen and not told.
- **Key variable**: the compensation ratio r.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.95 | 383 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 1.50 | estimate, from the brief's module estimate |
| three stills, then the slider | 1.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.9 / 5.9** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,433 words, 11.0 min; the six cards come to **26.0 min**, about 2 min more with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**The graph** `probe-compensation`: the trace as displayed, ×10 restored, over the true square wave (dashed), −0.25 to 1.25 ms, −4 to +4.
*y = sq(t)·[1 + 2(a − 1)·exp(−mod(t, T/2)/τ)/(1 + exp(−T/(2τ)))]*, sq = ±1 at 1 kHz, *a = 10r/(r + 9)*, *τ = 0.9 MΩ·90 pF·(1 + r/9)*. Slider: *Compensation ratio (r)* 0.3 to 3, 1.

| Trace | r | C_comp | the edge passes at | first level (settled = 1) | τ | the node sees |
|---|---|---|---|---|---|---|
| A | 0.5 | 5 pF | 5.3 % | 0.05 | 85.5 µs | 4.7 pF |
| B | 1 | 10 pF | 10.0 % | 1.00 | 90.0 µs | 9.0 pF |
| C | 2 | 20 pF | 18.2 % | 2.63 | 99.0 µs | 16.4 pF |

The flat top settles at 10.0 % in all three. Beside the graph: the response’s name, the two percentages, C_comp, and what the node sees.
FR: *rapport de compensation, sous-compensée, plate, surcompensée, le front passe à, le palier se stabilise à.* **On the stage**: *Example values: 9 MΩ, 1 MΩ, 90 pF; trimmer in the tip.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 to p3, p4 `[[demo]]` | Three traces: A, B, C · Trois tracés : A, B, C | three small copies, unnamed; no r, no percentage |
| s1 | p5 `[[ask]]`, p6 `[[pause]]` | Which one is flat? · Laquelle est plate ? | as s0; the slider locked |
| s2 | p7 `[[reveal]]`, p8 *"At 1, the trace is flat: that is B"* | Ratios equal: flat · Rapports égaux : plate | r = 1.00; 10.0 % and 10.0 % |
| s3 | p8 *"Drag it up to 2…"* | Too much C_comp: a spike, then a droop · Trop de C_comp : une pointe, puis une descente | r 1 → 2; 18.2 %; 2.63 |
| s4 | p8 *"Drag it down to 0.5…"* | Too little: it starts low and creeps up · Trop peu : il part bas et remonte | r 2 → 0.5; 5.3 %; 0.05 |
| s5 | p9, p10 (held) | Capacitors set the edge, resistors the flat top · Les condensateurs fixent le front, les résistances le palier | r sweeps 0.5 to 2 and back, then rests at 1 |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the chosen copy grows to the full stage, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | r runs 1 → 2, 2 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | r runs 2 → 0.5, 3 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | r bounces 0.5 ↔ 2 once, 6 s, rests at 1 | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; Symbols IEC \| US (IEC) where a circuit is drawn; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: the sliders, until the prediction is in (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the name of the response | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s1. A, B and C carry no value until s2. The reveal is s2 to s4.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the reveal; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Many probes have the screw at the scope end, across the input: there, more capacitance under-compensates. If a student’s own probe behaves the opposite way, that is why. The rule does not change: the two ratios must agree.*
  - FR: *Beaucoup de sondes ont leur vis du côté de l’oscilloscope, en parallèle avec l’entrée : là, plus de capacité sous-compense. Si la sonde d’un étudiant réagit à l’inverse, c’est pour cela. La règle ne change pas : les deux rapports doivent être égaux.*
- **7e. Explore** (B11): the slider r, after s5.

## 8. Faithfulness (the quality bar)

r = R_tip·C_comp/(R_in·C_in) = 9·C_comp/90 pF, so C_comp = 10 pF at r = 1. The edge: C_comp/(C_comp + 90 pF) = 5/95, 10/100, 20/110 = **5.26, 10.00, 18.18 %** ✓. τ = (9 ∥ 1 MΩ)(C_comp + 90 pF) = 0.9 MΩ × 95, 100, 110 pF = **85.5, 90.0, 99.0 µs** ✓. The node sees C_comp in series with 90 pF: **4.74, 9.00, 16.36 pF** ✓. Checked a second way by stepping the circuit through six periods at r = 2: first level **2.626**, and 1.010 at the end of the half period, as the formula gives.

**Sources**: Tektronix, *ABCs of Probes* (read 2026-12-23): tip capacitance 13 pF for a ×10 probe and 100 pF for a ×1 (Table 4.1), compensation at the head or at the scope end (Fig. 1.10), the ringing example and *connect probe ground leads to earth ground only*. Teledyne LeCroy, *Passive Probe Ground Lead Effects* (read 2026-12-23): 20 nH per inch, 10 to 20 nH for a ground spring, about 200 nH for a long lead. RG-58, 101 pF/m: Huber+Suhner, **read as a search extract only** (the download failed). The 90 pF, 20 Ω and 10 pF are example values of ours.

- [x] **Simplification, and what the room is told**: Two resistors and two capacitors; a real probe’s cable is itself resistive and has more parts. Flat here means up to the probe’s own limits (Flow p3).

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U028's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F11 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

The PLAN’s FAULT (verbatim in §1) is s3 or s4 shown without its name, kept for the wrap-up.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step, and of the step that asks.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `probe-compensation`: the trace, three stills, one slider, the values beside it | a Maths work | the Benches lane, from §3 | asked by crossing 2886 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Used here, being built** (Benches’ MTH19c): the readout of an expression. **Asked**: `mod`, `exp` and a step in an authored curve, drawn with true upright edges; three small copies at s0.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p3`), live there with its slider. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- Nothing on the stage names A, B or C as flat, under- or over-compensated before s2.
- At r = 0.5, 1 and 2 the stage reads the row of §3’s table.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
