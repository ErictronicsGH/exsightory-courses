# D2-040-05: Which average?

```yaml
id: D2-040-05-which-average
card: "Which average?"
module: notes/Day02/040-oversampling/en.md
bench: Coding
library: "filters (Coding work), section averages"
dimensions: n/a
stand_in: "the same program as text on today's Coding Bench (nothing is lost but the number line)"
optional_benches: []
real_thing: "seven codes from the course's converter, in a firmware buffer"
minutes: 1.1
card_minutes: 2.5
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F13, D1–D4); text proposals T1, T3 and T5 declined, the Flow stays as it is
learner_action: numeric answer
predictions: []
seeds: [S24]
key_variable: "which of the three rules is applied to the same seven codes"
time_scale: "none (no motion)"
steps: 3
```

The approved picture is this card's sketch on `bench-work/previews/u022-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> The mean is the sum of the values divided by their number; the median is the middle value; the mode
> is the most frequent. Each is a correct average when used in the right context.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — `filters`, first screen: seven codes, 2046, 2047, 2047, 2048, 2047, 2049, 2048, with
>          mean, median and mode hidden until the room has answered.
>          Status: needs Coding Bench: `filters`
> ASK      numeric (after the statement) — "Codes: 2046, 2047, 2047, 2048, 2047, 2049, 2048. What is the
>          mean?"
>          answer: 2047.43 ± 0.01
>          reveal: the three averages shown
>          explain: The sum is 14,332 and 14,332 / 7 ≈ 2047.43, while the median (the fourth of the sorted
>          seven) and the mode are both 2047.
>          depth: use    practice: computational thinking
> SEED     plants S24 — "Mean, median, mode: three answers to 'what is the typical value?'. After the break a
>          fourth one turns up, and the mains is quoted in it."

- **Insight**: three correct averages of the same seven codes: two agree on 2047, and the mean falls between the codes.
- **Kind of knowledge**: *a relation between quantities*: three summaries of one set.
- **Why this bench, and why not a still**: on a number line the three rules are three things to look at: the balance point, the middle dot, the tallest stack.
- **Key variable**: which of the three rules is applied to the same seven codes.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the Flow outside the question | 1.51 | the card's 196 words ÷ 130 wpm, the question included |
| the numeric: working, answer window, reveal | 1.00 | estimate, by D2·030's figures |
| **Card total / of which on the bench** | **2.5 / 1.1** | the bench's share: from its first stop in use to the end of the speech it carries |

**Module check** (`targetMinutes: 40`): the Flow is 1,494 words, 11.5 min; the seven cards come to **20.8 min**. The brief page said about 26, because it
added bench time that these tables count under the speech. Reported, not trimmed.

## 3. The scene: what is on the bench

| Part (id) | What it is | Source |
|---|---|---|
| `arrival` | the seven codes in the order they came: 2046 2047 2047 2048 2047 2049 2048 | the PLAN |
| `line` | a number line, 2046 to 2049, each code a dot on its value, stacked | the same codes |
| `in-order` | the codes sorted, the fourth ringed (at s2 only) | the median |
| `mean`, `median`, `mode` | an upright at 2047.43; a ring on the fourth dot; a bracket on the tallest stack; each with its word and value | §8 |

FR: *moyenne arithmétique*, *médiane*, *mode*. **Meet the parts** (s0): the arrival row and the stacked dots. **Colour**: dots teal; mean amber, an upright;
median lime, a ring; mode white, a bracket. **Framing**: one.

**The program** `averages-run` (11 lines, all shown at s2):

