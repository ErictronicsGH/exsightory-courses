# D2-070-02: 230 V of what?

```yaml
id: D2-070-02-equal-heating
card: "230 V of what?"
module: notes/Day02/070-ac-quantity/en.md
bench: Animation
library: "wave-rms (a 2D scene library), played by this card's sequence"
dimensions: 2D
stand_in: "the brief page's drawings as a still per step (`p2`, `p2b`)"
optional_benches: [Draw]
real_thing: "two 22 Ω power resistors, one on a 12 V RMS AC supply, one on an adjustable DC supply"
minutes: 7.2
card_minutes: 7.2
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D4)
learner_action: "poe"
predictions: []
seeds: [S24, S26]
key_variable: "the DC voltage, until the two resistors run equally hot"
time_scale: "the resistors settle in 2 s of stage time, said to be after they have settled; the wave is a state, 40 ms wide"
steps: 8
```

The approved picture is this card's sketch (`draw2`) on `bench-work/previews/u025-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The RMS value of an AC wave is the DC level that would produce the same amount of heating in an
> electrical resistance.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Animation Bench — one scene, two views. First, equal heating: two identical 22 Ω resistors,
>          one on 12 V RMS AC (17.0 V peak), one on DC, the DC turned up until both dissipate 6.55 W: at 12.0 V.
>          Then the wave: v(t) = V_peak·sin(2π·50·t) over two cycles, the peak computed as 230√2 and written
>          325.3 V; v²(t) under it; the mean of v², 52,900 V², with the part of v² above it filling the gaps below;
>          the DC level √52,900 = 230 V drawn on the v axis.
>          Drive: turn the DC up to the match; then v → v² (both half-cycles now positive) → the mean of v² → its
>          square root, 230 V.
>          Look for: the root of the mean of the square landing on 230 V while the peak is 325 V.
>          Explore (not on the wall): Draw `half-wave-mean` (existing): the mean of one hump is 2/π of the peak,
>          0.637, against the RMS's 0.707: two averages of the same hump.
>          Status: needs Animation Bench: the scene (stand-in: the brief page's drawings as stills)
> ASK      poe (before the statement) — "We call that supply 230 V. 230 V of what?"
>          options: The peak | The average | The DC voltage that would heat a resistor equally | The minimum
>          answer: The DC voltage that would heat a resistor equally
>          reveal: the two resistors matched, then the mean of v² and its square root
>          explain: Squaring makes both half-cycles count, averaging gives the mean power a 1 Ω resistor would
>          take, and the square root turns that back into the one DC voltage that heats the same resistor
>          equally: 230 V for a 325 V peak.
>          depth: understand    practice: developing models
> SEED     plants S26 — "Equal heating is the definition of RMS. Not 0.707, not a formula printed on a meter:
>          equal heating. Tomorrow the firmware computes exactly this, sample by sample."
> HARVEST  S24 — "Earlier today: mean, median, mode. Here is one more average, the root of the mean of the
>          square, and it is the one the mains is quoted in."

- **Insight**: "230 V" names the DC voltage that heats a resistor equally; the root of the mean of the square is how to compute it.
- **Kind of knowledge**: *a comparison*, then *a derivation in pictures*.
- **Why this bench, and why not a still**: the room sees two temperatures meet before it sees any formula, and then sees the area above the mean fill the gaps below it.
- **Key variable**: the DC voltage, until the two resistors run equally hot.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 1.18 | 153 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 1.50 | estimate, from the brief's module estimate |
| turning the DC up to the match; the wave, its square, its mean, its root | 4.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **7.2 / 7.2** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 30`): the Flow is 788 words, 6.1 min; the four cards come to **19.6 min**, about 1.5 min more with the changes of bench
(the brief's estimate): inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**The scene `wave-rms`, used by cards 2, 3 and 4** (general: any amplitude, frequency, shape and resistance). Every number is computed by the scene, never typed.

**View `resistors`** (card 2): two complete circuits in IEC 60617 symbols, beside the real parts at one stated scale.

| Part (id) | What it is |
|---|---|
| `ac-supply` | 12 V RMS, 50 Hz (peak 16.97 V, written 17.0 V) |
| `dc-supply` | the course's bench supply, 0 to 17 V in 0.1 V; its own knob is the control |
| `r-ac`, `r-dc` | two identical resistors, 22 Ω, aluminium-clad, 25 W class on its heatsink |
| `temp-ac`, `temp-dc` | their temperatures, in °C; the power beside them, in W (the AC one averaged over a cycle) |

**View `wave`** (cards 2, 3, 4): v(t) above, v²(t) below, on one time axis of two cycles, 0 to 40 ms.

| Part (id) | What it is |
|---|---|
| `v` | the wave; `shape`: sine, square, triangle, pulse (0 to its peak, half the time), rectified sine |
| `v2` | its square, in V² |
| `mean` | the mean of v² as a level line; the part of v² above it filled, the gaps below it filled in a second tone |
| `root` | the RMS as a level dashed line on v's own axis |
| `hold` | which quantity stays put when the shape changes: the peak, or the RMS |
| `table` | shape, peak, RMS and one more column the course names; rows appear by step |

**Model line on the stage**: *Each resistor settles 8 °C hotter for every watt, in a room at 22 °C; temperatures are after it has settled; ideal waves.* · *Chaque résistance s'échauffe de 8 °C par
watt, dans une pièce à 22 °C ; températures une fois stables ; formes idéales.* The 8 °C per watt is a model figure: Benches replaces it with the drawn part's own if it has one. The match at 12.0 V does not
depend on it.
**Words** (FR): *mean of v² · moyenne de v²; root · racine; RMS · valeur efficace; peak · valeur de crête; equal heating · même échauffement.*
**Colour**: AC and v amber, DC and the RMS teal or lime, v² violet; each named. Heat is a temperature and a tone of the resistor, never a glow alone. No moving charge.
**Framing**: the `resistors` view whole; then the `wave` view whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 `[[ask]]`, `[[pause]]` | 230 V of what? · 230 V de quoi ? | the plate *230 V, 50 Hz* alone; no peak, no scale |
| s1 | p3 *"The root mean square (RMS) value…"* | The same resistor twice: one on AC, one on DC · Deux fois la même résistance : en alternatif et en continu | AC 12 V RMS: 6.55 W, 74 °C; DC 0 V: 0 W, 22 °C |
| s2 | p4 `[[demo]]` *"…one resistor heated by a DC source…"* | DC at 8.0 V: not hot enough · Continu à 8.0 V : pas assez chaud | 2.91 W, 45 °C |
| s3 | p4 *"We turn the DC up until…"* | DC at 12.0 V: equal heating · Continu à 12.0 V : même échauffement | 6.55 W and 74 °C on both |
| s4 | p5 `[[demo]]` *"The same scene…"* | The supply's own voltage: a peak of 325 V · La tension du réseau : 325 V de crête | ± 325 V |
| s5 | p5 *"square the wave"* | Squared, both halves count · Au carré, les deux moitiés comptent | up to 105,800 V² |
| s6 | p5 *"take the mean"* | The parts above fill the gaps below: the mean is 52,900 V² · Ce qui dépasse comble les creux : la moyenne est 52 900 V² | 52,900 V² |
| s7 | p5 *"take the root"*, p6 *"That is what 230 V means…"* | √52,900 = 230 V · √52 900 = 230 V | 230 V, with the 325 V peak |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the plate's words | hold | lands whole | s0 |
| s1 | both circuits draw in; the AC one settles, 2 s | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the DC knob turns to 8.0 V; its resistor settles, 2 s | 2 | the knob, then the temperature | hold | lands whole | s2 |
| s3 | the DC knob turns to 12.0 V; its resistor settles, 2 s | 2 | an *=* between the two, with its words | hold | lands whole | s3 |
| s4 | the view changes; v draws in, 1.5 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | v² draws in under v, 1.5 s | 1 | the negative half of v and its positive square are marked together | hold | lands whole | s5 |
| s6 | the filled part above the mean moves into the gaps below, 2 s | 1 | two tones and the words | hold | lands whole | s6 |
| s7 | the root rises to its line on v's axis, 1 s; held | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s7 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's transport (Previous, Play, Replay, Reset, Next, Speed, Autoplay); Symbols IEC \| US (IEC); EN \| FR (hidden when hosted); the hardware's own controls (§3) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the library's `params`, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 8 steps of §4a |
| The picture | yes | the RMS, 230 V | the parts of §3 |
| Controls | in View and Study | each control's value | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0, before any peak or temperature shows (B9). s3 is the reveal; s7 closes it.
- **7b. Prediction points on the bench**: none beyond the ASK. s2 leaves the knob short on purpose: the room says which way to turn.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Many will say the peak or the average. For the peak, set the DC to 17.0 V in Explore: it takes twice the power. The average of v is 0. The bench runs at 12 V because nobody should do this at 230 V.*
  - FR: *Beaucoup diront la crête ou la moyenne. Pour la crête, réglez le continu à 17.0 V dans Explorer : il prend deux fois la puissance. La moyenne de v est 0. Le montage est à 12 V : personne ne devrait le faire à 230 V.*
- **7e. Explore** (B11): the DC voltage, 0 to 17 V (*the AC's peak, 17.0 V: 13.1 W, twice*); and, for revision, the existing Draw drawing `half-wave-mean`: the mean of one hump is 0.637 of the peak, another average than the RMS (owner's D3: not on the wall).

## 8. Faithfulness (the quality bar)

12² / 22 = **6.545 W** → 22 + 8 × 6.545 = 74.4 °C ✓; 8² / 22 = 2.909 W → 45.3 °C ✓; 17² / 22 = 13.14 W, 2.007 times ✓ (exactly 2 at 16.97 V). (230√2)² = 105,800 V²; mean **52,900 V²**; root **230 V** ✓.
The scene computes with 230√2, not 325.3 (F9: 325.3² / 2 = 52,910). In 1 Ω the mean power would be 52,900 W (F3) ✓. 2/π = 0.6366 ✓.

- [x] Electronics: ratings respected (13.1 W at most, of 25 W on its heatsink); both circuits closed; the DC range stops at 17 V.
- [x] Animation: the areas above and below the mean are equal at every point of the motion.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the supply is 230 V RMS, 50 Hz, 0°, peak 230√2, as in the capstone; no converter on this card); A3 ✓; A4 ✓ (U025's cross-reference check);
A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F9 applied and re-checked 2026-12-23); A8 ✓.

## 9. Faults and non-ideal behaviour

None: ideal supplies and identical resistors.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): AC and DC are told apart by name, symbol and place. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the stills of s3 and s7 side by side.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `wave-rms`, the scene, and this card's sequence | an Animation Bench library | the Benches lane, from this section 3 | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: scene libraries with `params`, a sequence per card, the bench supply (B005), the Symbols switch (B064). **A starting point**: Benches' unreleased Manim video `rms-of-a-sine` (fixed at 325 V and a sine).

**New here**: a resistor whose temperature follows the mean power; a wave above its square with the mean's area moving; a choice of shape, holding the peak or the RMS.

Asked of Benches by crossing 2869 (2026-12-23).

## 13. Stand-in for the lecture

The stills of the brief page. They lose the turning of the knob; every number is there.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No peak and no temperature shows at s0.
- The two temperatures match at 12.0 V and at no other setting.
- The wave view prints 52,900 V², not 52,910.
- 0.637 is nowhere on the wall.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
