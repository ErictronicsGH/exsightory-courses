# D3-040-04: An average-responding meter assumes a sine

```yaml
id: D3-040-04-form-factor
card: "An average-responding meter assumes a sine"
module: notes/Day03/040-true-rms/en.md
bench: Equation
library: "form-factor (Equation work, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per wave (`p4`), live there"
optional_benches: []
real_thing: "an ideal average-responding meter: full-wave rectifier, perfect average, × π/(2√2)"
minutes: 4.3
card_minutes: 4.3
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D5)
learner_action: flash
predictions: [s2]
seeds: [S25 (harvest)]
key_variable: "the wave’s form factor against the fixed 1.11"
time_scale: "none"
steps: 7
```

The approved picture is this card's sketch on `bench-work/previews/u031-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> An average-responding meter rectifies, averages, and scales by a constant that assumes a sine. On a
> sine it reads correctly; the constant is the whole of its claim to RMS.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Equation — the meter's reading = 1.11 × rectified mean, beside the form factor FF = V_RMS / rectified mean,
>          with `simulate` driving the input with a sine, then a square, then a triangle. Worked examples: sine,
>          FF = π/(2√2) = 1.111, the meter is right; square, FF = 1.000, the meter reads 11 % high; triangle,
>          FF = 2/√3 = 1.155, the meter reads about 4 % low. Assumption: "the input is a sine" — breaks when the
>          waveform is anything else.
>          Look for: 1.11 is the sine's form factor, built into the instrument.
>          Status: ready
> ASK      flash (after the statement) — "Quick recall from Day 2: for which waveform is 0.707 the right constant?"
>          options: any periodic waveform | the sine | the square | any symmetrical waveform
>          answer: the sine
>          explain: 0.707 is 1/√2, the ratio of RMS to peak that the sine's shape produces; another shape has to be
>                   worked out. The meter's 1.11 is the same kind of constant: the sine's RMS over its rectified mean.
>          depth: use    practice: constructing explanations
> HARVEST  S25 — "0.707 is the sine's constant — I flagged it hard on Day 2. This meter has its cousin, 1.11, built
>          into its front end: it assumes every waveform you show it is a sine."

- **Insight**: The meter’s claim to RMS is one constant, and it is the sine’s.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: the constant stays still while the wave under it changes.
- **Key variable**: the wave’s form factor against the fixed 1.11.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.60 | 208 words ÷ 130 wpm |
| the flash quiz | 1.00 | estimate, from the brief's module estimate |
| three waves | 1.75 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.3 / 4.3** | the picture stands for the whole card |

**Module check** (`targetMinutes: 40`): the Flow is 1,583 words, 12.2 min; the seven cards come to **37.2 min**, about 3 min more with the moves between them: **about 40 of 40 min, no slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The equation, and the wave it is fed.**

- **Equation**: *reading = 1.11 × rectified average*; beside it *form factor = RMS ÷ rectified average*. The 1.11 is π/(2√2) = 1.1107 and is computed as such.
- **Assumption line**: *the input is a sine; breaks when the waveform is anything else*.
- **Graph**: two periods of a 1 V peak wave, dashed; the rectified wave, solid, its area faint amber; three levels: average (amber), true RMS (teal, wide), meter (rose, narrow, so that both show when they coincide).
- **Control**: *Wave*: sine · square · triangle.

FR: *moyenne redressée, valeur efficace vraie, facteur de forme, le multimètre affiche.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | Rectify, average, scale · Redresser, moyenner, mettre à l’échelle | the sine rectified; the average level |
| s1 | p2 | 1.11 is the sine’s form factor · 1,11 est le facteur de forme de la sinusoïde | 0.707 ÷ 0.637; the meter’s level lands on the RMS |
| s2 | p3 `[[ask]]`, p4 `[[pause]]` | For which waveform is 0.707 the right constant? · Pour quelle onde 0,707 est-il la bonne constante ? | held; the control locked |
| s3 | p5 `[[reveal]]` | The sine’s constant · La constante de la sinusoïde | the assumption line lights |
| s4 | p6 `[[demo]]`, p7 | A sine: right · Une sinusoïde : juste | 0.707 against 0.707 |
| s5 | p7 | A square wave: 11 % high · Un carré : 11 % trop haut | 1.111 against 1.000 |
| s6 | p7 | A triangle: about 4 % low · Un triangle : environ 4 % trop bas | 0.555 against 0.577 |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | the wave changes and its three levels move, 1 s; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: the controls and every result while the question is open (s2).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the flash quiz fires at s2 and is revealed by s3. Quoted verbatim in §1.
- **7b. Prediction points on the bench**: s2, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means answered and s6 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *The rectifier and the average are the last card’s picture, twice per cycle. The multiplication is the only part that knows about sines.*
  - FR: *Le redresseur et la moyenne sont l’image de la carte précédente, deux fois par cycle. Seule la multiplication suppose une sinusoïde.*
- **7e. Explore** (B11): after s6: the *Wave* control.

## 8. Faithfulness (the quality bar)

| Wave (1 V peak) | rectified average | true RMS | form factor | meter | error |
|---|---|---|---|---|---|
| sine | 0.637 | 0.707 | 1.111 | 0.707 | 0 |
| square | 1.000 | 1.000 | 1.000 | 1.111 | +11.1 % |
| triangle | 0.500 | 0.577 | 1.155 | 0.555 | −3.8 % |

✓ the Flow's *11 % high* and *about 4 % low*.

- [x] **Simplification, and what the room is told**: an ideal meter: no diode drop, no bandwidth limit, no counts.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U031's brief. No open finding.

## 9. Faults and non-ideal behaviour

None in the PLAN (the fault is card 5’s).

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the Equation work `form-factor`: equation, graph, three waves | Equation | the Benches lane, from §3 | asked by crossing 2903 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

An equation beside a graph fed by one of three waves; levels read from the same values; an assumption line that a step can light.

## 13. Stand-in for the lecture

The brief page's drawing as a still per wave (`p4`), live there. English only.

## 14. Findings for the owner

None open. None on this card.

## 15. Acceptance: how we know it is built right

- On the sine the meter’s level and the RMS coincide, and both can be seen.
- The readings are those of §8.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
