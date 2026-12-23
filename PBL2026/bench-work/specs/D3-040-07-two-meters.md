# D3-040-07: Your firmware can be more accurate than your multimeter

```yaml
id: D3-040-07-two-meters
card: "Your firmware can be more accurate than your multimeter"
module: notes/Day03/040-true-rms/en.md
bench: Figure
library: "two-meters (Figure drawing, new; our own unbranded artwork)"
dimensions: 2D
stand_in: "the brief page's layout sketch (`p7`) as three stills, its figures replaced by §3's; it is a placeholder, below the realism gate, and is said to be a sketch"
optional_benches: []
real_thing: "two handheld 6,000-count multimeters on AC volts, one average-responding and one true RMS, and the AC lines of a true-RMS meter’s specification"
minutes: 5.7
card_minutes: 5.7
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D5)
learner_action: checkpoint
predictions: []
seeds: []
key_variable: "which waveforms the meter’s own specification covers"
time_scale: "none"
steps: 5
```

The approved picture is this card's sketch on `bench-work/previews/u031-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Your firmware can be more accurate than your multimeter, and now you can prove which one to trust.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Figure — two handheld meters' front panels (our own unbranded drawings), both on the PWM card's wave at
>          10 % duty, 10 V high: one marked TRUE RMS, reading 3.000 V, and one not, reading 1.999 V; then the AC
>          specification of the true-RMS one, its crest-factor limit and bandwidth spotlighted. Drive: tour — the TRUE RMS mark, the
>          crest-factor line, the bandwidth line.
>          Look for: even a true-RMS meter states the waveforms it is honest about; knowing those limits is what makes
>          it a reference instead of an argument.
>          Status: needs Figure Bench: the drawing `two-meters` (two unbranded front panels and a specification table
>                  in our own layout, its figures read from a real data sheet cited in the spec only)
> ASK      checkpoint (after the statement) — "Your MCU and your meter disagree on a PWM-driven load. In two
>          sentences: which do you trust, and why?"
>          items: the meter's type (average-responding or true RMS) and its coupling | its expected error at this
>                 duty | the firmware's conditions — whole cycles, bias removed, a sample rate more than twice the highest
>                 harmonic that matters
>          depth: understand    practice: arguing from evidence

- **Insight**: A meter’s data sheet says which waveforms it is honest about; inside those limits it is a reference.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: the tour lights one line at a time beside the reading it governs.
- **Key variable**: which waveforms the meter’s own specification covers.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.72 | 224 words ÷ 130 wpm |
| the checkpoint, written and shared | 3.00 | estimate, from the brief's module estimate |
| the three-stop tour | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.7 / 5.7** | the picture stands for the whole card |

**Module check** (`targetMinutes: 40`): the Flow is 1,583 words, 12.2 min; the seven cards come to **37.2 min**, about 3 min more with the moves between them: **about 40 of 40 min, no slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**Two meters side by side, and a specification table.**

- **The meters**: two handheld multimeters of the same family, one scale, our own design, **no maker's name or mark**; rotary switch on AC volts, leads in V and COM, displays to 6,000 counts. One carries *TRUE RMS* on its front. Realism ≥ 95 %.
- **What they read**: card 5's wave at 10 % duty, 10 V high, repeating at 50 Hz: **1.999 V** and **3.000 V**, on the 6.000 V range. Caption: *Ideal readings of an ideal wave.* · *Lectures idéales d'une onde idéale.*
- **The table**, in our own layout:

| Line | Figure |
|---|---|
| AC volts | true RMS, AC-coupled |
| Accuracy, 45 to 500 Hz | ±(1.0 % + 3 counts) |
| Accuracy, 500 Hz to 1 kHz | ±(2.0 % + 3 counts) |
| Crest factor | up to 3 at 4,000 counts, falling to 1.5 at full scale (6,000) |
| Input impedance | more than 5 MΩ, less than 100 pF |

