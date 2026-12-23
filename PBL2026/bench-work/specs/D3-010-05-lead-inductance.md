# D3-010-05: Lead inductance rings on fast transitions

```yaml
id: D3-010-05-lead-inductance
card: "Lead inductance rings on fast transitions"
module: notes/Day03/010-parasitics/en.md
bench: Maths (Graph)
library: "lead-ringing (Maths work, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p5`), live there with its slider"
optional_benches: [Electronics]
real_thing: "a ×10 probe’s ground connection: a spring tip, a 15 cm lead, a 30 cm lead"
minutes: 4.4
card_minutes: 4.4
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F11, D1–D5)
learner_action: poe
predictions: [s2]
seeds: []
key_variable: "the lead’s length, and with it the loop"
time_scale: "slowed: 100 ns of signal drawn across the stage"
steps: 6
```

The approved picture is this card's sketch (`p5`) on `bench-work/previews/u028-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Lead inductance rings on fast transitions. The area of the loop the leads enclose is the parameter we
> sweep.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — a fast edge seen through the probe's ground-lead loop: the loop's L with the probe's tip
>          capacitance (10 pF) and a small damping R (20 Ω): v = 1 − exp(−αt)·[cos(ω_d·t) + (α/ω_d)·sin(ω_d·t)],
>          α = R/(2L), ω_d = √(1/(LC) − α²). The slider is L, labelled by loop: spring tip ≈ 15 nH, 15 cm ground
>          lead ≈ 150 nH, 30 cm ≈ 300 nH (roughly 1 nH per mm of lead), the lead drawn beside the graph to its
>          relative length; "ideal step, ideal scope" on the graph. Drive: spring tip first, then animate L up
>          to the long lead.
>          Look for: the ring frequency 1/(2π√(LC)) falls, about 400 → 130 → 92 MHz, and the ringing swings further
>          and lasts longer, because the damping ratio (R/2)·√(C/L) falls as L grows (0.26 → 0.08 → 0.06).
>          Status: needs Maths Bench: the graph `lead-ringing`. Ideal on-circuit version → needs Electronics: inductor class, a ground-lead L on the
>                  probe set by loop area, fast step source, scope.
> ASK      poe (after the statement) — "As the loop area grows, which way does the ringing move?"
>          options: higher in frequency, and it dies sooner | lower in frequency, and it lasts longer | unchanged — it
>                   belongs to the circuit | it disappears      answer: lower in frequency, and it lasts longer
>          reveal: animate L from the spring tip to the 30 cm lead
>          explain: the loop's inductance and the probe's capacitance form a resonant circuit, so more area means
>                   more L, a lower resonant frequency and less damping from the same resistance.
>          depth: understand    practice: analysing data

- **Insight**: The ringing belongs to the ground lead: make the loop smaller and it goes up in frequency and dies sooner.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the lead grows beside the graph while the ringing drops and lengthens, so the two are seen as one cause.
- **Key variable**: the lead’s length.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.86 | 242 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 1.50 | estimate, from the brief's module estimate |
| the sweep from spring tip to 30 cm | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.4 / 4.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,433 words, 11.0 min; the six cards come to **26.0 min**, about 2 min more with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**The graph** `lead-ringing`: *v = 1 − e^(−αt)·[cos(ω_d·t) + (α/ω_d)·sin(ω_d·t)]*, α = R/(2L), ω_d = √(1/(LC) − α²), C = 10 pF, R = 20 Ω; 0 to 100 ns, 0 to 2; the true level dashed. Slider: *Lead length, at 1 nH per mm (L)* 15 to 300 mm.
**Beside it, the lead**, drawn as a circle of its own length, the area inside shaded.

| Connection | L | rings at | overshoot | fades to 5 % in | damping ratio |
|---|---|---|---|---|---|
| spring tip | 15 nH | 397 MHz | 43 % | 4.5 ns | 0.26 |
| 15 cm lead | 150 nH | 130 MHz | 77 % | 45 ns | 0.08 |
| 30 cm lead | 300 nH | 92 MHz | 83 % | 90 ns | 0.06 |

