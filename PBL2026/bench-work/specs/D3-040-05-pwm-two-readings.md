# D3-040-05: On PWM, the meter is wrong by a predictable amount

```yaml
id: D3-040-05-pwm-two-readings
card: "On PWM, the meter is wrong by a predictable amount"
module: notes/Day03/040-true-rms/en.md
bench: Maths (Graph)
library: "pwm-two-readings (Maths work, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p5`), live there with its slider"
optional_benches: [Electronics]
real_thing: "an ideal 0/1 V PWM wave read by an ideal AC-coupled average-responding meter and by firmware that subtracts the mean"
minutes: 6.5
card_minutes: 6.5
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D5)
learner_action: poe
predictions: [s0]
seeds: []
key_variable: "the duty cycle (D)"
time_scale: "none"
steps: 7
```

The approved picture is this card's sketch on `bench-work/previews/u031-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> On the PWM and switch-mode waveforms embedded work is full of, the average-responding meter is simply
> wrong, and by a predictable amount, because its sine constant no longer applies.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW (centrepiece) Maths Bench — a 0/V PWM wave (V = 1) in two views. Top: the waveform over two periods,
>          V·step(D − mod(t, 1)), with the duty D as the slider. Bottom: against D (0 → 1), both readings of its AC
>          part as an AC range takes it — the true RMS, V·√(D(1 − D)), and an average-responding meter's,
>          1.11 × 2V·D(1 − D) — with the gap filled and markers at D = 0.5 and 0.1. Drive: D = 0.5 (the square wave),
>          then drag D down to 0.1, then animate D across.
>          Look for: the meter reads 11 % high at 50 %, agrees by coincidence near 28 % and 72 %, and reads 33 % low
>          at D = 0.1. The error is not noise; it is a function of the shape alone.
>          Caption: both readings are of the wave's AC part: the meter through its input capacitor, the firmware by
>          subtracting the mean. The meter is ideal: full-wave, scaled by the sine's 1.1107.
>          Status: needs Maths Bench: the graph `pwm-two-readings`. Ideal on-circuit version → needs Electronics: PWM/square source, DMM profiles for
>                  average-responding and true-RMS AC ranges.
> ASK      poe (before the statement) — "The same PWM waveform goes into our firmware's true RMS and into an
>          average-responding meter. Which reads higher? And does the gap stay the same as I change the duty cycle?"
>          options: the meter, by the same amount at every duty | the firmware, by the same amount at every duty |
>                   it depends on the duty: the meter reads high near 50 % and low for narrow pulses | they agree —
>                   both are RMS
>          answer: it depends on the duty: the meter reads high near 50 % and low for narrow pulses
>          reveal: drag D from 0.5 to 0.1 on the lower plot
>          explain: the meter measures the rectified mean and multiplies by the sine's 1.11, but a narrow pulse has a
>                   much larger RMS than mean, so the constant falls short, while near a square wave it overshoots.
>          depth: understand    practice: analysing data
> FAULT    an average-responding meter used as the reference on a PWM-driven load disagrees with correct firmware
>          by +11 % at 50 % duty to −33 % at 10 %, and lower still for narrower pulses; the diagnostic is to vary the duty and watch the disagreement move.

- **Insight**: The meter’s error on PWM is a function of the shape alone: high near 50 %, low for narrow pulses, and predictable.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the two curves cross as the duty is dragged, which no single reading shows.
- **Key variable**: the duty cycle (D).

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.02 | 263 words ÷ 130 wpm |
| the prediction and its discussion | 2.00 | estimate, from the brief's module estimate |
| 50 %, down to 10 %, across the whole range | 2.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **6.5 / 6.5** | the picture stands for the whole card |

**Module check** (`targetMinutes: 40`): the Flow is 1,583 words, 12.2 min; the seven cards come to **37.2 min**, about 3 min more with the moves between them: **about 40 of 40 min, no slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**Two graphs on one stage, one slider** (the centrepiece).

