# D3-060-15: Where did every number come from?

```yaml
id: D3-060-15-reverse-walk
card: "Where did every number come from?"
module: notes/Day03/060-capstone/en.md
bench: Draw
library: "capstone-architecture (D3-060-02), walked backwards"
dimensions: 2D
stand_in: "the brief page's panel (`p15`), live there"
optional_benches: []
real_thing: "the whole AC path of the meter"
minutes: 7.7
card_minutes: 7.7
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: checkpoint
predictions: []
seeds: [S75 (harvest)]
key_variable: "the stage being answered for"
time_scale: "none"
steps: 11
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The lesson is not how to build an AC meter. It is how information about a physical quantity travels
> through a measurement system and is transformed, stage by stage, into a meaningful digital number.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — the capstone architecture from the second card, stepped backwards from the display to the mains as
>          the pairs report, each stage lighting as a pair names what it did to their number; then the room's opening
>          chains beside it.
>          Status: needs Draw: capstone architecture, reverse walk (same drawing, steps in reverse)
> ASK      checkpoint (after the statement) — "In pairs: pick one number on your meter and walk it back to the mains,
>          answering the project's questions (AC doc §32) at each stage it passed. Then compare with the chain you
>          wrote at the start."
>          items: the number and its unit | each stage it passed, and what happened to it there | the error each
>                 stage could add | what your opening chain left out
>          depth: create    practice: constructing explanations
> HARVEST  S75 — "Now take out the chain you wrote before you touched the simulator. What did it leave out?"

- **Insight**: Every stage did something to the number, and could have spoiled it.
- **Kind of knowledge**: *a process through stages*.
- **Why this bench, and why not a still**: the stages light in reverse, one for each answer a pair gives.
- **Key variable**: the stage being answered for.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.47 | 321 words ÷ 130 wpm |
| the learner action | 5.00 | estimate, from the brief's module estimate |
| driving the bench | 0.25 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **7.7 / 7.7** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **Card 2’s drawing**, all dim but the last block; each step lights one stage back.
- **Beside the lit stage**, what it did to real power, 612 W, as the example: *the display* · *the correction of each channel’s offset and gain* · *the average of v × i over whole cycles, after bias and scales* · *moved over SPI, unchanged* · *two rows of codes; a delay between them would land here* · *the level raised, the fast noise taken off* · *volts and amperes became two small voltages* · *v(t) and i(t): the energy the load takes*.
- **Beside the drawing**: room for the chains written on card 1.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | Pick one number · Choisissez un nombre | engineering values |
| s1 | p2 `[[ask]]`, p3 `[[pause]]` | Walk it back · Remontez le trajet | held while the pairs work |
| s2 | as pairs report | Calibration · Étalonnage | lit |
| s3 | as pairs report | Microcontroller · Microcontrôleur | lit |
| s4 | as pairs report | Interface · Interface | lit |
| s5 | as pairs report | ADC · CAN | lit |
| s6 | as pairs report | Conditioning · Conditionnement | both paths lit |
| s7 | as pairs report | Sensors · Capteurs | both lit |
| s8 | as pairs report | Source · Source | the whole path lit |
| s9 | p4, p5 (S75) | And your first chain? · Et votre première chaîne ? | the room’s chains beside it |
| s10 | p6 `[[transition]]` | Now I break some · Maintenant, j’en casse | the drawing, held |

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
- **Locked**: the example lines, until a pair has answered for that stage.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 11 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means one number walked back, and the gap in the first chain named.
- **7d. Teacher tip** (B20; ours):
  - EN: *Voltage and current walk back along one path each; power, power factor and apparent power need both. Ask a pair with a power number which path they took.*
  - FR: *La tension et le courant remontent chacun une voie ; la puissance, le facteur de puissance et la puissance apparente ont besoin des deux. Demandez à une paire qui a choisi une puissance quelle voie elle a prise.*
- **7e. Explore** (B11): any stage, by clicking it.

## 8. Faithfulness (the quality bar)

No number but the example’s 612 W.

- [x] **Simplification, and what the room is told**: blocks, not a schematic.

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
| the reverse walk of `capstone-architecture` | Draw | the Benches lane, from §3 | asked by crossing 2913 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

The same drawing with a second step list.

## 13. Stand-in for the lecture

The brief page’s drawing (`p15`), live there. English only.

## 14. Findings for the owner

None open. D3 applied.

## 15. Acceptance: how we know it is built right

- The walk goes from the display to the mains, never the other way.
- Lines appear only after a pair has spoken.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
