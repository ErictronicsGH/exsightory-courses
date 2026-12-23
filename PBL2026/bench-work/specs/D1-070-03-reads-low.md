```yaml
id: D1-070-03-reads-low
card: "A source that cannot settle reads low"
module: notes/Day01/070-adc-input/en.md
bench: Animation                  # owner, 2026-10-20; shape settled by Benches in crossing 505
library: "adc-sampler (the scene, defined in `D1-070-02-charge-in-time.md` §3), source kind divider, played by this card's sequence library (working name `adc-reads-low`; the names are Benches'). Benches' unit B054"
dimensions: 2D
stand_in: "Plot (`sampler-dividers`: card 2's two plots with V, R_s, t_acq and start-voltage sliders), §13"
optional_benches: [Electronics]   # the PLAN: two dividers on two channels, codes side by side (deferred)
real_thing: "two resistor dividers of the same ratio on 3.3 V (1 kΩ / 1 kΩ and 100 kΩ / 100 kΩ) read by a 12-bit MCU SAR converter (R_on 1 kΩ, C_s 10 pF, 1 µs window, 1 µs of conversion, truncating), and by a 10 MΩ handheld meter; then the course's cold-open circuit and D1·040's 270 kΩ / 100 kΩ divider on 12 V; IEC 60617, unbranded"
minutes: 2.7                      # the scene is up for the whole card, the poe included (§2)
card_minutes: 2.7
status: spec-ready                # P1, P2 decided 2026-12-22 (§14); no accuracy finding
learner_action: poe
predictions: []                   # the PLAN's poe is the prediction; s2 reveals it
seeds: [S31, S32]                 # harvested at s4
key_variable: "the code each divider gives, beside the voltage a meter reads on it"
time_scale: "slowed 2 500 000 × at 1× (1 µs in 2.5 s), stated on the stage"
steps: 6                          # s0–s5, as the approved brief page
```

**Written 2026-12-22 (U016)** to crossing 505's shape. The scene, its model, colours, strings and frame are
`D1-070-02-charge-in-time.md` §3, §5, §6, §10 and §12; this spec says what this card adds and plays. The owner's decisions
of 2026-10-20 are applied: F5 (*2047 or 2048*), F6 (the cold-open run), F8 (*"Nearly the same voltage on a meter"*).

## 1. What the room must understand

- **Statement** (verbatim): *If the capacitor has not reached the input voltage when the switch opens, the ADC converts
  what it has. Nothing reports an error: the code is simply too small.*
- **SHOW** (verbatim from the PLAN): *Plot — the centrepiece, at the two divider impedances.*
- **Status** (verbatim): *ready · needs Electronics: ADC-input block (two dividers on two channels, codes side by side).*
- **The reveal** (verbatim from the PLAN's ASK): *the centrepiece Plot at R_s = 0.5 kΩ, then 50 kΩ (each divider's output
  impedance), window 1 µs: codes 2047 or 2048 (1.65 V sits exactly on the edge) and about 1760 (1759). then the cold open
  itself (ACCURACY F6): 3.585 V into the 100 k / 100 k divider, 1.7925 V on the pin, a 1.29 µs window (2.53 τ): 177 LSB
  short, code 2047 where the ideal is 2224.*
- **Look for**: *none in the PLAN.* The Flow's own: *"Same ratio. Nearly the same voltage on a meter. Nearly 300 codes
  apart."*
- **Insight**: *two dividers with the same ratio give a meter the same voltage and the converter different codes, because
  the converter sees the divider's output impedance through a closing window; and nothing flags it.*
- **Kind of knowledge**: *a contrast between two states* (B17: the two dividers on one scale, the first kept as a ghost),
  then *a process* repeated (the same channel three times). Card test → Animation.
- **Why this bench, not a still**: the two dividers look alike, measure alike on a meter, and differ only in how far a
  curve gets before a switch opens. The last stop needs the capacitor's charge carried from one sample to the next, which
  only a run shows.
