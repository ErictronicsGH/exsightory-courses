```yaml
id: D1-070-08-buffer
card: "Fix two: a buffer"
module: notes/Day01/070-adc-input/en.md
bench: Animation                  # owner, 2026-10-20 (F4: the Electronics widget is deferred, the follower is drawn in the scene); shape settled by Benches in crossing 505
library: "adc-sampler (the scene, defined in `D1-070-02-charge-in-time.md` §3), source kind divider, then follower, played by this card's sequence library (working name `adc-buffer`; the names are Benches'). Benches' unit B055"
dimensions: 2D
stand_in: "Plot (`sampler-charge`, card 2's block: R = 50, then R = 0.1), §13; the Electronics Bench circuit the PLAN names stays deferred"
optional_benches: [Electronics]   # the PLAN's SHOW (deferred: the Electronics Bench is in development)
real_thing: "the 100 kΩ / 100 kΩ divider on 3.3 V driving the 12-bit MCU SAR input (R_on 1 kΩ, C_s 10 pF, 1 µs window, 1 µs of conversion, 500 kS/s, truncating) directly, then through a unity-gain op-amp follower with about 100 Ω of output resistance; IEC 60617, unbranded"
minutes: 3.3                      # the scene is up for the whole card, the multi-select included (§2)
card_minutes: 3.3
status: spec-ready                # P1, P2, P3 and F12 decided 2026-12-22 (§14)
learner_action: multi-select
predictions: []
seeds: [S13]                      # harvested at s3
key_variable: "what the capacitor is charged through: the divider's 50 kΩ, or the follower's 100 Ω; and what the divider's midpoint does meanwhile"
time_scale: "slowed 2 500 000 × at 1× (1 µs in 2.5 s), stated on the stage"
steps: 8                          # s0–s7, as the approved brief page
```

**Written 2026-12-22 (U016)** to crossing 505's shape. The scene, its model, colours, strings and frame are
`D1-070-02-charge-in-time.md` §3, §5, §6, §10 and §12; the divider source is `D1-070-03-reads-low.md` §3. The owner's
decisions of 2026-10-20 are applied: F2 (the cue reads *"Electronics Bench: …"*), F4 (the follower drawn in this scene
while the Electronics Bench is in development), F5 (*2047 or 2048*).

## 1. What the room must understand

- **Statement** (verbatim): *An op-amp buffer gives the sampling capacitor a low-impedance source, whatever is behind it.
  It is the buffer from 040, doing exactly the job it was introduced for.*
- **SHOW** (verbatim from the PLAN): *Electronics (ideal) — the 100 k / 100 k divider → op-amp follower → ADC-input block
  at the full rate (1 µs window); then the centrepiece Plot with R_s set to the buffer's output (about 100 Ω).*
- **Drive** (verbatim): *code without the buffer (≈1760); insert the follower; code with it (2047 or 2048, on the edge).*
- **Look for** (verbatim): *the code back at 2047|2048 at full speed, and the divider's current undisturbed.*
- **Status** (verbatim): *Plot ready · needs Electronics: op-amp (follower) + ADC-input block; replaces the Demo #2 widget
  beat.*
- **Insight**: *with a follower between them, the divider only sets a voltage and the op-amp supplies the charge: the
  capacitor fills through 100 Ω instead of 50 kΩ, at full speed, and the divider never notices the switch.*
- **Kind of knowledge**: *a contrast between two states* (B17: without and with the follower, the first run kept as a
  ghost). Card test → Animation.
- **Why this bench, not a still**: without the follower the divider's midpoint collapses each time the switch closes and
  climbs back too slowly; with it the midpoint does not move. That is motion on the same clock as the capacitor's curve.
- **Key variable**: the resistance the capacitor is charged through, and the midpoint's voltage.

## 2. Time

The Flow is **336 words = 2.58 min** (p0 38, p1 12, p2 43, p3 45, p4 27, p5 43, p6 39, p7 pause, p8 55, p9 34).