```python
codes = [2046, 2047, 2047, 2048, 2047, 2049, 2048]

ordered = sorted(codes)
mean = sum(codes) / len(codes)
median = ordered[len(ordered) // 2]
mode = max(sorted(set(codes)), key=codes.count)

print("in order:", *ordered)
print("mean  ", f"{mean:.2f}")
print("median", median)
print("mode  ", mode)
```

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`).

| # | Flow paragraph | What changes | Values on the stage | Presenter's control |
|---|---|---|---|---|
| s0 | p1–p5, the definitions | Seven codes, in the order they came · Sept codes, dans leur ordre d'arrivée | the seven codes | Next |
| s1 | p6 `[[ask]]`, p7 `[[pause]]` | Work out the mean, the median and the mode · Calculez la moyenne, la médiane et le mode | the three names, no values | Next |
| s2 | the numeric's reveal | Mean 2047.43; median and mode 2047 · Moyenne 2047.43 ; médiane et mode 2047 | the three values | Next |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the dots stack on the line | 1 | each average lights the dots it is made from | hold | lands whole | s1 |
| s2 | the mean, then the median, then the mode, one press or 1 s apart | 1 | each average lights the dots it is made from | hold | lands whole | s2 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): on the wall the presenter, with Next and Back over the stops; the wall draws the stage flat, as
state, and computes nothing (the leader's device runs the program). In Study Mode and Scope the learner paces.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the card's section alone: the stage, the firmware's first lines, *back*, *play*, *next* and the step's name, **Run**, *full screen* |
| View (details) | everyone | the whole program, its text output, **Run**, *Replay*; the list `codes`, editable in Edit |
| Edit (session only) | everyone; a student's own copy | the editor on this card's cell, **Run**, **reset**, **compare**; nothing is saved to the course |
| Authoring (Course Studio) | authors | cells, stops and their titles, controls, presenter's notes, `allow`, Finish (runs recorded, publish) |

- **The presenter's strip** (B20): the next stop's title (§4a) and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait: the stage first, full width, its panels stacked; then the controls one per line; the step's
  title; Back and Next at 44 px. One finger scrolls the page. Fallback: the stills with their titles.

## 6. The frame

The Coding Bench draws no chrome of its own; the views draw the keys and steps it declares.

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| The play bar | yes | the stop's title | the stops of §4a |
| The stage | yes | the mean, 2047.43 | the arrival row, the number line, the three averages |
| The controls' row | in View and Study | each control's value | §5 |
| The outline (View) | yes | — | the work's sections |
| Edit's tools | in Edit | — | run, reset, compare |
| The trace | no | — | the runs pass the trace's 10,000 steps |

Run states: *recorded*, *running*, *done*. Nothing sits over the stage.

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at p6 on s1, with no value on the stage. s2 reveals it.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain. In Study, done means the numeric answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect the median read off the unsorted list: its fourth value is 2048. Sort first. Ask which of the three can never be a value the converter did not give: with an odd count, the median and the mode. S24: a fourth average comes after the break.*
  - FR: *Attendez-vous à la médiane lue dans la liste non triée : sa quatrième valeur est 2048. Triez d'abord. Demandez laquelle ne peut jamais sortir des valeurs données : avec un nombre impair, la médiane et le mode. S24 : une quatrième moyenne vient après la pause.*
- **7e. Explore** (B11; ours), after the last stop: in Edit, change one code to 3900. Which average moves? (the mean, to 2311.86 if the 2049 is changed; the next card's question).

## 8. Faithfulness (the quality bar)

Sum: 2046 + 3 × 2047 + 2 × 2048 + 2049 = 14,332; ÷ 7 = 2047.4286 → **2047.43** ✓. In order: 2046 2047 2047 **2047** 2048 2048 2049; the fourth is **2047** ✓.
Mode: 2047, three times ✓. Three values are above the median and one below, which is why the definition now says *before* and *after* (F8). The explore
figure: (14,332 − 2,049 + 3,900) ÷ 7 = 16,183 ÷ 7 = 2311.857, 2311.86. Steps: 91. No half step is added here: the card averages the codes themselves.

- [x] The numbers on the stage are the numbers the program prints; the stage adds none of its own.
- [x] **Run on the bench's own machine** (`@exsight/tools` 0.103.1, profile `python-p3@1`) and on **CPython**: same output, byte
  for byte, in every state (2026-12-22).
- [n/a] *Compiles for the named MCU*: the program models the converter and runs in Python; the stage says *modelled*.

**A1–A8**: A1 ✓ (Node and the program, above); A2 ✓ (truncating throughout; the real effect beside the ideal); A3 ✓ (edge cases above); A4 ✓ (cross-references checked, U022); A5 ✓ (the time scale is
the yaml's); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None in the PLAN.

## 10. Accessibility, legibility and print

- **Wall** (C2): everything the room reads at 32 pt and 7:1; checked at 1920 × 1080 and 1024 × 768, EN and FR.
- **Reduced motion** (C3): every stop lands whole; the still and its title carry it.
- **Colour** (C4): upright, ring and bracket. Checked under protanopia, deuteranopia and tritanopia.
- **Keyboard** (C5): Next and Back; with a control in focus the arrow keys move it one step.
- **Print** (C8): the still of s2 with the program.
- **Languages**: titles, labels and notes in `en` and `fr` (the French is our draft). Numbers, units and program text are not
  translated (as D2-030-01, F-c1-6).

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The work `filters` (Coding work), section `averages`: this card's part, its stops and notes in EN and FR | `.codebook` format 1 | the Benches lane, from this spec | asked by crossing |
| Stills of every stop, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists** (D2-030-01 §12, read in source 2026-12-22): the work format, sections, code cells with `label`, `reveal`,
`editable` and `presenter`; the Python machine, on which this program runs unchanged; text output; the story's stops; four views.

**Asked already** (crossing 2788, D2-030-01 §12 (a) to (h)), and used again here: a picture on the stage drawn from the
program's data; a paced play; stops that set the controls; layers and locks by stop; running at a reveal stage; one work
serving several cards; a control's value as its decimal; a program's words in two languages.

**Missing, new here**: (q) a number line of stacked values with three kinds of mark (upright, ring, bracket). The same picture could be asked of the Figure or Maths Bench if the lane prefers.

**Benches' answer (crossing 2793, 2026-12-22; nothing built, the stand-in stays)**: (q) `stack`, `upright`, `ring`, `bracket` on a one-axis picture: COD14d. `statistics` (`mean`, `median`, `mode`) comes in COD14c.

## 13. Stand-in for the lecture

The program and its text output, which carries every number.

## 14. Findings for the owner

**Text proposal T3 (not accuracy): declined** (owner, 2026-12-22: *"Leave them out"*); the presenter speaks these moments unscripted. The record: The Flow ends on the pause; the answer and S24's seed have no words. A draft: *"[[reveal]] The mean is 2047.43. The median and the mode are both 2047. Three answers to one question: what is the typical value? After the break a fourth one turns up, and the mains is quoted in it."* (36 words.)

## 15. Acceptance: how we know it is built right

- No average is on the stage before the numeric is answered.
- The run matches §4 on the wall, the presenter's window and Study Mode, stop for stop, with §8's numbers.
- B1, B5, B6, B9, B12, B13, B16 and C1–C8 checked on the built bench; no more than two movers (B7); nothing flashes (B8).
- ExSight's definition of done (quality bar E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