- **Key variable**: the code, beside the meter's voltage.

## 2. Time

The Flow is **227 words = 1.75 min** (p0 21, p1 pause, p2 49, p3 51, p4 30, p5 38, p6 38).

| Beat | Minutes | Source |
|---|---|---|
| s0: p0 *"[[ask]] The same divider ratio…"* (21) | 0.16 | 21 ÷ 130 |
| The poe's answer window (p1 *[[pause]]*) | 0.75 | estimate, as card 1's four-option poe |
| s1: p2 *"[[demo]] The same Plot. A divider of two equal resistors…"* (49) | 0.38 | 49 ÷ 130 |
| s2: p3 *"[[reveal]] With 500 Ω, τ is 15 ns…"* (51) over two runs (5 s + 0.6 s + 5 s) | 0.39 | 51 ÷ 130 = 23.5 s; the runs end under the words |
| s3: p4 *"Same ratio. Nearly the same voltage on a meter…"* (30) | 0.23 | 30 ÷ 130 |
| s4: p5 *"That is our 2047 from the start of the day…"* (38) over two runs (5.7 s + 0.8 s + 5 s) | 0.29 | 38 ÷ 130 = 17.5 s |
| s5: p6 *"One more thing makes this hard to find…"* (38) over two timelines (15 s + 0.8 s + 15 s) | 0.29 + 0.22 | 38 ÷ 130 = 17.5 s; 13 s of motion not covered by speech |
| **Card total / on the bench** | **2.7 / 2.7** | |

**Module check**: `D1-070-02-charge-in-time.md` §2 (about 19.6 of 45 min).

## 3. The scene: what this card adds to `adc-sampler`

Source kind **divider**: two resistors drawn on the board from the supply to ground, their midpoint wired to the pin.

| id | Part | Values | Source |
|---|---|---|---|
| `divider` | R1 over R2 on a supply | 1 kΩ / 1 kΩ on 3.3 V; 100 kΩ / 100 kΩ on 3.3 V; 100 kΩ / 100 kΩ on 3.585 V (the cold open); 270 kΩ / 100 kΩ on 12 V (D1·040) | Flow p2; PLAN (F6); HARVEST S32 |
| `thevenin-tag` | Beside the midpoint: *open-circuit n V · output resistance n kΩ* (R1 ∥ R2) | 1.650 V, 500 Ω · 1.650 V, 50 kΩ · 1.7925 V, 50 kΩ · 3.243 V, 73.0 kΩ | computed, §8 |
| `standing` | The divider's standing current, on its supply lead | 1.65 mA · 16.5 µA · 17.9 µA · 32.4 µA | computed, §8 |
| `meter` | The course's handheld meter (10 MΩ input, 2 V range, 3½ digits) on the midpoint, shown at s3 only | 1.650 V on the 1 k divider; 1.642 V on the 100 k | F8; D1·010's meter |
| `log` | A two-row run log beside the code: each divider's code and the meter's reading, held side by side | *1 k / 1 k: 2047 or 2048 · 1.650 V* · *100 k / 100 k: 1759 · 1.642 V* | PLAN (*codes side by side*) |
| `timeline` | At s5, plots (a) and (b) give way to one timeline, 0–6 µs: v_C through three samples, the input dashed, the code written after each conversion | §8 | Flow p6; PLAN FAULT of card 2 |

The meter is drawn only at s3 and reads the node with the ADC's switch open: its 10 MΩ loads the 100 k divider by 0.5 %
(the 1.642 V), which D1·010 noted. It is not connected during a conversion.

**Added strings** (`{en, fr}`):

| en | fr |
|---|---|
| open-circuit 1.650 V · output resistance 50 kΩ | à vide 1.650 V · résistance de sortie 50 kΩ |
| standing current 16.5 µA | courant permanent 16.5 µA |
| meter, 10 MΩ: 1.642 V | multimètre, 10 MΩ : 1.642 V |
| the cold open: 3.585 V, a 1.29 µs window | l'ouverture du cours : 3.585 V, fenêtre de 1.29 µs |
| the 270 k divider from 040, on 12 V | le diviseur 270 k du module 040, sous 12 V |
| same channel, three times | la même voie, trois fois |
| a channel at 0 V in between | une voie à 0 V entre les deux |
| nothing reports an error | rien ne signale d'erreur |

