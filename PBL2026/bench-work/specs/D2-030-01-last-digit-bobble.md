```yaml
id: D2-030-01-last-digit-bobble
card: "The last digit will not stand still"
module: notes/Day02/030-noise/en.md
bench: Coding                     # the PLAN's bench; the owner's D1 (2026-12-22): one codebook work serves cards 1, 2 and 5
library: "noise-bobble (a Coding Bench work, `noise-bobble.codebook`, format 1): three parts, each a section of the one work: `bobble` (this card), `threshold` (card 2, spec D2-030-02) and `rss` (card 5, specified by its own spec, not here). This card's part is one program, `bobble-run` (Python, profile python-p3@1): a modelled 12-bit truncating converter reading a steady input with seeded Gaussian noise, 1,000 samples, the picture of §3 drawn from its samples, and two sliders (`level`, `sigma`)"
dimensions: 2D
stand_in: "until the bench draws a picture: the same program as text on today's Coding Bench (one cell per drive state, its histogram printed as text, the recorded run in Preview); until the bench is released at all: stills of the approved sketch (`bench-work/previews/u021-preview.html`, card 1) on a Figure block (§13)"
optional_benches: []
real_thing: "the 12-bit successive-approximation converter of a microcontroller on a 3.3 V reference (the course's model: truncating, one step 805.66 µV), read 1,000 times a second by firmware while its input is held steady"
minutes: 1.9                      # on the bench: the first look, the reveal's six steps, and p5–p6 held (§2)
card_minutes: 3.1                 # the whole card, the poe included (§2)
status: spec-ready                # owner 2026-12-22: every recommended option (§14); the build is asked of Benches by crossing
learner_action: poe               # the PLAN's ASK, before the statement; the bench's first look comes before it (§7a)
predictions: []                   # the ASK is the PLAN's; no prediction point is added on the bench
seeds: [S7 (harvest)]             # planted by D1·020; the harvest has no line in the Flow yet (F-c1-4)
key_variable: "where the steady input sits between two code edges, against how wide the noise is: the distance to the nearest edge measured in σ"
time_scale: "slowed 250 ×: 4 samples a second on the stage, 1,000 a second on the board; the first 16 samples of each state are played, then the rest of the second lands whole"
steps: 8                          # s0 (meet the parts), s1 (the first look), s2–s7 (the reveal: the PLAN's Drive)
```

**Written 2026-12-22 (U021)** after the owner's choices on the U021 brief (*"Apply all recommended"*): F1–F10 applied to
`en.md` (F2 and F3 are this card's: the truncating converter kept, the inputs moved up half a step, *"four codes carry most
of it, six show"*), and **D1**: *"Coding Bench works, as the PLAN says: one codebook for cards 1, 2 and 5, the picture above
as its output; a crossing for what the bench lacks"*. The approved look is the brief page's `draw1`
(`bench-work/previews/u021-preview.html`, card 1): the input as a dashed level between code edges, each sample a dot
falling into a code's band, a histogram sharing the same vertical axis. The owner's text is quoted as it stands in `en.md`
today. **Everything on this card beyond the PLAN is a Proposal**, listed in §14; three points in the owner's text are
raised there as **accuracy** (F-c1-1, F-c1-2, F-c1-3). Nothing in `en.md` is changed by this spec.

**What the Coding Bench offers, as read in source on 2026-12-22** (read-only, `C:\ExSightory\src\exsight-benches\benches\coding`,
package `@exsight/bench-coding` 0.1.0, **not released**; `work/codebook.schema.json`, `src/work/cells.js`, `profiles.js`,
`index.js`, `src/book/book.js`, `story.js`, `room.js`, `still.js`, `limits.js`, `src/run/calls.js`, `src/views.mjs`; the
Benches lane's `drafts/COD0/CODING_BENCH_SPECIFICATION.md`, `backlog/161-COD-the-coding-bench.md` and
`drafts/COD0/NEXT-SESSION.md` of 2026-12-22; the bench has no README, CHANGELOG or listing yet):

- **A work is a notebook of cells**, `.codebook` format 1: `format`, `bench`, `id`, `title`, `languages`, `profile`,
  `budgets.steps`, `seed`, `cells`, `files`, `assets`, `controls`, `stage`, `allow`, `recorded`, `orientation`. Cell kinds:
  `note`, `section`, `code`, `predict`, `question`, `blanks`, `fix`, `parsons`, `tracetable`, `challenge`. A `code` cell has
  `source` (one string, at most 12,000 characters), `inputs`, `editable`, `reveal`, `pins`, `label`, `presenter`,
  `presenterRun`.
- **Languages: Python only**, three profiles (`python-p1@1`, `python-p2@1`, `python-p3@1`). P3 has `import`, `math`,
  `random` and `time`. `random` is the reference's Mersenne Twister (`seed`, `random`, `uniform`, `randint`, …);
  **`random.gauss` and `normalvariate` are not offered** (a run that reaches one stops as outside the profile). A QBasic
  profile is committed on the lane's branch, not on `main`. **C for microcontrollers is planned** (COD20a, after the first
  release, tied to the Breadboard Bench's board).
- **A program runs on the device**, in a worker, on a step machine: deterministic (the same source and seed give the same
  steps everywhere), a step budget (a million when none is said), **a program is one cell** (no names carried from one
  cell to the next).
- **What a program can put out today: text**, drawn under its cell as printed. `stage.kind` has one value, `none`. The
  turtle and the grid world exist in ES-Tools, unpushed; **plots, tables, the bench's drawing and the variable controls are
  COD14c and COD14d, not built** (`controls` is in the format and the checker, and has no reader in the notebook).
- **The room**: the story's stops are made from the cells (each cell, each `reveal` stage, each run); *Next* on a run stop
  is the presenter's Run; the leader's device runs, the wall and every follower apply the mirrored state and run nothing;
  a program's output is mirrored up to 4,000 characters. Presenter notes go to the host's strip (`story/notes`), at most
  600 characters a language.
- **The four views**: Preview (one section in a slide; the run recorded at publish, `recorded`, until Run is pressed),
  View (the whole notebook, Run, Run all, Interrupt, Restart, the trace), Edit (the learner's own copy for the sitting,
  limited by `allow`), Authoring (Outline, Info, Cells, Runtime, Checks, Configure, Finish).

So today's bench can run this card's program and print its numbers; **it cannot yet draw the approved picture, move a
slider, or pace a stream** (§12, with the list to ask of the Benches lane).

## 1. What the room must understand

- **Statement** (verbatim): *On a digital readout the least significant digit often flips back and forth between two values:
  the last-digit bobble. It happens when the actual value sits at the boundary between the two indicated values.*
- **SHOW** (verbatim from the PLAN): *Coding Bench — `bobble`: a modelled 12-bit converter reading a perfectly steady input
  set at 2047.9 LSB, with seeded Gaussian noise of σ (in LSB) added before the course's truncating converter; the screen
  shows the codes scrolling, the latest one large, and a live histogram.*
- **Drive** (verbatim): *σ = 0 (the code sits at 2047) → σ = 0.3 LSB (2047 and 2048, roughly 63 % and 37 %) → σ = 1 LSB
  (four codes carry most of it, six show) → back to 0.3 and move the input to 2047.5 (the bobble mostly stops) and to
  2048.0 (half and half).*
- **Look for** (verbatim): *the bobble depending on where the value sits between two codes as much as on the noise.*
- **Status** (verbatim): *needs Coding Bench: `bobble` (ADC model with seeded noise, scrolling codes, histogram)*
- **HARVEST** (verbatim): *S7 — "Yesterday, on the meter, there was a last digit that would not sit still, and we filed it
  as a reading error. Here is what it is: noise, and a value that sits between two codes."*
- **Bench and library.** The **bench** is the Coding Bench: the notebook, its run keys, its stops, its sliders and its
  stage. The **library** is `noise-bobble`, one `.codebook` work in three sections; this card is its section `bobble` and
  the program `bobble-run`. The PLAN's bench is the target's: no stand-in was written into the PLAN.
- **Insight**: *the last digit flips when noise carries the reading across a code's edge, so how much it flips depends on
  how far the steady value sits from the nearest edge, counted in widths of the noise: a tenth of a step from the edge it
  flips on a third of the samples, in the middle of the code on one in ten, and with no noise never.*
- **Kind of knowledge**: *a relation between quantities* (distance to the edge against σ) and *a contrast between two
  states* (the same noise at 2047.5 and at 2048.0). B17 applies: the input, the samples and the histogram share one
  vertical axis. B15, B18, B19 do not.
- **Why this bench, and why not a still.** The card meets noise *"where you meet it on your own bench: in the code"*: the
  room first sees what firmware sees, a number that will not hold still, from five lines of program, and only then what is
  under it. A still cannot show a digit flipping, nor the same samples sliding against the code edges as the input moves.
  The Coding Bench shows the firmware's loop beside the stream it reads (the owner's D1), and its program is a true run:
  the numbers on the wall are what the program printed.
