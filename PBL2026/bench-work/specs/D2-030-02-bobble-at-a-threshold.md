```yaml
id: D2-030-02-bobble-at-a-threshold
card: "Bobble at a threshold"
module: notes/Day02/030-noise/en.md
bench: Coding                     # the PLAN's bench; the owner's D1 (2026-12-22): one codebook work serves cards 1, 2 and 5
library: "noise-bobble (a Coding Bench work, `noise-bobble.codebook`, format 1; its parts `bobble`, card 1, spec D2-030-01, and `rss`, card 5, are specified in their own specs). This card's part is the section `threshold`: a note showing the firmware's line as the PLAN writes it, and one program, `threshold-run` (Python, profile python-p3@1): card 1's stream (the same converter model, the same seed) into one decision a sample, the picture of §3 drawn from its samples and its relay states, and the work's two sliders (`level`, `sigma`)"
dimensions: 2D
stand_in: "until the bench draws a picture: the same program as text on today's Coding Bench (one cell per drive state, the switchings printed; the recorded run in Preview); until the bench is released at all: stills of the approved sketch (`bench-work/previews/u021-preview.html`, card 2) on a Figure block (§13)"
optional_benches: []
real_thing: "firmware on a microcontroller that reads its 12-bit converter 1,000 times a second and drives a relay output from one comparison with a set point (code 2048, 1.650 V on a 3.3 V reference); the relay shown as an indicator lamp, as the PLAN draws it"
minutes: 1.2                      # on the bench: the parts, the three drive states, and p3 held (§2)
card_minutes: 2.2                 # the whole card, the poe included (§2)
status: spec-ready                # owner 2026-12-22: every recommended option (§14); the build is asked of Benches by crossing
learner_action: poe               # the PLAN's ASK, before the statement and before the bench appears (§7a)
predictions: []                   # the ASK is the PLAN's
seeds: [S53 (plant)]              # harvested in D2·040; the seed has no line in the Flow yet (F-c2-2)
key_variable: "the relay's state, one decision a sample, against where the steady input sits beside the set point"
time_scale: "slowed 250 ×: 4 samples a second on the stage, 1,000 a second on the board; the first 16 samples of each state are played, then the rest of the second lands whole"
steps: 4                          # s0 (meet the parts), s1–s3 (the PLAN's Drive)
```

**Written 2026-12-22 (U021)** with spec `D2-030-01-last-digit-bobble`, which this one leans on: **what the Coding Bench
offers today is read there** (its opening section: a notebook of cells, Python only, text output, no stage, no slider
reader, no paced play; nothing released), as are the work's file, the converter's model and the seed. The owner's choices
on the U021 brief (*"Apply all recommended"*) that reach this card: **F2** (the input at 2047.9 LSB on the truncating
converter: 36.9 % and 466 a second) and **D1** (one codebook work for cards 1, 2 and 5). The approved look is the brief
page's `draw2` (`bench-work/previews/u021-preview.html`, card 2): the program's line, the relay's state drawn as a trace
under the same samples, a lamp and a counter of switchings a second. The owner's text is quoted as it stands in `en.md`
today. **Everything beyond the PLAN is a Proposal**, listed in §14; one point in the owner's text is raised there as
**accuracy** (F-c2-1). Nothing in `en.md` is changed by this spec.

## 1. What the room must understand

- **Statement** (verbatim): *Bobble matters most when an action is taken as a value crosses a threshold. A reading that
  bobbles above and below the critical value turns a measurement problem into a decision problem.*
- **SHOW** (verbatim from the PLAN): *Coding Bench — `threshold`: the `bobble` stream (input 2047.9 LSB, σ = 0.3 LSB, 1,000
  samples a second) into `if (code >= 2048) relay = ON; else relay = OFF;`, the relay drawn as a lamp beside a counter of
  switchings per second.*
- **Drive** (verbatim): *input well below the set point (lamp steady) → input at 2047.9 (lamp flickers, counter near 470 a
  second) → σ = 0 (lamp steady again).*
- **Look for** (verbatim): *a steady input making hundreds of decisions a second.*
- **Status** (verbatim): *needs Coding Bench: `threshold` (reuses `bobble`'s ADC model)*
- **SEED** (verbatim): *plants S53 — "Hold on to that chattering relay. The firmware will learn to calm it, and it will
  charge us for it."*
- **Bench and library.** The **bench** is the Coding Bench. The **library** is `noise-bobble`; this card is its section
  `threshold`: the note `threshold-c` and the program `threshold-run`. The PLAN names the target bench.
- **Insight**: *the firmware decides again at every sample, so a reading that bobbles across the set point switches the
  output hundreds of times a second from an input that never moved; the same bobble three steps lower switches nothing.*
- **Kind of knowledge**: *a process through stages* (sample, compare, switch, once a millisecond) and *a contrast between
  two states* (the same bobble below the set point and on it). B17 applies: the samples and the relay's trace share one
  time axis, the cause above its effect. B15, B18, B19 do not.
- **Why this bench, and why not a still.** The point is one line of firmware. The room reads the line, then watches what
  it does to a stream it already knows from card 1: each sample above the set point lifts the trace, each one below drops
  it. A still shows a chattering trace but not that every edge is a decision the program just took; the Coding Bench shows
  the line and its consequence together, from a real run.
- **Key variable**: the relay's state against the samples, read as switchings in one second.

## 2. Time

The card's Flow is **75 words** in one fence (counted from `en.md` 2026-12-22 by the brief's rule; `pw.mjs` in the
session scratchpad): p1 28 (`[[ask]]` *"Suppose your firmware switches a relay…"*), p2 0 (`[[pause]]`), p3 47 (*"Bobbling
is of significant concern…"*). p1 is the poe's question, counted in the activity. **47 words are spoken outside the
activity = 0.36 min.** The Flow has no `[[demo]]` and no `[[reveal]]` on this card, and no line for the seed (F-c2-2): the
table counts the presenter's lines over s0–s3 at the length of the draft in §14 (85 words, 0.65 min) and says so.

| Beat | Minutes | Source of the number |
|---|---|---|
| The poe: p1 the question (28), the answer window, the tally (p2 `[[pause]]`) | ≈ 1.0 | the U021 brief's figure for a poe, question included |
| s0 the bench opens: meet the parts (≈ 5 s, still) | 0.08 | 5 s |
| s1–s3 the reveal: the presenter's lines, unscripted today (estimated at the §14 draft's 85 words, the seed included), two plays of 4 s over them, ≈ 8 s of waiting on the stage | 0.78 | 85 ÷ 130 + 8 s |
| s3 held (no noise, the lamp steady): p3 *"Bobbling is of significant concern…"* (47) | 0.36 | 47 ÷ 130 |
| **Card total / of which on the bench** | **2.2 / 1.2** | 2.22 / 1.22 |

