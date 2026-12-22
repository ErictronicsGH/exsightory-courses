```yaml
id: D2-030-03-thermal-noise-floor
card: "Thermal noise: a floor set by resistance and bandwidth"
module: notes/Day02/030-noise/en.md
bench: Maths (the Graph instrument)   # the PLAN's "Equation" and "Plot" are now one instrument, the Maths Bench's Graph (owner, 2026-12-22, D2 on the U021 brief)
library: "thermal-noise-floor: one Maths work (`.benchmaths`, format 1) of three Graph instruments on one log–log window (R 100 Ω to 10 MΩ, v_n 10 nV to 1 mV): `floor` (the family B = 1, 10, 100 kHz, the bandwidth, temperature and resistance on sliders, a marker at R), `marked` (the family at 300 K with three of the four points and 10 kΩ marked without its value) and `marked-all` (the four points and the two converters' steps as reference lines)"
dimensions: 2D
stand_in: "the PLAN's own Equation block (v_n = √(4kTRB), graph against R on log axes, `compare` over B, the four examples marked), which exists in Studio today; it loses the two reference lines and the marker at R (§13)"
optional_benches: [Figure]        # the S52 harvest: D2·020 card 5's redrawn noise table, shown again (F-c3-5)
real_thing: "the Johnson–Nyquist noise of a resistor, v_n = √(4kTRB) (open-circuit RMS voltage; k = 1.380649 × 10⁻²³ J/K exactly, SI 2019), for 100 Ω to 10 MΩ at 200 to 400 K over 1 to 100 kHz, read against one step of the course's MCU converter (12 bits, 3.3 V: 805.66 µV) and one step of the ADS1115 on ±0.256 V (7.8125 µV, TI SBAS444E Table 7-1)"
minutes: 2.4                      # on the bench: the Graph from s0 to s6 and the table's second showing; the two activities and p1 excluded (§2)
card_minutes: 4.5                 # the whole card, the poe and the numeric included (§2)
status: spec-ready                # owner 2026-12-22: every recommended option (§14); the build is asked of Benches by crossing
learner_action: poe, numeric      # the PLAN's two ASKs
predictions: []                   # both ASKs are the PLAN's; nothing added
seeds: [S52 (harvest), S10 (harvest)]
key_variable: "the resistance R against the noise voltage: two decades of R are one decade of noise; the bandwidth B is the second variable (four times B is twice the noise)"
time_scale: "none (no process in time): one 4 s sweep of R, a presenter's move, not a timed phenomenon"
steps: 8                          # s0–s6 on the Graph, s7 on the Figure
```

**Written 2026-12-22 (U021)** after the owner's choices on the U021 brief (*"Apply all recommended"*): **F1** (HARVEST S52 now
ends *"wherever it stands above one count"*), **F4** (*"The mean-square noise voltage is 4kTRB"* in the Flow and the POE's
explain), **F5** (*"over the same bandwidth"* in the Flow and the numeric's explain; the teacher tip to give the ADS1115's
real bandwidth) and **D2** (*one Graph work per card: card 3 as drawn (three curves, the four points, the two step lines)*).
The accepted sketch is the brief page's card 3 (`bench-work/previews/u021-preview.html`, `draw3`). Everything here beyond the
PLAN is marked **Proposal** and listed in §14.

**What the Maths Bench's Graph offers, as read in source on 2026-12-22** (read-only, `C:\ExSightory\src\exsight-benches\benches\maths`:
`work/maths.schema.json`, `src/work/index.js` (`checkGraph`, l. 372–451), `src/module.js`, `CHANGELOG.md`; crossings 506,
512, 524 and 526's answers):

- **A work shows one instrument at a time**: a step's `instrument`, else `preview.instrument` (`module.js` l. 246–247). A
  graph's parameters are its own (`createTwin` per instrument, l. 542–545): going to another instrument starts that one's
  parameters at their `value`.
