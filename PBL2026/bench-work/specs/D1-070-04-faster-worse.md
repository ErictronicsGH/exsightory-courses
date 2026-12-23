```yaml
id: D1-070-04-faster-worse
card: "Faster makes it worse"
module: notes/Day01/070-adc-input/en.md
bench: Animation                  # owner, 2026-10-20; shape settled by Benches in crossing 505
library: "adc-sampler (the scene, defined in `D1-070-02-charge-in-time.md` §3), played by this card's sequence library (working name `adc-faster-worse`; the names are Benches'). Benches' unit B054"
dimensions: 2D
stand_in: "Plot (`sampler-charge`, card 2's block, the window slider only), §13"
optional_benches: []
real_thing: "the same 12-bit MCU SAR input (R_on 1 kΩ, C_s 10 pF, 1 µs of conversion, truncating) and the same 10 kΩ source, with the firmware's acquisition window halved from 1 µs to 0.5 µs to raise the sample rate from 500 to 667 kS/s"
minutes: 1.7                      # the scene is up for the whole card, the poe included (§2)
card_minutes: 1.7
status: spec-ready                # P1 decided 2026-12-22: the module's log axis (§14); no accuracy finding
learner_action: poe
predictions: []                   # the PLAN's poe is the prediction; s2 reveals it
seeds: []
key_variable: "the acquisition window, on the firmware row, and the shortfall it leaves"
time_scale: "slowed 2 500 000 × at 1× (1 µs in 2.5 s), stated on the stage"
steps: 4                          # s0–s3, as the approved brief page
```

**Written 2026-12-22 (U016)** to crossing 505's shape. The scene, its model, colours, strings and frame are
`D1-070-02-charge-in-time.md` §3, §5, §6, §10 and §12.

## 1. What the room must understand

- **Statement** (verbatim): *Speeding up the ADC shortens the acquisition window. The capacitor has even less time, so
  the reading falls further.*