## 4. The run

### 4a. Steps

| # | id | Flow paragraph (first words) | `say` | Overlay | Control |
|---|---|---|---|---|---|
| 0 | `s0-two-dividers` | p0 *"[[ask]] The same divider ratio…"*, p1 *[[pause]]* | Two dividers of equal resistors on 3.3 V: one of 1 kΩ, one of 100 kΩ. | *1 k / 1 k · 100 k / 100 k* | the poe (§7a) |
| 1 | `s1-output-impedance` | p2 *"[[demo]] The same Plot. A divider of two equal resistors…"* | Both give 1.65 V; the capacitor sees 500 Ω from one and 50 kΩ from the other. | *1.65 V · 500 Ω · 50 kΩ* | Next |
| 2 | `s2-the-codes` | p3 *"[[reveal]] With 500 Ω, τ is 15 ns…"* | The 1 k divider: 2047 or 2048. The 100 k divider: under two time constants, about 14 % short, 1759. | *2047 or 2048 · 1759* | Next (plays both runs) |
| 3 | `s3-meter` | p4 *"Same ratio. Nearly the same voltage on a meter…"* | A meter reads 1.650 V and 1.642 V; the codes are 288 apart, and nothing reports an error. | *1.650 V · 1.642 V · 288 codes* | Next |
| 4 | `s4-our-2047` | p5 *"That is our 2047 from the start of the day…"* | The cold open: 1.7925 V behind 50 kΩ in a 1.29 µs window reads 2047 for 2224. The 270 k divider: 2983 for 4025, a quarter low. | *2047 of 2224 · 2983 of 4025* | Next (plays both runs) |
| 5 | `s5-back-to-back` | p6 *"One more thing makes this hard to find…"* | The same channel again and again: 1759, 2007, 2042. With another channel in between: 1759 every time. | *1759 → 2007 → 2042 · 1759, 1759* | Next leads to card 4 |

### 4b. Motion, cues and stills

| # | Motion | Movers | Cue | Hold | Reduced motion | Still |
|---|---|---|---|---|---|---|
| 0 | none: the 1 k divider at the pin, the 100 k divider beside it, unconnected | 0 | both dividers labelled with their resistors | hold | whole | the two dividers |
| 1 | the `thevenin-tag` of each divider appears; the 100 k divider is connected | 1 | the tags | hold | whole | — |
| 2 | (a) the 1 k divider runs one sample (5 s); (b) the 100 k divider is connected, the first run staying as a ghost tagged *500 Ω*; (c) it runs one sample; each code lands in the `log` | 2 | the two curves on (a); the two rows of the log | hold | whole | the two codes |
| 3 | the `meter` appears on the midpoint and reads each divider in turn; its readings land in the log | 1 | the meter's digits beside the codes | hold | whole | meter and codes |
| 4 | (a) the supply reads 3.585 V and the firmware row 1.29 µs: one sample; (b) the divider becomes 270 kΩ / 100 kΩ on 12 V, window back to 1 µs, the cold-open run a ghost: one sample; (a)'s axis is 0–3.5 V | 2 | the code beside *ideal 2224*, then beside *ideal 4025* | hold | whole | the cold open |
| 5 | (a) the 100 k divider on 3.3 V, three samples on the `timeline` (15 s): each starts where the last ended; (b) the same with a channel at 0 V sampled between: the capacitor falls to 0 V, and the next sample starts again | 2 | the codes written after each conversion | hold | whole | back-to-back · with a channel between |

Six stills (s0, s2, s3, s4, s5 a, s5 b). Nothing flashes.

## 5. Pacing and interaction

