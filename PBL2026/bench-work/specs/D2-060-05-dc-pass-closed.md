# D2-060-05: The DC pass, closed

```yaml
id: D2-060-05-dc-pass-closed
card: "The DC pass, closed"
module: notes/Day02/060-dc-lab/en.md
bench: Draw
library: "dc-pass-closed: measurement-chain/every-stage with the course's own layer of numbered pins"
dimensions: 2D
stand_in: "the brief page's drawing as a still (`draw5`)"
optional_benches: []
real_thing: "the course's measurement path, with the lab's five rows on it"
minutes: 2.3
card_minutes: 2.3
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F11, D1–D4)
learner_action: "checkpoint"
predictions: []
seeds: [S4]
key_variable: "which stage each row of the table belongs to"
time_scale: "none (states, not a process in time)"
steps: 4
```

The approved picture is this card's sketch (`draw5`) on `bench-work/previews/u024-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> The path has now been walked once with a quantity that stands still: every error we injected located,
> quantified and, where it can be, fixed. A number that appears is not the same as a number you have
> earned.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — the course path drawing complete, each stage lit with the row number that entered there, and
>          the thesis written underneath. Status: needs Draw: path drawing, final state (reuse)
> ASK      checkpoint (after the statement) — "Look down your table: which single stage moved the reading the
>          most?"
>          items: largest row found | its place named (organ, pathway, processor) | whether calibration removed it
>          explain: In this chain four rows moved it by about 1 % each, so no single stage dominates: the error
>          is a sum of small, ordinary things. Row 2 looks largest by one count, which is the converter's rounding,
>          not the leads.
>          depth: understand    practice: analysing data
> HARVEST  S4 — "A number that appears is not a number you have earned. This afternoon we earned one: every
>          error we injected located, quantified, and where it could be, fixed, and we can say how far to trust what is
>          left."

- **Insight**: the error of a real chain is a sum of small, ordinary things, each with an address.
- **Kind of knowledge**: *an address for each fact*.
- **Why this bench, and why not a still**: the drawing the course has carried since Day 1 ends full: the table's five rows land on it one by one.
- **Key variable**: which stage each row of the table belongs to.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 1.28 | 166 words ÷ 130 wpm |
| the checkpoint: the room reads its own table | 1.00 | estimate, by D2·050's figures |
| **Card total / of which on the bench** | **2.3 / 2.3** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 25`): the Flow is 1,092 words, 8.4 min; the five cards come to **19.8 min**, about 3 min more with the changes of bench
(the brief's estimate): inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

| Part (id) | What it is |
|---|---|
| `every-stage` | the library's drawing, unchanged; its own inks (amber analog, teal digital) stay |
| `pin-1` | under SENSOR: *1 · shunt + 1 %* · *organ* |
| `pin-2`, `pin-3` | under CONDITIONING: *2 · copper in the leads*, *3 · offset* · *pathway* |
| `pin-4` | under ADC INPUT: *4 · not settled* · *where they meet* |
| `pin-5` | under REFERENCE: *5 · drift* · *processor* |
| `thesis` | *A number that appears is not the same as a number you have earned.* |

FR: *1 · shunt + 1 % · organe; 2 · cuivre dans les fils, 3 · décalage · voie; 4 · pas établi · là où ils se rencontrent; 5 · dérive · processeur*; *Un nombre qui s'affiche n'est pas un nombre
que l'on a mérité.* **Colour**: every pin rose, as D2·050 card 6's; the sketch's four hues would clash with the library's two. Stages with no pin sit a tone back. **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 `[[ask]]`, `[[pause]]` | Look down your table: which stage moved it most? · Regardez votre tableau : quelle étape a le plus bougé ? | the ten stages, no pin |
| s1 | p3 *"The path has now been walked once…"* | Five errors, five addresses · Cinq erreurs, cinq adresses | pins 1 to 5 |
| s2 | p4 *"In this chain no single stage dominated…"* | No one stage dominates: four of about 1 %, one of 0.5 % · Aucune étape ne domine : quatre d'environ 1 %, une de 0.5 % | +0.97, +1.05, +0.97, −0.48, +0.97 |
| s3 | p5 *"Day 1 began with…"*, p6 | The thesis, written under the path · La thèse, sous le chemin | the sentence |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the stages' names | hold | lands whole | s0 |
| s1 | the pins drop in, in order, 1.5 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | each pin takes its size | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the sentence writes itself, 1.5 s; held | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the drawing, *back*, *next*, the step's title |
| View (details) | everyone | the step list; zoom and pan (Study, Scope) |
| Edit (session only) | everyone; a student's own copy | a layer of their own over the drawing |
| Authoring | authors | the drawing's layers and steps |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 4 steps of §4a |
| The picture | yes | the thesis | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0. The PLAN's explain is said over s2, row 2's extra count included.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Careful readers will answer "the leads": 13 counts against 12. That one count is the converter's rounding. Then ask which rows calibration removed: all five.*
  - FR: *Les lecteurs attentifs répondront « les fils » : 13 pas contre 12. Ce pas de plus est l'arrondi du convertisseur. Demandez ensuite lesquelles l'étalonnage a supprimées : les cinq.*
- **7e. Explore** (B11): none.

## 8. Faithfulness (the quality bar)

Changes by row, in points of 1.000 A: +0.97, +1.05, +0.97, −0.48, +0.97; in codes 12, 13, 12, −6, 12 ✓ (*"four rows each moved the reading by about 1 %"*). Places as card 2's flash answers ✓.
*"Every error we put in"* (F10): the in-amp's gain error and CMRR, the converter's own INL, and noise were not injected, and the card no longer claims them ✓.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the course's models: truncating converter, 3.3 V, 12 bits; R_on 1 kΩ, C_s 10 pF); A3 ✓; A4 ✓ (U024's cross-reference check);
A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F11 applied and re-checked 2026-12-22); A8 ✓.

## 9. Faults and non-ideal behaviour

None injected.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): pins carry a number and words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s3: the sheet to keep.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `dc-pass-closed`: `every-stage` with the course's own layer of pins | `.benchdrawing` | the course, in Authoring | to make, once `measurement-chain` is released |
| Stills of every step, EN and FR | PNG | the course | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: the drawing and its clear space for pins (525's answer); it waits only for its release, and for 2801's change of words in FIRMWARE.

**New here**: nothing.

## 13. Stand-in for the lecture

The still from the brief page.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- Each row of card 2's table has one pin, at the place card 2 gave it.
- The thesis is worded as the Flow's.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
