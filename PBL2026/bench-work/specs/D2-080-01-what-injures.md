# D2-080-01: What actually injures?

```yaml
id: D2-080-01-what-injures
card: "What actually injures?"
module: notes/Day02/080-isolation-and-safety/en.md
bench: Maths (Graph)
library: "body-current (Maths work)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p1`)"
optional_benches: []
real_thing: "Ohm's law for a current path through the body, with illustrative resistances"
minutes: 4.9
card_minutes: 4.9
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F9, D1–D4)
learner_action: "poll"
predictions: []
seeds: []
key_variable: "the resistance of the path, then the voltage"
time_scale: "none (states)"
steps: 6
```

The approved picture is this card's sketch (`p1`) on `bench-work/previews/u026-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> What a shock does depends on the current, its path through the body and how long it lasts, not on
> voltage alone.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — body current = V / R_path, four fixed cases on one logarithmic current scale, and beside it
>          two paths through the body (hand to hand, hand to foot). Worked examples, stated as illustrative: 12 V
>          across roughly 100 kΩ of dry skin → 0.12 mA; 12 V across roughly 1 kΩ, wet hands and good contact →
>          12 mA; 230 V across roughly 1 kΩ → 230 mA; 230 V across dry skin that has broken down, 1,350 Ω → about
>          170 mA. Never 230 V with 100 kΩ: the skin does not hold. Drive: same voltage, the path from dry to wet;
>          same path, the voltage from 12 V to 230 V; then dry skin at 230 V.
>          Look for: the current changing 100 times from the path alone, 19 from the voltage alone, nearly 2,000
>          together.
>          Status: needs Maths Bench: the four cases with the body paths; no physiological threshold on the wall
>                  until it is taken from IEC 60479-1 and cited, never from memory
> ASK      poll (before the statement) — "Which is dangerous: high voltage, or high current?"
>          options: High voltage | High current | Both | Neither on its own
>          explain: The room argues it first; the scene then shows that voltage decides how hard a path is
>          pushed and the path's resistance decides the current, and that at mains voltage the skin's resistance
>          falls too.
>          depth: understand    practice: arguing from evidence
> ANALOGY  A car battery: twelve volts that can push a few hundred amps into a starter motor and almost nothing
>          through dry hands, because the hands are a high-resistance path. It breaks the moment the path
>          changes: a ring or a spanner across the terminals is a low-resistance path, and the same battery
>          burns.

- **Insight**: the same 12 V is unfelt or not depending on the path, and at mains voltage dry skin is no protection.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the four cases arrive one at a time on one scale, so the room sees which change moved the current and by how much.
- **Key variable**: the resistance of the path, then the voltage.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.43 | 316 words ÷ 130 wpm |
| the poll: argue, vote | 1.50 | estimate, from the brief's module estimate |
| the four cases, one at a time | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.9 / 4.9** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,395 words, 10.7 min; the six cards come to **27.2 min** (card 6, deferred, counted at 7.1), about 2 min more
with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**Left**: two standing figures, plain and unsexed, front view, each with one dashed path: *hand to hand*, *hand to foot*. Both cross the chest, and the drawing says so. **Right**: the voltage, the path's resistance in words and ohms, and
one bar on a **logarithmic** current axis, 0.1 to 1000 mA, with the current written large.

| Case | V | path | current |
|---|---|---|---|
| A | 12 V | 100 kΩ, dry skin | 0.12 mA |
| B | 12 V | 1 kΩ, wet, good contact | 12 mA |
| C | 230 V | 1 kΩ, wet, good contact | 230 mA |
| D | 230 V | 1,350 Ω, dry skin, hand to hand | 170 mA |

