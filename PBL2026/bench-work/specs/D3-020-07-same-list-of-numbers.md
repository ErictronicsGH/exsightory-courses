# D3-020-07: Once aliased, no software can tell

```yaml
id: D3-020-07-same-list-of-numbers
card: "Once aliased, no software can tell"
module: notes/Day03/020-ac-conditioning-and-aliasing/en.md
bench: Maths (Graph), then Draw
library: "sampling-a-sine (as card 3), its two-signal steps, then frequency-folding (Draw, exists)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p7`, `p7b`), live there with its controls"
optional_benches: []
real_thing: "a 3 kHz and a 7 kHz cosine sampled at 10 kHz"
minutes: 4.4
card_minutes: 4.4
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D4)
learner_action: poe
predictions: [s1]
seeds: [S71]
key_variable: "whether the two signals are shown or hidden"
time_scale: "slowed: 1 ms across the stage"
steps: 6
```

The approved picture is this card's sketch (`p7`, `p7b`) on `bench-work/previews/u029-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> A 7 kHz component sampled at 10 kHz appears as 3 kHz, and looks like a perfectly legitimate signal.
> From the samples alone we cannot tell whether it came from a real 3 kHz signal or an aliased 7 kHz one.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — two cosines, a real 3 kHz and an unwanted 7 kHz, each with its staircase at fs = 10 kHz (cosines,
>          not sines: sin(2π·7k·n/10k) = −sin(2π·3k·n/10k), so sines give mirror-image staircases and cosines
>          identical ones). Drive: the 3 kHz with its staircase; then the 7 kHz with its staircase; then hide both
>          continuous curves, leaving the two staircases. Then Draw — the folding diagram: a frequency axis 0 → 2·fs
>          drawn flat, then folded like paper at fs/2 = 5 kHz and again at fs, so 7 kHz lands on 3 kHz (and 13 kHz
>          with it).
>          Look for: with the curves hidden, the two staircases are the same list of numbers.
>          Status: needs Maths Bench: the graph `sampling-a-sine`, its two-signal steps; Draw's `frequency-folding` exists
> ASK      poe (before the statement) — "An unwanted 7 kHz component gets in, and we sample at 10 kHz. What does the
>          digital data contain?"
>          options: a 7 kHz component | a 3 kHz component | a 17 kHz component | nothing — it is above Nyquist and the
>                   ADC ignores it      answer: a 3 kHz component
>          reveal: the two staircases, then the fold putting 7 kHz on 3 kHz
>          explain: 7 kHz is 3 kHz below the 10 kHz sample rate, so its samples match those of a 3 kHz signal, and
>                   after sampling nothing records which of the two was there.
>          depth: use    practice: arguing from evidence
> SEED     plants S71 — "Nothing about it looks wrong: a stable, clean, entirely fictitious number. Keep that
>          sentence — later today a meter will show you one."
> FAULT    a frequency reading that is steady and wrong; the diagnostic is to change the sample rate — a real
>          component stays put, an alias moves (wrap-up F4).

- **Insight**: The two signals leave the same list of numbers, so nothing done to the list can say which one was there.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: the curves are taken away and what remains is identical, digit for digit.
- **Key variable**: whether the two signals are shown or hidden.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.36 | 177 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 2.00 | estimate, from the brief's module estimate |
| moving through the steps | 1.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.4 / 4.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 45`): the Flow is 2,503 words, 19.3 min; the ten cards come to **41.3 min**, about 3 min more with the moves between cards: **44.3 of 45 min, with no real slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**Two graphs, one above the other**, 1 ms: *cos(2π·3·t)* and *cos(2π·7·t)*, each with its staircase at 10 kHz, and beside each its ten samples: 1.000, −0.309, −0.809, 0.809, 0.309, −1.000, 0.309, 0.809, −0.809, −0.309. Then Draw’s **`frequency-folding`** as built: its three tones stand at 0.3, 0.7 and 1.3 f_s, which at 10 kHz are 3, 7 and 13 kHz. FR: *un vrai signal de 3 kHz, un signal parasite de 7 kHz, les échantillons.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 | At 10 kHz the limit is 5 kHz · À 10 kHz, la limite est 5 kHz | the 7 kHz signal alone; no samples |
| s1 | p2 `[[ask]]`, p3 `[[pause]]` | What does the digital data contain? · Que contiennent les données numériques ? | as s0 |
| s2 | p4 `[[reveal]]`, p5 | Sampled, it shows 3 kHz · Échantillonné, il montre 3 kHz | its samples and staircase; 10 − 7 = 3 |
| s3 | p6, p7 | A real 3 kHz beside it · Un vrai 3 kHz à côté | the 3 kHz signal with its samples and staircase |
| s4 | p8 `[[demo]]` | Hide the signals: one list of numbers · Cachez les signaux : une seule liste de nombres | both curves gone; two identical staircases and lists |
| s5 | p9 | Folded: 3, 7 and 13 kHz land together · Replié : 3, 7 et 13 kHz tombent ensemble | `frequency-folding`, by its own five stops |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the samples arrive in turn, 1.5 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the second graph arrives | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the curves fade, 0.8 s | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | Draw’s own | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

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
- **Locked**: the sliders, until the prediction is in (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the key reading of §3, where there is one | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: It fires at s1; s2 to s5 are its reveal. It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's own explain or items, over the answer; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Cosines, so that the lists match digit for digit; with sines the 7 kHz list is the 3 kHz list with its signs turned over, which hides nothing either. To catch an alias on a real bench, change the sampling rate: a real component stays, an alias moves. At 12 kHz this one goes to 5.*
  - FR: *Des cosinus, pour que les listes soient identiques chiffre pour chiffre ; avec des sinus, la liste de 7 kHz est celle de 3 kHz aux signes inversés, ce qui ne trahit rien non plus. Pour démasquer un repliement, changez la cadence : une composante réelle reste, un repliement se déplace. À 12 kHz, celui-ci passe à 5.*
- **7e. Explore** (B11): show or hide the signals

## 8. Faithfulness (the quality bar)

cos(2π·0.7n) = cos(2π·0.3n), checked to 10⁻¹³ over 50 samples ✓; 13 − 10 = 3 ✓; 12 − 7 = 5 ✓. The drawing’s tones read off its file: x = 380, 620, 980 on an axis with 0 at 200 and f_s at 800, so 0.3, 0.7, 1.3 ✓.

**Sources**: the sampling theorem and the Butterworth response are textbook results, recomputed here; the course’s converter (12 bits, 3.3 V, truncating, 0.806 mV per LSB) is `course-accuracy.md` §3. 

- [x] **Simplification, and what the room is told**: Equal amplitudes and phases, chosen so that the lists match exactly.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U029's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

The PLAN’s FAULT (verbatim in §1) is the teacher tip; it returns in the wrap-up.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step, and of the step that asks.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| step set of `sampling-a-sine`, with the two lists | sampling-a-sine | the Benches lane, from §3 | asked by crossing 2889 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: `frequency-folding`, unchanged. **Asked**: an authored or computed list of samples beside each graph; hiding a curve and keeping its samples.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p7`, `p7b`), live there with its controls. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- No 3 kHz shows before s2.
- The two lists agree to the last digit.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