p3 is spoken over a **held** state (B13).

**Module check** (D2·030 `targetMinutes: 35`): the Flow is 1,149 words = 8.8 min (cards 152, 75, 330, 150, 112, 210, 120);
the brief estimated ≈ 24 of 35 min; cards 1 and 2 together are 5.3 min by their specs' tables. If F-c2-2 (a) is taken the
Flow grows by 85 words (0.65 min), already in this table. Reported, not trimmed.

## 3. The scene: what is on the bench

### 3a. The cells (in the work of spec D2-030-01 §3a, real fields)

```json
{ "id": "threshold", "kind": "section",
  "title": { "en": "Bobble at a threshold", "fr": "Le flottement sur un seuil" } },
{ "id": "threshold-c", "kind": "note",
  "text": { "en": "On the microcontroller, in C:\n\n```c\nif (code >= 2048) relay = ON; else relay = OFF;\n```\n\nHere, the same decision in Python, fed by the stream of the last section.",
            "fr": "Sur le microcontrôleur, en C :\n\n```c\nif (code >= 2048) relay = ON; else relay = OFF;\n```\n\nIci, la même décision en Python, alimentée par le flux de la section précédente." } },
{ "id": "threshold-run", "kind": "code", "editable": true, "reveal": [9],
  "label": { "en": "One line of firmware, 1,000 decisions a second", "fr": "Une ligne de micrologiciel, 1 000 décisions par seconde" },
  "source": "… the program of §3b …",
  "presenter": { "en": "… §7d …", "fr": "… §7d …" } }
```

The work's two `controls` (`level`, `sigma`: spec 01 §3a) drive this program too: it has the same two names. `allow.cells`
holds `threshold-run`. The note's fence is the PLAN's line, character for character (F-c2-3).

### 3b. The program `threshold-run` (43 lines; run on the bench's own machine and on the reference, §8)

```python
def firmware():
    relay = OFF
    states = []
    for n in range(SAMPLES):
        code = read_adc()
        if code >= 2048: relay = ON
        else: relay = OFF
        states.append(relay)
    show(states)

# The converter, modelled: 12 bits on 3.3 V, one step (LSB) = 805.66 µV.
import math
import random

random.seed(673)    # the same noise on every run
OFF = 0
ON = 1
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

def show(states):
    switchings = 0
    before = OFF
    for relay in states:
        if relay != before:
            switchings += 1
        before = relay
    print("first 40 states:", *states[:40])
    print(f"ON for {100 * sum(states) / len(states):.1f} % of the samples")
    print("switchings in one second:", switchings)

firmware()
```

- **Lines 1–9 are the firmware**, first, so that `reveal: [9]` shows them alone on the wall. **Lines 6 and 7 are the
  PLAN's line** in Python: the same comparison, the same two assignments, one decision a sample.
- **Lines 11–30 are card 1's converter**, word for word (the same model, the same `random.seed(673)`), so the stream is
  card 1's own: sample for sample the codes this program reads are the codes `bobble-run` counted (the PLAN's *"the
  `bobble` stream"*).
- **`show` is the bench's counter**, not firmware: it counts the changes of the relay's state over the second, starting
  from OFF (the relay is open at power-up).

### 3c. The picture (the stage, beside the firmware's nine lines; ids stable)

| Part (id) | What it is, with its real values | Source |
|---|---|---|
| `axis-codes` | Card 1's vertical axis, unchanged: steps (LSB) from 2043.5 to 2051.5, eight code bands from 2044 to 2051, each from its own whole number up to the next | spec 01 §3c (one mapping for both cards) |
| `set-point` | A solid horizontal line on the lower edge of code 2048's band, labelled *set point: code 2048*; the bands at and above it carry the lamp's tint, faintly | the PLAN's `code >= 2048` |
| `level-line` | The steady input, dashed, labelled *the input: 2047.9 LSB, steady* | card 1 |
| `samples` | The first **200** of the run's 1,000 samples (0.2 s), one dot each at 5 px a sample (card 1's step), each at its value before the converter | `draw2` (*"200 samples at 1 kS/s"*); card 1 |
| `relay-trace` | Under the strip, on the same sample axis: a step line between two levels, *ON* above and *OFF* below, one sample wide a step, drawn from `states` | `draw2`; the program's `states` |
| `lamp` | A round indicator at the right of the trace: filled and lit with the word *ON* when the relay's state at the play's position is ON, an empty ring with *OFF* otherwise; labelled *relay output* | the PLAN's *"the relay drawn as a lamp"* |
| `counter` | A tile: *switchings in one second* and its number, large (**466** at the default state) | the PLAN's *"counter of switchings per second"*; the program's last line |
| `on-share` | A tile: *ON for* **36.9 %** *of the samples* | `draw2`'s *"samples at or above 2048"*; the program's second line |
| `sliders` | The work's two sliders, as on card 1: *Input* **2047.9 LSB** · *Noise, standard deviation (σ)* **0.30 LSB** | spec 01 §3a |
| `scale-note`, `model-note` | Card 1's, unchanged: *slowed 250 ×: 4 samples a second here, 1,000 a second on the board*; *modelled: equal steps of 805.66 µV (12 bits on 3.3 V), Gaussian noise, each sample independent* | A5, A6 |

