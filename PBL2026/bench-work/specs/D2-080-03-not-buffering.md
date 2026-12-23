# D2-080-03: Isolation is not buffering

```yaml
id: D2-080-03-not-buffering
card: "Isolation is not buffering"
module: notes/Day02/080-isolation-and-safety/en.md
bench: Animation
library: "isolation-barrier (a 2D scene library), view cases"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p3`)"
optional_benches: []
real_thing: "four measuring situations, each needing a buffer or an isolator"
minutes: 2.5
card_minutes: 2.5
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D4)
learner_action: "flash"
predictions: []
seeds: []
key_variable: "whether the two sides may share a ground"
time_scale: "none (states)"
steps: 5
```

The approved picture is this card's sketch (`p3`) on `bench-work/previews/u026-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Buffering keeps the electrical connection while preventing the source from being loaded. Isolation
> lets the information cross while deliberately preventing the direct electrical path itself.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Animation Bench — card 2's scene: after each answer, the case drawn as a buffer on one shared ground or
>          an isolator with two grounds.
>          Status: needs Animation Bench: `isolation-barrier` (stand-in: the brief page's drawings as stills)
> ASK      flash (after the statement, four short rounds) — "Buffer, or isolator?"
>          options: Buffer | Isolator
>          answer: (1) a 100 kΩ sensor that cannot charge the ADC's sampling capacitor in time → buffer;
>          (2) a shunt in the live conductor of a 230 V supply, read by an MCU → isolator; (3) a thermocouple
>          welded to a heater element at mains potential → isolator; (4) a high-impedance divider into a meter
>          on the same ground → buffer
>          explain: A buffer answers a loading problem on a shared ground; an isolator answers a problem with
>          the connection itself: a dangerous potential, a fault path, or a ground difference.
>          depth: use    practice: constructing explanations

- **Insight**: a buffer solves loading on a shared ground; an isolator solves a problem with the connection itself.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: each answer is followed by the same drawing with one ground or two, which is the difference in question.
- **Key variable**: whether the two sides may share a ground.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 0.52 | 67 words ÷ 130 wpm |
| four rounds: ask, vote, reveal | 2.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **2.5 / 2.5** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,395 words, 10.7 min; the six cards come to **27.2 min** (card 6, deferred, counted at 7.1), about 2 min more
with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

View `cases` of `isolation-barrier`, defined in `D2-080-02-information-crosses.md` §3. A source on the left, the stage in the middle, the reader on the right.

| Round | Source | Reader | Answer | Reason on the stage |
|---|---|---|---|---|
| 1 | 100 kΩ sensor | ADC input | Buffer | too weak to charge the capacitor in 1 µs |
| 2 | shunt in the live wire, 230 V | MCU | Isolator | the shunt sits at mains potential |
| 3 | thermocouple welded to a heater | MCU | Isolator | the junction is at mains potential |
| 4 | high-impedance divider | meter, same ground | Buffer | the only problem is loading |

FR: *suiveur (buffer) ; isolateur ; une masse commune ; deux masses.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1, p2 | Buffer or isolator? · Suiveur ou isolateur ? | source, an empty stage, reader; no ground drawn |
| s1 | `[[ask]]` round 1 | Buffer: loading, on one ground · Suiveur : un effet de charge, sur une seule masse | case 1, one ground |
| s2 | round 2 | Isolator: the shunt is at mains potential · Isolateur : le shunt est au potentiel du secteur | case 2, two grounds |
| s3 | round 3 | Isolator: the junction touches the mains · Isolateur : la soudure est au potentiel du secteur | case 3, two grounds |
| s4 | round 4, `[[pause]]` | Buffer: loading again, on one ground · Suiveur : encore un effet de charge, sur une seule masse | case 4, one ground |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the stage and the ground draw in, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the stage and the grounds draw in, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the stage and the grounds draw in, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the stage and the ground draw in, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; Symbols IEC \| US (IEC) where a circuit is drawn; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the library's `params`, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 5 steps of §4a |
| The picture | yes | the answer: buffer or isolator | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1, four short rounds. Each round shows its source and reader with the stage empty; the stage and the grounds arrive after the vote (B9).
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, after round 4; in Study, done means the four answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *If someone answers "both" for the shunt, agree: an isolator often has a buffer in front of it. The question is which problem each one solves.*
  - FR: *Si quelqu'un répond « les deux » pour le shunt, c'est juste : un isolateur est souvent précédé d'un suiveur. La question est de savoir quel problème chacun résout.*
- **7e. Explore** (B11): none.

## 8. Faithfulness (the quality bar)

Round 1 under the course's converter (R_on 1 kΩ, C_s 10 pF, 1 µs window): τ = 101 kΩ × 10 pF = **1.01 µs**, and settling to ½ LSB from full scale takes 13 ln 2 = 9.01 τ = **9.1 µs**, so 1 µs is far too short ✓. The other three are arguments
from potential, not numbers.

- [x] A buffer is drawn with one ground, an isolator with two and a dashed barrier through it.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the course's models: 230 V, as in D2·070; the converter's 1 µs window where it is named); A3 ✓; A4 ✓ (U026's cross-reference
check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F9 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

None injected.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the answer is written; the mains side carries the words *mains side*. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s4.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| This card's view and sequence on `isolation-barrier` | an Animation Bench scene library and sequence | the Benches lane, from §3 and §4 | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

As card 2's §12. **New here**: a stage that is empty until the answer, then a buffer or an isolator.

Asked of Benches by crossing 2876 (2026-12-23).

## 13. Stand-in for the lecture

The still of each step from the brief page. Nothing is lost.

## 14. Findings for the owner

None open. The PLAN had no SHOW on this card; the owner accepted one (D2), and the Flow is unchanged. As in D2·040 (owner, 2026-12-22: *"Leave them out"*), steps without a cue in the Flow are not given one; the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No stage and no ground shows before its round is answered.
- Cases 1 and 4 have one ground; cases 2 and 3 have two.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
