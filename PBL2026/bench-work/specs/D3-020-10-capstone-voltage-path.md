# D3-020-10: Filtering prepares the signal for digitization

```yaml
id: D3-020-10-capstone-voltage-path
card: "Filtering prepares the signal for digitization"
module: notes/Day03/020-ac-conditioning-and-aliasing/en.md
bench: Draw
library: "capstone-voltage-path (Draw drawing, new; reused by D3·060)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p10`), live there with its controls"
optional_benches: []
real_thing: "the AC meter’s voltage path, 230 V mains to an ADC pin"
minutes: 4.4
card_minutes: 4.4
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D4)
learner_action: checkpoint
predictions: [s0]
seeds: []
key_variable: "the stage being added"
time_scale: "none (no motion)"
steps: 6
```

The approved picture is this card's sketch (`p10`) on `bench-work/previews/u029-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Filtering is not simply about making a signal look cleaner; it is part of preparing it for reliable
> digitization. The input amplitude must also stay within the ADC's specified range.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — the capstone's mains voltage path, stage by stage: ±325 V → voltage sensor (to ±1.0 V), across the
>          isolation boundary (Day 2 · 080) → bias to 1.65 V → anti-alias filter → buffer → ADC pin, with a small sketch of the waveform at each node. Drive: one stage per
>          checkpoint item, after the room has written its own.
>          Status: needs Draw: `capstone-voltage-path` (reused, with a current path added, in 060 "Conditioning both
>                  paths")
> ASK      checkpoint (after the statement) — "For the mains voltage path in the capstone: what do we bias, what do
>          we scale, what do we filter, and why?"
>          items: scale ±325 V to about ±1.0 V, to fit the range with headroom | bias to 1.65 V, so the waveform
>                 spans 0.65–2.65 V inside 0–3.3 V | low-pass before the ADC, so whatever would alias arrives
>                 below an LSB | buffer, so the sampling capacitor does not load the circuit in front of it (Day 1)
>          depth: create    practice: designing solutions

- **Insight**: Each stage of the path answers one problem the converter would otherwise have.
- **Kind of knowledge**: *a process through stages*.
- **Why this bench, and why not a still**: the room’s own list is answered one stage at a time, with the waveform changed by each.
- **Key variable**: the stage being added.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.88 | 245 words ÷ 130 wpm |
| the checkpoint: write, compare | 2.00 | estimate, from the brief's module estimate |
| moving through the steps | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.4 / 4.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 45`): the Flow is 2,503 words, 19.3 min; the ten cards come to **41.3 min**, about 3 min more with the moves between cards: **44.3 of 45 min, with no real slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The path**: *Mains voltage* ±325 V, 50 Hz → *Voltage sensor* ±1.0 V → *Bias* 0.65 to 2.65 V → *Anti-alias filter* → *Buffer* → *ADC*, the waveform sketched under each stage with 0 marked, and 3.3 V dashed from the bias on. The **isolation boundary** stands between the mains and what follows the sensor (D2·080). The mains sketch is not to the scale of the others, and the drawing says so. One line per stage: *Scale: ±325 V to about ±1.0 V, to fit the range with headroom.* *Bias: up by 1.65 V, so the whole waveform sits inside 0 to 3.3 V.* *Filter: so whatever would alias arrives below an LSB.* *Buffer: the sampling capacitor no longer loads the circuit in front of it.* FR: *tension du secteur, capteur de tension, polarisation, filtre anti-repliement, tampon, CAN, barrière d’isolement.* Keep the lower half free for D3·060’s current path.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 to p5, p6 `[[ask]]` | From the mains to the pin: what goes between? · Du secteur à la broche : que mettre entre les deux ? | the mains and the ADC, four blanks between |
| s1 | the checkpoint, *scale* | Scale: ±325 V to ±1.0 V · Mise à l’échelle : ±325 V à ±1,0 V | the voltage sensor and the isolation boundary |
| s2 | *bias* | Bias: up by 1.65 V · Polarisation : 1,65 V vers le haut | the bias; 3.3 V dashed |
| s3 | *low-pass* | Filter: before the samples are taken · Filtre : avant de prendre les échantillons | the filter; the fast ripple gone from the sketch |
| s4 | *buffer* | Buffer: nothing loads the path · Tampon : rien ne charge le circuit | the buffer, to the ADC; the path whole |
| s5 | p7 `[[transition]]` | How often is settled. Next: exactly when · La cadence est réglée. Ensuite : l’instant exact | the whole path, the ADC lit |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the stage and its waveform draw | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the stage and its waveform draw | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the stage and its waveform draw | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the stage and its waveform draw | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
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

- **7a. The PLAN's ASK**: It fires at s0; s1 to s4 answer it, one item each. It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's own explain or items, over the answer; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *The Flow asks what we bias before what we scale; take the answers in any order and place them in the path’s order. Nobody builds this on the mains: in the course it is a model (D2·080).*
  - FR: *Le texte demande ce que l’on polarise avant ce que l’on met à l’échelle ; prenez les réponses dans n’importe quel ordre et placez-les dans l’ordre du circuit. Personne ne construit ceci sur le secteur : dans le cours, c’est un modèle (D2·080).*
- **7e. Explore** (B11): none

## 8. Faithfulness (the quality bar)

230·√2 = 325.27 V ✓; ±1.0 V on 1.65 V: 0.65 to 2.65 V ✓. The filter’s item is a design goal: card 9’s order four at 2 kHz meets it for a 100 mV interferer at 7 or 9 kHz (0.8 and 0.3 LSB) ✓.

**Sources**: the sampling theorem and the Butterworth response are textbook results, recomputed here; the course’s converter (12 bits, 3.3 V, truncating, 0.806 mV per LSB) is `course-accuracy.md` §3. 

- [x] **Simplification, and what the room is told**: Blocks, not a schematic; the isolation boundary is the conceptual one of the project document (§9) and D2·080.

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
| one drawing, six stops, room left for the current path | capstone-voltage-path | the Benches lane, from §3 | asked by crossing 2892 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: steps, sketched curves and tags. **Asked**: one drawing that D3·060 can extend.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p10`), live there with its controls. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- No stage shows before the room has written its list.
- The boundary stands between the mains and the converter.
- No block is called *divider* or *RC*.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