- **SHOW** (verbatim from the PLAN): *Plot — the centrepiece, window slider only.* **Status** (verbatim): *ready.*
- **The reveal** (verbatim from the PLAN's ASK): *the centrepiece Plot at R_s = 10 kΩ, t_acq 1 µs → 0.5 µs: the zoom goes
  from 0.2 to about 22 LSB short.*
- **Look for**: *none in the PLAN.*
- **Insight**: *a higher sample rate is paid for out of the acquisition window; the source and the capacitor are the
  same, so the same curve is simply cut off earlier.*
- **Kind of knowledge**: *a contrast between two states* (B17: the 1 µs run kept as a ghost under the 0.5 µs run).
- **Why this bench, not a still**: the two runs follow the *same* curve; only where the switch opens differs. Seeing the
  second run retrace the ghost and stop half-way is the point.
- **Key variable**: the acquisition window.

## 2. Time

The Flow is **126 words = 0.97 min** (p0 16, p1 pause, p2 39, p3 35, p4 36).

| Beat | Minutes | Source |
|---|---|---|
| s0: p0 *"[[ask]] You raise the sample rate…"* (16) | 0.12 | 16 ÷ 130 |
| The poe's answer window (p1) | 0.75 | estimate, as the module's other single questions |
| s1: p2 *"[[demo]] Back to the 10 kΩ source…"* (39) over one run and the window halving (5 s + 1.5 s) | 0.30 | 39 ÷ 130 = 18 s |
| s2: p3 *"[[reveal]] The reading goes down…"* (35) over one run (3.75 s) | 0.27 | 35 ÷ 130 |
| s3: p4 *"Nothing about the source or the capacitor changed…"* (36), held | 0.28 | 36 ÷ 130 |
| **Card total / on the bench** | **1.7 / 1.7** | |

**Module check**: `D1-070-02-charge-in-time.md` §2.

## 3. The scene: what this card sets

`adc-sampler`, source thevenin, 1.65 V behind **10 kΩ**; R_on 1 kΩ, C_s 10 pF, t_conv 1 µs; the capacitor starts at 0 V.
The one thing that changes is the **acquisition window on the firmware row**: 1 µs, then 0.5 µs; the row under it, *sample
rate*, follows: 500 kS/s, then 667 kS/s.

| id | Added by this card | Values |
|---|---|---|
| `log` | A two-row run log beside the code | *1 µs · 0.23 LSB short · 2047 · 500 kS/s* · *0.5 µs · 21.7 LSB short · 2026 · 667 kS/s* |
| `plot-b` axis | card 2's logarithmic axis, 0.1 to 4,096 LSB (decided 2026-12-22): both runs lie on one straight line, the second stopping half-way down it | 0.23 and 21.7 LSB are both on the plot, 1.97 decades apart |

**Added strings** (`{en, fr}`): *window 1 µs → 0.5 µs* · *fenêtre 1 µs → 0.5 µs*; *same source, same capacitor* · *même
source, même condensateur*.

## 4. The run

### 4a. Steps

| # | id | Flow paragraph (first words) | `say` | Overlay | Control |
|---|---|---|---|---|---|
| 0 | `s0-settled` | p0 *"[[ask]] You raise the sample rate…"*, p1 *[[pause]]* | The 10 kΩ source in a 1 µs window: 0.23 LSB short, code 2047, 500,000 samples a second. | *1 µs · 500 kS/s* | the poe (§7a) |
| 1 | `s1-halve-the-window` | p2 *"[[demo]] Back to the 10 kΩ source…"* | To sample faster the firmware shortens the window: 1 µs becomes 0.5 µs, 667,000 samples a second. | *window 1 µs → 0.5 µs* | Next (plays the 1 µs run, then the window shrinks) |
| 2 | `s2-reading-falls` | p3 *"[[reveal]] The reading goes down…"* | Four and a half time constants instead of nine: the capacitor stops 21.7 codes short, code 2026. | *4.5 τ · 21.7 LSB short · 2026* | Next (plays the 0.5 µs run) |
| 3 | `s3-only-the-time` | p4 *"Nothing about the source or the capacitor changed…"* | Same source, same capacitor, same curve: only the time it was given changed. | *same source, same capacitor* | Next leads to card 5 |

### 4b. Motion, cues and stills

| # | Motion | Movers | Cue | Hold | Reduced motion | Still |
|---|---|---|---|---|---|---|
| 0 | none: the finished 1 µs run, held | 0 | the code 2047 and *500 kS/s* | hold | whole | the 1 µs run |
| 1 | (a) the 1 µs run plays once (5 s); (b) it stays as a ghost tagged *1 µs*; the firmware row counts 1.00 → 0.50 µs and the window's shading narrows with it (1.5 s); the rate row reads 667 kS/s | 2 | the shading's edge moving left across both plots | hold | whole | — |
| 2 | the 0.5 µs run plays (3.75 s): the curve retraces the ghost and goes flat at 0.5 µs, where the blade opens; on (b) it freezes at 21.7 LSB; the code reads 2026 | 2 | the gap between the new flat line and the ghost on (b); the two codes in the log | hold | whole | the two runs |
| 3 | none | 0 | the log's two rows | hold | whole | the log |

Three stills (s0, s2, s3). Nothing flashes.

## 5. Pacing and interaction

As `D1-070-02` §5, with *stop n of 4*. **Locked**: Next at s1 until the poe is revealed (Study and Scope). **Explore**
after s3: t_acq 0.5–5 µs on the firmware row (R_s stays on its part, as card 2).

## 6. The frame

As `D1-070-02` §6. *Ask*: yes, at s0. *Parts*: the pinned part is the firmware row's window. Identity bar: *Faster makes
it worse · Holding · stop n of 4 · Slowed 2 500 000 ×*.

## 7. Thinking, not watching

- **7a. The PLAN's ASK** (verbatim): *poe (at the Flow's [[ask]]) — "You raise the sample rate. Does the reading go up, go
  down, or stay the same?" options: up | down | stays the same · answer: down · reveal: (§1) · explain: A faster rate is
  bought with a shorter window; the source and the capacitor did not change, so the capacitor gets 4.5 time constants
  instead of 9. · depth: understand · practice: analysing data.* It fires at s0; s2 reveals it.
- **7b.** None beyond the poe. **7c.** The PLAN's explain; in Study, done = the poe answered and s3 seen.
- **7d. Teacher tip** — the PLAN's **FAULT**, verbatim, on the strip at s3: *"It was fine until we raised the logging
  rate": the readings drop when the sample rate goes up.*
- **7e. Explore**: §5.

## 8. Faithfulness

**Every number, recomputed** (Node, 2026-12-22): τ = 11 kΩ × 10 pF = 110 ns.

