# D3-040-02: Over a whole number of cycles

```yaml
id: D3-040-02-rms-window
card: "Over a whole number of cycles"
module: notes/Day03/040-true-rms/en.md
bench: Maths (Graph)
library: "rms-window (Maths work, new), then the Coding work `true-rms` of D3-040-01"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p2`), live there with its sliders"
optional_benches: [Coding]
real_thing: "the RMS of an ideal 1 V sine plus a DC offset over a window of W cycles starting at phase φ"
minutes: 6.5
card_minutes: 6.5
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D5)
learner_action: poe
predictions: [s0]
seeds: [S74 (planted)]
key_variable: "the window’s length in cycles (W)"
time_scale: "none"
steps: 7
```

The approved picture is this card's sketch on `bench-work/previews/u031-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The sum of squares is taken over a whole number of cycles of the waveform. The window the firmware
> averages over is part of the measurement, not a detail of the code.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — the RMS a firmware window reports, against the window's length W in cycles (0.5 → 3), for
>          v = b + A·sin(2π·t + φ):
>          sqrt(b² + 2bA·(cos φ − cos(2πW + φ))/(2πW) + A²·(½ − (sin(4πW + 2φ) − sin 2φ)/(8πW))),
>          with the true RMS, sqrt(b² + A²/2), dashed, and a shaded band: every reading the start of the window can
>          give. Sliders: start phase φ (0 → 360°), DC offset b (0 → 0.5 V);
>          A = 1 V. Drive: b = 0, markers at W = 1 and 1.5; drag φ around; then raise b to 0.3 V; then put a marker
>          at W = 1.25 and drag φ again.
>          Look for: with no offset the curve touches the true RMS at every half cycle (sin² repeats each half cycle),
>          so 1.5 cycles gives the same answer as 1; with b = 0.3 V, 1.5 cycles reads from 11 % low to 10 % high
>          depending on φ, and only whole cycles stay on the line. At 1.25 cycles even the clean sine reads 6.6 % low
>          to 6.2 % high. Then the same windows in the Coding Bench true-rms program (the Flow's "sandbox").
>          Status: needs Maths Bench: the graph `rms-window`; needs Coding Bench: true-rms (window length, start phase, DC offset)
> ASK      poe (before the statement) — "I compute the RMS of a clean sine over exactly one cycle, then over one and a
>          half. Will the second answer be higher, lower, or the same?"
>          options: higher | lower | the same | it depends on where the window starts      answer: the same
>          reveal: W = 1.5 on the graph for every φ; then b raised to 0.3 V, and the 1.5-cycle reading leaves the line
>                  while the 1-cycle reading stays
>          explain: the square of a clean sine repeats every half cycle, so any whole number of half cycles averages
>                   it exactly, but with a DC part or an even harmonic the square repeats only once per cycle — which is why the rule
>                   the firmware keeps is whole cycles.
>          depth: understand    practice: analysing data
> SEED     plants S74 — "To hold whole cycles, the firmware has to know how long a cycle is. Remember that when the
>          meter starts measuring frequency."

- **Insight**: The window is part of the measurement: only whole cycles read true whatever the signal carries and wherever the window starts.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the band shuts to a point at whole cycles and opens between them as the offset is raised.
- **Key variable**: the window’s length in cycles (W).

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.95 | 254 words ÷ 130 wpm |
| the prediction and its discussion | 2.00 | estimate, from the brief's module estimate |
| both windows in the program, then the graph’s settings | 2.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **6.5 / 6.5** | the picture stands for the whole card |

**Module check** (`targetMinutes: 40`): the Flow is 1,583 words, 12.2 min; the seven cards come to **37.2 min**, about 3 min more with the moves between them: **about 40 of 40 min, no slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**One graph, two sliders.**

- **Axes**: W from 0.5 to 3 cycles; 0.4 to 1.2 V.
- **Curve** (teal): the PLAN's formula, with A = 1 V. **Dashed** (lime): the true RMS, √(b² + ½).
- **Band** (teal, faint): the lowest and highest reading over every φ, at each W.
- **Markers**: W = 1, 1.25 and 1.5, each with its reading as a percentage of the true RMS and *from … to … as the start moves*.
- **Sliders**: *Where the window starts (φ)*, 0 to 360°, default 45°; *DC offset (b)*, 0 to 0.5 V, default 0, stops 0 and 0.3 V.
- **Then the program** of D3-040-01, *Samples in the window* 20 and 30.

FR: *début de la fenêtre (φ), décalage continu (b), longueur de la fenêtre en cycles, valeur efficace vraie.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 `[[ask]]`, p2 `[[pause]]` | One cycle, or one and a half: higher, lower, the same? · Un cycle, ou un et demi : plus haut, plus bas, pareil ? | the sine with the two windows marked; no reading |
| s1 | p3 `[[demo]]` | Both windows in the program · Les deux fenêtres dans le programme | `true-rms`: N = 20, then 30: 0.707 V both times |
| s2 | p4 `[[reveal]]` | The reading against the window’s length · La lecture selon la longueur de la fenêtre | b = 0: curve, dashed line, band |
| s3 | p5 | True at every half cycle · Vraie à chaque demi-cycle | markers at 1 and 1.5: 0.0 %; φ dragged: no change |
| s4 | p6 `[[demo]]` | A 0.3 V offset · Un décalage de 0,3 V | b runs to 0.3 V; the band opens at 1.5 |
| s5 | p7 | Only whole cycles hold · Seuls les cycles entiers tiennent | 1.5: −11.4 % to +10.3 %; 1: 0.0 %; then b = 0 and the marker at 1.25: −6.6 % to +6.2 % |
| s6 | p8 | 49.5 Hz in a 20 ms window · 49,5 Hz dans une fenêtre de 20 ms | 0.99 cycle marked; −0.5 % to +0.5 % on the clean sine |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | b or φ runs to its stop and the curve follows, 1 s; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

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
- **Locked**: the controls and every result while the question is open (s0).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the prediction fires at s0, before the statement; revealed by s1 to s3, then turned at s4. Quoted verbatim in §1.
- **7b. Prediction points on the bench**: s0, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means predicted and s5 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *“It depends on where the window starts” is the right answer to the next question, not this one: give it credit at the offset. A third harmonic behaves like the clean sine; a second one does not.*
  - FR: *« Cela dépend du début de la fenêtre » est la bonne réponse à la question suivante, pas à celle-ci : saluez-la au moment du décalage. Un harmonique 3 se comporte comme la sinusoïde pure ; un harmonique 2, non.*
- **7e. Explore** (B11): after s6: both sliders.

## 8. Faithfulness (the quality bar)

| W | b | lowest | highest |
|---|---|---|---|
| 1 | 0 or 0.3 V | 0.0 % | 0.0 % |
| 1.5 | 0 | 0.0 % | 0.0 % |
| 1.5 | 0.3 V | −11.45 % (φ = 180°) | +10.26 % (φ = 0) |
| 1.25 | 0 | −6.58 % (135°) | +6.18 % (45°) |
| 0.99 | 0 | −0.51 % | +0.50 % |

The formula agrees with a numerical integral to 11 digits. **The bench shows −11.4 %** (from −11.447) and +10.3 %; the Flow's *“about 11 % low to 10 % high”* ✓. The program: N = 20 and 30 → 0.707 V; with `OFFSET` 372 (0.2997 V), N = 20 → 0.768 V, N = 30 → 0.846 V (START 0) and 0.681 V (START 10) ✓.

- [x] **Simplification, and what the room is told**: the graph is a continuous window; the program’s is 20 samples per cycle. They agree to the digits shown.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U031's brief. No open finding.

## 9. Faults and non-ideal behaviour

None in the PLAN.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the graph work `rms-window`: curve, band, three markers, two sliders | Maths (Graph) | the Benches lane, from §3 | asked by crossing 2902, with 2901 for the program |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

A band between two authored curves that are a minimum and a maximum over a parameter (or a table of values); a reading as a percentage of another curve; two sliders with stops; one step list across a Maths work and a Coding work.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p2`), live there with its sliders. English only.

## 14. Findings for the owner

None open. F3 (up to about 7 %) and F4 (the square repeats) applied; D2: Maths Bench, with the band.

## 15. Acceptance: how we know it is built right

- With b = 0 the band closes at every half cycle; with b > 0 only at whole cycles.
- The readings are those of §8.
- No reading is on the stage before the prediction is in.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