- **Upper**: V·step(D − mod(t, 1)), two periods, V = 1; the average level dashed (amber, *average level*).
- **Lower**, against D from 0 to 100 %, 0 to 0.6 V: the true RMS of the AC part, √(D(1 − D)) (teal); the meter, 1.1107 × 2·D(1 − D) (rose); the gap filled; a marker on each.
- **Slider**: *Duty cycle (D)*, 2 to 98 %, default 50 %; stops 50, 28 and 10 %.
- **Readings**: both voltages; *the meter against the firmware*, as % high or low, or *they agree*; the crest factor of the AC part, max(D, 1 − D)/√(D(1 − D)).
- **Caption** (F6), on the stage from s2: *Both readings are of the wave's AC part: the meter through its input capacitor, the firmware by subtracting the mean. Ideal meter, scaled by the sine's 1.1107.* · *Les deux lectures portent sur la partie alternative de l'onde : le multimètre par son condensateur d'entrée, le micrologiciel en soustrayant la moyenne. Multimètre idéal, calibré par le 1,1107 de la sinusoïde.*

FR: *rapport cyclique (D), niveau moyen, multimètre à valeur moyenne.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 `[[ask]]`, p2 `[[pause]]` | Which reads higher, and does the gap stay the same? · Lequel lit plus haut, et l’écart reste-t-il le même ? | the wave at 50 %; no reading, no curve |
| s1 | p3 `[[demo]]` | A PWM wave, its duty as the slider · Une onde PWM, son rapport cyclique au curseur | the upper graph alone |
| s2 | p4 | Two readings of the AC part · Deux lectures de la partie alternative | both curves; the caption; markers at 50 %, no percentage yet |
| s3 | p5 `[[reveal]]` | At 50 %, 11 % high · À 50 %, 11 % trop haut | 0.555 against 0.500 V |
| s4 | p5, *“near 28 %”* | They cross · Elles se croisent | D runs to 28.2 %: *they agree* |
| s5 | p5, *“at 10 %”*, p6 | At 10 %, a third low · À 10 %, un tiers trop bas | 0.200 against 0.300 V |
| s6 | p7 | Set entirely by the shape · Fixé entièrement par la forme | D runs across 2 to 98 % once and rests at 50 % |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | D runs to its stop; wave and markers move with it, 1.5 s; steps that only hold have none | 2 (the wave, and the pair of markers as one) | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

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
- **Locked**: the controls and every result while the question is open (s0).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the prediction fires at s0, before the statement; revealed by s3 to s5. Quoted verbatim in §1.
- **7b. Prediction points on the bench**: s0, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means predicted and s5 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *If someone asks about firmware that does not subtract the mean: it reads √D, 0.707 V at 50 %, and the meter is then 21 % low. Card 6 is about that.*
  - FR: *Si l’on demande ce que lit un micrologiciel qui ne soustrait pas la moyenne : √D, 0,707 V à 50 %, et le multimètre est alors 21 % trop bas. C’est le sujet de la carte 6.*
- **7e. Explore** (B11): after s6: the slider.

## 8. Faithfulness (the quality bar)

| D | true RMS (AC) | meter | error |
|---|---|---|---|
| 50 % | 0.500 | 0.555 | +11.1 % |
| 28.2 % and 71.8 % | 0.450 | 0.450 | 0 |
| 10 % and 90 % | 0.300 | 0.200 | −33.4 % |
| 5 % | 0.218 | 0.105 | −51.6 % |

0.5554 V shows as 0.555. An AC-coupled full-wave average of a 0/1 V pulse is 2·D(1 − D): (1 − D) for D of the time and D for (1 − D) of it ✓. The crossing is D = ½ ± √(¼ − 1/(4 × 1.1107²)).

- [x] **Simplification, and what the room is told**: ideal edges and an ideal meter, with no bandwidth limit.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U031's brief. No open finding.

## 9. Faults and non-ideal behaviour

The PLAN’s FAULT is a use of this graph: an average-responding meter as the reference. Its test, vary the duty and watch the disagreement move, is s4 to s6.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the graph work `pwm-two-readings`: two graphs, one slider, seven steps | Maths (Graph) | the Benches lane, from §3 | asked by crossing 2902 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

`mod` and a step in an authored curve; two graphs with one slider; a fill between two curves; a reading as % high or low, with *they agree* inside ±0.05 %.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p5`), live there with its slider. English only.

## 14. Findings for the owner

None open. F6 (AC part of both) and F7 (narrower pulses) applied; D2: Maths Bench.

## 15. Acceptance: how we know it is built right

- No curve and no reading before the prediction is in.
- The caption is on the stage whenever the curves are.
- The readings are those of §8.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
