# D2-070-01: The quantity starts to move

```yaml
id: D2-070-01-quantity-moves
card: "The quantity starts to move"
module: notes/Day02/070-ac-quantity/en.md
bench: Animation
library: "turning-phasor (a 2D scene library), played by this card's sequence"
dimensions: 2D
stand_in: "the existing Draw drawing `waveform-construction`, then the path strip of the brief page (`p1`) as a still"
optional_benches: [Draw]
real_thing: "the voltage of a 230 V, 50 Hz supply, as a phasor and as a wave"
minutes: 2.4
card_minutes: 2.4
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D4)
learner_action: "none"
predictions: []
seeds: []
key_variable: "the phasor's angle, which is time"
time_scale: "slowed 250 times: one 20 ms turn takes 5 s (stated on the stage)"
steps: 4
```

The approved picture is this card's sketch (`draw1`) on `bench-work/previews/u025-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The DC pass assumed the quantity stood still. Now it moves, and we walk the path a second time, from
> the quantity inwards, because time changes what every stage does.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Animation Bench — the phasor turning and drawing v(t) = V_peak·sin(2πft),
>          labelled 230 V RMS, 50 Hz; then Draw — the course path drawing with the AC pass marked from the quantity
>          inwards: RMS → isolation → ground and parasitics → conditioning and aliasing → jitter → true RMS and
>          power. Look for: a quantity that never stands still.
>          Status: needs Animation Bench: the turning phasor (stand-in: `waveform-construction`, existing) · needs
>                  Draw: AC-pass overlay on the path drawing

- **Insight**: the quantity now changes all the time, yet it does so in a pattern that two or three numbers can describe.
- **Kind of knowledge**: *a process in time* (the turn), then *a picture built up* (the path).
- **Why this bench, and why not a still**: a still sine does not show that the height of the turning arm **is** the voltage now; the turn and the trace on one clock do.
- **Key variable**: the phasor's angle, which is time.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 1.43 | 186 words ÷ 130 wpm |
| one turn watched in silence, then the path's six stops named | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **2.4 / 2.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 30`): the Flow is 788 words, 6.1 min; the four cards come to **19.6 min**, about 1.5 min more with the changes of bench
(the brief's estimate): inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**The scene `turning-phasor`** (general: any amplitude, frequency and phase). The course gives it 230√2 V, 50 Hz, 0°.

| Part (id) | What it is |
|---|---|
| `arm` | the phasor, length V_peak = 325.3 V (computed as 230√2), turning anticlockwise from 0° |
| `height` | its vertical part: *the voltage now*, in volts, no decimals |
| `trace` | v(t) over two cycles, 0 to 40 ms, drawn at the arm's own height, joined to it by a level dashed line |
| `formula` | *v(t) = V_peak · sin(2πft)* |
| `plate` | *230 V, 50 Hz, phase 0°* |

**The path** is not this scene's: it is the course's drawing `measurement-chain/every-stage` (Draw Bench) with the course's own layer, the second walk in order: *RMS (quantity) → isolation
(sensor) → ground, wiring (path) → conditioning and aliasing → when it looks (timing) → true RMS, power (firmware)*.
FR: *la tension maintenant; valeur efficace → isolement → masse, câblage → conditionnement et repliement → instant d'échantillonnage → valeur efficace vraie, puissance.*
**Colour**: the arm and trace amber, the height teal, each named. **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 *"Welcome back…"*, p2 | Until now the quantity stood still · Jusqu'ici, la grandeur ne bougeait pas | the arm at 0°, a flat line at 0 V, no trace |
| s1 | p3 *"So we go back to the start…"* | The second walk, from the quantity inwards · Le second parcours, depuis la grandeur (Draw) | the six stops, in order |
| s2 | p4 *"Here is the quantity…"* | 230 V, 50 Hz, phase 0° · 230 V, 50 Hz, phase 0° | the plate; the arm's length 325.3 V |
| s3 | p5, p6 the equation | The arm's height is the voltage now · La hauteur du vecteur est la tension à cet instant | two turns: 0, + 325, 0, − 325, 0 V |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the flat line's words | hold | lands whole | s0 |
| s1 | the six stops light in order, 3 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the arm draws in, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the arm turns twice, the trace drawn at its height, 10 s; held at 40 ms | 2 | the dashed level line joins the two | hold | lands whole | s3 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's transport (Previous, Play, Replay, Reset, Next, Speed, Autoplay); Symbols IEC \| US (IEC); EN \| FR (hidden when hosted); the hardware's own controls (§3) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the library's `params`, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 4 steps of §4a |
| The picture | yes | the voltage now | the parts of §3 |
| Controls | in View and Study | each control's value | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. None: the card has no activity.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): none on this card.
- **7d. Teacher tip** (B20; ours):
  - EN: *The arm is a drawing device: nothing turns in the socket. The supply's plate says 230 V, yet the arm is 325 V long: leave that open, the next card asks it.*
  - FR: *Le vecteur est un outil de dessin : rien ne tourne dans la prise. La plaque dit 230 V, mais le vecteur mesure 325 V : laissez la question ouverte, la carte suivante la pose.*
- **7e. Explore** (B11): the time by hand, 0 to 40 ms in 0.1 ms.

## 8. Faithfulness (the quality bar)

230 × √2 = **325.27 V** (*"325.3"* ✓). 1 / 50 Hz = 20 ms ✓. v(5 ms) = +325 V, v(10 ms) = 0, v(15 ms) = −325 V ✓. Slowed 250 times: 20 ms → 5 s ✓.

- [x] Animation: arm, height and trace share one clock and one scale; the slowing is stated.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the supply is 230 V RMS, 50 Hz, 0°, peak 230√2, as in the capstone; no converter on this card); A3 ✓; A4 ✓ (U025's cross-reference check);
A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F9 applied and re-checked 2026-12-23); A8 ✓.

## 9. Faults and non-ideal behaviour

None: a perfect sine. A real supply's shape is slightly flattened; the stage says *nominal*.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the arm and its height differ by name and line, not by hue alone. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s3 at 23 ms, with the path strip.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `turning-phasor`, the scene, and this card's sequence | an Animation Bench library | the Benches lane, from this section 3 | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The AC pass: `every-stage` with the course's own layer | `.benchdrawing` | the course, in Authoring | to make, once `measurement-chain` is released |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: scene libraries with `params`, a sequence per card, a stated slowing. The Draw drawing `waveform-construction` shows the idea.

**New here**: a phasor joined to its trace on one clock. The step that changes to the Draw Bench (s1) is a change of picture on the wall, shown as the course's page allows; if one card can carry only one bench, s1 is the drawing as a still.

Asked of Benches by crossing 2869 (2026-12-23).

## 13. Stand-in for the lecture

`waveform-construction` step by step, then the path strip as a still.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- The trace's end is level with the arm's tip at every instant.
- The path names the six stops in the Flow's order.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
