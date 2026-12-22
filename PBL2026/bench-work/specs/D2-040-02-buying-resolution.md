# D2-040-02: Buying resolution with time

```yaml
id: D2-040-02-buying-resolution
card: "Buying resolution with time"
module: notes/Day02/040-oversampling/en.md
bench: Maths (Graph)
library: "extra-bits (Maths work)"
dimensions: n/a
stand_in: "the Equation block in Studio"
optional_benches: []
real_thing: "the relation n = log₄ N for averaged independent samples"
minutes: 1.6
card_minutes: 4.3
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F13, D1–D4); text proposals T1, T3 and T5 declined, the Flow stays as it is
learner_action: predict–observe–explain, numeric answer
predictions: []
seeds: [S19, S20, S54]
key_variable: "N, the samples averaged per reading"
time_scale: "none (no motion but the marker)"
steps: 5
```

The approved picture is this card's sketch on `bench-work/previews/u022-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> Averaging can buy real resolution, paid for in time: each extra bit costs four times as many
> samples. The rule is derived, not asserted.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench: Graph — n extra bits = log₄ N, derived in three steps on the card: averaging N
>          independent samples divides the noise by √N (RSS, from 030); one extra bit halves the step, so the
>          noise must halve, √N = 2, N = 4; each further bit, four times again. Worked examples: 12 → 14
>          bits, 16 samples; 12 → 16 bits, 256 samples; at 1 kS/s that is 62.5 and 3.9 readings a second.
>          Graph extra bits against N on a log axis.
>          Status: needs Maths Bench: Graph work `extra-bits` · stand-in: the Equation block
> ASK      poe (before the statement) — "To gain one extra bit of real resolution by averaging, how many
>          samples do you need?"
>          options: 2 | 4 | 10 | 16
>          answer: 4
>          reveal: the three steps, then the Graph
>          explain: Averaging N samples shrinks random noise by √N, one bit is a factor of two, so it takes
>          four samples, and every further bit four times as many again.
>          depth: understand    practice: developing models
> ASK      numeric (after the reveal) — "A 12-bit converter, and you want 14 bits. How many samples per
>          reading?"
>          answer: 16 ± 0
>          explain: Two extra bits cost 4² = 16 samples: sum them (at most 65,520, which still fits 16 bits)
>          and shift right by two.
>          depth: use    practice: computational thinking
> HARVEST  S19 — "Yesterday's sigma-delta sampled far faster than it reported, then filtered. This is the same
>          kind of trick in our own firmware, paid for with our own time."
> HARVEST  S20 — "And these are real bits, not just a number printed on a box, provided one condition holds.
>          That condition is the next card."
> SEED     plants S54 — "Two hundred and fifty-six twelve-bit samples add up to a twenty-bit sum. Notice where
>          you store it."

- **Insight**: each extra bit costs four times as many samples, so resolution is paid for in readings a second.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: on a log axis the rule is a straight line that climbs one bit per mark, and the price is read at the same point.
- **Key variable**: N, the samples averaged per reading.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the Flow, over the derivation and the Graph | 2.03 | the card's 264 words ÷ 130 wpm, the question included |
| the poe: answer window and tally | 1.00 | estimate, by D2·030's figures |
| the numeric: answer window and reveal | 1.00 | estimate, by D2·030's figures |
| marker moves | 0.25 | estimate, by D2·030's figures |
| **Card total / of which on the bench** | **4.3 / 1.6** | the bench's share: from its first stop in use to the end of the speech it carries |

**Module check** (`targetMinutes: 40`): the Flow is 1,494 words, 11.5 min; the seven cards come to **20.8 min**. The brief page said about 26, because it
added bench time that these tables count under the speech. Reported, not trimmed.

## 3. The scene: what is on the bench

One Graph instrument, `extra-bits`. Axes: **x**, samples averaged per reading N, log, ticks at the powers of four from 1 to 1,024; **y**,
extra bits n, linear, 0 to 5. Window: x from 0.7 to 1,500 and y from −0.5 to 5.5, so the end points and the axis numbers are not cut (Benches, 2794).

| Part (id) | What it is | Source |
|---|---|---|
| `rule` | the curve `log(x)/log(4)`, a straight line on these axes | √N = 2ⁿ, so N = 4ⁿ |
| `marks` | points at N = 1, 4, 16, 64, 256, 1,024 (n = 0 to 5) | the PLAN |
| `at-n` | the marker, with drop lines to both axes; N on a slider that steps through the powers of four | the PLAN's worked examples |
| `price` | readouts: noise ÷ √N · bits from a 12-bit converter · readings a second at 1,000 samples a second · largest sum of N codes · bits to hold it | the PLAN; seed S54 |
| `steps` | the derivation, three lines, revealed one at a time: *averaging N samples divides the noise by √N* · *one more bit halves the step, so √N = 2 and N = 4* · *n more bits: N = 4ⁿ* | the PLAN |

