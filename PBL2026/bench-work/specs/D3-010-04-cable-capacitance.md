# D3-010-04: Cable capacitance loads the node

```yaml
id: D3-010-04-cable-capacitance
card: "Cable capacitance loads the node"
module: notes/Day03/010-parasitics/en.md
bench: Maths (Graph)
library: "cable-edge (Maths work, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p4`), live there with its two sliders; cover its table until the last paragraph"
optional_benches: [Electronics]
real_thing: "an edge at a resistive node with a metre of RG-58, or a ×10 probe, hung on it; then the course’s ADC pin"
minutes: 5.4
card_minutes: 5.4
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F11, D1–D5)
learner_action: poe
predictions: [s1]
seeds: []
key_variable: "the node’s source resistance"
time_scale: "slowed; the time axis is labelled and changes with the case"
steps: 7
```

The approved picture is this card's sketch (`p4`) on `bench-work/previews/u028-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> A plain cable's capacitance hangs on the node you measure. It loads that node and slows genuine edges, so a
> fast edge in the circuit arrives slower at the instrument.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — a genuine 0 → 1 edge at a node of source resistance R_s, before and after the cable's capacitance
>          hangs on it: v = 1 − exp(−t/(R_s·C)), the ideal step dashed; R_s (100 Ω → 100 kΩ, default 10 kΩ) and
>          C (0 → 300 pF, default 100 pF, about a metre of plain coax; 9 pF for a ×10 probe) as sliders; markers at
>          10 % and 90 %. Beside it, a small table of codes for the ADC pin, at the last paragraph.
>          Drive: C = 0 (the ideal edge), then C = 100 pF; then R_s from 100 Ω to 10 kΩ to 100 kΩ.
>          Look for: t_r = 2.2·R_s·C — 22 ns behind a 100 Ω driver, 2.2 µs behind a 10 kΩ divider, 22 µs behind
>          100 kΩ. The same cable is harmless on a stiff node and dominant on a high-impedance one: Day 1's loading,
>          now with time in it. A ×10 probe leaves 9 pF on the node: 0.20 µs behind 10 kΩ. Then the ADC-pin case,
>          in the table: Day 1's 100 k divider, two channels in turn, the other at 0 V, a 1 µs window: code 1759 with
>          nothing on the pin, 1659 with a ×10 probe (9 pF, 10 MΩ), 2047 fully settled. The probe's R loads the
>          divider, and its C shares its charge with the sampling capacitor and has to be refilled.
>          Status: needs Maths Bench: the graph `cable-edge` and its table. Ideal on-circuit version → needs Electronics: step/square source, a scope with a time
>                  trace, cable capacitance on a net class or a probe-cable C parameter; the ADC-pin case also needs
>                  the switch and sampling capacitor of the Day 1 · 070 ADC input.
> ASK      poe (after the statement) — "I am going to add the cable's capacitance to this node. What happens to the
>          genuine edge?"
>          options: nothing — the cable only carries it | it arrives slower | it arrives faster, with overshoot |
>                   it arrives later, with the same shape      answer: it arrives slower
>          reveal: raise C from 0 to 100 pF on the graph; then raise R_s and watch the edge stretch further
>          explain: the cable's capacitance has to be charged through the node's own source resistance, so the edge
>                   takes a time set by their product, about 2.2·R_s·C from 10 % to 90 %.
>          depth: understand    practice: developing models
> FAULT    "the code moves when the probe touches the ADC pin" — the probe loads a high-impedance divider and shares
>          its charge with the sampling capacitor (Day 1 · 070): 1759 becomes 1659, and neither is the settled 2047.

- **Insight**: The same cable costs 22 ns or 22 µs: the node’s own resistance decides, and a probe on an ADC pin changes the code it was put there to check.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the same capacitance is moved from a stiff node to a weak one and the edge visibly stretches.
- **Key variable**: the node’s source resistance.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.44 | 317 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 1.50 | estimate, from the brief's module estimate |
| the edge at four settings, then the table | 1.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.4 / 5.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,433 words, 11.0 min; the six cards come to **26.0 min**, about 2 min more with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**The graph** `cable-edge`: *v = 1 − exp(−t/(R·C))*, the ideal edge dashed, marks at 10 % and 90 %, *t_r = 2.2·R·C* as one large value. Sliders **side by side**: *Source resistance (R)* 100 Ω to 100 kΩ (logarithmic), 10 kΩ; *Connection capacitance (C)* 0 to 300 pF, 100. The time axis takes the scale of the case and says so.

| R | plain cable, 100 pF | ×10 probe, 9 pF |
|---|---|---|
| 100 Ω | 22 ns | 2.0 ns |
| 10 kΩ | 2.2 µs | 0.20 µs |
| 100 kΩ | 22 µs | 2.0 µs |

**The table**, at s6 only: *On the ADC pin: Day 1’s 100 k divider. Two channels in turn, the other at 0 V; 1 µs window.*

| On the pin | Code |
|---|---|
| nothing | 1759 |
| ×10 probe: 9 pF, 10 MΩ | 1659 |
| fully settled | 2047 |

