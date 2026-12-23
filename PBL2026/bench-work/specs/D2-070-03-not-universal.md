# D2-070-03: Is 0.707 universal?

```yaml
id: D2-070-03-not-universal
card: "Is 0.707 universal?"
module: notes/Day02/070-ac-quantity/en.md
bench: Animation
library: "wave-rms (a 2D scene library), played by this card's sequence"
dimensions: 2D
stand_in: "the brief page's drawing as a still per shape (`p3`)"
optional_benches: []
real_thing: "a sine, a square and a triangle wave, all with a 1 V peak"
minutes: 5.2
card_minutes: 5.2
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D4)
learner_action: "poe"
predictions: []
seeds: [S25]
key_variable: "the wave's shape, at the same peak"
time_scale: "none (states; each shape is two cycles wide)"
steps: 7
```

The approved picture is this card's sketch (`draw3`) on `bench-work/previews/u025-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> 0.707 is the sine's constant, not a universal one. Flag it hard: Day 3 · 040, true RMS against the meter, turns on
> exactly that hinge.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Animation Bench — card 2's scene, V_RMS = √(mean of v²), with v as a sine, then a square, then a
>          triangle, all with a 1 V peak; RMS read out as 0.707, 1.000 and 0.577 V; beside it, peak × 0.707 for each:
>          0.707 every time. Drive: sine → square → triangle. Look for: one match and two misses (the 0.707
>          rule reads the square 29 % low and the triangle 22 % high).
>          Status: needs Animation Bench: card 2's scene with a choice of shape (stand-in: the brief page's
>                  drawings as stills)
> ASK      poe (before the meters) — "Is the RMS of each of these the peak times 0.707?"
>          options: Yes, all three | Only the sine | The sine and the triangle | None of them
>          answer: Only the sine
>          reveal: the three RMS readings beside peak × 0.707
>          explain: 0.707 is 1/√2, the result of averaging sin² over a cycle; a square sits at its peak all the
>          time (RMS = peak) and a triangle spends less time near it (RMS = peak/√3 ≈ 0.577).
>          depth: understand    practice: analysing data
> SEED     plants S25 — "0.707 comes from the sine's shape. Another shape has its own number, and you have to work
>          it out. Remember whose it is: tomorrow we meet a meter that treats everything you show it as a sine."

