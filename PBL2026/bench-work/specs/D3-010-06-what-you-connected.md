# D3-010-06: An ideal simulation has no parasitics until you put them there

```yaml
id: D3-010-06-what-you-connected
card: "An ideal simulation has no parasitics until you put them there"
module: notes/Day03/010-parasitics/en.md
bench: Draw
library: "probe-parasitics (Draw, `circuit-ideas` 0.1.0, exists; changes asked)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per state (`p6`)"
optional_benches: []
real_thing: "the two connections of this module: a ×10 probe and a plain cable, on a node behind its own resistance"
minutes: 4.0
card_minutes: 4.0
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F11, D1–D5)
learner_action: checkpoint
predictions: []
seeds: [S70]
key_variable: "what is connected to the node"
time_scale: "none (steady states)"
steps: 6
```

The approved picture is this card's sketch (`p6`) on `bench-work/previews/u028-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> All of it is the same story: parasitic C and L that an ideal simulation does not contain until you
> put them there. The model shows what you measure only when it contains what you connected.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — the wire-as-RLC drawing from the second card, completed, in two states. With the ×10 probe: C_comp
>          against the cable and input C (corner or spike), the 9 MΩ and 1 MΩ (where the flat top settles) and the
>          ground-lead L (ringing). With a plain cable: its C on the node (slow edge). Each tagged with what it did. Drive: one tag per item as the room reads its list back.
>          Status: Draw's `probe-parasitics` exists; needs its trimmer in the tip and a plain-cable state
> ASK      checkpoint (after the statement) — "List the parasitic elements you added to your ideal model, and what
>          each one did to the waveform."
>          items: the probe's 9 MΩ and 1 MΩ → where the flat top settles | C_comp against the instrument's C → edge
>                 shape, rounded or spiked | a plain cable's C against the node's source resistance → slower edge, t_r ≈ 2.2·R_s·C | ground-lead L with the tip C → ringing, lower and
>                 longer as the loop grows | the probe on the ADC pin → a different code at that pin
>          depth: understand    practice: developing models
> HARVEST  S70 — "Here is the list you made at the start. Capacitance, inductance, resistance — each one now has a
>          waveform beside it, and none of them was in the circuit until we connected to it."

- **Insight**: Every distortion of this module has a part that caused it, and none of those parts was in the circuit until something was connected.
- **Kind of knowledge**: *a picture built up*.
- **Why this bench, and why not a still**: the tags arrive one by one as the room reads its own list back.
- **Key variable**: what is connected.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.52 | 198 words ÷ 130 wpm |
| the checkpoint: write the list, read it back | 2.00 | estimate, from the brief's module estimate |
| the drawing completed, tag by tag | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **4.0 / 4.0** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,433 words, 11.0 min; the six cards come to **26.0 min**, about 2 min more with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**One drawing, two states**, IEC 60617, from `probe-parasitics`.

| State | Part | Tag |
|---|---|---|
| `x10` | the tip’s 9 MΩ and the input’s 1 MΩ | where the flat top settles |
| `x10` | C_comp (10 pF, across the 9 MΩ, adjustable) against cable and input (90 pF) | rounded or spiked edge |
| `x10` | the ground lead’s L, with about 10 pF at the tip | rings: lower and longer as the loop grows |
| `cable` | the cable’s C (100 pF) against the node’s own resistance | slower edge, 2.2 × R × C |

In both, a node behind its source resistance, the instrument’s input, the ground lead. FR: *où le palier se stabilise ; front arrondi ou pointu ; oscille : plus bas et plus longtemps quand la boucle grandit ; front plus lent.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p3 `[[ask]]`, p4 `[[pause]]` | The connection, with no tags · Le branchement, sans étiquettes | state `x10`, untagged |
| s1 | p2 `[[demo]]`; p5 *"The probe’s resistors…"* | The resistors: where the flat top settles · Les résistances : où le palier se stabilise | tag 1 |
| s2 | p5 *"The compensation capacitor…"* | C_comp: the shape of the edge · C_comp : la forme du front | tag 2 |
| s3 | p5 *"The plain cable’s capacitance…"* | A plain cable: how fast it can rise · Un câble ordinaire : la vitesse de montée | state `cable`, its tag |
| s4 | p5 *"The ground-lead inductance…"* | The ground lead: it rang · Le fil de masse : il a oscillé | state `x10`, tags 1 to 3 |
| s5 | p5 *"at the ADC pin…"*, p6, p7 | The model needs what you connected · Le modèle a besoin de ce que vous avez branché | as s4 |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | the tag writes itself | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | the tag writes itself | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | the ×10 parts leave, the cable’s stay, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | the ×10 parts return, the tag writes itself | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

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
- **Locked**: nothing beyond §7a.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | none | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s0; the tags are its answers, one per item. The fourth item, the ADC pin, is spoken: its table is on card 4.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Hold the tags until the room has read its own list. The Flow’s cue for the drawing comes before the question: show it untagged there.*
  - FR: *Gardez les étiquettes jusqu’à ce que la salle ait lu sa propre liste. Dans le texte, le dessin est annoncé avant la question : montrez-le alors sans étiquettes.*
- **7e. Explore** (B11): none

## 8. Faithfulness (the quality bar)

The values are cards 3, 4 and 5’s: 9 MΩ, 1 MΩ, 10 pF, 90 pF, 100 pF ✓; 10 pF in series with 90 pF is 9 pF, *about ten* ✓.

**Sources**: Tektronix, *ABCs of Probes* (read 2026-12-23): tip capacitance 13 pF for a ×10 probe and 100 pF for a ×1 (Table 4.1), compensation at the head or at the scope end (Fig. 1.10), the ringing example and *connect probe ground leads to earth ground only*. Teledyne LeCroy, *Passive Probe Ground Lead Effects* (read 2026-12-23): 20 nH per inch, 10 to 20 nH for a ground spring, about 200 nH for a long lead. RG-58, 101 pF/m: Huber+Suhner, **read as a search extract only** (the download failed). The 90 pF, 20 Ω and 10 pF are example values of ours.

- [x] **Simplification, and what the room is told**: Lumped parts; the dashed capacitances are not placed components.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U028's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F11 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN.*

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers and units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `probe-parasitics`, with the four changes of §12 | `.benchdrawing` | the Benches lane | **made**; changes asked by crossing 2885 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: the drawing and its stops (`node`, `tip`, `cable`, `input`, `lead`, `shape`, `slow`, `ring`). **Asked**: (1) the trimmer in the tip, across the resistor, not at the input (owner, F6); (2) a tag for the two resistors (F9); (3) *slow edges* on a plain cable, in a second state, not on the ×10 probe (F2); (4) the values of §3.

## 13. Stand-in for the lecture

The brief page's drawing as a still per state (`p6`). It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- No tag shows before the checkpoint is answered.
- *Slower edge* never stands on the ×10 state.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
