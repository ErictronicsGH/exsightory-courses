# D3-020-01: An AC signal swings negative; the ADC pin does not

```yaml
id: D3-020-01-bias-into-range
card: "An AC signal swings negative; the ADC pin does not"
module: notes/Day03/020-ac-conditioning-and-aliasing/en.md
bench: Maths (Graph)
library: "bias-window (Maths work, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p1`), live there with its controls"
optional_benches: []
real_thing: "a ±1.0 V, 50 Hz conditioned signal against a 0 to 3.3 V converter"
minutes: 4.5
card_minutes: 4.5
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D4)
learner_action: numeric
predictions: [s2]
seeds: [S72]
key_variable: "the bias"
time_scale: "slowed: 40 ms across the stage"
steps: 6
```

The approved picture is this card's sketch (`p1`) on `bench-work/previews/u029-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> If the ADC accepts only positive voltages, a bipolar AC waveform cannot simply be connected to it.
> Scale it to fit the range, then shift it around a bias voltage, so the entire waveform stays within the
> ADC's allowable input range.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — the conditioned ±1.0 V, 50 Hz signal as the converter can report it: clamp(b + A·sin(2π·50·t), 0, 3.3),
>          with the unclamped curve dashed and markers at 0 V (bottom code) and 3.3 V (top code). Sliders: bias b (0 →
>          3.3 V, start at 0) and amplitude A (0 → 2 V, default 1.0). Drive: b = 0 — the lower half flattens on 0 V;
>          raise b to 1.65 V; then raise A past 1.65 V and watch both peaks flatten.
>          Look for: at b = 1.65 V the waveform spans 0.65 V to 2.65 V, inside 0 → 3.3 V with 0.65 V to spare at
>          each end. Then the last step sets the project document's first label for the upper peak, 2.5 V, against what
>          they computed: the room's check.
>          Status: needs Maths Bench: the graph `bias-window`
> ASK      numeric (after the statement) — "A ±1.0 V signal is shifted to sit around 1.65 V. Where does its upper
>          peak land?"
>          answer: 2.65 V ± 0.02 V
>          reveal: b = 1.65 V on the Plot; the upper peak sits at 2.65 V and the lower at 0.65 V
>          explain: the bias adds the same 1.65 V to every point of the waveform, so each peak moves by 1.65 V and
>                   the 2 V swing from peak to peak is unchanged.
>          depth: use    practice: computational thinking
> SEED     plants S72 — "Remember that we added 1.65 V to get in. Somewhere further down the path, somebody has to
>          take it out again."
> FAULT    a bias that sits off-centre (say 0.5 V) clips the negative peaks on 0 V: with the mean removed, the meter
>          shows about 189 V for 230, and only a run of zeros in the raw codes gives it away.

