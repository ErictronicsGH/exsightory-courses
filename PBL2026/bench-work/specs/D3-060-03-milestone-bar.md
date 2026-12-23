# D3-060-03: The build, in twelve milestones

```yaml
id: D3-060-03-milestone-bar
card: "The build, in twelve milestones"
module: notes/Day03/060-capstone/en.md
bench: Figure
library: "milestone-bar (Figure, new)"
dimensions: 2D
stand_in: "the brief page's panel (`p3`), live there"
optional_benches: []
real_thing: "the project document’s twelve milestones (§29) on the course’s path"
minutes: 1.7
card_minutes: 1.7
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: none
predictions: []
seeds: []
key_variable: "the milestone being named"
time_scale: "none"
steps: 6
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Observe the quantities; add sensing; condition; digitize; transfer the data; recover volts and amperes;
> calculate RMS; calculate power; calculate apparent power and PF; calibrate; stress the system; produce
> the final meter.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Figure — the twelve milestones (AC doc §29) as a progress bar laid along the path, each milestone under the
>          stage it builds: M1 source and load, M2 sensors, M3 conditioning, M4 ADC, M5 interface, M6 codes to units,
>          M7 RMS, M8 power, M9 S and PF, M10 calibration, M11 stress, M12 the meter. The ac-meter program carries the same
>          twelve marks along its top edge, the current one lit.
>          Status: needs asset: milestone bar (SVG, M1–M12 as named parts for spotlighting)

- **Insight**: The twelve steps are the stages already taught, in the order of the path.
- **Kind of knowledge**: *a picture built up*.
- **Why this bench, and why not a still**: each milestone stands under the stage it builds, which a list cannot show.
- **Key variable**: the milestone being named.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.18 | 154 words ÷ 130 wpm |
| the learner action | 0.00 | none in the PLAN |
| driving the bench | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **1.7 / 1.7** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **Eight stages across the top**, as on card 2; under each, its milestones: M1 source and load · M2 sensors · M3 conditioning · M4 ADC · M5 interface · M6 codes to V and A, M7 RMS, M8 power, M9 S and PF (all four under the microcontroller) · M10 calibration · M12 the meter.
- **M11, stress**, runs the full width beneath: it touches every stage.
- Every milestone is a named part, so any card can light it. **The same twelve marks run along the top edge of the ac-meter work**, the current one lit.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | Twelve milestones · Douze étapes | the stages, no milestone |
| s1 | p2 | Observe, sense, condition · Observer, capter, conditionner | M1 to M3 |
| s2 | p2 | Digitize, transfer · Numériser, transférer | M4, M5 |
| s3 | p2 | From codes to power · Des codes à la puissance | M6 to M9 |
| s4 | p2 | Calibrate, stress, present · Étalonner, éprouver, présenter | M10 to M12 |
| s5 | p3 | You are here: Milestone 1 · Vous êtes ici : étape 1 | M1 lit |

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
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, pictures of several parts stacked; Back and Next at 44 px.
- **Locked**: nothing: the card asks no question.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: none in the PLAN.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means the last step seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *Four of the twelve sit in the microcontroller: point at that column. The timing card has no milestone of its own.*
  - FR: *Quatre des douze étapes se trouvent dans le microcontrôleur : montrez cette colonne. La carte sur le temps n’a pas d’étape à elle.*
- **7e. Explore** (B11): click a milestone: its card’s number and name.

## 8. Faithfulness (the quality bar)

Twelve milestones, one each under seven stages except four under the microcontroller and one across all: 7 + 4 + 1 = 12 ✓ (M1, M2, M3, M4, M5, M10, M12; M6 to M9; M11).

- [x] **Simplification, and what the room is told**: none needed.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

None in the PLAN.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the figure `milestone-bar`, M1 to M12 as named parts | Figure | the Benches lane, from §3 | asked by crossing 2914 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Named parts lit by a step; the same strip inside the Coding work (asked with 2912).

## 13. Stand-in for the lecture

The brief page’s figure (`p3`), live there. English only.

## 14. Findings for the owner

None open. D4 applied.

## 15. Acceptance: how we know it is built right

- Each milestone is under the stage it builds; M11 spans all.
- The strip in ac-meter has the same names and order.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
