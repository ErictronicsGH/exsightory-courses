# D3-060-07: Digitizing: the ADC and sampling

```yaml
id: D3-060-07-slow-sampling
card: "Digitizing: the ADC and sampling"
module: notes/Day03/060-capstone/en.md
bench: Coding
library: "ac-meter (Coding work, new: one finished program, Python, profile P3; its spec is D3-060-13), View 4"
dimensions: 2D
stand_in: "the brief page's panel (`p7`), live there"
optional_benches: []
real_thing: "a 12-bit converter sampling a 50 Hz supply at 5,000, 500 and 60 samples a second"
minutes: 4.7
card_minutes: 4.7
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: poe
predictions: [s2]
seeds: [S71 (harvest)]
key_variable: "the sampling rate"
time_scale: "none"
steps: 5
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The ADC turns each conditioned waveform into a sequence of samples: v₁ v₂ v₃ … and i₁ i₂ i₃ … Its
> resolution, reference, sampling rate, input range, channel architecture, offset, gain error and noise
> are all settings you can change.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — View 4 of the ac-meter program: sampling points and codes for both channels, with
>          resolution, reference and sampling rate as parameters; the 020 staircase graph beside it if the picture is
>          needed again. Drive: a sensible rate first (5 kS/s, 100 samples per cycle), then down to 60 S/s.
>          Look for: Scenario 7 — at 60 S/s the 50 Hz waveform appears as a smooth 10 Hz one, and the frequency
>          reading says 10 Hz, steadily.
>          Status: needs Coding Bench: ac-meter (ADC stage, View 4)
> ASK      poe (after the statement) — "Milestone 4. Add sampling and quantization. Then drop the sampling rate to 60
>          samples per second. What will the frequency reading show?"
>          options: 50 Hz | 60 Hz | 10 Hz | nothing sensible      answer: 10 Hz
>          reveal: the run at 60 S/s; View 4 shows a slow, clean sine and the reading settles on 10 Hz
>          explain: 50 Hz sampled at 60 S/s lies 10 Hz below the sample rate, so its samples are those of a 10 Hz
>                   signal.
>          depth: use    practice: analysing data
> HARVEST  S71 — "Earlier today I promised you a meter that would show a stable, clean, entirely fictitious number.
>          Here it is: 10 Hz, rock steady, on a 50 Hz supply."
> FAULT    Scenario 7 (insufficient sampling).

- **Insight**: Too slow a sampler does not flicker or fail: it shows a clean wave that is not there.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: the samples are joined into the false wave in front of the room, over the true one.
- **Key variable**: the sampling rate.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.17 | 152 words ÷ 130 wpm |
| the learner action | 2.50 | estimate, from the brief's module estimate |
| driving the bench | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.7 / 4.7** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **View 4**: 200 ms of the voltage, thin, and its samples; at 500 and 60 samples a second they are joined.
- **The six readings** beside it, from the program.
- **Settings used**: `SCENARIO` 2, then 7; `RATE` 5000, 500.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | A 12-bit converter · Un convertisseur 12 bits | the settings; 4,096 levels |
| s1 | p2 | Samples, not instants · Des échantillons | 5,000 a second: 100 in each cycle; 50.00 Hz |
| s2 | p3 `[[ask]]`, p4 `[[pause]]` | 60 samples a second: what will it read? · 60 échantillons par seconde : que lira-t-on ? | held; no result |
| s3 | p5 `[[reveal]]` | 10 Hz, and steady · 10 Hz, et stable | the false wave; **10.00 Hz** |
| s4 | after p5 (S71) | And the other five are right · Et les cinq autres sont justes | 230.1 V, 4.20 A, 483 W, 966 VA, 0.500 |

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
- **Locked**: every reading at 60 samples a second, until the prediction is in.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 5 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: s2, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means the prediction made and s3 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *The five right numbers are the trap: nobody doubts a meter that agrees with itself. They are right because six samples spread evenly over the slow cycle. The filter is set for 5,000 a second and lets 50 Hz through.*
  - FR: *Les cinq nombres justes sont le piège : personne ne doute d’un appareil cohérent. Ils sont justes parce que six échantillons se répartissent également sur le cycle lent. Le filtre est réglé pour 5 000 par seconde et laisse passer le 50 Hz.*
- **7e. Explore** (B11): the rate; at 50 a second the wave is a flat line.

## 8. Faithfulness (the quality bar)

5,000 ÷ 50 = 100 ✓; 60 − 50 = 10 Hz ✓; the program: *230.1 V 4.20 A 10.00 Hz 483 W 966 VA PF 0.4998*; at 500 a second every number right.

- [x] **Simplification, and what the room is told**: the program makes its own codes.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

Scenario 7.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| View 4 of ac-meter | Coding | the Benches lane, from §3 | asked by crossing 2912 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Samples drawn over the true wave.

## 13. Stand-in for the lecture

The brief page’s panel (`p7`), live there. English only.

## 14. Findings for the owner

None open. F1, F11, F12 and F13 applied.

## 15. Acceptance: how we know it is built right

- No reading at 60 a second before the prediction is in.
- The five right numbers are on the stage with the wrong one.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
