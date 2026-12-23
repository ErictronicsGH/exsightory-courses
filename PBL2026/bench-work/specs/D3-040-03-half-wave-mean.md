# D3-040-03: The integrated average

```yaml
id: D3-040-03-half-wave-mean
card: "The integrated average"
module: notes/Day03/040-true-rms/en.md
bench: Draw
library: "half-wave-mean (exists; reused unchanged)"
dimensions: 2D
stand_in: "none needed: the drawing exists"
optional_benches: []
real_thing: "half a cycle of a sine and its mean over that half cycle"
minutes: 1.8
card_minutes: 1.8
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D5)
learner_action: none
predictions: []
seeds: [S24 (harvest)]
key_variable: "the height of the rectangle of equal area"
time_scale: "none"
steps: 3
```

The approved picture is this card's sketch on `bench-work/previews/u031-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> The integrated average is the area under the curve divided by the interval it is taken over. An RC
> low-pass filter with an RC product much greater than the period of the input gives an output
> proportional to the time average of the input.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — the existing half-wave-mean drawing: half a sine, the area under it, and that area as a rectangle of
>          the same width whose height, 2/π of the peak (0.637), is the integrated average. Drive: step it as drawn;
>          pause on the rectangle.
>          Look for: an average that is an area divided by a time — what an RC filter with RC much longer than the
>          period settles to.
>          Status: ready (existing drawing half-wave-mean, reused unchanged).
> HARVEST  S24 — "On Day 2 we asked which 'average' — mean, median, mode — and then called RMS another one. Here is
>          one more: the area divided by the time. It is the average an RC filter computes, and it is the one inside
>          the meter on the next card."

- **Insight**: This average is an area divided by a time, and a slow RC filter works it out by itself.
- **Kind of knowledge**: *a picture built up*.
- **Why this bench, and why not a still**: the rectangle arrives with the hump’s own area, in front of the room.
- **Key variable**: the height of the rectangle of equal area.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.04 | 135 words ÷ 130 wpm |
| learner action: none | 0.00 | estimate, from the brief's module estimate |
| three steps | 0.75 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **1.8 / 1.8** | the picture stands for the whole card |

**Module check** (`targetMinutes: 40`): the Flow is 1,583 words, 12.2 min; the seven cards come to **37.2 min**, about 3 min more with the moves between them: **about 40 of 40 min, no slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The Draw Bench's drawing `half-wave-mean`, as it is**: its three steps *axis*, *half-cycle*, *mean*. Nothing is asked of it. The optional RC plot is left out (D3).

FR: the drawing’s own.

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 `axis` | p1 | Time runs to the right (the drawing’s own words) | the axis |
| s1 `half-cycle` | p2 | Half a cycle of a sine, and the area under it | the hump, filled |
| s2 `mean` | p3 | A rectangle of the same area over the same time: its height is the mean, two over pi of the peak | the rectangle, 0.637 of the peak; held to the end of the card |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | the drawing’s own; steps that only hold have none | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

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
| Steps | yes | the step's title | the 3 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | no | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: none on this card.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means s2 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *0.637 is the average of one hump, or of a full-wave rectified sine. Half-wave rectified, with the other half at zero, the average over the whole cycle is half that, 0.318.*
  - FR: *0,637 est la moyenne d’une bosse, ou d’une sinusoïde redressée double alternance. En simple alternance, l’autre moitié à zéro, la moyenne sur le cycle est la moitié, 0,318.*
- **7e. Explore** (B11): none.

## 8. Faithfulness (the quality bar)

(1/π)·∫₀^π sin x dx = 2/π = **0.6366** ✓. The drawing’s steps were read in the Benches lane’s compiled steps (`benches/draw/test/fixtures/compiled-steps.json`), 2026-12-23.

- [x] **Simplification, and what the room is told**: none.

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
| none: the drawing exists | Draw | the Benches lane | exists |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Nothing new.

## 13. Stand-in for the lecture

None needed: the drawing exists.

## 14. Findings for the owner

None open. F5 (the integrator’s condition) applied to the Flow; D3: reused unchanged.

## 15. Acceptance: how we know it is built right

- The three steps play as built, the last one held through p3.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