| Beat | Minutes | Source |
|---|---|---|
| s0: p0 *"This is one reason **buffering** is so often used…"* (38) | 0.29 | 38 ÷ 130 |
| s1: p1 *"[[demo]] Electronics Bench: the same high-impedance source…"* (12), p2 *"On the bench: the same 100 k divider…"* (43) over two runs (5 s + 0.8 s + 5 s) | 0.42 | 55 ÷ 130 = 25 s |
| s2: p3 *"The divider no longer charges anything…"* (45) over one run (5 s) | 0.35 | 45 ÷ 130 |
| s3: p4 *"It is the buffer from the impedance module…"* (27) | 0.21 | 27 ÷ 130 |
| s4: p5 *"One condition: the op-amp has to recover…"* (43) | 0.33 | 43 ÷ 130 |
| s5: p6 *"[[ask]] So: a 100 k divider must be read at 200,000 samples a second…"* (39) | 0.30 | 39 ÷ 130 |
| The multi-select's answer window (p7 *[[pause]]*) | 0.75 | estimate |
| s6: p8 *"[[reveal]] At 200,000 samples a second each sample has 5 µs…"* (55) | 0.42 | 55 ÷ 130 |
| s7: p9 *"[[transition]] The capacitor now holds the right voltage…"* (34) | 0.26 | 34 ÷ 130 |
| **Card total / on the bench** | **3.3 / 3.3** | |

**Module check**: `D1-070-02-charge-in-time.md` §2.

## 3. The scene: what this card adds to `adc-sampler`

Source kind **divider** (100 kΩ / 100 kΩ on 3.3 V), then **follower**: the same divider, its midpoint into an op-amp
voltage follower, the follower's output to the pin.