As `D1-070-02` §5, with *stop n of 6*. **Locked**: Next at s2 until the poe is revealed (Study and Scope; the presenter
reveals on the wall). **Explore** after s5: R1 and R2 on the divider's own resistors (1 kΩ–270 kΩ, the market values
1, 10, 100, 270 kΩ), the supply 3.3–12 V, t_acq 0.5–5 µs on the firmware row, *samples* 1–3 and *a channel between* on or
off.

## 6. The frame

As `D1-070-02` §6. *Ask*: yes, at s0 (the poe and its tally). *Parts*: the pinned part is the `log`. Identity bar: *A
source that cannot settle reads low · Holding · stop n of 6 · Slowed 2 500 000 ×*.

## 7. Thinking, not watching

- **7a. The PLAN's ASK** (verbatim): *poe (at the Flow's [[ask]]; a circuit + predict once the ADC block exists) — "The
  same divider ratio on 3.3 V, built once with 1 kΩ resistors and once with 100 kΩ. Do the two ADC codes agree?" options:
  yes, both 2048 — same ratio, same voltage | close, within a code or two | no — the 100 k one reads lower | no — the
  100 k one reads higher · answer: no — the 100 k one reads lower · reveal: (§1) · explain: The ratio and the open-circuit
  voltage are the same, but the 100 k divider has a 50 kΩ output impedance, so τ is 510 ns; the window closes after under
  two time constants, with the capacitor about 14 % short. · depth: understand · practice: arguing from evidence.* It
  fires at s0 (p0); s2 reveals it.
- **7b. Prediction on the bench**: none beyond the poe.
- **7c. After**: the PLAN's explain. In Study, done = the poe answered and s5 seen.
- **7d. Teacher tip** — **Proposal** (P2): *Expect "yes, both 2048": the room has just measured dividers with a meter all
  morning. Ask what the meter's input is (10 MΩ, steady) and what this input is (10 pF, for 1 µs).* And at s5: *The
  PLAN's fault line for the lab: "It changed when I added a sensor."*
- **7e. Explore**: §5. The PLAN's **FAULT** is reachable there (§9).

## 8. Faithfulness

