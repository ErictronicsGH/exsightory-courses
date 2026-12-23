# D3-020-03: Sampling a signal at its own frequency

```yaml
id: D3-020-03-one-sample-a-cycle
card: "Sampling a signal at its own frequency"
module: notes/Day03/020-ac-conditioning-and-aliasing/en.md
bench: Maths (Graph)
library: "sampling-a-sine (Maths work, new), steps “one sample a cycle”"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p3`), live there with its controls"
optional_benches: []
real_thing: "a 5 kHz sine sampled by an ideal converter at 1 to 50 kHz"
minutes: 5.4
card_minutes: 5.4
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D4)
learner_action: poe
predictions: [s2]
seeds: [S18]
key_variable: "the phase of the first sample"
time_scale: "slowed: 1 ms across the stage"
steps: 6
```

The approved picture is this card's sketch (`p3`) on `bench-work/previews/u029-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Sample a 5 kHz signal at exactly 5 kHz and every sample can land on the same point of each cycle.
> The ADC sees peak → peak → peak, and the oscillating signal looks like a constant voltage.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — a 5 kHz sine, sin(2π·f·t + φ) (thin), and what the ADC holds from it, sin(2π·f·floor(t·fs)/fs + φ),
>          drawn as a staircase over 1 ms; the bias is left out, and the caption says so. Sliders: fs (1 → 50 kHz, start at 5 kHz) and the phase φ of the first sample
>          (0 → 360°). Drive: fs = 5 kHz, φ = 90° — a flat line at the peak; drag φ to 0° — a flat line at 0 V; drag
>          φ around — always flat; then raise fs to 50 kHz and the staircase follows the sine again.
>          Look for: at fs = f every sample lands on the same point of the cycle, so the held value is a constant
>          whose level depends only on where sampling started.
>          Status: needs Maths Bench: the graph `sampling-a-sine`
> ASK      poe (before the statement) — "A 5 kHz signal sampled at exactly 5 kHz: one sample per cycle, always at the
>          same point of the cycle. What does the ADC see?"
>          options: a 5 kHz sine | a constant voltage | a 2.5 kHz sine | random values      answer: a constant voltage
>          reveal: the staircase lies flat; dragging φ moves the flat line between the peak and 0 V
>          explain: each sample is taken exactly one period after the last, when the signal is back where it was, so
>                   the samples cannot change.
>          depth: understand    practice: developing models
> HARVEST  S18 — "On Day 1 I said that with a still quantity, how often we sample hardly matters — today. Today has
>          arrived: same converter, same firmware, and one sample per cycle has turned a 5 kHz sine into a DC level."

- **Insight**: One sample a cycle gives a constant, and its value depends only on where the sampling started.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the first sample is dragged along the wave and the whole flat line moves with it.
- **Key variable**: the phase of the first sample.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.38 | 310 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 2.00 | estimate, from the brief's module estimate |
| moving through the steps | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.4 / 5.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 45`): the Flow is 2,503 words, 19.3 min; the ten cards come to **41.3 min**, about 3 min more with the moves between cards: **44.3 of 45 min, with no real slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The graph** `sampling-a-sine`: *sin(2π·f·t + φ)* thin, its samples as points, and the held staircase, over 1 ms, f = 5 kHz. Sliders **side by side**: *Sampling rate (f_s)* 1 to 50 kHz, 5; *Phase of the first sample (φ)* 0 to 360°, 90°. Readings: *samples in each cycle*, *the converter sees* (a constant … V · another frequency · a moving signal), and *on our biased pin that would be*. Caption: *The bias is left out: 0 V here is the middle of the range.* FR: *cadence d’échantillonnage, phase du premier échantillon, échantillons par cycle, une constante, sans la polarisation.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2 | A 5 kHz sine, about to be sampled · Une sinusoïde de 5 kHz, prête à être échantillonnée | the sine only |
| s1 | p3 | One sample in each cycle · Un échantillon par cycle | sampling instants as ticks on the time axis, every 0.2 ms; no point on the curve |
| s2 | p4 `[[ask]]`, p5 `[[pause]]` | What does the converter see? · Que voit le convertisseur ? | as s1; sliders locked |
| s3 | p6 `[[reveal]]`, p7, p8 | Peak, peak, peak: a constant · Crête, crête, crête : une constante | φ = 90°: the points and a flat line at 1.00 V |
| s4 | p9, p10, p11 | On the zero crossings: a constant 0 V · Aux passages par zéro : 0 V constant | φ = 0°: flat at 0 V; *on our biased pin: 1.65 V* |
| s5 | p12 | Look more often, and the sine is back · Regardez plus souvent, et la sinusoïde revient | f_s = 50 kHz: ten samples a cycle |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the ticks arrive | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the points arrive one at a time, 1.5 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | φ runs 90 → 0°, the line falls with it, 1.5 s | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the staircase redraws, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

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
- **Locked**: the sliders, until the prediction is in (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the key reading of §3, where there is one | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: It fires at s2; s3 and s4 are its reveal. It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's own explain or items, over the answer; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *With two real clocks the phase never stays put: at 5 kHz and one hertz more, the flat line rises and falls once a second. That slow wave is an alias too. S18 fits on s5.*
  - FR: *Avec deux horloges réelles, la phase ne reste jamais fixe : à 5 kHz plus un hertz, la ligne plate monte et descend une fois par seconde. Cette onde lente est aussi un repliement. S18 se place à s5.*
- **7e. Explore** (B11): both sliders, after s5

## 8. Faithfulness (the quality bar)

5 kHz at 5 kHz: every sample sin(φ): 1.00 V at 90°, 0 at 0° ✓; + 1.65 V gives 2.65 and 1.65 V ✓; 50/5 = 10 samples a cycle ✓. A signal 1 Hz off the rate aliases to 1 Hz ✓.

**Sources**: the sampling theorem and the Butterworth response are textbook results, recomputed here; the course’s converter (12 bits, 3.3 V, truncating, 0.806 mV per LSB) is `course-accuracy.md` §3. 

- [x] **Simplification, and what the room is told**: Ideal samples: no width, no jitter (D3·030), no quantization.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U029's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN.*

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step, and of the step that asks.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| one graph with step sets for cards 3, 5, 6 and 7 | sampling-a-sine | the Benches lane, from §3 | asked by crossing 2889 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Asked**: `floor` and `round` in a curve with upright steps; points at the samples; ticks on the time axis; a reading in words that depends on the case (or fixed words per step).

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p3`), live there with its controls. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- Nothing flat shows before s3.
- The sine and its samples move together with φ: every point lies on the curve.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