- **Key variable**: the input's distance to the nearest code edge, in units of σ. Two sliders move it (the input, the
  noise); one picture shows it.

## 2. Time

The card's Flow is **152 words** in one fence (counted from `en.md` 2026-12-22 by the brief's rule: cue markers removed,
whitespace tokens holding a letter or digit; `wc.mjs` and `pw.mjs` in the session scratchpad). Per paragraph: p1 20
(*"The code has left the converter…"*), p2 11 (`[[demo]]`), p3 13 (`[[ask]]`), p4 0 (`[[pause]]`), p5 65 (*"There is a
reading error…"*), p6 43 (*"We are going to meet noise…"*). p3 is the poe's question, counted in the activity. **139 words
are spoken outside the activity = 1.07 min.** The PLAN's reveal and S7's harvest have no words in the Flow (F-c1-4): the
table counts the presenter's lines over s2–s7 at the length of the draft in §14 (89 words, 0.68 min) and says so.

| Beat | Minutes | Source of the number |
|---|---|---|
| p1 *"The code has left the converter…"* (20), the bench opening on s0 | 0.15 | 20 ÷ 130 |
| s0 meet the parts (≈ 5 s, still), p2 `[[demo]]` (11), s1 the first look: 16 samples at 4 a second (4 s), then the second lands | 0.23 | 11 ÷ 130 + 9 s |
| The poe: p3 the question (13), the answer window, the tally (p4 `[[pause]]`) | ≈ 1.0 | the U021 brief's figure for a poe, question included |
| s2–s7 the reveal: the presenter's lines, unscripted today (estimated at the §14 draft's 89 words), five plays of 4 s over them, ≈ 10 s of waiting on the stage | 0.85 | 89 ÷ 130 + 10 s |
| s7 held (the input at 2048.0, half and half): p5 *"There is a reading error…"* (65) | 0.50 | 65 ÷ 130 |
| s7 held: p6 *"We are going to meet noise…"* (43) | 0.33 | 43 ÷ 130 |
| **Card total / of which on the bench** | **3.1 / 1.9** | 3.06 / 1.91 (the bench from s0 to the card's end, the poe's minute excluded) |

p5 and p6 (108 words, 0.83 min) are spoken over a **held** state (B13): the input on the edge, the histogram half and
half, which is the case p5 names (*"right on the upper one on a converter that truncates, like ours"*).

**Module check** (D2·030 `targetMinutes: 35`). The Flow is **1,149 words = 8.8 min** (cards 152, 75, 330, 150, 112, 210,
120; recounted 2026-12-22 after F1–F10). The U021 brief estimated ≈ 24 of 35 min for the module; this card's 3.1 min and
card 2's 2.2 min are inside it. If F-c1-4 (a) is taken the Flow grows by 89 words (0.68 min), already in this table as the
presenter's lines. Reported, not trimmed (standing rule).

## 3. The scene: what is on the bench

### 3a. The work (the library's own file, real fields)

```json
{
  "format": 1, "bench": "coding", "id": "noise-bobble",
  "title": { "en": "Noise at the last digit", "fr": "Le bruit au dernier chiffre" },
  "languages": ["en", "fr"],
  "profile": { "id": "python-p3", "version": 1 },
  "cells": [
    { "id": "bobble", "kind": "section",
      "title": { "en": "The last digit will not stand still", "fr": "Le dernier chiffre ne tient pas en place" } },
    { "id": "bobble-run", "kind": "code", "editable": true, "reveal": [5],
      "label": { "en": "A steady input, read 1,000 times", "fr": "Une entrée stable, lue 1 000 fois" },
      "source": "… the program of §3b …",
      "presenter": { "en": "… §7d …", "fr": "… §7d …" },
      "presenterRun": { "en": "… §7d …", "fr": "… §7d …" } },
    "… the section `threshold` and its cells (spec D2-030-02) …",
    "… the section `rss` and its cells (card 5's spec) …"
  ],
  "controls": [
    { "id": "level", "name": "level", "kind": "slider", "min": 2044.0, "max": 2050.0, "step": 0.1, "value": 2047.9,
      "title": { "en": "Input, in steps (LSB)", "fr": "Entrée, en pas (LSB)" } },
    { "id": "sigma", "name": "sigma", "kind": "slider", "min": 0, "max": 1.5, "step": 0.05, "value": 0.3,
      "title": { "en": "Noise, standard deviation (σ), in LSB", "fr": "Bruit, écart-type (σ), en LSB" } }
  ],
  "allow": { "cells": ["bobble-run", "threshold-run"], "tools": ["run", "reset", "compare"], "runs": 0, "trace": false }
}
```