**Every number, recomputed** (Node, 2026-12-22; the course's models):

| Case | Open-circuit V | R_out | τ | τ in the window | Shortfall | Ideal | Code |
|---|---|---|---|---|---|---|---|
| 1 k / 1 k on 3.3 V | 1.6500 | 500 Ω ✓ | **15 ns** ✓ | 66.7 | < 10⁻²⁰ LSB | 2048.000 | **2047 or 2048** ✓ (F5) |
| 100 k / 100 k on 3.3 V | 1.6500 | 50 kΩ ✓ | **510 ns** ✓ | 1.96 (*"under two"* ✓) | 288.25 LSB = **14.07 %** (*"about 14 %"* ✓) | 2048.000 | **1759** (*"about 1760"* ✓) |
| Cold open: 100 k / 100 k on 3.585 V, 1.29 µs | 1.7925 | 50 kΩ | 510 ns | **2.53** ✓ | **177.3 LSB** (7.97 %) ✓ | 2224.87 → **2224** ✓ | ⌊2224.87 − 177.34⌋ = **2047** ✓ (F6) |
| 270 k / 100 k on 12 V | 12 × 100 ÷ 370 = 3.2432 | 270 ∥ 100 = 72.97 kΩ | 739.7 ns | 1.352 | 1041.7 LSB = **25.9 %** (*"about a quarter low"* ✓) | 4025.55 → 4025 | ⌊4025.55 − 1041.66⌋ = **2983** |

- Codes apart: 2047 or 2048 against 1759: 288 or 289 (*"Nearly 300 codes apart"* ✓).
- The meter (10 MΩ): 3.3 × (1 k ∥ 10 M) ÷ (1 k + 1 k ∥ 10 M) = 1.64992 → **1.650 V**; 3.3 × (100 k ∥ 10 M) ÷ (100 k +
  100 k ∥ 10 M) = 1.64179 → **1.642 V**, 0.5 % low (*"Nearly the same voltage on a meter"* ✓, F8).
- Standing currents: 3.3 ÷ 2 k = 1.65 mA; 3.3 ÷ 200 k = 16.5 µA; 3.585 ÷ 200 k = 17.9 µA; 12 ÷ 370 k = 32.4 µA.
- Back-to-back on the 100 k divider (each sample starts at the last held voltage, e^(−1.9608) = 0.14075 of the gap left):
  shortfalls 288.25 → 40.57 → 5.71 → 0.80 → 0.11 LSB; codes **1759 → 2007 → 2042** → 2047 → 2047 (*"the error nearly
  disappears"* ✓). Held voltages 1.41777, 1.61731, 1.64540 V.
- With a channel at 0 V behind 1 kΩ in between: τ = 20 ns, 50 τ, the capacitor falls to 1.42 × e⁻⁵⁰ ≈ 3 × 10⁻²² V (code
  0); the next sample starts from 0 V again: **1759 every time** (*"Add a second channel, and it comes back"* ✓).
- **F6 re-checked on this card**: p5's *"That is our 2047 from the start of the day: a 100 k divider, and a capacitor
  that ran out of time"* is played at s4 with the cold open's own supply (3.585 V) and window (1.29 µs), so the 2047 the
  room is told to recognise is the one it sees; the card's own 3.3 V, 1 µs run gives 1759 and stays in the log.
- A4: *"the 270 k divider the meter called fine"* is D1·040's 270 kΩ / 100 kΩ on 12 V (3.243 V behind 73.0 kΩ), under the
  3.3 V full scale ✓.

**Labels** (A6): card 2's, and at s4 *the cold open: 3.585 V, a 1.29 µs window*; at s5 *same channel, three times* and *a
channel at 0 V in between*. *"Nothing reports an error"* (statement, p4) is true of the converter: it has no settling
flag; the label repeats it, it does not add to it.

**A1–A8**: A1 ✓ · A2 ✓ (truncating everywhere) · A3 ✓ (the edge; *under two*, *nearly 300*, *about a quarter*) · A4 ✓
(D1·010's cold open and D1·040's divider by their own numbers) · A5 ✓ (the meter loads the node and is shown doing so) ·
A6 ✓ · A7 ✓ (`D1-070-01` §8) · A8 ✓.

## 9. Faults and non-ideal behaviour

- **PLAN FAULT** (verbatim): *A divider "upgraded" to higher values to save battery: the lab's source-impedance fault.*
  In Explore: change R1 and R2 from 1 kΩ to 100 kΩ on the parts. The standing current falls from 1.65 mA to 16.5 µA (the
  reason someone does it) and the code falls from 2047 or 2048 to 1759.
- Card 2's FAULT (back-to-back, then a second channel) is this card's s5.
- Not modelled, labelled: as `D1-070-02` §9. The meter's own accuracy (±1 count) is not drawn on its digits here; its
  reading is steady because the node is.

## 10–12. Accessibility, assets, capabilities

As `D1-070-02` §10 and §12. The `timeline` at s5 keeps (a)'s volts axis and writes each code as text. Print: the six
stills with their `say` and §8's table.

| Asset | Format | Made by | Status |
|---|---|---|---|
| This card's sequence (six stops), on `adc-sampler` with the divider source, the meter, the run log and the timeline | Animation Bench sequence library | the Benches lane (B054) | taken in 505; not built |
| The course's handheld meter | the Benches lane's existing instrument (D1·010) | reused, not redrawn | exists |
| The Plot stand-in `sampler-dividers` (§13) | `en.md` | the author | to write with the course's blocks |

**Benches answered 2778 and 2781 on 2026-12-22**: this spec fits the scene `adc-sampler` (their unit B054, after `dc-chain`; not built). Every number was recomputed and
holds. In Explore the scene refuses a sample with more than 3.3 V on the pin and says why, because the model has no protection diodes. Taken.

**Benches, 2026-12-23 (2865)**: `adc-sampler` **0.1.0** is released and Animation Bench **0.39.0** carries it. Every setting §4a needs exists; add `focus` per step (`circuit`, `a`, `b`). The stand-in stays until Studio and Scope have 0.39.0.

## 13. Stand-in for the lecture

**A Plot block, `sampler-dividers`**: card 2's two plots with four sliders: V (the divider's open-circuit voltage, 0–3.5 V,
1.65), R (R_s, kΩ, 0–100, 0.5), T (t_acq, µs, 0.1–5, 1) and S (the voltage the capacitor starts from, 0–3.3 V, 0):
(a) *y = V + (S − V)·exp(−min(x, T) ÷ ((R + 1)·10 ÷ 1000))*; (b) the same gap in LSB, *(V − y) × 4096 ÷ 3.3*; a marker
reading *floor(y(T) × 4096 ÷ 3.3)* as the code. The presenter sets R = 0.5, then 50 (s2); V = 1.7925, T = 1.29 (the cold
open); V = 3.243, R = 73 (the 270 k divider); then S = 1.418 and S = 1.617 for the second and third samples (s5).

It keeps every number of §8 except the edge (it shows 2047 or 2048 as whichever the rounding gives: the presenter says
*"2047 or 2048"*, as the Flow does). It loses the dividers themselves, the meter, the run log and the timeline.

## 14. Findings for the owner

No accuracy finding is open on this card: F5, F6 and F8 are re-checked here (§8).

- **P1 — Proposal: the meter on the stage at s3.** The Flow says *"Nearly the same voltage on a meter"*; the PLAN shows no
  meter. This spec puts the course's handheld on the midpoint for that one stop, reading 1.650 V and 1.642 V, beside the
  two codes. Take (**recommended**: the sentence is then seen, and F8's two numbers are on the stage), or the words alone?
- **P2 — Proposal: the teacher tip** (§7d).
- **Carried from `D1-070-02`**: P1 (a log axis for (b); this card's 288, 177 and 1,042 LSB are off a 0–20 axis) and P3
  (p2's *"The same Plot"* on the day the scene replaces the Plot block).

**Decided 2026-12-22** (owner, in the course's chat, after seeing the ten recommendations listed: *"go with all your recommendations"*): **P1** the course's handheld meter is on the stage at s3 (1.650 V and 1.642 V beside the two codes); **P2** the teacher tip taken. Plot (b) is card 2's log axis (`D1-070-02` P1): this card's 288, 177 and 1,042 LSB are on it. Every Proposal in this spec is now the spec.

## 15. Acceptance

- The six stops play in order on the wall, the presenter's window and Study Mode, with §8's values exactly: codes *2047
  or 2048*, 1759, 2047 (ideal 2224), 2983 (ideal 4025), 1759 → 2007 → 2042, and 1759, 0, 1759; meter 1.650 V and 1.642 V.
- The first divider's run stays as a ghost while the second runs; the log holds both rows from s2 to s3.
- At s4 the supply reads 3.585 V and the window 1.29 µs for the cold open, then 12 V and 1 µs for the 270 k divider.
- At s5 each sample starts where the last ended; with the channel between, the capacitor is drawn falling to 0 V.
- The meter is on the stage at s3 only.
- B and C checks as `D1-070-02` §15; B9 the poe before s2's reveal; B17 two dividers on one scale.

**Six gates, this spec**: (1) realism: real dividers, the real meter, sourced model values ✓; (2) science ✓, no open
finding; (3) maths: every number recomputed (§8) ✓; (4) visualization: the two dividers, their codes and the meter held
side by side; 177, 288 and 1,042 LSB all on (b)'s log axis; (5) consistency: D1·010's cold open and D1·040's
divider by their own numbers; the scene and colours of card 2 ✓; (6) design: Benches' brief; strings in both languages ✓.
