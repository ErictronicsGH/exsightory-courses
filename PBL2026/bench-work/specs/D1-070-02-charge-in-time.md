```yaml
id: D1-070-02-charge-in-time
card: "The capacitor has to charge in time"
module: notes/Day01/070-adc-input/en.md
bench: Animation                  # owner, 2026-10-20; shape settled by Benches in crossing 505 (2026-10-21)
library: "adc-sampler (a 2D scene library: the source, the inside of the pin, the converter, plots (a) and (b) and the readouts, all on one clock), played by this card's sequence library (working name `adc-charge-in-time`; the names are Benches'). Benches' units B054 (the scene, cards 2, 3, 4) and B055 (cards 1, 5, 7, 8). This spec DEFINES the scene for all seven cards (§3)"
dimensions: 2D
stand_in: "Plot (`sampler-charge`: the PLAN's two linked plots with R_s, C_s and t_acq sliders), §13"
optional_benches: [Electronics]   # the PLAN's ideal on-circuit demo (deferred: the Electronics Bench is in development)
real_thing: "the analog input of a 12-bit MCU SAR converter on a 3.3 V reference: a sampling switch of about 1 kΩ, a sampling capacitor of about 10 pF, a 1 µs acquisition window and 1 µs of conversion (500 kS/s), driven by a source of 1, 10 or 50 kΩ; drawn in IEC 60617 symbols, unbranded"
minutes: 2.7                      # the scene is up for the whole card (§2)
card_minutes: 2.7
status: spec-ready                # P1, P2, P3 decided 2026-12-22 (§14)
learner_action: none              # the PLAN has no ASK on this card; ANALOGY and FAULT are §7 and §9
predictions: []
seeds: []
key_variable: "the capacitor's voltage when the window closes, against the input: read as volts on (a) and as codes short on (b)"
time_scale: "slowed 2 500 000 × at the bench's 1× (1 µs plays in 2.5 s), stated on the stage; it follows the Speed control"
steps: 8                          # s0–s7, one per Flow paragraph, as the approved brief page
```

**Written 2026-12-22 (U016)** to the shape Benches settled in crossing 505: one scene, `adc-sampler`, with its two plots
inside it; a sequence library per card; codes exact on a code edge; controls written as quantities with ranges. The stops
are the ones the owner approved on the brief page (`bench-work/previews/u016-preview.html`, card 2). No Plot Bench
extension is asked (no X10, X12 or X13). The owner's decisions of 2026-10-20 are applied, not re-asked: F1 (the class,
not a chip), F5 (*2047 or 2048* on the edge), F7 (the full-scale ghost on (b)), IEC symbols, no charge dots.

## 1. What the room must understand

- **Statement** (verbatim): *The switch closes for a fixed acquisition window. The sampling capacitor charges through the
  switch's resistance and the source's own impedance, and it may not get there.*
- **SHOW** (verbatim from the PLAN): *(centrepiece) Plot — Demo #2, the switched-capacitor sampler, as two linked plots.
  (a) v_C(t) = V·(1 − e^(−min(t, t_acq)/τ)) with τ = (R_s + R_on)·C_s and V = 1.65 V, held flat once the window closes;
  (b) the zoom: the shortfall in LSB, 2048·e^(−min(t, t_acq)/τ), on a logarithmic axis, 0.1 to 4,096 LSB, with a ½-LSB line (owner, 2026-12-22: on a linear 0 to 20 LSB the values that
  matter could not be seen). Sliders: R_s (0 to 100 kΩ), C_s (2 to 20 pF, 10 pF), t_acq (0.1 to 5 µs, 1 µs); R_on = 1 kΩ. The capacitor starts at 0 V (the previous
  channel was at ground).* The PLAN names Plot (written before the owner chose the Animation Bench); the Plot block is the
  stand-in (§13).
- **Drive** (verbatim): *in order: R_s = 1 kΩ (settles long before the window closes) → 10 kΩ (just inside ½ LSB, 0.23 LSB
  short) → 50 kΩ (freezes about 290 LSB short); then hand the same plot to the next cards: the window down (Faster makes it
  worse), then up (Fix one).*
- **Look for** (verbatim): *on (a) the 50 kΩ curve looks almost there; on (b) it is nearly 300 codes short.*
- **Full-scale ghost** (verbatim, ACCURACY F7): *(b) also carries the full-scale step (0 → 3.3 V), 4096·e^(−min(t,
  t_acq)/τ), dashed: the ½-LSB rule's case. "Only just" (card 2, 0.46 LSB at 10 kΩ) and card 7's crossing at 4.6 µs are
  read on it; the half-scale curve gives 0.23 LSB and crosses at 4.24 µs.*
- **Status** (verbatim): *ready (Plot: exp, min) · the ideal on-circuit demo needs Electronics: analog switch with R_on, a
  clock/pulse source for the window, a capacitor transient solve with a scope trace, and an ADC-input block with a code
  readout.*
