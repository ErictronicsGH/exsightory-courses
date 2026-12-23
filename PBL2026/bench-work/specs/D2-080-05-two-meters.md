# D2-080-05: Two meters at the distribution panel

```yaml
id: D2-080-05-two-meters
card: "Two meters at the distribution panel"
module: notes/Day02/080-isolation-and-safety/en.md
bench: Figure
library: "cat-locations (a Figure of our own SVG)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p5`)"
optional_benches: []
real_thing: "a low-voltage installation from the service entrance to a socket, and the input labels of two handheld meters"
minutes: 6.1
card_minutes: 6.1
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D4)
learner_action: "poe, numeric"
predictions: []
seeds: [S14, S56]
key_variable: "the source impedance behind the same 6 kV"
time_scale: "none (states)"
steps: 7
```

The approved picture is this card's sketch (`p5`) on `bench-work/previews/u026-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The voltage printed on a meter is not the whole of its rating. A CAT II 1000 V meter is more dangerous
> at a distribution panel than a CAT III 600 V one.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Figure — an installation drawn as CAT IV (origin of supply, service entrance), CAT III (distribution
>          panel, fixed wiring), CAT II (loads plugged into socket outlets); two realistic, unbranded meter labels
>          (CAT II 1000 V, CAT III 600 V); then the transient-withstand table as commonly tabulated from
>          the IEC 61010 standards (CAT II 1000 V and CAT III 600 V both 6 kV peak; test source 12 Ω and 2 Ω). Drive: tour
>          IV → III → II, then the labels, then the table row. Look for: the same 6 kV on both lines, and the
>          source impedance that differs.
>          Status: needs asset: CAT locations Figure and two unbranded meter labels (ours to draw), the transient table
>                  — every value confirmed against the current IEC 61010 (measuring circuits: part 2-030) or the meter makers' published
>                  tables before the build
> ASK      poe (before the statement) — "At a distribution panel: a CAT II 1000 V meter, or a CAT III 600 V
>          meter. Which do you use?"
>          options: CAT II 1000 V | CAT III 600 V | Either: both are well above 230 V | Neither
>          answer: CAT III 600 V
>          reveal: the panel lit as CAT III; the table row
>          explain: The category says where on the installation a meter may be used, and at a distribution panel
>          transients arrive from a much lower source impedance, so the same impulse drives far more current
>          into the meter.
>          depth: understand    practice: arguing from evidence
> ASK      numeric (after the reveal) — "A 6 kV transient from a 12 Ω source, and the same from a 2 Ω source.
>          What peak current does the 2 Ω source deliver into a short, in amps?"
>          answer: 3000 A ± 50 A
>          explain: 6000 / 2 = 3000 A against 6000 / 12 = 500 A: six times the current, from the same voltage.
>          depth: use    practice: computational thinking
> HARVEST  S14 — "High in, low out, from Day 1: every source has an output impedance. Here it decides whether a
>          transient is a click or an explosion in your hand."
> HARVEST  S56 — "The peak, not the RMS, is what the insulation must survive, we said. A transient is a peak that
>          was never in the waveform, and the category tells you how hard it can push."

- **Insight**: the category says how hard the installation can push, and the same 6 kV pushes six times harder at the panel.
- **Kind of knowledge**: *a spatial structure, then a comparison*.
- **Why this bench, and why not a still**: a figure toured in the order the Flow speaks; nothing needs to move.
- **Key variable**: the source impedance behind the same 6 kV.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.11 | 274 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 1.50 | estimate, from the brief's module estimate |
| the numeric | 1.50 | estimate, from the brief's module estimate |
| the places, the labels and the test | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **6.1 / 6.1** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,395 words, 10.7 min; the six cards come to **27.2 min** (card 6, deferred, counted at 7.1), about 2 min more
with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**One SVG, three parts.** (1) **The installation**, a cutaway house from the street to a socket: service entrance and utility meter (CAT IV), distribution panel and fixed wiring (CAT III), an appliance on a socket (CAT II). (2) **Two meters' input jacks**,
drawn realistically and unbranded, each with its printed label: *CAT II 1000 V*, *CAT III 600 V*. (3) **The test**, two bars on one scale.

| Label | Test voltage | Source impedance | Most current into a short |
|---|---|---|---|
| CAT II 1000 V | 6,000 V | 12 Ω | 500 A |
| CAT III 600 V | 6,000 V | 2 Ω | 3,000 A |