**Meet the parts** (s0, B3), one line each, EN · FR: *the firmware: one comparison for every sample* · *le micrologiciel :
une comparaison à chaque échantillon* (lines 6 and 7 marked in the code); *set point: code 2048* · *seuil : code 2048*;
*relay output* · *sortie du relais*; *switchings in one second* · *commutations en une seconde*; *the relay's state,
sample by sample: the first 0.2 s* · *l'état du relais, échantillon par échantillon : les 0.2 premières secondes*.

**Other words on the stage**, EN · FR: *ON* and *OFF* (not translated: they are the program's names); *ON for 36.9 % of
the samples* · *ON pendant 36.9 % des échantillons*; *the input: 2047.9 LSB, steady* · *l'entrée : 2047.9 LSB, stable*;
*the first 200 of 1,000 samples, one after another* · *les 200 premiers des 1 000 échantillons, l'un après l'autre*; the
two notes as card 1's. With F-c2-1 (a): *switchings commanded in one second* · *commutations commandées en une seconde*.

**Values beside their element** (B14, B16): the counter's number in its tile; the share in its tile; the lamp's word
under the lamp; the input's value on its line; each slider's value at its right. The program's text output under the
cell is the same three facts as text (§8).

**Labels** (B14): *ON* and *OFF* at the left ends of the trace's two levels; the set point's label on its line; nothing
moves but the input's tag, which rides its line.

**Colours and their second channel** (C4), as the approved `draw2` and card 1 (gate 5): a sample **below the set point:
teal, a filled dot**; **at or above it: amber, a ring**; the relay's trace amber, also carried by its two labelled levels;
the lamp amber when ON, also carried by its fill and the word *ON* or *OFF*; the set point by its solid line and label,
the input by its dash and label. On this card a dot's colour says which side of the set point it fell (on card 1, which
side of the nearest edge); at the default state the two readings give the same dots.

**Key framings** (B18): one, *Home*.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each step is one state of the two sliders, a stop of the story with its own title (the `say`). A state plays its first 16
samples at 4 a second, then the second lands (the dots and the trace to 200, the counter and the share over 1,000).
Numbers are the seeded run's (§8).