- **Insight**: *the capacitor approaches the input ever more slowly, so a curve that looks finished in volts can still be
  hundreds of codes short when the window closes; what decides it is how many time constants the window holds.*
- **Kind of knowledge**: *a process through stages* (close, charge, freeze, convert) and *a relation between quantities*
  (R_s against the shortfall). Card test → Animation. B17 applies (three sources compared on one scale, earlier runs kept
  as ghosts); B15 applies (the circuit above its plots, one clock); B18, B19 do not.
- **Why this bench, not a still**: the point is a race between a curve and a closing window. A still shows where the curve
  ended, not that it was still moving when the switch opened. The circuit, plot (a), plot (b) and the code have to move on
  one clock so the room sees one event four ways.
- **Key variable**: v_C at the instant the window closes.

## 2. Time

The Flow is **342 words = 2.63 min** at 130 wpm (p0 66, p1 14, p2 52, p3 58, p4 66, p5 30, p6 33, p7 23).

| Beat | Minutes | Source of the number |
|---|---|---|
| s0: p0 *"This is a **dynamic error**…"* (66), the scene at rest | 0.51 | 66 ÷ 130 |
| s1: p1 *"[[demo]] Plot Bench: the switched-capacitor model…"* (14: a direction, read as the cue) | 0.11 | 14 ÷ 130 |
| s2: p2 *"Here is that capacitor…"* (52) over one sample at 10 kΩ (5 s of motion) | 0.40 | 52 ÷ 130; the run ends under the words |
| s3: p3 *"The capacitor charges through the switch's 1 kΩ…"* (58), the τ marks | 0.45 | 58 ÷ 130 |
| s4: p4 *"How close is close enough?…"* (66), the ½-LSB marks and the full-scale ghost | 0.51 | 66 ÷ 130 |
| s5: p5 *"[[demo]] Start with a 1 kΩ source…"* (30) | 0.23 | 30 ÷ 130 |
| s6: p6 *"Now 10 kΩ…"* (33) | 0.25 | 33 ÷ 130 |
| s7: p7 *"Now 50 kΩ…"* (23) | 0.18 | 23 ÷ 130 |
| Motion not covered by speech | 0 | every run is 5 s at 1× (2 µs); the shortest paragraph over a run is p7, 10.6 s |
| Set-up (the scene appears) | 0.1 | estimate |
| **Card total / of which on the bench** | **2.7 / 2.7** | |

Long paragraphs fall on held states or on a run that ends inside them (B13). The PLAN's ANALOGY is not in the Flow: it is
the presenter's option (§7d), not timed.

**Module check (D1·070, `targetMinutes: 45`).** The Flow is 1,796 words = 13.8 min.

