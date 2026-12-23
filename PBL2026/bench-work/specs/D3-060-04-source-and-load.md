# D3-060-04: The source and the load

```yaml
id: D3-060-04-source-and-load
card: "The source and the load"
module: notes/Day03/060-capstone/en.md
bench: Maths (Graph)
library: "source-and-load (Maths Graph, new), then ac-meter (Coding work, new: one finished program, Python, profile P3; its spec is D3-060-13)"
dimensions: 2D
stand_in: "the brief page's panel (`p4`), live there"
optional_benches: [Coding]
real_thing: "230 V RMS, 50 Hz and a 4.2 A load of any kind"
minutes: 5.3
card_minutes: 5.3
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: checkpoint
predictions: []
seeds: []
key_variable: "the load’s angle (φ)"
time_scale: "none"
steps: 7
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The source is a nominal 230 V RMS, 50 Hz sinusoid, about 325 V peak. The load is configurable:
> resistive, inductive, capacitive or nonlinear, each with a different relationship between voltage and
> current.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — View 1: v(t) = 325.3·sin(2π·50·t) and i(t) = I_pk·sin(2π·50·t − φ), with φ (resistive 0°,
>          inductive +60°, capacitive −60°: the last module's loads, used by the whole meter) and I_pk as sliders. Then the same source in the Coding Bench ac-meter
>          program with its load selector (resistive, inductive, capacitive, nonlinear). Drive: resistive, inductive,
>          capacitive, in that order.
>          Look for: Scenarios 1–3 at the source, before anything measures them — current in phase, lagging, leading.
>          Status: needs Maths Bench: `source-and-load`; needs Coding Bench: ac-meter (source and load, View 1). Ideal on-circuit version →
>                  needs Electronics: 230 V 50 Hz AC source, inductor class, scope.
> ASK      checkpoint (after the statement) — "Milestone 1. Simulate the voltage and current for the resistive and
>          the inductive load, and put them on one plot."
>          items: V_peak = 325.3 V for 230 V RMS | resistive: i in phase | inductive: i lagging by the angle set
>          depth: use    practice: developing models
> FAULT    Scenarios 1–3 (resistive, inductive, capacitive) are set here and re-run under channel skew at the timing
>          card.

- **Insight**: The source stays the same; the load alone decides where the current sits.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: the current slides along a voltage that does not move.
- **Key variable**: the load’s angle (φ).

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.32 | 172 words ÷ 130 wpm |
| the learner action | 3.00 | estimate, from the brief's module estimate |
| driving the bench | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.3 / 5.3** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **The graph**: v(t) = 325.3·sin(2π·50·t), ±325 V; i(t) on its own scale, named as such; two cycles, 0 to 40 ms. Sliders, side by side: *The current lags by (φ)* −90° to 90°, *Current (I)* 0.5 to 5 A.
- **Presets**: *Resistive* 0°, *Inductive* 60°, *Capacitive* −60°, *Nonlinear* (a third harmonic, h = 0.8, peaked at the voltage’s crest: the shape of D3·050 card 3).
- **Readouts**: 230 V RMS, 325.3 V peak; the current; *in phase*, *60°, lagging*, *60°, leading*, *no single angle*.
- **Then ac-meter**, View 1, Scenarios 1, 2 and 3: the same loads, chosen by name.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 to p3 | The source · La source | the voltage alone; 230 V RMS |
| s1 | p4, p5 | 325.3 V at the peak · 325,3 V en crête | the peak marked |
| s2 | p6 | Resistive: in phase · Résistive : en phase | the current at 0° |
| s3 | p6 | Inductive: the current lags · Inductive : le courant retarde | 60° |
| s4 | p6 | Capacitive: the current leads · Capacitive : le courant avance | −60° |
| s5 | p6 | Nonlinear: another shape · Non linéaire : une autre forme | the distorted current |
| s6 | p7 `[[ask]]` | Milestone 1 · Étape 1 | ac-meter, View 1; the room sets both loads |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | what is named draws in or its value changes, 0.8 s; a program's result lands whole; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink and the settings; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, pictures of several parts stacked; Back and Next at 44 px.
- **Locked**: nothing: the checkpoint is work, not a question with a hidden answer.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means both loads run and the lag named.
- **7d. Teacher tip** (B20; ours):
  - EN: *These are the last module’s loads: 60°, power factor 0.50. They stay the same through the whole meter, so the 0.500 of the timing card is this one.*
  - FR: *Ce sont les charges du module précédent : 60°, facteur de puissance 0,50. Elles restent les mêmes dans tout l’appareil : le 0,500 de la carte sur le temps est celui-ci.*
- **7e. Explore** (B11): both sliders and the presets, after s5.

## 8. Faithfulness (the quality bar)

230 × √2 = 325.27 V ✓. 4.2 × √2 = 5.94 A peak; distorted, 4.2 × √2 ÷ √1.64 × 1.8 = 8.35 A peak. cos 60° = 0.500; the distorted load 1 ÷ √1.64 = 0.781.

- [x] **Simplification, and what the room is told**: the current has its own vertical scale, and the graph says so; the nonlinear load is one harmonic, not a real rectifier’s many.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

Scenarios 1 to 3, re-run under channel skew at D3-060-08.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the graph `source-and-load` | Maths (Graph) | the Benches lane, from §3 | asked by crossing 2915 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Two curves on two named scales; presets.

## 13. Stand-in for the lecture

The brief page’s graph (`p4`), live there with both sliders. English only.

## 14. Findings for the owner

None open. F6 and D2 applied.

## 15. Acceptance: how we know it is built right

- Inductive is 60° here and on every later card.
- The current’s own scale is named on the graph.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
