# D2-050-06: Real systems are never ideal

```yaml
id: D2-050-06-never-ideal
card: "Real systems are never ideal"
module: notes/Day02/050-calibration-and-maths/en.md
bench: Draw
library: "departures: measurement-chain/every-stage with the course's own layer of empty pins"
dimensions: 2D
stand_in: "the same drawing as a still, the presenter's ink for the pins"
optional_benches: []
real_thing: "the course's measurement path, a real part at each stage"
minutes: 2.6
card_minutes: 2.6
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F12, D1–D3)
learner_action: "checkpoint"
predictions: []
seeds: [S10]
key_variable: "which stage a departure belongs to"
time_scale: "none (states, not a process in time)"
steps: 3
```

The approved picture is this card's sketch on `bench-work/previews/u023-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> The sensor, the amplifier, the reference and the ADC each depart from their nominal behaviour, so the
> theoretical relationship from quantity to code may not match what the real system does.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — the course path drawing, each departure the room names pinned to its stage as it is called
>          out. Status: needs Draw: path drawing (reuse)
> ASK      checkpoint (after the statement) — "Name one way the real part departs from nominal at each stage."
>          items: sensor | conditioning | ADC input | conversion | reference
>          depth: understand    practice: constructing explanations
> HARVEST  S10 — "Analog does not mean accurate, we said on Day 1. Digital does not either: every one of these
>          departures is already inside the code before the firmware sees it."

- **Insight**: every stage is already a little wrong before the firmware sees a code.
- **Kind of knowledge**: *an address for each fact*.
- **Why this bench, and why not a still**: the answers need a place to go; the path gives each one its address, as D2·060's table will.
- **Key variable**: which stage a departure belongs to.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 1.07 | 139 words ÷ 130 wpm |
| the checkpoint: the room calls out five, pinned as they come | 1.50 | estimate, by D2·030's and D2·040's figures |
| **Card total / of which on the bench** | **2.6 / 2.6** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 2,682 words, 20.6 min; the eleven cards come to **28.6 min** (card 3 has no bench). The brief page
said about 31, because it added time for changing benches. Reported, not trimmed.

## 3. The scene: what is on the bench

| Part (id) | What it is |
|---|---|
| `every-stage` | the library's drawing; sensor, conditioning, ADC input, conversion and reference at full ink, the rest a tone back |
| `pin-1` … `pin-5` | five empty pins in the clear space under each of those stages; the presenter writes what the room says |
| `examples` | shown at s2 only for a pin still empty: *tolerance, drift* · *offset, gain error* · *not yet settled* · *INL, DNL* · *tolerance, drift* |

FR: *tolérance, dérive · erreur de décalage, de gain · pas encore établi · INL, DNL · tolérance, dérive*. **Colour**: pins rose. **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 to p3 *"Real measurement systems are never perfectly ideal…"* | The path, as it is drawn in theory · Le chemin, tel que la théorie le dessine | the ten stages |
| s1 | p4 `[[ask]]`, `[[pause]]` | At each stage: one way the real part departs · À chaque étape : un écart de la vraie pièce | five empty pins |
| s2 | the checkpoint's close | Five departures, all inside the code already · Cinq écarts, tous déjà dans le code | five pins filled |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the pins drop in, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | empty pins take their example; held | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the drawing, *back*, *next*, the step's title |
| View (details) | everyone | the step list; zoom and pan (Study, Scope) |
| Edit (session only) | everyone; a student's own copy | a layer of their own over the drawing |
| Authoring | authors | the drawing's layers and steps |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 3 steps of §4a |
| The picture | yes | the part being named | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires after s1; the pins fill as items are ticked.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the last step is held to the end of the card.
- **7d. Teacher tip** (B20; ours):
  - EN: *Take any true answer: self-heating, bias current, cable resistance all count. If someone says "noise", ask at which stage it enters. Keep the filled drawing: D2·060 asks the same question with numbers.*
  - FR: *Acceptez toute réponse juste : auto-échauffement, courant de polarisation, résistance des câbles. Si l'on dit « le bruit », demandez à quelle étape il entre. Gardez le dessin : D2·060 repose la question avec des nombres.*
- **7e. Explore** (B11; ours): none (the pins are the work).

## 8. Faithfulness (the quality bar)

No number. The five examples are the Flow's own (sensor, amplifier, reference, ADC) plus D1·070's unsettled input for the ADC-input stage ✓.

**A1–A8**: A1 ✓ (above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U023's cross-reference check); A5 ✓ (no time axis); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F12 applied and
re-checked 2026-12-22); A8 ✓ (computed; nothing here needs a datasheet).

## 9. Faults and non-ideal behaviour

None injected; D2·060 does that.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): pins carry words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `departures`: `measurement-chain/every-stage` with the course's own layer of empty pins | `.benchdrawing` | the course, in Authoring | to make |
| Stills of every step, EN and FR | PNG | the course | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: the drawing and its clear space for pins (525's answer). **Would help**: a pin the presenter can type into on the wall; today, ink.

## 13. Stand-in for the lecture

The still and ink.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- Each of the checkpoint's five items has one pin.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