| Card | Minutes | Spec |
|---|---|---|
| 1 The ADC input is a switch and a capacitor | 3.1 | `D1-070-01` (3.0 there; p7 is 35 words, not 31: +0.07) |
| 2 The capacitor has to charge in time | 2.7 | this spec |
| 3 A source that cannot settle reads low | 2.7 | `D1-070-03` |
| 4 Faster makes it worse | 1.7 | `D1-070-04` |
| 5 One capacitor, many inputs | 1.7 | `D1-070-05` |
| 6 The maximum source impedance | 2.3 | `D1-070-06` |
| 7 Fix one: a longer acquisition time | 2.1 | `D1-070-07` |
| 8 Fix two: a buffer | 3.3 | `D1-070-08` |
| **Module** | **≈ 19.6 of 45** | about 25 min unused: reported (the brief's F3, decided 2026-10-20: noted, left) |

## 3. The scene: `adc-sampler` (defined here for cards 1, 2, 3, 4, 5, 7 and 8)

One scene library. Each card's sequence sets its parameters per stop. The look, the sizes and where each control sits are
settled in Benches' brief with the owner (505); this section says **what is on the stage, with what values, computed how**.

### 3a. Parts

| id | Part | Value and range | Source |
|---|---|---|---|
| `source` | The source on the board, one of three kinds: **thevenin** (a voltage V behind R_s), **divider** (R1 over R2 on a supply, drawn as two resistors; the scene shows its open-circuit voltage and output resistance), **follower** (a divider into an op-amp voltage follower, output resistance R_out) | V 0–3.3 V (1.65 V on this card); **R_s 500 Ω–270 kΩ** (505 d; the PLAN's slider said 0–100 kΩ, the wider range carries card 3's dividers); divider R1, R2 1 kΩ–270 kΩ, supply 3.3–12 V; R_out 100 Ω | PLAN; card 3; 505 |
| `pin`, `pad` | The MCU's pin and the pad inside it; the chip's outline dashed, *inside the MCU* | — | card 1 (F4, decided) |
| `mux` | The multiplexer and sample switch: one blade for the selected channel, the other channels' blades open beside it. `channels` 1 or 4 | closed for t_acq, open for t_conv | PLAN, card 1; card 5 |
| `ron` | The switch's on-resistance | **R_on 1 kΩ** (fixed on every card; range 0.2–5 kΩ for Explore) | the course's model |
| `cs` | The sampling capacitor to ground | **C_s 10 pF**, range 2–20 pF (PLAN) | the course's model |
| `conv` | The comparator and, thin, the D/A and SAR logic behind it, labelled *the conversion: D1·080* | 12 bits, 3.3 V, truncating; t_conv 1 µs | the course's model; `D1-070-01` F4 |
| `code` | The code readout beside the converter: **code** (large) and *ideal n* (small) | exact on a code edge (§3c) | 505 (c); F5 |
| `fw` | The MCU's firmware rows (as `ldr-chain`'s): **acquisition window t_acq 0.5–5 µs** (default 1 µs; the PLAN's slider said 0.1–5 µs) and **sample rate** = 1 ÷ (t_acq + t_conv), read-only | 500 kS/s at 1 µs + 1 µs | 505 (d); card 7 p5 |
| `plot-a` | (a) the capacitor's voltage v_C against time, with the input dashed and the window shaded | x 0 to the sample's length (2 µs here; 6 µs on cards 3 and 7; 8 µs on card 5); y 0–2 V (0–3.5 V when the input is above 1.9 V) | PLAN (a) |
| `plot-b` | (b) the shortfall in LSB against the same time axis, with the ½-LSB line and the full-scale ghost | y **logarithmic, 0.1 to 4,096 LSB** (decided 2026-12-22, P1); gridlines at 0.1, 1, 10, 100, 1,000 and 4,096 LSB; the decay is a straight line, one equal step down per τ; a value under 0.1 LSB rests on the axis's floor and is written (*< 0.01 LSB*); every curve's end value is written beside it | PLAN (b); F7 |
| `playhead` | One vertical line through (a) and (b), and the switch's blade, on one clock | — | 505 |
| `readouts` | τ · time constants in the window · current into C_s · v_C · shortfall · code (with ideal) · sample rate | §3c | 505 |

**Meet the parts** (B3), one line each: *source — what you built: a voltage behind its own resistance* · *switch — closes
for the acquisition window, then opens* · *R_on — the switch's own resistance* · *C_s — the sampling capacitor: what the
converter measures* · *converter — turns the held voltage into a code* · *(a) — the capacitor's voltage during one sample*
· *(b) — how many codes short it is*.

### 3b. Parameters a sequence sets (the names are Benches'; the quantities are fixed here)

| Quantity | Meaning | This card |
|---|---|---|
| source kind and values | thevenin (V, R_s), divider (supply, R1, R2), follower (supply, R1, R2, R_out) | thevenin, 1.65 V; R_s 10 kΩ, then 1, 10, 50 kΩ |
| R_on, C_s | as §3a | 1 kΩ, 10 pF |
| t_acq, t_conv | window and conversion time | 1 µs, 1 µs |
| start | the capacitor's voltage before the first sample | 0 V (*the previous channel was at ground*) |
| samples | how many samples run, and on which channel each | 1 |
| channels | 1 or 4 (card 5) | 1 |
| reveal | how much of the pin's inside is drawn (card 1's build-up) | all |
| marks | the τ marks (1 τ, 2 τ, 5 τ on (a)); the ½-LSB marks (where each curve of (b) crosses ½ LSB) | s3: τ; s4: ½ LSB |
| full-scale ghost | (b) also draws 4096·e^(−min(t, t_acq)/τ), dashed, labelled *full-scale step, 0 → 3.3 V* | from s4 on |
| ghosts | earlier runs kept grey and dashed on (a) and (b), each tagged with its value; cleared by Reset | s6: 1 kΩ; s7: 1 kΩ, 10 kΩ |

### 3c. The model (every number on the stage is computed by the scene from it)

- τ = (R_s + R_on)·C_s. In the window, v_C(t) = V + (v₀ − V)·e^(−t/τ), where v₀ is what the capacitor held when the switch
  closed; after the window it is held. The capacitor keeps its charge between samples. No transient engine.
- Shortfall (LSB) = (V − v_C) ÷ LSB, LSB = 3.3 V ÷ 4096 = 0.8057 mV. The ghost of (b) is the same law from a full-scale
  step: 4096·e^(−min(t, t_acq)/τ).
