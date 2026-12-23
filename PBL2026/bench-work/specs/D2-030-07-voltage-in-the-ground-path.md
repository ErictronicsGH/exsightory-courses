```yaml
id: D2-030-07-voltage-in-the-ground-path
card: "Return current makes voltage in the ground path"
module: notes/Day02/030-noise/en.md
bench: Animation                  # D3, decided 2026-12-22: the same scene library as card 6, asked of the Benches lane by one crossing
library: "ground-return (the scene library designed in D2-030-06-shared-impedance §3), loaded with its voltage view by this card's sequence `d2-030-voltage-in-the-ground-path`; asked of the Benches lane by the same crossing as card 6 (not raised yet)"
dimensions: 2D
stand_in: "none (Proposal Q6 a): the card plays from its words until the library lands"
optional_benches: [Electronics]   # the PLAN's SHOW (deferred: the Electronics Bench is in development)
real_thing: "the same board as card 6: 10.2 mm of 0.5 mm track in 35 µm copper between two copper areas both printed GND, carrying the load's 2 A; the voltage along it as a millivolt meter would find it, probed from the supply end to the far end"
minutes: 0.7                      # on the bench (§2)
card_minutes: 1.0                 # the whole card, the transition included (§2)
status: spec-ready                # owner 2026-12-22: every recommended option (§14); the build is asked of Benches by crossing
learner_action: none              # the PLAN has no ASK on this card (Q5 proposes a Study-only prediction)
predictions: []
seeds: [S23]                      # planted here, harvested in D2·090 card 1
key_variable: "the voltage along the ground copper, from the supply end to the far end, with the load's current flowing or stopped"
time_scale: "none: steady DC states, one per step"
steps: 5                          # g0–g4
```