French: *la moyenne de N échantillons divise le bruit par √N* · *un bit de plus divise le pas par deux, donc √N = 2 et N = 4* ·
*n bits de plus : N = 4ⁿ*. Note on the stage: *independent samples of a steady input, noise as cards 3 and 4 require* · *échantillons
indépendants d'une entrée stable, avec le bruit que demandent les cartes 3 et 4*. **Colour**: the rule violet, the marker teal with its drop lines dashed.
**Meet the parts** (s0): the two axes and their names, no curve. **Framing**: one.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`).

| # | Flow paragraph | What changes | Values on the stage | Presenter's control |
|---|---|---|---|---|
| s0 | p1 `[[ask]]`, p2 `[[pause]]` | Meet the axes: samples spent, bits gained · Les axes : échantillons dépensés, bits gagnés | the axes' names | Next |
| s1 | p3–p4 *"Four. Here is why…"* | Averaging N samples divides the noise by √N; one bit needs it halved, so N = 4 · Un bit demande un bruit divisé par deux, donc N = 4 | √N = 2, N = 4 | Next |
| s2 | p5 *"Every further bit…"* | Each further bit costs four times as many again: N = 4ⁿ · Chaque bit de plus coûte encore quatre fois plus | N = 4ⁿ | Next |
| s3 | p6 `[[ask]]`, p8 *"Sixteen…"* | Two extra bits: 16 samples, 62.5 readings a second · Deux bits de plus : 16 échantillons, 62.5 lectures par seconde | 14 bits, 62.5 /s, 65,520 | Next |
| s4 | p8–p10 *"Four extra bits…"* | Four extra bits: 256 samples, under four readings a second, a sum of twenty bits · Quatre bits : 256 échantillons, moins de quatre lectures par seconde, une somme sur vingt bits | 16 bits, 3.91 /s, 20 bits | Next |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none; the curve waits for the poe | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | lines 1 and 2, then the point at 4 | 1 | the new line or point arrives; the marker's drop lines travel with it | hold | lands whole | s1 |
| s2 | line 3, the curve and its points | 1 | the new line or point arrives; the marker's drop lines travel with it | hold | lands whole | s2 |
| s3 | the marker moves to 16, **after** the numeric is answered | 1 | the new line or point arrives; the marker's drop lines travel with it | hold | lands whole | s3 |
| s4 | the marker moves to 256; held for S19 and S20 | 1 | the new line or point arrives; the marker's drop lines travel with it | hold | lands whole | s4 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall; the learner in Study Mode and Scope.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview | everyone | the Graph with its step's title, *back*, *next*, *full screen* |
| View | everyone | *Samples per reading (N)*: 1, 4, 16, 64, 256, 1,024 (default 16); the readouts; the tracer |
| Edit (session only) | everyone; a student's own copy | the slider's range, the converter's bits (12) and its rate (1,000 a second) |
| Authoring | authors | the Graph's own authoring |

- **The presenter's strip** (B20): the next stop's title and the tip (§7d). **Phone** (C6): the Graph, the slider, the readouts, Back and Next.
- **Locked**: the curve until the poe is answered; the marker at 16 until the numeric is (B9).

## 6. The frame

The Maths Bench's own frame: the Graph; the readings card with *bits from a 12-bit converter* as its one large value and the other four as its list; the note; the step's title. No other instrument.

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. The poe fires at p1 on s0, before the curve exists; the numeric at p6 on s2, before the marker moves to 16.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's two explains. In Study, done means both answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect "2" (halving is doubling) and "10". The rule needs independent samples: mains hum is not averaged away by it. It buys resolution, not accuracy: offset, reference error and INL come through untouched. In C, sum into a 32-bit variable: 256 samples overflow 16 bits.*
  - FR: *Attendez-vous à « 2 » (moitié, donc double) et « 10 ». La règle suppose des échantillons indépendants : le ronflement du secteur n'est pas éliminé ainsi. Elle achète de la résolution, pas de l'exactitude : décalage, erreur de référence et INL restent. En C, sommez sur 32 bits : 256 échantillons débordent 16 bits.*
- **7e. Explore** (B11; ours), after the last stop: at 1,000 samples a second, how many extra bits still leave ten readings a second? (3: N = 64 gives 15.6; N = 256 gives 3.9).

## 8. Faithfulness (the quality bar)

| N | n = log₄ N | noise ÷ | readings/s at 1 kS/s | largest sum, N × 4,095 | bits |
|---|---|---|---|---|---|
| 1 | 0 | 1 | 1,000 | 4,095 | 12 |
| 4 | 1 | 2 | 250 | 16,380 | 14 |
| 16 | **2** | 4 | **62.5** | **65,520** (≤ 65,535) | **16** |
| 64 | 3 | 8 | 15.625 | 262,080 | 18 |
| 256 | **4** | 16 | **3.906** | 1,048,320 (< 2²⁰ = 1,048,576) | **20** |
| 1,024 | 5 | 32 | 0.977 | 4,193,280 | 22 |

Every figure of the PLAN and the Flow ✓ (*"about 62"*, *"fewer than four"*, *"a twenty-bit number"*). In D2·020's measure, effective
resolution = log₂(full scale ÷ RMS noise): a 12-bit converter with 1 LSB of noise reads 12 − log₂ 1.041 = 11.94 bits, and 13.94 after sixteen: two bits gained ✓.

- [x] Plot rows: the expression is the rule derived on the card; axes named with units; checked at N = 16 → 2.
- [x] Equation rows: symbols N and n as the card writes them; both worked examples recomputed above.


**A1–A8**: A1 ✓ (Node and the program, above); A2 ✓ (the rule's limits are named); A3 ✓ (edge cases above); A4 ✓ (cross-references checked, U022); A5 ✓ (the time scale is
the yaml's); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None in the PLAN. What breaks the rule: too little noise (card 3), and samples that are not independent; both in the tip.

## 10. Accessibility, legibility and print

- **Wall** (C2): everything the room reads at 32 pt and 7:1; checked at 1920 × 1080 and 1024 × 768, EN and FR.
- **Reduced motion** (C3): every stop lands whole; the still and its title carry it.
- **Colour** (C4): one curve; the marker is told apart by its drop lines. Checked under protanopia, deuteranopia and tritanopia.
- **Keyboard** (C5): Next and Back; with a control in focus the arrow keys move it one step.
- **Print** (C8): the still of s4 with the table of §8.
- **Languages**: titles, labels and notes in `en` and `fr` (the French is our draft). Numbers, units and program text are not
  translated (as D2-030-01, F-c1-6).

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The work `extra-bits` (Maths work): this card's part, its stops and notes in EN and FR | `.benchmaths` | the Benches lane, from this spec | asked by crossing |
| Stills of every stop, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists** (the Graph, read 2026-12-22, D2-030-03 §12): a log x axis, curves, authored points, parameters on sliders, a note, steps with
`stage` and `say`.

**Asked already** (crossing 2789): a Maths work in a course card, shown at named steps (M1); readouts of an expression of the parameters, with
words and a unit (M2: here the five of `price`); a parameter on a list of stops (M4: here the powers of four); a marker bound to a
parameter (M5); words or `from` on an authored point (M6); the equation typeset (M7); a step that sets parameters (M9).

**Missing, new here**: (E1) log-axis ticks at powers of four; (E2) the derivation's lines revealed by step beside the Graph.

**Benches' answer (crossing 2794, 2026-12-22; a one-step version passes the bench's checker; the Equation block stays)**: the straight rule, the points at the powers of four (labelled with their pairs) and the marker work today, the marker with **the extra bits n on the slider** (0 to 5) and `x = 4^n` drawn dashed. Missing, in Maths' unit MTH19c, no date: the `price` readouts, a slider that shows N, drop lines on a point, a step that sets the marker, the typeset line, ticks at the powers of four (E1), the derivation by step (E2). Until E2, each line goes in its step's `say`. A step can show a graph without the rule (s0), but **that is not a lock**: the bench does not know the poe or the numeric was answered, so the presenter holds Next. The window of §3 is Benches' advice, not yet drawn.

## 13. Stand-in for the lecture

The Equation block in Studio: `n = log(N)/log(4)`, graphed against N on a log axis, with the two worked examples and the three steps as its lines. It loses the marker's readouts: the presenter reads them from the examples. Nothing is made twice.

## 14. Findings for the owner

None open. F1 and F4 are applied in the Flow and both harvests.

## 15. Acceptance: how we know it is built right

- At N = 16 and 256 the readouts are 14 and 16 bits, 62.5 and 3.91 readings a second, 16 and 20 bits.
- The run matches §4 on the wall, the presenter's window and Study Mode, stop for stop, with §8's numbers.
- B1, B5, B6, B9, B12, B13, B16 and C1–C8 checked on the built bench; no more than two movers (B7); nothing flashes (B8).
- ExSight's definition of done (quality bar E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