- **The bandwidth stop** lights the two accuracy lines: the band in which the meter's accuracy is stated ends at 1 kHz.

FR: *valeur efficace vraie, couplage alternatif, facteur de crête, bande où la précision est garantie, impédance d'entrée.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | The ways a meter misleads · Les façons dont un multimètre trompe | both meters, displays off |
| s1 | p2 `[[demo]]` | The same wave, two readings · La même onde, deux lectures | 1.999 V and 3.000 V; the TRUE RMS mark lit |
| s2 | p3 | The crest factor it can handle · Le facteur de crête admis | the crest-factor line lit; *this wave: 3.0* |
| s3 | p3 | Its bandwidth · Sa bande passante | the two accuracy lines lit; *nothing is stated above 1 kHz* |
| s4 | p4, p5 `[[ask]]` | Which do you trust, and why? · Auquel vous fiez-vous, et pourquoi ? | the whole figure, held through the checkpoint and the transition (p6) |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | the light moves to the next line, 0.6 s; steps that only hold have none | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: nothing.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 5 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | no | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the checkpoint fires at s4. Quoted verbatim in §1.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means the checkpoint is written.
- **7d. Teacher tip** (B20; ours):
  - EN: *The wave’s crest factor is exactly 3.0, this meter’s limit. Its harmonics go on past 1 kHz: with nothing above 1 kHz the reading would be about 2.92 V, not 3.00. Faster PWM loses more.*
  - FR: *Le facteur de crête de l’onde est exactement 3,0, la limite de ce multimètre. Ses harmoniques dépassent 1 kHz : sans rien au-dessus de 1 kHz, la lecture serait d’environ 2,92 V, pas 3,00. Une PWM plus rapide perd davantage.*
- **7e. Explore** (B11): none.

## 8. Faithfulness (the quality bar)

10 × √(0.1 × 0.9) = **3.000 V**; 10 × 1.1107 × 2 × 0.09 = **1.999 V** ✓. Crest factor of the AC part: 9/3 = **3.0**; 3,000 counts is under the 4,000 at which 3 is allowed ✓. Harmonics to 1 kHz only (the first 20 of 50 Hz): **2.915 V**.

**Sources (never on a surface)**: Fluke, *115C and 117C Users Manual*, PN 2538695, Rev. 1, 2/07: p. 7 and p. 22 note 1 (AC-coupled, true RMS), p. 20 Table 1 (accuracy), p. 22 note 1 (*“crest factor of ≤3 at 4000 counts, decreasing linearly to 1.5 at full scale”*), p. 23 (input impedance), p. 19 (6,000 counts); and *Fluke 117 Technical Data*, 2634028 D-EN-N Rev B, 10/2006, which agrees on all but the impedance (not given there). Both read on the maker's own domains, 2026-12-23. **Neither states a bandwidth**: the bandwidth stop therefore shows the band of the accuracy lines and says so.

- [x] **Simplification, and what the room is told**: ideal readings; a real pair differs within its accuracy lines.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U031's brief. No open finding.

## 9. Faults and non-ideal behaviour

None in the PLAN.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the Figure drawing `two-meters`: two unbranded front panels, a table, five steps | Figure | the Benches lane, from §3 | asked by crossing 2904 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Two rendered front panels and a table on one stage; a tour that lights a region; display digits set by the figure.

## 13. Stand-in for the lecture

The brief page's layout sketch (`p7`) as three stills, its figures replaced by §3's; it is a placeholder, below the realism gate, and is said to be a sketch. English only.

## 14. Findings for the owner

None open. F8 (more than twice the highest harmonic) applied; D5: our own drawings. The brief page’s illustrative table is replaced by the data sheet’s.

## 15. Acceptance: how we know it is built right

- No maker’s name, logo or trade dress on any surface.
- The displays read 1.999 and 3.000 V; the table is §3’s.
- The bandwidth stop says what is stated, and claims no bandwidth figure.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
