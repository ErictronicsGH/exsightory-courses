# D2-060-01: Build the chain ideal

```yaml
id: D2-060-01-build-the-chain
card: "Build the chain ideal"
module: notes/Day02/060-dc-lab/en.md
bench: Animation
library: "dc-chain (a 2D scene library), played by this card's sequence"
dimensions: 2D
stand_in: "the brief page's drawing as a still per stage (`draw1`)"
optional_benches: []
real_thing: "a low-side 10 mΩ shunt, an in-amp at G = 100 and the 12-bit converter of a microcontroller, on a bench"
minutes: 4.1
card_minutes: 4.1
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F11, D1–D4)
learner_action: "checkpoint"
predictions: []
seeds: []
key_variable: "how much of the chain is in place"
time_scale: "none (steady states, one per step)"
steps: 7
```

The approved picture is this card's sketch (`draw1`) on `bench-work/previews/u024-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> Participants build the full shunt → in-amp → ADC chain, with the shunt as its sensor, on the Animation Bench and
> run it ideal. That reading is the baseline every later change is measured against.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Animation Bench — the lab chain, built stage by stage as the Flow names it: supply and load set to
>          exactly 1.000 A (a calibrated bench ammeter gives the conventional true value), shunt R_S 10 mΩ with Kelvin sense leads (as in
>          `four-wire-sensing`), an in-amp with G = 100, a 5.6 kΩ series resistor at the pin (no
>          capacitor there), and a 12-bit ADC inside the
>          microcontroller with a 3.300 V reference, whose code is the reading; everything ideal. Firmware (Coding Bench `dc-lab`): I = code × 3.3 / (4096 × 100 ×
>          0.010) = code × 0.806 mA. Drive: build, run. Look for: code 1241, 0.9998 A: even ideal, 0.02 % low,
>          which is quantization.
>          Status: needs Animation Bench: scene `dc-chain` · needs Coding Bench: `dc-lab`
> ASK      checkpoint (after the build) — "Record row 0."
>          items: chain built | code recorded (1241) | current recorded (0.9998 A) | the budget method from D1·020 on the
>                 desk
>          depth: use    practice: planning investigations