| # | id | Flow paragraph (first words) | What changes (`say`), EN · FR | Overlay for the room | Presenter's control |
|---|---|---|---|---|---|
| — | the poe | p1 `[[ask]]` *"Suppose your firmware switches a relay when the reading crosses a set point…"*, p2 `[[pause]]` | (§7a) | the activity (widget-focus), before the statement | the activity |
| 0 | `t-parts` | (the bench opens; no words in the Flow, F-c2-2) | One line of firmware decides the relay at every sample; here is where its decisions will show. · Une ligne de micrologiciel décide du relais à chaque échantillon ; voici où ses décisions s'afficheront. | the firmware's nine lines, 6 and 7 marked; the strip with its set point; the empty trace; the lamp *OFF*; the counter blank | (the slide opens) |
| 1 | `t-below` | (the Drive: *"input well below the set point (lamp steady)"*) | Three steps below the set point the reading bobbles as before, and the relay does not move. · Trois pas sous le seuil, la lecture flotte comme avant, et le relais ne bouge pas. | input **2044.9 LSB**, σ **0.30 LSB**; the dots in the bands of 2044 and 2045; the trace flat on *OFF*; counter **0**; *ON for 0.0 %* | Next (the run) |
| 2 | `t-on-it` | (the Drive: *"input at 2047.9 (lamp flickers, counter near 470 a second)"*; the poe's reveal) | The same bobble on the set point: 466 switchings in one second, from an input that never moved. · Le même flottement sur le seuil : 466 commutations en une seconde, pour une entrée qui n'a pas bougé. | input **2047.9 LSB**; the trace chattering (90 edges in its 0.2 s); counter **466**; *ON for 36.9 %* | Next (the input to 2047.9) |
| 3 | `t-quiet` | (the Drive: *"σ = 0 (lamp steady again)"*), then p3 *"Bobbling is of significant concern…"* held | No noise: every sample is 2047, and the relay stays off. · Sans bruit : chaque échantillon vaut 2047, et le relais reste ouvert. | σ **0.00 LSB**; the dots on the line; the trace flat on *OFF*; counter **0** | Next (σ to 0); held over p3 |

Suggested words for the strip (B20) until the Flow scripts the reveal (F-c2-2): s0 *"Here is that one line, fed by the
same stream."*; s1 *"Well below the set point: steady, bobble or no bobble."*; s2 *"On the set point: 466 switchings in
one second."*; s3 *"Take the noise away: steady again."*

### 4b. Motion, cues and stills

| # | Motion (pace: 4 samples a second) | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion (C3) | Still (B4) |
|---|---|---|---|---|---|---|
| 0 | none (the slide appears) | 0 | lines 6 and 7 marked in the code; the set point's label arrives with its line | hold | same | s0 |
| 1 | 16 samples arrive one by one (4 s): each dot drops into its band, the trace extends flat on *OFF*; then the second lands | 1 (the samples; the trace is linked to them) | each arriving dot is lit for its sample; the lamp stays an empty ring with *OFF*; the counter reads 0 | hold | lands whole: 200 dots, a flat trace, 0 | s1 |
| 2 | the cloud and its line slide up three steps (0.6 s, ease); 16 samples (4 s): each dot at or above the set point lifts the trace and lights the lamp, each one below drops it (7 edges in the 16); then the second lands: the trace to 0.2 s, the counter to 466 | 2 (the samples; the trace and lamp, linked to them) | the cue travels down the causal chain: the arriving dot is lit, then the trace's new segment under it, then the lamp (B6); the counter counts up with each edge | hold | lands whole: 200 dots, the chattering trace, 466, *ON for 36.9 %* | s2 |
| 3 | the dots slide onto the line as σ goes to 0 (0.6 s); 16 samples (4 s): nothing changes; lands | 1 | the σ slider's value; the lamp an empty ring with *OFF*; the counter back to 0 | hold, over p3 | lands whole | s3 |

**The lamp never flashes at the real rate** (B8, WCAG 2.3.1; F-c2-5): at 4 samples a second it changes at most four times
a second, two flashes, under the limit of three; in the seeded run it changes 7 times in the 4 s of s2. After the play it
is still, showing the state at the end of the trace's 0.2 s (OFF in the seeded run). The 466 is read from the counter and
the trace, not from a blur. Each play is the presenter's Next; *Replay* plays the state's 16 samples again. Four stills,
each with its `say`.

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): on the wall the presenter, with Next and Back; the wall draws the stage, the sliders and the nine
lines flat and runs nothing (the leader's device runs the program and plays the stream). In Study Mode and Scope the
learner paces.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the section `threshold` alone: the note with the C line, the program at its first nine lines, the stage, the two sliders; the play bar's *from the start*, *back*, *play*, *next* and the step's name; **Run**; *full screen*. On the wall the sliders are flat at the presenter's values |
| View (details) | everyone | the whole notebook and its outline; the whole program (43 lines); **Run**, **Run all**, **Interrupt**, **Restart**; the two sliders, free: *Input* 2044.0 to 2050.0 LSB in steps of 0.1, *Noise, standard deviation (σ)* 0 to 1.50 LSB in steps of 0.05; *Replay*; the program's text output under the cell |
| Edit (session only) | everyone; a student's own copy | the editor on `threshold-run` (`allow.cells`), **Run**, **reset**, **compare**: a learner may move the set point (line 6), change the seed (line 15), or try a cure of their own before D2·040 gives one; nothing is saved to the course |
| Authoring (Course Studio) | authors | Outline, Info, Cells (`source`, `reveal`, `label`, the note's `text`, the presenter's note), Runtime (profile `python-p3@1`, the steps, the seed), Checks, Configure (`allow`), Finish (`recorded` baked, publish) |

- **The presenter's strip** (B20): the next stop's title (the `say`) and the cell's presenter note (§7d), by `story/notes`;
  keys: Next and Back (arrows, Page Up/Down, the clicker); Replay and Run on the keys the views give the play bar.
- **Study Mode and Scope**: the four stops walked alone; after s3 the sliders are free (B11) and the explore tasks of §7e
  open.
- **Phone** (C6): portrait: the strip and, directly under it on the same sample axis, the trace; then the lamp, the
  counter and the share on one row; then the two sliders one per line; then the step's title; then the firmware's nine
  lines; then Back and Next at 44 px. The fallback is the four stills with their `say`.
- **Locked for this card**: nothing on the bench (the poe has been answered before the bench appears); in Study, the
  bench opens after the poe.

## 6. The frame

As card 1's (spec 01 §6): the bench draws no chrome of its own.

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| The play bar, *play* group | yes | the stop's title (the `say`) | the four stops of §4a |
| The play bar, the bench's own keys | Run (Preview, View); Run all, Interrupt, Restart in View | — | — |
| The stage | yes | `counter` (switchings in one second) | the picture of §3c; under it the cell's text output |
| The controls' row | yes | each slider's value | *Input*, *Noise, standard deviation (σ)* |
| The note above the program | yes | — | the firmware's line in C, as the PLAN writes it |
| The trace | no | — | the run passes the trace's 10,000 steps; `allow.trace: false` |
| Edit's tools (run, reset, compare) | yes, in Edit | — | — |
| The presenter's strip (the host's) | yes | the next stop's title | the note of §7d |

The legend is two lines under the strip (teal filled dot *below the set point* · *sous le seuil*; amber ring *at or above
the set point* · *au seuil ou au-dessus*). The relay's trace sits under the strip, never over it.

## 7. Thinking, not watching

- **7a. The PLAN's ASK** (verbatim): *poe (before the statement) — "Your firmware switches a relay when the reading crosses
  a set point, and the reading is bobbling right on it. What does the relay do?" · options: Switches once and stays |
  Chatters on and off | Stays off: the average is below the set point | Stays on · answer: Chatters on and off · reveal:
  the lamp and the switching counter · explain: Each sample is a fresh decision, and with 0.3 LSB of noise a value 0.1 LSB
  below the boundary crosses it on about a third of the samples, several hundred switchings a second at 1 kS/s. · depth:
  understand · practice: developing models.* It fires at p1, **before the statement and before the bench appears**; **s2
  reveals it** (the lamp and the counter at 2047.9), with s1 before it as the contrast and s3 after it as the check.
  *SEED S53* (§1): no paragraph of the Flow speaks it: F-c2-2.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain. In Study, done means the poe answered and the input slider moved
  from below the set point onto it.
- **7d. Teacher tip** (B20; **Proposal**, F-c2-6), the cell's `presenter` note, within the format's 600 characters (390
  and 445):
  - EN: *Expect "it stays off: the average is below the set point". Ask: does the if see an average, or one sample? The
    466 are commands: a mechanical relay needs milliseconds to move, so it buzzes and wears; a solid-state output follows
    every one. Another seed gives 430 to 500. Noise that is not independent from sample to sample switches less often. The
    cure comes in the next module, at a price.*
  - FR: *Attendez-vous à « il reste ouvert : la moyenne est sous le seuil ». Demandez : le if voit-il une moyenne, ou un
    seul échantillon ? Les 466 sont des ordres : un relais mécanique met des millisecondes à bouger, il grésille et
    s'use ; une sortie statique suit chaque ordre. Une autre graine donne de 430 à 500. Un bruit qui n'est pas indépendant
    d'un échantillon au suivant commute moins souvent. Le remède vient au module suivant, et il a un prix.*