| Window | τ in the window | Shortfall, 1.65 V step | Full-scale ghost | Code | Rate (with 1 µs of conversion) |
|---|---|---|---|---|---|
| 1 µs | 9.09 (*"nine"* ✓) | **0.231 LSB** (*"well under one"* ✓; the PLAN's *0.2*) | 0.462 LSB | 2047 | 1 ÷ 2 µs = **500 kS/s** |
| 0.5 µs | 4.545 (*"four and a half"* ✓) | **21.74 LSB** (*"about 22 codes short"* ✓) | 43.5 LSB | ⌊2048 − 21.74⌋ = **2026** | 1 ÷ 1.5 µs = **667 kS/s** |

- *"Back to the 10 kΩ source, which only just settled in 1 µs"* (p2): read on card 2's full-scale ghost, 0.462 against
  0.5 LSB (F7) ✓; the card's own 1.65 V step is 0.231 LSB short.
- *"The reading goes down"*: 2047 → 2026, 21 codes, 1.06 % ✓.
- Halving the window does not double the rate (500 → 667 kS/s, +33 %): the conversion's 1 µs does not shrink. The Flow
  does not say it doubles ✓; the rate row shows it.

**Labels** (A6): card 2's. **A1–A8**: A1 ✓ · A2 ✓ · A3 ✓ (21.74 LSB is on the log axis) · A4 ✓ (card 2) ·
A5 ✓ · A6 ✓ · A7 ✓ · A8 ✓.

## 9. Faults and non-ideal behaviour

The PLAN's **FAULT** is the card itself, told as a story (§7d). Not modelled, labelled: as `D1-070-02` §9. A real
converter's window is set in ADC clock cycles, so it changes in steps, not continuously: the firmware row moves in steps
of 0.1 µs in Explore.

## 10–12. Accessibility, assets, capabilities

As `D1-070-02` §10 and §12. Print: the three stills with their `say` and §8's table.

| Asset | Format | Made by | Status |
|---|---|---|---|
| This card's sequence (four stops) on `adc-sampler` | Animation Bench sequence library | the Benches lane (B054) | taken in 505; not built |

**Benches answered 2778 and 2781 on 2026-12-22**: this spec fits the scene `adc-sampler` (their unit B054, after `dc-chain`; not built). Every number was recomputed and
holds. 

**Benches, 2026-12-23 (2865)**: `adc-sampler` **0.1.0** is released and Animation Bench **0.39.0** carries it. Every setting §4a needs exists; add `focus` per step (`circuit`, `a`, `b`). The stand-in stays until Studio and Scope have 0.39.0.

## 13. Stand-in for the lecture

Card 2's Plot block, `sampler-charge`, with R = 10 and the T slider moved from 1 to 0.5. It keeps §8's numbers (with (b)
on the log axis). It loses the ghost of the 1 µs run,
the firmware row and the rate.

## 14. Findings for the owner

No accuracy finding on this card.

- **P1 — Proposal: 21.7 LSB is off the PLAN's 0–20 LSB axis.** The card's one result sits just above the top of (b) as
  the PLAN draws it (the approved page wrote *off scale: 21.7 LSB short*). Options: **(a)** (b) drawn 0–25 LSB on this
  card (the spec as written); **(b)** the log axis of `D1-070-02` P1 on every card (**recommended**: one axis for the
  module, and both runs lie on one straight line, the second stopping half-way); (c) the PLAN's 0–20 with the words *off
  scale*.

**Decided 2026-12-22** (owner, in the course's chat, after seeing the ten recommendations listed: *"go with all your recommendations"*): **P1 (b)** the log axis of `D1-070-02` on every card; the 0–25 LSB axis written here first is withdrawn. Halving the window halves the line: log₁₀(21.74 ÷ 0.231) = 1.97 decades between the two ends.

## 15. Acceptance

- The four stops play in order with §8's values exactly: 0.23 and 21.7 LSB short; codes 2047 and 2026; 500 and 667 kS/s;
  9.09 and 4.55 time constants.
- At s1 the window's shading narrows on both plots as the firmware row counts down; at s2 the new curve lies on the
  ghost up to 0.5 µs and is flat after it.
- The log holds both rows at s3. B and C checks as `D1-070-02` §15; B9 the poe before s2's reveal; B17 two runs on one
  scale.

**Six gates, this spec**: (1) realism ✓; (2) science ✓; (3) maths: recomputed (§8) ✓; (4) visualization: the same curve cut
off earlier, on the module's log axis (decided); (5) consistency: card 2's scene and numbers ✓; (6) design:
Benches' brief; strings in both languages ✓.
