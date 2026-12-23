# D3-060-10: Codes to volts and amperes, then RMS

```yaml
id: D3-060-10-codes-to-rms
card: "Codes to volts and amperes, then RMS"
module: notes/Day03/060-capstone/en.md
bench: Coding
library: "ac-meter (Coding work, new: one finished program, Python, profile P3; its spec is D3-060-13), View 5"
dimensions: 2D
stand_in: "the brief page's panel (`p10`), live there"
optional_benches: []
real_thing: "firmware turning 12-bit codes into volts and amperes"
minutes: 5.1
card_minutes: 5.1
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: checkpoint
predictions: []
seeds: []
key_variable: "the stage of the chain"
time_scale: "none"
steps: 7
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> A raw code is not a voltage: code → ADC voltage → minus the bias → conditioning scale → sensor scale →
> measured value.
> Then square each sample, average the squares and take the root, for voltage and for current.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — View 5 of the ac-meter program: code → ADC volts → minus the bias → ÷ conditioning scale →
>          ÷ sensor scale, then the true-rms routine from 040 on both channels. The bias taken off is a fixed 1.65 V
>          (code 2048), never the window's mean. Drive: one stage at a time on the first sample, then the whole window.
>          Look for: 230 V and the load current coming back, within what the quantization and the window allow; then
>          Scenario 5 — a sensor offset hardly moves the RMS at full load (it adds in quadrature: 50 mV under
>          0.707 V RMS raises it by about 0.25 %), but at a light load the current's offset is a large share of the
>          signal.
>          Status: needs Coding Bench: ac-meter (conversion chain and RMS, View 5)
> ASK      checkpoint (after the statement) — "Milestones 6 and 7. Convert the codes into volts and amperes, then
>          compute V_RMS and I_RMS. Does the voltage come back as 230?"
>          items: code → volts with the bias removed | volts → mains volts and amperes through both scales | RMS over
>                 whole cycles | 230 V within the quantization and window error
>          depth: use    practice: computational thinking
> FAULT    Scenario 5 (sensor offset): the RMS hides it at full load and shows it at light load.

- **Insight**: Undo every stage in reverse order, the bias first; skip one and the number is nonsense.
- **Kind of knowledge**: *a process through stages*.
- **Why this bench, and why not a still**: one code is carried through every stage, and its value is seen at each.
- **Key variable**: the stage of the chain.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.05 | 137 words ÷ 130 wpm |
| the learner action | 3.00 | estimate, from the brief's module estimate |
| driving the bench | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.1 / 5.1** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **The chain**, five boxes: *Code* 3102 → *ADC volts* 2.500 V → *minus the bias* 0.850 V → *conditioning ÷ 1* 0.850 V → *sensor × 325.3* **276 V**.
- **Then the window**: samples, squares, their average, the root: 230.0 V and 4.20 A.
- **Scenario 5**, last: 50 mV of offset on the current sensor, at 4.2 A and at 0.5 A, with the fixed bias taken off; beside it, what subtracting the window’s own mean would show.
- **Settings used**: `ROWS` 3; `SCENARIO` 5; `CURRENT` 4.2, 0.5.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | 3102 of what? · 3102 quoi ? | the code alone |
| s1 | p1 | 2.500 V at the pin · 2,500 V à la broche | ADC volts |
| s2 | p1 | Minus the bias: 0.850 V · Moins la polarisation | a fixed 1.65 V |
| s3 | p1 | 276 V on the mains · 276 V au secteur | both scales |
| s4 | p2 | Square, average, root · Carré, moyenne, racine | the window: 230.0 V, 4.20 A |
| s5 | p3 `[[ask]]` | Milestones 6 and 7 · Étapes 6 et 7 | the room runs it on both channels |
| s6 | after the checkpoint | An offset, at full load and light · Un décalage, forte et faible charge | 4.22 A for 4.20; **0.67 A for 0.50** |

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
- **Locked**: nothing before the checkpoint; the offset runs after it.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means the voltage comes back as 230.
- **7d. Teacher tip** (B20; ours):
  - EN: *Skip the bias on purpose if somebody does: 3102 becomes 813 V. The window’s mean would hide the offset (0.50 A), which is a remedy in a finished meter and a loss here.*
  - FR: *Si quelqu’un oublie la polarisation, laissez faire : 3102 devient 813 V. La moyenne de la fenêtre cacherait le décalage (0,50 A) : un remède dans un appareil fini, une perte ici.*
- **7e. Explore** (B11): the code; offset; load.

## 8. Faithfulness (the quality bar)

(3102 + ½) × 3.3 ÷ 4096 = 2.4996 V; − 1.65 = 0.8496 V; × 325.3 = **276.4 V** ✓ (the program’s row). Without the bias 813 V. RMS with an offset: √(0.707² + 0.05²) is 0.25 % high at 0.707 V ✓; 4.2 A is 0.475 V at the sensor, so 4.22 A (0.5 %); 0.5 A is 0.0566 V, so √(0.0566² + 0.05²) = 0.0755 V = **0.67 A**, a third high ✓.

- [x] **Simplification, and what the room is told**: the code stands for the middle of its step (½ LSB, `course-accuracy.md` §3).

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

Scenario 5: hidden at full load, plain at light load.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| View 5 of ac-meter | Coding | the Benches lane, from §3 | asked by crossing 2912 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

A chain with one value per stage.

## 13. Stand-in for the lecture

The brief page’s panel (`p10`), live there; its 2.499 V becomes 2.500 with the half step. English only.

## 14. Findings for the owner

None open. F2, F3 and F11 applied.

## 15. Acceptance: how we know it is built right

- The bias stage is on the stage, by name.
- The firmware takes off a fixed 1.65 V, never the window’s mean.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
