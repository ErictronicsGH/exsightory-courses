# D3-010-02: Impedance has R, L and C — and so does the wiring

```yaml
id: D3-010-02-wiring-has-r-l-and-c
card: "Impedance has R, L and C — and so does the wiring"
module: notes/Day03/010-parasitics/en.md
bench: Draw
library: "wire-as-rlc (Draw, `circuit-ideas` 0.1.0, exists), then probe-parasitics (the same library; changes asked, card 6), then wiring-reactance (Maths work, new)"
dimensions: 2D
stand_in: "the existing drawing in Draw; the brief page's graph as a still, live there with its sliders (`p2b`)"
optional_benches: [Maths]
real_thing: "a length of wire and its lumped model; the reactance of 150 nH and 100 pF"
minutes: 2.6
card_minutes: 2.6
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F11, D1–D5)
learner_action: none
predictions: []
seeds: []
key_variable: "the frequency"
time_scale: "none (steady states)"
steps: 7
```

The approved picture is this card's sketch (`p2, p2b`) on `bench-work/previews/u028-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Impedance is the effective opposition a circuit presents to a changing electrical signal, and it can
> involve resistance, inductance and capacitance. With a steady signal only the resistance shows. Once the signal
> moves, the wiring's L and C take part too.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — a length of wire drawn as a line, then redrawn as what the model says it is: series R, series L,
>          and C to its surroundings (dashed, to a ground plane); then the same three drawn into a probe and its
>          cable. Drive: one element per sentence of the Flow — R first ("all a steady signal shows"), then L, then C.
>          Then Maths Bench — X_L = 2πfL and X_C = 1/(2πfC), graphed against f (10 Hz → 100 MHz), with L and C as
>          sliders side by side (defaults 150 nH, 100 pF), and f (1 MHz).
>          Look for: at DC the two reactances are 0 and ∞ and drop out of the circuit, which is why the DC pass met
>          them only where something switched (the ADC's sampling capacitor, the bus's edges); 100 pF is about 1.6 kΩ at 1 MHz, low enough to load a divider of the size we built on Day 1.
>          Status: Draw's `wire-as-rlc` (wire → R, L, C) and `probe-parasitics` (probe + cable) exist · needs Maths Bench: the graph
>                  `wiring-reactance`

- **Insight**: A steady signal shows only a wire’s resistance; as the signal speeds up, its inductance and capacitance stop being invisible.
- **Kind of knowledge**: *a picture built up*, then *a relation between quantities*.
- **Why this bench, and why not a still**: the elements arrive one at a time on the same wire, and the slider shows two lines moving opposite ways with frequency.
- **Key variable**: the frequency.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 0.60 | 78 words ÷ 130 wpm |
| the wire in three elements, then the graph | 2.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **2.6 / 2.6** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,433 words, 11.0 min; the six cards come to **26.0 min**, about 2 min more with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**(1) The drawing** `wire-as-rlc`, **unchanged**: a wire, redrawn as series resistance, series inductance, and capacitance to what is near it (dashed). Its own words serve this card. Then `probe-parasitics` (card 6’s drawing), in its ×10 state with no tags.
**(2) The graph** `wiring-reactance`: *X_L = 2πfL* and *X_C = 1/(2πfC)*, both axes logarithmic, 10 Hz to 100 MHz and 1 mΩ to 1 GΩ, an upright at the chosen frequency with a point on each line. Sliders **side by side**: *Inductance (L)* 15 to 300 nH, 150; *Capacitance (C)* 10 to 300 pF, 100; *Frequency (f)* 10 Hz to 100 MHz (logarithmic), 1 MHz.

| f | X_C at 100 pF | X_L at 150 nH |
|---|---|---|
| 10 Hz | 159 MΩ | 9.4 µΩ |
| 1 kHz | 1.59 MΩ | 942 µΩ |
| 1 MHz | 1.59 kΩ | 942 mΩ |
| 100 MHz | 15.9 Ω | 94.2 Ω |