- **Insight**: Scaling makes the signal small enough and the bias puts all of it above zero; a bias in the wrong place gives an ordinary-looking, wrong number.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the same waveform is slid up into the window, and slid out of it, while the reading follows.
- **Key variable**: the bias.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.00 | 260 words ÷ 130 wpm |
| the numeric: answer, tally | 1.50 | estimate, from the brief's module estimate |
| moving through the steps | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.5 / 4.5** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 45`): the Flow is 2,503 words, 19.3 min; the ten cards come to **41.3 min**, about 3 min more with the moves between cards: **44.3 of 45 min, with no real slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The graph** `bias-window`: *b + A·sin(2π·50·t)* dashed, and the same clipped to 0…3.3 V solid, over 40 ms; the range 0 to 3.3 V shaded, its edges marked *0 V: bottom code* and *3.3 V: top code*. Sliders **side by side**: *Bias (b)* 0 to 3.3 V, 0; *Amplitude (A)* 0 to 2 V, 1.0. Beside it: *the signal runs from … to …*, *stuck at the bottom code* and *at the top code* (% of the time), *the meter would show* (RMS with the mean removed, × 325.27).

| b, with A = 1.0 V | Runs from, to | At the bottom code | The meter shows |
|---|---|---|---|
| 0 V | −1.00 to 1.00 V | 50 % | 125 V |
| 0.5 V | −0.50 to 1.50 V | 33 % | 189 V |
| 1.0 V | 0.00 to 2.00 V | 0 % (it just touches) | 230 V |
| 1.65 V | 0.65 to 2.65 V | 0 % | 230 V |

Caption at every step: *What the converter can report, not the voltage on the pin.* FR: *polarisation, amplitude, code le plus bas, code le plus haut, ce que le convertisseur peut rapporter, pas la tension sur la broche.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | Half of the time it is negative · La moitié du temps, il est négatif | b = 0, A = 1.0: the lower half flat at the bottom code |
| s1 | p2, p3 | Scaled to ±1.0 V; now it needs a shift · Ramené à ±1,0 V ; il faut maintenant le décaler | as s0; the range named |
| s2 | p4 `[[ask]]`, p5 `[[pause]]` | Around 1.65 V: where do the peaks land? · Autour de 1,65 V : où arrivent les crêtes ? | as s1; sliders locked, no peak value shown |
| s3 | p6 `[[reveal]]` | Shifted up by 1.65 V · Décalé de 1,65 V vers le haut | b = 1.65 V; the lower peak marked 0.65 V; a tag at the upper peak, *first version of the figure: 2.5 V* |
| s4 | p7 | The upper peak is 2.65 V, not 2.5 V · La crête haute est à 2,65 V, pas 2,5 V | the 2.5 V tag struck through, 2.65 V beside it; 0.65 V to spare at each end |
| s5 | p8 | Then a buffer, as on Day 1 · Puis un tampon, comme au premier jour | as s4, whole and correct |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | the signal draws, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | b runs 0 → 1.65 V, 1.5 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the correct value arrives | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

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
- **Locked**: the sliders, until the prediction is in (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the key reading of §3, where there is one | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: It fires at s2; s3 and s4 are its reveal. It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's own explain or items, over the answer; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *“Stuck at the bottom code” is about the number, not the pin: past the range, the pin’s own protection diode conducts and the pin goes a few tenths of a volt below ground (D2·010). For the fault, set the bias to 0.5 V: the meter still shows a steady 189 V, and only the run of zeros in the raw codes gives it away. The 189 V assumes the firmware subtracts the mean it measured; subtracting a fixed 1.65 V gives a different wrong number.*
  - FR: *« Bloqué au code le plus bas » parle du nombre, pas de la broche : hors de la plage, la diode de protection conduit et la broche descend de quelques dixièmes de volt sous la masse (D2·010). Pour la panne, réglez la polarisation à 0,5 V : l’appareil affiche toujours 189 V, stable, et seule la suite de zéros dans les codes bruts la trahit. Ces 189 V supposent que le programme retire la moyenne mesurée ; retirer 1,65 V fixe donne un autre nombre faux.*
- **7e. Explore** (B11): both sliders, after s5; the PLAN’s *raise A past 1.65 V* and the FAULT are done here

## 8. Faithfulness (the quality bar)

1.65 ± 1.0 = **2.65 V and 0.65 V** ✓. Clipped sine, mean removed, 20,000 points and more: b = 0.5 V spends 1/3 of the cycle at 0 and has 0.5795 V RMS, × 325.27 = **188.5, shown 189 V**; b = 0: 0.3856 V, 125 V; b ≥ 1.0 V: 0.7071 V, 230 V ✓.

**Sources**: the sampling theorem and the Butterworth response are textbook results, recomputed here; the course’s converter (12 bits, 3.3 V, truncating, 0.806 mV per LSB) is `course-accuracy.md` §3. 

- [x] **Simplification, and what the room is told**: An ideal converter, no noise. The solid curve is the reported value; the caption says so.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U029's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

The PLAN’s FAULT (verbatim in §1): b = 0.5 V in §7e. At 1.0 V nothing is clipped.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step, and of the step that asks.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the clipped signal, the range, the readings, two sliders | bias-window | the Benches lane, from §3 | asked by crossing 2889 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Asked**: `clamp` in a curve; the share of the time spent at a limit, and the RMS with the mean removed, as readings (or an authored table for the four cases of §3); a tag that is struck through at one step.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p1`), live there with its controls. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- No peak value shows before s3, and 2.5 V is never left standing after s4.
- At b = 1.0 V the bottom code reads 0 %.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
