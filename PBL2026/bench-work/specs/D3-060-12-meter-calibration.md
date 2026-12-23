# D3-060-12: Calibration and engineering units

```yaml
id: D3-060-12-meter-calibration
card: "Calibration and engineering units"
module: notes/Day03/060-capstone/en.md
bench: Maths (Graph)
library: "meter-calibration (Maths Graph, new; the view of D2·050’s calibration-line), then ac-meter (Coding work, new: one finished program, Python, profile P3; its spec is D3-060-13)"
dimensions: 2D
stand_in: "the brief page's panel (`p12`), live there"
optional_benches: [Coding]
real_thing: "a meter’s two channels against known DC references"
minutes: 6.0
card_minutes: 6.0
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: checkpoint
predictions: []
seeds: [S21, S22 (D2·050, used)]
key_variable: "the correction: off, or on"
time_scale: "none"
steps: 7
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> First run the meter without calibration. Then compare against a known reference, determine the error,
> and apply calibration coefficients. The theoretical measurement relationship and the real measurement
> system are not necessarily identical.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — the Day 2 · 050 calibration view re-used: known DC levels applied to the sensor model as the
>          reference (−330, −165, 0, +165, +330 V; for the current −9, −4.5, 0, +4.5, +9 A, past the crest of every load)
>          against the codes the meter reads, as data with a linear fit; offset and gain read off the fit. The bench says:
>          our simulated sensors pass DC; a transformer would not. Then the ac-meter program with the coefficients applied.
>          Look for: Scenario 6 (a +2 % sensor gain error) is the slope, Scenario 5 (offset) the intercept, and two
>          points fix both; what calibration cannot fix shows in the fit's residuals (nonlinearity), and the channel
>          skew of the timing card is neither a gain nor an offset.
>          Status: needs Maths Bench: `meter-calibration`; needs Coding Bench: ac-meter (error
>                  parameters, calibration coefficients)
> ASK      checkpoint (after the statement) — "Milestone 10. Introduce errors on both paths, then derive and apply
>          your corrections."
>          items: run uncalibrated and record | apply the known references | derive offset and gain per channel |
>                 apply the corrections and record what remains
>          depth: use    practice: analysing data
> FAULT    Scenarios 5 and 6 (sensor offset, sensor gain error).

- **Insight**: Two known values fix a gain and an offset; nothing else is a line, so nothing else is fixed.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the fault is seen as a tilt and a lift, and the two constants flatten it.
- **Key variable**: the correction: off, or on.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.04 | 135 words ÷ 130 wpm |
| the learner action | 4.00 | estimate, from the brief's module estimate |
| driving the bench | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **6.0 / 6.0** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **Left**: the meter’s reading against the reference, with the fitted line; voltage −330, −165, 0, +165, +330 V; current −9, −4.5, 0, +4.5, +9 A, on a switch.
- **Right**: what is left, reading minus reference.
- **Readouts**: slope, intercept, largest error.
- **Note on the stage**: *Our simulated sensors pass DC; a transformer would not.* · *Nos capteurs simulés passent le continu ; un transformateur, non.*
- **Then ac-meter** with `CALIBRATE` on: Scenario 5 at 0.5 A, then Scenario 6.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | Now make it real · Rendons-le réel | the list of faults; an ideal line |
| s1 | p2 | First, without calibration · D’abord sans étalonnage | Scenario 6: 234.6 V |
| s2 | p2 | Known references · Des références connues | five points; slope 1.020 |
| s3 | p2 | Offset lifts, gain tilts · Le décalage lève, le gain incline | both faults: 1.020 and 16.3 V |
| s4 | p3 | From code to unit · Du code à l’unité | the whole chain, the correction in its place |
| s5 | p4 `[[ask]]` | Milestone 10 · Étape 10 | the room derives and applies its own |
| s6 | after the checkpoint | What remains · Ce qui reste | 0.67 → 0.50 A; 234.6 → 230.0 V; residuals under one step |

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
- **Locked**: the corrected runs, until the checkpoint is done.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means both channels corrected and what remains written down.
- **7d. Teacher tip** (B20; ours):
  - EN: *The references go past the crest of every load (330 V, 9 A): a calibration says nothing outside its range. The 100 µs delay is neither a gain nor an offset, and stays.*
  - FR: *Les références dépassent la crête de chaque charge (330 V, 9 A) : un étalonnage ne dit rien hors de sa plage. Le retard de 100 µs n’est ni un gain ni un décalage, et il reste.*
- **7e. Explore** (B11): gain, offset, a small curvature.

## 8. Faithfulness (the quality bar)

50 mV × 325.3 = 16.3 V ✓; 50 mV ÷ 0.1131 = 0.44 A. One code is 0.26 V on the mains and 7.1 mA in the load: the residuals stay under that. Crests: 325.3 V and 8.35 A (the distorted 4.2 A) lie inside ±330 V and ±9 A ✓. Program: *0.50 A … PF 1.0000*, *230.0 V … PF 0.4999*.

- [x] **Simplification, and what the room is told**: the references are exact; a real one has its own uncertainty (D2·050).

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

Scenarios 5 and 6.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the graph `meter-calibration` | Maths (Graph) | the Benches lane, from §3 | asked by crossing 2915 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Points, a fit and its residuals: the view of `calibration-line`.

## 13. Stand-in for the lecture

The brief page’s graph (`p12`), live there, with its references at ±300 V. English only.

## 14. Findings for the owner

None open. F2, F3 and F10 applied, with the current references at ±9 A, not the ±8 A first proposed: the distorted load’s crest is 8.35 A.

## 15. Acceptance: how we know it is built right

- Both channels have references, and each passes its crest.
- “A transformer would not” is on the stage.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