- **Insight**: 0.707 comes from the sine's shape; change the shape and the number changes.
- **Kind of knowledge**: *a comparison across cases*.
- **Why this bench, and why not a still**: the picture is the one the room has just learned to read; only the shape changes, so the mean of v² visibly moves.
- **Key variable**: the wave's shape, at the same peak.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 1.71 | 222 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 1.50 | estimate, from the brief's module estimate |
| the three shapes, one after the other | 2.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.2 / 5.2** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 30`): the Flow is 788 words, 6.1 min; the four cards come to **19.6 min**, about 1.5 min more with the changes of bench
(the brief's estimate): inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

The scene `wave-rms`, view `wave`, defined in `D2-070-02-equal-heating.md` §3, with `hold: peak`. This card's `table` has the columns *shape · RMS · peak × 0.707 · the rule is…*

| Shape | mean of v² | RMS | peak × 0.707 | the rule is |
|---|---|---|---|---|
| sine | 0.500 V² | 0.707 V | 0.707 V | right |
| square | 1.000 V² | 1.000 V | 0.707 V | 29 % low |
| triangle | 0.333 V² | 0.577 V | 0.707 V | 22 % high |

FR: *forme · valeur efficace · crête × 0.707 · la règle donne; sinus, carré, triangle; juste, 29 % trop bas, 22 % trop haut.* **Colour**: as card 2. **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 *"For our 230 V RMS sinusoidal supply…"* | For this sine, the RMS is the peak times 0.707 · Pour ce sinus, la valeur efficace est la crête fois 0.707 | 325.3 V; 230 V |
| s1 | p2 `[[demo]]`, p3 `[[ask]]`, `[[pause]]` | Three shapes, the same peak · Trois formes, la même crête | 1 V peak each; every RMS a question mark; no v² |
| s2 | p5 `[[reveal]]` *"Only the sine."* | Sine: 0.707 V · Sinus : 0.707 V | 0.500 V²; 0.707 V |
| s3 | p5 *"The square's RMS equals its peak."* | Square: 1.000 V · Carré : 1.000 V | 1.000 V²; 1.000 V |
| s4 | p5 *"The triangle's is 0.577…"* | Triangle: 0.577 V · Triangle : 0.577 V | 0.333 V²; 0.577 V |
| s5 | p6 *"0.707 is one over the square root of two…"* | Half, all, a third: the mean of each square · La moitié, tout, un tiers : la moyenne de chaque carré | 1/√2; 1; 1/√3 |
| s6 | p7 *"So use 0.707 on a square or a triangle…"*, p8 | The 0.707 rule: right, 29 % low, 22 % high · La règle 0.707 : juste, 29 % trop bas, 22 % trop haut | 0 %; −29.3 %; +22.5 % |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | card 2's last picture, held | 0 | the two levels and their words | hold | lands whole | s0 |
| s1 | the three shapes draw in side by side, 1.5 s | 1 | each named | hold | lands whole | s1 |
| s2 | the sine opens with its v², mean and root, 2 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the same with the square, 2 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the same with the triangle, 2 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the three v² side by side, each with its mean | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | the table's last column fills; held | 1 | words, not colour | hold | lands whole | s6 |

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
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the RMS of the shape shown | the parts of §3 |
| Controls | in View and Study | each control's value | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s1, with every RMS hidden (B9). s2 to s4 are the reveal; the PLAN's explain is said over s5.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Someone may know that a pulse from 0 to its peak at 50 % duty (ordinary PWM) and a rectified sine also give 0.707. They are right: that is why we say the sine's constant, not "only the sine". The rule to keep: another shape has to be worked out. Tomorrow's meter uses 1.11 on the rectified average, and on a square it reads 11 % high, not low.*
  - FR: *Quelqu'un saura peut-être qu'une impulsion de 0 à sa crête, à 50 % de rapport cyclique (PWM ordinaire), et un sinus redressé donnent aussi 0.707. C'est juste : on dit donc la constante du sinus, pas « seulement le sinus ». Une autre forme se calcule. Le multimètre de demain applique 1.11 à la moyenne redressée : sur un carré il lit 11 % trop haut, pas trop bas.*
- **7e. Explore** (B11): the two shapes that share 0.707: *pulse, 0 to its peak, half the time* and *rectified sine* (F2).

## 8. Faithfulness (the quality bar)

∫sin² over a cycle = ½ → 0.70711; square 1; triangle ⅓ → 0.57735 ✓. 0.70711 / 1 − 1 = **−29.3 %**; 0.70711 / 0.57735 − 1 = **+22.5 %** (*"29 % low"*, *"22 % high"* ✓). Pulse at 50 %: mean of v² ½ → 0.70711;
rectified sine: the sine's square → 0.70711 ✓. Tomorrow's meter: 1.1107 × 1 = +11.1 % on the square; 1.1107 × ½ / 0.57735 = −3.8 % on the triangle ✓ (D3·040).

- [x] Every RMS is computed by the scene from the shape it draws, never looked up.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the supply is 230 V RMS, 50 Hz, 0°, peak 230√2, as in the capstone; no converter on this card); A3 ✓; A4 ✓ (U025's cross-reference check);
A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F9 applied and re-checked 2026-12-23); A8 ✓.

## 9. Faults and non-ideal behaviour

None: ideal edges and slopes, said on the model line.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the shapes carry their names; right and wrong are words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s6: three shapes and the table.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| This card's sequence on `wave-rms` | an Animation Bench sequence | the Benches lane, from this section 4 | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

As card 2's §12. **New here**: the choice of shape with the peak held, the three side by side, and a column named by the course. D3·040 card 4 can use the same scene again.

Asked of Benches by crossing 2869 (2026-12-23).

## 13. Stand-in for the lecture

The still of each shape from the brief page.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No RMS and no v² shows before s2.
- The words *only* and *sine* stand together nowhere on the stage as a claim about 0.707.
- The table's signs are written as words.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