**On the stage**: *X_C at 1 MHz is lower than the 7.3 kΩ of Day 1’s 12 V divider.* FR: *réactance, fréquence, condensateur, bobine.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | A wire, as we draw it · Un fil, comme on le dessine | Draw: stop `wire` |
| s1 | p2 *"we mostly needed the resistance"* | Its resistance: all a steady signal shows · Sa résistance : tout ce que montre un signal stable | Draw: stop `resistance` |
| s2 | p2 *"Now the signal moves"* | Its inductance, in series · Son inductance, en série | Draw: stop `inductance` |
| s3 | p2 *"the inductance and capacitance of the wiring…"* | Its capacitance to what is nearby · Sa capacité vers ce qui l’entoure | Draw: stop `capacitance` |
| s4 | p2, held | The same three, in a probe and its cable · Les trois mêmes, dans une sonde et son câble | Draw: `probe-parasitics`, state `x10`, no tags |
| s5 | after p2, unscripted | 100 pF at 1 MHz: 1.59 kΩ · 100 pF à 1 MHz : 1.59 kΩ | Graph: both lines, the upright at 1 MHz |
| s6 | after p2, unscripted | Slow it down and both leave the circuit · Ralentissez, et les deux quittent le circuit | Graph: f from 1 MHz to 10 Hz; 159 MΩ, 9.4 µΩ |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the drawing’s own trace | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the drawing’s own trace | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the drawing’s own trace | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the drawing’s own trace | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | the upright slides from 1 MHz to 10 Hz, 2 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s6 |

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
- **Locked**: nothing beyond §7a.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | 1.59 kΩ | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: None: the PLAN has no ASK on this card.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): none; in Study, done means the last step reached.
- **7d. Teacher tip** (B20; ours):
  - EN: *Both lines are the ideal L and C. The drawing puts R first because that is all a steady signal shows; the DC pass met capacitance only where something switched, the ADC’s capacitor and the bus’s edges.*
  - FR: *Les deux droites sont L et C idéales. Le dessin commence par R parce qu’un signal stable ne montre rien d’autre ; en continu, on n’a rencontré la capacité que là où quelque chose commutait, le condensateur du CAN et les fronts du bus.*
- **7e. Explore** (B11): the three sliders, after s6.

## 8. Faithfulness (the quality bar)

X_C = 1/(2π × 10⁶ × 10⁻¹⁰) = **1,592 Ω**; X_L = 2π × 10⁶ × 150 × 10⁻⁹ = **0.942 Ω** ✓. The lines cross at 1/(2π√(LC)) = **41 MHz**. 7.3 kΩ is 27 kΩ ∥ 10 kΩ (D1·040). The Flow has no `[[demo]]` cue here: see §14.

**Sources**: Tektronix, *ABCs of Probes* (read 2026-12-23): tip capacitance 13 pF for a ×10 probe and 100 pF for a ×1 (Table 4.1), compensation at the head or at the scope end (Fig. 1.10), the ringing example and *connect probe ground leads to earth ground only*. Teledyne LeCroy, *Passive Probe Ground Lead Effects* (read 2026-12-23): 20 nH per inch, 10 to 20 nH for a ground spring, about 200 nH for a long lead. RG-58, 101 pF/m: Huber+Suhner, **read as a search extract only** (the download failed). The 90 pF, 20 Ω and 10 pF are example values of ours.

- [x] **Simplification, and what the room is told**: One lumped R, L and C stand for values spread along the wire; the drawing says so itself.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U028's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F11 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN.*

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `wire-as-rlc` | `.benchdrawing` | the Benches lane | **made** (`circuit-ideas` 0.1.0, not released on 2026-12-23) |
| `wiring-reactance`: two lines, an upright, three sliders | a Maths work | the Benches lane, from §3 | asked by crossing 2886 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: the drawing and its five stops (`wire`, `resistance`, `inductance`, `capacitance`, `spread`, `dc`). **Asked**: a graph with two logarithmic axes and a logarithmic slider; this project has not confirmed that the Maths Bench has them.

## 13. Stand-in for the lecture

The existing drawing in Draw; the brief page's graph as a still, live there with its sliders (`p2b`). It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open. The Flow of this card has no cue for the drawing or the graph; as in D2·040 (owner, 2026-12-22: *"Leave them out"*) none is added, and the presenter presses Next on the words of §4a. The two graph steps are unscripted.

## 15. Acceptance: how we know it is built right

- The drawing’s own stops play in the order of §4a.
- At the defaults the graph reads 1.59 kΩ and 942 mΩ.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