- **7e. Explore** (B11; **Proposal**, F-c2-6), in Study after s3: (1) *Noise at 0.30: how far below the set point must the
  input sit before the relay switches fewer than ten times a second?* (about 0.77 of a step, 2.6 σ: at 2047.2 the
  exact figure is 7.6 a second, at 2047.3 it is 19.4); (2) *Input at 2047.9: raise the noise to 1.00. Does the relay
  chatter much more?* (hardly: 497 a second expected against 466, because nearly half the samples are already on each
  side); (3) in Edit: *change line 7 to `elif code < 2047: relay = OFF`, so that the relay turns on at 2048 and off only
  below 2047. Count again.* (the seeded run drops from 466 switchings to **1**: the relay turns on at the eighth sample and
  never off, since no sample of this run falls below 2047; it is then ON for 99.3 % of the second with an input below the
  set point, and what such a margin costs is D2·040's subject).

## 8. Faithfulness (the quality bar)

**The model** (A2): card 1's (spec 01 §8): 12 bits on 3.3 V, truncating, LSB = 805.664 µV; Gaussian noise of σ in LSB
before the converter, each sample independent; 1,000 samples a second (the PLAN's). The set point is code 2048: the relay
is ON for an input, noise included, of 2048.0 LSB or more (1.650000 V).

**Arithmetic** (Node 24, 2026-12-22, `exact.mjs` and `win.mjs` in the session scratchpad):

- **The share ON** at 2047.9 with σ = 0.3: p = 1 − Φ((2048 − 2047.9)/0.3) = 1 − Φ(0.3333) = 1 − 0.63056 = **36.94 %**
  (the explain's *"about a third of the samples"* ✓; the code is 2048 on 36.93 % and 2049 on 0.01 %).
- **Switchings in one second**: the relay changes whenever two consecutive decisions differ; with independent samples
  that is 2·p·(1 − p) of the sample pairs: 2 × 0.36944 × 0.63056 = 0.46591, times 1,000 = **466 a second** (465.9; counted
  as the program counts, from OFF with 999 pairs, 465.8). The PLAN's *"counter near 470 a second"* ✓ and the explain's
  *"several hundred switchings a second"* ✓.
- **The seeded run** (seed 673, the stream of card 1): ON on **369** of the 1,000 samples (**36.9 %**), **466**
  switchings; in the first 16 samples 7 switchings; in the first 200 (the trace's 0.2 s) **90** switchings and 73 samples
  ON; the relay is OFF at the end of the trace and at the end of the second.
- **How much another run differs** (A2): over 4,000 unseeded runs of the same model the count has a mean of 465.6 and a
  standard deviation of 16.6; 95 % of them fall between 432 and 497. *"Near 470"* is the typical run, not only this one.
- **The other states**: at **2044.9** with σ = 0.3 the codes are card 1's, three steps down (2044: 63.1 %, 2045: 36.9 % in
  the run), and reaching 2048 would take a sample 10.3 σ high: ON for 0.0 %, **0** switchings ✓ (*"lamp steady"*). At
  2047.9 with **σ = 0** every code is 2047: **0** switchings ✓ (*"lamp steady again"*).
- **For the explore tasks**: at 2047.5 with σ = 0.3, p = 4.78 %, 91 a second expected (92 in the seeded run); at 2048.0,
  p = 50 %, 500 expected (488 in the run); at 2047.9 with σ = 1, p = 46.0 %, 497 expected (488 in the run); at 2047.2, p =
  Φ(−2.667) = 0.38 %, 7.6 a second; at 2047.3, p = 0.98 %, 19.4 a second; ten a second at 0.772 of a step below the set
  point (2.57 σ). At 2047.4, the input the PLAN had before F2, it is 44.5 a second, the *"≈ 44"* of `ACCURACY.md` ✓.
- **Explore (3), run on the machine and on the reference** (the program with line 7 as `elif code < 2047: relay = OFF`):
  the run's lowest sample at 2047.9 with σ = 0.3 is 2047.9 − 2.605 × 0.3 = 2047.12, above 2047, so the relay turns on at
  the first 2048 (the eighth sample) and never off: it prints *ON for 99.3 % of the samples* and *switchings in one
  second: 1* (87,830 steps; the same on both).
- **The poe's third option** (*"Stays off: the average is below the set point"*): the average of the codes is 2047 ×
  0.6292 + 2048 × 0.3693 + … = **2047.37**, below 2048 ✓, and the input itself is below it ✓; the option is wrong only
  because the `if` sees one sample, which is the card's point.

**The program's run** (Coding rows of section D):

- **Run on the bench's own machine** (ES-Tools' `code/python-machine`, `@exsight/tools` 0.103.1 as installed in
  `exsight-benches`, profile P3, Node 24): no issue from the static check; each state ends `done` in **86,194 to 89,135
  steps** (the budget is a million) and prints 153 to 156 characters.
- **Run on the reference** (CPython 3.15.0): **byte for byte the same output** for the seven states tried (2044.9, 2045.0,
  2047.5, 2047.9 and 2048.0 at σ = 0.3; 2047.9 at σ = 0 and at σ = 1).
- The output at the default state:

```
first 40 states: 0 0 0 0 0 0 0 1 0 1 1 0 0 1 0 1 1 0 0 1 1 1 0 1 0 0 1 0 0 1 0 0 0 0 1 1 1 1 0 1
ON for 36.9 % of the samples
switchings in one second: 466
```

- [x] The stage's counter and share are the program's own last two lines; the trace is its `states`.
- [n/a] *"compiles for the named MCU with a named toolchain"*: the program is a model run in Python (profile
  `python-p3@1`); the firmware's line is shown in C in the note above it, as text, and is not compiled (F-c2-3).
- [x] Timing: 1,000 samples a second is the PLAN's; the relay's own timing is not modelled and the stage says what the
  counter counts (F-c2-1).

**A1–A8** (on the owner's current text and on this spec): A1 ✓ (Node, above); A2 ✓ (truncating: `code >= 2048` is an
input of 2048.0 or more; no rounding anywhere); A3 ✓ (σ = 0; well below; the first sample from OFF; the input exactly on
2048.0 with σ = 0 gives a steady ON, since ⌊2048.0⌋ = 2048); A4 ✓ (the stream is card 1's, sample for sample; S53 against
its harvest in D2·040, *"The relay that chattered in 030: put any of these filters in front of it and it calms down. And
now it switches late. The steadiness and the delay are the same thing."*: the *"charge"* is the delay ✓, and D2·040 is
the next module ✓; D2·040's own open finding, D2·040-F2, is that module's); A5 with **F-c2-1** (a mechanical relay cannot
follow several hundred commands a second); A6 ✓ (*"about a third"* for 36.9 %; *"several hundred"* for 466; *"matters
most"*: s1 shows the same bobble mattering not at all three steps lower); A7: the relay's operate and release times in
F-c2-1 are a common PCB power relay's datasheet maxima (operate 10 ms max, release 5 ms max: Omron G5LE's datasheet, **confirmed 2026-12-22**; cited as a source only, no product is named on the stage); A8 ✓ (section D above).

**Simplifications and their on-bench labels** (A6), the exact words: card 1's two notes; *the relay's state, sample by
sample: the first 0.2 s*; *relay output* on the lamp; and, with F-c2-1 (a), *switchings commanded in one second*.

## 9. Faults and non-ideal behaviour

**PLAN FAULT**: none in the PLAN. The card is itself a fault shown (A2): the ideal (σ = 0, s3) beside the real (s2). What
the model leaves out:

- **The relay's own speed** (F-c2-1). A small electromechanical relay takes milliseconds to operate and to release; the
  mean time between this card's commands is 1,000 ÷ 466 = 2.1 ms. It cannot complete each switching: the armature buzzes,
  the contacts arc and wear. A solid-state output (a transistor, a solid-state relay) does follow every command. The lamp
  on the stage is the output the firmware drives, not the contact.
- **Noise that is not independent**: slower noise crosses the set point less often, in bursts; 2·p·(1 − p) is the
  independent case (in the tip).
- **The cure and its price** are D2·040's (S53): not shown here. Explore (3) lets a learner find a margin for themselves.
- **Proposal**, not taken on the wall: the click of a relay at each switching (the memory *sound the physics makes*). The
  Coding Bench has no Sound switch, and at the stage's pace it would be a slow tick that says nothing of 466 a second;
  left out, and listed in F-c2-6 for the owner to overrule.

## 10. Accessibility, legibility and print

- **Wall** (C2): the counter's number is the largest type on the stage; the share, the lamp's word, the set point's and
  the input's labels and the sliders' values at 32 pt; the firmware's nine lines at 32 pt mono beside the stage, lines 6
  and 7 marked; the note's C line at 32 pt mono above them. Check at 1920 × 1080 and 1024 × 768, in EN and FR, that the
  set point's label and the input's label do not collide at s2 (the two lines are 0.1 of a step apart: the input's tag
  goes under its line, the set point's above) and that nine lines of program and the stage fit side by side.
- **Reduced motion** (C3): every state lands whole (§4b); the four stills and their `say` carry the card.
- **Colour** (C4): dot against ring; *ON* and *OFF* as words on the trace and under the lamp; check amber against teal
  under the three colour-vision profiles.
- **Flashing** (B8): the lamp changes at most four times a second during a play and is still after it.
- **Keyboard** (C5): as card 1.
- **Print** (C8): the four stills with their `say`, the counter and the share as text; the program; the C line.
- **Languages**: the section's `title`, the note's `text`, the cell's `label`, the stops' titles, the stage's words and
  the presenter's note in `en` and `fr` (drafts ours, for the owner's review); *ON*, *OFF*, the C line, the program's
  comments and printed words are program text and stay as written (spec 01 §12 (h)).

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The section `threshold`: the note `threshold-c` and the cell `threshold-run` (§3a, §3b), EN and FR, in `noise-bobble.codebook` | JSON, `.codebook` format 1 | the Benches lane, from this spec (the program's text is §3b's, verified) | to ask by crossing, with card 1's |
| The stage's picture for this part (§3c): strip with set point, relay trace, lamp, two tiles | the bench's stage (COD14c, COD14d) | the Benches lane | to ask by crossing (§12) |
| The four stops with their titles (§4a) and the presenter's note (§7d) | in the work | the Benches lane; the words are this spec's | to ask by crossing |
| Stills s0–s3, EN and FR (`shots/`) | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md`, and the poe as a `poe` block | YAML in `en.md` | the author | to write once the block's spelling is known (spec 01 §12 (f)) |
| Stand-in stills from the approved sketch (§13), EN and FR | PNG from `u021-preview.html`'s `draw2` | the author | to render if the bench is not released in time |

## 12. Bench capabilities this needs

**Exists** (as spec 01 §12, read in source 2026-12-22; nothing is released): the work format with `section`, `note` and
`code` cells; a note's code fence drawn as text (the C line); the Python machine at `python-p3@1`, on which **this
program runs unchanged** (§8), an `if` and its `else` each with its statement on the same line included; text output,
mirrored; the story's stops (cell, `reveal` stage, run); the four views; Edit by `allow`; the recorded run in Preview.

**Planned**: `controls` with a reader, plots and the bench's drawing (**COD14c, COD14d**); **C for microcontrollers
(COD20a, after the first release)**, which would let lines 6 and 7 be the PLAN's line itself; a program pane wired to
another bench's part (**COD21**), which is where a real relay would come from.

**Missing: to ask of the Benches lane by crossing** (in the one request for `noise-bobble`; (a) to (h) are spec 01's and
serve this card too: the stream's picture, the paced play, stops that set the controls, layers and locks, running at a
reveal stage, one work for three cards, a control's value as its decimal, a program's words in two languages). This card
adds:

- (i) **A second row on the same sample axis**: a step line of a two-valued series (`states`) directly under the strip,
  its two levels labelled.
- (j) **A level across the strip with a tinted side**: the set point's solid line and the faint tint of the bands at and
  above it.
- (k) **An indicator**: a lamp with two states, its word under it, following the play's position, never changing more than
  four times a second, still once the play has landed.
- (l) **Readout tiles**: a number with its words and unit (*switchings in one second*, *ON for … % of the samples*),
  counting up during a play and landing on the run's value.
- (m) **Lines marked in the code by a stop** (lines 6 and 7 at s0), outside the trace (`pins` mark a line only while a
  trace is walked).

**Would help, not requested**: a C profile sooner than COD20a for this one line (F-c2-3 keeps the card honest without
it).

**Not this bench's**: a relay that behaves as a relay (coil, armature, contact bounce, wear) is the Breadboard Bench's
kind of part; the lamp here is an indicator of the firmware's output. Filters and hysteresis are D2·040's programs.

**Benches' answer (crossing 2788, 2026-12-22; nothing built, the stand-in stays)**: (i) the two-valued row, (j) the level with a tinted side, (k) the lamp (at most four changes a second, the bench's own limit), (l) the tiles: COD14d. (m) lines marked by a stop: COD14e. The rest as D2-030-01 §12.

## 13. Stand-in for the lecture

1. **The Coding Bench released without its stage** (text only): the section `threshold` as the note and **three `code`
   cells**, one per drive state, each the program of §3b with its two numbers set (`threshold-below` 2044.9 and 0.3;
   `threshold-run` 2047.9 and 0.3; `threshold-quiet` 2047.9 and 0), each with `reveal: [9]` and its `label` in `en` and
   `fr`. Each run stop prints its three lines (0 switchings; 466 and *ON for 36.9 %*; 0). It shows the line of firmware
   and the card's number. It loses the trace, the lamp and the samples (the PLAN's *"relay drawn as a lamp"*: the first
   40 states are printed as 0s and 1s instead), the sliders (B11) and the paced play, and it shows the model's lines on
   the wall once a cell's run is reached (the whole program's stop comes before its run).
2. **No release in time**: four stills rendered from the approved sketch (`u021-preview.html`, `draw2`, truncating, with
   card 1's strip above the trace) at the states of §4a, on a Figure block, the firmware's lines set beside them. It
   loses all motion and every control; the counter is a printed number.

Nothing is made twice: the program of §3b is the same text in the target and in case 1.

## 14. Findings for the owner

**Decided, 2026-12-22** (owner in the chat: *"Apply all recommended"*; the brief page's boxes left empty). F-c2-1 (a) applied (explain: *"…several hundred switching commands a second at 1 kS/s, more than a mechanical relay can follow, so it buzzes and wears."*; the PLAN's counter *"switchings commanded in one second"*); F-c2-2 (a): the 85-word paragraph is in the Flow, with *"466 switching commands"*; F-c2-3 (a) (the C line above Python), F-c2-4 (a) (2044.9), F-c2-5 (a) (the lamp slowed), F-c2-6 (a). Where the text below says *open*, *awaits* or *nothing is changed until the owner answers*, read it as the record of what was asked: `en.md` now carries every decision, and nothing in this section is open.

Nothing here is changed in `en.md` until the owner answers. One is an **accuracy** finding (to go to
`.claude/tracking/ACCURACY.md` as open, by the lead; it blocks the card until decided).

- **F-c2-1 (accuracy, A5 and A6) — a relay cannot switch several hundred times a second.** The poe's answer is *"Chatters
  on and off"* and its explain ends *"several hundred switchings a second at 1 kS/s"*. The firmware's output does change
  466 times in the second. A mechanical relay does not follow it: a common small power relay needs about 10 ms to operate
  and 5 ms to release (datasheet maxima of such a part, confirmed 2026-12-22 against Omron G5LE's: 10 ms max, 5 ms max), and the
  commands come 2.1 ms apart on average, so the armature buzzes and the contacts arc and wear. The answer stands
  (chattering is the right word for it); the number is the firmware's, and the text gives it to the relay. Options:
  - (a) the explain ends *"…crosses it on about a third of the samples: several hundred switching commands a second at
    1 kS/s, more than a mechanical relay can follow, so it buzzes and wears."* (+13 words, shown, not spoken), and the
    bench labels its counter *switchings commanded in one second* and its lamp *relay output* (**recommended**: the room
    reads a true number about the right thing, and learns why chatter destroys relays);
  - (b) the text unchanged; the bench's two labels and the teacher tip carry it;
  - (c) keep everything, the counter labelled *switchings in one second* (not recommended: the wall would show a relay
    doing what no relay does).
- **F-c2-2 — the demonstration, the reveal and the seed have no words in the Flow.** The fence is the question, the pause
  and p3. Nothing cues the bench (`[[demo]]`), speaks the PLAN's Drive or its Look for, or plants S53. Options:
  - (a) the owner adds one paragraph after `[[pause]]`, a draft for the owner's own words: *"[[reveal]] It chatters.
    [[demo]] Here is that one line of firmware, fed by the same stream. With the input well below the set point, the lamp
    is steady, bobble or no bobble. Bring the input up to the set point: the lamp flickers, and the counter reads 466
    switchings in one second, from an input that never moved. Take the noise away, and it is steady again. Hold on to that
    chattering relay. The firmware will learn to calm it, and it will charge us for it."* (85 words, 0.65 min, already in
    §2's table; one sentence a step of §4a, the last two the seed verbatim; with F-c2-1 (a), *"466 switching commands"*)
    (**recommended**);
  - (b) no Flow change: the presenter speaks the strip's suggested words (§4a) and the seed unscripted;
  - (c) the bench in Study only (saves ≈ 0.9 min and loses the card's demonstration: the owner's to cut, not ours).
- **F-c2-3 — the PLAN's line is C, and the bench runs Python.** `if (code >= 2048) relay = ON; else relay = OFF;` is C;
  the Coding Bench's profiles are Python (C for microcontrollers is planned after its first release). Options:
  - (a) the program in Python with the decision on lines 6 and 7 (`if code >= 2048: relay = ON` / `else: relay = OFF`),
    and the PLAN's C line shown above it in a note, character for character, under *On the microcontroller, in C:*
    (**recommended**: the room sees the line as its own firmware writes it and a program that really runs; when the C
    profile lands, the cell can become C and the note go);
  - (b) Python only, no C on the wall;
  - (c) wait for the C profile (the card then has no bench until after the Coding Bench's first release).
- **F-c2-4 — how far is *"well below the set point"*.** Specified: **2044.9 LSB**, card 1's own bobble moved three steps
  down, so that the reading still flips between two codes (2044 and 2045, 63 % and 37 %) while the lamp stays steady: the
  statement's *"matters most when an action is taken"* shown by a case where no action hangs on it. Options: (a) 2044.9
  (**recommended**); (b) 2044.5, the middle of a code, a calm reading and a steady lamp (simpler, and it loses the
  contrast); (c) another value (say which).
- **F-c2-5 — the lamp is shown slowed, never at the real rate.** The PLAN says *"lamp flickers"*. At 1,000 decisions a
  second a lamp on a wall would be a blur, and a light flashing more than three times a second is refused on any bench
  (B8). Specified: the first 16 samples played at 4 a second with the time scale on the stage (the lamp changes 7 times
  in 4 s), then the second lands and the counter and the 0.2 s trace carry the 466. Options: (a) as specified
  (**recommended**); (b) no play at all, the trace and the counter only; (c) a slower play of more samples (say how
  many).
- **F-c2-6 — Proposals**: the note's wording and every FR draft (§3); card 1's strip above the trace with the set point
  drawn on it (the brief page says *"the relay's state drawn as a trace under the same samples"*); 200 samples at card
  1's 5 px step; the *ON for … %* tile; the four `say`s (§4a); the teacher tip (§7d); the three explore tasks (§7e); the on-bench labels of §8; no relay sound (§9). Options: (a) all
  (**recommended**); (b) all but the explore tasks; (c) none.
- **F-c2-7 — Time, reported only**: the card **2.2 min, 1.2 on the bench** (§2). Nothing trimmed.

## 15. Acceptance: how we know it is built right

- `threshold-run` passes the profile's static check at `python-p3@1` and ends `done` inside 90,000 steps; at the defaults
  it prints the three lines of §8.
- At s1 the counter reads **0** and the share **0.0 %**; at s2 **466** and **36.9 %**, the trace shows 90 edges in its 200
  samples and its first eight samples are OFF ×7 then ON; at s3 **0**.
- The stream is card 1's: at the default state the codes this program reads are the codes `bobble-run` counts (631 at
  2047, 369 at 2048).
- Every dot at or above the set point's line has the trace at *ON* under it, and every dot below it *OFF*; the lamp agrees
  with the trace at the play's position; the counter equals the number of edges of the whole second's trace.
- The input at 2048.0 with σ = 0 shows a steady *ON*; at 2047.9 with σ = 0 a steady *OFF*.
- The lamp never changes more than four times a second and is still after a play has landed.
- The note shows the C line character for character as the PLAN writes it.
- The poe fires before the statement and before the bench; s2 reveals it. The wall runs nothing.
- B1 one change a stop; B2 only the samples, the trace, the lamp and the counter move; B3 s0 first; B4 four stills; B5 a
  `say` a stop, EN and FR; B6 the cue from dot to trace to lamp; B7 two movers at most; B8 the lamp's limit; B9 the bench
  after the poe; B10 the explain; B11 the two sliders, free after s3; B12 the presenter paces the wall; B13 values and
  labels only; B14 *ON* and *OFF* on their levels; B16 picture, printed text, sliders; B17 samples above trace on one
  axis; B20 the strip's title and tip.
- C2 at 1920 × 1080 and 1024 × 768 (§10); C3 every state lands whole; C4 dot against ring, words on the lamp; C5 keys;
  C6 at 320 px the trace directly under the strip; C7 no frame after a play has landed; C8 the print form.
- D, Coding rows as §8: the bench's output equal to the reference's, byte for byte, at the three drive states.
- E1–E6 for the built part, both themes, EN and FR.
- The stand-in (§13) checked on the lecture laptop if it is used.
- **Six gates (this spec, 2026-12-22)**: (1) realism: a read-compare-drive loop as firmware writes it, the course's own
  converter, a set point at mid-scale; the relay's real limits named and put to the owner (F-c2-1), no brand anywhere ✓;
  (2) science: one decision a sample, independence stated on the stage, the counter said to count commands; one point in
  the owner's text raised, not fixed ✓; (3) maths: 36.94 %, 2 × 0.36944 × 0.63056 × 1,000 = 466, the run's 369 and 466
  read off the bench's own machine and equal to the reference's, 90 edges in 200 samples, the spread of other runs
  (16.6), the explore figures (91, 500, 497, 7.6, 19.4, and 1 with the margin of explore (3), run), the Flow's 75 words, the
  2.22 and 1.22 min ✓; (4) visualization: the cause above its effect on one
  axis, the same bobble harmless three steps lower, the number on a counter and not in a blur ✓; (5) consistency: the
  PLAN's numbers to the digit, the approved `draw2`, card 1's stream, axis, colours and sliders unchanged, S53 against
  D2·040 ✓; (6) design: the largest type on the counter, labels on their lines, a phone layout, EN and FR drafted ✓ on
  paper, to check on the built stage. **Spec-ready (2026-12-22)**: every finding and proposal of §14 is decided and applied; the build is asked of the Benches lane by crossing.
