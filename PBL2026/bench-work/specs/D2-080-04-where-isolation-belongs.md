# D2-080-04: Where galvanic isolation belongs

```yaml
id: D2-080-04-where-isolation-belongs
card: "Where galvanic isolation belongs"
module: notes/Day02/080-isolation-and-safety/en.md
bench: Animation
library: "isolation-barrier (a 2D scene library), view chain"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p4`)"
optional_benches: []
real_thing: "the blocks of the capstone's AC meter, with the barrier at each of the four places real meters use"
minutes: 4.4
card_minutes: 4.4
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D4)
learner_action: "poll"
predictions: []
seeds: []
key_variable: "the position of the barrier"
time_scale: "none (states)"
steps: 7
```

The approved picture is this card's sketch (`p4`) on `bench-work/previews/u026-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Galvanic isolation is a boundary in the measurement system, and where it is placed is a design
> decision.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Animation Bench — card 2's scene, the capstone meter's blocks, sensor → signal conditioning → ADC → digital interface →
>          processing, with a dashed barrier drawn in turn at four places: at the sensor (a current or voltage
>          transformer isolates), between conditioning and ADC (an isolation amplifier), between ADC and
>          interface (a digital isolator, ADC powered on the mains side), after processing (the whole meter at
>          mains potential, only isolated outputs leaving it). Drive: after the poll, draw each
>          barrier and shade what must then be powered on the mains side. Look for: the barrier moving, and the
>          mains side growing or shrinking with it.
>          Status: needs Animation Bench: `isolation-barrier` (stand-in: the brief page's drawings as stills)
> ASK      poll (after the statement) — "Where would you draw the isolation boundary?"
>          options: At the sensor | Between conditioning and the ADC | Between the ADC and the digital
>          interface | After processing
>          explain: All four are used in real meters, the last only in a closed case with isolated outputs: moving the barrier toward the processor puts
>          more of the chain, and a power supply for it, on the mains side, while moving it toward the sensor
>          asks the barrier to carry an analog signal accurately.
>          depth: create    practice: designing solutions
> FAULT    The barrier drawn after processing, and an ordinary, un-isolated USB debugger plugged in: the MCU sits
>          on the mains side and the laptop is bonded to it.

- **Insight**: every position is used; moving the barrier trades a harder signal to carry against more of the meter living at mains potential.
- **Kind of knowledge**: *a comparison across cases*.
- **Why this bench, and why not a still**: one barrier moves along one chain, and the shaded part grows with it.
- **Key variable**: the position of the barrier.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.86 | 242 words ÷ 130 wpm |
| the poll: choose, compare, discuss | 1.50 | estimate, from the brief's module estimate |
| the barrier at four places | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.4 / 4.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,395 words, 10.7 min; the six cards come to **27.2 min** (card 6, deferred, counted at 7.1), about 2 min more
with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

View `chain` of `isolation-barrier`, defined in `D2-080-02-information-crosses.md` §3. Five blocks with the capstone's names: sensor, conditioning, ADC, digital interface, processing. Everything left of the barrier is shaded and named *mains side*.

| Position | What carries the signal across | On the mains side |
|---|---|---|
| at the sensor | the sensor itself: a current or voltage transformer; analog | the sensor's input only |
| conditioning, ADC | an isolation amplifier; analog | sensor, conditioning and their supply |
| ADC, interface | a digital isolator; bits | sensor, conditioning, ADC and their supply |
| after processing | isolated outputs; bits | the whole meter, in a closed case |

At the first position the barrier passes **through** the sensor block. FR: *côté secteur, côté sûr, capteur, conditionnement, CAN, interface numérique, traitement, barrière d'isolement.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 | The chain of tomorrow's AC meter · La chaîne du compteur alternatif de demain | five blocks, no barrier, no shading |
| s1 | p2 `[[ask]]`, `[[pause]]`, p3 | Where would you draw the boundary? · Où placer la frontière ? | the same |
| s2 | p4 `[[demo]]` *"Put the barrier at the sensor…"* | At the sensor: it isolates by itself · Au capteur : il isole par lui-même | position 1 |
| s3 | p4 *"between conditioning and the ADC…"* | An isolation amplifier carries an analog signal · Un amplificateur d'isolement transmet un signal analogique | position 2 |
| s4 | p4 *"between the ADC and the digital interface…"*, p5 | A digital isolator carries the bits · Un isolateur numérique transmet les bits | position 3 |
| s5 | p6 *"Draw it after processing…"* | The whole meter lives at mains potential · Tout le compteur est au potentiel du secteur | position 4; *no ordinary debugger* |
| s6 | p7 | The barrier is where they stop, up to its rating · La barrière les arrête, jusqu'à sa tension assignée | the four positions, faint, held |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the barrier draws in; the shading follows, linked, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the barrier moves; the shading follows, linked, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the barrier moves; the shading follows, linked, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the barrier moves; the shading follows, linked, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | none, a change of tone | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s6 |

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
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the barrier's position, in words | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s1, over the chain with no barrier; no position shows before the vote (B9).
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, at s5; in Study, done means a position chosen and its reason written.
- **7d. Teacher tip** (B20; ours):
  - EN: *Someone may have built a meter with its processor on the mains side: let them say what may be plugged into it. The answer is only isolated outputs.*
  - FR: *Quelqu'un a peut-être conçu un compteur dont le processeur est côté secteur : demandez-lui ce que l'on peut y brancher. Réponse : seulement des sorties isolées.*
- **7e. Explore** (B11): the four positions, in any order.

## 8. Faithfulness (the quality bar)

No numbers. **Source for the fourth position**: Texas Instruments' electricity-meter designs SLAA638A, TIDUF25A and TIDUF27A, read as search extracts, describe non-isolated debug and programming headers beside isolated pulse outputs, and warn against
connecting a PC to the former while on mains. Makers are cited here only; no name is on the stage.

- [x] The shading ends exactly at the barrier at every position.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the course's models: 230 V, as in D2·070; the converter's 1 µs window where it is named); A3 ✓; A4 ✓ (U026's cross-reference
check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F9 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

The PLAN's FAULT, verbatim in §1: at s5 an ordinary debugger is marked *no*. It is drawn as a crossed-out plug, never as a connected laptop.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the mains side is shaded and named. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s6.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| This card's view and sequence on `isolation-barrier` | an Animation Bench scene library and sequence | the Benches lane, from §3 and §4 | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

As card 2's §12. **New here**: a barrier with named positions along a chain, the shading tied to it.

Asked of Benches by crossing 2876 (2026-12-23).

## 13. Stand-in for the lecture

The still of each step from the brief page. It loses only the movement between positions.

## 14. Findings for the owner

None open. As in D2·040 (owner, 2026-12-22: *"Leave them out"*), steps without a cue in the Flow are not given one; the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No barrier and no shading before the vote.
- At position 1 the barrier passes through the sensor, not beside it.
- The debugger is marked only at position 4.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
