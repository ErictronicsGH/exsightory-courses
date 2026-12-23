# D2-070-04: Crest factor

```yaml
id: D2-070-04-crest-factor
card: "Crest factor"
module: notes/Day02/070-ac-quantity/en.md
bench: Animation
library: "wave-rms (a 2D scene library), played by this card's sequence"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p4`)"
optional_benches: []
real_thing: "a square, a sine and a triangle wave, all of 230 V RMS"
minutes: 4.8
card_minutes: 4.8
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D4)
learner_action: "poe"
predictions: []
seeds: [S56]
key_variable: "the wave's shape, at the same RMS"
time_scale: "none (states)"
steps: 6
```

The approved picture is this card's sketch (`draw4`) on `bench-work/previews/u025-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Crest factor is the shape descriptor that decides what copes with what. Two waveforms with the same
> RMS can make very different demands on whatever has to measure them.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Animation Bench — card 2's scene, the three waveforms at the same RMS, 230 V: square peak 230 V, sine 325 V, triangle 398 V,
>          each with its crest factor (peak/RMS) printed: 1.00, 1.41, 1.73. Drive: hold the RMS; switch between
>          the waveforms. Look for: equal heating, peaks 73 % apart.
>          Status: needs Animation Bench: card 2's scene holding the RMS (stand-in: the brief page's drawings as
>                  stills)
> ASK      poe (before the statement) — "Same RMS, same heating. Which of the three has the highest peak?"
>          options: Square | Sine | Triangle | All the same
>          answer: Triangle
>          reveal: the three peaks and crest factors
>          explain: At equal RMS a wave that spends less of its time near its peak must reach a higher peak to
>          deliver the same heating, which is what crest factors of 1, 1.41 and 1.73 measure.
>          depth: understand    practice: analysing data
> SEED     plants S56 — "The RMS sets the heat. The peak is what the insulation, the converter's input range and
>          the meter in your hand have to survive. Keep the two apart."

- **Insight**: the RMS sets the heat, the shape sets the peak, and the path has to survive both.
- **Kind of knowledge**: *a comparison across cases*.
- **Why this bench, and why not a still**: holding the RMS while the shape changes lets the room see the peak climb with nothing else moving.
- **Key variable**: the wave's shape, at the same RMS.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 1.75 | 227 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 1.50 | estimate, from the brief's module estimate |
| the three waves, then the crest factors | 1.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.8 / 4.8** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 30`): the Flow is 788 words, 6.1 min; the four cards come to **19.6 min**, about 1.5 min more with the changes of bench
(the brief's estimate): inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

The scene `wave-rms`, view `wave` without v², defined in `D2-070-02-equal-heating.md` §3, with `hold: rms` at 230 V and the three shapes over one another on one axis, −400 to +400 V. This card's `table` has the
columns *shape · peak · crest factor*.

| Shape | peak | crest factor = peak ÷ RMS |
|---|---|---|
| square | 230 V | 1.00 |
| sine | 325 V | 1.41 |
| triangle | 398 V | 1.73 |

FR: *forme · crête · facteur de crête; toutes : valeur efficace 230 V, même échauffement.* **Colour**: square azure, sine amber, triangle rose, each named at its own peak; the RMS lime and dashed. **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 `[[demo]]`, p2 `[[ask]]`, `[[pause]]` | Same RMS, same heating · Même valeur efficace, même échauffement | 230 V RMS; the three names; no wave, every peak a question mark |
| s1 | p4 `[[reveal]]` *"…the square peaks at 230 V"* | Square: 230 V · Carré : 230 V | 230 V |
| s2 | p4 *"the sine at about 325 V"* | Sine: 325 V · Sinus : 325 V | 325 V |
| s3 | p4 *"and the triangle at about 398 V"* | Triangle: 398 V, the highest · Triangle : 398 V, la plus haute | 398 V |
| s4 | p5 *"The ratio of the peak to the RMS…"* | Crest factor: the peak divided by the RMS · Facteur de crête : la crête divisée par la valeur efficace | 1.00; 1.41; 1.73 |
| s5 | p6 *"Why does that matter to us?…"*, p7, p8 | The RMS sets the heat; the peak has to fit · La valeur efficace fixe l'échauffement ; la crête doit passer | 230 V beside 230, 325, 398 V |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | the RMS line draws in, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the square draws in, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the sine draws in, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the triangle draws in, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the third column fills, top to bottom | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the RMS line, then the three peaks, marked; held | 1 | the words *heat* and *peak* | hold | lands whole | s5 |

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
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the crest factor of the shape shown | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0, before any wave or peak shows (B9). s3 is the reveal.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *The reveal names the triangle first; let the three waves arrive after it. If asked about meters: the limit is on the specification's page, for true-RMS meters, and it is often lower near full scale. Quote a figure only from the manual in your hand.*
  - FR: *La réponse nomme d'abord le triangle ; laissez ensuite arriver les trois ondes. Si l'on parle des multimètres : la limite figure dans la fiche des appareils à valeur efficace vraie, souvent plus basse près de la pleine échelle. Ne citez un chiffre que le manuel en main.*
- **7e. Explore** (B11): none beyond card 3's shapes.

## 8. Faithfulness (the quality bar)

230 / 1 = 230 V; 230 × √2 = **325.27 V**; 230 × √3 = **398.37 V** ✓. Crest factors 1, 1.4142, 1.7321 ✓. 398.37 / 230 = 1.73: *"73 % apart"* ✓.
F7's wording is general; no maker's figure is quoted, because no manual was read directly.

- [x] All three waves are drawn on one axis at one scale; the RMS line is computed from each and is the same.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the supply is 230 V RMS, 50 Hz, 0°, peak 230√2, as in the capstone; no converter on this card); A3 ✓; A4 ✓ (U025's cross-reference check);
A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F9 applied and re-checked 2026-12-23); A8 ✓.

## 9. Faults and non-ideal behaviour

None injected. The card names the two limits that matter: the converter's range and the meter's crest factor.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the waves differ by shape and carry their names. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s4.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| This card's sequence on `wave-rms` | an Animation Bench sequence | the Benches lane, from this section 4 | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

As card 2's §12. **New here**: the shapes over one another with the RMS held.

Asked of Benches by crossing 2869 (2026-12-23).

## 13. Stand-in for the lecture

The still of each step from the brief page.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No wave and no peak shows at s0.
- The three RMS values computed from the drawn waves are all 230 V.
- No maker's name and no maker's figure is on the stage.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
