```yaml
id: D2-030-06-shared-impedance
card: "Self-inflicted: switching noise through shared impedance"
module: notes/Day02/030-noise/en.md
bench: Animation                  # D3, decided 2026-12-22: one scene library asked of the Benches lane by crossing; the PLAN's Electronics fixture stays deferred
library: "ground-return: a 2D scene library (the bench at one scale and its IEC schematic, linked; a 10 V supply, a 90 kΩ / 10 kΩ sensor divider, a 5 Ω 25 W load switched by an N-MOSFET, a 0.5 mm return track TR of 10 mΩ, a 10 GΩ bench meter), designed in §3 of this spec for D2·030 cards 6 and 7 and for D2·090; loaded by this card's sequence `d2-030-shared-impedance`; asked of the Benches lane by one crossing (not raised yet: §12d lists what it must say)"
dimensions: 2D
stand_in: "none (Proposal P10 a): the card plays from its words and its prediction until the library lands, as D2·010's cards do"
optional_benches: [Electronics]   # the PLAN's SHOW (deferred: the Electronics Bench is in development; its baseline has a `ground-return` demo, §8)
real_thing: "a small two-layer circuit board on a bench: a sensor divider and a switched 2 A load returning through one 0.5 mm × 10.2 mm track of 35 µm copper; fed by the course's 0–30 V 0–5 A bench supply at 10.00 V; the load a 5 Ω 25 W aluminium-clad resistor on its plate, switched by a TO-220 N-MOSFET; a bench multimeter (10 GΩ input) between the divider's tap and the far end of the track; drawn beside its IEC 60617 schematic"
minutes: 1.6                      # on the bench (§2)
card_minutes: 3.8                 # the whole card: the opening question and the prediction's answer window included (§2)
status: spec-ready                # owner 2026-12-22: every recommended option (§14); the build is asked of Benches by crossing
learner_action: "circuit + predict"   # the PLAN's kind; on an Animation library it plays as a poe with the same words (P9)
predictions: [s0-meet]            # the PLAN's prediction is asked over s0 (the Flow's p5), answered at s1
seeds: []                         # none on this card; S23 is planted on card 7
key_variable: "the load's current in the return track TR (S1 off or on), and with it the voltage of the far end of 'ground', where the meter's low lead sits"
time_scale: "none: steady DC states, one per step"
steps: 4                          # s0–s3
```