FR: *résistance de la source, capacité du branchement, câble ordinaire, sonde ×10, rien sur la broche, entièrement établi.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2 `[[demo]]` | A genuine edge, nothing connected · Un vrai front, rien de branché | R = 10 kΩ, C = 0; the ideal edge |
| s1 | p3 `[[ask]]`, p4 `[[pause]]` | Add the cable: what happens to the edge? · On ajoute le câble : que devient le front ? | as s0; the sliders locked |
| s2 | p5, p6 `[[demo]]`, p7 `[[reveal]]` | It arrives slower: 2.2 µs · Il arrive plus lentement : 2.2 µs | C 0 → 100 pF; 10 %, 90 %; 2.2 µs |
| s3 | p8 *"Behind 100 Ω…"* | Stiff node: 22 ns · Nœud raide : 22 ns | R = 100 Ω |
| s4 | p8 *"Behind 100 kΩ…"* | Weak node: 22 µs · Nœud faible : 22 µs | R = 100 kΩ |
| s5 | p1’s last sentence, recalled | A ×10 probe keeps the cable off: 0.20 µs · Une sonde ×10 tient le câble à l’écart : 0.20 µs | R = 10 kΩ, C = 9 pF |
| s6 | p9 | On the ADC pin the code moves: 1759 → 1659 · Sur la broche du CAN le code bouge : 1759 → 1659 | the table |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | C runs 0 → 100 pF, 1.5 s, the axis fixed at 5 µs | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the axis changes scale, then the edge draws, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the axis changes scale, then the edge draws, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | C runs 100 → 9 pF, 1 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s6 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; Symbols IEC \| US (IEC) where a circuit is drawn; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: the sliders, until the prediction is in (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | t_r | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s1; s2 is its reveal, s3 and s4 its second half (*"then raise R_s"*).
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the reveal; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *This is Day 1’s sampling capacitor again. The probe’s 10 MΩ costs about 10 counts; the rest is its 9 pF, which gives charge to the sampling capacitor and is then refilled through 50 kΩ. A ×1 probe gives about 1705 at the same speed, and about 1803 if the pin is read once a millisecond: direction depends on capacitance and speed, but none of these is right. A real cable also delays the edge, about 5 ns a metre.*
  - FR: *C’est encore le condensateur d’échantillonnage du premier jour. Les 10 MΩ de la sonde coûtent environ 10 pas ; le reste vient de ses 9 pF, qui cèdent de la charge au condensateur d’échantillonnage puis se rechargent à travers 50 kΩ. Une sonde ×1 donne environ 1705 à la même cadence, et environ 1803 si la broche est lue une fois par milliseconde : le sens dépend de la capacité et de la cadence, mais aucune de ces valeurs n’est juste. Un vrai câble retarde aussi le front, d’environ 5 ns par mètre.*
- **7e. Explore** (B11): both sliders, after s6.

## 8. Faithfulness (the quality bar)

ln 9 = 2.197: ×10 kΩ × 100 pF = **2.20 µs**; 22.0 ns; 22.0 µs; with 9 pF, 0.198 µs ✓.
**The codes** (`course-accuracy.md` §3: R_on 1 kΩ, C_s 10 pF from 0 V, 1 µs window, 1 µs conversion, truncating): 1.65 V behind 50 kΩ. Nothing on the pin: 2048 × (1 − e^(−1/0.51)) = 1759.7 → **1759** ✓ (D1·070’s *about 1760*). With the probe: the divider, 9 pF ∥ 10 MΩ and the sampling capacitor stepped to a steady state, two channels at 2 µs each (3 µs between this pin’s windows): 1659.4 → **1659**, the same at two time steps; back to back on the pin with 1 µs of rest, 1652. 10 MΩ alone, settled: 2037.

**Sources**: Tektronix, *ABCs of Probes* (read 2026-12-23): tip capacitance 13 pF for a ×10 probe and 100 pF for a ×1 (Table 4.1), compensation at the head or at the scope end (Fig. 1.10), the ringing example and *connect probe ground leads to earth ground only*. Teledyne LeCroy, *Passive Probe Ground Lead Effects* (read 2026-12-23): 20 nH per inch, 10 to 20 nH for a ground spring, about 200 nH for a long lead. RG-58, 101 pF/m: Huber+Suhner, **read as a search extract only** (the download failed). The 90 pF, 20 Ω and 10 pF are example values of ours.

- [x] **Simplification, and what the room is told**: The cable is one capacitor (true while the edge is long against 5 ns per metre; the 100 Ω case, 22 ns, is near that limit). The instrument’s own input adds some picofarads more to a plain cable.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U028's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F11 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

The PLAN’s FAULT (verbatim in §1) is s6: found by reading the code with the probe on and off.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step, and of the step that asks.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `cable-edge`: the edge, the marks, two sliders, the table at s6 | a Maths work | the Benches lane, from §3 | asked by crossing 2886 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Used here, being built** (Benches’ MTH19c): the readout of an expression; words on a point. **Asked**: a time axis whose scale is set per step; a small authored table that arrives at one step.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p4`), live there with its two sliders; cover its table until the last paragraph. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open. One phrase is kept and noted: the Flow says our divider feeds a capacitor it *"can barely charge in time"*; at 50 kΩ the capacitor gets 86 % of the way, so *barely* must be heard as *hardly*.

## 15. Acceptance: how we know it is built right

- No slower edge and no code shows before s2 and s6.
- The table reads 1759, 1659 and 2047, and says what the other channel holds.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
