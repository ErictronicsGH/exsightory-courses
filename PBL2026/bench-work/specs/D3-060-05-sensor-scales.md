# D3-060-05: Sensing voltage and current

```yaml
id: D3-060-05-sensor-scales
card: "Sensing voltage and current"
module: notes/Day03/060-capstone/en.md
bench: Equation
library: "sensor-scales (Equation work, new), then ac-meter (Coding work, new: one finished program, Python, profile P3; its spec is D3-060-13)"
dimensions: 2D
stand_in: "the brief page's panel (`p5`), live there"
optional_benches: [Coding]
real_thing: "two sensors with outputs of ±1.0 V and ±0.8 V"
minutes: 4.0
card_minutes: 4.0
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: checkpoint
predictions: []
seeds: []
key_variable: "whether “5 A” is RMS or peak"
time_scale: "none"
steps: 5
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The voltage sensor scales the high-voltage waveform into a small signal, for example ±1.0 V; the current
> sensor turns 5 A into, for example, ±0.8 V. The ADC does not measure the physical current; it measures
> the signal the current-sensing system produces.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Equation — the two sensor scales: k_V = 1.0 V / 325.3 V ≈ 3.07 mV per volt, and k_I = 0.8 V / I_pk. The AC
>          doc's "5 A → ±0.8 V" does not say whether 5 A is RMS or peak: 0.113 V/A if RMS (7.07 A peak), 0.16 V/A if
>          peak — put both on the wall and have the room choose and state theirs. The ac-meter program takes RMS
>          (0.113 V/A, 8.84 A per volt) and says so. Then View 2 in the ac-meter
>          program: both sensor outputs.
>          Look for: the ADC will never see 230 V or 5 A, only these two small signals.
>          Status: ready (Equation); needs Coding Bench: ac-meter (sensor stage: ratio, offset, gain error,
>                  nonlinearity; View 2)
> ASK      checkpoint (after the statement) — "Milestone 2. Build both sensor models, with the scaling ratios as
>          parameters."
>          items: voltage ratio set and stated | current ratio set, with "5 A" stated as RMS or peak | View 2 shows
>                 about ±1.0 V and ±0.8 V
>          depth: use    practice: developing models
> FAULT    Scenario 5 (sensor offset) and Scenario 6 (sensor gain error) live here, as the sensor model's offset and
>          gain parameters; they stay at zero until Milestone 10.

- **Insight**: A scale without “RMS” or “peak” beside it can be wrong by 41 %.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the same words are put through two calculations, and the outputs differ in front of the room.
- **Key variable**: whether “5 A” is RMS or peak.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.05 | 136 words ÷ 130 wpm |
| the learner action | 2.50 | estimate, from the brief's module estimate |
| driving the bench | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.0 / 4.0** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **The Equation**: k_V = 1.0 V ÷ 325.3 V = **3.07 mV per volt**. k_I = 0.8 V ÷ I_pk, twice: *5 A is RMS* → 7.07 A peak → **0.113 V per ampere**; *5 A is the peak* → **0.160 V per ampere**.
- **View 2 of ac-meter**: both sensor outputs over one cycle, ±1.0 V and ±0.8 V, for 230 V and 5 A RMS.
- **On the program**: *This program takes 5 A as RMS: 0.8 V at 7.07 A.* · *Ce programme prend 5 A en valeur efficace : 0,8 V à 7,07 A.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | 230 V becomes ±1.0 V · 230 V devient ±1,0 V | k_V |
| s1 | p2 | 5 A becomes ±0.8 V · 5 A devient ±0,8 V | the example, as the document gives it |
| s2 | p2 | RMS, or peak? · Efficace, ou crête ? | both values of k_I, side by side |
| s3 | p3 | The ADC sees only these · Le CAN ne voit que cela | View 2: the two outputs |
| s4 | p4 `[[ask]]` | Milestone 2 · Étape 2 | the room sets both scales |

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
- **Locked**: the program’s own choice (RMS) until the room has made its own.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 5 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means both ratios set and “RMS” or “peak” written beside 5 A.
- **7d. Teacher tip** (B20; ours):
  - EN: *Either choice is right if it is written down. RMS is the natural one: the 230 V beside it is RMS. The earlier programs used another example, 12.5 A per volt; this meter is 8.84 A per volt.*
  - FR: *Les deux choix sont bons s’ils sont écrits. La valeur efficace est la plus naturelle : les 230 V voisins en sont une. Les programmes précédents prenaient un autre exemple, 12,5 A par volt ; cet appareil fait 8,84 A par volt.*
- **7e. Explore** (B11): the two ratios.

## 8. Faithfulness (the quality bar)

1.0 ÷ 325.3 = 3.074 mV/V ✓; 5√2 = 7.071 A; 0.8 ÷ 7.071 = 0.1131 V/A, 8.84 A/V; 0.8 ÷ 5 = 0.160 V/A; ratio √2 = 1.414 ✓. Room left: 1.65 V ÷ 0.1131 = 14.6 A peak, so the distorted 4.2 A (8.35 A peak) fits.

- [x] **Simplification, and what the room is told**: the sensors are scale factors; no particular sensor is meant.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

Scenarios 5 and 6, the sensors’ offset and gain, stay at zero until D3-060-12.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the Equation work `sensor-scales` | Equation | the Benches lane, from §3 | asked by crossing 2916 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

One relation evaluated twice, side by side.

## 13. Stand-in for the lecture

The brief page’s panel (`p5`), live there. English only.

## 14. Findings for the owner

None open. F5 applied.

## 15. Acceptance: how we know it is built right

- “RMS” or “peak” stands beside every 5 A on the stage.
- The program’s choice is not shown before the room has chosen.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
