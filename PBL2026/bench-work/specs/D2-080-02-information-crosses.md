# D2-080-02: Isolation: information crosses, the path does not

```yaml
id: D2-080-02-information-crosses
card: "Isolation: information crosses, the path does not"
module: notes/Day02/080-isolation-and-safety/en.md
bench: Animation
library: "isolation-barrier (a 2D scene library), view optocoupler"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p2`)"
optional_benches: []
real_thing: "a phototransistor optocoupler carrying a digital level between two circuits with separate grounds"
minutes: 2.2
card_minutes: 2.2
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D4)
learner_action: "none"
predictions: []
seeds: [S57]
key_variable: "what crosses the barrier: light, and no wire"
time_scale: "slowed: one change of level takes 1 s; the real one takes microseconds"
steps: 6
```

The approved picture is this card's sketch (`p2`) on `bench-work/previews/u026-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Isolation lets the information pass while preventing an unwanted direct electrical connection. An
> optocoupler, for example, carries a digital signal across as light.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Animation Bench — an optocoupler across an isolation barrier: the input circuit and its LED on the left with
>          its own ground symbol, a dashed gap with light crossing it, the phototransistor and its pull-up on the
>          right with a different ground symbol; a pulse stepped across as light. Drive: left circuit → barrier
>          → light → right circuit → the two ground symbols highlighted. Look for: no wire crosses the dashed
>          line; the output side is an open-collector with a pull-up, the 010 card again, so a high input gives a
>          low output.
>          Status: needs Animation Bench: `isolation-barrier` (stand-in: the brief page's drawings as stills) · on-circuit version needs Electronics: optocoupler
>                  part (LED, phototransistor, CTR) and two separate reference nets on one sheet
> SEED     plants S57 — "Look at the two ground symbols. Across an isolation barrier they no longer have to be the
>          same ground. Hold that thought; it comes back at the end of today."

- **Insight**: the level gets across as light, while no conductor joins the two sides, so their grounds need not be the same.
- **Kind of knowledge**: *a process through stages*.
- **Why this bench, and why not a still**: the room sees the level arrive on the far side with nothing but light in between.
- **Key variable**: what crosses the barrier: light, and no wire.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.25 | 162 words ÷ 130 wpm |
| the level changed twice | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **2.2 / 2.2** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,395 words, 10.7 min; the six cards come to **27.2 min** (card 6, deferred, counted at 7.1), about 2 min more
with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**The scene `isolation-barrier`, 2D, defined here for cards 2, 3 and 4.** One idea on one stage: a dashed barrier, and what may cross it. Three views:

- `optocoupler` (this card). **Left**, amber: an input at 0 or 5 V, 330 Ω, an LED (1.2 V when lit), ground 1. **Right**, teal: 3.3 V, a 4.7 kΩ pull-up, a phototransistor, the output at
  its collector, ground 2. The barrier stands between them, dashed, named; the two grounds have different symbols' names and colours. The light is drawn as two arrows across the barrier, only while the LED is lit.
- `cases` (card 3). A source, a stage and a reader, the stage either a buffer (one shared ground) or an isolator (two grounds).
- `chain` (card 4). Five blocks and a barrier with four positions; everything on the mains side is shaded.

**Generality**: the values, block names, barrier positions, cases and words are parameters; the scene knows nothing of this course.
FR: *barrière d'isolement, côté entrée, côté microcontrôleur, masse 1, masse 2, la lumière traverse, sortie.* **Framing**: whole, on every step.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 | Information passes, no wire does · L'information passe, aucun fil ne passe | both circuits, the barrier; input low, LED dark, output high |
| s1 | p2 *"Let's say we have a sensor…"* | The side at a dangerous voltage · Le côté sous tension dangereuse | the left circuit marked |
| s2 | p3 *"In such a situation, we can use isolation"* | The barrier: the electrical path is broken · La barrière : le chemin électrique est coupé | the barrier marked |
| s3 | p4 *"The input side converts the electrical signal into light…"* | Input high: the LED lights · Entrée haute : la LED s'allume | 5 V; 11.5 mA; light crosses |
| s4 | p4 *"…and the output side detects the light"* | The transistor conducts: output low, inverted · Le transistor conduit : sortie basse, inversée | output low |
| s5 | p5; the SEED | Two grounds: they need not be the same · Deux masses : elles peuvent être différentes | ground 1, ground 2 marked |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none, a change of tone | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the barrier draws in, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the light's arrows cross, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the output line falls, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | none, a change of tone | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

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
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the output's level | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: none in the PLAN.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): none; S57 is planted over the held picture.
- **7d. Teacher tip** (B20; ours):
  - EN: *The output is upside down: input high gives output low, as with the open-drain pin of 010. Say so, and that firmware or the wiring turns it back.*
  - FR: *La sortie est inversée : entrée haute, sortie basse, comme la broche à drain ouvert du module 010. Dites-le, et que le programme ou le câblage la redresse.*
- **7e. Explore** (B11): the input high or low, after the guided pass.

## 8. Faithfulness (the quality bar)

LED current (5 − 1.2)/330 = **11.5 mA**; collector current with the output low about 3.3/4,700 = **0.70 mA**, so the part needs a current transfer ratio of only 6 %, well inside an ordinary phototransistor coupler's. The parts are generic; no maker is named.

- [x] No conductor crosses the barrier. The inversion is drawn and said.
- [x] Simplification, on the stage: *Slowed. The parts are inside one small package.* · *Ralenti. Les pièces sont dans un seul petit boîtier.*

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the course's models: 230 V, as in D2·070; the converter's 1 µs window where it is named); A3 ✓; A4 ✓ (U026's cross-reference
check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F9 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

None injected. A real barrier has a rated voltage and passes a little capacitive current; the rating is said on card 4 (F7).

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the two sides differ in colour and in the names of their grounds; lit and dark carry words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s5.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| This card's view and sequence on `isolation-barrier` | an Animation Bench scene library and sequence | the Benches lane, from §3 and §4 | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: scene libraries, sequences, the Symbols switch (B064). **New here**: the scene of §3; an LED and a phototransistor whose light is drawn across a barrier, with no moving charge.

Asked of Benches by crossing 2876 (2026-12-23).

## 13. Stand-in for the lecture

The still of each step from the brief page. It loses the change of level.

## 14. Findings for the owner

None open. As in D2·040 (owner, 2026-12-22: *"Leave them out"*), steps without a cue in the Flow are not given one; the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- Input high gives output low, on every surface.
- The two grounds never share a symbol, a name or a wire.
- The light is drawn only while the LED is lit.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
