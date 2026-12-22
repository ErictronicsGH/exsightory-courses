```yaml
id: D2-030-05-rss-independent-noise
card: "Independent noise adds as root-sum-of-squares"
module: notes/Day02/030-noise/en.md
bench: Maths (the Graph instrument)   # the PLAN's "Equation": since 2026-12-22 the Maths Bench's Graph (owner, D2 on the U021 brief); the PLAN's second bench, Coding, is below
library: "rss-two-sources: one Maths work (`.benchmaths`, format 1), one Graph `rss` (the total √(v₁² + v₂²) against the second source, between the larger source alone and the plain sum, both sources on sliders, a four-stop `demonstration`), with the triangle-and-bars picture asked of the Benches lane (§12 G1) · and part `rss` of the codebook library `noise-bobble` (Coding Bench, `.codebook`, format 1, `python-p3@1`; owner, D1 on the U021 brief: one library for cards 1, 2 and 5, parts `bobble`, `threshold`, `rss`): three runs of one program, source 2 at 0, 3 and 9 LSB"
dimensions: 2D
stand_in: "Maths: the Graph alone (its curves, the two dashed cursor lines and the demonstration's captions all exist in the format today), without the triangle and bars until G1 lands · Coding: none needed, the three cells of §3b run today as text output (verified in the bench's own Python machine, §8)"
optional_benches: [Coding]        # not optional: the PLAN's second bench and the POE's reveal (§1); listed here because the template has one target
real_thing: "two independent Gaussian noise voltages meeting at one node, combined as RMS values; and the course's MCU converter (12 bits, 3.3 V, truncating, LSB 805.66 µV) reading a steady input at 2047.9 LSB with 3 LSB RMS (2.417 mV) of noise per source"
minutes: 1.5                      # on the benches: the three runs and the Graph's three stops (§2)
card_minutes: 2.7                 # the whole card, the poe included (§2)
status: spec-ready                # owner 2026-12-22: every recommended option (§14); the build is asked of Benches by crossing
learner_action: poe               # the PLAN's ASK, before the statement
predictions: []                   # none added: the PLAN's poe is the prediction, and the runs reveal it
seeds: []                         # no SEED or HARVEST in this card's PLAN
key_variable: "the second source against the total: equal sources give √2 = 1.41 times one, not 2; at three to one the total is 1.05 times the larger alone"
time_scale: "none (no process in time): each run is a computation of 20,000 samples (about 2 s; at card 2's 1,000 samples a second they would take 20 s); the Graph's stops move one slider for about 3 s, a presenter's move"
steps: 7                          # c0–c2 on the Coding Bench, g0–g3 on the Graph
```

