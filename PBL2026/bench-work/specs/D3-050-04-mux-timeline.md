# D3-050-04: One converter, many inputs, at different times

```yaml
id: D3-050-04-mux-timeline
card: "One converter, many inputs, at different times"
module: notes/Day03/050-power/en.md
bench: Figure
library: "mux-timeline (Figure, new; in the look of the Animation scene `adc-sampler`, four channels)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p4`), live there; a layout sketch, said to be one"
optional_benches: [Animation]
real_thing: "one multiplexed converter making 10,000 conversions a second over four inputs"
minutes: 4.8
card_minutes: 4.8
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F12, D1–D5)
learner_action: numeric
predictions: [s2]
seeds: []
key_variable: "the slot being converted"
time_scale: "stated on the stage: each slot is 100 µs; the walk is not in real time"
steps: 5
```

The approved picture is this card's sketch on `bench-work/previews/u032-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> A four-channel multiplexed ADC is one conversion system connected to four inputs at different times,
> not four ADCs converting simultaneously. Its conversions are shared between the channels.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Figure — Day 1's four sensors → MUX → one sample-and-hold → ADC, in that scene's look, with a timeline under it:
>          conversions 1, 2, 3, 4, 1, 2, … each 100 µs long. Drive: spotlight the single ADC, then walk the timeline.
>          Status: needs Figure: `mux-timeline` (the MUX with a timeline row of eight 100 µs slots, stepped)
> ASK      numeric (after the statement) — "An ADC performs 10,000 conversions per second and shares them equally
>          over four inputs. How many samples per second does each sensor get?"
>          answer: 2,500 samples/s (exact)
>          reveal: the timeline: each input comes round every fourth slot, every 400 µs
>          explain: one conversion engine divides its 10,000 conversions a second among four inputs, so each gets a
>                   quarter, and each input's sample sits 100 µs from its neighbour's.
>          depth: use    practice: computational thinking

- **Insight**: One converter shares its time: each input comes round every fourth slot, and its neighbour is always one slot away.
- **Kind of knowledge**: *a process through stages*.
- **Why this bench, and why not a still**: the slots fill one at a time as the switch moves, so sharing is seen to be taking turns.
- **Key variable**: the slot being converted.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.83 | 238 words ÷ 130 wpm |
| the numeric and its tally | 2.00 | estimate, from the brief's module estimate |
| the walk through the slots | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.8 / 4.8** | the picture stands for the whole card |

**Module check** (`targetMinutes: 45`): the Flow is 1,920 words, 14.8 min; the six cards come to **40.6 min**, about 3 min more with the moves between them: **about 44 of 45 min, little slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**Above, the signal path; below, the converter's time.**

- **Path**: *Sensor 1* to *Sensor 4* → *MUX: one switch* → *one sample-and-hold* → *one converter*, in the look of D1·070's four-channel scene, so that the room recognises it. The switch's arm and its input take the sensor's colour.
- **Timeline**: eight slots of 100 µs, *The converter's time: 10,000 conversions a second*; a slot fills with its sensor's name as it is converted. Ticks 0 to 800 µs.
- **Bracket**, at the answer only: *Sensor 1 again after 400 µs: 2,500 samples a second*.
- Day 1's scene converted one input every 2 µs; this one takes 100 µs. The timeline's own scale says so.

FR: *capteur, multiplexeur : un seul commutateur, un seul échantillonneur-bloqueur, un seul convertisseur, le temps du convertisseur.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | Were they taken together? · Ont-ils été pris ensemble ? | the path, nothing converted; the timeline empty |
| s1 | p2 to p6 | One at a time · Un à la fois | the arm visits sensors 1 to 4; four slots fill; **no tick numbers** |
| s2 | p7, p8 `[[ask]]`, p9 `[[pause]]` | How many samples for each sensor? · Combien d’échantillons par capteur ? | held on four slots; *10,000 conversions a second*; no bracket |
| s3 | p10 `[[reveal]]`, p11 | Every fourth slot: 2,500 · Un créneau sur quatre : 2 500 | eight slots, the ticks, the bracket: 400 µs, **2,500 samples/s** |
| s4 | p12 | As the software sets it · Selon la configuration logicielle | held; *equal turns: an idealised arrangement* |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | the arm moves and a slot fills, 0.5 s each; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, pictures of several parts stacked; Back and Next at 44 px.
- **Locked**: the controls and every result while the question is open (s2).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 5 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | no | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the numeric fires at s2 and is revealed by s3. Quoted verbatim in §1.
- **7b. Prediction points on the bench**: s2, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means the numeric answered and s3 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *Put a finger on two neighbouring slots before you move on: “voltage here, current here”. The 100 µs between them is the next card.*
  - FR: *Montrez deux créneaux voisins avant de continuer : « la tension ici, le courant là ». Les 100 µs qui les séparent sont le sujet de la carte suivante.*
- **7e. Explore** (B11): none.

## 8. Faithfulness (the quality bar)

10,000 ÷ 4 = **2,500 samples/s** each; one conversion every 100 µs; the same input after 4 × 100 = **400 µs** ✓. Neighbouring inputs are 100 µs apart ✓, the number card 5 uses.

- [x] **Simplification, and what the room is told**: equal turns, no time lost between conversions; blocks, not a schematic.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U032's brief. No open finding.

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
| the figure `mux-timeline`: the path and eight slots, five steps | Figure | the Benches lane, from §3 | asked by crossing 2909 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

A figure whose parts light by step and fill one after another; or the same made as a still per step.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p4`), live there; a layout sketch, said to be one. English only.

## 14. Findings for the owner

None open. D3: a Figure in Day 1's look, at this card's 100 µs.

## 15. Acceptance: how we know it is built right

- The ticks and the bracket are away until the numeric is in.
- The path is recognisably D1·070's.
- Each slot is 100 µs wide, to scale.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
