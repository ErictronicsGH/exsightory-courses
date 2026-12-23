# D3-060-06: Conditioning both paths

```yaml
id: D3-060-06-both-paths
card: "Conditioning both paths"
module: notes/Day03/060-capstone/en.md
bench: Draw
library: "capstone-voltage-path, extended (Draw; asked first by crossing 2892), then ac-meter (Coding work, new: one finished program, Python, profile P3; its spec is D3-060-13)"
dimensions: 2D
stand_in: "the brief page's panel (`p6`), live there"
optional_benches: [Coding]
real_thing: "two conditioned signals on the pins of a 0 to 3.3 V converter"
minutes: 5.2
card_minutes: 5.2
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: checkpoint
predictions: []
seeds: [S15, S11 (D3·020, used)]
key_variable: "the filter: in, or taken out"
time_scale: "none"
steps: 7
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Each path is scaled to fit the ADC range, level-shifted around a bias so the whole waveform stays within
> the ADC's allowable input range, filtered against unwanted high-frequency components, and buffered so
> the ADC does not load it. Isolation is a conceptual system boundary.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — the capstone voltage path from 020's last card, now with the current path beside it. Then View 3 in
>          the ac-meter program: both conditioned signals against the ADC's 0 → 3.3 V window, with bias, scale and
>          anti-alias corner as parameters.
>          Look for: both waveforms inside the window with headroom (0.65–2.65 V for the voltage, 0.85–2.45 V for the
>          current); then Scenario 4 — noise injected ahead of the filter, and how much of it the filter leaves.
>          Status: needs Draw: capstone voltage path with the current path added; needs Coding Bench: ac-meter
>                  (conditioning stage, View 3).
> ASK      checkpoint (after the statement) — "Milestone 3. Add scaling, filtering, amplification and level shifting.
>          Then look at View 3: does the whole waveform sit inside the ADC input range?"
>          items: bias at mid-range | both peaks inside 0–3.3 V with margin | anti-alias corner chosen against the
>                 sample rate of Milestone 4 | a buffer in front of the ADC
>          depth: create    practice: designing solutions
> FAULT    Scenario 4 (noisy measurement): noise added before the filter; with the filter removed, the noise above
>          f_s/2 folds into the band (020).

- **Insight**: Two different signals need the same four treatments, and the filter only helps if it stands before the samples.
- **Kind of knowledge**: *a process through stages*.
- **Why this bench, and why not a still**: the noise is seen at the pin, then in the samples, with and without the filter.
- **Key variable**: the filter: in, or taken out.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.21 | 157 words ÷ 130 wpm |
| the learner action | 3.00 | estimate, from the brief's module estimate |
| driving the bench | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.2 / 5.2** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **The drawing**: D3·020 card 10’s voltage path, and beneath it the current path: *Current sensor* ±0.8 V → *Scale, gain 1* → *Bias* 0.85 to 2.45 V → *Anti-alias filter* → *Buffer* → the same *ADC*. Both cross the isolation boundary. The voltage path gains the same *Scale, gain 1* block.
- **View 3 of ac-meter**: both signals in the 0 to 3.3 V window for 5 A RMS, 0.65 to 2.65 V and 0.85 to 2.45 V, the window tinted, samples as dots.
- **Scenario 4, seen here**: a 100 mV interferer at 4.9 kHz, and a fourth-order 1 kHz filter, in or out. In: ±0.2 mV at the pin. Out: ±100 mV, and the samples (5,000 a second) carry it as a 100 Hz ripple.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | The voltage path, as we left it · La voie de tension | the path of D3·020 |
| s1 | p1 | The current path beside it · La voie de courant | the second path |
| s2 | p1 | Gain 1: the sensors have scaled · Gain 1 : déjà mis à l’échelle | both scale blocks |
| s3 | p1 | Both inside the window · Toutes deux dans la fenêtre | View 3 |
| s4 | p2 `[[ask]]` | Milestone 3 · Étape 3 | the room sets bias, corner and order |
| s5 | after the checkpoint | Noise, with the filter out · Du bruit, sans filtre | ±100 mV; the samples ripple at 100 Hz |
| s6 | after the checkpoint | The filter back in · Le filtre remis | under one LSB |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | what is named draws in or its value changes, 0.8 s; a program's result lands whole; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink and the settings; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, pictures of several parts stacked; Back and Next at 44 px.
- **Locked**: the filter comparison, until the checkpoint is done.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means both peaks inside the window and a corner chosen.
- **7d. Teacher tip** (B20; ours):
  - EN: *Both channels need the same filter: it turns 50 Hz by a few degrees, and that cancels only if both turn alike.*
  - FR: *Les deux voies doivent avoir le même filtre : il tourne le 50 Hz de quelques degrés, et cela ne s’annule que si les deux tournent autant.*
- **7e. Explore** (B11): bias, corner, order, interferer.

## 8. Faithfulness (the quality bar)

1.65 ± 1.0 and 1.65 ± 0.8 V ✓. Fourth order, 1 kHz, at 4.9 kHz: 10·log₁₀(1 + 4.9⁸) = **55.2 dB**, so 100 mV leaves **0.17 mV**, 0.2 LSB. 5,000 − 4,900 = 100 Hz ✓. The brief page first said ±0.3 mV; corrected.

- [x] **Simplification, and what the room is told**: blocks, not a schematic; the isolation boundary is the conceptual one of D2·080.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

Scenario 4: noise before the filter.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the current path and the two scale blocks added to `capstone-voltage-path` | Draw | the Benches lane, from §3 | asked by crossing 2913 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Asked**: the drawing of 2892 with a second row.

## 13. Stand-in for the lecture

The brief page’s drawing (`p6`), live there with both switches. English only.

## 14. Findings for the owner

None open. F4 and F12 applied.

## 15. Acceptance: how we know it is built right

- The filter stands before the ADC on both paths.
- “Gain 1” is on the stage; ±325 V → ±1.0 V is written once, at the sensor.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
