# D3-030-01: When you sample matters as much as what you sample

```yaml
id: D3-030-01-loop-timeline
card: "When you sample matters as much as what you sample"
module: notes/Day03/030-sampling-instants/en.md
bench: Draw
library: "sampling/loop-or-timer-sampling (a Draw drawing, exists; steps assumed, loop, reads, drift; a time scale asked)"
dimensions: 2D
stand_in: "Draw's drawing as it is today (no time scale), or the brief page's drawing (`p1`), live there"
optional_benches: []
real_thing: "a firmware loop that reads a converter, prints the value over a serial line at 115,200 baud and checks a button"
minutes: 4.2
card_minutes: 4.2
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F6, D1–D4)
learner_action: poe
predictions: [s1]
seeds: [S17]
key_variable: "the interval from one read to the next"
time_scale: "slowed: 3.5 ms across the stage"
steps: 5
```

The approved picture is this card's sketch (`p1`) on `bench-work/previews/u030-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The ADC does not observe every instant; it takes samples at discrete time intervals. The firmware
> assumes those intervals are equal. When you sample matters as much as what you sample.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — a timeline of the loop: "read ADC", "print", "check button" as blocks of different widths (the
>          print's width changes with the string; the button branch runs only sometimes), with a tick at each ADC
>          read; above it, the evenly spaced ticks the firmware assumes. Drive: the assumed ticks first, then the
>          loop's blocks one at a time, then its actual ticks, drifting against the assumed row.
>          Look for: the interval between reads is the sum of everything else the loop did.
>          Status: Draw has `sampling/loop-or-timer-sampling` (five steps; this card stops before its timer step); asked
>          a time scale with real durations (a print is its characters × 10 bits ÷ 115,200 baud)
> ASK      poe (after the statement) — "Your loop reads the ADC, prints a value, checks a button, then reads the ADC
>          again. Is the time between two samples constant?"
>          options: yes — the code is the same every pass | no — it varies with what the print and the button check
>                   take | yes, but longer than intended      answer: no — it varies with what the print and the
>                   button check take
>          reveal: the Draw timeline; the actual ticks drift against the assumed ones
>          explain: in a loop the time from one read to the next is however long the rest of the pass took, and that
>                   depends on the string printed and on which branches ran.
>          depth: understand    practice: asking questions
> HARVEST  S17 — "On Day 1: one capacitor, many inputs, converted at different times — and I said 'when' would
>          matter today. It starts here with a single input: even one channel is converted when the loop gets round
>          to it."

- **Insight**: In a loop, the time from one sample to the next is the sum of everything else the pass did, so it changes from pass to pass and nothing records it.
- **Kind of knowledge**: *a picture built up*.
- **Why this bench, and why not a still**: the assumed instants stand first, alone; the passes then arrive one at a time and each read lands where its pass ended, so the drift is seen growing.
- **Key variable**: the interval from one read to the next.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.73 | 225 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 2.00 | estimate, from the brief's module estimate |
| moving through the steps | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.2 / 4.2** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 30`): the Flow is 990 words, 7.6 min; the four cards come to **20.3 min**, about 1.5 min more with the moves between cards: **about 22 of 30 min, some 8 min to spare**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The drawing** `sampling/loop-or-timer-sampling` exists in exsight-benches (`benches/draw/libraries/sampling/samples/`, read 2026-12-23): a 1600 × 900 artboard, the rows *Assumed*, *Paced by a loop* and *Paced by a timer*, the blocks *Read the converter*, *Print a value*, *Check a button*, and five steps: `assumed`, `loop`, `reads`, `drift`, `timer`. **It is reused, not redrawn.** This card shows the first four steps; `timer` is card 4's (spec `D3-030-04`).

**Asked of it** (D1, owner 2026-12-23): a time scale, and block lengths that are real durations.

| Part | Value | Source |
|---|---|---|
| time axis | 0 to 3.5 ms, a tick every 0.5 ms | fits five passes |
| one character on the serial line | 86.8 µs | 10 bits (start, 8 data, stop) ÷ 115,200 baud |
| the prints | `10.02`, `9.87`, `-10.02`, `10.02`, `-10.02`, each with CR and LF: 7, 6, 8, 7, 8 characters = 608, 521, 694, 608, 694 µs | characters × 86.8 µs; the print is sent before the loop goes on |
| the read | 2 µs, drawn as the tick itself | the course's converter: 1 µs window + 1 µs conversion (`course-accuracy.md` §3) |
| the button branch | 100 µs, on the third pass only | illustrative, and the stage says so; the same 100 µs as card 3's extra work |
| the assumed interval | 610 µs (shown as 0.61 ms) | one pass with a 7-character print, timed once: 2 + 608 |
| the reads | at 0, 610, 1,133, 1,929, 2,539 and 3,235 µs | the sums below, §8 |
| against the assumed instants | 0, 0, 87 µs early, 100 µs late, 100 µs late, 187 µs late | §8 |

Notes on the stage: *the read itself, 2 µs, is too thin to see at this scale* · *la lecture elle-même, 2 µs, est trop fine pour se voir à cette échelle*; *button branch: 0.1 ms, illustrative* · *branche du bouton : 0,1 ms, à titre d'illustration*. FR row names: *Supposé*, *Cadencé par une boucle*.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step. s0, s2, s3 and s4 are the drawing's own `assumed`, `loop`, `reads` and `drift`.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2 | What the firmware assumes: samples evenly spaced · Ce que le micrologiciel suppose : des échantillons régulièrement espacés | the *Assumed* row: six ticks, 0.61 ms apart |
| s1 | p3 `[[ask]]`, p4 `[[pause]]` | Is the time between two samples constant? · Le temps entre deux échantillons est-il constant ? | as s0; nothing of the loop yet |
| s2 | p4 `[[demo]]` | The loop: read, print, check the button, read again · La boucle : lire, afficher, tester le bouton, relire | the five passes arrive one at a time, each print as long as its characters |
| s3 | p5 `[[reveal]]`, first sentence | Each read comes when the rest of the pass is over · Chaque lecture arrive quand le reste du tour est terminé | the reads as ticks at the start of each pass; intervals 610, 523, 796, 610, 696 µs |
| s4 | p5, the rest; p6, p7 | The reads drift against the instants the firmware assumes · Les lectures dérivent par rapport aux instants supposés | each read joined to its assumed instant: 87 µs early, 100, 100 and 187 µs late |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the passes draw left to right, one at a time, 3 s in all | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the read ticks arrive in order, 1.5 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the joining marks arrive in order, 1.5 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: nothing of the loop is shown until the prediction is in (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 5 steps of §4a |
| The picture | yes | the last read: 187 µs late | the parts of §3 |
| Controls | no | — | the drawing has none |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: it fires at s1; s2 to s4 are its reveal. It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's own explain, over the answer; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *The third option, “yes, but longer than intended”, is half right: the interval is longer than the read alone, and it is also not constant. S17 fits on s4: even one channel is converted when the loop gets round to it.*
  - FR: *La troisième option, « oui, mais plus long que prévu », est à moitié juste : l'intervalle est plus long que la lecture seule, et il n'est pas constant non plus. S17 se place à s4.*
- **7e. Explore** (B11): none; the drawing has no controls.

## 8. Faithfulness (the quality bar)

One character: 10 ÷ 115,200 = 86.81 µs. Prints: 6 × 86.81 = 520.8; 7 × 86.81 = 607.6; 8 × 86.81 = 694.4 µs ✓. Passes (read + print + branch): 609.6, 522.8, 796.4 (694.4 + 2 + 100), 609.6, 696.4 µs ✓. Reads at 0, 609.6, 1,132.5, 1,928.9, 2,538.6, 3,235.0 µs ✓. Assumed instants every 609.6 µs: 0, 609.6, 1,219.3, 1,828.9, 2,438.6, 3,048.2. Differences: 0, 0, −86.8, +100.0, +100.0, +186.8 µs ✓ (shown as 87 early, 100, 100, 187 late).

**Sources**: the serial frame (one start bit, eight data bits, one stop bit) is the usual 8N1 setting, computed; the converter's 2 µs is `course-accuracy.md` §3.

- [x] **Simplification, and what the room is told**: a print that waits for its last character before the loop goes on (a buffered print would return sooner and vary differently); the button branch's 0.1 ms is illustrative and labelled so; the loop's own overhead is left out.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models: 12 bits on 3.3 V, 0.806 mV per LSB); A3 ✓; A4 ✓ (U030's cross-reference check: D3·020's hand-off, the 13:20 break, S17, D2·040, S73); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (no finding on this card; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN.* The card is itself the non-ideal behaviour: the interval moves with the string printed and the branch taken.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s4, and of s1 with the question.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `loop-or-timer-sampling` with a time scale and the block lengths of §3 | .benchdrawing | the Benches lane, from §3 | exists without the scale; the scale asked by crossing 2894 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: the drawing and its steps. **Asked**: a time axis on a drawing; a card that shows a range of a drawing's steps (this card `assumed` to `drift`, card 4 `timer`); a step that holds for a question before the next one draws.

## 13. Stand-in for the lecture

Draw's drawing as it is today carries every step without numbers; the brief page's drawing (`p1`) has the time scale and the values, in English only.

## 14. Findings for the owner

None open. No accuracy finding on this card. D1 (owner, 2026-12-23): reuse the drawing and ask for a time scale with real durations.

## 15. Acceptance: how we know it is built right

- No block or read tick of the loop shows before s2.
- Each print's length is its characters × 86.8 µs on the drawing's own time scale, and every read sits where its pass ended.
- The drift marks read 87 µs early, then 100, 100 and 187 µs late.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