- **Code**, truncating, computed in integers (505 c): ⌊V ÷ LSB − shortfall⌋, the shortfall in LSB. **On a code edge** (V ÷ LSB is a whole
  number K, as 1.65 V = 2048.000 LSB) with the capacitor within 0.01 LSB of the input, from below or from above (card 5's
  CH3 arrives from 3.00 V), the readout says
  ***K − 1 or K*** (*2047 or 2048*): the owner's F5. 0.01 LSB is the readout's own floor. Further below the input it
  says K − 1 − ⌊shortfall⌋ (0.23 LSB → 2047); further above, K + ⌊excess⌋ (card 5's fault: 2048 + 235 = 2283). Decided 2026-12-22 (§14 P2): the 0.01 LSB threshold is this spec's; 505 left it unsaid.
- Current into C_s = (V − v_C) ÷ (R_s + R_on): a readout, and an arrow with its value at the switch while it is closed. No
  charge dots or glows (owner, 2026-10-20; 505).
- Sample rate = 1 ÷ (t_acq + t_conv).

### 3d. Colours, labels, strings

| Thing | Colour (role) | Second channel |
|---|---|---|
| Switch closed, acquiring; v_C on (a); the window's shading | teal | the blade on its contacts; the words *acquire* |
| Switch open, holding | amber | the blade raised; *hold · convert* |
| The input | azure | dashed; *input 1.65 V* written on it |
| The shortfall on (b) | amber | the solid curve of (b); its end value written beside it |
| The ½-LSB line | rose | dashed; *½ LSB* written on it |
| The full-scale ghost; the τ marks | violet | long dashes; *full-scale step, 0 → 3.3 V: n LSB* |
| Earlier runs (ghosts) | grey | short dashes; each tagged (*1 kΩ*, *10 kΩ*) |
| The code | lime | the large number in its box |

One meaning per colour across the seven cards. Values sit beside their element (B14, B16): R_s, R_on, C_s on their parts;
t_acq and the rate on the firmware rows; the end values on the curves.

**Strings** (`{en, fr}`; numbers and units never translated, '.' decimal; French drafts for the owner's review):

| en | fr |
|---|---|
| inside the MCU · pin · pad | à l'intérieur du microcontrôleur · broche · plot |
| acquire · hold · convert | acquisition · maintien · conversion |
| window closes · 1.00 µs | fin de la fenêtre · 1.00 µs |
| (a) capacitor voltage · input 1.65 V | (a) tension du condensateur · entrée 1.65 V |
| (b) shortfall, LSB (12 bits, 3.3 V) | (b) écart, LSB (12 bits, 3.3 V) |
| ½ LSB · full-scale step, 0 → 3.3 V | ½ LSB · échelon pleine échelle, 0 → 3.3 V |
| 288 LSB short · < 0.01 LSB | 288 LSB en dessous · < 0.01 LSB |
| time constants in the window · current into C_s · shortfall | constantes de temps dans la fenêtre · courant dans C_s · écart |
| code · ideal 2048 · 2047 or 2048 | code · idéal 2048 · 2047 ou 2048 |
| acquisition window · sample rate | fenêtre d'acquisition · cadence d'échantillonnage |
| time slowed 2 500 000 × | temps ralenti 2 500 000 × |
| a model of the input: protection diodes and pin capacitance omitted | un modèle de l'entrée : diodes de protection et capacité de la broche omises |
| the capacitor starts at 0 V: the previous channel was at ground | le condensateur part de 0 V : la voie précédente était à la masse |

**Framings** (B18): *Home* (circuit over plots); *Circuit*; *(a)*; *(b)*.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

| # | id | Flow paragraph (first words) | What changes: the step's one sentence (`say`) | Overlay | Presenter's control |
|---|---|---|---|---|---|
| 0 | `s0-at-rest` | p0 *"This is a **dynamic error**…"* | The source, 1.65 V behind 10 kΩ, at the pin; the switch open, the capacitor at 0 V. | *1.65 V · R_s 10 kΩ · C_s 10 pF* | (the scene is up) |
| 1 | `s1-the-model` | p1 *"[[demo]] Plot Bench: the switched-capacitor model…"* | Under the circuit, two plots on one clock: the capacitor's voltage, and how many codes short it is. | *(a) · (b)* | Next |
| 2 | `s2-one-sample` | p2 *"Here is that capacitor…"* | The switch closes for 1 µs: the capacitor charges towards 1.65 V from 0 V, then holds; the flat value is what the converter gets. | *window 1 µs* | Next (plays the sample) |
| 3 | `s3-time-constant` | p3 *"The capacitor charges through the switch's 1 kΩ…"* | τ is 11 kΩ × 10 pF = 110 ns: 63 % after one, 86 % after two, 99.3 % after five. | *τ = 110 ns · 63 % · 86 % · 99.3 %* | Next (replays with the marks) |
| 4 | `s4-half-an-lsb` | p4 *"How close is close enough?…"* | Half an LSB is one part in 8,192 of full scale: a full-scale step needs ln 8192 ≈ 9 time constants. | *½ LSB · 9.0 τ* | Next (replays with the ½-LSB marks and the full-scale ghost) |
| 5 | `s5-1k` | p5 *"[[demo]] Start with a 1 kΩ source…"* | 1 kΩ: τ is 20 ns, the window holds fifty of them, and the curve is flat long before it closes. | *1 kΩ · τ 20 ns · 50 τ* | Next |
| 6 | `s6-10k` | p6 *"Now 10 kΩ…"* | 10 kΩ: τ is 110 ns, the window holds about nine; the full-scale step ends just under half an LSB. | *10 kΩ · τ 110 ns · 9.1 τ · 0.46 LSB* | Next |
| 7 | `s7-50k` | p7 *"Now 50 kΩ…"* | 50 kΩ: on (a) it looks nearly there; on (b) it froze 288 codes short. | *50 kΩ · τ 510 ns · 2.0 τ · 288 LSB short · code 1759* | Next leads to card 3 |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2) | Cue and its second channel | Hold | Reduced motion | Still |
|---|---|---|---|---|---|---|
| 0 | none | 0 | the source and the open blade labelled | hold | whole | at rest |
| 1 | plots (a) and (b) appear, empty, under the circuit | 0 | their titles | hold | whole | — |
| 2 | the blade closes; the playhead runs 0 → 2 µs (5 s at 1×); v_C rises on (a), the shortfall falls into (b); at 1 µs the blade opens and both go flat; the code appears | 2 (playhead, blade) | the window's shading ends where the blade opens; *window closes · 1.00 µs* | hold at its end | the finished curves and the code | one sample, 10 kΩ |
| 3 | the same run replays; three violet marks land on (a) at 110, 220 and 550 ns | 2 | each mark tagged *1 τ · 63 %*, *2 τ · 86 %*, *5 τ · 99.3 %* | hold | whole | the τ marks |
| 4 | the same run replays; on (b) the full-scale ghost is drawn dashed; marks where each curve crosses ½ LSB: 915 ns (the 1.65 V step, 8.3 τ) and 991 ns (the full-scale step, 9.0 τ) | 2 | rose and violet marks, each with its words | hold | whole | the ½-LSB rule |
| 5 | R_s set to 1 kΩ on the part; one sample runs | 2 | the part's value changes; τ and *50 τ* in the readouts | hold | whole | 1 kΩ |
| 6 | the 1 kΩ run stays as a grey ghost; R_s 10 kΩ; one sample runs | 2 | the ghost's tag *1 kΩ*; the ghost's end value on (b): 0.46 LSB under the ½-LSB line | hold | whole | — |
| 7 | both earlier runs stay as ghosts; R_s 50 kΩ; one sample runs; on (b) its line stops at 288 LSB, nearly three decades above the ½-LSB line | 2 | the three curves together on (a); the code 1759 beside *ideal 2048* | hold | whole | the three sources |

Five stills (s0, s2, s3, s4, s7). Nothing flashes (B8). Every stop opens at its first frame and Play runs it (memory
`views-arrive-at-first-frame`). The time scale is on the stage and follows Speed (A5).

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, one press per stop; the wall draws the transport flat (*stop n of 8*).
The learner in Study Mode and Scope.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | Previous · Next · *stop n of 8* · the stop's title · *Open details* |
| View (details) | everyone | the bench's transport (Previous, Play, Replay, Reset, Next, the scrubber snapping to the eight stops), Speed 0.25×–2× (1×), Autoplay (off), Symbols IEC \| US (B064), EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | Explore after s7 (§7e): **R_s 500 Ω–270 kΩ** on the source part, **t_acq 0.5–5 µs** on the firmware row, **C_s 2–20 pF** on the capacitor; ink |
| Authoring | authors | the sequence's stops and the scene's parameters per stop |

- **The presenter's strip** (B20): the next stop's `say`; the teacher tip (§7d); keys → ← R.
- **Study Mode and Scope**: the same eight stops, learner-paced; Explore unlocks after s7; Reset clears the ghosts.
- **Phone** (C6): the circuit, then (a), then (b), stacked at full width; the readouts in two columns under them.
- **Locked for this card**: Explore until s7 has played.

Where a control is left as a bench control rather than on a part, the owner's rule holds: one row, each labelled on top in
words with the symbol in parentheses and its value at the right (memory `sliders-side-by-side`).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Stops | yes | the stop's title | the eight stops; *Stills* |
| Parts | yes | the pinned part, e.g. *Shortfall* with **288 LSB** | §3a's parts with their values |
| Cues | yes | — | marks and ghosts on/off; the legend of §3d |
| Compare | no (ghosts carry it) | — | — |
| Explore | yes, after s7 | — | R_s, t_acq, C_s |
| Ink | yes | — | laser, ink |
| Views, Section, Ask | no | — | 2D; no ASK on this card |

Identity bar: *The capacitor has to charge in time · Holding · stop n of 8 · Slowed 2 500 000 ×*. Legend card: §3d's
colours and the two labels of §8 (A6).

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: none on this card.
- **7b. Prediction on the bench**: none. (Card 3 asks its poe on this same scene.)
- **7c. After**: in Study, done = the eight stops seen.
- **7d. Teacher tip** — the PLAN's **ANALOGY**, verbatim, on the presenter's strip at s3: *Filling a bucket through a hose
  while a door closes on a timer: the hose's bore is the resistance, the bucket the capacitance, the timer the window. It
  breaks usefully: a real bucket fills at a steady rate, but this one fills ever more slowly as it nears the brim, so
  "nearly full" can still be hundreds of codes short.* And at s7: *Ask the room to read the 50 kΩ result on (a) first
  (86 % of the way), then on (b).*
- **7e. Explore** (B11): after s7, R_s, t_acq and C_s (§5). The PLAN's *"then hand the same plot to the next cards"* is
  cards 4 and 7's own sequences on this scene.

## 8. Faithfulness (the quality bar)

**Every number, recomputed** (Node, 2026-12-22; the course's models, `course-accuracy.md` §3):

- LSB = 3.3 ÷ 4096 = 0.80566 mV; 1.65 V = **2048.000 LSB** (on the 2047|2048 edge).
- ½ LSB = 1 part in 8,192 of full scale ✓; ln 8192 = **9.011** (*"about 9 τ"* ✓); (N + 1)·ln 2 ✓. For the 1.65 V step:
  ln 4096 = **8.318 τ**.
- 1 − e⁻¹ = 63.2 %, 1 − e⁻² = 86.5 %, 1 − e⁻⁵ = 99.33 % (*"63 %… 86 %… 99.3 %"* ✓). At 10 kΩ the marks sit at 110, 220,
  550 ns and 1.043, 1.427, 1.639 V.

| R_s | τ | τ in 1 µs | v_C held | Shortfall, 1.65 V step | Full-scale ghost | Code | First current |
|---|---|---|---|---|---|---|---|
| 1 kΩ | 20 ns ✓ | 50 ✓ | 1.650000 V | 4 × 10⁻¹⁹ LSB | 8 × 10⁻¹⁹ LSB | **2047 or 2048** | 825 µA |
| 10 kΩ | 110 ns ✓ | 9.09 (*"about nine"* ✓) | 1.649814 V | **0.231 LSB** | **0.462 LSB** (*"just under half an LSB. Only just."* ✓, F7) | 2047 | 150 µA |
| 50 kΩ | 510 ns | 1.96 | 1.41777 V (85.9 %: *"looks nearly there"* ✓) | **288.25 LSB** (*"nearly 300 codes short"* ✓) | 576.5 LSB | **1759** | 32.4 µA |

- The ½-LSB crossings at 10 kΩ: 8.318 × 110 = **915 ns** (the 1.65 V step), 9.011 × 110 = **991 ns** (the full-scale
  step, 9 ns before the window closes).
- **F7 re-checked on this card**: the Flow's *"it finishes just under half an LSB. Only just."* (p6) is read on the
  full-scale ghost (0.462 against 0.500); the room's own 1.65 V curve ends at 0.231. Both are drawn and tagged at s6.

**Simplifications and their labels** (A6), the words on the stage: *a model of the input: protection diodes and pin
capacitance omitted*; *the capacitor starts at 0 V: the previous channel was at ground*; *time slowed 2 500 000 ×*; on the
ghost, *full-scale step, 0 → 3.3 V*.

**Section D** (Animation, circuit and plot rows): the mechanism is the real one (a sampling switch charging a capacitor,
then opening); values are the course's model, sourced in `D1-070-01` §8 (a 12-bit MCU SAR input of about 1 kΩ and 8 pF;
a sample-and-hold capacitor of 14 pF); curves are computed, never drawn by hand; both plots share one time axis; (a)'s
axis starts at 0 V, (b)'s at 0 LSB; IEC symbols.

**A1–A8**: A1 ✓ · A2 ✓ (truncating; the half-scale and full-scale steps both drawn and named) · A3 ✓ (1.65 V on the edge;
*only just* checked: 0.462 against 0.5) · A4 ✓ (card 4's *"only just settled"* and card 7's 4.6 µs read on this card's
ghost) · A5 ✓ · A6 ✓ (four labels) · A7 ✓ (`D1-070-01` §8) · A8 ✓.

## 9. Faults and non-ideal behaviour

- **PLAN FAULT** (verbatim): *Converted back-to-back on one channel, the capacitor starts from the last sample and the
  error nearly vanishes; enable a second channel and it returns. "It changed when I added a sensor."* The scene's model
  does this by itself (the capacitor keeps its charge). It is **shown on card 3** (its last stop: 1759 → 2007 → 2042, then
  1759 every time with a channel at 0 V between). On this card it is reachable in Explore: *samples: 3*.
- Not modelled, and labelled: protection diodes, pin capacitance, charge injection, R_on's change with the input voltage,
  droop while holding (0.012 LSB in 1 µs at 100 pA, `D1-070-01` §9).

## 10. Accessibility, legibility and print

- Wall (C2): the readouts, the end values on the curves and the code at the Canvas's floor size or above, 7:1; checked at
  1920 × 1080 and 1024 × 768, English and French.
- **Legibility of (b)** (gate 4): on the log axis, 0.1 to 4,096 LSB, every value the Flow turns on is a position on the
  plot: ½ LSB, 0.46 and 0.23 LSB sit 0.04 and 0.34 of a decade apart (about 2 and 20 px on a 300 px plot, so the end
  values are still written beside the curves), and 21.7, 177, 288 and 1,042 LSB are one to three decades above the line.
  A linear 0–20 LSB axis put the first three within 4 px of the floor and the rest off its top (P1, decided).
- Reduced motion (C3): every stop lands on its finished curves, marks and code.
- Colour (C4): §3d's second channels; (a) and (b) read in greyscale.
- Keyboard (C5): → ← R, Space.
- Print (C8): the five stills with their `say` and the table of §8.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `adc-sampler`, the scene library (§3), English and French | Animation Bench scene library in `C:\ExSightory\src\exsight-benches\benches\animation\libraries\` | the Benches lane (B054), after its brief to the owner | taken in 505; not built |
| This card's sequence (eight stops, §4) | Animation Bench sequence library | the Benches lane (B054) | taken in 505; not built |
| The Plot stand-in `sampler-charge` (§13) and the card's `plot` block | `en.md` | the author | to write when the course's blocks are written |

## 12. Bench capabilities this needs

**Animation Bench**: next and hold, back, the stop list, the scrubber, replay, keys, stills, meet the parts, "what
changes", overlays, values beside their element, the teacher tip, print, labels, Explore with controls on the library's
hardware (exist: `ldr-chain`), ghosts cleared by Reset, a stated time scale that follows Speed, reduced motion, the phone
layout, the EN | FR switch, the Symbols switch (B064, taken; not raised again). A scene that draws its own plots under
its circuit on its own clock: **settled by 505 (a)**. Nothing is asked of the Plot Bench.

**Not this bench's**: the Electronics Bench's on-circuit version (the PLAN's Status) stays deferred.

**Benches answered 2778 and 2781 on 2026-12-22**: this spec fits the scene `adc-sampler` (their unit B054, after `dc-chain`; not built). Every number was recomputed and
holds. Plot (b) is logarithmic as written; a value under the 0.1 LSB floor rests on it with its value written, and *< 0.01 LSB* below that.

**Benches, 2026-12-23 (2865)**: `adc-sampler` **0.1.0** is released and Animation Bench **0.39.0** carries it. Every setting §4a needs exists; add `focus` per step (`circuit`, `a`, `b`), so a phone opens the right graph. The stand-in stays until Studio and Scope have 0.39.0.

## 13. Stand-in for the lecture

**A Plot block, `sampler-charge`**, ready today (`exp`, `min`, `floor`, sliders, markers). x is time in µs, 0–2;
sliders R (R_s, kΩ, 0–100, 10), C (C_s, pF, 2–20, 10), T (t_acq, µs, 0.1–5, 1):

- (a) *y = 1.65·(1 − exp(−min(x, T) ÷ ((R + 1)·C ÷ 1000)))*, y 0–2 V, with *y = 1.65* dashed;
- (b) *y = 2048·exp(−min(x, T) ÷ ((R + 1)·C ÷ 1000))*, y logarithmic 0.1–4,096, with *y = 0.5* dashed and the ghost *y = 4096·exp(…)*.

It keeps the *Look for*, the three sources and every number of §8. It loses the circuit and the switch (the cause), the
playhead, the ghosts of earlier runs (the presenter moves the slider and the curve replaces itself), the code readout and
the *2047 or 2048* edge. The Flow needs no change while it stands in: p1 and p2 name the Plot Bench (see §14 P3 for the
day the scene replaces it). The Plot cannot become the scene's source; nothing is drawn twice.

Since 2026-12-18 Plot and Equation are instruments of the **Maths Bench** (the owner's move; Benches' answer to crossing
526). The stand-in is then that bench's Graph instrument; its field names are read from the released instrument when the
course's blocks are written (Maths 0.2.0 is not released yet).

## 14. Findings for the owner

No accuracy finding is open on this card: F5 and F7 are re-checked here (§8). Three proposals:

- **P1 — Proposal: a logarithmic axis for (b).** The PLAN's (b) is linear, 0 to 20 LSB. On it the numbers the Flow turns
  on cannot be seen as positions: ½ LSB, 0.46 and 0.23 LSB sit within a few pixels of the floor and of each other, and
  card 4's 21.7 LSB, this card's 288 and card 3's 1,042 are off the top (the approved page wrote *off scale*). On a log
  axis, 0.1 to 4,096 LSB, every one of them is on the plot, and the exponential becomes a **straight line**: each τ takes
  the same step down (p3's *"each τ removes the same fraction of what is left"*, drawn), and the window closing is where
  the line stops. Options: **(a)** the PLAN's linear 0–20 LSB with the values written beside the curves (the spec as
  written; what the owner approved on the page); **(b)** the log axis, 0.1–4,096 LSB (**recommended**; it changes the
  PLAN's *"on 0 to 20 LSB"* and what 505 settled, so it goes to Benches as a crossing once decided); (c) linear with a
  0–1 LSB inset.
- **P2 — Proposal: when the readout says *2047 or 2048*.** On a code edge with a shortfall under 0.01 LSB (§3c). At 10 kΩ
  (0.23 LSB short) it then says 2047, and at 1 kΩ or through the buffer *2047 or 2048*, as the Flow does. Take
  (**recommended**), or another threshold?
- **P3 — For the day the scene replaces the Plot: the words that name the bench.** Spoken or cued today: card 2 p1
  *"[[demo]] Plot Bench: the switched-capacitor model…"*, p2 *"Here is that capacitor on the Plot Bench."*; card 3 p2
  *"[[demo]] The same Plot."*; card 7 p4 *"On the Plot, I drag the window out to 4.6 µs."*; card 8 p1 *"[[demo]]
  Electronics Bench: …"*, p3 *"On the Plot, that is the source slider down at 100 Ω or less."* All are true while the Plot
  block stands in. On the scene there is no Plot Bench and no slider (505 d: the source resistance is a part, the window a
  firmware setting). Nothing is changed now. Recommended wording for that day, for the owner to accept or rewrite: card 2
  p1 *"[[demo]] Animation Bench: the sampling capacitor charging inside the acquisition window."*, p2 *"Here is that
  capacitor on the bench."*; card 3 p2 *"[[demo]] The same bench."*; card 7 p4 *"On the bench, I set the window to
  4.6 µs."*; card 8 p1 *"[[demo]] Animation Bench: …"*, p3 *"On the bench, that is the source resistance down at 100 Ω or
  less."* (D1·080 card 5 took the same change on 2026-10-20.)
- **Reported**: the module uses about 19.6 of its 45 minutes (§2).

**Decided 2026-12-22** (owner, in the course's chat, after seeing the ten recommendations listed: *"go with all your recommendations"*): **P1 (b)** plot (b) is **logarithmic, 0.1 to 4,096 LSB**, on every card of the module (§3a, §10, §13, §15); the PLAN's line in `en.md` now reads *"…on a logarithmic axis, 0.1 to 4,096 LSB, with a ½-LSB line"*; sent to Benches by crossing (it changes what 505 settled). **P2** the readout says *2047 or 2048* on a code edge when the capacitor is within 0.01 LSB of the input (§3c). **P3** the proposed wording is taken **for the day the scene replaces the Plot block**; nothing in the Flow changes until then (recorded in `tracking/STATE.md`). Every Proposal in this spec is now the spec.

## 15. Acceptance: how we know it is built right

- The eight stops of §4a play on the wall, the presenter's window and Study Mode in order, each opening at its first
  frame and holding at its end, with §8's values exactly: τ 20, 110, 510 ns; 50, 9.09, 1.96 time constants; shortfalls
  0.23 and 288 LSB (and 0.46 on the ghost at 10 kΩ); codes *2047 or 2048*, 2047, 1759; first currents 825, 150, 32.4 µA.
- The blade, the playhead on (a) and (b), and the window's shading agree at every frame; the curves go flat at the
  instant the blade opens.
- The τ marks at 110, 220, 550 ns; the ½-LSB marks at 915 and 991 ns.
- Plot (b) is logarithmic, 0.1 to 4,096 LSB: the 1.65 V curve starts at 2,048 and the full-scale ghost at 4,096, both
  straight and parallel, falling one decade every 2.303 τ; each goes flat where the blade opens.
- Ghosts are grey, tagged, and cleared by Reset. No charge dots or glows. IEC by default; US on the Symbols switch.
- The time-scale badge reads *2 500 000 ×* at 1× and follows Speed.
- B1 one event per stop; B2 one new thing per stop; B3 s0–s1; B4 five stills; B5 each `say` on the strip; B6 the cues of
  §4b; B7 two movers at most; B8 nothing flashes; B13 terms and values only; B14, B16 values beside their element and as
  text; B15 circuit over plots; B17 three sources on one scale; B20 the analogy and the tip on the strip.
- C2–C8 as §10, English and French; E1–E6; the six gates reported by the Benches lane with the library.

**Six gates, this spec**: (1) realism: schematic level, real model values, sourced ✓; (2) science: the RC law, the
truncating converter, the edge ✓, no open finding; (3) maths: every number recomputed (§8) ✓; (4) visualization: one event
on four linked views; (b) on a log axis, so every value the Flow turns on is a position on the plot (P1, decided);
(5) consistency: the scene, colours and values shared by seven cards; stops as approved ✓; (6) design: Benches' brief
settles the look; strings in English and French ✓ on paper.