- **`window`**, **`scale: { x, y }`** each `linear` or `log` (MTH19b-i2; the window, lines and a curve's `domain` above 0);
  ticks at 1, 2 and 5 in a decade; numbers plain from 0.001 to below 10 000 000, powers of ten outside (`sayLog`, l. 103–108).
- **`curves`**: `{ id, expr, domain?, from?, label?, dashed? }`; hues are the bench's, by the curve's place in the list
  (`HUES`, six: l. 92–94); the legend is the Readings card's key (labels ≤ 90 characters, en and fr). `expr` is a function
  of `x` and the parameters, or `x = g(y)`, or a relation (`readEntry`, l. 329–344). A dashed curve has no marked points.
- **`params`**: one lower-case letter each, never `x` or `e` (`^[a-df-wyz]$`), `{ value, min, max, step, unit?, hold? }`; the
  slider is a linear `input type=range` (l. 1362–1364) and prints its value rounded to two decimals (l. 1346).
  **No log-stepped slider.** A step's `may` frees the parameters it names in View.
- **`aliases`**: what `x`, `y` and each parameter stand for, `{ name: {en, fr}, unit? }` (name ≤ 40, unit ≤ 12 characters).
- **`points`**: `{ id, x, y }`, `id` one capital letter, 12 at most; drawn as a filled dot labelled with its letter and its
  coordinates. **No `from`, no words of its own.**
- **`references`**: `{ id, axis: x | y, at, label?: {en, fr}, from? }`, 8 at most, labels ≤ 40 characters, neutral ink,
  dashed, on log axes too (MTH19b-i, crossing 526).
- **`play`**: one per graph: `{ kind: sweep, param, from, to, seconds (1–60), marks? }` moves one parameter, linearly.
- **`panels`**: `{ off?: [readings | table | whatif], note?: {en, fr} }`, the note ≤ 400 characters, over the stage.
- **`numbers`**: `{ places: 0–6 }` or `{ form: exact | decimal | engineering }` for the whole work.
- **On a log axis there are no `insets`, `readouts`, `gauges` or `fits`** (`checkGraph`, l. 380–401), and the Readings card
  says the tracer alone (526's answer, *Not yet*).
- **Not there**: a statement, a worked example or an assumptions card (the Equation Bench's panes); capital or subscripted
  symbols; a readout of an expression of the parameters; several graphs side by side. The wall following the presenter's
  sliders is MTH12, planned (`CHANGELOG`, MTH1-ii-c and MTH1-iv-a).

## 1. What the room must understand

- **Statement** (verbatim): *Thermal noise is a floor set by resistance and bandwidth. The Equation Bench derives the
  number rather than asserting it.*
- **SHOW** (verbatim from the PLAN): *(centrepiece) Equation — v_n = √(4kTRB), T, R and B on dials, k fixed; graphed against
  R on log axes as a family for B = 1 kHz, 10 kHz, 100 kHz; worked example 10 kΩ, 300 K, 10 kHz → 1.29 µV RMS; an assumption
  card, "breaks when: the resistor carries current and adds excess (1/f) noise; thermal is the floor, not the total". Then
  Plot: the floor for 1 k, 10 k, 100 k and 1 MΩ at 10 kHz (0.41, 1.29, 4.07, 12.9 µV) as data points on the same axes.*
- **Drive** (verbatim): *R × 100 (noise × 10) → B × 4 (noise × 2) → mark the four points.*
- **Look for** (verbatim): *each hundredfold step in resistance landing as a tenfold step in noise: the number is derived,
  not asserted.*
- **Status** (verbatim): *ready (Equation, Plot) · on-circuit version needs Electronics: resistor thermal noise and a noise
  analysis*. The PLAN names the Equation and Plot Benches; the target is the Maths Bench's Graph (D2). The Plot Bench could
  not have drawn the points *"on the same axes"*: it has no log axis (found by D2-020-06). The on-circuit version is not
  specified here (the Electronics Bench is in development).
- **HARVEST** (verbatim): *S52 — "The ADS1115's table, explained: a faster data rate means a wider bandwidth, and noise
  grows as the square root of bandwidth, wherever it stands above one count."* · *S10 — "On Day 1 we said analog does not
  mean accurate. Here is the part of that no design removes: every resistor at room temperature is a noise source."*
- **Bench and library.** The **bench** is the Maths Bench (its Graph instrument, its Steps, Parameters, Readings and play
  bar). The **library** is this card's one work, `thermal-noise-floor`, three Graph instruments on one window (§3).
- **Insight**: *a resistor's noise is set by three things I can read off a datasheet and a schematic, and it grows only as
  the square root: a hundred times the resistance is ten times the noise, four times the bandwidth is twice. For 10 kΩ over
  10 kHz it is 1.3 µV, hundreds of times below my MCU's step, so the flicker I saw is not this.*
- **Kind of knowledge**: *a relation between quantities* (noise against R, with B and T as parameters). Card test →
  Equation and Plot, now the Graph. B17 applies (the family, the points and both converters' steps on one pair of axes).
  B15, B18, B19 do not.
- **Why this bench, and why not a still**: the claim is a square-root law over five decades. On log–log axes it is a
  straight line of slope ½, so *"two decades across, one decade up"* is seen, not computed; moving R and B shows the two
  factors separately on the same picture; and the two converters' steps drawn as levels turn *"about a six-hundredth"* and
  *"about a sixth"* into distances the room can see. A still could show the last frame, not the two moves the POE asks
  about.
- **Key variable**: R, read against v_n; B is the second, moved once.

## 2. Time

The card's Flow is **330 words** in one fence (`wc.mjs`, 2026-12-22; by paragraph, cue markers removed, 329 with the dash of
p2 not counted: p1 17, p2 17, p3 19, p4 0, p5 18, p6 66, p7 39, p8 12, p9 0, p10 57, p11 31, p12 25, p13 28; `para.mjs` in the
session scratchpad). p3 and p8 are the two activities' questions, counted in the activities: **298 words are spoken outside
them = 2.29 min**.

| Beat | Minutes | Source of the number |
|---|---|---|
| p1 *"Let us go back up the path…"* (17), as the card opens | 0.13 | 17 ÷ 130 |
| s0 the Graph opens: p2 *"[[demo]] Equation Bench — a resistor feeding the ADC input…"* (17) | 0.13 | 17 ÷ 130 |
| The poe: p3 the question (19), the answer window, the tally (p4 `[[pause]]`) | ≈ 1.0 | the U021 brief's figure for a poe |
| s1, s2 the two re-runs: p5 *"[[reveal]] A hundred times the resistance…"* (18), the sweep (4 s) and the slider (≈ 3 s) | 0.26 | 18 ÷ 130 + 7 s |
| s3 held: p6 *"Every resistor above absolute zero makes noise…"* (66) | 0.51 | 66 ÷ 130 |
| s4 the marked points: p7 *"[[demo]] Here is the equation, with its values…"* (39) | 0.30 | 39 ÷ 130 |
| The numeric: p8 the question (12), the answer window, the tally (p9 `[[pause]]`) | ≈ 1.0 | the U021 brief's figure for a numeric |
| s5, s6 the answer and the two steps: p10 *"About 1.3 µV RMS. Now compare it…"* (57), the laser (≈ 3 s) | 0.49 | 57 ÷ 130 + 3 s |
| s6 held: p11 *"So on your microcontroller's own converter…"* (31) | 0.24 | 31 ÷ 130 |
| s7 the table again (Figure): p12 *"And look again at the ADS1115's table…"* (25), the zoom (≈ 2 s) | 0.22 | 25 ÷ 130 + 2 s |
| s7 held: p13 *"On Day 1 we said analog does not mean accurate…"* (28) | 0.22 | 28 ÷ 130 |
| **Card total / of which on the bench** | **4.5 / 2.4** | 4.50 / 2.37 |

p6 (0.51 min) and p11 are spoken over **held** states (B13). **Module check** (D2·030 `targetMinutes: 35`): the Flow is
1,149 words = 8.8 min (cards 152, 75, 330, 150, 112, 210, 120; `wc.mjs` today, after F1–F10's edits; the brief page counted
1,122 before them). The brief estimated ≈ 24 min for the module (Flow, seven activities at ≈ 1 min, bench moves). This card
is **4.5 min**, the longest of the seven, as the centrepiece should be; cards 3 and 4 together are 6.7 min. Nothing
overruns; nothing is trimmed.

## 3. The scene: what is on the bench

One work, `thermal-noise-floor`. Its three instruments share **one window and one set of units**, so going from one to the
next moves nothing but what is added (B17).

**Units on the bench (A6, said in the note the room reads).** The Graph draws numbers, not prefixed quantities, so the work
is written in **kΩ, kHz, K and µV**: with k′ = 1.380649 (k in units of 10⁻²³ J/K), v_n[µV] = √(4·k′·T·R[kΩ]·B[kHz] ÷ 100 000),
because 10⁶ × √(10⁻²³ × 10³ × 10³) = √(10⁻⁵) (§8). The x axis then reads 0.1, 1, 10, 100, 1 000, 10 000 (kΩ) and the y axis
0.01, 0.1, 1, 10, 100, 1 000 (µV): the same five decades each way as the accepted sketch's *100 Ω … 10 MΩ* and *10 nV … 1 mV*
(prefixed ticks are asked for, §12).

### 3a. Shared by the three instruments

| Field | Content | Source |
|---|---|---|
| `window` | `{ x: [0.1, 10000], y: [0.01, 1000] }` | the sketch: 100 Ω–10 MΩ, 10 nV–1 mV |
| `scale` | `{ x: log, y: log }` | the PLAN's *"on log axes"* |
| `aliases` | `x` *Resistance* (kΩ) · FR *Résistance* · `y` *Thermal noise, RMS* (µV) · FR *Bruit thermique, efficace* · `k` *Boltzmann's constant* (×10⁻²³ J/K) · FR *Constante de Boltzmann* · `t` *Temperature* (K) · FR *Température* · `b` *Bandwidth* (kHz) · FR *Bande passante* · `r` *Resistance* (kΩ) · FR *Résistance* | the PLAN's T, R, B, k |
| `params.k` | `{ value: 1.380649, min: 1, max: 2, step: 0.000001, hold: true }`: fixed, as the PLAN's *"k fixed"* | SI 2019, exact |
| the family (curves 1–3, in this order, so each keeps its hue) | `b1` `sqrt(4*k*t*x*1/100000)` label *B = 1 kHz* · `b10` `sqrt(4*k*t*x*10/100000)` label *B = 10 kHz* · `b100` `sqrt(4*k*t*x*100/100000)` label *B = 100 kHz* (FR the same: symbols and units) | the PLAN's family |
| `panels.note` (291 characters EN, 338 FR; the PLAN's assumption card and the equation in the course's own symbols) | EN *v_n = √(4kTRB), RMS: a resistor R feeding the ADC input, at temperature T, over a bandwidth B. k = 1.380649 × 10⁻²³ J/K. Here R is in kΩ, B in kHz and v_n in µV. Thermal noise only: it breaks when the resistor carries current and adds excess (1/f) noise. Thermal is the floor, not the total.* · FR *v_n = √(4kTRB), valeur efficace : une résistance R alimentant l'entrée du CAN, à la température T, sur une bande passante B. k = 1.380649 × 10⁻²³ J/K. Ici R est en kΩ, B en kHz et v_n en µV. Bruit thermique seul : faux dès que la résistance porte un courant, qui ajoute un bruit en excès (1/f). Le thermique est le plancher, pas le total.* | the PLAN's SHOW, word for word where it quotes |
| `numbers` | `{ places: 2 }`: every reading to two decimals (0.41, 1.29, 4.07, 12.87) | the PLAN's figures (§8) |
| `panels.off` | `[table]` on `marked` and `marked-all` (the table of values adds nothing to four points) | — |

### 3b. `floor` (s0–s3): the family, the sliders, the marker

| Field | Content | Source |
|---|---|---|
| `params.t` | `{ value: 300, min: 200, max: 400, step: 5, unit: "K" }` | the sketch's slider; 233 to 398 K is −40 to 125 °C |
| `params.b` | `{ value: 10, min: 1, max: 100, step: 1, unit: "kHz" }` | the family's own span |
| `params.r` | `{ value: 1, min: 1, max: 1000, step: 1, unit: "kΩ" }` (**Proposal**: starts at 1 kΩ, F-c3-1) | the four points' span, 1 kΩ to 1 MΩ |
| curve 4 `live` | `sqrt(4*k*t*x*b/100000)`, `dashed: true`, label *B on the slider* · FR *B sur le curseur* (lies on the 10 kHz line until B moves) | the sketch's dashed line |
| curve 5 `at-r` | `x = r`, `dashed: true`, label *R on the slider* · FR *R sur le curseur* | the sketch's marker, as the Graph can draw it today (§12 M5) |
| curve 6 `noise-at-r` | `sqrt(4*k*t*r*b/100000)` (no x: a level), `dashed: true`, label *its thermal noise* · FR *son bruit thermique* | as above |
| `play` | `{ kind: sweep, param: r, from: 1, to: 100, seconds: 4 }` | the Drive's *"R × 100"* |

Six curves: the bench's limit of six hues. The marker is where `at-r` and `noise-at-r` cross: on the dashed `live` line,
whatever R, B and T are.

### 3c. `marked` (s4) and `marked-all` (s5, s6)

Both: the family only (curves 1–3), `params.t` `{ value: 300, min: 200, max: 400, step: 5, hold: true }` (the points are
300 K's: the temperature is held so the lines cannot leave their dots).

| Field | `marked` | `marked-all` |
|---|---|---|
| `points` | `A (1, 0.41)` · `C (100, 4.07)` · `D (1000, 12.87)` | `A (1, 0.41)` · `B (10, 1.29)` · `C (100, 4.07)` · `D (1000, 12.87)` |
| `references` | `{ id: ten-k, axis: x, at: 10, label: { en: "10 kΩ: ?", fr: "10 kΩ : ?" } }` (**Proposal**, F-c3-2) | `{ id: mcu-step, axis: y, at: 805.66, label: { en: "one step of the MCU's converter: 806 µV", fr: "un pas du convertisseur du MCU : 806 µV" }, from: s6-two-steps }` · `{ id: ads-step, axis: y, at: 7.8125, label: { en: "ADS1115 on ±0.256 V, one step: 7.81 µV", fr: "ADS1115 sur ±0.256 V, un pas : 7.81 µV" }, from: s6-two-steps }` (39 and 38 characters; the limit is 40) |

Each dot is on the 10 kHz line to within the line's own width: the authored 0.41, 1.29, 4.07 and 12.87 differ from the
curve's 0.40704, 1.28716, 4.07035 and 12.8716 by +0.73 %, +0.22 %, −0.01 % and −0.01 % (0.003 decades at most, under 1 px).

**The ADS1115 is named** on its reference line because the owner's own Flow and PLAN name it on this card, the exception
the owner granted for D2·020 (U020's D1: the four named parts keep their names, no logo). Nothing else names a maker or a
part; the MCU's converter is *the MCU's converter*.

**Meet the parts** (B3): s0 is `floor` still: two axes with their names and units, three lines keyed *B = 1 kHz*, *10 kHz*,
*100 kHz*, the note with the equation, three sliders, the marker at 1 kΩ.

**Values beside their element** (B14, B16): each point's letter and coordinates beside its dot (the bench's own label); the
reference lines' labels at their right ends; the sliders' values at their right; the step's `say` carries the values of the
authored drive (§4a). The three representations: the picture, the `say` and the key, the sliders.

**Sliders** (memory *sliders side by side*): one row, each labelled on top in words with the symbol in parentheses and its
value at the right: *Resistance (R) 1 kΩ* · *Bandwidth (B) 10 kHz* · *Temperature (T) 300 K*. The bench today writes the
letter (`r`, `b`, `t`) with the alias under the slider and a bare number (§12 M3).

**Colours and their second channel** (C4): the three family lines take the bench's first three hues; they are also told
apart by **position** (always half a decade apart: 1 kHz lowest) and by the key's words. `live`, `at-r` and `noise-at-r`
are dashed. The reference lines are neutral ink, dashed, labelled. The points are filled dots with letters. One departure
from the sketch: it drew the family in one violet with the 10 kHz line heavier; the bench gives each curve its own hue
(crossing 524's answer: colour stays the bench's).

**Key views**: one framing, the whole window; *Home* is the bench's Reset.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

The card on the wall, in order (the split of the one fence is F-c3-6; no word of the owner's changes): the Graph at s0 ·
the poe · the Graph s1–s4 · the numeric · the Graph s5–s6 · the Figure s7.

| # | id (`stage`) | `instrument` | Flow paragraph (first words) | What changes (the step's `say`, EN · FR) | Presenter's control |
|---|---|---|---|---|---|
| — | — | — | p1 *"Let us go back up the path…"* | (the card opens) | — |
| 0 | `s0-meet` (encounter) | `floor` | p2 *"[[demo]] Equation Bench — a resistor feeding the ADC input…"* | *A resistor's thermal noise against its resistance, for three bandwidths. Both axes are logarithmic.* · *Le bruit thermique d'une résistance selon sa valeur, pour trois bandes passantes. Les deux axes sont logarithmiques.* | (the slide opens); `may: []` |
| — | the poe | — | p3 *"[[ask]] Before I re-run it…"*, p4 `[[pause]]` | (§7a) | the activity |
| 1 | `s1-r-hundredfold` (explore) | `floor` | p5 *"[[reveal]] A hundred times the resistance gives ten times the noise."* | *A hundred times the resistance, 1 kΩ to 100 kΩ: ten times the noise, 0.41 µV to 4.07 µV.* · *Cent fois la résistance, de 1 kΩ à 100 kΩ : dix fois le bruit, de 0.41 µV à 4.07 µV.* | Play (the sweep of R); `may: [r]` |
| 2 | `s2-b-fourfold` (explore) | `floor` | p5 *"Four times the bandwidth gives twice the noise."* | *Four times the bandwidth, 10 kHz to 40 kHz: twice the noise, 4.07 µV to 8.14 µV.* · *Quatre fois la bande passante, de 10 kHz à 40 kHz : deux fois le bruit, de 4.07 µV à 8.14 µV.* | the Bandwidth slider to 40; `may: [b]` |
| 3 | `s3-why` (formalise) | `floor` | p6 *"Every resistor above absolute zero makes noise…"* | *The mean-square voltage is 4kTRB, so the voltage goes as the square root of R and of B: a slope of one half on these axes.* · *La tension quadratique moyenne vaut 4kTRB : la tension varie comme la racine de R et de B, une pente d'un demi sur ces axes.* | held; `may: [r, b, t]` |
| 4 | `s4-marked` (formalise) | `marked` | p7 *"[[demo]] Here is the equation, with its values for 1 kΩ, 10 kΩ, 100 kΩ and 1 MΩ marked…"* | *At 10 kHz and 300 K: 0.41 µV at 1 kΩ, 4.07 µV at 100 kΩ, 12.87 µV at 1 MΩ. Each hundredfold step in resistance is a tenfold step in noise.* · *À 10 kHz et 300 K : 0.41 µV à 1 kΩ, 4.07 µV à 100 kΩ, 12.87 µV à 1 MΩ. Chaque pas d'un facteur cent en résistance est un pas d'un facteur dix en bruit.* | Next; the laser from A to C |
| — | the numeric | — | p8 *"[[ask]] So: 10 kΩ, room temperature, a 10 kHz bandwidth…"*, p9 `[[pause]]` | (§7a) | the activity |
| 5 | `s5-ten-kilohm` (apply) | `marked-all` | p10 *"About 1.3 µV RMS."* | *10 kΩ at 300 K over 10 kHz: 1.29 µV RMS.* · *10 kΩ à 300 K sur 10 kHz : 1.29 µV efficaces.* | Next |
| 6 | `s6-two-steps` (apply) | `marked-all` | p10 *"Now compare it with one step of a 12-bit converter on 3.3 V…"*, then p11 held | *One step of the MCU's converter is 806 µV, 626 times this noise. One step of the ADS1115 on ±0.256 V is 7.81 µV, 6 times it over the same bandwidth.* · *Un pas du convertisseur du MCU vaut 806 µV, 626 fois ce bruit. Un pas de l'ADS1115 sur ±0.256 V vaut 7.81 µV, 6 fois ce bruit sur la même bande passante.* | Next; the laser from B up to each level |
| 7 | (Figure) `pp-0256` | D2·020 card 5's Figure | p12 *"And look again at the ADS1115's table…"*, then p13 *"On Day 1 we said…"* held | *From 250 to 860 samples a second the peak-to-peak noise grows 1.93 times, 18.53 to 35.83 µV; the square root of 3.44 is 1.85.* · *De 250 à 860 échantillons par seconde le bruit crête à crête croît de 1.93 fois, de 18.53 à 35.83 µV ; la racine de 3.44 vaut 1.85.* | Next (the tour's stop) |

### 4b. Motion, cues and stills

| # | Motion | Movers (≤ 2) | Cue and its second channel | Hold | Reduced motion (C3) | Still |
|---|---|---|---|---|---|---|
| 0 | none (the slide appears) | 0 | the three keyed lines; the marker at 1 kΩ | hold | same | s0 |
| 1 | the sweep: `at-r` travels two decades right, `noise-at-r` rises one decade, 4 s | 2, linked (one parameter) | the dashed upright and level; the `say`'s two values | hold at 100 kΩ | lands at 100 kΩ; the `say` gives both values | s1 |
| 2 | the slider (hand-paced, ≈ 3 s): `live` leaves the 10 kHz line and the level rises 0.30 decades | 2, linked | the dashed line apart from the solid one; the slider's value 40 | hold | the still carries the state | s2 |
| 3 | none | 0 | the note's equation; the laser along a line: two decades across, one up | hold | same | (s2's) |
| 4 | none (the instrument changes on the same window: the sliders' curves go, three dots and one upright arrive) | 0 | dots A, C, D with their values; the upright *10 kΩ: ?* | hold | same | s4 |
| 5 | none (dot B arrives, the upright goes) | 0 | B *(10, 1.29)* | hold | same | s5 |
| 6 | none (two dashed levels arrive) | 0 | the levels' labels at the right; the laser | hold | same | s6 |
| 7 | the Figure's zoom to the ±0.256 V column (the bench's own, ≈ 2 s) | 1 | the peak-to-peak sub-column ringed, rows 250 and 860 | hold | a fade | s7 |

Eight stills, EN and FR. The sweep runs linearly in R, so on the log axis it moves fast, then slowly; a sweep even in
decades is asked for (§12 M4).

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): on the wall the presenter (the step, the play bar's state and the parameters' values drawn flat: the
wall following the presenter's parameters is MTH12, planned). In Study Mode and Scope the learner.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the graph of `floor` at its first values, the key; no controls |
| View (details) | everyone | Steps (Previous step, Next step); Parameters: the sliders the step's `may` frees, R 1–1 000 kΩ (1), B 1–100 kHz (10), T 200–400 K (300); Play / Pause on the sweep; the pointer's tracer in the Readings card; What if (Keep this, Compare); Reset |
| Edit (session only) | everyone; a student's own copy | the bench's own: the functions typed in place, every slider free, Undo |
| Authoring | authors | the work's desks (Instruments, Activity, Checks); `scale` is written in the work (Properties has no control for it: 526's answer) |

- **The presenter's strip** (B20): each step's title and `say`, the teacher tip (§7d); keys: Next / Back, Space for Play,
  the laser key.
- **Study and Scope**: the same steps, the learner's own sliders after each reveal; explore after s6 (§7e).
- **Phone** (C6): the graph full width, one panel under it (the bench's handheld shell); in View only the free sliders,
  one per line. At 320 px five decades are ≈ 56 px each: the three lines stay 28 px apart. One finger does nothing on the
  graph; two pinch and pan by decades.
- **Locked for this card**: s0 frees no slider (`may: []`) so nothing is re-run before the poe is answered; the work's
  `locks: [window, curves]` on all three instruments (the window is the argument).

## 6. The frame

| Tile / panel | Used? | Selected item | List / contents |
|---|---|---|---|
| Steps and the step card | yes | *Step n of 7 · {stage}* | the seven steps' `say` |
| Parameters | yes | the slider in hand, its value | R, B, T (k held, said under them) |
| Readings | yes | the tracer's x and y | the key: the labelled curves |
| Table | off on `marked`, `marked-all` | — | — |
| What if | yes (Study) | the kept state | was → now |
| Play bar | yes (s1) | — | the sweep of R |
| The author's note | yes | — | the equation, its units, the assumption (§3a) |
| Ink (laser) | yes (s3, s4, s6) | — | the presenter's |

The wall's band reads *Maths Bench · View · presenting* and *Graph · {the work's title}* (title: *Thermal noise: the floor* ·
FR *Bruit thermique : le plancher*).

## 7. Thinking, not watching

- **7a. The PLAN's ASKs** (verbatim):
  - *poe (before the re-runs) — "Raise the resistance a hundredfold. Then widen the bandwidth four times. What does the
    noise do each time?" · options: × 100, then × 4 | × 10, then × 2 | × 100, then × 2 | Unchanged both times · answer:
    × 10, then × 2 · reveal: the Equation's R and B dials, then the four marked points · explain: The mean-square thermal
    noise voltage is 4kTRB, so the voltage grows as the square root of resistance and of bandwidth. · depth: understand ·
    practice: developing models.* It fires at p3, after s0 and before any re-run; **s1 and s2 reveal it**, s4 closes it.
  - *numeric (after the reveal) — "10 kΩ at 300 K, over a 10 kHz bandwidth: what is the thermal noise, in µV RMS?" ·
    answer: 1.29 µV ± 0.05 µV · reveal: the Equation's worked example · explain: √(4 × 1.38×10⁻²³ × 300 × 10⁴ × 10⁴) ≈
    1.29 µV, about 1/600 of a 12-bit, 3.3 V step (806 µV) but, over the same bandwidth, a sixth of the ADS1115's 7.8 µV
    step, so on an MCU's own converter most of the bobble comes from elsewhere. · depth: use · practice: computational
    thinking.* It fires at p8, after s4; **s5 reveals it** (point B), s6 shows the explain's two comparisons.
  - *HARVEST S52* at s7 (p12); *HARVEST S10* at p13, held on s7.
- **7b. Prediction points on the bench**: none beyond the two ASKs. Both are protected on the bench: s0 frees no slider,
  and 10 kΩ's value is not printed before s5 (**Proposals** F-c3-1 and F-c3-2).
- **7c. After the reveal**: the two explains. In Study, done means both answered and the Bandwidth slider moved at s2.
- **7d. Teacher tip** (**Proposal**; presenter only): *Expect "a bigger resistor drops more voltage, so of course more
  noise" (Ohm's law read into it: no current flows) and "ten times the resistance, ten times the noise". Ask: what is
  squared? Three limits to say if asked. (1) The ADS1115's line is crossed by the 10 kHz curve at 368 kΩ, but that
  converter never passes 10 kHz. Its datasheet (TI SBAS444E, December 2024) states **no** −3 dB or noise bandwidth: it
  gives only Figure 5-21, the digital filter's response drawn for 8 SPS, and §7.3.6, "conversions … settle within a
  single cycle", conversion time 1/DR. So the bandwidth is below the data rate: at most 860 Hz, where 10 kΩ gives 0.38 µV,
  1/21 of a step; a plain average over one conversion would pass about half the data rate (430 Hz: 0.27 µV, 1/29), which
  is our estimate, not the maker's. (2) Its noise table (D2·020) is the converter's own noise with the inputs shorted, not
  a resistor's: the square-root law is the same because both are white. (3) Thermal noise is the floor: a carbon or
  thick-film resistor carrying current adds excess noise, and above about 1 MΩ a real input's capacitance sets the
  bandwidth (kT/C), not the circuit after it.*
- **7e. Explore** (**Proposal**; Study, after s6, on `floor`): (1) *Set B to 1, then to 100: which line does the dashed one
  lie on?* (2) *Take T from 200 K to 400 K: the noise grows 1.41 times (1.05 to 1.49 µV at 10 kΩ, 10 kHz). Why so little?*
  (3) *How large must R be for its noise over 100 kHz to reach one step of the ADS1115?* (36.8 kΩ) *And one step of the
  MCU's converter?* (392 MΩ: off the graph.)

## 8. Faithfulness (the quality bar)

**Arithmetic** (Node, 2026-12-22; `calc.mjs` and `calc2.mjs` in the session scratchpad; k = 1.380649 × 10⁻²³ J/K):

- **The law**: 4kT at 300 K = 4 × 1.380649 × 10⁻²³ × 300 = 1.6567788 × 10⁻²⁰ V²/(Ω·Hz); √ = 1.28716 × 10⁻¹⁰ V/√(Ω·Hz).
- **The four points** (10 kHz, 300 K): 1 kΩ √(1.6567788 × 10⁻²⁰ × 10³ × 10⁴) = **0.40704 µV**; 10 kΩ **1.28716 µV**; 100 kΩ
  **4.07035 µV**; 1 MΩ **12.8716 µV**. The PLAN's *0.41, 1.29, 4.07, 12.9* ✓; the Flow's *"About 1.3 µV"* ✓; the numeric's
  1.29 ± 0.05 ✓, and its explain with k rounded to 1.38: √(4 × 1.38 × 10⁻²³ × 300 × 10⁸) = 1.2869 µV ✓.
- **The family at 10 kΩ**: 1 kHz **0.40704 µV**, 100 kHz **4.07035 µV** (each × √10 = 3.162 from the 10 kHz line: half a
  decade).
- **The Drive**: R × 100 → √100 = **× 10** exactly; B × 4 → √4 = **× 2** exactly ✓ (the POE's answer). As driven here:
  1 kΩ → 100 kΩ at 10 kHz, 0.40704 → 4.07035 µV; then 10 → 40 kHz at 100 kΩ, 4.07035 → **8.14071 µV**.
- **The two steps**: 3.3 V ÷ 4096 = **805.664 µV**; ÷ 1.28716 = **625.9** (*"about 1/600"*, *"roughly a six-hundredth"* ✓,
  4 % generous). 0.256 V ÷ 32 768 = **7.8125 µV** (SBAS444E Table 7-1); ÷ 1.28716 = **6.07** (*"about a sixth"* ✓).
- **The bench's expression**: with R in kΩ, B in kHz, v_n in µV and k′ = 1.380649: 10⁶ × √(4·k′·10⁻²³·T·R·10³·B·10³) =
  √(10¹² × 10⁻¹⁷ × 4k′TRB) = √(4k′TRB ÷ 100 000). At T 300, R 10, B 10: √(4 × 1.380649 × 30 000 ÷ 100 000) = √1.6567788 =
  **1.28716** ✓; (300, 1, 10) 0.40704 ✓; (300, 100, 40) 8.14071 ✓.
- **The window holds everything**: the lowest value drawn is 100 Ω over 1 kHz at 200 K, **0.0332 µV** (above the floor of
  0.01); the highest 10 MΩ over 100 kHz at 400 K, **148.6 µV** (under 1 000). Both reference levels are inside (7.8125 and
  805.66 µV, 2.89 and 4.91 decades above the floor). **No family line reaches the MCU's step anywhere on the graph**: over
  100 kHz it would take 392 MΩ. The ADS1115's level is crossed at 3.68 MΩ (1 kHz), 368 kΩ (10 kHz) and 36.8 kΩ (100 kHz).
- **Temperature**: 10 kΩ over 10 kHz gives 1.051 µV at 200 K and 1.486 µV at 400 K (× √2); at 290 K 1.266 µV and at
  25 °C (298.15 K) 1.283 µV: *"room temperature"* as 300 K stays inside the numeric's ± 0.05 µV ✓ (A3).
- **F5's bound**: 10 kΩ over 860 Hz, √(1.6567788 × 10⁻²⁰ × 10⁴ × 860) = **0.3775 µV** = 1/20.7 of 7.8125 µV; over 430 Hz
  **0.2669 µV** = 1/29.3; over 8 Hz 0.0364 µV = 1/215.
- **The ADS1115's bandwidth, as sourced** (A7): TI **SBAS444E** (May 2009, revised December 2024), fetched from ti.com on
  2026-12-22 and read as text. It **states no −3 dB bandwidth and no noise bandwidth**. What it has: **Figure 5-21**,
  *Digital Filter Frequency Response*, gain (dB, 0 to −80) against input frequency (1 Hz to 10 kHz), drawn for **DR = 8 SPS**
  only; **§7.3.2**, the modulator samples at f_MOD = 250 kHz; **§7.3.6**, *"Conversions in the ADS111x settle within a single
  cycle; thus, the conversion time is equal to 1 / DR"*; **§9.1.5**, the filter's response repeats at multiples of f_MOD,
  and *"use a first-order RC filter with a cutoff frequency set at the output data rate or 10x higher"*. **Not verified**:
  the curve of Figure 5-21 itself (a drawing; only its title, axes and condition were readable as text), so the filter's
  shape and its first notch are **to source** from the page. The tip therefore gives a bound (below the data rate) and
  names its DR/2 figure as our estimate.
- **S52 against D2·020's table** (SBAS444E Table 6-1, ±0.256 V, peak-to-peak; read again in the fetched text: 7.81 at 8
  to 64 SPS, then 12.35, 18.53, 25.95, 35.83 µV): 250 → 860 SPS **× 1.934** against √(860/250) = √3.44 = **1.855**;
  128 → 860 × 2.90 against 2.59; 8 → 860 **× 4.588** against √107.5 = **10.37**. The RMS column is 7.81 µV at every rate.
  The harvest's *"wherever it stands above one count"* ✓ (F1 applied).

**Section D: Equation and Plot rows** (the Graph carries both)
- [x] Symbols as the course's: v_n, k, T, R, B in the note and the aliases; units carried (kΩ, kHz, K, µV, stated in the note).
- [x] The worked example recomputed to the digits shown (1.29 µV).
- [x] Slider ranges real: R 1 kΩ–1 MΩ (the course's sources, D1·040 and D1·070), B 1–100 kHz, T 200–400 K.
- [x] The expression is the physics (Johnson 1928, Nyquist 1928; Horowitz and Hill, *The Art of Electronics*, 3rd ed.,
  §8.1.1; SBAS444E Equation 14 writes the same law, v_n² = 4kT(R1 + R3)Δf), not a lookalike.
- [x] One worked value at a stated point: (10 kΩ, 10 kHz, 300 K) → 1.287 µV.
- [x] No artefact: straight lines of slope ½ on log–log axes.

**A1–A8** (on the owner's current text, and on this spec):
- **A1** ✓ every number above, to the digit the text gives.
- **A2** ✓ the MCU's converter is the course's (12 bits, 3.3 V; truncation plays no part in a step's size).
- **A3** ✓ the numeric's tolerance against k rounded and against 290–300 K; the Drive's factors exact; no line reaches
  806 µV; the ADS1115's level is crossed, which is why F5's clause matters and the tip says so.
- **A4**: S10 ✓ (D1·030, *"Remember: **analog does not mean accurate.**"*, `notes/Day01/030-sensing/en.md` l. 235, and its
  SEED l. 203). S52 ✓ with F1's clause (above). **One finding: the statement and p2 name *"the Equation Bench"*, which the
  room will not see under that name (F-c3-3, accuracy).**
- **A5** ✓ thermal noise as an open-circuit voltage, mean-square 4kTRB (F4 applied); *"across the resistor"* ✓.
- **A6** ✓ *"about"*, *"roughly"* and *"most of the flicker"* hedge correctly; the statement's *"set by resistance and
  bandwidth"* leaves temperature to the Flow and the sliders (200 → 400 K moves the answer × 1.41; 290 → 310 K by 3 %): no
  finding, the bench shows T.
- **A7** ✓ k (SI 2019), SBAS444E as cited, the law's sources above.
- **A8** ✓ Section D above.

**Simplifications and their on-bench labels** (A6): the note (*"Here R is in kΩ, B in kHz and v_n in µV."*; *"Thermal noise
only: it breaks when the resistor carries current and adds excess (1/f) noise. Thermal is the floor, not the total."*); s6's
`say` (*"over the same bandwidth"*); the points' two decimals.

**Our own errors fixed before sending**: the brief page's sketch started at 10 kΩ with 1.29 µV on its readout from the
first frame, which shows the numeric's answer before it is asked; this spec drives from 1 kΩ and holds 10 kΩ's value back
(F-c3-1, F-c3-2). The brief page's F5 said the converter's bandwidth was *"to be read off SBAS444E"*: the datasheet states
none (above).

## 9. Faults and non-ideal behaviour

**PLAN FAULT**: none in the PLAN. The non-ideal the bench states (the note, the tip): excess (1/f) noise in a resistor
carrying current (size depends on the resistor's kind: not drawn, said); the bandwidth is the measuring circuit's, and
for the ADS1115 far below 10 kHz (the tip); above about 1 MΩ the input's own capacitance limits the bandwidth, so the
upper right of the graph is an upper bound (the tip). **Proposal**, said if asked: a reactive source's noise follows the
real part of its impedance.

## 10. Accessibility, legibility and print

- **Wall** (C2): the bench's wall draws nothing under 43 px and the graph heavier (MTH1-ii-c). To check at 1920 × 1080 and
  1024 × 768: (1) the two reference labels (39 and 38 characters) fit the plate's width and clear dot D (1 MΩ, 12.87 µV),
  which sits 0.22 decades above the ADS1115's level at the right of the window: the label is at the far right end, the dot
  one decade left of it; (2) the points' labels clear the lines (the bench places each where it covers no curve, and
  leaves it off where there is no room: then the `say` carries the value); (3) the note's 291 (338 FR) characters fit
  over the stage without covering the 100 kHz line's upper end.
- **Reduced motion** (C3): one motion (the sweep); it lands at 100 kΩ and the `say` gives both ends.
- **Colour** (C4): position, the key's words, dashes and letters (§3). Check the three hues under deuteranopia.
- **Keyboard** (C5): Next / Back; Space; each slider's arrow keys (one step: 1 kΩ, 1 kHz, 5 K).
- **Print** (C8): the eight stills with their `say`, the note, the key.
- **Languages**: every title, `say`, label, alias and the note `{en, fr}`; the French is our draft, for the owner's review.
  Units and symbols are not translated. **To settle**: the bench writes its own numbers with the page's decimal sign
  (1,29 in French), while the course's rule keeps numbers as they are (1.29) and the authored labels do (§12).

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `thermal-noise-floor` (§3, §4a), EN and FR | a `.benchmaths` work, in a library of the Benches lane's naming | the Benches lane, from this spec, by crossing | to ask |
| The card's block in `en.md` and the split of the fence (F-c3-6) | the course's block for a Maths work | the author | waits for §12 M1 |
| The poe and the numeric as activity blocks (the PLAN's ASKs) | YAML in `en.md` | the author | to write |
| One more tour stop on D2·020 card 5's SVG: rows 250 and 860 of the ±0.256 V peak-to-peak sub-column bracketed (F-c3-5) | a feature in `figures/d2-020-ads1115-datasheet.svg` | the author, with that SVG | to make (the SVG itself is not drawn yet) |

## 12. Bench capabilities this needs

**Exists** (the Maths Bench's Graph, read in source 2026-12-22): `window`; `scale` log on both axes; six curves with
`label` and `dashed`; a level (a curve without x) and an upright (`x = r`) as curves; `params` with `value`, `min`, `max`,
`step`, `unit`, `hold`; `aliases`; `points` (capital letters); `references` with `from`, on log axes; `play` of kind
`sweep`; `panels.note` and `panels.off`; `numbers.places`; an activity's `steps` with `stage`, `say`, `instrument` and
`may`; the tracer; What if; four views; English and French.

**Planned**: the wall following the presenter's parameters and play (MTH12).

**To confirm when the work is written** (read in the format, not driven): (a) a curve without x and `x = r` are drawn on
log axes and follow their parameter; (b) the sweep on a log axis; (c) the instrument changing between steps redraws
nothing else when the windows are equal; (d) a held `k` of 1.380649 prints as *1.38* under the sliders (two decimals):
acceptable, the note gives it in full; (e) whether Maths 0.2.0 (released 2026-12-21) holds MTH19b's log axes and reference
lines; (f) the tracer on the wall.

**Missing: to ask of the Benches lane by crossing** (this spec's list; the lead writes the crossing):

- **M1. A Maths work in a course card**: the block that loads a `.benchmaths` work in Studio and Scope, opens it at a
  named step, and can be shown more than once in a card (here: at s0, at s1–s4, at s5–s6), each showing with its own Flow
  fence. (Studio's or Core's, if not the bench's.)
- **M2. A readout of an expression of the parameters**, in the Readings card and on the wall, with words and a unit: here
  *thermal noise* (the marker's value), *against the MCU's step: 1/626*, *against the ADS1115's step: 1/6.1*, and the
  change since the last move (*noise × 10.00*), as the accepted sketch showed them. Today the `say` carries the authored
  values and the tracer the rest.
- **M3. Quantities with SI prefixes**: axis ticks (100 Ω, 1 kΩ … 10 MΩ; 10 nV … 1 mV), slider values (*10 kΩ*, *40 kHz*)
  and readings (*1.29 µV*), and a slider labelled on top in words with the symbol in parentheses and its value at the
  right. Today: bare numbers in the alias's unit.
- **M4. A parameter stepped in decades** (a log slider, or a list of stops: 1, 2, 5, 10 …), and a sweep even in decades.
  Today R runs 1–1 000 kΩ linearly: 10 kΩ sits 0.9 % along the slider.
- **M5. A marker bound to a parameter**: a point riding a curve at x = a parameter, with its drop lines and value. Today
  two dashed curves that run across the whole window.
- **M6. `from` on an authored point, and words of its own on it** (or its value held back). Today the points force two
  more instruments (`marked`, `marked-all`).
- **M7. The equation as the course writes it**: a typeset statement in the course's symbols (v_n, R, B, T, k: capitals
  and a subscript), a worked example and an assumption with its *breaks when*, which the Equation Bench had as panes.
  Today the 400-character note.
- **M8. A family in one hue**, its members told apart by weight and label (the sketch's violet family). Today each curve
  takes the next hue.
- **M9. A step that sets parameters** (the Drive's *R × 100*, *B × 4* as one press each). Today one sweep per graph and
  the presenter's hand. (A `demonstration`'s stops vary parameters and fill captions with derived values; whether one
  runs on a log–log graph beside an activity's steps and `from` was not verified.)

**Not this card's**: the on-circuit version (Electronics: resistor thermal noise and a noise analysis); a spectrum; the
`bobble` stream (cards 1, 2, 5: the Coding Bench).

**Benches' answer (crossing 2789, 2026-12-22)**: the work is buildable today as the stand-in; the missing features wait for their unit MTH19c. Card 3, `s6-two-steps`: the Readings card hides the 806 µV line's label, so **the window's top is raised from 1 000 to 10 000 µV** (one empty decade; nothing else moves).

## 13. Stand-in for the lecture

If a Maths work cannot be shown in the course on the day: **the PLAN's own Equation block**, which exists in Studio
today (as D2-020-06 read it): `statement: v_n = sqrt(4*k*T*R*B)`, symbols with units, `graph: { against: R, domain: [100,
10000000], scale: { x: log, y: log }, hold: T 200–400 (300), compare: { name: B, values: [1000, 10000, 100000] },
markExamples: true }`, four examples (1 kΩ, 10 kΩ, 100 kΩ, 1 MΩ at 10 kHz and 300 K: 0.407, 1.287, 4.07, 12.87 µV, printed
with prefixes by `formatQuantity`), the assumption with its `breaksWhen`. It shows s0, s3, s4 and s5. It **cannot** show:
the two reference levels (B060's lines were built on the Maths Graph, not on the Equation block: 526's answer) – the two
steps go in the 10 kΩ example's note (*1/626 of 806 µV; 1/6 of 7.81 µV over the same bandwidth*); the marker at R and the
B × 4 re-run as a moving line (its `hold` sliders are not mirrored to the wall: the presenter says the two re-runs over
the family); 10 kΩ's value held back (`markExamples` marks all four). It loses B6 on s1–s2 and B9 on the numeric. The
Flow needs no other words. Nothing is made twice: the block's numbers are this spec's.

## 14. Findings for the owner

**Decided, 2026-12-22** (owner in the chat: *"Apply all recommended"*; the brief page's boxes left empty). F-c3-1 (a), F-c3-2 (a); F-c3-3 applied **as the brief page put it** (statement *"The equation derives the number rather than asserting it."*; objective *"…from resistance and bandwidth, and say why…"*; the cue *"[[demo]] Maths Bench: …"*: the page's wording, which names the bench in the cue, where this section's (a) did not); F-c3-4 (a) applied (+4 words); F-c3-5 (a); F-c3-6 (a): six fences, no word changed; F-c3-7 (a); F-c3-8 (a), the PLAN's Status now *"needs the Maths Bench's Graph (crossing) · on-circuit version needs Electronics…"*. Where the text below says *open*, *awaits* or *nothing is changed until the owner answers*, read it as the record of what was asked: `en.md` now carries every decision, and nothing in this section is open.

- **F-c3-1 (proposal) — The re-runs start at 1 kΩ, not 10 kΩ.** The PLAN's Drive gives the factors, not the start. From
  10 kΩ (as the brief page drew it) the re-run shows 1.29 → 12.9 µV, which is the numeric's answer, on the wall a minute
  before it is asked. Options: (a) from 1 kΩ: 0.41 → 4.07 µV, then B × 4 at 100 kΩ: 4.07 → 8.14 µV (**recommended**: the
  same two factors, and both ends of the first re-run are two of the four points the room meets next); (b) from 10 kΩ as
  the brief page: 1.29 → 12.9 µV, then 2.57 µV.
- **F-c3-2 (proposal) — p7 marks 10 kΩ's value one paragraph before the numeric asks for it.** The PLAN's points are
  *"(0.41, 1.29, 4.07, 12.9 µV) as data points"*, shown at p7; p8 then asks *"10 kΩ, room temperature, a 10 kHz bandwidth.
  How many microvolts?"*. Options: (a) at p7 the bench prints three values (1 kΩ, 100 kΩ, 1 MΩ) and marks 10 kΩ with an
  upright labelled *10 kΩ: ?*; its dot and 1.29 µV arrive at the numeric's reveal (**recommended**: no word of the Flow
  changes, all four resistances are marked, the answer is earned; the room can also see that 10 kΩ lies halfway between
  0.41 and 4.07 on a log axis); (b) all four values at p7, as the PLAN (the numeric becomes a reading exercise); (c) the
  numeric moved before p7 (the Flow reordered: the owner's to do).
- **F-c3-3 (accuracy, A4) — The statement and p2 name "the Equation Bench".** *"The Equation Bench derives the number
  rather than asserting it"* (the statement, on the wall), *"[[demo]] Equation Bench — a resistor feeding the ADC
  input…"* (p2) and the objective (*"…on the Equation Bench"*). Since D2 the room sees the Maths Bench's Graph (the wall's
  band reads *Maths Bench* and *Graph*); if the stand-in plays instead, it sees the Equation Bench. As D2·030-F6 (old tool
  names). Options: (a) wording true on either bench: statement *"…The equation derives the number rather than asserting
  it."*; p2 *"[[demo]] The equation and its graph: a resistor feeding the ADC input, and its thermal noise from
  resistance, temperature and bandwidth."*; objective *"Derive a thermal-noise floor from resistance and bandwidth with
  its equation, and say why high-impedance nodes are noisy."* (**recommended**); (b) name the Maths Bench in all three
  (wrong if the stand-in plays); (c) keep until the bench on the day is known (the finding stays open).
- **F-c3-4 (proposal, consistency) — The spoken ask drops the two factors.** p3: *"raise the resistance. Then widen the
  bandwidth. What does the noise result do each time?"*; the POE's card, its options and the reveal are about *a
  hundredfold* and *four times*. The card on the wall states them, so nothing is false. Options: (a) p3 *"Before I re-run
  it: raise the resistance a hundredfold. Then widen the bandwidth four times. What does the noise result do each
  time?"* (+4 words) (**recommended**); (b) keep.
- **F-c3-5 (proposal) — How the bench shows the S52 harvest** (F1's decision: *"the bench marks 250 → 860 on the table's
  peak-to-peak column"*). Options: (a) D2·020 card 5's redrawn table shown again (the same Figure and SVG, its ±0.256 V
  peak-to-peak sub-column, with one new stop bracketing rows 250 and 860: *18.53 → 35.83 µV, × 1.93; √3.44 = 1.85*)
  (**recommended**: p12 says *"look again at the ADS1115's table"*, and the room recognises the table it saw half an hour
  earlier; a done scene reused); (b) a fourth Graph instrument instead: the table's eight peak-to-peak values as points
  against data rate on log–log axes, the level *one count: 7.81 µV*, and the √ law through 250 SPS (25.54 and 34.37 µV at
  475 and 860 against the table's 25.95 and 35.83) (a new picture for 25 words; kept as a Study explore if wanted);
  (c) both; (d) nothing on the bench: the presenter says it over s6.
- **F-c3-6 (proposal) — The card as six showings under one heading.** An activity takes the wall, and a Flow fence
  belongs to the block before it, so the one fence becomes six, **no word changed**: the Graph (p1, p2) · the poe (p3, p4)
  · the Graph (p5–p7) · the numeric (p8, p9) · the Graph (p10, p11) · the Figure (p12, p13). Options: (a) as specified
  (**recommended**; needs §12 M1); (b) the Graph once, both activities in Study only (the wall never asks: not
  recommended); (c) the poe before the Graph appears (the PLAN says *"before the re-runs"*, not before the bench).
- **F-c3-7 (to source) — F5's "real bandwidth" is not in the datasheet.** F5 (decided) gives the teacher tip the
  ADS1115's real bandwidth. SBAS444E (December 2024) states none: only Figure 5-21's curve at 8 SPS and §7.3.6's
  single-cycle settling (§8). Options: (a) the tip gives the bound and says so: *below the data rate: at most 860 Hz,
  0.38 µV, 1/21 of a step; about half that for a plain average, our estimate* (**recommended**; in §7d); (b) someone reads
  Figure 5-21 on the page and the tip gives its −3 dB point at 8 SPS, scaled by the data rate; (c) no figure in the tip.
- **F-c3-8 (proposal) — The rest of what this spec adds**: the note (the equation, its units, the PLAN's assumption); the
  work in kΩ, kHz and µV until prefixed ticks exist; R 1–1 000 kΩ, B 1–100 kHz, T 200–400 K; the two reference labels;
  two decimals; the seven `say` sentences and all French drafts; the teacher tip (§7d) and the three explore tasks (§7e);
  the family in the bench's own three hues (the sketch's single violet is not available); the PLAN's Status line to read
  *"needs the Maths Bench's Graph (crossing)"*. Options: (a) all (**recommended**); (b) all but the explore tasks;
  (c) say which.
- **F-c3-9 — Time, reported only**: the card 4.5 min, 2.4 on the bench; the module ≈ 24 of 35 min by the brief. Nothing
  is trimmed.

## 15. Acceptance: how we know it is built right

- The work passes the bench's checker and its schema with no refusal; every `from` names a step; every label is within
  its length in both languages.
- `floor` at its first values draws three straight lines half a decade apart; at R = 10, B = 10, T = 300 the level reads
  **1.29**; the sweep ends at R = 100 with the level at **4.07**; B at 40 puts it at **8.14**; T at 200 and 400 give
  **1.05** and **1.49** at (10, 10).
- `marked` shows A (1, 0.41), C (100, 4.07), D (1 000, 12.87) on the 10 kHz line and the upright at 10; `marked-all` adds
  B (10, 1.29) and, from `s6-two-steps`, the levels at **805.66** and **7.8125** with their labels; no line meets the
  upper level anywhere in the window; the 10 kHz line meets the lower one at 368 kΩ.
- The poe fires before any slider is free; the numeric before B's value is on the wall (F-c3-1, F-c3-2).
- B1 one change per step; B2 only the marker and the dashed line move; B3 s0 still; B4 eight stills; B5 each `say`; B6
  the dashed marker, the dots, the levels; B7 two linked movers; B8 nothing flashes; B9 both reveals wait; B10 the two
  explains; B11 R, B, T one slider away after each reveal; B12 the wall flat; B13 values and key terms only; B14 labels
  at their dots and lines; B16 picture, `say`, sliders; B17 everything on one pair of axes; B20 the strip and the tip.
- C2 at 1920 × 1080 and 1024 × 768 (§10's three checks); C3 the sweep lands; C4 position, words, dashes; C5 keys; C6 at
  320 px; C8 the print form. D rows as §8. E1–E6 in both themes, English and French.
- The stand-in (§13) compiles and prints 0.407, 1.287, 4.07 and 12.87 µV, checked on the lecture laptop.
- **Six gates (this spec, 2026-12-22)**: (1) realism: the real law, real constants, the two real converter steps, real
  ranges; the ADS1115 named under the owner's exception, no logo ✓; (2) science: mean-square 4kTRB, an open-circuit
  voltage, the model's limits on the stage and in the tip; the ADS1115's bandwidth stated only as far as its datasheet
  goes ✓, **one figure to source** (Figure 5-21's curve); (3) maths: every number of the statement, PLAN, both ASKs and
  the Flow recomputed in Node (§8), the bench's unit factor derived ✓; (4) visualization: slope ½ on log–log, both steps
  as levels on the same axis, the two re-runs as two separate moves, the answer held back until asked ✓; (5) consistency:
  the PLAN's numbers to the digit, the sketch's window, S10 and S52 against their sources, D2·020's table; **one accuracy
  finding raised (F-c3-3)**; our own two slips fixed (§8); (6) design: one slider row, labels within the bench's limits,
  three label checks named for the build (§10), EN and FR drafted ✓ on paper, to check on the built work.
  **Spec-ready (2026-12-22)**: every finding and proposal of §14 is decided and applied; the build is asked of the Benches lane by crossing.
