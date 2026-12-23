# D3-040-06: Coupling and DC offset

```yaml
id: D3-040-06-dc-and-ac
card: "Coupling and DC offset"
module: notes/Day03/040-true-rms/en.md
bench: Equation
library: "dc-and-ac (Equation work, new), then the Coding work `true-rms` of D3-040-01"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p6`), live there with its slider"
optional_benches: [Coding]
real_thing: "the ADC pin’s signal: 0.707 V RMS of AC on a DC part of 0 to 1.65 V"
minutes: 5.3
card_minutes: 5.3
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D5)
learner_action: poe
predictions: [s2]
seeds: [S72 (harvest)]
key_variable: "the DC part (V_DC)"
time_scale: "none"
steps: 7
```

The approved picture is this card's sketch on `bench-work/previews/u031-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> A waveform can carry a DC component as well as an AC one. What a meter reports depends on whether its
> input is AC-coupled, which removes that component from the reading.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Equation — V_RMS = √(V_DC² + V_AC,RMS²), with V_DC as the slider (0 → 1.65 V) and V_AC,RMS = 0.707 V;
>          worked example V_DC = 1.65 V → 1.80 V (1.795). Beside it, the same sum as a right triangle: the DC part
>          along the bottom, the AC part up the side, the reading along the slope; and the four readings listed
>          (firmware with and without the bias removed, a meter's AC-coupled range, an "AC+DC" range). Then the Coding Bench true-rms program with its bias-removal line
>          switched off, on the same buffer. Drive: the Equation at V_DC = 0, then 1.65 V; then the run.
>          Look for: the reading more than doubles (1.80 V against 0.707 V) and is still a true RMS — of the wrong
>          thing. An AC-coupled meter on the same pin reads 0.707 V; a DC-coupled "AC+DC" true-RMS range reads
>          1.80 V (Demo #7).
>          Status: ready (Equation); needs Coding Bench: true-rms (bias-removal switch). Demo #7 on a circuit → needs
>                  Electronics: AC source on a DC bias, DMM with AC and DC coupling.
> ASK      poe (after the statement) — "Our ADC signal sits on a 1.65 V bias. If the firmware squares the samples
>          without removing that bias first, what happens to the RMS it reports?"
>          options: nothing — a constant squares away | a little higher | far higher — more than double | lower
>          answer: far higher — more than double
>          reveal: the Equation at V_DC = 1.65 V, then the Coding Bench run without bias removal
>          explain: a DC part adds its square to the mean of the squares, so 1.65 V of bias under 0.707 V of AC gives
>                   √(1.65² + 0.707²) ≈ 1.80 V.
>          depth: understand    practice: computational thinking
> HARVEST  S72 — "Earlier today we added 1.65 V to get the sine into the ADC, and I said somebody would have to take
>          it out. This is that somebody — and this is the number when nobody does."

- **Insight**: A DC part adds its square: leave the bias in and the firmware computes a true RMS of the wrong thing.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the slope of the triangle stretches as the DC side is dragged out.
- **Key variable**: the DC part (V_DC).

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.84 | 239 words ÷ 130 wpm |
| the prediction and its discussion | 2.00 | estimate, from the brief's module estimate |
| the slider, then the run | 1.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.3 / 5.3** | the picture stands for the whole card |

**Module check** (`targetMinutes: 40`): the Flow is 1,583 words, 12.2 min; the seven cards come to **37.2 min**, about 3 min more with the moves between them: **about 40 of 40 min, no slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The equation, a right triangle, and four readings.**

- **Equation**: V_RMS = √(V_DC² + V_AC,RMS²), V_AC,RMS = 0.707 V.
- **Triangle**, one scale for both sides: V_DC along the bottom (amber), V_AC,RMS up the side (azure), V_RMS along the slope (teal).
- **Slider**: *DC part (V_DC)*, 0 to 1.65 V, default 0; stops 0 and 1.65 V.
- **Four readings**: *firmware, bias not removed*; *firmware, bias removed first*; *a meter's AC-coupled range*; *a DC-coupled “AC+DC” true-RMS range*. The two meters are ideal.
- **Then the program** of D3-040-01 with *Bias removed* off.

FR: *partie continue, partie alternative, polarisation non retirée, polarisation retirée d'abord, gamme à couplage alternatif.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | AC-coupled, or AC+DC · Couplage alternatif, ou alternatif + continu | the wave with its DC part; the two meter ranges named |
| s1 | p2 | Our bias: 1.65 V · Notre polarisation : 1,65 V | the pin’s wave on 1.65 V |
| s2 | p3 `[[ask]]`, p4 `[[pause]]` | What happens to the RMS? · Que devient la valeur efficace ? | held; no triangle, no reading |
| s3 | p5 `[[demo]]`, p6 | The two parts at right angles · Les deux parties à angle droit | V_DC = 0: 0.707 V; the slider starts to move |
| s4 | p7 `[[reveal]]` | More than double · Plus du double | V_DC = 1.65 V: **1.795 V** (about 1.80); 2.54 times; the four readings |
| s5 | p8 `[[demo]]` | The program, bias line off · Le programme, sans la ligne de polarisation | the same buffer: root = 1.795 V |
| s6 | p9 | Subtract first, then square · Soustraire d’abord, puis élever au carré | *Bias removed* on: 0.707 V |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | V_DC runs to its stop and the triangle stretches, 1.5 s; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: the controls and every result while the question is open (s2).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the prediction fires at s2 and is revealed by s4. Quoted verbatim in §1.
- **7b. Prediction points on the bench**: s2, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means predicted and s5 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *The words say 1.80 and the bench 1.795: the same number. The PWM card’s two instruments both left the average level out; this is what it costs when one of them does not.*
  - FR: *Le texte dit 1,80 et le banc 1,795 : le même nombre. Sur la carte PWM, les deux instruments écartaient le niveau moyen ; voici ce qu’il en coûte quand l’un d’eux ne le fait pas.*
- **7e. Explore** (B11): after s6: the slider.

## 8. Faithfulness (the quality bar)

√(1.65² + 0.7071²) = **1.7951 V**, 2.539 times 0.7071 ✓ (*“about 1.80”*, *“more than double”*). The program with `REMOVE_BIAS` off: sum 64.429 V², /20 = 3.2214 V², root = **1.795 V** ✓ (*“Same buffer, same 1.80 V”*).

- [x] **Simplification, and what the room is told**: ideal meter ranges; the converter truncates, which moves the program’s result by 0.3 mV.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U031's brief. No open finding.

## 9. Faults and non-ideal behaviour

Bias left in: s4 and s5.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the Equation work `dc-and-ac`: equation, triangle, four readings, one slider | Equation | the Benches lane, from §3 | asked by crossing 2903, with 2901 for the program |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

A figure drawn from the equation’s values (the triangle), on one scale; one step list across an Equation work and a Coding work.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p6`), live there with its slider. English only.

## 14. Findings for the owner

None open. F9 (“earlier today”) applied; D4: the triangle.

## 15. Acceptance: how we know it is built right

- The triangle’s two sides are drawn to one scale.
- The Equation and the program both read 1.795 V.
- No reading before the prediction is in.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
