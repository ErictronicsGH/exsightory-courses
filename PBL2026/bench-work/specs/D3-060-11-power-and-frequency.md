# D3-060-11: Power, power factor and frequency

```yaml
id: D3-060-11-power-and-frequency
card: "Power, power factor and frequency"
module: notes/Day03/060-capstone/en.md
bench: Coding
library: "ac-meter (Coding work, new: one finished program, Python, profile P3; its spec is D3-060-13), View 5 and View 6"
dimensions: 2D
stand_in: "the brief page's panel (`p11`), live there"
optional_benches: []
real_thing: "P, S, PF and frequency from pairs of codes, on a supply at 50 and 49.5 Hz"
minutes: 5.8
card_minutes: 5.8
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: checkpoint
predictions: []
seeds: [S74 (harvest)]
key_variable: "the window: fixed, or following the period"
time_scale: "none"
steps: 8
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Instantaneous power p_n = v_n · i_n; real power is its average; apparent power is V_RMS · I_RMS; power
> factor is P / S. Frequency is estimated from the sampled waveform — zero crossings, period or signal
> processing.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — the power stage of the ac-meter program: p_n = v_n·i_n as View 5's instantaneous power, P as
>          its mean, S = V_RMS·I_RMS, PF = P/S; then frequency by zero crossings. Drive: resistive, inductive,
>          capacitive and distorted loads; then the source moved from 50 to 49.5 Hz, first with the RMS window fixed
>          at 20 ms, then with the window following the measured period.
>          Look for: Scenario 8 (distorted current) gives a PF below cos φ, as in 050; with a fixed 20 ms window on a
>          49.5 Hz supply, the RMS and P readings ripple from window to window, and steady again once the window
>          tracks the measured period.
>          Status: needs Coding Bench: ac-meter (power, PF, frequency; fixed or tracking window)
> ASK      checkpoint (after the statement) — "Milestones 8 and 9. Instantaneous and real power, then S and PF. Then
>          change the source frequency: does your frequency reading follow it?"
>          items: P from the mean of v_n·i_n | S and PF | PF ≈ 1 resistive, below 1 inductive and capacitive |
>                 the frequency follows the source | the window length tied to the measured period
>          depth: use    practice: analysing data
> HARVEST  S74 — "In the RMS module I said that to hold whole cycles the firmware has to know how long a cycle is.
>          That is why the meter measures frequency: not only to display it, but to set its own window."
> FAULT    Scenario 8 (distorted current); and a fixed window on a drifting frequency.

- **Insight**: The meter measures frequency for itself first: to know how long its own window must be.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: the reading is seen to swing with the wrong window and to stand still with the right one.
- **Key variable**: the window: fixed, or following the period.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.28 | 167 words ÷ 130 wpm |
| the learner action | 3.50 | estimate, from the brief's module estimate |
| driving the bench | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.8 / 5.8** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **Left**: v × i over two cycles, its average dashed.
- **Right**: the voltage reading, window after window, for two seconds, 228 to 232 V.
- **Settings used**: `SCENARIO` 1, 2, 3, 8; `SUPPLY` 50, 49.5; `WINDOW` fixed, tracking; `READINGS` 6.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | Power is a wave too · La puissance est aussi une onde | v × i, resistive |
| s1 | p2 | Its average is real power · Sa moyenne : la puissance active | 966 W, then 483 W inductive and capacitive |
| s2 | p2 | S, then PF · S, puis FP | 966 VA; 1.000, 0.500, 0.500 |
| s3 | p2 | Distorted: below cos φ · Déformé : sous cos φ | 754 W; 0.781 |
| s4 | p3 | Frequency, from the zeros · La fréquence, par les zéros | 50.00 Hz |
| s5 | p4 `[[ask]]` | Milestones 8 and 9 · Étapes 8 et 9 | the room moves the supply to 49.5 Hz |
| s6 | after the checkpoint | A fixed 20 ms window swings · Une fenêtre fixe oscille | 228.8 to 231.2 V; 473 to 493 W |
| s7 | after the checkpoint (S74) | Following the period: steady · Suivant la période : stable | 230.0 V; 483 W; 49.50 Hz |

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
- **Locked**: the two window runs, until the checkpoint is done.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 8 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means the frequency follows the source and the window follows the frequency.
- **7d. Teacher tip** (B20; ours):
  - EN: *The swing repeats once a second: twice the half hertz the supply is off by. A slow display would call it noise.*
  - FR: *L’oscillation revient une fois par seconde : deux fois le demi-hertz d’écart. Un affichage lent la prendrait pour du bruit.*
- **7e. Explore** (B11): load, supply, window.

## 8. Faithfulness (the quality bar)

0.99 of a cycle: the program over every start, 228.8 to 231.2 V and 473 to 493 W; its six printed readings fall inside (228.9 to 230.9 V). 2 × (50 − 49.5) = 1 Hz ✓. Tracking: round(5,000 ÷ 49.5) = 101 samples.

- [x] **Simplification, and what the room is told**: the printed six readings are six fresh starts of the meter; the curve is every window in turn.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

Scenario 8, and a fixed window on a drifting supply.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the window-after-window curve | Coding | the Benches lane, from §3 | asked by crossing 2912 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

A curve of successive readings.

## 13. Stand-in for the lecture

The brief page’s panel (`p11`), live there. English only.

## 14. Findings for the owner

None open. None on this card; D1 applied.

## 15. Acceptance: how we know it is built right

- The swing and the steady run share one vertical scale.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