**On the stage**: *Ideal step, ideal scope. 10 pF; 20 Ω as an example; 1 nH per mm is a rule of thumb.* · *Échelon idéal, oscilloscope idéal. 10 pF ; 20 Ω à titre d’exemple ; 1 nH par mm est une règle approchée.*
FR: *longueur du fil de masse, oscille à, dépassement, amortissement, pointe à ressort.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2 | The ground lead makes a loop · Le fil de masse forme une boucle | the lead at 15 mm; no trace |
| s1 | p3 `[[demo]]` | Spring tip: a short, fast ring · Pointe à ressort : une oscillation brève et rapide | 15 nH; the trace; 397 MHz |
| s2 | p4 `[[ask]]`, p5 `[[pause]]` | A bigger loop: which way does the ringing move? · Une boucle plus grande : dans quel sens vont les oscillations ? | as s1; the slider locked |
| s3 | p6 `[[demo]]`, p7, p8 `[[reveal]]` | 15 cm: 130 MHz, and it lasts longer · 15 cm : 130 MHz, et cela dure plus longtemps | 15 → 150 mm; 130 MHz; 45 ns |
| s4 | p7 *"to 30 cm"*, p8 | 30 cm: 92 MHz, longer still · 30 cm : 92 MHz, encore plus long | 150 → 300 mm; 92 MHz; 90 ns |
| s5 | p9 *"The fix is a small loop…"* | Keep the loop small, and clip to ground only · Une petite boucle, et la pince à la masse seulement | 300 → 15 mm; the words *ground only: usually mains earth* |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the trace draws, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the lead and the trace change together, 2 s | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the lead and the trace change together, 2 s | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | back to 15 mm, 1.5 s | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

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
| The picture | yes | the ring frequency | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s2; s3 and s4 are its reveal.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the reveal; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *1/(2π√(LC)) gives 411 MHz for the spring tip; the damped trace rings at 397, hence "about 400". A 100 MHz scope hardly shows any of this: ringing on the screen needs a fast edge and a fast scope. And never float the scope to clip onto a live point: use a differential probe.*
  - FR: *1/(2π√(LC)) donne 411 MHz pour la pointe à ressort ; le tracé amorti oscille à 397, d’où « environ 400 ». Un oscilloscope de 100 MHz n’en montre presque rien : il faut un front rapide et un oscilloscope rapide. Et ne jamais isoler l’oscilloscope de la terre pour pincer un point sous tension : utilisez une sonde différentielle.*
- **7e. Explore** (B11): the slider, after s5.

## 8. Faithfulness (the quality bar)

1/(2π√(LC)) = 410.9, 129.9, 91.9 MHz; damped: **397.0, 129.5, 91.7 MHz** ✓. ζ = (R/2)√(C/L) = **0.258, 0.082, 0.058** ✓. Overshoot 43.2, 77.3, 83.4 %; 3/α = 4.5, 45, 90 ns ✓. **Against a source**: Tektronix states that an 11 pF probe with a 6-inch lead rings at about 140 MHz; at 20 to 25 nH per inch the formula gives 139 to 124 MHz ✓.

**Sources**: Tektronix, *ABCs of Probes* (read 2026-12-23): tip capacitance 13 pF for a ×10 probe and 100 pF for a ×1 (Table 4.1), compensation at the head or at the scope end (Fig. 1.10), the ringing example and *connect probe ground leads to earth ground only*. Teledyne LeCroy, *Passive Probe Ground Lead Effects* (read 2026-12-23): 20 nH per inch, 10 to 20 nH for a ground spring, about 200 nH for a long lead. RG-58, 101 pF/m: Huber+Suhner, **read as a search extract only** (the download failed). The 90 pF, 20 Ω and 10 pF are example values of ours.

- [x] **Simplification, and what the room is told**: One inductor, one capacitor, one resistor. Inductance follows the loop’s shape as well as the lead’s length: laid flat against the probe, the same lead has less. The circle shows length and area together, not how a lead is really held.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U028's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F11 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN.*

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step, and of the step that asks.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `lead-ringing`: the trace, one slider, the lead drawn beside it | a Maths work | the Benches lane, from §3 | asked by crossing 2886 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Used here, being built** (Benches’ MTH19c): the readout of an expression. **Asked**: a small shape beside the graph whose size follows the slider; if it cannot, three stills of the lead at 15, 150 and 300 mm.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p5`), live there with its slider. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- No second trace shows before s3.
- The stage says *Ideal step, ideal scope* at every step with a trace.
- The words *ground only* are on the stage at s5.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