**Written 2026-12-22 (U021)** after the owner's choices on the U021 brief (*"Apply all recommended"*): **D3** (cards 6 and
7 get one Animation Bench scene library, `ground-return`, asked of the Benches lane by crossing and reused by D2·090)
and **D4** (the scene states its model on the stage: *"ideal supply and switch; meter 10 GΩ; track at room temperature"*;
the rest in the teacher tip). The card's text is quoted as it stands after today's accuracy edits (F8, F9 applied to this
card's Flow). **This spec designs the `ground-return` library (§3) for both cards and for D2·090**; the spec for card 7
(`D2-030-07-voltage-in-the-ground-path`) cites §3 and adds only its own view. The accepted sketch is the last figure of
`bench-work/previews/u021-preview.html` (`draw6()`); this spec is what the Benches lane builds from.

## 1. What the room must understand

- **Statement** (verbatim): *Some noise is our own. Switching currents elsewhere on the board couple into the measurement
  through an impedance both circuits share, and a lumped model shows exactly how.*
- **SHOW** (verbatim from the PLAN): *Electronics — new fixture `ground-return` (also 090's centrepiece): a 10 V supply V1;
  a sensor divider (R1 90 kΩ over R2 10 kΩ, 1.000 V) returned to V1's own ground; a load RL (5 Ω, 25 W) switched by an
  N-MOSFET M1 whose gate comes from a dial supply V2; RL's return and the DMM's low lead (the stand-in for the ADC's
  ground pin) both land at the far end of one 0.5 mm return trace TR, about 10 mΩ.* The PLAN names the Electronics Bench
  (written before D3); that widget is deferred and the target is the Animation Bench (D3). The Flow's cue still reads
  *"[[demo]] Electronics Bench — a switching load and the measurement circuit sharing one lumped impedance."* (P8).
- **Drive** (verbatim): *V2 = 0 V (load off, reading steady at 1.000 V) → V2 = 10 V (2 A, reading steps to about 0.980 V)
  → toggle a few times.*
- **Look for** (verbatim): *the reading moving in time with a load it has no wire to, except through TR.*
- **Status** (verbatim): *ready (fixture from existing parts: supply-bench ×2, resistor-typical, resistor-power-25,
  mosfet-typical, trace-cu-0r5mm, dmm-bench) · the switching edges themselves need Electronics: pulse source and transient
  solve.* (Out of date since D3, and its parts do not give the PLAN's numbers: A3, §14.)
- **Decided by the owner, 2026-12-22** (applied here, not re-asked): **D3**, **D4**; in the Flow, **F8** (*"ends up in the
  reading"*) and **F9** (*"may switch many times a second, even thousands"*).
- **Bench and library.** The **bench** is the Animation Bench (M62, the Benches lane's, in
  `C:\ExSightory\src\exsight-benches\benches\animation\`). The **library** is a new scene library, `ground-return` (§3),
  loaded by a short sequence per card with that card's `params`, as `logic-io` is for D2·010 (crossing 516, built
  2026-12-20). This card's sequence is `d2-030-shared-impedance`.
- **Insight**: *a measurement and a load that return through the same piece of copper are coupled by it: the load's 2 A
  through 10 mΩ lifts the far end of "ground" by 20 mV, and a meter (or a converter) whose reference sits there reads the
  sensor 20 mV low, although the sensor has not changed.*
- **Kind of knowledge**: *a contrast between two states* (load off, load on) on *a picture built up* (the bench and its
  schematic). Card test → **Animation**, as D3 decided: the cause (S1 switches the load) and the effect (the far end
  lifts, the meter steps down) must change together in front of the room. B15 applies (two subsystems, the measurement
  and the load, met in s0 before anything switches); B17 applies (bench, schematic and run log together; the log keeps
  the off state beside the on state); B18 and B19 do not (2D; no hand skill).
- **Why this bench, not a still**: a still shows one reading. The point is that the reading moves *in time with* a load
  the meter is not measuring, and moves back; and that the sensor's own 1.000 V does not move at all. That needs the
  switch thrown in front of the room with three values watched at once: the tap (steady), the far end (lifting), the
  meter (stepping).
- **Key variable**: the load's current in TR.

## 2. Time

The card's Flow, counted from en.md on 2026-12-22 after today's edits (words ÷ 130 wpm; cue tags and the em dash not
counted): **209 words**, of which p3 (13) is a stage direction; **196 spoken = 1.51 min**. (The caller's `wc.mjs` counts
the dash as a word: 210.)

| # | Paragraph (first words) | Words |
|---|---|---|
| p0 | *"So far the noise has come from physics. Some of it, though, we make ourselves."* | 15 |
| p1 | *"[[ask]] Name something on your own board that switches."* | 8 |
| p2 | *"[[pause]]"* | — |
| p3 | *"[[demo]] Electronics Bench — a switching load and the measurement circuit sharing one lumped impedance."* (stage direction) | 13 |
| p4 | *"Here is what is on the bench. A sensor divider gives 1.000 V…"* | 61 |
| p5 | *"[[ask]] When the MOSFET switches the load on, what does the meter do?"* | 12 |
| p6 | *"[[pause]]"* (the prediction's answer window) | — |
| p7 | *"[[reveal]] It reads lower, by about 20 mV, and it jumps back…"* | 35 |
| p8 | *"That is coupling through a shared impedance…"* | 65 |

| Beat | Minutes | Source of the number |
|---|---|---|
| p0 (15), before the bench | 0.12 | 15 ÷ 130 |
| p1 (8) and the room's answers (*"Name something on your own board that switches"*) | 0.56 | 8 ÷ 130 + ≈ 0.5 (the brief's estimate) |
| s0 appears at p3's cue; p4 (61) over it, each part cued as p4 names it | 0.47 | 61 ÷ 130 |
| p5 (12), the prediction asked over s0 | 0.09 | 12 ÷ 130 |
| The prediction's answer window and tally (p6), the bench held at s0 | 1.50 | the brief's estimate for the circuit predict |
| p7 (35): s1 at *"It reads lower"*, s2 at *"it jumps back"*, s3 at *"The meter has no wire to the load."* | 0.27 | 35 ÷ 130 |
| The three motions, not covered by speech | 0.10 | estimate, 3 × ≈ 2 s |
| The PLAN's *"toggle a few times"*: three throws of S1 with a short unscripted line each | 0.15 | estimate, 3 × ≈ 3 s |
| p8 (65) over s3 held | 0.50 | 65 ÷ 130 |
| **On the bench** (s0 to the end of p8, the answer window excluded) | **1.6** | 1.58 |
| **Card total** | **3.8** | 3.76 |

The long paragraphs (p4, p8) fall on held states (B13). The reveal (s1) waits for the commitment (B9).

**Module check**: `targetMinutes: 35`. The module's Flow is **1,149 words, 8.8 min** at 130 wpm (`wc.mjs`, 2026-12-22:
cards 152, 75, 330, 150, 112, 210, 120), 27 words more than at the brief (1,122, 8.6 min) after today's decided edits. The
brief estimated **≈ 24 of 35 min** for the whole module (Flow 8.6, activities ≈ 8, bench moves ≈ 7); the edits add
≈ 0.2 min. Cards 6 and 7 together take **≈ 4.8 min** (3.8 + 1.0), inside that estimate (the predict's 1.5 and the
opening question's 0.5 are the brief's own figures). **No overrun**; nothing is cut.

## 3. The scene: the `ground-return` library (D2·030 cards 6 and 7; D2·090)

### 3a. One library, one circuit, several set-ups

`ground-return` is **one scene library** (`kind: "scene"`, as `logic-io`): one stage, one model, every value computed
from its `params` and never typed (memory `input-drives-every-output`). Each card's sequence loads it with its own
`params`. Nothing is drawn twice between cards 6 and 7 and D2·090.

| Param | Values (default first) | What it is | Used by |
|---|---|---|---|
| `load` | `off` \| `on` | S1 on the board: M1's gate to its source (0 V) or to V2 (10 V) | 6, 7, D2·090 |
| `meter` | `sensor` \| `ground-to-ground` \| `differential` \| `parked` | where the meter's two hook clips sit (§3c): **sensor** = red on *SENSE*, black on the far-end *GND* (1 V range); **ground-to-ground** = red on the far-end *GND*, black on the supply-end *GND* (100 mV range); **differential** = red on *SENSE*, black on the supply-end *GND* (1 V range) | 6, 7 use `sensor`; D2·090 card 1 `ground-to-ground`, card 4 `differential` |
| `loops` | `off` \| `on` | the two current loops drawn as the circuit's state: the load's loop and the measurement's loop, their shared stretch (TR) marked | 6 (s3) |
| `profile` | `off` \| `on` | the *voltage view*: the voltage along the ground copper, drawn over the magnified track | 7; D2·090 |
| `hide` | `no` \| `yes` | the meter's reading and the far end's value behind a *?* (a question asked before its answer), as `logic-io`'s | D2·090 card 1 |
| `written` | `auto` \| `1` \| `2` … | the run log's rows written, as `logic-io`'s | 6, 7 |
| `frame` | `whole` \| `schematic` \| `bench` \| `track` | the framing the step opens in (§3d) | 6, 7 |
| `counts` | `off` \| `on` | the meter's reading also as a code of the course's converter (12 bits, 3.3 V, truncating: ⌊V ÷ 0.8057 mV⌋) | D2·090 card 2 only |
| `rating` | `off` \| `on` | the track's current against its rating | D2·090 card 2 only (its number and words are that module's spec's) |
| model constants | `v1` 10 V · `rLoad` 5 Ω · `r1` 90 kΩ · `r2` 10 kΩ · `trackWidth` 0.5 mm · `trackCopper` 35 µm · `trackLength` 10.174 mm · `rho` 1.72 × 10⁻⁸ Ω·m · `rMeter` 10 GΩ · `rdsOn` 0 Ω · `rSupply` 0 Ω | the model of §8; the ideal values are D4's stated model | all |

**What D2·090 needs from the same library** (read from `notes/Day02/090-ground/en.md`; **out of scope here**, listed so
the library is built once and reused unchanged): card 1, the meter ground to ground, 0 mV → about 20 mV
(`meter: ground-to-ground`, with `hide`); card 2, TR's value read off the bench (the TR chip of §3c), the reading in
counts (`counts`: 1241 → 1216, 25 counts, §8) and the track's rating (`rating`); card 4, the reference lead moved to the
sensor's own ground (`meter: differential`: 1.0000 V, load on or off). **D2·090's unit adds**: its own sequences and
stops; the Equation (now the Maths Bench's Graph) for 2 A × 10 mΩ → counts; the rating's number and wording after its own
accuracy check (§8 notes that IPC-2221's formula gives 1.45 A where its text says 1.3 A); the `ground-loop` scene (a
different circuit); card 4's Figure; and the PLAN's *differential probe*, which the Flow there already speaks as *"move
its reference lead"*. None of that is specified here.

### 3b. Layout

Stage 1920 × 1080 (memory `one-scale-per-scene`):

- **Left, the bench** (≈ 1,000 px wide), **every object at one stated scale, 1 mm = 2 px** (P1): on one front line at the
  back, each instrument in its own front view (the component standard's laid-out 2D view, standard §3.8.1): the supply
  **V1** (110 mm wide, 176 mm tall → 220 × 352 px), the **bench meter** (213 × 88 mm → 426 × 176 px), the gate supply
  **V2** (220 × 352 px). In front of them, lying on the bench and seen in plan: **the board** (100 × 60 mm → 200 × 120 px)
  and **RL on its plate** (100 × 60 mm → 200 × 120 px), joined by their leads. Solid objects are rendered through the
  bench's camera, the live parts overlaid (memory `solid-objects-rendered-2-5d`); Benches' brief to the owner settles the
  look.
- **A ×10 magnifier on TR** (DINKIT's `zoomBubble`, marked *×10 · the return track*): at the bench's scale the track is
  1 px × 20 px; in the magnifier it is 10 px × 203 px between its two copper areas, each silkscreened *GND*. The
  magnifier's inset sits under the bench; card 7 draws its voltage view over it.
- **Right, the IEC 60617 schematic** of the same circuit (≈ 860 px), *not to scale* (said), in the accepted sketch's
  arrangement: V1 at the left, the divider, the ground line along the bottom with **TR drawn as a resistor on it** between
  the supply end and the far end, the meter between the tap and the far end, RL over M1 at the right, V2 and S1 beyond.
  Values beside their elements. Selecting a part on one highlights it on the other (C62).
- **Under both, the run log** (the library's own, B4, B17): one row per settled state, kept. Above the log, one line:
  the model (D4).

### 3c. Parts

Our own designs, unbranded (memory `real-but-unbranded`); class values sourced in §8. Part ids are shared by the bench
and the schematic.

| id | Part | Value, and its source | Drawn as (bench · schematic) |
|---|---|---|---|
| `v1` | **Supply V1**: the course's bench supply, `exsight.supply.sw3005` (0–30 V, 0–5 A, programmable switching; posts − GND +) | set **10.00 V**, limit **3.000 A** (above the load's 2 A: at its default 0.1 A it would hold the current and drop to 0.5 V), OUTPUT on; its earth (GND) post **not linked** to either output post | the component, front view, its glass live (V, A, W rows) · IEC voltage source *V1 10 V* |
| `v2` | **Gate supply V2**: a second `sw3005` | set **10.00 V**, limit 0.100 A, OUTPUT on throughout (P2); earth post not linked | the component · IEC voltage source *V2 10 V* |
| `board` | **The board**: 100 × 60 mm, 1.6 mm FR-4, two layers, 35 µm (1 oz) copper, green solder mask, white silkscreen | our design; carries everything below except RL | plan view at 1 mm = 2 px · — |
| `r1`, `r2` | **The sensor divider**: R1 90 kΩ over R2 10 kΩ, metal film, **0.1 %**, 0.6 W, axial (A4) | tap **1.000 V**; 0.1 mA, 1 mW | on the board, five-band colour codes (90 kΩ: white black black red violet; 10 kΩ: brown black black red violet) · IEC resistors *R1 90 kΩ*, *R2 10 kΩ* |
| `tp-sense` | Test loop **SENSE** on the divider's tap | — | a wire loop, the meter's red hook on it · node dot, teal |
| `gnd-a` | **Ground, supply end**: the copper area where V1's − lead lands; R2 returns here; test loop **GND** | the reference, 0 V | copper area and loop, silkscreen *GND* · IEC earth symbol, *0 V: the supply's own ground* |
| `tr` | **Return track TR**: 0.5 mm wide, 10.174 mm long (shown *10.2 mm*), 35 µm copper, on the top layer between the two copper areas | **10.00 mΩ** = ρL ÷ (w·t) (§8) | the track, magnified ×10 · IEC resistor on the ground line, *TR 10.00 mΩ*, with *0.5 mm × 10.2 mm track* under it |
| `gnd-b` | **Ground, far end**: the copper area at TR's other end; M1's source, V2's return and a test loop **GND** land here | 0 V with the load off; **19.96 mV** with it on | copper area and loop, silkscreen *GND* · node dot, *far end*, its value beside it |
| `rl` | **Load RL**: 5 Ω, 25 W, aluminium-clad wirewound, 1 %, bolted to an aluminium plate (its rating is on a heatsink) | **1.996 A**, **19.92 W** when on | the resistor on its plate, two leads to the board's *LOAD* terminals · IEC resistor *RL 5 Ω 25 W* |
| `m1` | **MOSFET M1**: N-channel, enhancement, standard-level, TO-220, standing on the board | a switch: off, or on at V_GS = 10 V; **ideal in the model (0 Ω)**, D4; its class: R_DS(on) ≤ 44 mΩ at V_GS = 10 V (§8) | TO-220, legs G D S · IEC N-channel enhancement MOSFET *M1* |
| `s1` | **Slide switch S1**, on the board, silkscreen *OFF ON* (P2): M1's gate to its own source, or to V2's + | the scene's one hardware control (memory `controls-built-into-the-hardware`) | slide switch · IEC change-over switch *S1* |
| `dmm` | **The bench meter**: a bench multimeter of the 6½-digit class, DC volts, **input set to 10 GΩ**, **1 V range**, shown at **4½ digits** (0.1 mV a count) (P3) | **1.0000** · **0.9800**; ±(0.0040 % of reading + 0.0007 % of range) = ±47 µV, under one count (§8) | the instrument, front view, its glass live; leads with hook clips: red on *SENSE*, black on the far-end *GND* · IEC voltmeter (circle *V*), *10 GΩ* |
| `leads` | 4 mm test leads from the supplies' posts to the board's screw terminals *+10V GND*, *G+ G−*; two leads to RL | ideal in the model (P4) | leads in their own colours (red, black) · wires |

**The netlist** (to be checked against the silkscreen on a close render before any still is sent; memory
`check-wiring-against-the-silkscreen`):

| Net | Joins |
|---|---|
| +10 V | V1 + post · board *+10V* · R1's top · board *LOAD +* · RL terminal 1 |
| sense | R1's bottom · R2's top · loop *SENSE* · the meter's HI (red) |
| ground, supply end | V1 − post · board *GND* (beside *+10V*) · R2's bottom · loop *GND* (a) · TR's near end |
| ground, far end | TR's far end · M1 source · board *G−* · V2 − post · S1's *OFF* throw · loop *GND* (b) · the meter's LO (black) |
| drain | RL terminal 2 · board *LOAD −* · M1 drain |
| gate | M1 gate · S1's common; S1's *ON* throw · board *G+* · V2 + post |
| not connected | both supplies' earth posts; the meter's inputs float from earth |

**Meet the parts** (s0, B3), one line each, cued as p4 names them: *sensor divider — 1.000 V at its tap, returned at the
supply's own ground* · *load RL — 5 Ω: 2 A when M1 is on* · *M1 and S1 — the switch, and what throws it* · *return track
TR — 10.00 mΩ of copper; the load returns through it* · *meter — between the tap and the far end of TR; its low lead
stands in for the ADC's ground pin*.

**Values beside their element** (B14, B16; C20), mono, with units (≤ 4 significant figures, D6.14):

| Chip | Where | Load off | Load on |
|---|---|---|---|
| The meter's glass | on the meter | **1.0000** V | **0.9800** V |
| *the sensor, against its own ground* | beside the tap | 1.000 V | 1.000 V (it does not change) |
| *far end, above the supply's ground* | beside `gnd-b` | 0.00 mV | **19.96 mV** |
| TR | beside `tr` | 10.00 mΩ · 0 A | 10.00 mΩ · **1.996 A** |
| RL | beside `rl` | 0 A · 0 W | 1.996 A · **19.92 W** of 25 W |
| V1's glass | on the supply | 10.00 V · 0.000 A | 10.00 V · 1.996 A · 19.96 W (the format is the component's) |
| *the meter reads the sensor less the far end* | under the meter | 1.0000 V − 0.00 mV | 1.0000 V − 19.96 mV → 0.9800 V |

The meter does not wander: a 6½-digit instrument shown at 4½ digits has noise far under one count (memory
`instruments-read-live`: the size stays physical). V1's amps row may wander a count, as the component does.

**The run log** (one row per settled state, kept): *load · current in TR · far end above the supply's ground · meter*.
Rows: *off · 0 A · 0.00 mV · 1.0000 V*; *on · 1.996 A · 19.96 mV · 0.9800 V*.

**Labels** (B14): part labels from each part's own round, icon-only button, as numbered tags with a key (memory
`components-standalone-labels-on-a-button`). Nothing moves except S1's lever.

**Symbols**: IEC 60617 by default (resistors as rectangles, TR among them; voltage sources as circles; the N-channel
enhancement MOSFET; the change-over switch; the voltmeter a circle with *V*; IEC earth at the supply end only). The
bench's **Symbols IEC | US** switch (Benches' B064) redraws the schematic. Both ends of the ground line carry the net
label *GND*, as the board's silkscreen does: that is card 7's *"copper we labelled ground"*.

**Colours and their second channel** (C4), annotation palette roles, not hex (the U021 brief's roles):

| Thing | Colour role | Second channel |
|---|---|---|
| The sensor's tap and the meter's red lead | teal | the label *SENSE*, the value chip |
| The load's current path (V1 +, RL, M1, TR, back to V1 −) | amber | drawn thicker; an arrow with its value (§4b) |
| The error: the far end's lift, the meter's reading while it is low | rose | the chip in mV; the words *far end*; the equation under the meter |
| The meter and its black lead | azure | the instrument itself; the label *meter 10 GΩ* |
| The reading when it equals the sensor | lime | the same digits as the tap's chip |

**Words the room reads** (every visible word as `{en, fr}` in the library's data; French drafts mine, for the owner's
review; numbers, units and silkscreen never translated; memory `languages-follow-the-parent-app`):

| en | fr |
|---|---|
| Bench · one scale, 1 mm = 2 px | Banc · une seule échelle, 1 mm = 2 px |
| Schematic · not to scale | Schéma · sans échelle |
| supply V1 · gate supply V2 | alimentation V1 · alimentation de grille V2 |
| sensor divider · load RL · MOSFET M1 · return track TR | diviseur du capteur · charge RL · MOSFET M1 · piste de retour TR |
| meter 10 GΩ | multimètre de table 10 GΩ |
| *the sensor, against its own ground* | *le capteur, par rapport à sa propre masse* |
| *0 V: the supply's own ground* | *0 V : la masse propre de l'alimentation* |
| *far end, above the supply's ground* | *extrémité éloignée, au-dessus de la masse de l'alimentation* |
| *low lead: stands in for the ADC's ground pin* | *cordon bas : tient lieu de la broche de masse du CAN* |
| *the meter reads the sensor less the far end* | *le multimètre lit le capteur moins l'extrémité éloignée* |
| S1: OFF · ON · load off · load on | S1 : ARRÊT · MARCHE · charge à l'arrêt · charge en marche |
| *{i} to the load* · *{i} back through TR* | *{i} vers la charge* · *{i} de retour par TR* |
| *the load's loop* · *the measurement's loop* · *shared: TR* | *la boucle de la charge* · *la boucle de mesure* · *commun : TR* |
| *0.5 mm × 10.2 mm track, 35 µm copper* | *piste de 0.5 mm × 10.2 mm, cuivre 35 µm* |
| *×10 · the return track* | *×10 · la piste de retour* |
| Run log · load · current in TR · far end · meter | Journal · charge · courant dans TR · extrémité éloignée · multimètre |
| *Ideal supply and switch; meter 10 GΩ; track at room temperature* (D4) | *Alimentation et interrupteur idéaux ; multimètre 10 GΩ ; piste à température ambiante* |
| *Steady states only* | *Régimes établis seulement* |
| *Lumped: all of the return's resistance is drawn in TR* | *Modèle localisé : toute la résistance du retour est dessinée dans TR* |

Silkscreen stays as printed: *+10V GND · LOAD + − · G+ G− · SENSE · GND · GND · OFF ON · R1 R2 M1 S1 TR*.

### 3d. Key framings

*Whole* (Home) · *Schematic* (the circuit, the far end's chip, the meter) · *Bench* (the instruments and the board) ·
*Track* (the ×10 magnifier large, the schematic's ground line beside it: card 7).

## 4. The run: step by step, as the Flow goes

### 4a. Steps

| # | id | Flow paragraph | What changes (the `say`) | Overlay for the room | Presenter's control |
|---|---|---|---|---|---|
| 0 | `s0-meet` | on the stage from p3's cue; held under p4 *"Here is what is on the bench…"*; the prediction asked at p5 *"When the MOSFET switches the load on, what does the meter do?"*, held through p6 | Meet the bench: a sensor divider giving 1.000 V at its own ground, a 5 Ω load on a MOSFET, and a meter whose low lead lands with the load's return at the far end of one 10 mΩ track. The load is off: the meter reads 1.0000 V. | *sensor 1.000 V · load off · TR 10.00 mΩ* | (on the stage with the card) |
| 1 | `s1-load-on` | p7 *"[[reveal]] It reads lower, by about 20 mV,"* | S1 switches the load on: 1.996 A returns through TR, the far end of ground rises 19.96 mV above the supply's ground, and the meter steps down to 0.9800 V. The sensor is still at 1.000 V. | *1.996 A through TR · far end 19.96 mV · meter 0.9800 V* | Next |
| 2 | `s2-load-off` | p7 *"and it jumps back every time the load switches off."* | S1 switches the load off: no current in TR, the far end back at 0 V, the meter back at 1.0000 V. | *0 A · far end 0.00 mV · meter 1.0000 V* | Next (then S1 thrown a few times: the PLAN's *"toggle a few times"*) |
| 3 | `s3-shared` | p7 *"The meter has no wire to the load. The only thing they share is that piece of track."*; held under p8 | The load is on again, and the two loops are drawn: the load's current loop and the measurement's loop. The only stretch they share is TR. | *shared: TR · 19.96 mV in the reading* | Next; framing *Schematic* |

Sequence params per step (a scene has no history across steps; crossing 516's pattern): s0 `load: off, meter: sensor,
written: 1`; s1 `load: on`; s2 `load: off, written: 2`; s3 `load: on, loops: on, frame: schematic`.

French drafts of the four `say` sentences: s0 *« Voici le banc : un diviseur de capteur qui donne 1.000 V par rapport à
sa propre masse, une charge de 5 Ω sur un MOSFET, et un multimètre dont le cordon bas arrive avec le retour de la charge
à l'extrémité éloignée d'une piste de 10 mΩ. La charge est à l'arrêt : le multimètre lit 1.0000 V. »* · s1 *« S1 met la
charge en marche : 1.996 A reviennent par TR, l'extrémité éloignée de la masse monte de 19.96 mV au-dessus de la masse
de l'alimentation, et le multimètre descend à 0.9800 V. Le capteur est toujours à 1.000 V. »* · s2 *« S1 arrête la
charge : plus de courant dans TR, l'extrémité éloignée revient à 0 V, le multimètre à 1.0000 V. »* · s3 *« La charge est
de nouveau en marche, et les deux boucles sont dessinées : celle de la charge et celle de la mesure. Le seul tronçon
qu'elles partagent est TR. »*

### 4b. Motion, cues and stills per step

| # | Motion | Movers | Cue and its second channel (B6) | Hold | Under reduced motion (C3) | Still (B4) |
|---|---|---|---|---|---|---|
| 0 | none (arrives whole at its first frame) | 0 | each part highlighted (C38) as p4 names it, its label arriving | hold | the same | the labelled bench and schematic, S1 *OFF*, meter 1.0000 |
| 1 | S1's lever slides to *ON* (`move`, `quick`); then, linked, V1's amps row, TR's and RL's chips, the far end's chip and the meter's digits settle (`normal`) | 1 (one linked motion) | the cue travels along the cause (C41): S1 → M1 → RL → TR → the far end → the meter's black lead → the meter, lit in that order; **the current is the circuit's state: an arrow with its value** (Benches' answer in 516: the Animation Bench draws no moving charge) along V1 + → RL → M1 → TR → V1 −, *1.996 A to the load*, *1.996 A back through TR*; none into the gate, the divider's tap or the meter | hold | S1 at *ON*, the values, the arrow and log row 2 | 0.9800, 19.96 mV, 1.996 A; log row 2 |
| 2 | S1's lever slides to *OFF* (`quick`); linked, the values return (`normal`) | 1 | S1, TR, the far end and the meter lit together; the arrow leaves | hold | S1 at *OFF*, the values | 1.0000, 0.00 mV; both log rows |
| 3 | S1 to *ON* (`quick`); then the two loops are outlined, one after the other (`normal`): amber, the load's loop; teal, the measurement's loop (tap → R2 → the supply's ground → TR → the far end → the meter's black lead → the meter → the tap); TR, where they overlap, marked *shared: TR* | 1, then 1 | the loops are outlines with their names, not flows: the measurement's loop carries 0.1 nA (the meter's 10 GΩ), so nothing moves on it (memory `signal-cues-only-when-needed`: voltage is not current) | hold | both loops whole, TR marked | the two loops and *shared: TR* |

Nothing flashes (B8); nothing loops. No time is shown: every step is a steady state (labelled *"Steady states only"*).
The PLAN's *"toggle a few times"* is the presenter throwing S1 at s2 (each throw one linked motion, as s1 and s2).

## 5. Pacing and interaction, by surface and view

**Who paces**: on the wall the presenter, one press per step; the wall draws the bench's transport flat (*step n of 4*,
holding) and S1 as state, not operable (B12). In Study Mode and Scope, the learner.

| View | Who | Controls (range, default, states) |
|---|---|---|
| Preview (in the slide) | everyone | Previous · Next · *step n of 4* · the step's title · *Open details* |
| View (details) | everyone | the bench's transport (Previous, Play, Replay, Reset, Next, then Speed and Autoplay); Symbols IEC \| US (IEC); EN \| FR (hidden when hosted); Stops, Parts, Cues tiles; Ink; the four framings. **S1** *OFF · ON* on the board itself (the presenter's from s2; in Study and Scope after s3, Explore, C37): the meter, every chip, the arrow and the log follow |
| Edit (session only) | everyone; a student's own copy | ink on the bench and the schematic; a temporary note on a step |
| Authoring | authors | the stops, their `say`, overlays, cue track; the library's `params` (§3a); the `{en, fr}` words |

The library has no transport of its own; its only control on this card is the board's switch (memories
`player-controls-are-the-bench`, `controls-built-into-the-hardware`). The supplies' own keys and encoders are locked at
their presets (the component's author policy); the meter's clips are locked at `sensor` on this card (P7).

- **Presenter's strip** (B20): the next step's title and "what changes"; the teacher tip (§7d); keys → / PageDown next,
  ← back, R replay, Space throws S1 once the guided pass allows it.
- **Study Mode and Scope**: the same four steps, learner-paced; the stills strip; Explore after s3 (B11): S1.
- **Phone** (C6): portrait, the schematic with the meter's and the far end's chips on top, the bench below it (S1 a
  44 px target), then the step's title and sentence, the stills row, big Previous / Next; one finger does nothing on the
  stage, two pinch and pan.
- **Locked**: S1 during the guided pass in Study and Scope (it opens with Explore); the meter's clips; the supplies.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Stops | yes | the step's title and "what changes" | the four steps; *Stills* mode |
| Views | no (2D; the framings from the stage's zoom buttons) | — | — |
| Parts | yes | the pinned part, e.g. *Return track TR* with **19.96 mV**, or *Meter* with **0.9800 V** | the parts of §3c with their values |
| Section | no (2D) | — | — |
| Cues | yes | — | highlight on/off; legend of §3c's colours |
| Compare | no (the run log carries it) | — | — |
| Explore | yes, after s3 | — | S1 on the board |
| Ink | yes | — | laser, ink |
| Ask | no on the bench (the prediction is the card's own activity) | — | — |

Identity bar: *Self-inflicted: switching noise through shared impedance · Holding · step n of 4*. Legend card: the
colours and their second channels; the labels *Ideal supply and switch; meter 10 GΩ; track at room temperature* (D4),
*Steady states only*, *Lumped: all of the return's resistance is drawn in TR*, *Schematic not to scale; bench
1 mm = 2 px*.

## 7. Thinking, not watching

- **7a. The PLAN's ASK** (verbatim): *circuit + predict (before the load switches) — "When M1 switches the load on, what
  does the DMM do?" options: Nothing: it is not connected to the load | It reads lower | It reads higher | It reads zero
  answer: It reads lower reveal: V2 to 10 V, the DMM steps down explain: The load's 2 A returns through TR, which lifts
  the far end of "ground", where the DMM's low lead sits, by about 20 mV, and the meter subtracts that from the sensor's
  1.000 V. depth: understand practice: developing models.* It fires **over s0**, at the Flow's p5; **s1 is its reveal**
  (the scene's S1 to *ON* is the PLAN's *"V2 to 10 V"*, P2). On an Animation library the activity plays as a poe with
  these words (P9). The Flow's first question (p1, *"Name something on your own board that switches"*) is spoken to the
  room before the bench appears and has no activity.
- **7b. Prediction points on the bench**: none beyond the PLAN's.
- **7c. After the reveal**: the PLAN's explain (in Scope and on the presenter's strip). In Study, done = the prediction
  answered and the four steps seen.
- **7d. Teacher tip** (**Proposal**, P6; presenter only; it carries the rest of D4): *Learners say "ground is ground" and
  look for a fault in the sensor. Ask: has the sensor's 1.000 V changed, and which end of the track is the meter's low
  lead on? The numbers are for an ideal supply, leads and switch: a real MOSFET (about 45 mΩ on) passes 1.98 A, and the
  supply's regulation and half a metre of leads let the 10 V sag a few millivolts more at the board, so a built copy
  steps by 20 to 25 mV. A 10 MΩ handheld would read 0.999 V before the load switches. After a minute at 2 A the track
  runs warm and its drop grows towards 21.6 mV.*
- **7e. Explore** (C37, after s3): S1. The meter's other set-ups stay locked until D2·090 (P7).

## 8. Faithfulness (the quality bar)

**The model** (recomputed in Node, 2026-12-22; script `gr.mjs` in the session scratchpad). D4's stated model: V1 an ideal
10 V source at the board, M1 an ideal switch, the meter 10 GΩ, TR at room temperature; the divider across V1; the load's
current through RL and TR in series; the meter between the tap and the far end.

- **TR**: R = ρL ÷ (w·t) = 1.72 × 10⁻⁸ Ω·m × 10.174 mm ÷ (0.5 mm × 35 µm) = **10.00 mΩ**. (10 mm exactly gives 9.83 mΩ:
  the Flow's and the PLAN's *"about 10 mΩ"* ✓.) ρ: annealed copper, 1.7241 × 10⁻⁸ Ω·m at 20 °C (IEC 60028), rounded.
  1 oz/ft² foil is 1.378 mil = 35.0 µm as finished.
- **Load on**: I = 10 V ÷ (5 Ω + 0.010 Ω) = **1.9960 A** (the Flow's *"draws 2 A"* ✓). Drop on TR = 1.9960 A × 10.00 mΩ =
  **19.96 mV** (*"about 20 mV"* ✓). Heat in RL = 1.9960² × 5 = **19.92 W**, 80 % of its 25 W; in TR, 39.8 mW.
- **The tap**: 10 V × 10 k ÷ (90 k + 10 k) = 1.000 V; with the meter's 10 GΩ across R2, **0.9999991 V** → 1.0000
  (*"gives 1.000 V"* ✓). The divider draws 0.1 mA.
- **The meter**: load off **1.0000 V**; load on 0.9999991 − 0.0199601 = **0.980039 V** → **0.9800** at 0.1 mV a count
  (*"about 0.980 V"* ✓; the explain's *"subtracts that from the sensor's 1.000 V"* ✓: the low lead is 19.96 mV above the
  node the sensor is returned to, so the difference is smaller).
- **On the course's converter** (12 bits, 3.3 V, truncating; LSB = 3.3 ÷ 4096 = 0.80566 mV): 20 mV ÷ 0.80566 mV = 24.8,
  *"about 25 counts"* (D2·090) ✓; as codes, ⌊1.000 V ÷ LSB⌋ = ⌊1241.2⌋ = **1241** and ⌊0.980039 V ÷ LSB⌋ = ⌊1216.4⌋ =
  **1216**: 25 codes lower ✓ (what `counts` shows in D2·090).

**What the ideal model leaves out, and by how much** (D4: on the stage as one line; the sizes in the teacher tip):

| Non-ideal thing | Value and source | Current | Drop on TR | Meter, load on |
|---|---|---|---|---|
| none (the stage's model) | — | 1.9960 A | 19.96 mV | 0.98004 V |
| M1's on-resistance | 45 mΩ at V_GS = 10 V: a standard-level TO-220 part (IRF540N class: ≤ 44 mΩ at V_GS = 10 V, I_D = 16 A, and 62 °C/W junction to ambient: its datasheet, confirmed 2026-12-22; the Electronics Bench's `mosfet-typical` uses 45 mΩ) | 10 ÷ 5.055 = 1.9782 A (−0.9 %) | 19.78 mV | 0.98022 V |
| the same, a logic-level part driven at 10 V | 22 mΩ (IRLZ44N class: ≤ 22 mΩ at V_GS = 10 V, I_D = 25 A, its datasheet, confirmed 2026-12-22; that part's V_GS limit is ±16 V, so 10 V is inside it) | 1.9873 A | 19.87 mV | 0.98013 V |
| M1 and the supply's regulation | `sw3005`: load regulation 0.1 % + 10 mV (its manifest, informative): at 10 V at most 20 mV over 0 → 5 A, 4 mΩ equivalent; at 2 A the 10 V falls ≤ 7.9 mV and the tap 0.79 mV | 1.9767 A | 19.77 mV | 0.97944 V |
| the supply's leads (not in D4's line: P4) | 0.5 m of 1 mm² copper each way, 8.6 mΩ a lead before its contacts: the 10 V at the board falls 34 mV, the tap 3.4 mV | — | — | ≈ 0.9766 V with the ideal switch |
| a warm track | IPC-2221 (external, I = 0.048·ΔT^0.44·A^0.725, A = 27.1 mil²): 2 A warms a long 0.5 mm track ≈ 21 °C; copper's 0.393 %/°C makes that +8.2 % | 1.9957 A | **21.59 mV** | 0.97841 V |
| RL's tolerance | ±1 % (drawn); a ±5 % part gives 1.90 to 2.10 A | 1.976 to 2.016 A | 19.76 to 20.16 mV | 0.9798 to 0.9802 V |
| a 10 MΩ handheld instead | the course's handheld, 9 kΩ source resistance | 1.9960 A | 19.96 mV | 0.9991 V before, 0.9791 V with the load on |
| the divider's tolerance | 0.1 %: tap 0.9982 to 1.0018 V; 1 % parts would give 0.982 to 1.018 V, as large as the effect | — | — | the step is unchanged |

Every case still reads *"2 A"*, *"about 20 mV"* (19.8 to 21.6 mV; ≈ 23 with the leads) and *"about 0.980 V"* to the
digits the Flow gives. The caller's figure of ≈ 2.7 mΩ for the supply's regulation could not be reproduced from the
manifest (0.1 % + 10 mV gives 4 mΩ at 10 V); either way the meter moves by under 1 mV.

- **The gate drive (A5).** V2's return lands at M1's source (the far end), so V_GS = 10.00 V whatever the ground does,
  inside the part's ±20 V and at the 10 V its on-resistance is specified for; the gate draws no DC current, so V2's
  return adds nothing to TR. **A bench supply cannot switch a gate off quickly**: with OUTPUT off, the `sw3005`'s
  2,200 µF output capacitor drains through its 2.2 kΩ bleed, τ = 4.84 s, so the gate would take ≈ 4.4 s to fall from
  10 V to 4 V and M1 would cross its linear region slowly, dissipating up to 10² ÷ (4 × 5) = **5 W** (TO-220 in free
  air: 62 °C/W) while the reading glides back instead of *"it jumps back"*. Hence S1 (P2): the gate goes hard to V2 or
  hard to its source.
- **Floating outputs (A5).** Both supplies' outputs float from their earth posts and the meter's inputs float from
  earth; if both − posts were linked to earth, the mains earth would be a second return in parallel with TR (D2·090
  card 3's ground loop). The earth posts stay unlinked and are drawn so.
- **V1's limit (A3).** The load asks for 1.996 A; V1's limit is preset to 3.000 A so it stays in constant voltage. (The
  PLAN's `supply-bench` profile carries a 2 A limit, 4 mA above the load's current.)
- **M1's heat (A3).** On: 1.978² × 45 mΩ = 0.18 W, ≈ 11 °C rise in free air; no heatsink needed. **RL's heat**: 19.92 W
  on its plate; at the Electronics profile's 4 °C/W that is ≈ 80 °C above the room, so the part is hot to touch (said on
  its Parts card, an estimate).
- **The Electronics Bench's own `ground-return`** (`benches\electronics\libraries\baseline\demos\ground-return.benchcircuit`,
  the PLAN's fixture, which exists): `supply-bench` has 50 mΩ of output resistance and `mosfet-typical` 45 mΩ. **If both
  are in its DC solve**, it gives 1.959 A, a tap of 0.9902 V and a meter reading of **0.9706 V**, a 29.4 mV step, not
  the PLAN's *"about 0.980 V"* (A3, §14). Not run here: the Electronics Bench is deferred. Its track uses
  ρ = 1.68 × 10⁻⁸ Ω·m and 10.4 mm for 10 mΩ; this scene uses 1.72 × 10⁻⁸ and 10.2 mm. Both are *"about 10 mm"*.
- **Cross-references (A4).** D2·090 card 1 (*"About 20 millivolts"*), card 2 (*"about 0.980 V instead of 1.000 V"*,
  *"about twenty-five counts"*) and card 4 (*"1.000 V, load on or off"*) are this circuit's numbers: 19.96 mV, 0.9800 V,
  24.8 counts, 1.0000 V ✓. D1·040's loading: the 10 GΩ meter loads the 9 kΩ tap by 0.9 µV ✓. D1·020's handheld (10 MΩ)
  would read 0.999 V here, which is why the scene uses a bench meter (D4).

**Section D, Animation rows**
- [x] Mechanism checked at every stop: Ohm's law in RL and TR, Kirchhoff's voltage law round the measurement's loop.
- [x] Motion timing: no physical time shown; every step a steady state, labelled.
- [x] Every stop matches its Flow clause (§4a); every value at a stop recomputed (above).
- [x] Simplifications labelled (A6): *Ideal supply and switch; meter 10 GΩ; track at room temperature*; *Steady states
  only*; *Lumped: all of the return's resistance is drawn in TR*; *Schematic not to scale; bench 1 mm = 2 px*.
- n/a (3D).

**Section D, Electronics rows** (the scene shows a circuit): real parts with their class, tolerance, rating and package
(§3c; R1's value is A4); the supply's regulation and the meter's input resistance and accuracy stated (above); the
revealed effect matches the hand calculation to the meter's digits; limits from ratings (V1's limit, RL's 25 W, M1's
V_GS); IEC symbols; current as an arrow with its value (Benches' rule).

**A1–A8**: A1 ✓ (every value computed above or sourced; the MOSFETs' figures, RL's ratings and 90 kΩ as a stocked 0.1 % value were **confirmed on 2026-12-22** (last section); the meter's selectable 10 MΩ / > 10 GΩ input is confirmed, its accuracy row is **still from memory, to be confirmed against a named datasheet when Benches models the part**); A2 **excepted by the
owner's decision D4**: the scene computes the ideal case and says so on the stage; the non-ideal sizes are in the
teacher tip and the Parts cards (§9); A3 ✓ (our own board, unbranded; one stated scale; a magnifier on the track); A4 ✓
(a bench meter's digits, range, input resistance and accuracy); A5 ✓ (no time shown, said); A6 ✓; A7: findings A1–A6 in
§14, none fixed silently; A8 ✓.

## 9. Faults and non-ideal behaviour

**PLAN FAULT** (verbatim): *The ADC's ground pin returned at the load end of a shared trace: every reading low by 20 mV,
only while the load runs; found by measuring ground to ground under load.* (Its wording is A2, §14.) The whole card is
this fault built on purpose. *"Found by measuring ground to ground under load"* is the library's
`meter: ground-to-ground` (19.96 mV), which is D2·090 card 1's own prediction and reveal, so on this module's cards it
stays locked and the Parts card says it in words (P7).

Non-ideal effects the real thing shows (**Proposal**, P5: in the Parts cards' words, Study only; sizes in §8):

1. **The switch is not ideal**: M1's on-resistance takes ≈ 1 % off the current; the drop on TR follows it.
2. **The supply and its leads sag**: the divider shares them with the load too, so they are a second shared impedance;
   a built copy steps by 20 to 25 mV.
3. **The track warms**: at 2 A a 0.5 mm track is past the current that warms it 10 °C; its resistance, and the error,
   grow ≈ 8 % as it warms. D2·090 card 2 takes this up.
4. **The edges** (the PLAN's *"the switching edges themselves need … transient solve"*): the track also has inductance,
   ≈ 8.5 nH for 10.2 mm × 0.5 mm (an estimate, the flat-strip formula); 2 A switched in 50 ns would add
   L·di/dt ≈ 0.34 V for those nanoseconds, seventeen times the steady 20 mV. The scene shows steady states only and
   says so; this is in words, an estimate, and D2·090's *"resistance and inductance"* names it.
5. **A wirewound load is slightly inductive**; a resistor's is too small to need a freewheel diode, which a motor or a
   relay would need.

## 10. Accessibility, legibility and print

- Wall: overlays and chips at 32 pt, 7:1; the instruments' glass is at its true scale and is never the only place a
  value is read: the chips carry it. Check for collisions at 1920 × 1080 and 1024 × 768, in both languages: the far
  end's chip against the meter's black lead; the equation under the meter; the two arrows' labels along the top rail
  and the ground line.
- Reduced motion: every §4b row lands whole and reads from its still, overlay and sentence.
- Colour: the load's path, the error and the meter differ by word, line weight and arrow as well as hue (§3c).
- Keyboard: → ← R; in Explore, S1 reachable by Tab, thrown by Space.
- Languages: §3c's table as `{en, fr}`; the longest labels wrap, never shrink.
- Print (C8): the four stills, each with its sentence and values, and the run log.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The bench at 1 mm = 2 px: two `sw3005` supplies, the bench meter, the board, RL on its plate, leads and hook clips; the ×10 magnifier on TR | the Benches lane's 2D scene (components rendered through the bench camera, live parts overlaid) | the Benches lane, from §3 | to make |
| The IEC schematic (the accepted sketch's arrangement, with S1) and its US set | the same | the Benches lane | to make |
| `ground-return` scene library: parts, the model of §8, the chips, the arrow, the loops, the run log, S1, the voltage view (card 7), `params` (§3a), words `{en, fr}` | Animation Bench library in `C:\ExSightory\src\exsight-benches\benches\animation\libraries\ground-return\` | the Benches lane | to request by crossing (§12d) |
| This card's sequence `d2-030-shared-impedance`: the four stops of §4a | sequence (the course's `bench` block) | the course, when the library lands | with the above |

**Reuse first** (memory `reuse-done-scenes`). **Exist already**, in `C:\ExSightory\src\exsight-benches\`:

- **The supply**, `exsight.supply.sw3005` 0.2.3 (`lab-kit\libraries\supplies\sw3005\component.json`; class
  `instrument.dc-supply.switching@1`; its 3D model in the Breadboard Bench). The one supply (memory
  `model-components-first`); used twice, unchanged. No Animation library draws it yet: the Animation `bench-supply` and
  `supply-rheostat` libraries carry the earlier linear supply (`psukit.js`) and are **not** to be used.
- **`logic-io`** (0.1.0): the pattern for everything else: a scene with one node solver (`model.js`), the bench beside a
  linked IEC schematic, the run log, `hide` and `written`, the chips, the legend, the IEC N-channel MOSFET, voltmeter
  and change-over switch symbols, a slide switch as a hardware control.
- **DINKIT**: `lead`, `hookClip`, `croc`, `post`, `axialResistor`, `zoomBubble` / `magnifier`, `partButton`, `callout`.
- **`lab-kit\libraries\wires-and-leads`**: the leads' classes and ratings.
- For reference only: the Electronics baseline's profiles (`resistor-power-25`, `mosfet-typical`, `trace-cu-0r5mm`,
  `dmm-bench`) and its `ground-return` demo, the deferred widget's data.

**To model first, to the component standard** (memory `model-components-first`):

1. **A bench multimeter** with a 10 GΩ input setting (6½-digit class; DC volts ranges 100 mV, 1 V, 10 V; the display's
   digit setting). D1·020's `two-meters` draws a 4½-digit bench meter in `acckit.js`, but as a drawing with no manifest,
   and in that card's story it reads 4.0 mV high (P3).
2. **A 25 W aluminium-clad power resistor**, 5 Ω, on its plate (DINKIT's `powerResistor` is a 5 W cement part on a
   breadboard: not this one).
3. **A TO-220 N-channel power MOSFET**, standard-level (`logic-io`'s is a small-signal TO-92 part).
4. **The board** with its track, copper areas, test loops, screw terminals and slide switch; the track as a conductor
   carrying its rating with a source (memory `ratings-sourced`).
5. **0.1 % axial resistors** with five-band codes, if `axialResistor` draws only four bands.

## 12. Bench capabilities this needs

**12a. Animation Bench** (M62; as its capability list names them): C1 next and hold · C2 back · C5 stop list · C6
scrubber · C10 replay · C13 keys · C15 a stop restores its scene · C16 stills · C17 meet the parts · C18 "what changes" ·
C19 overlay · C20 values beside their element · C21 teacher tip · C23 print · C30–C31 select a part and its card · C35
labels · C37 Explore (the board's switch) · C38 highlight · C41 paired and travelling cue · C44 no flashing · C52
presenter strip · C60 wall profile · C62 linked representations · C64 reduced motion · C65 colour never alone · C66
phone · C72 stop inspector · C75 checks · the EN | FR switch · controls on the library's hardware · sequences with
`params` (all exist, as `logic-io` uses them) · the Symbols IEC | US switch (**planned**, B064).

**12b. Current.** The Animation Bench draws no moving charge (516's and 505's answers): current is an arrow with its
value along its path. This card needs: the load's current, V1 + → RL → M1 → TR → V1 −, one value all the way round
(series); **nothing** into M1's gate, the divider's tap or the meter (levels, not flows); the divider's own 0.1 mA is a
value on its Parts card, not an arrow.

**12c. Not this bench's**: the switching edges and their transient (the Electronics Bench's, deferred); the PLAN's
Electronics fixture; a schematic simulation of any kind. Charge dots and glows are never the library's.

**12d. What the crossing to Benches must say** (collected here; the crossing is raised by the unit's lead from
`C:\ExSightory\lanes\pbl2026-x`, not by this spec):

1. **The ask**: one Animation Bench (2D) scene library, `ground-return`, for D2·030 cards 6 and 7, reused unchanged by
   D2·090 (cards 1, 2, 4); the owner's decisions D3 and D4 of 2026-12-22; the two specs and the accepted sketch
   (`u021-preview.html`, `draw6()`).
2. **The circuit and its netlist** (§3c), the `params` (§3a), the stops with their params (§4a here; card 7's §4a), the
   words in EN and FR (§3c; card 7's §3).
3. **The values and their arithmetic** (§8): 10.00 mΩ from 0.5 mm × 10.174 mm × 35 µm at 1.72 × 10⁻⁸ Ω·m; 1.996 A;
   19.96 mV; 1.0000 → 0.9800 V; 19.92 W; 1.962 mV per mm along TR; the codes 1241 and 1216; all computed by the scene.
4. **The model line on the stage**, as the owner decided it (and P4 if taken).
5. **Presets that keep it true**: V1 10.00 V with its limit at 3.000 A; V2 10.00 V, OUTPUT on; both earth posts
   unlinked; the meter on its 10 GΩ setting, 1 V range (100 mV range for ground to ground), 4½ digits shown; S1 as the
   one control (and why V2's OUTPUT key is not: τ = 4.84 s).
6. **Parts**: what exists and what is to be modelled first (§11), each to the component standard; the datasheet
   figures to confirm (the MOSFET's on-resistance, RL's rating on and off its plate and its size, the meter's
   accuracy and input settings, 90 kΩ as a stocked 0.1 % value).
7. **Two things read in Benches' own files**: the Electronics baseline's `trace-cu-0r5mm` profile says in its `ir_drop`
   teaching point *"about 25 mΩ for every 100 mm"* (EN and FR); ρL ÷ (w·t) with the profile's own numbers gives
   **96 mΩ** per 100 mm (and its demo's 10.4 mm for 10 mΩ agrees with 96, not 25). And the baseline `ground-return`
   demo, with `supply-bench`'s 50 mΩ and `mosfet-typical`'s 45 mΩ in the solve, reads 0.971 V, not the course's
   0.980 V.
8. **What stands in**: nothing (P10); **when**: in lecture order, after D2·010's `logic-io` and D2·020's units; no date.
9. **Gates and rules**: the six gates; IEC 60617 (B064 for US); no charge dots; no product name on the stage; one
   scale, stated; wiring checked against the silkscreen on a close render; every word `{en, fr}`. The spec departs from
   neither the gates nor the design rules; its one exception to the quality bar (A2, the ideal case alone) is the
   owner's D4.

**Benches answered 2790 on 2026-12-22**: `@exsight/lib-animation-ground-return@0.1.0` is **released**, with every setting of §4a under the names used here. No
released Animation Bench carries it yet, so the stand-in stays until Benches says one does. Differences: RL sits on a 100 × 100 mm finned heatsink; R1 and
R2 are 0.1 % chips; the board is also shown 3 times larger; the track's rating is left out until D2·090 asks for it. The meter's accuracy row is not sourced: not quoted.

**Benches, 2026-12-23 (2865)**: `ground-return` **0.1.0** is released and Animation Bench **0.39.0** carries it. Every setting §4a needs exists. The stand-in stays until Studio and Scope have 0.39.0.

## 13. Stand-in for the lecture

The live run (10–12 Oct 2026) is past; the stand-in is for the published course until the library lands. **Proposal
(P10 a): none**: the card plays from its words, and its prediction carries the question and its explain (*"by about
20 mV"*), as D2·010's Electronics cards do; nothing is made that the library would replace. (The option not taken: the
U021 brief's `draw6()` schematic as a still Figure, a second drawing of the same circuit.) If Benches' answer moves
anything, the sketch remains the model to read.

## 14. Findings for the owner

**Decided, 2026-12-22** (owner in the chat: *"Apply all recommended"*; the brief page's boxes left empty). A1 (a) applied (Flow and Look for); A2 (a) applied (FAULT); A3 (a) applied (Status); A4 (a): 90 kΩ / 10 kΩ kept, 0.1 % parts, said on the stage; A5 (a): the Flow stays, the PLAN gains *"10.2 mm long"*; A6 (a): the statement kept, *"Steady states only"* on the stage; P1–P10 all (a). In the PLAN, following P2, P8 and P9: SHOW reads *"Animation — scene library `ground-return`"*, the gate is switched by S1 with V2 held at 10 V, the Drive and the reveal name S1, the activity is a poe, and both demo cues name the Animation Bench. Where the text below says *open*, *awaits* or *nothing is changed until the owner answers*, read it as the record of what was asked: `en.md` now carries every decision, and nothing in this section is open.

Nothing below is changed in the course files until the owner answers. A1–A7 were run again on this card's text as it
stands on 2026-12-22 (statement, PLAN SHOW / Drive / Look for / Status, the ASK and its explain, the FAULT, Flow p0–p8).
The arithmetic holds to the digit (§8). **Six accuracy findings**, then the proposals.

- **A1 — accuracy. Flow p7: *"The meter has no wire to the load. The only thing they share is that piece of track."***
  (and the PLAN's Look for, *"a load it has no wire to, except through TR"*). The meter's low lead lands **on the same
  point as the load's return**: that is the card's own set-up (p4), so the meter does have a wire to the load's circuit.
  And they share more than the track: the divider and the load are fed by the same supply (harmless only because the
  stage's supply is ideal). What is true is that the meter is not measuring the load, and that the only *impedance* the
  two loops share is TR. Options: **(a)** Flow: *"The meter is not measuring the load. The only impedance they share is
  that piece of track."* (one word fewer; *impedance* is the next sentence's own word); Look for: *"the reading moving
  in time with a load it does not measure: all the two share is TR."* (**recommended**); (b) Flow: *"The meter measures
  the sensor, not the load. The only thing they share is that piece of track."*, Look for as in (a); (c) keep. The
  prediction's first option (*"Nothing: it is not connected to the load"*) is a wrong answer and may stay as it is.
- **A2 — accuracy. FAULT: *"every reading low by 20 mV, only while the load runs"*.** The drop is 19.96 mV (*about*),
  and D2·090's copy of this FAULT gives it in counts. Options: **(a)** *"readings low by about 20 mV (about 25 counts on
  our converter), only while the load runs; found by measuring ground to ground under load."* (**recommended**; 20 mV ÷
  0.806 mV = 24.8); (b) *"every reading low by about 20 mV, …"*; (c) keep.
- **A3 — accuracy. PLAN Status: *"ready (fixture from existing parts: supply-bench ×2, resistor-typical,
  resistor-power-25, mosfet-typical, trace-cu-0r5mm, dmm-bench)"*.** Since D3 the card's demonstration is the Animation
  scene, which is not built. And the named parts do not give the PLAN's numbers: with `supply-bench`'s 50 mΩ and
  `mosfet-typical`'s 45 mΩ the fixture reads about 0.971 V with a 29 mV step (§8; computed, not run), and
  `supply-bench`'s limit is 2 A. Options: **(a)** Status: *"needs Animation: scene library `ground-return` (asked of
  Benches by crossing) · the Electronics fixture deferred: with supply-bench and mosfet-typical it reads about 0.971 V ·
  the switching edges themselves need Electronics: pulse source and transient solve"* (**recommended**); (b) keep.
- **A4 — accuracy. PLAN SHOW: *"R1 90 kΩ"*, and *"1.000 V"*.** 90 kΩ is not an E-series value (E96 has 88.7 and
  90.9 kΩ; E192 89.8 and 90.9 kΩ); it is a decade-divider value that precision ranges stock. And 1.000 V to four digits
  needs 0.1 % parts: with 1 % resistors the tap is anywhere from 0.982 to 1.018 V, as much as the effect shown. Options:
  **(a)** keep 90 kΩ and 10 kΩ, drawn as 0.1 % precision resistors at their nominal values, the Parts card saying so
  (**recommended**; 90 kΩ at 0.1 % is a stocked catalogue value as thin-film chips, seen in stock at a distributor on 2026-12-22 in 0805 and 1206; **as an axial five-band part it was not found**, so §11's item 5 is a question for Benches: chips on the board, or an axial pair); (b) R1 as 68 kΩ + 22 kΩ in series (both E12, 90 kΩ exactly; one more part on the board and the schematic);
  (c) E96 values 90.9 kΩ over 10 kΩ (0.991 V: every number of cards 6 and 7 and of D2·090 moves; not recommended).
- **A5 — accuracy. Flow p4: *"one short piece of track, about 10 mΩ"*; PLAN: *"one 0.5 mm return trace TR, about
  10 mΩ"*, no length.** 10 mΩ is 10.2 mm of 0.5 mm track in 35 µm copper; a 2 mm track of that length is 2.5 mΩ. The
  number is stated, so the room's arithmetic is right, but *short* alone does not make 10 mΩ: *thin* does. Options:
  **(a)** the Flow stays; the stage states *"0.5 mm × 10.2 mm track, 35 µm copper"* beside TR and the PLAN gains the
  length: *"one 0.5 mm return trace TR, 10.2 mm long, about 10 mΩ"* (**recommended**); (b) also the Flow: *"one short,
  thin piece of track, about 10 mΩ"* (+1 word); (c) keep all.
- **A6 — accuracy. Statement: *"a lumped model shows exactly how"*, under the title *"switching noise"*.** The lumped
  resistance shows the steady part exactly. At the edges the track's inductance adds a spike that can be many times
  larger (≈ 0.34 V for 2 A in 50 ns, an estimate, §9), which this model does not show. Options: **(a)** keep the
  statement; the stage says *"Steady states only"* and the teacher tip and the Parts card name the edges
  (**recommended**); (b) statement: *"…and a lumped model shows how."*; (c) add a sentence on the edges to the Flow.

Proposals (each a question; the recommended option first):

- **P1 — the bench beside the schematic.** **(a)** the real bench at one scale (1 mm = 2 px: two supplies, the bench
  meter, the board, RL on its plate) with a ×10 magnifier on the track, linked to the IEC schematic of the accepted
  sketch (**recommended**, as `logic-io`: the switch, the meter and the track are seen as they are; both ends of the
  track are silkscreened *GND*); (b) the schematic alone, as the brief drew it.
- **P2 — what switches the gate.** The PLAN's *"V2 = 0 V → 10 V"* on a real bench supply is slow at switch-off (its
  output capacitor and bleed: τ = 4.84 s; M1 would spend seconds in its linear region at up to 5 W, and the reading
  would glide, not jump). **(a)** V2 stays at 10.00 V and a slide switch **S1** on the board takes the gate to V2 or to
  M1's source; the presenter throws S1 (**recommended**: the accepted sketch plus one switch; the Flow says only
  *"switched by a MOSFET"*); (b) no V2: S1 takes the gate to V1's +10 V or to the source (one instrument fewer; departs
  from the sketch); (c) V2's OUTPUT key as the control, the slow switch-off shown as it is (not recommended).
- **P3 — the meter.** **(a)** a new component, a bench multimeter with its input set to 10 GΩ, on its 1 V range, shown
  at 4½ digits: 1.0000 → 0.9800 (**recommended**: the PLAN's digits and one more, none that the ideal model cannot
  honour); (b) the same shown at its full 6½ digits (1.000 000 → 0.980 040: microvolts from a model of nominal parts);
  (c) D1·020's drawn 4½-digit bench meter, said to be 10 GΩ (that meter was shown reading 4 mV high, and bench meters of
  its class are 10 MΩ).
- **P4 — the model line on the stage** (D4 decided *"ideal supply and switch; meter 10 GΩ; track at room
  temperature"*). The supply's leads carry the 2 A as well, and half a metre of lead each way takes 3.4 mV more off the
  reading (§8). **(a)** *"Ideal supply, leads and switch; meter 10 GΩ; track at room temperature"* (**recommended**, one
  word); (b) the line as decided, the leads in the teacher tip.
- **P5 — the non-ideal cases of §9** (the switch, the supply and leads, the warm track, the edges, the load's
  inductance) in the Parts cards' words, Study only, never on the wall. **(a)** take (**recommended**); (b) none.
- **P6 — the teacher tip** (§7d). **(a)** take it (**recommended**); (b) another wording.
- **P7 — the FAULT's *"measuring ground to ground under load"***. It is D2·090 card 1's prediction and reveal. **(a)**
  locked on D2·030's cards; the Parts card says it in words; it opens at D2·090 card 1 (**recommended**); (b) offered in
  Explore after card 7.
- **P8 — the demo cues** name the wrong bench since D3: card 6 *"[[demo]] Electronics Bench — a switching load and the
  measurement circuit sharing one lumped impedance."*, card 7 *"[[demo]] The same circuit on the Electronics Bench, with
  the ground return drawn as a lumped resistance."* **(a)** *"[[demo]] Animation Bench — a switching load…"* and
  *"[[demo]] The same circuit on the Animation Bench, with the ground return drawn as a lumped resistance."*, one word
  for one, as D2·010's cues (**recommended**); (b) keep.
- **P9 — the activity's kind.** The PLAN's *circuit + predict* belongs to an Electronics `circuit` block. **(a)** on the
  Animation library it plays as a **poe** with the PLAN's question, options, answer and explain unchanged, the PLAN line
  reading *"poe (before the load switches)"* (**recommended**); (b) keep the PLAN's word and wait for the Electronics
  fixture for the activity.
- **P10 — the stand-in** (§13). **(a)** none (**recommended**); (b) the brief's schematic as a still.
- **Reported**: the card counts 3.8 min (1.6 on the bench); cards 6 and 7 together ≈ 4.8 min; the module ≈ 24 of 35 min.
  No overrun; nothing is cut.
- **Outside this module, for D2·090's unit**: its card 2 says the 0.5 mm track is *"rated for about 1.3 A at a 10 °C
  rise"* (the Electronics profile's figure); IPC-2221's external-layer formula gives **1.45 A** at 10 °C for 0.5 mm of
  35 µm copper (and ≈ 21 °C at 2 A). To be checked in that module's accuracy pass.

**Confirmed on 2026-12-22** (sources only; no product is named on any stage): the standard-level MOSFET's ≤ 44 mΩ at
10 V and 62 °C/W, and the logic-level one's ≤ 22 mΩ at 10 V (their datasheets); a 25 W aluminium-clad resistor of the
Arcol HS25 class: **25 W only on its standard heatsink, 535 cm² of 1 mm aluminium (about 231 mm square), 9 W with
none**, body about 51 × 28 × 15 mm, 1 % offered (its datasheet and a distributor's listing): RL's 19.92 W therefore
**needs a plate of about that size**, which at 1 mm = 2 px is about 460 px square, to be settled in Benches' brief
(P1); the bench meter's selectable 10 MΩ or > 10 GΩ input (a 6½-digit bench meter's datasheet); 90 kΩ at 0.1 % in
stock as thin-film chips. **Still not verified**: the meter's accuracy row, ±(0.0040 % of reading + 0.0007 % of
range) on the 1 V range (the 0.0040 % is the datasheet's headline one-year figure; the range term could not be read),
and 90 kΩ 0.1 % as an axial part. Whether the Electronics Bench's solve includes its supply's 50 mΩ: computed,
not run. The caller's 2.7 mΩ for the supply's regulation: not reproduced. No preview of this layout was rendered: the
accepted sketch stands as the picture until Benches' brief.

## 15. Acceptance: how we know it is built right

- The four steps of §4a play on the wall, the presenter's window and Study Mode in order, each arriving at its first
  frame and holding at its end, with the values of §8: meter 1.0000 · 0.9800 · 1.0000 · 0.9800; far end 0.00 · 19.96 ·
  0.00 · 19.96 mV; TR 1.996 A; RL 19.92 W; the tap 1.000 V at every step; the run log's two rows.
- Every value is computed by the one model from the `params` (memory `input-drives-every-output`): `rdsOn: 0.045`
  gives 1.978 A, 19.78 mV and 0.9802 V; `rMeter: 1e7` gives 0.9991 and 0.9791 V; `trackLength: 20.348` gives 20.00 mΩ
  and 39.84 mV (10 ÷ 5.02 × 0.02); `meter: ground-to-ground` reads 19.96 mV on the 100 mV range and
  `meter: differential` 1.0000 V with the load on and off (D2·090's states, present from the first build).
- The supply is `exsight.supply.sw3005` unchanged, twice; V1 in constant voltage at 10.00 V with its limit at 3.000 A,
  its amps row 1.996; both earth posts unlinked. The meter's glass shows what its range and digit setting show.
- The netlist of §3c read off a close render of the board's silkscreen, lead by lead, before any still is sent.
- Every part at the one scale (the supply 220 × 352 px, the board 200 × 120 px); the track 0.5 mm × 10.2 mm in the ×10
  magnifier (10 × 203 px); the schematic labelled *not to scale*. No product name, logo or part number on the stage.
- IEC symbols by default; EN | FR swaps every word of §3c without a reload, numbers and silkscreen unchanged.
- B1 one change per press; B2 only S1, the digits, the chips, the arrow and the loops change; B3 s0 still and labelled,
  load off; B4 four stills and the log; B5 each `say` on the strip and read in Scope; B6 the travelling cue at s1; B7
  one mover at a time; B8 nothing flashes; B9 the prediction over s0, the reveal at s1; B10 the explain; B11 Explore
  after s3; B12 the wall's S1 not operable; B13 no Flow on the stage; B14 values beside their elements; B15 the
  measurement and the load met before anything switches; B16 every state readable as numbers; B17 the log keeps both
  states; B20 the next step and the tip on the strip.
- A6: the labels of §8 on the stage or its legend card, D4's line among them.
- C2 legible from the back row at 1920 × 1080 and 1024 × 768, both languages; C3 every step whole under reduced
  motion; C4 greyscale and the three colour-vision simulations; C5 → ← R and Tab/Space for S1; C6 walked at 320, 768,
  1200, 1440, 1920; C7 < 100 ms from a press to the first frame on the lecture laptop; C8 the print form.
- E1–E6 for the built library; the six gates reported by the Benches lane with the library and its stills (EN and FR).
- **Six gates (this spec)**: (1) realism: a real bench at one stated scale, the course's one supply, a board whose two
  ends of the track are both printed *GND*, a load on the plate its rating needs, a gate switched the way a gate can be
  switched; nothing branded ✓ (the layout is described, not yet rendered; five parts are still to be modelled); (2)
  science: Ohm's and Kirchhoff's laws; the gate's reference, the floating outputs and the supply's limit checked; the
  model stated on the stage as the owner decided, with what it leaves out sized ✓; (3) maths: every number recomputed in
  Node to the digits shown (1.9960 A, 19.96 mV, 0.980039 V → 0.9800, 19.92 W, 24.8 counts, 1241 and 1216), the meter's
  rounding stated ✓; (4) visualization: three values watched at one throw of the switch (the tap steady, the far end
  lifting, the meter stepping), then the two loops with their one shared stretch ✓; (5) consistency: one library and one
  palette for cards 6 and 7 and D2·090, whose numbers agree to the digit; the PLAN's Electronics wording named and
  kept; six findings in the owner's text raised as accuracy, none edited ✓; (6) design: the crowded places named with
  their checks (§10), French drafted for every label, every value ≤ 4 significant figures ✓. **Spec-ready (2026-12-22)**: A1–A6 and P1–P10 are decided and applied.
