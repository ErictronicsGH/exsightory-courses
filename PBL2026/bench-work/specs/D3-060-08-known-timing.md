# D3-060-08: Voltage and current need a known timing relationship

```yaml
id: D3-060-08-known-timing
card: "Voltage and current need a known timing relationship"
module: notes/Day03/060-capstone/en.md
bench: Coding
library: "ac-meter (Coding work, new: one finished program, Python, profile P3; its spec is D3-060-13), two runs side by side; beside it the Maths graph sequential-sampler (D3-050-05)"
dimensions: 2D
stand_in: "the brief page's panel (`p8`), live there"
optional_benches: []
real_thing: "one converter taking V then I 100 µs apart, against two that sample together"
minutes: 4.0
card_minutes: 4.0
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: poe
predictions: [s2]
seeds: []
key_variable: "the time between V and I"
time_scale: "none"
steps: 6
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Because p_n = v_n · i_n, each voltage sample must belong with its current sample. Sequential sampling
> through one conversion engine and simultaneous sampling with independent engines give different
> answers.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — the ac-meter program on the inductive load (φ = 60°, PF 0.50), its channel architecture
>          switched from simultaneous to sequential (100 µs between V and I); then the capacitive load. 050's Maths Bench graph
>          `sequential-sampler` (PF against f with Δt) beside it. If there is time, last: the "corrected" setting, 050's fix,
>          and PF is back at 0.500.
>          Look for: V_RMS, I_RMS and S do not move; P and PF do — PF 0.500 → 0.527 on the inductive load and
>          → 0.473 on the capacitive: Scenario 3's "the direction of the phase shift matters", here twice over.
>          Status: needs Coding Bench: ac-meter (channel architecture: simultaneous, or sequential with Δt; corrected)
> ASK      poe (after the statement) — "Take the inductive load and switch from simultaneous to sequential sampling.
>          Which number on the meter moves?"
>          options: V_RMS and I_RMS | P and PF only | every number | none of them      answer: P and PF only
>          reveal: the switch in the run; only the P and PF readings change
>          explain: each RMS uses one channel alone and does not care when the other was sampled; only the products
>                   v_n·i_n depend on the two belonging to the same instant.
>          depth: understand    practice: arguing from evidence
> FAULT    Scenarios 2 and 3 (inductive, capacitive) under channel skew — the 050 trap inside the meter.

- **Insight**: Only what is made from both channels at once can feel the time between them.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: six numbers in two columns: four stand still and two move.
- **Key variable**: the time between V and I.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.04 | 135 words ÷ 130 wpm |
| the learner action | 2.00 | estimate, from the brief's module estimate |
| driving the bench | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.0 / 4.0** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **Two columns**: simultaneous, and sequential with 100 µs, the six readings each; what moved carries the word *moved*.
- **The timing picture**: V and I samples over 400 µs.
- **Settings used**: `SCENARIO` 2, then 3; `SAMPLING`; `CORRECT`, last, if there is time.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | Each pair must belong together · Chaque paire doit aller ensemble | p_n = v_n·i_n |
| s1 | p2 | In turn, or together · Tour à tour, ou ensemble | both timing pictures |
| s2 | p3 `[[ask]]`, p4 `[[pause]]` | Which number moves? · Quel nombre bouge ? | the simultaneous column only |
| s3 | p5 `[[demo]]`, p6 `[[reveal]]` | P and PF, nothing else · P et FP, rien d’autre | 509 W for 483 W; **0.527 for 0.500** |
| s4 | after p6 | Capacitive: the other way · Capacitive : dans l’autre sens | 456 W; 0.4725, the card’s 0.473 |
| s5 | if there is time | Corrected · Corrigé | 483 W; 0.500 |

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
- **Locked**: the sequential column, until the prediction is in.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: s2, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means the prediction made and s4 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *The apparent power does not move because each RMS uses one channel alone. With the correction on, the voltage reads 229.9: the average of two samples is a hair lower than the wave.*
  - FR: *La puissance apparente ne bouge pas : chaque valeur efficace n’utilise qu’une voie. Avec la correction, la tension lit 229,9 : la moyenne de deux échantillons est un rien plus basse que l’onde.*
- **7e. Explore** (B11): load, sampling, correction.

## 8. Faithfulness (the quality bar)

cos(60° − 1.8°) = 0.5270, cos(−60° − 1.8°) = 0.4726. The program prints **0.5270** and **0.4725**, the codes’ own rounding 0.0001 off; the stage keeps its four decimals, because 0.4725 cut to three can land on 0.472 beside the card’s 0.473. Corrected: 0.5001 and 0.4999; cos 1.8° = 0.9995, so 229.9 V ✓.

- [x] **Simplification, and what the room is told**: the program makes its own codes.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

Scenarios 2 and 3 under channel skew.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the two-column view of ac-meter | Coding | the Benches lane, from §3 | asked by crossing 2912 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Two runs kept side by side.

## 13. Stand-in for the lecture

The brief page’s panel (`p8`), live there. English only.

## 14. Findings for the owner

None open. F6, F13 and D6 applied.

## 15. Acceptance: how we know it is built right

- The sequential column is hidden until the prediction is in.
- The power factor has four decimals; the capacitive run never shows 0.472.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
