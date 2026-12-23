# D3-060-09: Transfer and processing: the interface and the MCU

```yaml
id: D3-060-09-interface
card: "Transfer and processing: the interface and the MCU"
module: notes/Day03/060-capstone/en.md
bench: Figure
library: "adc-spi-mcu (Figure, new), then payload-rate (Equation work, new)"
dimensions: 2D
stand_in: "the brief page's panel (`p9`), live there"
optional_benches: [Equation]
real_thing: "an external converter sending two channels at 5,000 samples a second over SPI"
minutes: 3.6
card_minutes: 3.6
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D6)
learner_action: checkpoint
predictions: []
seeds: []
key_variable: "the rate the bus must carry"
time_scale: "none"
steps: 6
```

The approved picture is this card's sketch on `bench-work/previews/u033-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The ADC produces the data, the interface determines how it is transferred, and the protocol defines the
> rules. The microcontroller then turns digital code into engineering value: offset removal, calibration,
> scaling, RMS, power, power factor and frequency.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Figure — ADC ⇄ SPI ⇄ Microcontroller, then Digital code → Numerical processing → Engineering value, with
>          the three labels the Flow keeps apart: the ADC produces the data, the interface moves it, the protocol sets
>          the rules. Then the data-rate check on the Equation bench: 2 channels × 16 bits × 5 kS/s = 160 kbit/s of
>          payload (12-bit codes sent as 16-bit words), against an SPI clock of a few MHz.
>          Status: needs asset: the two block diagrams (SVG); Equation ready
> ASK      checkpoint (after the statement) — "Milestone 5. Put the digital interface between the ADC and the MCU in
>          your model."
>          items: interface named (SPI) | payload rate computed and set against the bus | where a lost or late transfer
>                 would show up in the samples
>          depth: use    practice: computational thinking

- **Insight**: The converter makes the data, the interface moves it, the protocol sets the rules; and the bus must be fast enough.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the needed rate is one line, and each bus either passes it or does not.
- **Key variable**: the rate the bus must carry.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.12 | 145 words ÷ 130 wpm |
| the learner action | 2.00 | estimate, from the brief's module estimate |
| driving the bench | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **3.6 / 3.6** | the picture stands for the whole card |

**Module check** (`targetMinutes: 70`): the Flow is 2,575 words, 19.8 min; the fifteen cards come to **73.3 min**, about 7 min more with the moves between them: **about 80 of 70 min, over by about 10**. Reported, not trimmed.

## 3. The scene: what is on the bench

- **The figure**: *ADC, produces the data* ⇄ *SPI, moves it* ⇄ *Microcontroller, makes it a value*; beneath, *the protocol sets the rules both ends follow*. Then *Digital code → Numerical processing → Engineering value*.
- **The Equation**: 2 × 5,000 × 16 bits = **160 kbit/s**, *12-bit codes sent as 16-bit words*.
- **The rates**, as bars on a logarithmic scale with the 160 kbit/s line: I²C Standard mode 100 kbit/s, Fast mode 400 kbit/s, SPI at 4 MHz 4 Mbit/s.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | The ADC produces the data · Le CAN produit les données | the first block |
| s1 | p1 | The interface moves it · L’interface les transporte | SPI |
| s2 | p1 | The protocol sets the rules · Le protocole fixe les règles | the line beneath |
| s3 | p2 | Code, processing, value · Code, traitement, valeur | the second row |
| s4 | p3 `[[ask]]` | Milestone 5 · Étape 5 | the room works out the rate |
| s5 | after the checkpoint | 160 kbit/s: which bus? · 160 kbit/s : quel bus ? | the bars and the line |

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
- **Locked**: the rate and the bars, until the checkpoint is done.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | yes | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: quoted verbatim in §1; it fires where §4a marks `[[ask]]`.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means interface named and payload worked out.
- **7d. Teacher tip** (B20; ours):
  - EN: *A late or lost transfer is a missing sample: the window is short by one and the pairs may shift. Fast mode looks wide enough, but addresses and acknowledgements eat into it: one read per sample costs about 290 kbit/s if each needs one address byte.*
  - FR: *Un transfert en retard ou perdu est un échantillon manquant : la fenêtre est trop courte et les paires peuvent se décaler. Le mode rapide semble suffire, mais adresses et acquittements en prennent une part : environ 290 kbit/s si chaque lecture demande un octet d’adresse.*
- **7e. Explore** (B11): channels, rate, word length.

## 8. Faithfulness (the quality bar)

2 × 5,000 × 16 = 160,000 bit/s ✓. I²C read: 3 bytes × 9 bits + start and stop = 29 bits × 10,000 = 290 kbit/s ✓. 100 and 400 kbit/s are UM10204’s Standard-mode and Fast-mode limits, as used in D2·010.

- [x] **Simplification, and what the room is told**: the SPI clock is an example of the PLAN’s “a few MHz”; SPI’s own overhead is left out.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U033's brief. No open finding.

## 9. Faults and non-ideal behaviour

None in the PLAN.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; to be checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the figure `adc-spi-mcu` | Figure | the Benches lane, from §3 | asked by crossing 2914; the Equation work `payload-rate` by 2916 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

A figure and an equation in one step list (else two blocks).

## 13. Stand-in for the lecture

The brief page’s figure (`p9`). English only.

## 14. Findings for the owner

None open. F8 and F11 applied.

## 15. Acceptance: how we know it is built right

- The three jobs carry three different verbs.
- The rate is not shown before the room has worked it out.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