**On the stage, always**: *Illustration only. Never a safe limit.* · *Illustration seulement. Jamais une limite de sécurité.* **Not on the stage**: any threshold, zone or danger line (none until IEC 60479-1 is read); 230 V with 100 kΩ, which would show a
harmless-looking 2.3 mA. There is therefore no free dial (D1). FR: *main à main, main à pied, peau sèche, mouillé, bon contact.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1, p2 `[[ask]]`, `[[pause]]` | High voltage, or high current? · Haute tension, ou courant fort ? | the two figures; no path, no value |
| s1 | p3 *"Here is the honest answer…"* | The current, and the path it takes · Le courant, et le chemin qu'il prend | the two paths, both across the chest |
| s2 | p4 `[[demo]]` *"Keep the voltage and change the path…"*, p5 *"Twelve volts…"* | Same 12 V, another path: 100 times the current · Les mêmes 12 V, un autre chemin : 100 fois le courant | A 0.12 mA; B 12 mA |
| s3 | p5 *"230 V across roughly 1 kΩ…"* | Same path, 230 V: 19 times more · Même chemin, 230 V : 19 fois plus | C 230 mA |
| s4 | p5 *"And do not count on dry skin at mains voltage…"* | At mains voltage, dry skin breaks down · À la tension du secteur, la peau sèche ne tient pas | D 1,350 Ω, 170 mA |
| s5 | p6 *"A car battery…"*, p7 | What path can current take, and through what? · Quel chemin le courant peut-il prendre, et à travers quoi ? | the four cases as four bars, held |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the two paths draw in together, linked, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the bar grows from A to B, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the bar grows from B to C, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the words of the path change; the bar settles at D, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the four bars stand together, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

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
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the current | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0, before any path or value shows (B9). It has no single marked answer; p3 answers it in words.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Do not name a safe current or a safe voltage, even if asked: point to IEC 60479-1. The burn from a ring across a battery is heat in the metal, not a shock.*
  - FR: *Ne donnez ni courant ni tension « sans danger », même si on le demande : renvoyez à la CEI 60479-1. La brûlure d'une bague sur une batterie vient du métal chauffé, pas d'un choc électrique.*
- **7e. Explore** (B11): none: a free dial would show 230 V on 100 kΩ.

## 8. Faithfulness (the quality bar)

12/100,000 = **0.12 mA**; 12/1,000 = **12 mA**; 230/1,000 = **230 mA**; 230/1,350 = **170.4 mA** ✓. Path alone 100 ×; voltage alone 230/12 = 19.2 ×; both 1,917 × ✓.

**Sources**: 1,350 Ω is the median total body impedance at 220 V, hand to hand, dry, large contact, 50 Hz, as Wikipedia's *Electrical injury* quotes the IEC table (3,250 Ω at 25 V, which is why the skin "breaks down"); the same article gives
fibrillation from about 30 mA through the chest for longer than one second. **IEC 60479-1 itself was not read**: the owner checks it before delivery. 100 kΩ and 1 kΩ are the owner's illustrative figures and are labelled so.

- [x] The axis is logarithmic and says so; every bar's length is computed from its own V and R.

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the course's models: 230 V, as in D2·070; the converter's 1 µs window where it is named); A3 ✓; A4 ✓ (U026's cross-reference
check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F9 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

None injected. The non-ideal effect that matters, the skin's resistance falling with voltage, is case D.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): the bar carries its value and the path its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s5.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `body-current`: the four cases and the two body figures | a Maths work | the Benches lane, from §3 and §4 | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: a graph with steps, `stage` and `say`. **New here**: a bar on a logarithmic axis between fixed cases, and a drawing (the two figures) beside the graph. If the Maths Bench cannot carry the figures, Benches says which bench should.

Asked of Benches by crossing 2877 (2026-12-23).

## 13. Stand-in for the lecture

The still of each step from the brief page. Nothing is computed live, so little is lost.

## 14. Findings for the owner

None open. As in D2·040 (owner, 2026-12-22: *"Leave them out"*), steps without a cue in the Flow are not given one; the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No current, resistance or path shows at s0.
- No threshold, zone or danger line anywhere; 230 V never appears with 100 kΩ.
- *Illustration only. Never a safe limit.* is on every step that shows a current.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