`budgets` is left unsaid (a million steps; the program spends 65,251 to 65,727, §8). `seed` is left unsaid: the program
seeds itself (`random.seed(673)`), so the `rss` part is free to choose its own. `stage` is `none` today; the picture of §3c
is what §12 asks for. `recorded` is baked by Authoring's Finish step. `allow.trace` is false because the run is longer
than the trace's 10,000 steps (the trace would stop and say so). The two `controls` are shared with card 2's program, which
has the same two names; **the `rss` part must not reuse the names `level` and `sigma` with other meanings** (a control is
the work's, one value for every cell).

### 3b. The program `bobble-run` (32 lines; run on the bench's own machine and on the reference, §8)

```python
def firmware():
    codes = []
    for n in range(SAMPLES):
        codes.append(read_adc())
    show(codes)

# The converter, modelled: 12 bits on 3.3 V, one step (LSB) = 805.66 µV.
import math
import random

random.seed(673)    # the same noise on every run
SAMPLES = 1000      # one second at 1,000 samples a second
level = 2047.9      # the steady input, in steps (LSB)
sigma = 0.3         # the noise: standard deviation, in LSB

def noise():
    # one sample of Gaussian noise, standard deviation 1
    u = 1.0 - random.random()
    v = random.random()
    return math.sqrt(-2.0 * math.log(u)) * math.cos(2.0 * math.pi * v)

def read_adc():
    x = level + sigma * noise()               # the input with its noise
    return max(0, min(4095, math.floor(x)))   # the converter truncates

def show(codes):
    print("first 20 codes:", *codes[:20])
    for code in sorted(set(codes)):
        share = 100 * codes.count(code) / len(codes)
        print(code, f"{share:5.1f} %", "#" * round(share / 2.5))

firmware()
```

- **Lines 1–5 are the firmware**, first, so that `reveal: [5]` shows them alone: what the room reads before the poe is a
  loop that reads the converter and nothing about noise (B9). The model (lines 7–24) is under them, and `show` (26–30)
  prints what the stage draws.
- **The model is the course's**: 12 bits, 3.3 V, **truncating** (`math.floor`), clamped to 0…4095; the noise is added
  before the converter (the PLAN's words), Gaussian, each sample independent. Gaussian samples are made by the
  Box–Muller formula from two uniform numbers because the profile has no `random.gauss` (§12); `1.0 - random.random()`
  keeps the logarithm's argument above zero.
- **The seed is in the program** (line 11), so the wall says *seeded* in the code itself and a learner can change it in
  Edit. Seed 673 is chosen (F-c1-7): its 1,000 samples show what the PLAN describes in every drive state (§8).

### 3c. The picture (the stage, 16:9 beside the program's five lines; ids stable)

| Part (id) | What it is, with its real values | Source |
|---|---|---|
| `axis-codes` | One vertical axis in steps (LSB), fixed from 2043.5 to 2051.5: eight code bands, 2044 to 2051, each **from its own whole number up to the next** (the converter truncates: band of code c is [c, c + 1)), alternate bands a tone apart, each labelled `code 2047` at the left in mono; the band of the code the input gives with no noise labelled in full ink | the course's model; the window holds every code σ = 1 LSB reaches (2044…2051, §8) |
| `level-line` | The steady input: a dashed horizontal line at `level`, labelled *the input: 2047.9 LSB, steady* | the PLAN's *"perfectly steady input set at 2047.9 LSB"*; `draw1` |
| `samples` | The first **120** of the run's 1,000 samples, one dot each, left to right in the order sampled, 5 px a sample at 1100 px (card 2 uses the same step for its 200); each dot at `level + sigma × noise` (the value before the converter), so a dot's band is its code | `draw1`; the program's `x` (line 23) |
| `histogram` | Horizontal bars on the same vertical axis, one per code, each lying in its code's band, its length the code's **share of the run's 1,000 codes**, the share printed at its end to one decimal (*63.1 %*) | the PLAN's *"live histogram"*; the program's `show` |
| `code-now` | The latest code, large (the wall's largest type), under the words *the code now* | the PLAN's *"the latest one large"* |
| `ticker` | The last eight codes in a row, the newest at the right, mono | the PLAN's *"the codes scrolling"* |
| `sliders` | The two controls of §3a on one row, each labelled on top in words with its symbol in parentheses and its value at the right: *Input* **2047.9 LSB** · *Noise, standard deviation (σ)* **0.30 LSB** | the memory *sliders side by side*; `draw1`'s sliders |
| `scale-note` | *slowed 250 ×: 4 samples a second here, 1,000 a second on the board* while a play runs; then *one seeded run: 1,000 samples in one second* | A5 |
| `model-note` | *modelled: equal steps of 805.66 µV (12 bits on 3.3 V), Gaussian noise, each sample independent* | A6 (§8) |

**Two layers.** **L1, what the firmware sees**: `code-now`, `ticker`, `histogram`, `axis-codes`. **L2, at the converter's
input**: `level-line`, `samples`, `sliders`. s0 and s1 show L1 only; L2 opens at s2, after the poe (B9: the level between
two edges and the scattered dots are the answer).

**Meet the parts** (s0, B3), one line each, EN · FR: *the firmware: read the converter 1,000 times* · *le micrologiciel :
lire le convertisseur 1 000 fois*; *the code now* · *le code maintenant*; *the last codes* · *les derniers codes*; *share of
the 1,000 codes* · *part des 1 000 codes*. At s2, as L2 opens: *the input: 2047.9 LSB, steady* · *l'entrée : 2047.9 LSB,
stable*; *what the converter samples: the input with its noise* · *ce que le convertisseur échantillonne : l'entrée avec son
bruit*; *each band is one code: from its own value up to the next* · *chaque bande est un code : de sa valeur jusqu'à la
suivante*.

**Other words on the stage**, EN · FR: *the first 120 of 1,000 samples, one after another* · *les 120 premiers des 1 000
échantillons, l'un après l'autre*; *slowed 250 ×: 4 samples a second here, 1,000 a second on the board* · *ralenti 250 × :
4 échantillons par seconde ici, 1 000 par seconde sur la carte*; *one seeded run: 1,000 samples in one second* · *une
série à graine fixe : 1 000 échantillons en une seconde*; *modelled: equal steps of 805.66 µV (12 bits on 3.3 V), Gaussian
noise, each sample independent* · *modélisé : pas égaux de 805.66 µV (12 bits sur 3.3 V), bruit gaussien, échantillons
indépendants*; legend *on the code the quiet input gives* · *sur le code que donne l'entrée sans bruit*, *on another code*
· *sur un autre code*; *other codes* · *autres codes* (the share outside the window, explore only). The sliders' titles
are §3a's. **Numbers and units are not translated**: 2047.9, 63.1 %, LSB, µV read the same in both.

**Values beside their element** (B14, B16): each bar's share at its end; the input's value on its line; each slider's
value at its right; `code-now` under its words. The state is also the program's own text output under the cell (§8), the
second representation; the sliders are the third.

**Labels** (B14): the code labels sit in their bands and do not move; the input's label rides its line when the line
moves (a tag on the moving part, never a leader).

**Colours and their second channel** (C4), as the approved `draw1` (gate 5): a sample **on the code the quiet input gives:
teal, a filled dot**; **on another code: amber, a ring**; the bars the same two colours, also told apart by the band they
lie in and the share printed on each; the input's line by its dash and its label. Samples and the microcontroller's
converter are teal across this module's page.

**Key framings** (B18): one, *Home*: the whole stage. No zoom.

**A sample outside the window** (explore only: σ = 1.5 with the input at an end of its slider) is drawn as a small caret
on the window's edge, never dropped, and its code counts in *other codes*.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each step is one state of the two sliders and the layers, a stop of the story with its own title (the `say`). The play of
a state is its first 16 samples at 4 a second, then the rest of the second lands (the dots to 120, the bars to 1,000).
Numbers are the seeded run's (§8).

| # | id | Flow paragraph (first words) | What changes (`say`), EN · FR | Overlay for the room | Presenter's control |
|---|---|---|---|---|---|
| 0 | `b-parts` | p1 *"The code has left the converter…"* | The firmware reads the converter 1,000 times; here is where its codes will show. · Le micrologiciel lit le convertisseur 1 000 fois ; voici où ses codes s'afficheront. | the firmware's five lines; L1's three labels; no sample yet | (the slide opens) |
| 1 | `b-look` | p2 *"[[demo]] Coding Bench: a perfectly steady input, and the code it produces."* | A steady input, and the code comes back as 2047 or 2048. · Une entrée stable, et le code revient à 2047 ou 2048. | `code-now` flipping; bars **2047: 63.1 %**, **2048: 36.9 %** | Next (the run) |
| — | the poe | p3 `[[ask]]` *"The input is not changing at all. So why is the last digit?"*, p4 `[[pause]]` | (§7a) | the activity (widget-focus) | the activity |
| 2 | `b-open` | (the reveal; no words in the Flow, F-c1-4) | At the converter's input: the value sits at 2047.9, a tenth of a step under the edge of code 2048, and each sample lands a little above or below it. · À l'entrée du convertisseur : la valeur est à 2047.9, un dixième de pas sous le bord du code 2048, et chaque échantillon tombe un peu au-dessus ou au-dessous. | L2 opens: the dashed line, 120 dots (72 teal in 2047's band, 48 amber in 2048's), the sliders | Next |
| 3 | `b-quiet` | (the reveal: *"σ to 0 and the digit freezes"*) | No noise: every sample is the input itself, and the code holds at 2047. · Sans bruit : chaque échantillon est l'entrée elle-même, et le code reste à 2047. | σ **0.00 LSB**; the dots on the line; one bar, **2047: 100.0 %** | Next (σ to 0) |
| 4 | `b-noise` | (the reveal: *"σ back to 0.3 and it bobbles"*) | The noise back at 0.3 of a step: the bobble is back, 63 % and 37 %. · Le bruit revenu à 0.3 pas : le flottement revient, 63 % et 37 %. | σ **0.30 LSB**; bars 63.1 %, 36.9 % | Next (σ to 0.3) |
| 5 | `b-wide` | (the Drive: *"σ = 1 LSB"*) | Noise as wide as a step: four codes carry most of the readings, six show. · Un bruit aussi large qu'un pas : quatre codes portent l'essentiel des lectures, six apparaissent. | σ **1.00 LSB**; bars 2045 to 2050: 3.1, 15.4, 35.1, 34.2, 10.9, 1.3 % | Next (σ to 1) |
| 6 | `b-middle` | (the reveal: *"input to 2047.5 and it calms"*) | The same small noise, the input in the middle of a code: nine readings in ten are 2047. · Le même petit bruit, l'entrée au milieu d'un code : neuf lectures sur dix donnent 2047. | σ **0.30 LSB**, input **2047.5 LSB**; bars 4.9, **90.2**, 4.9 % | Next (σ to 0.3, the input to 2047.5) |
| 7 | `b-edge` | (the Drive: *"to 2048.0 (half and half)"*), then p5 *"There is a reading error…"* and p6 *"We are going to meet noise…"* held | The input right on the edge: half the readings each side. · L'entrée juste sur le bord : la moitié des lectures de chaque côté. | input **2048.0 LSB**; bars **49.9 %**, **50.1 %** | Next (the input to 2048.0); held over p5–p6 |

Eight steps where B4 suggests three to seven: the PLAN's Drive has five states, and the Flow puts a first look before the
question; `b-open` is the moment the answer appears and is kept apart from the first change (B1).

Suggested words for the strip (B20) until the Flow scripts the reveal (F-c1-4): s2 *"Look inside."*; s3 *"Take the noise
away: it freezes."*; s4 *"Put it back: it bobbles."*; s5 *"More noise: six codes."*; s6 *"Same noise, middle of the code:
it calms."*; s7 *"Right on the edge: half and half."*

### 4b. Motion, cues and stills

| # | Motion (pace: 4 samples a second) | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion (C3) | Still (B4) |
|---|---|---|---|---|---|---|
| 0 | none (the slide appears) | 0 | the three labels of L1 arrive with their parts | hold | same | s0 |
| 1 | 16 codes arrive one by one (4 s): `ticker` shifts, `code-now` changes on 7 of them, the two bars grow; then the second lands | 2 (the code; the bars, linked to it) | `code-now` is the largest thing on the stage; the bar of the arriving code lights for its sample, and its share updates | hold | lands whole: the two bars and the last code, with *one seeded run: 1,000 samples in one second* | s1 |
| 2 | none (L2 appears: the line, then the 120 dots, a fade) | 0 | the dashed line and its label arrive first, then the dots; the band of code 2047 is lit | hold | same, no fade | s2 |
| 3 | the dots slide onto the line as σ goes to 0 (0.6 s, ease); then 16 samples (4 s): nothing changes | 1 (the dots) | the σ slider's value changes at the right of its label; `code-now` stays 2047; the single bar reads 100.0 % | hold | lands whole | s3 |
| 4 | the dots spread back (0.6 s); 16 samples (4 s), `code-now` flipping; lands | 2 | the amber rings reappear above the edge of 2048; the two shares return | hold | lands whole | s4 |
| 5 | the dots spread wider (0.6 s); 16 samples (4 s); lands | 2 | six bars; the dots reach from 2045's band to 2050's | hold | lands whole | s5 |
| 6 | the dots draw in (σ), then the whole cloud and its line slide down 0.4 of a step (0.6 s each, one after the other); 16 samples (4 s): all sixteen are 2047; lands | 1 at a time | the input's label rides its line to the middle of 2047's band; the tall bar reads 90.2 % | hold | lands whole | s6 |
| 7 | the cloud and its line slide up half a step onto the edge of 2048's band (0.6 s); 16 samples (4 s); lands | 2 | the line lies on the edge between the bands; the two bars are equal within a sample (499 and 501) | hold, over p5 and p6 | lands whole | s7 |

Nothing loops and nothing flashes (B8): `code-now` changes at most four times a second while a play runs (7 changes in 4 s
at s1, s4 and s7) and is still otherwise. Each play is the presenter's Next; *Replay* plays the state's 16 samples again
(the memory *views arrive at their first frame*: a state opens at its first frame, plays once, holds at its end). Eight
stills, each with its `say`.

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): on the wall the presenter, with Next and Back over the stops; the wall draws the stage, the sliders
and the five lines flat, as state, and runs nothing (the leader's device runs the program and plays the stream; the wall
follows the mirrored position). In Study Mode and Scope the learner paces.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the section `bobble` alone: the program at its first five lines, the stage, the two sliders once L2 is open; the play bar's *from the start*, *back*, *play*, *next* and the step's name; **Run**; *full screen*. On the wall the sliders are drawn flat at the presenter's values |
| View (details) | everyone | the whole notebook (the three sections and the outline); the whole program (all 32 lines); **Run**, **Run all**, **Interrupt**, **Restart**; the two sliders, free: *Input* 2044.0 to 2050.0 LSB in steps of 0.1 (default 2047.9), *Noise, standard deviation (σ)* 0 to 1.50 LSB in steps of 0.05 (default 0.30); *Replay*; the program's text output under the cell |
| Edit (session only) | everyone; a student's own copy | the editor on `bobble-run` (`allow.cells`), **Run**, **reset** (the program as the lesson gave it), **compare** with the lesson's; a learner may change the seed (line 11), `SAMPLES`, or the converter's line 24; nothing is saved to the course |
| Authoring (Course Studio) | authors | Outline, Info (title, languages), Cells (`source`, `reveal`, `label`, the presenter's notes), Runtime (profile `python-p3@1`, the steps, the seed), Checks, Configure (`allow`), Finish (every cell run from clean, `recorded` baked, publish) |

- **The presenter's strip** (B20): the next stop's title (the `say` of §4a) and the cell's presenter note (§7d), sent by
  `story/notes`; keys: Next and Back (arrows, Page Up/Down, the clicker); Replay and Run on the keys the views give the play bar.
- **Study Mode and Scope**: the eight stops walked alone; after s7 the sliders are free (B11), and the explore tasks of §7e
  open. Edit lets a learner change the program itself.
- **Phone** (C6): portrait: the stage first, full width (the strip above, the histogram under it on the same axis turned
  into rows, each row a code with its bar and share), then the two sliders one per line, then the step's title, then the
  five lines of program, then Back and Next at 44 px. One finger scrolls the page and never moves a slider by accident
  (a slider takes a drag that starts on its thumb); the fallback where the stage cannot run is the eight stills with their
  `say`.
- **Locked for this card**: L2 and the sliders until the stop `b-open` (B9); in Study, until the poe is answered.

## 6. The frame

The Coding Bench draws no chrome of its own: it declares keys, tools and steps, and the views draw them
(`src/views.mjs`). What this activity uses:

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| The play bar, *play* group (from the start, back, play, next, the step) | yes | the stop's title (the `say`) | the eight stops of §4a |
| The play bar, the bench's own keys (Run, Run all, Interrupt, Restart) | Run (Preview, View); the rest in View | — | — |
| The stage | yes | `code-now` (the latest code) | the picture of §3c; under it the cell's text output |
| The controls' row | yes | each slider's value | *Input*, *Noise, standard deviation (σ)* |
| The trace (its keys, the memory picture, captions) | no | — | the run passes the trace's 10,000 steps; `allow.trace: false` |
| The outline (View) | yes | — | the three sections: this card's, card 2's, card 5's |
| Edit's tools (run, reset, compare) | yes, in Edit | — | — |
| The presenter's strip (the host's, outside the frame) | yes | the next stop's title | the note of §7d |

The identity bar's run states are the bench's: *recorded* (Preview before Run), *running*, *done*. The legend is the two
lines of §3c (teal filled dot, amber ring) under the strip. Nothing sits over the stage.

## 7. Thinking, not watching

- **7a. The PLAN's ASK** (verbatim): *poe (before the statement) — "The input is not changing at all. So why is the last
  digit?" · options: The input is changing a little after all | The converter is faulty | Noise, and a value sitting
  between two codes | The firmware is printing it wrong · answer: Noise, and a value sitting between two codes · reveal: σ
  to 0 and the digit freezes; σ back to 0.3 and it bobbles; input to 2047.5 and it calms · explain: Noise smaller than a
  step changes the code only when the value is near a boundary, so the same noise bobbles a reading at 2048.0 and barely
  touches one at 2047.5. · depth: understand · practice: constructing explanations.* It fires at p3, **after s1** (the
  Flow puts the `[[demo]]` before the `[[ask]]`: the room must have seen the digit move to be asked why) and **before the
  statement**. **s2–s4 and s6 reveal it** (the PLAN's three moves, in its order); s5 and s7 are the rest of the Drive. The
  bench shows nothing of the answer before the poe: only the firmware's five lines and L1 (§3c).
  *HARVEST S7* (§1): no paragraph of the Flow speaks it (p5 opens *"There is a reading error we see on digital
  readouts…"*, which names the Day 1 heading but not *"yesterday, on the meter"*): F-c1-4.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain. In Study, done means the poe answered and the input slider moved
  through 2047.5 and 2048.0 with the noise at 0.30.
- **7d. Teacher tip** (B20; **Proposal**, F-c1-8), the cell's `presenter` note, within the format's 600 characters (417
  and 485):
  - EN: *Expect "the input must be moving" and "a faulty converter". Ask: what is changing, the quantity or what rides on
    it? With no noise the code is steady even at 2048.0 exactly. One seeded run of 1,000 samples is shown: another seed
    moves each share by a point or two, and often shows a stray 2046. The model has equal steps and independent Gaussian
    samples; a real converter's steps are uneven, most of all at mid-scale.*
  - FR: *Attendez-vous à « l'entrée doit bouger » et « le convertisseur est défectueux ». Demandez : qu'est-ce qui change,
    la grandeur ou ce qui s'y ajoute ? Sans bruit, le code est stable même à 2048.0 exactement. Une seule série de 1 000
    échantillons est montrée : une autre graine déplace chaque part d'un point ou deux et montre souvent un 2046 isolé. Le
    modèle a des pas égaux et des échantillons gaussiens indépendants ; les pas d'un vrai convertisseur sont inégaux,
    surtout à mi-échelle.*
- **7e. Explore** (B11; **Proposal**, F-c1-8), in Study after s7, on the two sliders: (1) *Noise at 0.30: find the input
  where the last digit is quietest. How far is it from the nearest edge?* (2047.5 or any half: 0.5 of a step, 1.67 σ,
  90.4 % on one code); (2) *Input at 2047.5: how small must the noise be before 99 readings in 100 agree?* (σ ≈ 0.19 LSB:
  0.5 ÷ 2.576); (3) in Edit: *change the seed on line 11 and run again. What moves, and what does not?* (each share by a
  point or two; the picture's shape not at all).

## 8. Faithfulness (the quality bar)

**The model** (A2; `course-accuracy.md` §3): the microcontroller's converter, 12 bits on 3.3 V, **truncating**, code =
⌊input in LSB⌋; LSB = 3.3 ÷ 4096 = **805.664 µV** (the course's *805.66 µV*; D1·010). Noise: Gaussian, standard deviation
σ in LSB, added before the converter, each sample independent, seeded.

**Arithmetic** (Node 24, 2026-12-22, `exact.mjs` in the session scratchpad; Φ is the normal distribution's cumulative
function, computed from the error function's series). The share of code c for an input x is Φ((c + 1 − x)/σ) −
Φ((c − x)/σ).

| State | Exact shares | The seeded run (seed 673, 1,000 samples) |
|---|---|---|
| x 2047.9, σ 0 | ⌊2047.9⌋ = **2047**: 100 % | 2047: **100.0 %** |
| x 2047.9, σ 0.3 | 2047: Φ(0.333) − Φ(−3.000) = 0.63056 − 0.00135 = **62.92 %**; 2048: Φ(3.667) − Φ(0.333) = 0.99988 − 0.63056 = **36.93 %**; 2046: **0.13 %**; 2049: 0.01 % | 2047: **63.1 %** (631); 2048: **36.9 %** (369) |
| x 2047.9, σ 1 | 2044: 0.18; 2045: 2.69; 2046: 15.53; 2047: 35.58; 2048: 32.45; 2049: 11.78; 2050: 1.69; 2051: 0.09 % | 2045: 3.1; 2046: 15.4; 2047: 35.1; 2048: 34.2; 2049: 10.9; 2050: 1.3 % (six codes) |
| x 2047.5, σ 0.3 | 2047: Φ(1.667) − Φ(−1.667) = **90.44 %**; 2046 and 2048: **4.78 %** each | 4.9, **90.2**, 4.9 % (49, 902, 49) |
| x 2048.0, σ 0.3 | 2047 and 2048: **49.96 %** each; 2046 and 2049: 0.04 % each | 2047: **49.9 %** (499); 2048: **50.1 %** (501) |

- **The PLAN's figures** (A1): *"the code sits at 2047"* ✓; *"2047 and 2048, roughly 63 % and 37 %"* ✓ (62.9 and 36.9);
  *"four codes carry most of it, six show"* ✓: 2046 to 2049 carry 15.53 + 35.58 + 32.45 + 11.78 = **95.3 %**, and six
  codes are each above 1 %; *"the bobble mostly stops"* ✓ (90.4 % on one code); *"half and half"* ✓ (49.96 % each).
  **Our own figure corrected**: the U021 brief page and `ACCURACY.md` (row D2·030-F3) say the four codes carry *95.6 %*;
  the sum is 95.34 % (95.4 % from the rounded shares). The owner's text does not carry the figure. Fixed here; the brief
  page's note and the register's row are the lead's to correct.
- **The run against the exact shares** (A2, the non-ideal beside the ideal): 1,000 samples scatter around a share p by
  √(p(1 − p)/1000): ±1.5 points at 63 %, ±0.9 at 90 %, ±1.6 at 50 %. The run's 63.1, 90.2 and 49.9 % are inside that.
- **Why the seed is chosen** (A3; F-c1-7): a typical run of 1,000 samples at σ = 0.3 shows a stray 2046 (expected 1.3
  samples; at least one in 74 % of seeds) and at σ = 1 shows seven or eight codes (exactly six in about 6 % of seeds: no
  sample under 2045 and none at 2051 or above). Seed 673 is the first seed, counting up from 0 (`seed.mjs`), whose run shows
  2047 and 2048 only at σ = 0.3, six codes at σ = 1, three at 2047.5 and two at 2048.0, with the shares at σ = 0.3 within
  about half a point of their exact values and card 2's switchings within four of 466 (the next such seed is 2386); its extreme samples are −2.605 σ and +3.099 σ. At σ = 1 its
  shares scatter as any run's do (34.2 % on 2048 against an exact 32.45 %, 1.2 standard errors). One sample of the σ = 1 state lands at
  2047.9 + 3.099 = 2050.999, just under the edge of 2051: the bench's machine and the reference both give 2050 for it.
- **How often the digit changes** (consecutive readings that differ, 1 − Σ pᵢ²): 46.8 % at 2047.9, 17.7 % at 2047.5,
  50.1 % at 2048.0, 72.9 % at σ = 1. In the played 16 samples of the seeded run: 7 changes at 2047.9, none at 2047.5, 7
  at 2048.0.
- **Voltages**, for the tip and the phone's row, not on the stage: 2048.0 LSB = 1.650000 V; 2047.9 LSB = 1.649919 V
  (80.6 µV under it); 2047.5 LSB = 1.649597 V; σ = 0.3 LSB = 241.7 µV. The stage speaks in LSB, as the PLAN does: at four
  significant figures (A1) all three inputs read 1.650 V.
- **The edges** (A3): the input exactly on 2048.0 with σ = 0 gives a steady **2048** (⌊2048.0⌋): on the edge and no
  bobble, which is F-c1-1. A slider value must reach the program as the decimal it shows (2048.0, not
  2047.9999999999998, which would truncate to 2047): §12 (g). The clamp 0…4095 is never reached in the slider's range.

**The program's run** (Coding rows of section D):

- **Run on the bench's own machine**: ES-Tools' `code/python-machine` as shipped in `exsight-benches`' `node_modules`
  (`@exsight/tools` 0.103.1), profile P3, in Node 24 (`run2.mjs`): the static check finds **no issue** under P3 (P2 and P1
  refuse `import`, as they should), each state ends `done` in **65,251 to 65,727 steps** (the budget is a million) and
  prints **170 to 240 characters** (the room's mirror carries 4,000).
- **Run on the reference**: CPython 3.15.0 on this machine, the same five sources: **byte for byte the same output** as
  the machine's for all five states (line endings apart).
- The output at the default state, as the bench prints it under the cell:

```
first 20 codes: 2047 2047 2047 2047 2047 2047 2047 2048 2047 2048 2048 2047 2047 2048 2047 2048 2048 2047 2047 2048
2047  63.1 % #########################
2048  36.9 % ###############
```

- [x] The numbers the stage shows are the numbers this program prints (the table above); the stage adds none of its own.
- [n/a] *"compiles for the named MCU with a named toolchain"*: the program is the model of a converter, run in Python on
  the bench (profile `python-p3@1`), not firmware built for a part; the wall says so (*modelled*). The five lines called
  the firmware are the shape of a real read loop; no register or peripheral is named.
- [x] Timing: 1,000 samples a second is the PLAN's (card 2 states it for this stream); real conversion times do not enter.

**A1–A8** (on the owner's current text and on this spec): A1 ✓ (Node, above; every number of the PLAN and the ASK);
A2 ✓ (truncating everywhere; the band edges on the whole numbers; no rounding model anywhere on the bench: the brief
page's comparison switch is not part of the library); A3 ✓ with **F-c1-1** (on the edge with no noise the code is
steady) and the slider-value rule; A4 ✓ (S7 against D1·020's seed, *"And the last digit on a digital display, the one
that won't sit still: keep an eye on it. Tomorrow it turns out to be noise, and then something we can use."*: planted on
Day 1, harvested on Day 2, *"yesterday"* ✓; p1's *"crossed the bus"* against D2·010 and D2·020, the two modules before
✓; p5's *"on a converter that truncates, like ours"* against the course's model ✓; card 2 reuses this stream ✓); A5 ✓
(noise that reaches a code edge changes the code; the boundary between 2047 and 2048 on a truncating converter is the
voltage of 2048 itself, p5's *"right on the upper one"* ✓, and midway between the two on a display that rounds ✓);
A6 with **F-c1-1** (the statement names the boundary and not the noise), **F-c1-2** (*"barely touches"*: 9.6 % of the
samples) and **F-c1-3** (a distractor the model can make true); *"often"*, *"roughly"*, *"mostly"* hedge correctly;
A7 ✓ (computed, not sourced; the converter's model from `course-accuracy.md`; the real converter's noise in §9 is
unsourced and marked so); A8 ✓ (section D above).

**Simplifications and their on-bench labels** (A6), the exact words: *modelled: equal steps of 805.66 µV (12 bits on
3.3 V), Gaussian noise, each sample independent*; *one seeded run: 1,000 samples in one second*; *the first 120 of 1,000
samples, one after another*; *slowed 250 ×: 4 samples a second here, 1,000 a second on the board*.

## 9. Faults and non-ideal behaviour

**PLAN FAULT**: none in the PLAN. The card's subject is itself a non-ideal behaviour (A2): the ideal case (σ = 0, s3) is
shown beside the real one (s4), never instead of it. What the model leaves out, said in the tip and the `model-note`:

- **Uneven steps.** A real converter's code widths differ (differential non-linearity), and 2047 to 2048 is the
  transition where a successive-approximation converter changes every one of its twelve bits (0111 1111 1111 to
  1000 0000 0000), usually its least regular step. The model's steps are all one LSB.
- **Noise that is not independent.** Supply ripple, mains pickup and 1/f noise are correlated from one sample to the
  next; the digit then lingers on each value instead of flipping at random. The model's samples are independent.
- **How much noise a real converter has.** A microcontroller's 12-bit converter typically shows a fraction of a step to a
  couple of steps RMS on a quiet DC input; 0.3 and 1 LSB are inside that range. **Not sourced in this session**: to be
  read off a datasheet's code histogram before the tip names a figure.
- **Proposal** (explore only, not on the wall): none added; card 3 takes the sources of the noise.

## 10. Accessibility, legibility and print

- **Wall** (C2): `code-now` is the largest type on the stage; the bars' shares, the input's label, the code labels and the
  sliders' values at the wall's 32 pt; the firmware's five lines at 32 pt mono beside the stage (five lines fit; the
  32-line program is not put on the wall: it is View's). Check at 1920 × 1080 and 1024 × 768 that the eight code labels
  (one per band) and the six bars' shares at s5 do not collide, in EN and FR, and that the input's label clears the bars
  when the line sits on an edge (s7).
- **Reduced motion** (C3): every state lands whole (§4b); the eight stills with their `say` carry the card.
- **Colour** (C4): filled dot against ring; the bars by their bands and printed shares; check teal against amber under
  protanopia, deuteranopia and tritanopia.
- **Keyboard** (C5): Next and Back; with a slider in focus the arrow keys move it one step and Shift with an arrow
  ten (Page Up/Down stay the clicker's).
- **Print** (C8): the eight stills, each with its `say` and its shares as text; the program; the table of §8.
- **Languages**: the work's `title`, the section's `title`, the cell's `label`, the controls' `title`, the stops' titles,
  the stage's words and the presenter's notes in `en` and `fr` (drafts ours, for the owner's review). **The program's own
  text is one string**: its comments and the words it prints (*first 20 codes:*) are English in both languages (§12 (h),
  F-c1-6).

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The work `noise-bobble.codebook`: the section `bobble` and the cell `bobble-run` (§3a, §3b), EN and FR | JSON, `.codebook` format 1 | the Benches lane, from this spec (the program's text is §3b's, verified) | to ask by crossing |
| The stage's picture for this part (§3c): strip, histogram, `code-now`, `ticker`, two layers | the bench's stage (COD14c, COD14d) | the Benches lane | to ask by crossing (§12) |
| The eight stops with their titles (§4a) and the presenter's notes (§7d) | in the work | the Benches lane; the words are this spec's | to ask by crossing |
| Stills s0–s7, EN and FR (`shots/`) | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md`, and the poe as a `poe` block | YAML in `en.md` | the author | to write once the block's spelling is known (§12 (f)) |
| Stand-in stills from the approved sketch (§13), EN and FR | PNG from `u021-preview.html`'s `draw1` | the author | to render if the bench is not released in time |

## 12. Bench capabilities this needs

**Exists** (read in source 2026-12-22; nothing is released):

- the work format and its checker: `title`, `languages` (`en`, `fr`), `profile`, sections, `code` cells with `label`,
  `reveal`, `editable`, `presenter`, `presenterRun`; `allow`; `recorded`;
- the Python machine at `python-p3@1`: `import math`, `import random`, `random.seed`, `random.random`, `math.floor`,
  `math.sqrt`, `math.log`, `math.cos`, `math.pi`, f-strings with a format, `print` with a starred list: **this card's
  program runs on it unchanged** (§8);
- text output under the cell, mirrored to the room (4,000 characters a cell);
- the story: a stop per cell, per `reveal` stage and per run; Next as the presenter's Run; lead and follow; the wall runs
  nothing; a still per stop; the presenter's notes through `story/notes`;
- Preview, View, Edit and Authoring as declared (`package.json`: `views`), Edit limited by `allow`, the recorded run in
  Preview (T0).

**Planned** (the lane's milestones):

- `controls`: *"a slider, a number field or a choice bound to a name, re-running the cell; mirrored to the room"*:
  **COD14c** (in the format today, no reader);
- *"plots through `math/plot` and tables from rows"* and *"the bench's drawing"*: **COD14c, COD14d** (its boards go to the
  owner first);
- C for microcontrollers: **COD20a**, after the first release (F-c1-6; card 2's line);
- imports between a work's files: **COD19**;
- the first libraries and the release: **COD16, COD17** (the bench needs core ^2.3.0).

**Missing: to ask of the Benches lane by crossing** (one request for the library `noise-bobble`; card 2's needs are in its
spec; `rss`'s in its own):

- (a) **A picture of a stream on the stage**, drawn by the bench from the program's data: a strip of per-sample dots over
  bands whose edges are given (here the whole numbers), a dashed reference level, horizontal bars on the same vertical
  axis, one large latest value and a short ticker (§3c). To ask whether COD14c's plots cover these marks or the picture is
  a stage kind of its own, and how a program hands over its series (the samples before the converter, the codes): the
  spelling is the lane's.
- (b) **A paced play**: the first n values of a series played at a named pace (4 a second) with the time scale written
  on the stage, then the rest landing whole; *Replay*; under reduced motion the state lands whole; the leader plays and
  the wall follows the position.
- (c) **Stops that set the controls**: each drive state (§4a) a stop of the story with its own title in each language,
  its still, and Back restoring the state before. Today a stop is a cell, a reveal stage or a run.
- (d) **Layers and locks by stop**: the picture's second layer (`level-line`, `samples`) and the controls hidden until a
  named stop (B9).
- (e) **Running at a reveal stage**: the program run and its picture drawn while only lines 1–5 are shown (today the run
  stop comes after the whole program's stop; in Preview a recorded run is drawn under a reveal stage, which the stand-in
  uses). An import of the model from a file of the work (COD19) would serve as well.
- (f) **One work, three cards**: a course's `bench` block that opens the work at a named section (`bobble`, `threshold`,
  `rss`) and keeps the story inside it, and a second block on a later slide that continues the same state (this card
  shows the bench before and after the poe). If that is not offered, three works in one library.
- (g) **A control's value as its decimal**: the value bound to the name is the step's decimal (2048.0 exactly), shown with
  its unit (*2047.9 LSB*, *0.30 LSB*), and a control is shown with the cells that read it.
- (h) **A program's words in the work's languages**: `source` is one string, so comments and printed words cannot follow
  `en` and `fr`; either a ruling that program text is not translated (as numbers and units are not), or a way to carry
  both (F-c1-6).

**Would help, not requested**: `random.gauss` in the profile (the program writes Box–Muller out in four lines, which is
honest and reads well).

**Not this bench's**: the real converter and its pin (the Breadboard Bench's simulated board, with COD21's program pane
wired to it, would be the hardware version of this card; not asked here). The sources of the noise are card 3's (the
Maths Bench's Graph).

**Benches' answer (crossing 2788, 2026-12-22; nothing built, the stand-in stays)**: A picture reads the program's own names and a control sets them; the program imports nothing of the bench's. (a), (b) the picture of marks and its paced play: COD14d. (c), (d), (e), (f) state stops, layers and locks, a run at a reveal stage, one work opened at a named section and stop: COD14e. (g) a control's decimal with its unit: COD14c. (h) **ruled: a program's text is not translated**; the stage's labels, stop titles and notes are. `random.gauss` comes in COD14c with CPython's own numbers, not our Box–Muller's: **keep the program's four lines, or choose the seeds (673, 217) again**. A `.codebook` written today leaves `stage` out.

## 13. Stand-in for the lecture

Two cases, by what exists when the card is presented.

1. **The Coding Bench released without its stage** (text only, everything in *Exists* above): the same work with the
   section `bobble` as **five `code` cells**, one per drive state, each the program of §3b with its two numbers set
   (`bobble-run` 2047.9 and 0.3 with `reveal: [5]`; `bobble-quiet` σ 0; `bobble-wide` σ 1; `bobble-middle` 2047.5;
   `bobble-edge` 2048.0), each with its `label` in `en` and `fr`. The story's stops then are: `bobble-run--l5` (the
   firmware's five lines with the **recorded** output under them in Preview: s1, before the poe), `bobble-run` (the whole
   program: s2, the model revealed as code), then each state's run (s3, s5, s6, s7; s4 is Back to the first cell's
   output, which stays on the wall above). It shows every number of §8 as text bars. It loses the picture (B17 in part,
   gate 4), the sliders (B11), the paced stream and `code-now` (the PLAN's *"codes scrolling, the latest one large"*:
   only the first 20 codes are printed), and it puts 32 lines of program on the wall at s2 (C2 fails for the model's
   lines: the presenter reads lines 13, 14, 23 and 24 aloud). **To confirm on the built bench**: that a recorded run is
   drawn at a reveal stage on the wall as it is in the notebook's code.
2. **No release in time**: eight stills rendered from the approved sketch (`u021-preview.html`, `draw1`, truncating) at
   the states of §4a, on a Figure block, the `code-now` digit and the firmware's five lines set beside them; the poe as
   the course's activity. It loses all motion and every control.

Nothing is made twice: the program of §3b is the same text in the target, in case 1 and in the handout.

## 14. Findings for the owner

**Decided, 2026-12-22** (owner in the chat: *"Apply all recommended"*; the brief page's boxes left empty). F-c1-1 (a) applied (statement: *"…at or near the boundary between the two indicated values, and noise carries it across."*); F-c1-2 applied as the brief page put it (*"…and moves one at 2047.5 on only one sample in ten."*; *"on every other sample"* was not on the page and is not added); F-c1-3 (a): the options unchanged, the bench's two labels and the tip; F-c1-4 (a): the 89-word `[[reveal]]` paragraph is in the Flow; F-c1-5 (a): three fences, no word changed; F-c1-6 (a), F-c1-7 (a) (seed 673), F-c1-8 (a). Where the text below says *open*, *awaits* or *nothing is changed until the owner answers*, read it as the record of what was asked: `en.md` now carries every decision, and nothing in this section is open.

Nothing here is changed in `en.md` until the owner answers. Three are **accuracy** findings (they go to
`.claude/tracking/ACCURACY.md` as open, by the lead, and block the card until decided).

- **F-c1-1 (accuracy, A6) — the statement names the boundary and leaves out the noise.** *"It happens when the actual
  value sits at the boundary between the two indicated values."* On the bench the input exactly on the boundary with no
  noise gives a steady 2048 (s3 at 2048.0: ⌊2048.0⌋), and a tenth of a step under it, with 0.3 LSB of noise, flips on
  37 % of the samples; with 1 LSB of noise the digit moves wherever the value sits. The card's own answer and harvest say
  *"noise, and a value that sits between two codes"*; the statement, read alone, gives half of it. Options:
  - (a) the statement gains the other half: *"It happens when the actual value sits at or near the boundary between the
    two indicated values, and noise carries it across."* (+8 words) (**recommended**: the statement then says what the
    poe's answer says);
  - (b) the statement unchanged; p5 of the Flow gains *"…and the noise carries it back and forth"* after *"like ours"*;
  - (c) keep both: the poe's answer and explain carry the noise.
- **F-c1-2 (accuracy, A6) — the explain's *"barely touches one at 2047.5"*.** With 0.3 LSB of noise at 2047.5, 9.6 % of
  the samples leave the code (4.78 % each side; 98 of the run's 1,000) and consecutive readings differ 17.7 % of the time,
  against 50 % at 2048.0. The bench shows two 4.9 % bars and a digit that still flips now and then; the PLAN's own Drive
  says *"mostly stops"*. Options:
  - (a) *"…so the same noise bobbles a reading at 2048.0 on every other sample and moves one at 2047.5 on only one sample
    in ten."* (**recommended**: the numbers the room has just seen);
  - (b) *"…and far less often one at 2047.5."*;
  - (c) keep *"barely touches"*.
- **F-c1-3 (accuracy, A6, minor) — the first distractor can be read as true.** *"The input is changing a little after
  all"*: the model adds the noise before the converter, so what the converter samples does change a little, and the
  reveal's dots show it. The intended reading is that the quantity being measured is not steady. Options:
  - (a) the options unchanged; the bench keeps the two apart by name (*the input: 2047.9 LSB, steady* for the line, *what
    the converter samples: the input with its noise* for the dots) and the tip asks *"what is changing, the quantity or
    what rides on it?"* (**recommended**: a poe is never scored, and the discussion it opens is the card's point);
  - (b) the distractor becomes *"The quantity being measured is drifting after all"*;
  - (c) keep, with no label or tip.
- **F-c1-4 — the reveal and S7's harvest have no words in the Flow.** After `[[pause]]` the Flow goes to p5. Nothing
  scripts the PLAN's reveal (*"σ to 0 and the digit freezes; σ back to 0.3 and it bobbles; input to 2047.5 and it
  calms"*), the rest of the Drive (σ = 1; 2048.0) or the harvest. Options:
  - (a) the owner adds one paragraph after `[[pause]]`, a draft for the owner's own words: *"[[reveal]] Watch the noise.
    I take it away, and the digit freezes. I put it back, and it bobbles again. More noise, and the code wanders over six
    values. Now the same small noise, with the input moved to the middle of a code: it calms. And right on the boundary:
    half and half. Yesterday, on the meter, there was a last digit that would not sit still, and we filed it as a reading
    error. Here is what it is: noise, and a value that sits between two codes."* (89 words, 0.68 min, already in §2's
    table; each sentence is one step of §4a, the last two the harvest verbatim) (**recommended**);
  - (b) no Flow change: the presenter speaks the strip's suggested words (§4a) and the harvest unscripted;
  - (c) the reveal's three moves only (σ 0, σ 0.3, 2047.5); σ = 1 and 2048.0 left to Study (the owner's to cut, not
    ours).
- **F-c1-5 — the card as three slides, the first look before the question.** The Flow has `[[demo]]` before `[[ask]]`,
  and the PLAN's Drive starts at σ = 0. Specified: the bench opens with the firmware's five lines and the codes alone
  (s0, s1: the digit moves, nothing explains it), the poe takes the wall, then the statement's slide carries the bench
  again from s2 (the PLAN's Drive as the reveal, σ = 0 first). The one Flow fence becomes three (no word changed): p1–p2
  after the bench's first block, p3–p4 after the poe, p5–p6 (and the reveal of F-c1-4) after the statement. Options:
  (a) as specified (**recommended**: the question has something to be asked about, and the answer is not on the wall
  before it); (b) the bench only after the poe, the first look dropped (the `[[demo]]` then shows nothing before the
  question); (c) the whole Drive before the poe, σ = 0 first (the sliders then give the answer away: not recommended).
- **F-c1-6 — the program is Python, and its words are English.** The bench runs Python today (C is planned after its
  first release), and a program's text is one string in the work. Specified: the model and its five firmware lines in
  Python, comments and printed words in English in both languages, everything else on the stage in `en` and `fr`.
  Options: (a) as specified, with the question of translated program text put to the Benches lane (§12 (h))
  (**recommended**); (b) no program on the wall at all, the picture alone (the card then shows no firmware, against D1);
  (c) wait for the C profile.
- **F-c1-7 — the seed is chosen.** Seed 673 is the first seed, counting up from 0, whose 1,000 samples show what the
  PLAN's Drive says at every state (§8). An unchosen seed (0) gives 63.3 and 36.6 % with one stray 2049, and seven codes at σ = 1.
  Options: (a) seed 673, said in the tip and open to change in Edit (**recommended**: the wall agrees with the card, and
  the scatter is taught, not hidden); (b) seed 0, and the PLAN's *"six show"* read as *"six bars stand out"*; (c) the
  exact shares drawn instead of a run (no run on the wall: not recommended on a Coding Bench).
- **F-c1-8 — Proposals**: the work's title and labels and every FR draft (§3); the two layers (§3c); the 16-sample play
  at 4 a second and the time-scale note (§4b); 120 dots at 5 px a sample; the slider ranges (2044.0–2050.0 by 0.1; 0–1.50
  by 0.05); the eight `say`s (§4a); the teacher tip (§7d); the three explore tasks (§7e); the on-bench labels of §8;
  `allow` (Edit on the two programs, no trace). Options: (a) all (**recommended**); (b) all but the explore tasks; (c)
  none.
- **F-c1-9 — Time, reported only**: the card **3.1 min, 1.9 on the bench** (§2); the module's Flow 1,149 words = 8.8 min,
  ≈ 24 of 35 min by the brief. Nothing trimmed.

## 15. Acceptance: how we know it is built right

- The work opens with no refusal from the bench's checker; `bobble-run` passes the profile's static check at
  `python-p3@1` and ends `done` inside 66,000 steps.
- At the defaults the program prints the three lines of §8; at each state of §4a the stage's bars read the shares of §8's
  right-hand column to the decimal (63.1 and 36.9; 100.0; 3.1, 15.4, 35.1, 34.2, 10.9, 1.3; 4.9, 90.2, 4.9; 49.9 and
  50.1), and the first 16 codes are 2047 ×7, 2048, 2047, 2048, 2048, 2047, 2047, 2048, 2047, 2048 at the default state.
- Every dot lies in the band of its code; the band of code c runs from c to c + 1; at σ = 0 every dot is on the dashed
  line; at 2048.0 the line lies on the edge between 2047's band and 2048's.
- The input slider at 2048.0 with σ = 0 shows a steady 2048, and at 2047.9 a steady 2047.
- Before the stop `b-open` the wall shows no dashed line, no dot and no slider; the poe fires after s1 and before the
  statement.
- The wall runs nothing: with the leader's device stopped, the wall holds its last state.
- B1 one change a stop; B2 only the dots, the code and the bars move; B3 s0 first; B4 eight stills; B5 a `say` a stop, EN
  and FR; B6 the arriving code's bar lit, the input's label riding its line; B7 two movers at most; B8 nothing flashes;
  B9 the reveal waits for the poe; B10 the explain; B11 two sliders, free after s7; B12 the presenter paces the wall;
  B13 only values and labels on the stage; B14 shares at their bars; B16 picture, printed text, sliders; B17 one vertical
  axis for the input, the samples and the histogram; B20 the strip's title and tip.
- C2 at 1920 × 1080 and 1024 × 768 (§10); C3 every state lands whole; C4 dot against ring; C5 keys; C6 at 320 px the
  histogram as rows; C7 no frame after a play has landed; C8 the print form.
- D, Coding rows as §8: the bench's output equal to the reference's, byte for byte, at the five states.
- E1–E6 for the built part, both themes, EN and FR.
- The stand-in (§13) checked on the lecture laptop if it is used.
- **Six gates (this spec, 2026-12-22)**: (1) realism: the course's own converter (12 bits, 3.3 V, truncating), a read
  loop as firmware writes it, noise of a real size; what the model leaves out is named (§9), no brand anywhere ✓;
  (2) science: noise crossing a code edge, the truncating bands, independence and equal steps stated on the stage; three
  points in the owner's text raised, not fixed (F-c1-1 to F-c1-3) ✓; (3) maths: every share recomputed (62.92, 36.93,
  0.13; the eight at σ = 1 and their 95.3 %; 90.44 and 4.78; 49.96), the run's counts read off the bench's own machine
  and equal to the reference's, the Flow's 152 and 1,149 words, the 3.06 and 1.91 min; our own 95.6 % corrected ✓;
  (4) visualization: where the value sits and how wide the noise is on one axis, the firmware's view first and the cause
  under it second, the same samples sliding against the edges ✓; (5) consistency: the PLAN's numbers to the digit, the
  approved `draw1` (its colours, its 120 dots, its sliders' steps), one stream for cards 1 and 2, teal for the
  microcontroller's samples ✓; (6) design: one slider row with words, symbol and value, labels in their bands, a phone
  layout, EN and FR drafted ✓ on paper, to check on the built stage. **Spec-ready (2026-12-22)**: every finding and proposal of §14 is decided and applied; the build is asked of the Benches lane by crossing.