**On the stage, with the test**: *Values as commonly tabulated from the IEC 61010 standards. Check the current standard and your meter's manual.* · *Valeurs couramment tabulées d'après les normes CEI 61010. Vérifiez la norme en vigueur et le manuel de votre appareil.*
FR: *origine de l'installation, tableau de distribution, installation fixe, appareil branché sur une prise.* **Framing**: whole, with a zoom on the panel, the labels and the test.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 `[[ask]]`, `[[pause]]` | At the panel: which meter? · Au tableau : quel multimètre ? | the panel and the two labels; no category named on the house |
| s1 | p2 `[[reveal]]` | CAT III 600 V, though its voltage is lower · CAT III 600 V, malgré une tension plus basse | the CAT III label marked, the panel lit |
| s2 | p3 *"CAT IV is the origin…"* | CAT IV: the origin of the supply · CAT IV : l'origine de l'installation | the service entrance and utility meter |
| s3 | p3 *"CAT III is the distribution panel…"* | CAT III: the panel and the fixed wiring · CAT III : le tableau et l'installation fixe | the panel |
| s4 | p3 *"CAT II is equipment plugged into a socket"*, p4 | CAT II: what is plugged into a socket · CAT II : ce qui est branché sur une prise | the appliance |
| s5 | p5 `[[demo]]` *"…both tested with a 6 kV impulse"* | The same 6 kV, through 12 Ω and through 2 Ω · Les mêmes 6 kV, à travers 12 Ω et à travers 2 Ω | 6,000 V; 12 Ω; 2 Ω; no current yet |
| s6 | the numeric; p5 *"Six thousand volts through 12 Ω…"*, p6 | Six times the current · Six fois plus de courant | 500 A; 3,000 A |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none, a change of tone | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | none, a tour stop | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | none, a tour stop | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | none, a tour stop | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | the two bars grow together, linked, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s6 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; Symbols IEC \| US (IEC) where a circuit is drawn; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the library's `params`, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the most current into a short | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: both verbatim in §1. The poe fires at s0, before any category is named; s1 is its reveal. The numeric fires at s5, before the two currents show, although the PLAN places it only *after the reveal*; s6 is its reveal.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): each PLAN explain, over its held picture; in Study, done means both answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Where the socket itself falls depends on what you measure: on the fixed wiring behind it, CAT III; on the appliance plugged into it, CAT II. The meter is not a short: 3,000 A is what the source could push if the meter's input failed.*
  - FR: *La prise elle-même dépend de ce que l'on mesure : l'installation fixe derrière elle, CAT III ; l'appareil branché dessus, CAT II. Le multimètre n'est pas un court-circuit : 3 000 A, c'est ce que la source pourrait débiter si son entrée cédait.*
- **7e. Explore** (B11): the three places and the test, by click, after the walk.

## 8. Faithfulness (the quality bar)

6,000/12 = **500 A**; 6,000/2 = **3,000 A**; ratio 6 ✓.

**Sources**: 6 kV with 12 Ω (CAT II 1000 V) and 6 kV with 2 Ω (CAT III 600 V): Wikipedia, *Measurement category*, and Fluke's safety pages. The places: Fluke, Hioki and Wikipedia agree on the panel (CAT III), the electricity meter (CAT IV) and plugged-in appliances
(CAT II). **The standard's table was not read** (IEC 61010-2-030 covers measuring circuits): the owner checks it before delivery, as the Flow and the PLAN say.

- [x] Both bars share one linear scale. The jacks and labels carry no maker's name.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the course's models: 230 V, as in D2·070; the converter's 1 µs window where it is named); A3 ✓; A4 ✓ (U026's cross-reference
check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F9 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

None injected. No arc or injury is drawn.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): each category carries its name; the bars carry their values. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s6.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `cat-locations`: the installation, the two unbranded jack panels, the test | SVG, EN and FR words as Figure labels | the Benches lane, from §3 (the owner chose our own drawing, D3) | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: a figure with a `tour`, a `zoom` per stop, labels `{en, fr}` and `reveal: on-tour`. **Nothing new is needed** of the bench; the drawing is.

Asked of Benches by crossing 2878 (2026-12-23).

## 13. Stand-in for the lecture

The still of each step from the brief page. The brief page has plain boxes instead of the house and the jacks, so it carries the argument but not the realism.

## 14. Findings for the owner

None open. As in D2·040 (owner, 2026-12-22: *"Leave them out"*), steps without a cue in the Flow are not given one; the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No category is named on the house at s0.
- The two currents are hidden until the numeric is answered.
- The note to check the standard is on every step that shows a test value.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
