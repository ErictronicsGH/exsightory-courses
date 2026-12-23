# D3-060-01: From v(t) and i(t) to 230 V, 4.2 A and 0.86 PF

```yaml
id: D3-060-01-meter-face
card: "From v(t) and i(t) to 230 V, 4.2 A and 0.86 PF"
module: notes/Day03/060-capstone/en.md
bench: Figure
library: "meter-face (Figure, new; two states; also card 14)"
dimensions: 2D
stand_in: "the brief page's panel (`p1`), live there"
optional_benches: []
real_thing: "a panel-mounted AC power meter with a backlit display, about 96 × 96 mm"
minutes: 5.0
card_minutes: 5.0
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: checkpoint
predictions: []
seeds: [S75 (plant)]
key_variable: "none: one still"
time_scale: "none"
steps: 2
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The quantities we want are not digital numbers; they are a continuously varying voltage and current.
> The meter builds a chain of representations that a microcontroller can process, and you must be able
> to say where every final number came from.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Figure — the AC doc §30 meter face, numbers only, waveforms hidden: 230.4 V, 3.21 A, 50.02 Hz, 612 W,
>          739 VA, PF 0.828. Its caption: another load than the title's (3.21 A at 0.828, not 4.2 A at 0.86).
>          Drive: put it up, say nothing about it, move on.
>          Look for: the motivates question — every one of these numbers will have to be defended by the end.
>          Status: needs Figure: `meter-face`, a realistic panel meter, unbranded, two states (numbers; numbers and waveforms;
>                  from AC doc §30; reused at Milestone 12)
> ASK      checkpoint (after the statement) — "Before you touch the simulator: write down the path from the mains to
>          the display as a chain of stages. Keep it."
>          items: one stage per line, from the quantity to the display | for each, the form the information takes
>                 there (volts, ±1 V, codes, samples, V², W…)
>          depth: understand    practice: developing models
> SEED     plants S75 — "Keep the chain you have just written. At the end of the afternoon you will hold it against
>          the one you built."

- **Insight**: Six confident numbers mean nothing until you can say where each one came from.
- **Kind of knowledge**: *a spatial structure*.
- **Why this bench, and why not a still**: a still is what the card needs: the face is put up and nothing is said about it.
- **Key variable**: none: one still.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.98 | 257 words ÷ 130 wpm |
| the learner action | 3.00 | estimate, from the brief's module estimate |
| driving the bench | 0.00 | inside the lines above |
| **Card total / of which on the bench** | **5.0 / 5.0** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **One realistic panel meter of our own, unbranded**: a square black bezel, a glass front, a lit display with its own digits, and the six readings of the project document: 230.4 V, 3.21 A, 50.02 Hz, 612 W, 739 VA, 0.828. Labels *Voltage, Current, Frequency, Real power, Apparent power, Power factor*, units *V RMS, A RMS, Hz, W, VA*.
- **Two states**: *numbers* (this card) and *numbers and waveforms* (card 14). The digits are values, not a picture, so card 14 can take the room’s own run.
- **Caption, under the meter**: *Another load than the title’s: 3.21 A at 0.828, not 4.2 A at 0.86.* · *Une autre charge que celle du titre : 3,21 A à 0,828, et non 4,2 A à 0,86.*
- No terminals or wiring: the project is simulated, and nobody is shown how to connect one.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 to p5 | Six numbers · Six nombres | the meter, numbers only |
| s1 | p6 `[[ask]]` | Write the path as a chain · Écrivez le trajet comme une chaîne | held through the checkpoint |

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
| Steps | yes | the step's title | the 2 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means the chain is written and kept (S75).
- **7d. Teacher tip** (B20; ours):
  - EN: *Say nothing about the meter, even if asked: the last two cards answer. The chain must be kept, on paper or in the notes.*
  - FR: *Ne dites rien de l’appareil, même si on vous interroge : les deux dernières cartes répondent. La chaîne doit être conservée, sur papier ou dans les notes.*
- **7e. Explore** (B11): none.

## 8. Faithfulness (the quality bar)

230.4 × 3.21 = 739.6 VA against 739 shown; 612 ÷ 739 = 0.8281 ✓. The face is the document’s own example (§30).

- [x] **Simplification, and what the room is told**: the display is an example; nothing measured it.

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
| the figure `meter-face`: one realistic meter, two states, digits as values | Figure | the Benches lane, from §3 | asked by crossing 2914 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Values set by the card; two named states.

## 13. Stand-in for the lecture

The brief page’s sketch (`p1`) as a still: a flat face, below the realism gate, and said to be a sketch. English only.

## 14. Findings for the owner

None open. F9 and D5 applied.

## 15. Acceptance: how we know it is built right

- The waveforms are nowhere on this card.
- No maker’s name, and no terminal is shown.
- The caption is legible at the back of the room.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
