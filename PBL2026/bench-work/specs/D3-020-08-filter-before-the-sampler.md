# D3-020-08: The anti-alias filter goes before the ADC

```yaml
id: D3-020-08-filter-before-the-sampler
card: "The anti-alias filter goes before the ADC"
module: notes/Day03/020-ac-conditioning-and-aliasing/en.md
bench: Draw
library: "filter-before-the-sampler (Draw drawing, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p8`), live there with its controls"
optional_benches: []
real_thing: "a sampling chain at 10 kHz keeping a band up to 4 kHz"
minutes: 2.7
card_minutes: 2.7
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D4)
learner_action: none
predictions: []
seeds: [S11]
key_variable: "which side of the converter the filter stands on"
time_scale: "none (no motion)"
steps: 6
```

The approved picture is this card's sketch (`p8`) on `bench-work/previews/u029-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Aliasing must be prevented before the ADC: an analog low-pass filter reduces the components above the
> usable range of the sampling rate. Filters work well when the spectra of the signal and the
> interference do not overlap.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — Analog signal → anti-aliasing filter → ADC → digital signal, built left to right; then a ghost
>          "digital filter" box after the ADC, with the 3 kHz alias already inside the band it must keep (here up to 4 kHz,
>          sampling at 10 kHz), struck through. Under each block, the frequencies present there. Drive: one block per step, the struck-through box last.
>          Look for: the only place a component can be removed before it becomes an alias is in front of the sampler.
>          Status: needs Draw: `filter-before-the-sampler`
> HARVEST  S11 — "On Day 1 we listed five defences against interference, and I pinned one of them, filtering, to
>          when the signal reaches the converter on Day 3. Here it is — and here it has a job none of the others can
>          do: it has to act before the samples are taken."

- **Insight**: Before the sampler the interferer is still at 7 kHz and a filter can reach it; after it, it is at 3 kHz among the signal.
- **Kind of knowledge**: *a process through stages*.
- **Why this bench, and why not a still**: one interferer is followed from block to block, with the filter on either side.
- **Key variable**: which side of the converter the filter stands on.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.23 | 290 words ÷ 130 wpm |
| moving through the steps | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **2.7 / 2.7** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 45`): the Flow is 2,503 words, 19.3 min; the ten cards come to **41.3 min**, about 3 min more with the moves between cards: **44.3 of 45 min, with no real slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**Four blocks**, left to right: *Analog signal → Anti-alias filter → ADC → Digital signal*. Under each, the frequencies present there, 0 to 10 kHz: the band we keep shaded, 0 to 4 kHz; a signal at 1.5 kHz; an interferer at 7 kHz before the ADC and at 3 kHz after it; a dashed mark at 5 kHz. **Second state**: *Analog signal → ADC → Digital filter → Digital signal*, the digital filter struck through. Notes: *Sampling at 10 kHz; the band we keep runs to 4 kHz.* *Heights are illustrative.* FR: *signal analogique, filtre anti-repliement, CAN, signal numérique, filtre numérique, la bande que l’on garde, hauteurs indicatives.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | What arrives: the signal, and 7 kHz · Ce qui arrive : le signal, et 7 kHz | block 1 and its frequencies |
| s1 | p2 | A filter first: 7 kHz is reduced · D’abord un filtre : le 7 kHz est réduit | block 2; the 7 kHz small |
| s2 | p3 | Then the converter, then the data · Puis le convertisseur, puis les données | blocks 3 and 4; the small remainder now at 3 kHz |
| s3 | p4 | The band is kept, the rest reduced · La bande est gardée, le reste est réduit | the whole chain |
| s4 | p5 | After the converter it is too late · Après le convertisseur, il est trop tard | second state: 3 kHz at full height inside the band; the digital filter struck through |
| s5 | p6, p7, p8 | The filter comes first · Le filtre vient en premier | back to the first state, whole |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the block draws, the line shrinks | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the blocks draw in turn | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the filter moves behind the ADC, then the strike | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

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
- **Locked**: nothing beyond §7a.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the key reading of §3, where there is one | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: *None in the PLAN.*
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): nothing is asked; in Study, done means the last step was seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *“Reduced”, never “removed”: the next card asks how much is enough. S11 fits on s1. The band is 4 kHz here and 1 kHz on the next card, on purpose: with 1 kHz, a digital filter could still take 3 kHz out.*
  - FR: *« Réduit », jamais « supprimé » : la carte suivante demande combien suffit. S11 se place à s1. La bande est de 4 kHz ici et de 1 kHz sur la carte suivante, exprès : avec 1 kHz, un filtre numérique pourrait encore enlever le 3 kHz.*
- **7e. Explore** (B11): none

## 8. Faithfulness (the quality bar)

10 − 7 = 3 kHz, inside 0 to 4 ✓; f_s/2 = 5 kHz ✓. With a 4 kHz band the first frequency that folds into it is 6 kHz, so 7 kHz does ✓.

**Sources**: the sampling theorem and the Butterworth response are textbook results, recomputed here; the course’s converter (12 bits, 3.3 V, truncating, 0.806 mV per LSB) is `course-accuracy.md` §3. The infrared sentence (F11): a photodetector gives one current for all the wavelengths it absorbs, so they can only be separated optically, before it.

- [x] **Simplification, and what the room is told**: Heights are illustrative, and the drawing says so.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U029's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN*; the struck-through filter is the wrong design.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| one drawing, two states, six stops | filter-before-the-sampler | the Benches lane, from §3 | asked by crossing 2892 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: steps, tags and a strike, as in `circuit-ideas`.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p8`), live there with its controls. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- The 3 kHz stands inside the shaded band in the second state.
- The filter is never shown removing the 7 kHz completely.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