| id | Part | Values | Source |
|---|---|---|---|
| `divider` | 100 kΩ over 100 kΩ on 3.3 V | open-circuit 1.650 V; output resistance 50 kΩ; standing current 16.5 µA | card 3 |
| `follower` | An op-amp wired as a voltage follower (output to the inverting input), supplied from 3.3 V and ground, drawn in the IEC symbol (rectangle, ▷ ∞) | ideal: output = input; output resistance **100 Ω** (the PLAN's *about 100 Ω*; the Flow's *"100 Ω or less"*) | PLAN SHOW; Flow p3 |
| `midpoint` | A readout on the divider's midpoint: its voltage, live | without the follower: 0.03 V as the switch closes, 1.42 V as it opens; with it: 1.650 V throughout | computed, §8 |
| `i-divider` | The current in the divider's upper resistor, live | without: 32.7 µA as the switch closes, falling to 18.8 µA; with: 16.5 µA, steady | computed, §8 |
| `i-charge` | The arrow and value into C_s (the scene's own) | without: 32.4 µA at first, from the divider; with: 1.5 mA at first, from the op-amp's output | computed, §8 |
| `ideal-note` | At s4: *an ideal follower behind 100 Ω: its offset, input current and recovery from the capacitor's kick are not modelled* | A6 | Flow p5 |
| `options` | At s5–s6, a four-row table beside the plots, one row per option of the multi-select; the result column empty at s5 and filled at s6 | §8 | PLAN ASK |
| `log` | Two rows: *without the buffer · 1759* · *with the buffer · 2047 or 2048* | §8 | PLAN Drive |

**Added strings** (`{en, fr}`):

| en | fr |
|---|---|
| voltage follower · output resistance 100 Ω | suiveur de tension · résistance de sortie 100 Ω |
| midpoint 1.650 V · divider current 16.5 µA | point milieu 1.650 V · courant du diviseur 16.5 µA |
| without the buffer · with the buffer | sans suiveur · avec suiveur |
| an ideal follower behind 100 Ω: its offset, input current and recovery from the capacitor's kick are not modelled | un suiveur idéal derrière 100 Ω : son décalage, son courant d'entrée et sa récupération après l'à-coup du condensateur ne sont pas modélisés |
| 200 kS/s with 1 µs of conversion leaves a 4 µs window · settled means within ½ LSB, as card 7 | 200 kéch/s avec 1 µs de conversion laissent une fenêtre de 4 µs · « établi » : à ½ LSB près, comme à la carte 7 |
| lengthen the window (to the 4 µs there is): 0.8 LSB short on this step, 1.6 on a full-scale step. Misses | allonger la fenêtre (aux 4 µs disponibles) : 0.8 LSB d'écart sur cet échelon, 1.6 en pleine échelle. Insuffisant |
| an op-amp follower: τ 11 ns. Works | un suiveur : τ 11 ns. Convient |
| rebuild the divider with 1 kΩ: τ 15 ns, 1.65 mA all the time. Works | refaire le diviseur en 1 kΩ : τ 15 ns, 1.65 mA en permanence. Convient |
| slow the ADC clock: the rate falls below 200 kS/s. Misses | ralentir l'horloge du CAN : la cadence passe sous 200 kéch/s. Insuffisant |

## 4. The run

### 4a. Steps

| # | id | Flow paragraph (first words) | `say` | Overlay | Control |
|---|---|---|---|---|---|
| 0 | `s0-the-problem` | p0 *"This is one reason **buffering** is so often used…"* | The 100 k divider wired straight to the pin: a 50 kΩ source. | *50 kΩ* | (the scene is up) |
| 1 | `s1-insert-the-follower` | p1 *"[[demo]] Electronics Bench: …"*, p2 *"On the bench: the same 100 k divider…"* | Without the buffer, 1759. Through a voltage follower, at the full rate: 2047 or 2048. | *1759 · 2047 or 2048* | Next (plays both runs) |
| 2 | `s2-who-supplies-the-charge` | p3 *"The divider no longer charges anything…"* | The divider's midpoint stays at 1.650 V; the op-amp's output fills the capacitor through 100 Ω: τ is 11 ns. | *midpoint 1.650 V · τ 11 ns* | Next (replays with the currents) |
| 3 | `s3-the-buffer-from-040` | p4 *"It is the buffer from the impedance module…"* | It keeps the voltage, and supplies the current the capacitor needs. | *keeps the voltage · supplies the current* | Next |
| 4 | `s4-one-condition` | p5 *"One condition: the op-amp has to recover…"* | A real op-amp must recover from the capacitor's kick inside the window; this follower is ideal. | the `ideal-note` | Next |
| 5 | `s5-which-work` | p6 *"[[ask]] So: a 100 k divider must be read at 200,000 samples a second…"*, p7 *[[pause]]* | 200,000 samples a second with 1 µs of conversion: which of the four work? | the `options` table, results empty | the multi-select (§7a) |
| 6 | `s6-the-answer` | p8 *"[[reveal]] At 200,000 samples a second each sample has 5 µs…"* | Each sample has 5 µs, so the window is 4 µs; the 50 kΩ source needs 4.6 µs. The buffer works; so does a 1 kΩ divider, at 1.65 mA. | the `options` table, filled | Next |
| 7 | `s7-handoff` | p9 *"[[transition]] The capacitor now holds the right voltage…"* | The capacitor holds the right voltage; the converter's turn is next. | *2047 or 2048* | Next leads to D1·080 |

### 4b. Motion, cues and stills

| # | Motion | Movers | Cue | Hold | Reduced motion | Still |
|---|---|---|---|---|---|---|
| 0 | none | 0 | the divider's `thevenin-tag` | hold | whole | the divider at the pin |
| 1 | (a) one sample without the follower (5 s): the `midpoint` readout falls to 0.03 V as the blade closes and climbs to 1.42 V; code 1759; (b) the wire from midpoint to pin opens and the `follower` is drawn in it, the first run staying as a ghost tagged *no buffer*; (c) one sample with it: the curve is flat within the first 0.1 µs; code *2047 or 2048* | 2 | the two curves on (a); the log's two rows | hold | whole | without and with |
| 2 | the buffered sample replays: `midpoint` and `i-divider` hold steady while `i-charge` reads 1.5 mA and is gone within 0.1 µs | 2 | the steady midpoint beside the moving capacitor | hold | whole | who supplies the charge |
| 3 | none | 0 | the follower highlighted | hold | whole | — |
| 4 | none: the `ideal-note` appears; thin and dashed between the follower and the pin, a small resistor and capacitor labelled *often added: a small resistor and capacitor* (**Proposal**, P2), no values | 0 | the note | hold | whole | the condition |
| 5 | the `options` table appears, results empty; the firmware's rate row reads *200 kS/s asked* | 0 | the four rows | hold | whole | the question |
| 6 | the four results arrive, one row at a time, in the order p8 speaks them | 1 | each row's words and its *Works* or *Misses* | hold | whole | the answer |
| 7 | none: the buffered scene, the code held | 0 | the code | hold | whole | — |

Five stills (s0, s1, s2, s4, s6). Nothing flashes.

## 5. Pacing and interaction

As `D1-070-02` §5, with *stop n of 8*. **Locked**: Next at s5 until the multi-select is revealed (Study and Scope).
**Explore** after s7: the follower in or out (a link on the board); R1 and R2 on the divider; t_acq 0.5–5 µs on the
firmware row.

## 6. The frame

As `D1-070-02` §6. *Ask*: yes, at s5 (the multi-select and its tally). *Parts*: the pinned part is the `midpoint`.
Identity bar: *Fix two: a buffer · Holding · stop n of 8 · Slowed 2 500 000 ×*.

## 7. Thinking, not watching

- **7a. The PLAN's ASK** (verbatim): *multi-select (after the reveal) — "A 100 k / 100 k divider must be read at
  200 kS/s, with 1 µs of conversion. Which of these work?" options: lengthen the acquisition window | put an op-amp
  follower between divider and pin | rebuild the divider with 1 kΩ resistors | slow the ADC clock · answer: the follower;
  the 1 kΩ divider · explain: 200 kS/s leaves 4 µs of window and the 50 kΩ source needs 4.6 µs, so a longer window or a
  slower clock misses the rate; a follower or a low-impedance divider (at 1.65 mA standing current) gets the capacitor's
  time constant down to nanoseconds. · depth: create · practice: designing solutions.* It fires at s5 (p6); s6 reveals it.
- **7b.** None beyond it. **7c.** The PLAN's explain; in Study, done = the multi-select answered and s7 seen.
- **7d. Teacher tip** — the PLAN's **HARVEST S13**, verbatim, at s3: *"The buffer from 040: it keeps the voltage and
  supplies the current the capacitor needs. Both halves, right here."* And the PLAN's **FAULT** at s4 (§9).
- **7e. Explore**: §5.

## 8. Faithfulness

**Every number, recomputed** (Node, 2026-12-22; the course's models):

| Case | Charged through | τ | τ in 1 µs | Shortfall | Code | First current into C_s |
|---|---|---|---|---|---|---|
| Without the follower | 50 kΩ + 1 kΩ | 510 ns | 1.96 | 288.25 LSB | **1759** (*"about 1760"* ✓) | 32.4 µA |
| With the follower | 100 Ω + 1 kΩ | **11 ns** | 90.9 | < 10⁻³⁰ LSB | **2047 or 2048** ✓ (F5) | 1.65 V ÷ 1.1 kΩ = 1.5 mA |

- *"it fills the capacitor in nanoseconds"* (p3): τ is 11 ns (10 ns with a source of a few ohms: the switch's own 1 kΩ
  sets it); within ½ LSB after 8.3 τ ≈ 92 ns. *Nanoseconds* is the time constant's scale, as the PLAN's explain says
  (*"gets the capacitor's time constant down to nanoseconds"*) ✓.
- **The midpoint without the follower.** As the switch closes on an empty capacitor, 32.35 µA flows out of the node
  through R_on: the node sits at 32.35 µA × 1 kΩ = **0.032 V**; the upper resistor carries (3.3 − 0.032) ÷ 100 kΩ =
  **32.7 µA**, the lower 0.3 µA. As the switch opens, v_C = 1.4178 V, the current is (1.65 − 1.4178) ÷ 51 kΩ = 4.55 µA,
  and the node is at 1.4178 + 0.0046 = **1.422 V**; the upper resistor carries 18.8 µA. **With the follower** the node
  stays at 1.650 V and both resistors carry **16.5 µA** (the PLAN's *"the divider's current undisturbed"* ✓; p3's *"it
  only supplies the op-amp's tiny input current"*: the ideal follower draws none, labelled).
- **The multi-select** (p8): 1 ÷ 200 kS/s = **5 µs** a sample ✓; less 1 µs of conversion, a **4 µs** window ✓. The 50 kΩ
  source needs 4.596 µs (card 7) ✓. In 4 µs (7.84 τ) it ends **0.80 LSB** short on its own 1.65 V step and **1.61 LSB**
  short on a full-scale step: outside ½ LSB, so it misses ✓. A slower ADC clock lengthens every sample and lowers the
  rate below 200 kS/s ✓. A 1 kΩ / 1 kΩ divider: 500 Ω, τ 15 ns, settled; 3.3 V ÷ 2 kΩ = **1.65 mA** ✓.
- **Accuracy note (A3, resolved on the bench, no change to the owner's text).** *"a longer window … misses"* is true by
  the ½-LSB criterion card 7 set, but the miss is small: 0.8 LSB, and the code reads 2047 either way. A table that only
  said *Misses* would let the room think the reading is far off, as card 3's 288 LSB was. The `options` table therefore
  carries the size (*0.8 LSB short on this step, 1.6 on a full-scale step*) and its header says *settled means within
  ½ LSB, as card 7*. Recorded in `ACCURACY.md` (D1·070-F12, resolved in the spec; the owner may overrule).
- A4: *"It is the buffer from the impedance module"* (p4, S13): D1·040's follower ✓ (`D1-040` specs).

**Labels** (A6): card 2's, the `ideal-note`, and the table's header.

**A1–A8**: A1 ✓ · A2 ✓ · A3 ✓ (the edge; the 4 µs window's small miss, sized on the table) · A4 ✓ (card 3's 1759, card 7's
4.6 µs, D1·040's buffer) · A5 ✓ (the follower's feedback drawn: output to the inverting input; supplies drawn; a unity-gain
stable, rail-to-rail part is assumed for 1.65 V on a 3.3 V supply, said in the legend) · A6 ✓ · A7 ✓ (the recovery
condition and the added RC: A. Walsh, *Front-End Amplifier and RC Filter Design for a Precision SAR Analog-to-Digital
Converter*, Analog Dialogue 46-12, 2012, cited here only; no values drawn) · A8 ✓.

## 9. Faults and non-ideal behaviour

- **PLAN FAULT** (verbatim): *A follower too slow to recover from the capacitor's kick inside the window: the buffer is
  there and the reading is still low.* **Not played**: the scene's follower is ideal behind 100 Ω and has no slew or
  settling model, and faking the fault with a larger output resistance would show the wrong mechanism. It is named on the
  stage at s4 (the `ideal-note`) and on the presenter's strip. **Proposal** (P3): ask Benches for an op-amp settling model
  in the scene only if the owner wants this fault played.
- Not modelled, labelled: the op-amp's offset (it would shift the code by its offset ÷ 0.806 mV: 1 mV is 1.2 codes),
  input bias current, noise; and `D1-070-02` §9's.

## 10–12. Accessibility, assets, capabilities

As `D1-070-02` §10 and §12. The `options` table is text at the Canvas's floor size, four rows, read in greyscale
(*Works* and *Misses* are words, never colour alone). Print: the five stills with their `say`, the table filled, §8's
values.

| Asset | Format | Made by | Status |
|---|---|---|---|
| This card's sequence (eight stops) on `adc-sampler` with the follower source, the midpoint and divider readouts and the options table | Animation Bench sequence library | the Benches lane (B055) | taken in 505; not built |
| The Electronics Bench circuit the PLAN names | Electronics Bench work | — | deferred (the bench is in development) |

**Benches answered 2778 and 2781 on 2026-12-22**: this spec fits the scene `adc-sampler` (their unit B054, after `dc-chain`; not built). Every number was recomputed and
holds. The midpoint returns to 1.650 V and the divider current to 16.5 µA when the blade opens. *200 kS/s asked* is written with the question. Taken.

## 13. Stand-in for the lecture

Card 2's Plot block, `sampler-charge`: R = 50 (1759), then R = 0.1 (*"the source slider down at 100 Ω or less"*, p3). It
keeps both codes (the edge said by the presenter). It loses the divider, the follower, the midpoint that stops moving
(the *Look for*'s second half) and the options table (the multi-select carries its own explain).

## 14. Findings for the owner

No accuracy finding is open on this card. F12 (the size of the 4 µs window's miss) is resolved on the bench without
touching the text (§8); say if the Flow should carry it too.

- **P1 — Proposal: the midpoint's voltage and the divider's current as live readouts.** The PLAN's *Look for* is *"the
  divider's current undisturbed"*. This spec shows it by contrast: without the follower the midpoint falls to 0.03 V each
  time the switch closes; with it, it does not move. Take (**recommended**), or the current alone?
- **P2 — Proposal: the small resistor and capacitor of p5**, drawn thin and dashed between the follower and the pin at
  s4, labelled *often added: a small resistor and capacitor*, with no values and no effect on the model. Take
  (**recommended**: the room sees where they go), or the words alone?
- **P3 — The PLAN's FAULT is not played** (§9). Leave it named (**recommended**), or ask Benches for a settling model?
- **Carried from `D1-070-02`**: P3 (p1's *"Electronics Bench:"* cue and p3's *"On the Plot, that is the source slider
  down at 100 Ω or less"* on the day the scene replaces the Plot block).

**Decided 2026-12-22** (owner, in the course's chat, after seeing the ten recommendations listed: *"go with all your recommendations"*): **P1** the midpoint's voltage and the divider's current are live readouts; **P2** the small resistor and capacitor are drawn thin and dashed at s4, no values; **P3** the PLAN's FAULT stays named, not played (no settling model asked of Benches); **F12** the options table carries the size of the 4 µs window's miss and the Flow is unchanged. Every Proposal in this spec is now the spec.

## 15. Acceptance

- The eight stops play in order with §8's values exactly: codes 1759 and *2047 or 2048*; τ 510 and 11 ns; first currents
  32.4 µA and 1.5 mA; the midpoint 0.03 → 1.42 V without the follower and 1.650 V with it; the divider's 16.5 µA steady
  with it.
- The follower is drawn with its feedback and supplies; the first run stays as a ghost tagged *no buffer*.
- The options table is empty at s5 and filled at s6, each row with its size and its word; its header states the ½-LSB
  criterion.
- The `ideal-note` is on the stage from s4. No charge dots or glows.
- B and C checks as `D1-070-02` §15; B9 the multi-select before s6; B17 two runs on one scale.

**Six gates, this spec**: (1) realism: a real follower circuit, complete, sourced model values ✓; (2) science ✓ (the
ideal follower labelled; F12 sized on the bench); (3) maths: recomputed (§8) ✓; (4) visualization: the midpoint that
collapses, then does not ✓; (5) consistency: cards 3 and 7's numbers, D1·040's buffer ✓; (6) design: Benches' brief;
strings in both languages ✓.