- **Insight**: even with every part ideal the reading is 0.02 % low, because the converter keeps whole steps: every later row is measured against this one.
- **Kind of knowledge**: *a picture built up*, ending in one measurement.
- **Why this bench, and why not a still**: the room builds the chain in the order the signal takes, and sees one quantity change form four times: amps, millivolts, volts, code.
- **Key variable**: how much of the chain is in place.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 1.60 | 208 words ÷ 130 wpm |
| the guided build: five stages, the room's own drawing or bench kept in step | 2.00 | estimate, from the brief's module estimate |
| writing row 0 | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.1 / 4.1** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 25`): the Flow is 1,092 words, 8.4 min; the five cards come to **19.8 min**, about 3 min more with the changes of bench
(the brief's estimate): inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**The scene `dc-chain`, used by cards 1 and 2.** One low-side current-measuring chain, drawn as its IEC 60617 schematic beside the real parts at one stated scale. The
circuit is general; the values, the words, the order and the table are the course's. Every value on the stage is computed from the parts, never typed.

| Part (id) | What it is, ideal | What can go wrong (`params`) |
|---|---|---|
| `supply` | the course's programmable bench supply, **in constant current**, voltage limit 5 V. Its own current setting makes 0, 1.000 or 2.000 A | none: constant current is why rows 1 and 2 do not change the current they are measuring |
| `load` | 2 Ω, 25 W, aluminium-clad on its plate (2 W at 1 A, 8 W at 2 A) | none |
| `ammeter` | in the loop, *1.000 A*, named *conventional true value* | none |
| `shunt` | R_S 10.0 mΩ, four-terminal, low side: one end at circuit ground | tolerance: 10.1 mΩ |
| `sense` | the two sense leads on the shunt's Kelvin pads | the upper lead moved outwards, across 0.1 mΩ of the current's own copper |
| `in-amp` | G = 100, ideal; its input range includes 0 V | input offset +100 µV |
| `series-r` | 5.6 kΩ between the in-amp and the pin. **No capacitor at the pin** | none |
| `mcu` | the converter inside the microcontroller: MUX, switch R_on 1 kΩ, C_s 10 pF, 12 bits, truncating; channel A at 0 V converted just before ours, every time | window 1 µs → 0.35 µs |
| `v-ref` | 3.300 V | 3.267 V |
| `firmware` | *code × 0.806 mA*: code × 3.3 / (4096 × 100 × 0.010) | none here |

**Why there is no capacitor at the pin**: a real input filter's capacitor would hand C_s its charge at once and row 4 would show nothing. The 5.6 kΩ is a series resistor only.
**Model line on the stage**: *Steady current; in-amp ideal but for its offset, its output reaching down to 10 mV; no noise.* · *Courant constant ; ampli d'instrumentation idéal sauf son
décalage, sa sortie descendant jusqu'à 10 mV ; pas de bruit.*
**Values beside their element**: the shunt's voltage in mV (two decimals), the in-amp's output in V (three), the capacitor's held voltage (four), the code, the reading in A (four).
**Words** (FR): *supply · alimentation; load · charge; shunt · shunt; sense leads · fils de mesure; series resistor · résistance série; window · fenêtre d'acquisition; code · code; reading ·
lecture; conventional true value · valeur conventionnellement vraie.* **Colour**: neutral ink; the sense pair teal; a fault rose **and** numbered. Current is an arrow with its value; no moving charge.
**Framing**: whole; then the stage being named.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1 *"Since yesterday at noon…"* | The path so far, now as one circuit · Le chemin parcouru, en un seul circuit | the current loop only, nothing measured |
| s1 | p3 *"A load draws 1.000 A…"* | 1.000 A in the loop, by a calibrated ammeter · 1.000 A dans la boucle, selon un ampèremètre étalonné | 1.000 A |
| s2 | p3 *"The current flows through a 10 mΩ shunt…"* | The shunt turns 1 A into 10 mV · Le shunt transforme 1 A en 10 mV | 10.00 mV |
| s3 | p3 *"An in-amp with a gain of 100…"* | A gain of 100: 1.000 V · Un gain de 100 : 1.000 V | 1.000 V |
| s4 | p3 *"A 12-bit converter…"* | Converter and firmware: about 0.806 mA for each count · Convertisseur et micrologiciel : environ 0.806 mA par pas | 3.300 V; *code × 0.806 mA*; the code still blank |
| s5 | p4 `[[ask]]`, `[[pause]]` | Run it: row 0 · On lance : ligne 0 | 1241; 0.9998 A |
| s6 | p6 *"Code 1241, 0.9998 A…"* | 1.000 V falls between two codes, and the converter keeps the lower one · 1.000 V tombe entre deux codes, et le convertisseur garde le plus bas | 1241.2 → 1241; −0.02 % |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the ammeter settles, 0.6 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the shunt and its sense pair draw in, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the in-amp draws in, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | resistor, converter, reference, firmware, 1.2 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the code, then the reading | 2 | a chain: code first, then amps | hold | lands whole | s5 |
| s6 | an enlarged strip of codes 1241 and 1242 opens; held | 1 | the point sits 0.2 of the way up the step; words beside it | hold | lands whole | s6 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's transport (Previous, Play, Replay, Reset, Next, Speed, Autoplay); Symbols IEC \| US (IEC); EN \| FR (hidden when hosted); the hardware's own controls (§3) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the library's `params`, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the reading, 0.9998 A | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s5: chain built, code, current, budget method. s5 and s6 close it.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect "why not 1.0000?" Even an ideal converter keeps the lower code. On a real bench the in-amp also needs a small negative supply, or its output cannot get down to 10 mV when the current is zero.*
  - FR: *Attendez « pourquoi pas 1.0000 ? » Même un convertisseur idéal garde le code inférieur. Sur un vrai montage, l'ampli demande aussi une petite alimentation négative, sinon sa sortie ne descend pas à 10 mV à courant nul.*
- **7e. Explore** (B11): none on this card; card 2's comes after its fifth row.

## 8. Faithfulness (the quality bar)

1.000 A × 10 mΩ = 10.00 mV; × 100 = 1.000 V; × 4096 / 3.300 = **1241.21 → 1241**; one count = 3.3 / (4096 × 100 × 0.010) = **0.80566 mA**; 1241 × 0.80566 mA = **0.99983 A**, −0.017 %
(*"0.02 % low"* ✓). Settling at 1 µs: (5.6 + 1) kΩ × 10 pF = 66 ns, 15.2 time constants, 0.26 millionths short: nothing at this scale ✓. Upper limit of the chain: 3.3 V is 3.30 A ✓.

- [x] Animation: the mechanism checked at every stop (Ohm's law, the gain, the converter); every value recomputed; simplifications labelled (§3).
- [x] Electronics: ratings respected (the load at 2 W of 25 W; the shunt at 10 mW; the in-amp's inputs at 0 and 10 mV).

**A1–A8**: A1 ✓ (recomputed above); A2 ✓ (the course's models: truncating converter, 3.3 V, 12 bits; R_on 1 kΩ, C_s 10 pF); A3 ✓; A4 ✓ (U024's cross-reference check);
A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F11 applied and re-checked 2026-12-22); A8 ✓.

## 9. Faults and non-ideal behaviour

None on this card. The one non-ideal thing left is the converter's own step.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): stages are told apart by symbol and name. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s6, with row 0 of the table.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `dc-chain`, the scene, and this card's sequence | an Animation Bench library | the Benches lane, from this section 3 | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists or asked already**: scene libraries with `params` and a sequence per card (505's shape); the shunt and its sides (493, B051); the four-terminal shunt and its leads (494, B052); the pin's switch, R_on and C_s, with a channel read before (505, B054, B055); the Symbols switch (B064).

**New here**: those parts joined in one chain, an in-amp with an offset, a reference that can drift, and a recording table beside the scene (card 2).

**Benches, 2026-12-23 (2803, 2865)**: `dc-chain` **0.1.0** is released and Animation Bench **0.39.0** carries it. Every setting §4a needs exists (`built`, `strip`); words are from 14 px on a 1920 stage, and it does not run on a phone (a tablet plays it). The stand-in stays until Studio and Scope have 0.39.0.

## 13. Stand-in for the lecture

The still of each stage from the brief page. It loses the build; every number is there.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- Row 0 reads 1241 and 0.9998 A, and no code shows before s5.
- No capacitor is drawn at the pin.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
