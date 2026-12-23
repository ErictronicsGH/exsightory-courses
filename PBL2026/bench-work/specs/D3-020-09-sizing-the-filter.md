# D3-020-09: Sizing a real anti-alias filter

```yaml
id: D3-020-09-sizing-the-filter
card: "Sizing a real anti-alias filter"
module: notes/Day03/020-ac-conditioning-and-aliasing/en.md
bench: Maths (Graph)
library: "filter-attenuation (Maths work, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p9`), live there with its controls"
optional_benches: []
real_thing: "a Butterworth low-pass ahead of the course’s 12-bit, 3.3 V converter"
minutes: 7.2
card_minutes: 7.2
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D4)
learner_action: numeric
predictions: [s2]
seeds: [S15]
key_variable: "the filter’s order, then its corner"
time_scale: "none (no motion)"
steps: 8
```

The approved picture is this card's sketch (`p9`) on `bench-work/previews/u029-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The filter is sized against the sample rate: we read, in dB, how much it attenuates at the frequencies
> that would alias, while it keeps the band we want to preserve.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — the attenuation of an n-th order Butterworth low-pass, A(f) = −10·log₁₀(1 + (f/f_c)^(2n)) dB,
>          graphed against f from 0 to 20 kHz, with f_c (default 1 kHz), n (1 → 6) and f_s (5 → 20 kHz, default 10) as
>          sliders; worked examples at 5 kHz, 7 kHz and 9 kHz. Markers: f_s/2, and f_s − f_band, the lowest frequency that folds back into the band
>          we keep. Drive: n = 1, read A at 5 kHz, then at 7 kHz; then raise n to 4; then 9 kHz at n = 1; then 1 kHz, and
>          f_c raised to 2 kHz at n = 4. In Study, f_s: the "other lever".
>          Look for: first order, f_c = 1 kHz: −14.1 dB at 5 kHz and −17.0 dB at 7 kHz, so a 100 mV, 7 kHz
>          interferer still reaches the ADC as about 14 mV — about 18 LSB of a 12-bit, 3.3 V converter, all of it
>          appearing at 3 kHz. Fourth order: −67.6 dB at 7 kHz, about 0.05 LSB. At 9 kHz, which folds to 1 kHz: −19.1 dB,
>          11 mV, about 14 LSB. At its own corner, any order: −3.0 dB, 29 % low. Fourth order, f_c = 2 kHz: −0.02 dB at
>          1 kHz (0.2 %) and −52.3 dB at 9 kHz, 0.3 LSB.
>          Status: needs Maths Bench: the graph `filter-attenuation`. Ideal on-circuit version → needs Electronics: AC source with a
>                  frequency sweep, a Bode view, op-amp part.
> ASK      numeric (after the statement) — "A first-order RC low-pass with f_c = 1 kHz, sampling at 10 kHz. Read its
>          attenuation, in dB, at the Nyquist frequency."
>          answer: −14.1 dB ± 0.3 dB
>          reveal: the worked example at 5 kHz; then 7 kHz, and n raised to 4
>          explain: at five times the corner a first-order filter passes 1/√26 of the amplitude, 20·log₁₀(0.196) ≈
>                   −14 dB, and whether that is enough depends on how large the component is against an LSB.
>          depth: use    practice: computational thinking
> HARVEST  S15 — "On Day 1 I said we would use decibels again for the anti-alias filter. Here they earn their keep:
>          a filter's loss and an LSB, compared by subtraction instead of division. 100 mV is 42 dB above one LSB. Take
>          off 17 and it is 25 dB above; take off 68 and it is 26 dB below."