**Written 2026-12-22 (U021)** after the owner's choices on the U021 brief (*"Apply all recommended"*): **D1** (one codebook
library `noise-bobble` for cards 1, 2 and 5), **D2** (*"card 5 the total against v₂ with the triangle as its picture.
Crossings for what is missing (… the triangle)"*) and **F7** (applied to the PLAN: the Coding run at **3 LSB per source**).
The accepted sketch is the brief page's card 5 (`bench-work/previews/u021-preview.html`, `draw5`): v₁ and v₂ as the legs of a
right triangle, the total as its hypotenuse, beside three bars on one scale (the larger source, the root-sum-of-squares, the
plain sum *"only if fully correlated"*), two sliders and three readouts (*total*, *times the larger source*, *plain sum*).
Everything here beyond the PLAN is marked **Proposal** and listed in §14.

**What the two benches offer, as read in source on 2026-12-22** (read-only, `C:\ExSightory\src\exsight-benches\benches`):

*Maths Bench, the Graph* (`maths/work/maths.schema.json`; `maths/src/work/index.js`, `checkGraph` l. 372–451; ES-Tools
`teach/demo.ts`; package 0.2.0 of 2026-12-21). As `D2-030-03-thermal-noise-floor.md` lists it, plus what this card uses:

- **`curves`** `{ id, expr, domain?, from?, label?, dashed? }`: `expr` a function of `x` and the parameters (`sqrt`, `abs`,
  `min`, `max` are read by `math/expr`), or `x = g(…)` with no x on the right (an upright that follows a parameter), or a
  relation. `domain` is two **numbers**, never an expression. Hues are the bench's, by the curve's place in the list.
- **`params`**: one lower-case letter each (never `x` or `e`), `{ value, min, max, step, unit?, hold? }`; **`aliases`** name
  `x`, `y` and each parameter in English and French (≤ 40 characters) with a unit (≤ 12).
- **`points`** `{ id, x, y }`: fixed numbers, a capital letter each; **`references`**: a level or an upright at a fixed number.
  Neither follows a parameter.
- **`play`**: one per graph, `{ kind: sweep, param, from, to, seconds, marks? }`.
- **`demonstration`** `{ instrument, twinPart, derived?, expand?, animation: { parts, stops }, stops }`: the animation's stops
  move parameters (`motions: [{ part, change: vary, param, to }]`), and each teaching stop's `caption` `{ en, fr }` is filled
  from the parameters and the `derived` expressions through `{name}` references: at most 130 letters and two sentences a
  language, **no typed number** (ES-Tools `teach/demo.ts`, `CAPTION_MAX_LETTERS`, `checkDemo`); a stop may carry `controls`
  (the parameters free at it, each within a range) and a `checkpoint`.
- **`readouts`**: kind `rms` only (the RMS of a curve over a window of x). **`panels.note`**: 400 characters, en and fr.
- **No drawing primitive**: no segment, polygon, bar or label placed by parameters; no equal-scale axes on request. A
  `scene` is one of the bench's own eleven setups (`fountain`, `hookes`, `taxi` …), each tied to a model of the same name.

*Coding Bench* (`coding/work/codebook.schema.json`; `coding/src/work/cells.js`, `profiles.js`, `src/book/book.js`,
`src/run/calls.js`; ES-Tools 0.103.1 `code/python-check.ts`, `python-modules.ts`, `python-machine.ts`; package 0.1.0):

- **A notebook of cells**: `note`, `section`, `code`, `predict`, `question`, `blanks`, `fix`, `parsons`, `tracetable`,
  `challenge`. A `code` cell has `source`, `inputs`, `editable`, `reveal`, `pins`, `label`, `presenter`, `presenterRun`.
- **The language is Python**, three profiles; `python-p3@1` alone has modules: `math`, `random`, `time`. **`random.gauss`
  and `random.normalvariate` are not offered** (`python-modules.ts`, `ABSENT`: reaching one stops the run as unsupported);
  `random.seed(int)`, `random.random()` are the reference's Mersenne Twister, the same digits on every device. C is planned
  after Python and QBasic (the bench's specification, § B.5).
- **Each cell's program runs alone**: `book.js` opens a fresh machine with that cell's `source` (l. 1021); no names carry
  from one cell to the next, and a work's `files` are not handed to a run. A local module cannot be imported.
- **A program prints text**; `stage.kind` is `none` only (a plot stage is the bench's COD14, not built). `controls`
  (a variable bound to a slider, a number or a choice) are in the format and its checker, with **no reader** in `src/book`.
- **`budgets.steps`**: 100 to 10,000,000 a run in the format (1,000,000 when unsaid; the machine's own ceiling is 50,000,000).
- **`recorded`**: each code cell's output baked at publish under its source's digest; a cell's run is a stop of the story.

## 1. What the room must understand

- **Statement** (verbatim): *Truly independent noise sources cannot be combined in a linear, additive way. They combine as the
  root of the sum of their squares (RSS).*
- **SHOW** (verbatim from the PLAN): *Equation — v_total = √(v₁² + v₂²) with two dials (D1·020's RSS card, reused). Then
  Coding Bench `bobble` with a second, independent seeded noise source and a measured-σ readout, run at 3 LSB per source so
  that the converter's own step does not mask the rule.*
- **Drive** (verbatim): *v₂ = 0 → v₂ = v₁ (measured σ 1.41 × one source) → v₂ = 3·v₁ (3.16 × v₁: the smaller one nearly
  vanishes).*
- **Look for** (verbatim): *equal sources giving √2, not 2.*
- **Status** (verbatim): *ready (Equation) · needs Coding Bench: `bobble` with a second noise source and σ readout*
- **Bench and library.** Two **benches**: the Maths Bench (its Graph instrument, the PLAN's *Equation*) and the Coding Bench.
  The **libraries**: the Maths work `rss-two-sources`, and part `rss` of the codebook `noise-bobble` (the same converter
  model as its parts `bobble` and `threshold`, cards 1 and 2: 12 bits, truncating, the input in LSB, Gaussian noise added
  before the converter; those parts are specified in `D2-030-01-…` and `D2-030-02-…`).
- **D1·020's RSS card, reused** (A4). The room met the rule in D1·020 *"Stacking tolerances along the chain"*, whose built
  demonstration (the Animation library `root-sum-squares` 0.2.0, stop `squares`) draws two errors **at right angles**: the
  first along, the second up from its end, a right-angle mark, the hypotenuse as the root of the sum of the squares, and
  under it the two *lined up* against the result on one scale; its second stop's caption already says *"Like independent
  noise sources, they cannot simply be added: they combine as RSS"*. This card reuses that picture's layout and its two
  inks for the two ideas (RSS, lined up) with the PLAN's symbols v₁, v₂, v_total (§3a, F-c5-6).
- **Insight**: *two independent noise sources of the same size make 1.41 times one of them, not twice; and when one is three
  times the other, the total is only 5 % more than the larger one alone, so the largest source is the one worth fixing.*
- **Kind of knowledge**: *a relation between quantities* (the total against the second source) and *a contrast between two
  states* (independent: root-sum-of-squares; fully correlated: the plain sum). Card test → Equation/Graph. B17 applies (the
  three curves on one pair of axes; the three bars on one scale). B15, B18, B19 do not.
- **Why these benches, and why not a still.** The Coding run is the evidence: the same converter the room watched bobble on
  card 1 is given a second source, and the spread of its codes is measured, not asserted. The Graph is the rule: moving
  the second source from 0 to v₁ to 3·v₁ shows the total leave the first source, stand between the larger source and the
  plain sum, and then hug the larger source; a still shows one of those three states. The triangle is why: two things at
  right angles do not add in length.
- **Can the Graph draw the triangle?** No (§12): it draws functions of x; a `domain`, a point and a reference line are fixed
  numbers, so no side can follow a slider, no side can be labelled with its value, the axes have no promised equal scale
  (without it the long side's length is not the total), and there are no bars. Expression tricks (a line that is undefined
  outside 0 to v₁) would be a lookalike, which the quality bar refuses. The Graph draws *the total against v₂*, exactly and
  from its formula; the triangle and the three bars are **a picture asked of the Benches lane** (G1; F-c5-4 (a)).
- **Key variable**: the second source v₂, read against the total (and the total against the larger source alone).

## 2. Time

The card's Flow is **112 words** in one fence (counted from `en.md` 2026-12-22 with the brief's `wc.mjs`: whitespace tokens,
cue markers removed): p1 *"We met root-sum-of-squares on Day 1 (020)…"* 23, p2 the `[[ask]]` 21, p3 `[[pause]]` 0, p4 *"Noise
signals in electronic circuits are errors…"* 68. p2 is the poe's question, counted in the activity. The Flow has **no
`[[demo]]` and no `[[reveal]]`**: nothing scripted is spoken over either bench (F-c5-2), so the presenter's lines over the
runs and the Graph are unscripted and estimated here.

| Beat | Minutes | Source of the number |
|---|---|---|
| p1 (23), spoken as the poe's card opens | 0.18 | 23 ÷ 130 |
| The poe: p2 the question (21), the answer window, the tally (p3 `[[pause]]`) | ≈ 1.0 | the U021 brief's figure for a poe, question included |
| c0–c2: the codebook opens (≈ 3 s), three runs (≈ 2 s each), the presenter's lines (unscripted, ≈ 60 words: *"One source alone: 3.01 steps. Both: 4.25, which is 1.41 times. And with the second three times larger: 9.49, against 9.00 for the larger alone."*) | 0.61 | 60 ÷ 130 + 9 s |
| g0: the Graph opens at one source (≈ 2 s; unscripted, ≈ 12 words) | 0.13 | 12 ÷ 130 + 2 s |
| g1 held: p4 *"Noise signals in electronic circuits are errors…"* (68) | 0.52 | 68 ÷ 130 |
| g2: the second source moves to 3·v₁ (≈ 3 s; unscripted, ≈ 25 words) | 0.24 | 25 ÷ 130 + 3 s |
| **Card total / of which on the benches** | **2.7 / 1.5** | 2.68 / 1.50 |

p4 (68 words, 0.52 min) is spoken over a **held** state (B13): the Graph at two equal sources. With F-c5-2 (a) the 96 drafted
words replace the ≈ 97 unscripted ones: the card stays 2.7 min. Run time is from the bench's own machine in Node on the
development machine (1.2 to 7 s for one run of 4,092,774 steps, by load): **to measure on the lecture laptop**; if a run
takes more than about 3 s there, the recorded output stands (§13).

**Module check** (D2·030 `targetMinutes: 35`). The module's Flow is **1,149 words = 8.8 min** (cards 152, 75, 330, 150, 112,
210, 120; `wc.mjs`, 2026-12-22). The U021 brief estimated ≈ 24 min for the module with its activities and bench moves; this
card's share there was ≈ 2.5 min, here 2.7. The module stays well inside 35 min. Only `D2-030-03` (4.5 min) existed when
this was written, so the module's sum by specs is the lead's to make. Reported, not trimmed.

## 3. The scene: what is on the benches

### 3a. The Maths work `rss-two-sources` (the PLAN's Equation)

One instrument, `rss`, kind `graph`; `numbers: { places: 2 }`; `level.profile: advanced`; `preview.instrument: rss`.

| Field | Content | Source |
|---|---|---|
| `title` | *Two independent noise sources* · FR *Deux sources de bruit indépendantes* | the statement |
| `window` | `x: [0, 6]`, `y: [0, 8]`, both linear, in µV | covers every slider setting: the plain sum's most is 2 + 6 = 8 |
| `params.a` | `{ value: 1, min: 0.5, max: 2, step: 0.1, unit: "µV" }`: the first source v₁ | the sketch's first slider (1.0 µV, card 3's scale: 10 kΩ over 10 kHz is 1.29 µV); its range narrowed from 0.5–4 so that nothing leaves the window |
| `params.b` | `{ value: 0, min: 0, max: 6, step: 0.1, unit: "µV" }`: the second source v₂, the dial the Drive moves | the PLAN's *"two dials"*; 3·v₁ reachable for every v₁ |
| `aliases` | `x`: *Second source (v₂)* · *Seconde source (v₂)*, µV · `y`: *Total noise* · *Bruit total*, µV · `a`: *First source (v₁)* · *Première source (v₁)*, µV · `b`: *Second source (v₂)* · *Seconde source (v₂)*, µV | sliders named in words with the symbol in parentheses (memory: sliders side by side) |
| `curves[0]` `total` | `expr: "sqrt(a^2 + x^2)"`, label *Independent: √(v₁² + v₂²)* · *Indépendantes : √(v₁² + v₂²)* | the PLAN's v_total = √(v₁² + v₂²); first, so the tracer rides it |
| `curves[1]` `sum` | `expr: "a + x"`, `dashed: true`, label *Plain sum v₁ + v₂: only if fully correlated* · *Somme simple v₁ + v₂ : seulement si totalement corrélées* | the statement's *"linear, additive way"*; the sketch's third bar |
| `curves[2]` `larger` | `expr: "max(a, x)"`, label *The larger source alone* · *La plus grande source seule* | the sketch's first bar; the Drive's *"the smaller one nearly vanishes"* |
| `curves[3]` `now` | `expr: "x = b"`, `dashed: true`, label *The second source, where its slider is* · *La seconde source, là où est son curseur* | the dial's place on the x axis (stands in for a marker, G5) |
| `curves[4]` `level` | `expr: "sqrt(a^2 + b^2)"`, `dashed: true`, label *The total there* · *Le total à cet endroit* | the total read across to the y axis |
| `panels` | `off: ["whatif"]`; `note`: *Two independent noise voltages, as RMS values. Solid: their total, √(v₁² + v₂²). Dashed: the plain sum, which only fully correlated sources reach. For n independent sources all the squares add: √(v₁² + v₂² + … + vₙ²). Not for sources that share a cause.* · FR *Deux tensions de bruit indépendantes, en valeurs efficaces. Trait plein : leur total, √(v₁² + v₂²). Tirets : la somme simple, que seules des sources totalement corrélées atteignent. Pour n sources indépendantes, tous les carrés s'additionnent : √(v₁² + v₂² + … + vₙ²). Pas pour des sources qui partagent une cause.* (**Proposal**, F-c5-7) | A6: RMS, independent, two of the Flow's n |
| `locks` | `["window", "curves"]` | the sliders stay free in Study |
| `demonstration` | `instrument: rss`, `twinPart: curve`, `derived: { t: "sqrt(a^2 + b^2)", s: "a + b", m: "max(a, b)", r: "sqrt(a^2 + b^2)/max(a, b)" }`; four stops (§4a): `one` (b = 0), `equal` (`vary` b to 1), `three` (`vary` b to 3), `yours` (`controls: { a: {min 0.5, max 2}, b: {min 0, max 6} }`) | the PLAN's Drive |

**The picture beside the Graph** (G1, asked of the Benches lane; the sketch's `draw5`, in D1·020's layout), bound to the same
`a` and `b`:

- **The triangle**: v₁ drawn along, v₂ up from its end, a right-angle mark at the corner, the total as the long side. One
  scale for all three sides, stated by a scale bar (*1 µV*), **constant through the guided stops** (sized for v₂ = 3·v₁;
  the sketch rescaled as v₂ grew, which made the first source seem to shrink: fixed here, memory *one scale per scene*). Each
  side carries its tag and value: *v₁ = 1.00 µV*, *v₂ = 1.00 µV*, *total = 1.41 µV*. At v₂ = 0 only the first side is drawn.
- **Three bars on the same scale as each other** (memory *visual accuracy: same scale*): *the larger source* · *root-sum-of-
  squares (independent)* · *plain sum (only if fully correlated)*, each with its value (FR *la plus grande source* · *racine
  de la somme des carrés (indépendantes)* · *somme simple (seulement si totalement corrélées)*).
- **Inks** (**Proposal**, F-c5-6): the long side and the RSS bar in D1·020's RSS ink, the plain-sum bar in D1·020's *lined up*
  ink, the two sources in two further inks; each ink has its tag as second channel (C4).

**Meet the parts** (B3): g0 is the Graph at v₂ = 0: one source, the total equal to it, the plain sum and the larger source
starting from the same point. **Values beside their element** (B14, B16): the demonstration's caption (filled from `t`, `s`,
`r`), the sliders' values, the picture's tags and bars; in Study the tracer on `total` (x, y). **Colours and their second
channel** (C4): the Graph's hues are the bench's; the three curves are told apart by position (the total always between the
other two), by dash (the plain sum) and by their legend words; the two cursor lines are dashed, one upright, one level.

### 3b. Part `rss` of the codebook `noise-bobble` (the PLAN's Coding Bench)

The library `noise-bobble` (one `.codebook`, `profile: { id: python-p3, version: 1 }`, `languages: [en, fr]`,
**`budgets.steps: 5000000`** at least: one `rss` run takes 4,092,774 steps and the default million would stop it). Its parts
`bobble` and `threshold` are cards 1 and 2's. Part `rss` is six cells:

| Cell `id` | `kind` | Content |
|---|---|---|
| `rss` | `section` | `title`: *Two noise sources at once* · *Deux sources de bruit à la fois* |
| `rss-about` | `note` | `text` EN: *The same converter as before: 12 bits, truncating, a steady input at 2047.9 LSB. Two independent Gaussian noise sources are added before it. The program takes 20,000 samples and prints the standard deviation (sigma) of the codes with source 1 alone, with source 2 alone and with both. `ratio` is both together over the larger one alone. One seeded run: another seed moves the last digit by about 0.01.* · FR: *Le même convertisseur qu'auparavant : 12 bits, par troncature, une entrée stable à 2047,9 LSB. Deux sources de bruit gaussien indépendantes sont ajoutées avant lui. Le programme prend 20 000 échantillons et affiche l'écart-type (sigma) des codes avec la source 1 seule, avec la source 2 seule, puis avec les deux. `ratio` est le total divisé par la plus grande seule. Une exécution à graine fixe : une autre graine déplace le dernier chiffre d'environ 0,01.* (**Proposal**, F-c5-7; the last sentence is the A6 label) |
| `rss-one` | `code` | the program below with `SIGMA_2 = 0.0`; `label` *Source 2 off* · *Source 2 éteinte*; `editable: false` |
| `rss-equal` | `code` | the program with `SIGMA_2 = 3.0`; `label` *Two equal sources* · *Deux sources égales*; `editable: false` |
| `rss-three` | `code` | the program with `SIGMA_2 = 9.0`; `label` *One three times the other* · *L'une trois fois l'autre*; `editable: false` |
| `rss-try` | `code` | the program with `SIGMA_2 = 3.0`, `editable: true`; `label` *Your turn* · *À vous* (**Proposal**, §7e) |

The program (30 lines; the three cells differ in line 4 alone). It holds its own copy of the converter and the noise, since
no cell can use another's names (§12 C3), and makes its Gaussian samples by Box–Muller from two uniform numbers, since
`random.gauss` is not offered (C2). It seeds itself, so the work's `seed`, which is cards 1 and 2's to choose, does not move
its digits. Its comments and printed labels are kept to symbols and units, the same in English and French, because a
cell's `source` is one string, not one per language (C7).

```python
import math, random

SIGMA_1 = 3.0     # LSB
SIGMA_2 = 3.0     # LSB
N = 20000

def noise(sigma):                     # Box-Muller
    u, v = 1.0 - random.random(), random.random()
    return sigma * math.sqrt(-2.0 * math.log(u)) * math.cos(2.0 * math.pi * v)

def adc(x):                           # 12 bit: code = floor(x), x in LSB
    return max(0, min(4095, math.floor(x)))

def spread(codes):                    # sigma
    mean = sum(codes) / len(codes)
    return math.sqrt(sum([(c - mean) ** 2 for c in codes]) / len(codes))

random.seed(217)
one, two, both = [], [], []
for i in range(N):
    n1, n2 = noise(SIGMA_1), noise(SIGMA_2)
    one.append(adc(2047.9 + n1))
    two.append(adc(2047.9 + n2))
    both.append(adc(2047.9 + n1 + n2))

larger = spread(two) if SIGMA_2 > SIGMA_1 else spread(one)
print("sigma 1:  ", format(spread(one), ".2f"), "LSB")
print("sigma 2:  ", format(spread(two), ".2f"), "LSB")
print("sigma 1+2:", format(spread(both), ".2f"), "LSB")
print("ratio:    ", format(spread(both) / larger, ".2f"))
```

What each run prints (run in the bench's own machine, §8), the same on every device:

| Cell | `sigma 1` | `sigma 2` | `sigma 1+2` | `ratio` |
|---|---|---|---|---|
| `rss-one` (v₂ = 0) | 3.01 LSB | 0.00 LSB | 3.01 LSB | 1.00 |
| `rss-equal` (v₂ = v₁) | 3.01 LSB | 3.01 LSB | 4.25 LSB | **1.41** |
| `rss-three` (v₂ = 3·v₁) | 3.01 LSB | 9.00 LSB | 9.49 LSB | 1.05 |

Both sources draw their numbers in the same order in every run, so source 1's 20,000 samples are the same in all three: the
only thing that changes between runs is source 2's size, which is the Drive.

**Meet the parts** (B3): c0, source 2 off: the program, its three settings (lines 3–5) and the converter the room knows.
**Values beside their element**: the four printed lines under their program. **Colours**: the bench's own code colours; no
meaning is carried by colour.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

The card as **three slides** (**Proposal**, F-c5-3 (a)): the poe (before the statement) · the codebook at part `rss` · the
statement with the Maths work. The measurement comes first because the PLAN's reveal is *"the Coding Bench's measured σ with
both sources on"*: a Graph shown before it would give 1.41 away. The Flow's one fence then becomes three, no word changed:
p1–p3 after the poe; the reveal's words, if the owner adds them (F-c5-2), after the codebook; p4 after the Maths work.

| # | id | Flow paragraph (first words) | What changes (the `say`, or the caption) | Overlay for the room | Presenter's control |
|---|---|---|---|---|---|
| — | the poe | p1 *"We met root-sum-of-squares on Day 1 (020)…"*, p2 `[[ask]]` *"Two truly independent noise sources of equal size…"*, p3 `[[pause]]` | (§7a) | the poe's card | the activity |
| 0 | `rss-one` | (unscripted; F-c5-2) | One source alone: the codes spread by 3.01 LSB. | the four printed lines | Run (the stop) |
| 1 | `rss-equal` | (unscripted; the poe's reveal) | A second, equal source: 4.25 LSB, 1.41 times one, not twice. | the four printed lines | Next, Run |
| 2 | `rss-three` | (unscripted) | The second three times the first: 9.49 LSB against 9.00 for the larger alone, 1.05 times. | the four printed lines | Next, Run |
| 3 | `one` | (unscripted, as the slide opens) | caption: *One source alone: the total is the source itself, {t} µV.* · FR *Une seule source : le total est la source elle-même, {t} µV.* | the caption; the picture's one side | (the slide opens) |
| 4 | `equal` | p4 *"Noise signals in electronic circuits are errors…"* (held) | caption: *Two equal sources: {t} µV, {r} times one of them. The plain sum would be {s} µV.* · FR *Deux sources égales : {t} µV, soit {r} fois l'une d'elles. La somme simple donnerait {s} µV.* | the caption; the triangle; the three bars | Next |
| 5 | `three` | (unscripted) | caption: *The second is now the larger: the total is {t} µV, only {r} times the larger alone.* · FR *La seconde est maintenant la plus grande : le total vaut {t} µV, seulement {r} fois la plus grande seule.* | the caption; the triangle; the three bars | Next |
| 6 | `yours` | (Study and Scope) | caption: *Move either source. The total stays between the larger one and the plain sum.* · FR *Déplacez l'une ou l'autre source. Le total reste entre la plus grande et la somme simple.* | — | the sliders |

Filled, the captions read: `one` 1.00 µV; `equal` 1.41 µV, 1.41 times, 2.00 µV; `three` 3.16 µV, 1.05 times (§8). The
longest, the French `three`, is 107 letters filled (limit 130). Each animation stop also has its `title` and `changes`
(`one`: *One source* · *Une source*, *The first source alone.* · *La première source seule.*; `equal`: *Equal sources* ·
*Sources égales*, *The second source rises to the first.* · *La seconde source monte jusqu'à la première.*; `three`: *Three to
one* · *Trois pour une*, *The second source rises to three times the first.* · *La seconde source monte à trois fois la
première.*; `yours`: *Your turn* · *À vous*, *Both sliders are free.* · *Les deux curseurs sont libres.*).

Suggested words for the strip (B20): c0 *"One source: 3.01 steps of spread."*; c1 *"Both: 4.25. That is 1.41 times one, the
square root of two, not two."*; c2 *"Three to one: 9.49 against 9.00. The small one has almost vanished."*; g2 *"3.16 times
the first, but only 5 % more than the larger alone."*

### 4b. Motion, cues and stills

| # | Motion | Movers | Cue and its second channel | Hold | Reduced motion (C3) | Still |
|---|---|---|---|---|---|---|
| 0–2 | none (a run's four lines appear) | 0 | the printed lines under the cell just run; the cell's label | hold | same | c0, c1, c2 |
| 3 | none (the slide appears) | 0 | the caption; the single side | hold | same | g0 |
| 4 | the second source rises from 0 to v₁ (≈ 3 s, eased): the upright and the level move, the triangle opens | 1 (linked) | the caption; the right-angle mark; the RSS bar standing between the other two | hold | lands at v₂ = v₁ | g1 |
| 5 | the second source rises to 3·v₁ (≈ 3 s) | 1 (linked) | the caption; the long side nearly along the second source; the RSS bar just above the larger one | hold | lands at v₂ = 3·v₁ | g2 |
| 6 | the learner's own | 1 | the caption | hold | same | — |

Six wall stills (c0–c2, g0–g2), English and French.

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): on the wall the presenter (the codebook's stops and runs; the demonstration's stops); the wall paints
what the presenter's window sends and runs nothing (the Coding Bench's runs are the leader's alone; the Maths Bench's wall
following the presenter's parameters is its MTH12, planned). In Study Mode and Scope, the learner.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | Maths: the Graph at the current stop, the picture, the play bar. Coding: the current cell with its recorded output, the play bar |
| View (details) | everyone | Maths: the demonstration's stops; at `yours` the two sliders on one row, each named on top in words with its symbol and its value at the right (*First source (v₁)*, 0.5–2 µV, default 1; *Second source (v₂)*, 0–6 µV, default 0); the tracer; the Readings card with its table. Coding: the whole part, Run on each cell, the trace |
| Edit (session only) | everyone; a student's own copy | Maths: the sliders (window and curves locked). Coding: `rss-try` alone takes edits (`allow.cells: ["rss-try"]`, with cards 1 and 2's own); tools `run`, `reset` |
| Authoring (Course Studio) | authors | the `.benchmaths` work and the `.codebook`'s cells |

- **The presenter's strip** (B20): each stop's `say` or caption, the suggested words (§4a), the teacher tip (§7d), which for
  the codebook is each cell's `presenter` and `presenterRun` (≤ 600 characters each, never sent to a learner's device).
- **Study / Scope**: `yours` and `rss-try` (§7e), after the guided pass (B11).
- **Phone** (C6): Maths: the picture, then the Graph full width (never under 200 × 200 px, the bench's own least), the
  caption, the sliders one per line. Coding: the cell's label, its code (no line over 79 characters), the output under it.
- **Locked for this card**: the codebook slide and the Maths slide open only after the poe has closed (B9).

## 6. The frame

| Tile / panel | Used? | Selected item | List / contents |
|---|---|---|---|
| Maths: the Graph | yes | the caption's total | five curves, the legend in the Readings card's key |
| Maths: the picture (G1) | yes | *total = 1.41 µV* | the triangle's three tags; the three bars |
| Maths: play bar | yes | the stop's title | `one`, `equal`, `three`, `yours` |
| Maths: sliders | at `yours` | — | v₁, v₂ |
| Maths: What if, table | What if off; the table as the bench gives it | — | — |
| Coding: the notebook | yes | the cell run last | `rss-about`, the three programs, `rss-try` |
| Coding: play bar | yes | the cell's label | three run stops |
| Coding: trace | View only | — | not used on the wall (a run is four million steps) |

## 7. Thinking, not watching

- **7a. The PLAN's ASK** (verbatim): *poe (before the statement) — "Two truly independent noise sources of equal size meet at
  one node. Is the total twice either one?" · options: Yes, twice | About 1.4 times | The same as one | Anywhere from zero to
  twice · answer: About 1.4 times · reveal: the Coding Bench's measured σ with both sources on · explain: Independent noise has
  no fixed phase relation, so the powers add rather than the voltages, √(1² + 1²) ≈ 1.41, and only correlated sources can
  reach twice or cancel. · depth: understand · practice: analysing data.* It fires at p2, **before the statement** and before
  either bench is shown; **c1 reveals it** (`rss-equal`: 4.25 LSB against 3.01, ratio 1.41), with c0 run first as its
  baseline; g1 then shows why (√(1² + 1²)).
- **7b. Prediction points on the bench**: none added.
- **7c. After the reveal** (B10): the explain. In Study, done means the poe answered, the three cells run and `b` moved at
  `yours`.
- **7d. Teacher tip** (**Proposal**, F-c5-7; presenter only): *Expect "noise adds, so twice" and, from those who know the
  rule, "anywhere from zero to twice": that is the answer for sources whose correlation is unknown, and the question says
  truly independent. Why 3 LSB per source: the converter's own step is a third independent source, 1/√12 = 0.29 LSB. With
  3 LSB of noise it barely shows (√(3² + 0.29²) = 3.01, which is why the run prints 3.01 and not 3.00); with card 1's 0.3 LSB
  it dominates, and two equal sources would read about 1.1 times one, not 1.41. The same 0.29 LSB is why 9.49 over 3.01 is
  3.15 where the rule says 3.16. The run is 20,000 samples from one seed: another seed moves the last digit (about half of
  all seeds print 1.41, the rest 1.40 or 1.42). The rule is for RMS values: instant by instant the two voltages do simply
  add. Ask: if one source is three times the other, which one is worth your effort?*
- **7e. Explore** (B11; **Proposal**), after the guided pass. On the Graph at `yours`: (1) *Set the two sources equal, then
  halve one. How much does the total fall?* (from 1.41 to 1.12 times the larger: 21 %); (2) *How large must the second
  source be before the first adds less than 1 %?* (about seven times: √(1 + 1/49) = 1.010). In `rss-try`: (3) *Set both
  sources to 0.3 LSB and run. Why is the ratio no longer 1.41?* (it prints 1.09: the converter's step, §8); (4) *Set N to
  1000. Does the ratio still read 1.41?*

## 8. Faithfulness (the quality bar)

**Arithmetic** (Node, 2026-12-22; `exact.mjs`, `mc.mjs`, `scan.mjs`, `run.mjs` in the session scratchpad):

- **The rule**: √(1² + 1²) = √2 = **1.4142** (*"≈ 1.41"* ✓, *"About 1.4 times"* ✓); √(1² + 3²) = √10 = **3.1623** (*"3.16 ×
  v₁"* ✓); over the larger source, √10 ÷ 3 = **1.0541**: 5.4 % above it (*"the smaller one nearly vanishes"* ✓). Plain sums:
  2.00 and 4.00, 1.414 and 1.265 times the RSS.
- **The Graph at its stops** (a = 1): `one` t = 1.00; `equal` t = 1.41, r = 1.41, s = 2.00; `three` t = 3.16, r = 1.05,
  s = 4.00. On a 900 × 600 px plot the window gives 150 px a µV across and 75 px a µV up: at v₂ = v₁ the three curves stand
  31 px and 44 px apart; at v₂ = 3·v₁ the total is 12 px above the larger source (it is meant to be nearly on it).
- **Correlation** (the poe's fourth option and the explain): for two sources of RMS v and correlation ρ the total is
  v·√(2 + 2ρ): **0** at ρ = −1, **1.414 v** at ρ = 0, **2 v** at ρ = +1. So *"only correlated sources can reach twice or
  cancel"* ✓, *"Anywhere from zero to twice"* is the true answer for an unknown correlation and wrong for *"truly
  independent"* ✓, and the sketch's *"only if fully correlated"* for the plain sum ✓.
- **The converter and one source** (the course's model: 12 bits, 3.3 V, truncating, code = ⌊input in LSB⌋; LSB = 3.3 ÷ 4096
  = 805.66 µV, so 3 LSB = 2.417 mV). The standard deviation of the codes, exact, from the normal distribution's area in each
  code band, input 2047.9 LSB: one source of 3 LSB → **3.0139 LSB** (= √(9 + 1/12) = 3.01386: the step adds an independent
  1/√12 = 0.2887 LSB, itself by root-sum-of-squares); two of 3 LSB → **4.2525** (√(18 + 1/12)); 3 and 9 LSB → **9.4912**
  (√(90 + 1/12)); 9 LSB alone → **9.0046**. At 3 LSB and above these do not depend on where the input sits between two
  codes (the same to four decimals at 2047.4, 2047.5, 2047.9 and 2048.0).
- **The ratios on the codes**: both ÷ one = 4.2525 ÷ 3.0139 = **1.4110** (*"measured σ 1.41 × one source"* ✓); (3 and 9) ÷
  (9 alone) = 9.4912 ÷ 9.0046 = **1.0540** (1.05 ✓). (3 and 9) ÷ (3 alone) = 9.4912 ÷ 3.0139 = **3.1492**, that is **3.15**,
  not the rule's 3.16; against the nominal 3 LSB it is 9.4912 ÷ 3 = 3.1637. The PLAN's *"3.16 × v₁"* is therefore true of the
  sources and not of the measured ratio: **F-c5-1 (accuracy)**. The **3.17** written for this ratio in the U021 brief and in
  `ACCURACY.md` (D2·030-F7, *"codes: 1.41 and 3.17"*) is not reproduced by the exact calculation or by any run here: it is
  our own slip, for the lead to correct there (§14).
- **Why not 0.3 LSB** (F7's reason, re-run): at 0.3 LSB per source the codes' standard deviation is 0.4854 (one) and 0.5314
  (two) with the input at 2047.9, a ratio of **1.095** (the brief's *1.10*; it prints 1.09), and 0.3306 and 0.4942 at
  2047.4, **1.495**; 0.3 with 0.9 LSB reads **2.04** times the 0.3 alone at 2047.9. ✓ The rule is hidden by the step.
- **The run** (the program of §3b, run in the bench's own Python machine, ES-Tools 0.103.1 `createPythonMachine`, profile
  P3, through `run.mjs`): it is accepted by the profile's static check; each run takes **4,092,774 steps** (4,092,775 for
  `rss-three`), 205 a sample; with `random.seed(217)` and N = 20,000 the three cells print exactly the table of §3b
  (3.01 / 0.00 / 3.01 / 1.00; 3.01 / 3.01 / 4.25 / 1.41; 3.01 / 9.00 / 9.49 / 1.05), every digit equal to the exact value
  above rounded to two decimals, and the same whatever the work's `seed` (checked at 0 and 77). With both sources at 0.3 LSB
  it prints 0.49 / 0.49 / 0.53 / 1.09; at 5 LSB, 5.00 / 5.01 / 7.07 / 1.41.
- **How many samples for 1.41 to two decimals.** The measured ratio scatters around 1.4110 with a standard deviation of
  1.02 ÷ √N (Monte-Carlo over 200 to 1,000 seeds at each N, source 1's samples shared by the two measurements as in the
  program); it reads *1.41* when it falls in 1.405–1.415, 0.0060 below and 0.0040 above its expected value. So: N = 20,000 →
  **51 %** of seeds print 1.41 (checked with the bench's own generator: 306 of 600); 50,000 → 72 % (201 of 300);
  89,000 → 84 %; 160,000 → 91 %; **200,000 → 96 %**; 320,000 → 98 %. A run that shows 1.41 for 95 % of seeds needs about
  **200,000 samples**, which is 41 million steps with this program: four times the format's 10 million (§12 C5). So the
  card runs **20,000 samples from a chosen seed**, 217, the first of two in 600 for which all twelve printed numbers equal
  their exact values, and says so on the bench (the note's last sentence) and in the tip. To one decimal (*"About 1.4
  times"*, the poe's answer) every seed at every N from 10,000 up prints 1.4.

**Section D, Equation and Plot rows** (the Graph): [x] the expressions are the rule itself (√(a² + x²), a + x, max(a, x)), not
lookalikes; [x] symbols v₁, v₂ and v_total as the PLAN, the units carried (µV); D1·020 wrote E and e for errors in per cent,
this card v for noise voltages, as each PLAN does; [x] ranges real (0.5–2 µV and 0–6 µV: card 3's 10 kΩ over 10 kHz is
1.29 µV); [x] one worked value checked at a stated point (v₁ = v₂ = 1 µV → 1.41 µV); [x] no artefacts: `max(a, x)` has a
corner at x = a, drawn as a corner.

**Section D, Coding rows**: [ ] *compiles for the named MCU*: **excepted**: this is a model of the converter run by the
bench's Python machine (`python-p3@1`), not firmware; nothing on the card claims otherwise; [x] the numbers it prints are a
recorded run and the arithmetic above; [x] integer behaviour true to the model: codes are whole numbers clamped to 0–4095
(never reached here: 2047.9 ± 5 × 9.49 stays within 2000–2096); [x] no timing is claimed (the run is a computation).

**A1–A8** (on the owner's current text and on this spec): A1 ✓ (above; 1.41, 3.16, √(1² + 1²)); A2 ✓ the truncating converter
(`math.floor`), with **F-c5-1** raised for the 3.16 read on the codes; A3 ✓ (v₂ = 0; the input's place between codes; the
clamp; ρ = ±1; a finite run's scatter); A4 ✓ *"We met root-sum-of-squares on Day 1 (020) as a way of combining errors in a
budget"* against D1·020's *"Stacking tolerances along the chain"* (its statement, its Flow's *"Independent error terms, like
independent noise sources, cannot simply be added; they combine as RSS"*, and its built scene) ✓; *"`bobble` with a second …
source"* against cards 1 and 2's converter (truncating, 2047.9 LSB) ✓; A5 ✓ variances of independent sources add, for any
distribution; **F-c5-5** raised for the explain's *"no fixed phase relation"*; A6: the statement's *"cannot be combined in a
linear, additive way"* and the explain's *"the powers add rather than the voltages"* are true of RMS values (instant by
instant the voltages do add): the bench says *RMS* (the note) and the tip says it; the Flow's *"n independent noise voltage
sources"* is general where the bench shows two: the note gives the n-source form (F-c5-7); *"Noise signals in electronic
circuits are errors"* ✓ as D1·020 uses the word; A7 ✓ the rule is standard (variance of a sum of uncorrelated variables; the
uniform quantisation error's variance of 1/12 LSB², W. R. Bennett, *Spectra of quantized signals*, Bell Syst. Tech. J. 27,
1948); Box–Muller (Box and Muller, Ann. Math. Statist. 29, 1958); A8 ✓ (Section D above).

**Simplifications and their on-bench labels** (A6): *"as RMS values"*, *"which only fully correlated sources reach"*, *"Not
for sources that share a cause"* (the Graph's note); *"One seeded run: another seed moves the last digit by about 0.01"* and
*"`ratio` is both together over the larger one alone"* (the codebook's note). The Graph's µV and the run's LSB are two
examples of one rule: the ratios (1.41, 1.05) are what the two benches share (F-c5-6).

## 9. Faults and non-ideal behaviour

**PLAN FAULT**: none in the PLAN. Beside the ideal (A2), the benches show or state: the converter's own step as a third
source (3.01, not 3.00; the tip; explore 3); a finite run's scatter (the note; explore 4); sources that are not independent
(the dashed plain sum; the note's last sentence): two noise voltages that share a cause, the same supply ripple reaching a
node by two paths, add nearer the plain sum, which is where cards 6 and 7 go next. Not shown: noise that is not Gaussian
(the rule holds for any independent sources; only the bell shape changes).

## 10. Accessibility, legibility and print

- Wall (C2): the captions and the picture's tags at the benches' wall sizes. **The program is 30 lines**: at 1920 × 1080 it
  cannot all stand at 32 pt. The room needs lines 3–5 and the four printed lines; check how the bench shows a 30-line cell
  on the wall and that the output is in view after a run (C8 in §12 asks for a fold). Check at 1920 × 1080 and 1024 × 768
  that the Graph's legend (five entries, the longest French one 56 characters) does not cover the curves near (1, 1.41).
- Reduced motion (C3): stops 4 and 5 land whole; the caption and the still carry them.
- Colour (C4): position, dash and legend words on the Graph; tags on the picture; nothing in the codebook depends on colour.
- Keyboard (C5): Next / Back for the stops; the sliders' arrow keys; Run on the focused cell.
- Print (C8): the six stills with their sentences; the program once, with the three outputs as the table of §3b.
- Languages: every title, alias, label, caption, note and cell label `{en, fr}`; the French is our draft, for the owner's
  review, decimals written with a comma in French prose as the benches' French does, the units as they are (µV, LSB). The
  program's text is the same in both languages (C7).

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The Maths work `rss-two-sources` (§3a), EN and FR | `.benchmaths`, format 1 | the Benches lane, from this spec, by crossing | to ask |
| The triangle-and-bars picture (G1), in D1·020's layout | the Maths Bench's own | the Benches lane (it briefs the owner on the design first) | to ask |
| Part `rss` of `noise-bobble` (§3b): six cells, their recorded runs | `.codebook`, format 1 | the Benches lane, with parts `bobble` and `threshold` | to ask (one crossing for the library) |
| Six stills, EN and FR | PNG | the Benches lane (`shots/`) | with the build |
| The card's blocks and its three Flow fences | `en.md` | the author, once F-c5-2 and F-c5-3 are decided | waiting |

## 12. Bench capabilities this needs

**Maths Bench (the Graph): exists** (read in source, §0): `window`; `params` with `unit`; `aliases`; `curves` with `label`
and `dashed`; `sqrt` and `max` in an expression; a level (a curve without x) and an upright (`x = b`) as curves;
`demonstration` with `derived`, `vary` motions, captions filled from the twin, `controls` at a stop; `panels`;
`numbers.places`; `locks`; the tracer; four views; English and French. **Planned**: the wall following the presenter's
parameters (MTH12).

**To confirm when the work is written** (read in the format, not driven): (a) a level and an upright that follow two
parameters are redrawn during a `vary` motion; (b) a `demonstration` runs on a graph that also has dashed curves and a
note; (c) `twinPart: curve` and the `parts` entry are spelled as the bench's fixture `fountain-demonstration` spells them;
(d) a subscript in an alias or a label (v₁) is drawn as written; (e) the demonstration's stops on the wall.

**Maths Bench: missing, to ask of the Benches lane by crossing** (the lead writes the crossing):

- **G1. A picture bound to the Graph's parameters: the right triangle and three bars** (the owner's D2: *"the triangle as its
  picture"*). Sides v₁ (along), v₂ (up), the total (the long side) at one stated scale, a right-angle mark, a tag with its
  value on each side; three bars on one scale with their values; redrawn as the parameters move; in the layout and inks of
  D1·020's `root-sum-squares` (stop `squares`). Today: nothing; a `scene` is one of the bench's own eleven setups.
- **G2. A readout of an expression of the parameters** in the Readings card and on the wall, with words and a unit (as
  `D2-030-03`'s M2): *total*, *times the larger source*, *plain sum*, the sketch's three readouts. Today the captions carry
  them at the stops; between stops only the tracer.
- **G3. A Maths work in a course card**, opened at a named stop (as `D2-030-03`'s M1; Studio's or Core's if not the bench's).
- **G4. The statement typeset in the course's symbols**, v_total = √(v₁² + v₂²) (as `D2-030-03`'s M7). Today the legend's
  label and the note carry it as text.
- **G5. A marker bound to parameters**: a point at (v₂, total) with its drop lines (as `D2-030-03`'s M5). Today two dashed
  curves across the whole window.
- **G6. An ink named for a curve** (the total in D1·020's RSS ink, the plain sum in its *lined up* ink). Today hues go by
  the curve's place in the list.

**Coding Bench: exists**: the `.codebook` format; `python-p3@1` with `math` (`sqrt`, `log`, `cos`, `floor`, `pi`) and `random`
(`seed`, `random`); lists, `sum`, `format`; `section`, `note` and `code` cells with `label`, `editable`, `presenter`,
`presenterRun`; `budgets.steps` to 10,000,000; `recorded` runs; a cell's run as a stop; `allow`; English and French words.
**Planned** (the bench's own list): a `plot` stage (COD14); C for microcontrollers after Python and QBasic.

**Coding Bench: missing, to ask of the Benches lane by crossing**:

- **C1. A codebook in a course card**, opened at a named cell or section (`rss`), with the play bar's stops limited to that
  part (one library serves three cards). Studio's or Core's if not the bench's.
- **C2. `random.gauss` (or `normalvariate`)** in `python-p3`. Today the program makes its own by Box–Muller: correct, three
  lines of code that are not the card's subject.
- **C3. Names shared between cells** (the specification's *session across cells*), or a work's `files` importable as a
  module, so that the converter and the noise are written once for cards 1, 2 and 5. Today every program repeats them.
- **C4. A reader for `controls`**: one program with a slider on `SIGMA_2` in place of three cells. Today the format and its
  checker hold `controls`; nothing in `src/book` reads them.
- **C5. Room for 200,000 samples**: 41 million steps with this program against the format's 10 million. Either a higher
  `budgets.steps` for a work (the machine's ceiling is 50 million), or built-ins that cost a step an element
  (`statistics.pstdev`, `random.gauss`), so that the readout shows 1.41 for 95 % of seeds and no seed need be chosen.
- **C6. A picture of the codes** (the `plot` stage): the three lists as histograms on one axis and one scale. The PLAN asks
  this card only for the readout; cards 1 and 2 ask for the histogram, and this part would use the same stage.
- **C7. Words of a program in each language** (comments and printed text): a cell's `source` is one string. Today the
  program keeps to symbols and units.
- **C8. A long program on the wall**: a way to fold the lines that are not the point (here lines 7–16) or to hold named
  lines and the output in view at wall size.

**Not this card's**: a spectrum or a correlation control (a source partly correlated with another: said, not shown); the
histogram and the relay lamp (cards 1 and 2); thermal noise itself (card 3).

**Benches' answer (crossing 2789, 2026-12-22)**: the work is buildable today as the stand-in; the missing features wait for their unit MTH19c. Linear axes keep one scale for x and y, so a wide screen shows x from about −4.6: **`total`, `sum` and `larger` take `domain: [0, 6]`**.

**Benches' answer (crossing 2788, the Coding part, 2026-12-22; nothing built, the stand-in stays)**: C1 and C8 (folded lines): COD14e. C2, C4 and C5 (`random.gauss` and `statistics.pstdev` at one step an element; the ceiling stays 10 million): COD14c. C6: COD14d. C3: COD19, after the first release, so each program repeats the converter until then. C7: a program's text is not translated.

## 13. Stand-in for the lecture

- **Coding**: no stand-in needed. The three cells run today as text; with `recorded` the output shows without a run, which
  also covers a slow lecture laptop. What the day lacks if C1–C8 are not built: the codebook opens at its top and the
  presenter scrolls to `rss`; the Box–Muller lines stay on the wall.
- **Maths**: the Graph alone (§3a without G1): the three curves, the two dashed cursor lines and the captions carry the PLAN's
  Equation and its Drive in full; it loses the triangle and the bars, so quality-bar B17's second half (the bars on one
  scale) and gate 4's picture wait for G1. If the demonstration cannot run beside the dashed curves (§12 (b)), the fallback
  is `play: { kind: sweep, param: b, from: 0, to: 3, seconds: 6, marks: [1] }` with three activity `steps` whose `say` are
  the filled captions of §4a.
- **The triangle until G1 lands** (**Proposal**, F-c5-4): D1·020's own library `root-sum-squares` 0.2.0, stop `squares`, with
  its two allowances at 1 % and 1 %, then 1 % and 3 %, shown after the reveal as *Day 1's picture*: it reads √2 = 1.41 % and
  3.16 %, in per cent and with Day 1's names (divider, reference), so the presenter says that noise voltages combine the
  same way. Nothing is made twice: G1 is asked in that library's layout.

## 14. Findings for the owner

**Decided, 2026-12-22** (owner in the chat: *"Apply all recommended"*; the brief page's boxes left empty). F-c5-1 (a): the PLAN unchanged, the run compares with the larger source; F-c5-2 (a): the three drafted paragraphs (96 words) are in the Flow; F-c5-3 (a): three fences; F-c5-4 (a); F-c5-5 (a) applied to the explain; F-c5-6 (a), F-c5-7 (a). Where the text below says *open*, *awaits* or *nothing is changed until the owner answers*, read it as the record of what was asked: `en.md` now carries every decision, and nothing in this section is open.

Nothing here is changed in the course files until the owner answers. **F-c5-1 and F-c5-5 are accuracy findings**; an open
one blocks the card and the module.

- **F-c5-1 (accuracy) — on the codes at 3 LSB, the three-to-one run reads 3.15 times one source, not 3.16.** The PLAN's Drive
  says *"v₂ = 3·v₁ (3.16 × v₁: the smaller one nearly vanishes)"* beside *"(measured σ 1.41 × one source)"*. The rule gives
  √10 = 3.162. The codes give 9.4912 LSB for both sources and 3.0139 LSB for source 1 alone: **3.149**, because the
  converter's step adds its own 0.29 LSB to both readings (9.4912 ÷ 3 nominal is 3.164). A learner who divides the printed
  9.49 by 3.01 gets 3.15. (The *3.17* in the brief and the register is our slip, not the owner's.) Options:
  - (a) the PLAN unchanged; the run's readout compares the total with **the larger source alone** (`ratio`: 1.41 at equal
    sources, **1.05** at three to one: the PLAN's own *"the smaller one nearly vanishes"*, and the sketch's *"times the larger
    source"*), the 3.16 stays the Graph's number, and the tip explains 3.01 and 3.15 by the step (**recommended**: as
    specified in §3b and §7d);
  - (b) the PLAN's Drive says it: *"→ v₂ = 3·v₁ (3.16 × v₁ by the rule; on the codes 9.49 LSB against 9.00 for the larger
    alone: the smaller one nearly vanishes)"*;
  - (c) 5 LSB per source: the codes then give 3.158 (3.16), but equal sources give 1.4130, only 0.002 under the edge of
    1.415, so a finite run prints 1.42 more often (not recommended).
- **F-c5-2 — the Flow never answers its own question.** After `[[pause]]` it goes to *"Noise signals in electronic circuits
  are errors…"*: there is no `[[demo]]` and no `[[reveal]]`, *"About 1.4 times"* and √2 are never spoken, and neither the
  Coding run, the Graph, nor the three-to-one case has a word. Options:
  - (a) the owner adds three short paragraphs, drafts for the owner's own words (96 words, in place of the ≈ 97 unscripted
    ones of §2: the card stays 2.7 min). After `[[pause]]`: *"[[demo]] Coding Bench: the converter from the first card, now
    with two noise sources of three steps each."* · *"[[reveal]] No. About 1.4 times. One source alone spreads the codes by
    3.01 steps; both together, by 4.25. That is 1.41 times: the square root of two, not two."* After *"…uncorrelated error
    terms."*: *"[[demo]] Here is the rule with its picture: the two sources at right angles, and the total as the long side.
    Make the second three times the first, and the total is 3.16 times the first: only five per cent more than the larger
    one alone. The smaller source has almost vanished."* (**recommended**; every number in it is §8's);
  - (b) no Flow change: the presenter speaks the strip's suggested words (§4a), unscripted;
  - (c) only the `[[reveal]]` line.
- **F-c5-3 — the order: measure first, then the rule.** The PLAN's SHOW names the Equation first, *"Then Coding Bench"*; its
  ASK names the Coding run as the reveal. A Graph (or a triangle) shown before the run shows 1.41 before the reveal.
  Options: (a) poe → the codebook's three runs (the second is the reveal) → the statement with the Graph and the triangle,
  p4 over the equal-sources state; three slides, three Flow fences, no word changed (**recommended**, as specified); (b) the
  PLAN's order, the Graph first: the Graph is then the reveal and the run confirms it (the PLAN's *"reveal:"* line would
  change); (c) the Graph at one source only, then the runs, then the Graph again: three changes of bench in under three
  minutes.
- **F-c5-4 — what carries the triangle.** The Graph cannot draw it (§1, §12). Options: (a) ask the Benches lane for the
  picture on the Maths Bench, bound to the Graph's two sliders (G1), in D1·020's layout; until it lands the Graph alone,
  and D1·020's own stop `squares` shown after the reveal as Day 1's picture (**recommended**: one bench for the rule, the
  owner's D2 as decided); (b) a thin Animation Bench unit around D1·020's scene, in µV, as a slide of its own before the
  Graph (a third bench on the card, but built from a scene that exists); (c) no triangle: the Graph's curves alone.
- **F-c5-5 (accuracy) — the explain's reason: *"Independent noise has no fixed phase relation"*.** Phase is a property of
  sine waves; what makes the squares add is that the sources are **uncorrelated**. Two sine waves of one frequency held 90°
  apart have a fixed phase relation and still combine as root-sum-of-squares, so the sentence gives a reason that is not
  the reason, and *"the powers add rather than the voltages"* is true of RMS voltages only. The answer (1.41) and the rest of
  the explain are right (§8). Options: (a) *"Independent noise sources are uncorrelated, so their mean-square voltages add
  rather than their RMS voltages, √(1² + 1²) ≈ 1.41, and only correlated sources can reach twice or cancel."* (as card 3's
  F4 wording; shown, not spoken) (**recommended**); (b) *"Independent noise has no fixed relation from one instant to the
  next, so the powers add rather than the RMS voltages, …"*; (c) keep: the tip carries the exact condition.
- **F-c5-6 — units and inks across the two benches and Day 1.** The accepted sketch is in µV (v₁ = 1.0 µV, card 3's scale);
  the run is in LSB (F7: 3 LSB, 2.4 mV). The sketch drew the total violet and the plain sum grey; D1·020's built picture
  draws RSS in one ink and *lined up* in another. Options: (a) the Graph in µV as accepted, the run in LSB, tied by their
  ratios (1.41, 1.05), and the picture in D1·020's two inks for RSS and for the plain sum (**recommended**: the room meets
  the same two inks on both days); (b) the Graph in LSB at v₁ = 3 too: the same numbers on both benches, but 4.24 by the
  rule beside 4.25 on the codes needs the step explained on the wall; (c) the sketch's own colours.
- **F-c5-7 — Proposals**: the Graph's note with the n-source form (the Flow's *"n independent noise voltage sources"* beside
  a two-source bench); the labels, aliases, captions and French drafts; the codebook's note and cell labels; seed 217 and
  20,000 samples, with the note's sentence about another seed; the strip's words (§4a); the teacher tip (§7d); the four
  explore tasks and the editable cell `rss-try` (§7e); the stand-ins of §13. Options: (a) all (**recommended**); (b) all but
  the explore and `rss-try`; (c) none.
- **F-c5-8 — Time, reported only**: the card **2.7 min, 1.5 on the benches** (§2); the module's Flow 1,149 words = 8.8 min of
  a 35-minute module. Nothing is cut.

**For the lead, not the owner** (our own work, §8): the *3.17* in the U021 brief page (card 5's note and F7) and in
`ACCURACY.md` D2·030-F7 should read **3.15** (9.4912 ÷ 3.0139 = 3.149); the *1.10* there is 1.095 exactly and prints as 1.09.
F7's decision (3 LSB per source) stands on the 1.41, which is right.

## 15. Acceptance: how we know it is built right

- The Maths work passes the bench's check with no refusal; at `one`, `equal` and `three` the captions read **1.00 µV**;
  **1.41 µV, 1.41 times, 2.00 µV**; **3.16 µV, 1.05 times**, in English and French; the upright stands at v₂ and the level at
  the total at every stop and while a slider moves; the total never leaves the band between `larger` and `sum`; with v₁ at
  2 and v₂ at 6 the three curves end at 6.32, 8.00 and 6.00 µV inside the window.
- When G1 lands: the triangle's sides measure v₁, v₂ and the total at one scale (checked in pixels at the three stops: the
  long side 1.414 and 3.162 times the first), the scale does not change between `one` and `three`, the three bars share one
  scale and read 1.00 / 1.41 / 2.00 and 3.00 / 3.16 / 4.00 µV, and its inks for RSS and the plain sum are D1·020's.
- The three cells' programs are equal but for line 4 (compared by script), pass `python-p3@1`'s static check, run in
  4,092,774 or 4,092,775 steps under `budgets.steps` ≥ 5,000,000, and print the table of §3b to the digit, with the work's
  `seed` at any value; their `recorded` outputs equal a fresh run. `adc` is the same function as parts `bobble` and
  `threshold` use.
- The poe fires before the statement and before either bench; `rss-equal` reveals it; each Flow fence is the teleprompter of
  the slide its block opens (F-c5-3).
- B1 one change per stop; B2 only the second source changes; B3 c0 and g0 first; B4 six stills; B5 each `say` or caption on
  the strip; B6 the caption, the right-angle mark, the bar between the other two; B7 one linked mover; B9 both benches wait
  for the poe; B10 the explain; B11 `yours` and `rss-try` after the guided pass; B13 no Flow text on the wall; B14 tags on
  the triangle's sides, values in the bars; B16 picture, values and sliders; B17 three curves on one pair of axes, three bars
  on one scale; B20 the strip's words and the tip.
- C2 at 1920 × 1080 and 1024 × 768 (the legend clear of the curves; the output in view after a run); C3 stops land whole;
  C4 position, dash and words; C5 keys; C6 at 320 px the Graph at least 200 × 200 px and no code line cut; C8 the print form.
- D Equation, Plot and Coding rows as §8. E1–E6 for both libraries as presented, in both themes, EN and FR.
- **Six gates (this spec, 2026-12-22)**: (1) realism: the course's own converter (12 bits, 3.3 V, truncating) with real
  noise sizes (3 LSB = 2.4 mV; 1 µV as card 3's resistor), nothing branded ✓; (2) science: variances of independent sources
  add; the step as a third source; the correlated limits 0 and 2; a finite run's scatter stated on the bench; F-c5-5 raised
  on the explain's reason ✓; (3) maths: 1.4142, 3.1623, 1.0541; 3.0139, 4.2525, 9.4912, 9.0046; 1.4110, 1.0540, 3.1492;
  1.095, 1.495, 2.04; 4,092,774 steps; 51 % to 96 % of seeds; the Flow's 112 and the module's 1,149 words: recomputed in
  Node and, for the run, in the bench's own machine ✓; our own slip found and reported (3.17 → 3.15), F-c5-1 raised; (4)
  visualization: the total between the larger source and the plain sum on one pair of axes; the triangle and bars on one
  constant scale (the sketch's rescaling fixed); the same converter as card 1 measured ✓ on paper, the triangle waiting for
  G1; (5) consistency: D1·020's picture and inks, cards 1 and 2's converter and 2047.9 LSB, the PLAN's symbols and numbers,
  µV and LSB tied by their ratios, EN and FR ✓; (6) design: sliders on one row with words, symbol and value; captions within
  130 letters; a 30-line program flagged for the wall (C8) ✓ on paper, to check on the built libraries. **Spec-ready (2026-12-22)**: every finding and proposal of §14 is decided and applied; the build is asked of the Benches lane by crossing.
