# D3-060-14: The final meter

```yaml
id: D3-060-14-final-meter
card: "The final meter"
module: notes/Day03/060-capstone/en.md
bench: Figure
library: "meter-face (D3-060-01), second state, twice"
dimensions: 2D
stand_in: "the brief page's panel (`p14`), live there"
optional_benches: []
real_thing: "the same panel meter as card 1"
minutes: 3.1
card_minutes: 3.1
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: checkpoint
predictions: []
seeds: [S4 (harvest)]
key_variable: "the document’s face against the room’s own"
time_scale: "none"
steps: 5
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The display shows voltage, current, frequency, real power, apparent power and power factor. The display
> is the final layer; the real value is everything that happened before those numbers appeared.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Figure — the AC doc §30 meter face from the first card, now with both waveforms; beside it, the room's own
>          View 6. Drive: compare face with face, number by number.
>          Look for: the face agrees with itself within its rounding: 230.4 V × 3.21 A = 739.6 VA against 739, and
>          612 / 739 = 0.828. Then ask which of its digits this chain has earned: 0.1 V is 0.04 % of the reading.
>          Status: needs Figure: `meter-face` (as in the first card, waveforms shown; its digits can take the room's own run)
> ASK      checkpoint (after the statement) — "Milestone 12. Present your final engineering values."
>          items: V, A, Hz, W, VA and PF from your own run | S = V_RMS·I_RMS and PF = P/S checked on your own face |
>                 no more digits than your chain supports
>          depth: use    practice: analysing data
> HARVEST  S4 — "On Day 1 I said a number that appears is not a number you have earned. Six numbers have just
>          appeared. The difference this afternoon is that you can say what every one of them went through to get
>          here."

- **Insight**: A number is earned when you can say what it went through, and a digit when the chain can support it.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: the first card’s face comes back beside one the room has made.
- **Key variable**: the document’s face against the room’s own.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 0.82 | 107 words ÷ 130 wpm |
| the learner action | 2.00 | estimate, from the brief's module estimate |
| driving the bench | 0.25 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **3.1 / 3.1** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **Left**: the document’s face, now with both waveforms: 230.4 V, 3.21 A, 50.02 Hz, 612 W, 739 VA, 0.828.
- **Right**: the same meter with the room’s own run in its digits. By default ac-meter at 3.21 A, inductive: 230.0 V, 3.21 A, 50.00 Hz, 369 W, 738 VA, 0.500.
- The waveforms are drawn from the numbers on each face: the document’s current 34.1° behind, the room’s 60°.
- **Two checks** beside them: S = V × I and PF = P ÷ S.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2 `[[demo]]` | The meter, with its waveforms · L’appareil, avec ses ondes | the left face |
| s1 | p2 | And yours · Et le vôtre | the right face, from View 6 |
| s2 | the checkpoint | Does it agree with itself? · Est-il cohérent ? | 739.6 VA against 739; 612 ÷ 739 = 0.828 |
| s3 | the checkpoint | Which digits are earned? · Quels chiffres sont mérités ? | 0.1 V in 230.4 V: 0.04 % |
| s4 | p3 (S4) | Everything before the display · Tout ce qui précède l’affichage | both faces, held |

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
- **Locked**: nothing.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 5 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means the room’s own six values presented and checked.
- **7d. Teacher tip** (B20; ours):
  - EN: *The document shows only that its load is shifted, not which way: 0.828 could lead or lag, and our drawing chooses lagging.*
  - FR: *Le document ne dit pas dans quel sens sa charge est déphasée : 0,828 peut être en avance ou en retard ; notre dessin choisit le retard.*
- **7e. Explore** (B11): the digits of the right face.

## 8. Faithfulness (the quality bar)

230.4 × 3.21 = 739.6 ✓; 612 ÷ 739 = 0.8281 ✓; 0.1 ÷ 230.4 = 0.043 % ✓; arccos 0.828 = 34.1° ✓. The program at 3.21 A, inductive: *230.0 V 3.21 A 50.00 Hz 369 W 738 VA* ✓.

- [x] **Simplification, and what the room is told**: the left face is the document’s example.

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
| the second state of `meter-face` | Figure | the Benches lane, from §3 | asked by crossing 2914 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Digits set from another work’s result, or typed.

## 13. Stand-in for the lecture

The brief page’s two faces (`p14`), a flat sketch below the realism gate; its right face runs the document’s load, not the room’s. English only.

## 14. Findings for the owner

None open. F9 and D5 applied.

## 15. Acceptance: how we know it is built right

- The waveforms agree with the numbers above them.
- The right face takes typed values if the two works cannot talk.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
