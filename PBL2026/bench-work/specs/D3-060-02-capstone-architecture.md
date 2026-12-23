# D3-060-02: The architecture: two paths, one processor

```yaml
id: D3-060-02-capstone-architecture
card: "The architecture: two paths, one processor"
module: notes/Day03/060-capstone/en.md
bench: Draw
library: "capstone-architecture (Draw, new; also walked backwards on card 15)"
dimensions: 2D
stand_in: "the brief page's panel (`p2`), live there"
optional_benches: []
real_thing: "the project document’s architecture (§4): two sensed paths, one converter, one processor"
minutes: 1.9
card_minutes: 1.9
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: none
predictions: []
seeds: []
key_variable: "the stage being named"
time_scale: "none"
steps: 9
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Voltage and current each have a sensor and a conditioning path. Both reach the ADC, cross a digital
> interface to the microcontroller, are processed into RMS, power and frequency, are calibrated, and
> become engineering values.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — the AC doc §4 architecture, built stage by stage on the Day 1 path diagram: the system splits into
>          voltage and current, each with a sensor and a conditioning path, merging at the ADC; then the interface,
>          the MCU, RMS / power / frequency, calibration, engineering values. Then the six views (AC doc §27) pinned
>          on it as numbered eyes: 1 source, 2 sensor output, 3 conditioned signals, 4 ADC, 5 digital processing,
>          6 final measurement. Drive: one stage per sentence of the Flow, the six eyes last.
>          Look for: two paths, one processor — and six places to look at the signal on its way.
>          Status: needs Draw: capstone architecture with the six view markers (extends the Day 1 path drawing)

- **Insight**: Two paths run side by side as far as the converter; after it there is one path of numbers.
- **Kind of knowledge**: *a picture built up*.
- **Why this bench, and why not a still**: the picture grows at the pace of the sentence, so each stage is met before the next.
- **Key variable**: the stage being named.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 0.95 | 123 words ÷ 130 wpm |
| the learner action | 0.00 | none in the PLAN |
| driving the bench | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **1.9 / 1.9** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **Eight stages, left to right**: *Source* (v(t), i(t)) → *Sensor* → *Conditioning*, twice, voltage above and current below; then *ADC* → *Interface* → *Microcontroller* → *Calibration* → *Engineering values*. In the look of the Day 1 path diagram.
- **Six numbered eyes**, last: 1 source, 2 sensor output, 3 conditioned signals (each between the two paths), 4 ADC, 5 digital processing (the microcontroller), 6 final measurement.
- One line per stage, shown when it is current: *the AC voltage and current themselves* · *each turned into a small voltage* · *raised by 1.65 V, filtered, buffered* · *samples, then codes* · *the codes moved, unchanged* · *bias off, scales undone; RMS, power, frequency* · *offset and gain corrected* · *V, A, W, VA, PF, Hz*.
- Voltage and current keep the colours they have in every AC module.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 `[[demo]]`, p2 | Two quantities · Deux grandeurs | the two sources |
| s1 | p2 | Each has its own sensor · Chacune a son capteur | both sensors |
| s2 | p2 | Each is conditioned · Chacune est conditionnée | both conditioning blocks |
| s3 | p2 | They meet at the ADC · Elles se rejoignent au CAN | the ADC; two arrows into it |
| s4 | p2 | Across the interface · Par l’interface | the interface |
| s5 | p2 | Processed · Traitées | the microcontroller |
| s6 | p2 | Calibrated · Étalonnées | calibration |
| s7 | p2 | Engineering values · Valeurs physiques | the last block |
| s8 | p3 | Six places to look · Six points d’observation | the six eyes, in order |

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
| Steps | yes | the step's title | the 9 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: none in the PLAN.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means the last step seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *The ADC is drawn as one block with two inputs. Whether it holds one engine or two is the timing card’s question; do not answer it here.*
  - FR: *Le CAN est dessiné comme un seul bloc à deux entrées. Un convertisseur ou deux : c’est la question de la carte sur le temps ; n’y répondez pas ici.*
- **7e. Explore** (B11): none.

## 8. Faithfulness (the quality bar)

No number on the drawing.

- [x] **Simplification, and what the room is told**: blocks, not a schematic; the interface is drawn because the project treats the ADC as a separate chip.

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
| the drawing `capstone-architecture`: nine stops, and the same drawing in reverse for card 15 | Draw | the Benches lane, from §3 | asked by crossing 2913 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: steps, tags, arrows. **Asked**: one drawing with two walks.

## 13. Stand-in for the lecture

The brief page’s drawing (`p2`), live there, one still per step. English only.

## 14. Findings for the owner

None open. D3 applied: one drawing for cards 2 and 15.

## 15. Acceptance: how we know it is built right

- The eyes arrive last, after every stage.
- Card 15 uses this same drawing, not a copy.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