**Written 2026-12-22 (U021)** after the owner's choices on the U021 brief (*"Apply all recommended"*): **D3** (one scene
library, `ground-return`, for cards 6 and 7, reused by D2·090), **D4** (the model stated on the stage), and **F10**
(*"later today"* in this card's Flow and SEED, applied). The library, its layout, parts, netlist, colours, symbols,
words and model are designed in **`D2-030-06-shared-impedance` §3 and §8** (cited below as *§3 of card 6*, *§8 of card
6*); this spec adds only the **voltage view** (`profile: on`) and its framing. The accepted sketch is the last figure of
`bench-work/previews/u021-preview.html` (`draw6()` with its *voltage along TR* toggle).

## 1. What the room must understand

- **Statement** (verbatim): *Return current flowing through the ground path makes a voltage there, and the converter
  reads it as signal. We take this up in full when we reach ground (Day 2 · 090).*
- **SHOW** (verbatim from the PLAN): *Electronics — the same `ground-return` fixture with the Voltage overlay on and TR's
  `ir_drop` reveal, the drop drawn along a piece of copper labelled ground.* The PLAN names the Electronics Bench and one
  of its reveals (written before D3); the target is the Animation Bench's `ground-return` scene with its voltage view
  (B1, §14). The Flow's cue still reads *"[[demo]] The same circuit on the Electronics Bench, with the ground return
  drawn as a lumped resistance."* (card 6's P8 covers both cues).
- **Drive** (verbatim): *reveal on; load on, off, on.*
- **Look for** (verbatim): *a voltage across "ground".*
- **Status** (verbatim): *ready (the `ir_drop` reveal exists on trace-cu-0r5mm, as in `net-sizing`)* (B1, §14).
- **SEED** (verbatim): *plants S23 — "Return current makes a voltage in the ground path, and the converter reads it as
  signal. Keep that sentence. Later today ground gets a module of its own, and we put a number on it."*
- **Bench and library.** The bench is the Animation Bench (M62); the library is `ground-return` (§3 of card 6); this
  card's sequence is `d2-030-voltage-in-the-ground-path`.
- **Insight**: *"ground" is a piece of copper, and while return current flows in it its two ends are at different
  voltages: here 0 mV at the supply end and 20 mV at the far end, rising evenly along 10 mm of track.*
- **Kind of knowledge**: *a relation between two representations* (the copper, and the voltage along it) shown as *a
  contrast between two states* (load off, load on). Card test → **Animation**. B17 applies (the track and its voltage
  line share one length axis; the schematic's ground line carries the same two end values); B15 was met on card 6; B18
  and B19 do not apply.
- **Why this bench, not a still**: card 6 showed the effect at the meter. This card shows where it is: the line along
  the copper must be seen lying flat with no current and tilting the moment the load switches on, over a track whose
  two ends are both printed *GND*. A still shows a slope; only the switch shows whose slope it is.
- **Key variable**: the voltage along the ground copper.

## 2. Time

The card's Flow, counted from en.md on 2026-12-22 (words ÷ 130 wpm; cue tags not counted): **120 words**, of which q0
(16) is a stage direction; **104 spoken = 0.80 min**.

| # | Paragraph (first words) | Words |
|---|---|---|
| q0 | *"[[demo]] The same circuit on the Electronics Bench, with the ground return drawn as a lumped resistance."* (stage direction) | 16 |
| q1 | *"Turn on the voltage view along that track. The drop is drawn along a piece of copper we labelled ground. Return current makes a voltage in the ground path, and the converter reads it as signal."* (8 + 12 + 16) | 36 |
| q2 | *"Keep that sentence."* | 3 |
| q3 | *"We will come back to this one later today, when ground gets a module of its own."* | 17 |
| q4 | *"[[transition]] So noise is everywhere on the path…"* | 48 |

| Beat | Minutes | Source of the number |
|---|---|---|
| g0 on the stage from q0's cue | — | (a stage direction) |
| q1's first sentence (8) at g1; its second (12) at g2 | 0.15 | 20 ÷ 130 |
| g1 and g2's motions, not covered by speech | 0.07 | estimate, 2 × ≈ 2 s |
| The PLAN's *"off, on"*: g3 and g4, a short unscripted line each (≈ 6 words) and their motions | 0.16 | estimate, 2 × (≈ 3 s + ≈ 2 s) |
| q1's third sentence (16), q2 (3) and q3 (17) over g4 held | 0.28 | 36 ÷ 130 |
| **On the bench** (g0 to the end of q3) | **0.7** | 0.66 |
| q4, the transition (48), the stage held | 0.37 | 48 ÷ 130 |
| **Card total** | **1.0** | 1.03 |

The seed sentence (q1's third) is spoken over a held state (B13).

**Module check**: `targetMinutes: 35`; the module's Flow is 1,149 words, 8.8 min; ≈ 24 of 35 min in all (the U021
brief's estimate; `D2-030-06` §2). Cards 6 and 7 together ≈ 4.8 min. No overrun; nothing is cut.

## 3. The scene: `ground-return` with its voltage view

Layout, scale (1 mm = 2 px), parts, netlist, colours, symbols, the meter, the run log, the model line and the shared
words: **§3 of card 6**. This card opens in the framing ***Track***: the ×10 magnifier large (1 mm = 20 px: the track
10 px × 203 px between its two copper areas), the schematic's ground line beside it, the meter and the board still in
view.

**What the voltage view adds** (`profile: on`):

| id | Item | Value, and its source | Drawn as |
|---|---|---|---|
| `vline` | **The voltage along the ground copper**, measured from the supply-end *GND* loop | load off: 0 mV everywhere; load on: 0 mV on the supply-end copper, rising **1.962 mV per mm** along TR to **19.96 mV**, then level on the far-end copper (§8) | a line (rose) over the magnified track, on the track's own length axis; the area under it lightly filled |
| `vaxis` | Its axes | along: position on TR, 0 to 10.2 mm, a tick every 2 mm; up: 0 to 25 mV, a line every 5 mV | thin, labelled *mV* and *mm* |
| `v-a`, `v-b` | The two ends' values | **0 mV** at the supply end; **19.96 mV** at the far end (0.00 mV with the load off) | chips at the line's two ends, each beside the copper area's *GND* silkscreen, which is ringed |
| `tr-arrow` | The return current in TR | **1.996 A**, from the far end towards the supply's − (conventional current; the far end is the more positive) | an arrow with its value along the track (the circuit's state; no moving charge) |
| `sch-ends` | The same two values on the schematic | *0 V* at the IEC earth symbol, *19.96 mV* at the far-end node; *19.96 mV across TR* beside its resistor | chips on the ground line, linked to `v-a`, `v-b` (C62) |

**Meet the parts** (g0, B3): met on card 6. Here one cue only: TR, in the magnifier and on the schematic, lit together
with its label (*return track TR — 10.00 mΩ of copper*), and the two *GND* silkscreens.

**Values beside their element** (B14, B16):

| Chip | Where | Load off | Load on |
|---|---|---|---|
| Far end of the line | at `v-b` | 0.00 mV | **19.96 mV** |
| Supply end of the line | at `v-a` | 0 mV | 0 mV |
| Slope | beside the line's middle (Q3) | — (*no current, no voltage along the track*) | 1.962 mV per mm |
| TR | beside the track | 10.00 mΩ · 0 A | 10.00 mΩ · 1.996 A |
| The meter's glass | on the meter | 1.0000 V | 0.9800 V |

**The run log**: card 6's, unchanged (*off · 0 A · 0.00 mV · 1.0000 V*; *on · 1.996 A · 19.96 mV · 0.9800 V*).

**Colours**: card 6's roles. The voltage line is **rose** (the error), its second channel the mV chips at its ends and
the filled wedge; the current's arrow is **amber**, its second channel its value.

**Words the room reads** (adds to card 6's table; French drafts mine, for the owner's review; numbers, units and
silkscreen never translated):

| en | fr |
|---|---|
| *voltage along the ground copper* | *tension le long du cuivre de masse* |
| *position along TR* | *position le long de TR* |
| *no current, no voltage along the track* | *pas de courant, pas de tension le long de la piste* |
| *{v} per mm* | *{v} par mm* |
| *supply end* · *far end* | *côté alimentation* · *extrémité éloignée* |
| *both ends are printed GND* | *les deux extrémités sont marquées GND* |
| *{v} across TR* | *{v} aux bornes de TR* |
| *Wide copper each side of TR: taken as 0 Ω* (Q4) | *Cuivre large de chaque côté de TR : pris comme 0 Ω* |
| Voltage view (the view's button, tooltip: *Show the voltage along the track (V)*) | Vue tension (*Afficher la tension le long de la piste (V)*) |

**Key framings**: *Track* (this card's Home) · *Whole* · *Schematic* · *Bench* (§3d of card 6).

## 4. The run: step by step, as the Flow goes

### 4a. Steps

| # | id | Flow paragraph | What changes (the `say`) | Overlay for the room | Presenter's control |
|---|---|---|---|---|---|
| 0 | `g0-same-circuit` | on the stage from q0's cue | The same circuit, the load off, seen close on its return track: 10.2 mm of copper between two areas both printed GND. The meter reads 1.0000 V. | *TR 10.00 mΩ · load off* | (on the stage with the card) |
| 1 | `g1-voltage-view` | q1 *"Turn on the voltage view along that track."* | The voltage view is on: a line along the ground copper. With no current it lies flat at 0 mV from one end to the other. | *0 mV along the track* | Next |
| 2 | `g2-load-on` | q1 *"The drop is drawn along a piece of copper we labelled ground."* | The load is on: 1.996 A returns through the track, and the line tilts, from 0 mV at the supply end up to 19.96 mV at the far end. The meter reads 0.9800 V. | *0 mV → 19.96 mV along "ground"* | Next |
| 3 | `g3-load-off` | the PLAN's Drive, *"off"* (the presenter's own line) | The load is off: no current, and the line lies flat again. The meter is back at 1.0000 V. | *0 mV along the track* | Next |
| 4 | `g4-load-on-held` | the PLAN's Drive, *"on"*; then held under q1 *"Return current makes a voltage in the ground path, and the converter reads it as signal."*, q2, q3 and the transition | The load is on again: the same copper, 19.96 mV from end to end, and the meter 19.96 mV low. | *a voltage across "ground": 19.96 mV* | Next (the card ends) |

Sequence params per step: g0 `load: off, meter: sensor, profile: off, frame: track, written: 1`; g1 `profile: on`; g2
`load: on`; g3 `load: off, written: 2`; g4 `load: on`.

French drafts of the `say` sentences: g0 *« Le même circuit, charge à l'arrêt, vu de près sur sa piste de retour :
10.2 mm de cuivre entre deux zones toutes deux marquées GND. Le multimètre lit 1.0000 V. »* · g1 *« La vue tension est
activée : une ligne le long du cuivre de masse. Sans courant, elle reste à plat à 0 mV d'un bout à l'autre. »* · g2 *« La
charge est en marche : 1.996 A reviennent par la piste, et la ligne s'incline, de 0 mV côté alimentation jusqu'à
19.96 mV à l'extrémité éloignée. Le multimètre lit 0.9800 V. »* · g3 *« La charge est à l'arrêt : plus de courant, et la
ligne redevient plate. Le multimètre revient à 1.0000 V. »* · g4 *« La charge est de nouveau en marche : le même cuivre,
19.96 mV d'un bout à l'autre, et le multimètre 19.96 mV trop bas. »*

### 4b. Motion, cues and stills per step

| # | Motion | Movers | Cue and its second channel (B6) | Hold | Under reduced motion (C3) | Still (B4) |
|---|---|---|---|---|---|---|
| 0 | none (arrives whole at its first frame, in *Track*) | 0 | TR lit in the magnifier and on the schematic together (C41), its label arriving; the two *GND* silkscreens ringed | hold | the same | the track close, load off, no line |
| 1 | the axes and the flat line are drawn along the copper from the supply end to the far end (`normal`) | 1 | the line itself, with *0 mV* at each end | hold | the flat line whole | flat line, 0 mV |
| 2 | S1's lever to *ON* (`quick`); linked, the line's far end rises to 19.96 mV, the supply end staying at 0 (`normal`), the arrow and the values landing | 1 (one linked motion) | the cue travels with the cause: S1 → the arrow in TR → the line tilting → the far end's chip → the meter's digits; the far end's *GND* silkscreen ringed beside *19.96 mV* | hold | the tilted line, the arrow and the values whole | the ramp, 0 → 19.96 mV; meter 0.9800 |
| 3 | S1 to *OFF* (`quick`); linked, the line returns to flat (`normal`) | 1 | S1, the line, the meter lit together | hold | the flat line | flat line; meter 1.0000 |
| 4 | S1 to *ON*; the line tilts again (as g2) | 1 | as g2; then the overlay *a voltage across "ground"* arrives between the two ringed *GND* marks | hold | as g2 | the ramp with the overlay |

Nothing flashes (B8); nothing loops; the line moves only when S1 is thrown. No time is shown (*"Steady states only"*).

## 5. Pacing and interaction, by surface and view

**Who paces**: on the wall the presenter, one press per step; the wall draws the transport flat (*step n of 5*, holding)
and S1 and the voltage view's button as state, not operable (B12). In Study Mode and Scope, the learner.

| View | Who | Controls (range, default, states) |
|---|---|---|
| Preview (in the slide) | everyone | Previous · Next · *step n of 5* · the step's title · *Open details* |
| View (details) | everyone | the bench's transport; Symbols IEC \| US; EN \| FR (hidden when hosted); Stops, Parts, Cues tiles; Ink; the framings. After g4 (Explore, C37): **S1** *OFF · ON* on the board, and the **voltage view's button** (off · on; a quiet round button on the magnifier, key V); the line, the chips, the meter and the log follow |
| Edit (session only) | everyone; a student's own copy | ink on the track and the line; a temporary note on a step |
| Authoring | authors | the stops, their `say`, overlays, cue track; the library's `params`; the `{en, fr}` words |

- **Presenter's strip** (B20): the next step's title and "what changes"; the teacher tip (§7d); keys → / PageDown next,
  ← back, R replay, Space throws S1 and V the voltage view once Explore is open.
- **Study Mode and Scope**: the same five steps, learner-paced; the stills strip; Explore after g4 (B11): S1 and the
  voltage view.
- **Phone** (C6): portrait, the magnified track with its line on top (the line's two end chips at 44 px touch height),
  the schematic's ground line under it, then the step's title and sentence, the stills row, big Previous / Next; one
  finger does nothing on the stage, two pinch and pan.
- **Locked**: S1 and the voltage view during the guided pass in Study and Scope; the meter's clips at `sensor`
  (card 6's P7); the supplies; `counts` and `rating` (D2·090's, Q7).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Stops | yes | the step's title and "what changes" | the five steps; *Stills* mode |
| Views | no (2D; the framings from the stage's zoom buttons) | — | — |
| Parts | yes | *Return track TR* with **19.96 mV** end to end | card 6's parts with their values |
| Section | no (2D) | — | — |
| Cues | yes | — | highlight on/off; the legend |
| Compare | no (the run log, and the flat line against the tilted one in the stills) | — | — |
| Explore | yes, after g4 | — | S1; the voltage view |
| Ink | yes | — | laser, ink |
| Ask | no on the bench (Q5's prediction is Study's) | — | — |

Identity bar: *Return current makes voltage in the ground path · Holding · step n of 5*. Legend card: card 6's, with
*voltage along the ground copper* (rose line, mV chips) and *Wide copper each side of TR: taken as 0 Ω* (Q4). The
voltage line is on the stage over the magnified track, not over the bench's parts (D4.9: it has its own band under the
bench).

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: none on this card. Its SEED (verbatim in §1) plants **S23**; the Flow speaks it over g4
  (*"Return current makes a voltage in the ground path, and the converter reads it as signal. Keep that sentence."*).
  D2·090 card 1 harvests it.
- **7b. Prediction points on the bench**: none on the wall. **Proposal (Q5)**, Study and Scope only, at g1 before g2:
  *"The load switches on. What does the line along the track do?"* options: *Stays flat at 0 mV* | *Rises to 20 mV
  everywhere* | *Tilts: 0 mV at the supply end, 20 mV at the far end* | *Tilts the other way*; answer: *Tilts: 0 mV at
  the supply end, 20 mV at the far end*; reveal: g2; explain: *The supply end is where we chose 0 V. The current flows
  from the far end to the supply's −, so every millimetre of track nearer the far end is 1.96 mV higher.*
- **7c. After the reveal**: in Study, done = the five steps seen (and Q5 answered if taken).
- **7d. Teacher tip** (**Proposal**, Q2; presenter only): *Learners accept the drop and still call both ends "0 V". Ask:
  which of the two GND marks would you clip your scope's ground lead to, and what would the other one read? The line is
  straight because the track is uniform and taken at room temperature; the wide copper at each end is drawn flat
  because it is a few tenths of a milliohm. Do not give the count here: D2·090 asks it.*
- **7e. Explore** (C37, after g4): S1 and the voltage view on or off. Nothing else (Q7).

## 8. Faithfulness (the quality bar)

The model and its numbers are **§8 of card 6** (recomputed in Node, 2026-12-22, `gr.mjs` in the session scratchpad). What
this card adds:

- **The line.** Along a uniform track the voltage rises linearly from the end the current leaves by:
  V(x) = I · ρ · x ÷ (w·t). With I = 1.9960 A, ρ = 1.72 × 10⁻⁸ Ω·m, w = 0.5 mm, t = 35 µm: ρ ÷ (w·t) =
  0.9829 mΩ per mm, so **1.962 mV per mm**, and at x = 10.174 mm **19.96 mV** (= 1.9960 A × 10.00 mΩ ✓). At the middle
  of the track, 9.98 mV.
- **Which end is higher (A5).** Conventional current flows from V1 + through RL and M1 into the far-end copper, then
  along TR to the supply-end copper and V1 −. In a resistance, current flows from the higher potential to the lower, so
  the far end is the higher: **+19.96 mV** against the supply's ground. The meter's low lead sits on it, so the meter
  reads the sensor's 1.0000 V less 19.96 mV: lower ✓ (card 6).
- **With the load off**: no current in TR but the meter's 0.1 nA; the line is flat to far below a microvolt
  (10 mΩ × 0.1 nA = 1 pV): *"no current, no voltage along the track"* is true to every digit shown. The divider's own
  0.1 mA returns at the supply end and never enters TR.
- **The wide copper at each end** (Q4): 5 mm of copper 10 mm wide is 1.72 × 10⁻⁸ × 5 mm ÷ (10 mm × 35 µm) = 0.25 mΩ,
  0.5 mV at 2 A, 2.5 % of TR's drop. The scene draws it flat and says so (*"Wide copper each side of TR: taken as 0 Ω"*;
  the legend's *"Lumped: all of the return's resistance is drawn in TR"*).
- **Straightness.** The line is straight only for a uniform track at one temperature (D4's *"track at room
  temperature"*). Warm (≈ 21 °C above the room at 2 A, IPC-2221), the whole line is 8.2 % steeper: 21.59 mV at the far
  end (§8 of card 6). In the teacher tip.
- **The statement's *"the converter reads it as signal"*** (A4, A6): on this bench the meter stands in for the
  converter (card 6's Flow: *"the meter's low lead, standing in for the ADC's ground pin"*); the stage's label on the
  black lead says so. On the course's converter the same 19.96 mV is 24.8 counts (§8 of card 6), which this card does
  not show (Q7).
- **Cross-references (A4).** The SEED's *"Later today ground gets a module of its own, and we put a number on it"*:
  D2·090 runs later the same day (F10 applied) and its card 2 puts the number in counts (*"about twenty-five counts"*);
  the millivolts are already on this stage, which does not contradict it. D2·090 card 1's harvest quotes the seed
  sentence word for word ✓ and shows *"About 20 millivolts"* between the same two *GND* points ✓.

**Section D, Animation rows**
- [x] Mechanism checked at every stop: Ohm's law along a uniform conductor; the sign from the direction of the current.
- [x] Motion timing: no physical time shown; steady states, labelled.
- [x] Every stop matches its Flow clause or the PLAN's Drive (§4a); every value recomputed (above).
- [x] Simplifications labelled (A6): card 6's four labels, and *Wide copper each side of TR: taken as 0 Ω*.
- n/a (3D).

**Section D, Plot rows** (the voltage line is a graph): the expression is the physics (above), not a lookalike; axis
ranges real (0 to 10.2 mm, 0 to 25 mV); one worked value checked (9.98 mV at the middle); the line drawn from its
expression with its corners at TR's two ends sharp, not rounded.

**A1–A8**: A1 ✓; A2 excepted by D4, as card 6; A3 ✓ (the track at ×10 of the bench's one scale, the magnifier marked);
A4 ✓; A5 ✓; A6 ✓; A7: finding B1 in §14; A8 ✓.

## 9. Faults and non-ideal behaviour

**PLAN FAULT**: *none in the PLAN* on this card (card 6 carries it).

Non-ideal effects (card 6's §9 and its P5: in the Parts cards' words, Study only). The ones this view would show if
they were modelled: the **warm track** (a steeper line, 21.59 mV), the **wide copper** (a slight slope instead of two
flat ends, ≈ 0.5 mV) and the **edges** (for nanoseconds the line would jump by the track's inductance, ≈ 0.34 V, an
estimate). None is drawn; each is named.

## 10. Accessibility, legibility and print

- Wall: the line's two end chips and the overlay at 32 pt, 7:1; the axes' ticks are decoration and are never the only
  place a value is read. Check for collisions at 1920 × 1080 and 1024 × 768, in both languages: the far end's chip
  against the *GND* silkscreen ring and the meter's black hook; the slope chip against the line; the arrow's value
  against the track.
- Reduced motion: every §4b row lands whole: the flat line, then the tilted one, each with its values and sentence.
- Colour: the line is told from the current's arrow by shape (a graph line with a filled wedge against an arrow), by
  its unit (mV against A) and by its labels, as well as by hue.
- Keyboard: → ← R; in Explore, Space for S1 and V for the voltage view, both reachable by Tab.
- Languages: §3's table as `{en, fr}`; labels wrap, never shrink.
- Print (C8): the five stills (g1 and g2 side by side carry the card), each with its sentence and values.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The `ground-return` scene library, with its voltage view (`profile`), the *Track* framing and the words of §3 | Animation Bench library (`D2-030-06` §11) | the Benches lane | to request by crossing (the same one as card 6: `D2-030-06` §12d) |
| This card's sequence `d2-030-voltage-in-the-ground-path`: the five stops of §4a | sequence (the course's `bench` block) | the course, when the library lands | with the above |

**Reuse first**: everything of card 6 (`D2-030-06` §11); the plots that `adc-sampler` (crossing 505) draws inside its
scene are the model for a graph drawn by the scene on its own stage, sharing the scene's state. Nothing is drawn for
this card that card 6 does not already have, except the line, its axes and its chips.

## 12. Bench capabilities this needs

**Animation Bench**: card 6's list (`D2-030-06` §12a), with C62 linked representations used three ways here (the
magnified track, the voltage line on the same length axis, the schematic's ground line). The line is **the scene's own
drawing** (as `adc-sampler`'s plots are, Benches' answer to 505: no Plot Bench dependency). Current is an arrow with its
value (Benches' answer to 516): here one arrow, in TR, from the far end to the supply end.

**Not this bench's**: the Electronics Bench's Voltage overlay and `ir_drop` reveal (the PLAN's words: deferred, and B1);
NetClass Mode and the track's rating (D2·090 card 2's); the converter's counts (D2·090 card 2's).

**For the crossing** (added to `D2-030-06` §12d's list): the voltage view's definition (§3, §8: V(x) = I·ρ·x ÷ (w·t),
1.962 mV per mm, flat on the copper areas), its five stops with their params (§4a), its words (§3), and the *Track*
framing.

**Benches answered 2790 on 2026-12-22**: `@exsight/lib-animation-ground-return@0.1.0` is **released**, with every setting of §4a under the names used here. No
released Animation Bench carries it yet, so the stand-in stays until Benches says one does. Differences: RL sits on a 100 × 100 mm finned heatsink; R1 and
R2 are 0.1 % chips; the board is also shown 3 times larger; the track's rating is left out until D2·090 asks for it. The meter's accuracy row is not sourced: not quoted.

**Benches, 2026-12-23 (2865)**: `ground-return` **0.1.0** is released and Animation Bench **0.39.0** carries it. Every setting §4a needs exists. The stand-in stays until Studio and Scope have 0.39.0.

## 13. Stand-in for the lecture

**Proposal (Q6 a): none**: the card is three spoken sentences and a seed; it plays from its words until the library
lands. (The option not taken: the U021 brief's sketch with its *voltage along TR* toggle as a still Figure.)

## 14. Findings for the owner

**Decided, 2026-12-22** (owner in the chat: *"Apply all recommended"*; the brief page's boxes left empty). B1 (a) applied (PLAN SHOW and Status; the profile's 25 mΩ per 100 mm told to Benches in the crossing); Q1–Q7 all (a); the demo cue names the Animation Bench (card 6's P8). Where the text below says *open*, *awaits* or *nothing is changed until the owner answers*, read it as the record of what was asked: `en.md` now carries every decision, and nothing in this section is open.

Nothing below is changed in the course files until the owner answers. A1–A7 were run again on this card's text as it
stands on 2026-12-22 (statement, PLAN SHOW / Drive / Look for / Status, the SEED, Flow q0–q4). The statement, the Flow
and the SEED hold (§8). **One accuracy finding**, in the PLAN; card 6's A1–A6 bind the shared circuit.

- **B1 — accuracy. PLAN SHOW and Status: *"the Voltage overlay on and TR's `ir_drop` reveal"*, *"ready (the `ir_drop`
  reveal exists on trace-cu-0r5mm, as in `net-sizing`)"*.** Read in the Electronics baseline
  (`benches\electronics\libraries\baseline\library\profiles\trace-cu-0r5mm.partprofile`): the reveal exists, but (i) its
  visual treatment is `none`, a label and a teaching point, not a drop *"drawn along a piece of copper"*; (ii) its
  teaching point, which the room would read, says *"A 0.5 mm track in 1 oz copper is about 25 mΩ for every 100 mm of
  it"*, where ρL ÷ (w·t) with the profile's own numbers gives **96 mΩ** (1.68 × 10⁻⁸ × 0.1 ÷ (0.5 mm × 35 µm)), and the
  course's 10 mΩ in 10.2 mm agrees with 96, not 25; (iii) since D3 the card's demonstration is the Animation scene, not
  built yet, so *ready* is no longer true. Options: **(a)** PLAN SHOW: *"Animation — the same `ground-return` scene with
  its voltage view on, the drop drawn along a piece of copper labelled ground."*; Status: *"needs Animation: scene
  library `ground-return` (asked of Benches by crossing) · the Electronics `ir_drop` reveal deferred (its teaching
  point's 25 mΩ per 100 mm is to be corrected by Benches: 96 mΩ)"*; the profile's error is told to Benches in the
  crossing (**recommended**); (b) keep the PLAN's words and tell Benches only.

Proposals (each a question; the recommended option first):

- **Q1 — where the voltage is drawn.** **(a)** over the real track in the ×10 magnifier, on the track's own length
  axis, with the same two end values on the schematic's ground line, linked (**recommended**: the Flow says *"along
  that track"* and *"a piece of copper we labelled ground"*; the room sees the copper and its two *GND* marks); (b) under
  the schematic's TR only, as the brief's sketch drew it.
- **Q2 — the teacher tip** (§7d). **(a)** take it (**recommended**); (b) another wording.
- **Q3 — the slope's chip**, *1.962 mV per mm*. **(a)** shown beside the line while the load is on (**recommended**: it
  is what makes "longer or thinner track, more error" a number); (b) the two end values only.
- **Q4 — the wide copper each side of TR** drawn flat and labelled *"taken as 0 Ω"* (it is ≈ 0.25 mΩ each side, 0.5 mV
  at 2 A). **(a)** flat and labelled (**recommended**: the card's own *"lumped resistance"*); (b) modelled, the line
  sloping slightly across them.
- **Q5 — a prediction in Study and Scope** at g1 (§7b), none on the wall, no minutes added. **(a)** take it
  (**recommended**: quality bar B9, predict before a reveal); (b) none, as the PLAN.
- **Q6 — the stand-in** (§13). **(a)** none (**recommended**); (b) the brief's sketch as a still.
- **Q7 — counts and the rating stay off on this card.** *"The converter reads it as signal"* invites *"≈ 25 counts"*,
  but that is D2·090 card 2's numeric answer, and the track's rating is that card's closing point. **(a)** neither is
  shown or unlockable before D2·090 (**recommended**); (b) show the counts here.
- **Reported**: the card counts 1.0 min (0.7 on the bench); cards 6 and 7 together ≈ 4.8 min; the module ≈ 24 of
  35 min. No overrun; nothing is cut. The demo cue's *"Electronics Bench"* is card 6's P8.

**Could not be verified here**: as card 6 (`D2-030-06` §14). No preview of the voltage view over the magnified track
was rendered; the brief's sketch (the line under the schematic's TR) is the accepted picture until Benches' brief.

## 15. Acceptance: how we know it is built right

- The five steps of §4a play on the wall, the presenter's window and Study Mode in order, each arriving at its first
  frame and holding at its end: no line (g0); a flat line at 0 mV (g1); a ramp from 0 mV at the supply end to 19.96 mV
  at the far end, 1.962 mV per mm, flat on the copper each side (g2); flat (g3); the ramp (g4); the meter 1.0000 ·
  1.0000 · 0.9800 · 1.0000 · 0.9800 V.
- The line is computed, not drawn: with `trackLength: 20.348` the far end reads 39.84 mV at 1.958 mV per mm
  (I falls to 1.992 A); with `load: off` every point is 0; the line's far-end value equals the chip beside the
  schematic's far-end node and the `ground-to-ground` reading (19.96 mV) at every state.
- The higher end is the far end (the meter reads low, not high); the arrow in TR points from the far end to the supply
  end.
- Both copper areas carry the silkscreen *GND*, legible in the magnifier; the track is 10 px × 203 px there (×10 of
  1 mm = 2 px) and marked *×10*.
- EN | FR swaps every word of §3 without a reload; numbers, units and silkscreen unchanged.
- B1 one change per press; B2 only S1, the line, the arrow, the chips and the meter's digits change; B3 the track
  labelled at g0; B4 five stills; B5 each `say` on the strip and read in Scope; B6 the travelling cue at g2; B7 one
  mover; B8 nothing flashes; B9 no reveal on the wall beyond card 6's (Q5 in Study); B11 Explore after g4; B12 the
  wall's controls not operable; B13 the seed sentence over a held state, no Flow on the stage; B14 values at the line's
  ends; B16 every state readable as numbers; B17 the track, the line and the schematic linked; B20 the tip on the strip.
- C2, C3, C4, C5 (→ ← R, Space, V), C6, C7, C8 as card 6; E1–E6 for the built library; the six gates reported by the
  Benches lane with the stills (EN and FR).
- **Six gates (this spec)**: (1) realism: the real track at ten times the bench's one scale, between copper areas
  printed *GND* as a board's are ✓ (described, not yet rendered); (2) science: a linear drop along a uniform conductor,
  the far end the more positive, flat with no current; what the lumped model leaves out named and sized ✓; (3) maths:
  1.962 mV per mm × 10.174 mm = 19.96 mV = 1.9960 A × 10.00 mΩ, recomputed in Node; 9.98 mV at the middle ✓; (4)
  visualization: the line lies on the copper it belongs to, flat then tilted at the throw of the switch, the two *GND*
  marks ringed at 0 mV and 19.96 mV ✓; (5) consistency: card 6's scene, palette, values and words; D2·090's numbers
  agree; the PLAN's Electronics wording named and kept; one finding raised as accuracy, nothing edited ✓; (6) design:
  the crowded places named (§10), French drafted for every label, every value ≤ 4 significant figures ✓. **Spec-ready (2026-12-22)**: B1 and card 6's A1–A6 are decided and applied.