- **Insight**: A filter is enough when what folds into the band arrives below an LSB and the band itself still arrives whole.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: order, corner and sampling rate are moved while three points on the curve answer in dB, millivolts and LSB.
- **Key variable**: the filter’s order, then its corner.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 3.67 | 477 words ÷ 130 wpm |
| the numeric: answer, tally | 1.50 | estimate, from the brief's module estimate |
| moving through the steps | 2.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **7.2 / 7.2** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 45`): the Flow is 2,503 words, 19.3 min; the ten cards come to **41.3 min**, about 3 min more with the moves between cards: **44.3 of 45 min, with no real slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The graph** `filter-attenuation`: *A(f) = −10·log₁₀(1 + (f/f_c)^(2n))*, 0 to 20 kHz, 0 to −100 dB; the band we keep, 0 to 1 kHz, shaded; marks at f_s/2 and at f_s − 1 kHz. Sliders **side by side**: *Corner (f_c)* 0.5 to 4 kHz, 1.0; *Order (n)* 1 to 6, 1; *Sampling rate (f_s)* 5 to 20 kHz, 10. Beside it, a table for a 100 mV component at three frequencies, and the subtraction: *41.9 dB above one LSB, less 17.0 dB = 24.9 dB above one LSB*. FR: *fréquence de coupure, ordre, cadence, bord de la bande gardée, parasite, la première à se replier dans la bande, au-dessus d’un LSB, au-dessous d’un LSB.*

| Filter | 1 kHz, the band’s edge | 7 kHz, appears at 3 | 9 kHz, appears at 1 |
|---|---|---|---|
| n = 1, 1 kHz | −3.0 dB, 71 mV | −17.0 dB, 14 mV, 18 LSB | −19.1 dB, 11 mV, 14 LSB |
| n = 4, 1 kHz | −3.0 dB, 71 mV | −67.6 dB, 42 µV, 0.05 LSB | −76.3 dB, 15 µV, 0.02 LSB |
| n = 4, 2 kHz | −0.02 dB, 100 mV | −43.5 dB, 0.67 mV, 0.8 LSB | −52.3 dB, 0.24 mV, 0.3 LSB |

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step. At p13 the order returns to one, as the Flow’s sentence says *the first-order filter*.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2 | Keep 1 kHz, sample at 10 · Garder 1 kHz, échantillonner à 10 | the axes, the band, f_s/2; no curve |
| s1 | p3 `[[demo]]`, p4, p5 | A resistor and a capacitor: first order, 1 kHz · Une résistance et un condensateur : premier ordre, 1 kHz | the curve, n = 1; no values |
| s2 | p6 `[[ask]]`, p7 `[[pause]]` | Read it at the Nyquist frequency · Lisez-la à la fréquence de Nyquist | a cursor on the curve at 5 kHz, no value |
| s3 | p8 `[[reveal]]` | −14.1 dB: about a fifth gets through · −14,1 dB : environ un cinquième passe | the value at 5 kHz |
| s4 | p9 | 100 mV at 7 kHz: 18 LSB, at 3 kHz · 100 mV à 7 kHz : 18 LSB, à 3 kHz | the 7 kHz row; the subtraction, 24.9 dB above one LSB |
| s5 | p10 `[[demo]]`, p11, p12 | Fourth order: a twentieth of an LSB · Quatrième ordre : un vingtième de LSB | n = 4; 25.7 dB below one LSB |
| s6 | p13 | What hurts most: 9 kHz, folding to 1 · Le pire : 9 kHz, replié à 1 | n = 1; the 9 kHz row: 11 mV, 14 LSB, at 1 kHz |
| s7 | p14, p15 | The other end: put the corner above the band · L’autre bout : la coupure au-dessus de la bande | the 1 kHz row, 29 % low; then f_c = 2 kHz, n = 4: 0.2 % and 52 dB |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the curve draws, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the value arrives | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the row arrives | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | n runs 1 → 4 through 2 and 3, 2 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | the row arrives | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s6 |
| s7 | f_c runs 1 → 2 kHz, 1.5 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s7 |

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
| Steps | yes | the step's title | the 8 steps of §4a |
| The picture | yes | the key reading of §3, where there is one | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: It fires at s2; s3 is its reveal. (The PLAN’s reveal goes on to 7 kHz and to order four: s4, s5.) It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's own explain or items, over the answer; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *S15 fits on s4 and s5. A corner near the band also delays the signal: a first-order 1 kHz filter turns 50 Hz by 2.9°. In the capstone both channels need the same filter, so that the delay cancels (D3·050). For the “other lever”, raise f_s to 20 kHz: the first frequency that folds into the band moves to 19 kHz, and the first-order filter takes 25.6 dB off it.*
  - FR: *S15 se place à s4 et s5. Une coupure proche de la bande retarde aussi le signal : un filtre du premier ordre à 1 kHz décale le 50 Hz de 2,9°. Dans le projet final, les deux voies doivent avoir le même filtre, pour que le retard s’annule (D3·050). Pour « l’autre levier », montez f_s à 20 kHz : la première fréquence repliée dans la bande passe à 19 kHz, et le filtre du premier ordre lui enlève 25,6 dB.*
- **7e. Explore** (B11): all three sliders, after s7

## 8. Faithfulness (the quality bar)

1/(2π × 1.6 kΩ × 100 nF) = 995 Hz ✓. First order: 5 kHz −14.15, shown **−14.1** ✓; 7 kHz −16.99; 9 kHz −19.14. 100 mV: 14.14 mV = 17.55 LSB, **18**; 11.04 mV = 13.7, **14** ✓. Order four: 7 kHz −67.61 dB, 41.6 µV, 0.052 LSB ✓. Any order at its corner: −3.01 dB, 70.7 %, **29 % low** ✓. Order four at 2 kHz: 1 kHz −0.017 dB, 0.19 %; 9 kHz −52.26 dB, 0.244 mV, 0.30 LSB ✓. 100 mV over one LSB is 41.88 dB; less 16.99, 24.9 above; less 67.61, 25.7 below ✓ (S15 rounds to 42, 17, 25; 42 less 68 is 26). arctan(0.05) = 2.86° ✓; 19 kHz: −25.6 dB ✓.

**Sources**: the sampling theorem and the Butterworth response are textbook results, recomputed here; the course’s converter (12 bits, 3.3 V, truncating, 0.806 mV per LSB) is `course-accuracy.md` §3. 

- [x] **Simplification, and what the room is told**: Ideal Butterworth: part tolerances and the op-amp’s own limits are left out. *Ideal parts* is on the stage.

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
| the curve, the table, the subtraction, three sliders | filter-attenuation | the Benches lane, from §3 | asked by crossing 2889 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Asked**: `log10` and a power in a curve; a slider that takes whole numbers; a table computed from the sliders (or authored for the three filters of §3); a computed subtraction line.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p9`), live there with its controls. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- No dB value shows before s3.
- 18 LSB, not 17, at 7 kHz.
- At 1 kHz the loss is on the stage by the last step.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
