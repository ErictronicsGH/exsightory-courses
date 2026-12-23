# D3-010-01: Every connection is a circuit you added

```yaml
id: D3-010-01-what-you-added
card: "Every connection is a circuit you added"
module: notes/Day03/010-parasitics/en.md
bench: Figure
library: "two-sweeps (Figure drawing, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still (`p1`)"
optional_benches: []
real_thing: "a 1 kHz square wave through one badly adjusted ×10 probe with a 15 cm ground lead, as a scope draws it at two sweeps"
minutes: 3.7
card_minutes: 3.7
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F11, D1–D5)
learner_action: poll
predictions: []
seeds: [S70]
key_variable: "none (a picture to question)"
time_scale: "none (two still captures)"
steps: 4
```

The approved picture is this card's sketch (`p1`) on `bench-work/previews/u028-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Every measurement connection — the probe, the cable, the leads — is a circuit you have added to the
> one you are measuring, and it acts on the signal.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Figure — two scope pictures of the same 1 kHz square wave: a slow sweep (100 µs/div) with a rounded leading
>          corner, and one edge magnified (10 ns/div) with a spike and a few cycles of ringing; nothing labelled but
>          the sweeps and "simulated". Drive: put them up during the cold open; spotlight the corner, then
>          the ringing; leave them on while the room's answers are sorted.
>          Look for: the motivates question made visible — is that shape in the circuit, or did we bring it?
>          Status: needs Figure: `two-sweeps`, computed from the models of the third and fifth cards (r = 0.5, 15 cm
>                  ground lead); a real capture can replace it later
> ASK      poll (after the statement) — "When you clip a probe onto a node, what have you added to the circuit?"
>          options: nothing that matters | a resistance | a capacitance | an inductance | a small circuit of all three
>          reveal: none; the answers are sorted live into "resistance", "capacitance" and "inductance" and stay on
>                  the wall for the module
>          depth: understand    practice: asking questions
> SEED     plants S70 — "Keep this list. By the end of this module every word on it will have a waveform next to it."

- **Insight**: The same edge looks wrong in two ways at two time scales, and the picture alone does not say whether the circuit or the connection did it.
- **Kind of knowledge**: *a contrast between two states* (one wave at two sweeps).
- **Why this bench, and why not a still**: a still is what the card needs: the room questions a picture. Only the spotlight moves.
- **Key variable**: none; the room is asked about the shape.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.65 | 215 words ÷ 130 wpm |
| the poll: answer, sort into three columns | 1.50 | estimate, from the brief's module estimate |
| the two pictures, spotlight on each | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **3.7 / 3.7** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 1,433 words, 11.0 min; the six cards come to **26.0 min**, about 2 min more with the changes of bench: inside the budget. Reported, not trimmed.

## 3. The scene: what is on the bench

**One SVG, two scope screens side by side**, unbranded, 10 × 6 divisions, the trace one colour. Both show the **same** wave through the **same** probe.

| Screen | Sweep | What it shows |
|---|---|---|
| `slow` | 100 µs/div | a 1 kHz square wave (500 µs high), the leading corner rounded: the edge jumps to 5.5 % of the settled level (scale −1 to +1), then climbs with τ = 85.5 µs |
| `edge` | 10 ns/div | the same edge magnified: it overshoots its own jump by 77 %, then rings at 130 MHz and fades in about 45 ns |

A dashed frame on `slow` marks where `edge` was taken; its width is **not** to scale (100 ns is a thousandth of a division) and carries the words *magnified at the right*. **On the stage**: *Simulated* · *Simulé*.
FR: *balayage lent, un front agrandi, 100 µs par division, 10 ns par division, agrandi à droite.* **Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2 `[[demo]]` | Two pictures of the same square wave · Deux images du même signal carré | both screens; the sweeps; *Simulated*; nothing else named |
| s1 | p2 *"On the slow sweep, a rounded corner"* | Slow sweep: a rounded corner · Balayage lent : un coin arrondi | spotlight on the corner |
| s2 | p2 *"Zoom in on one edge…"* | One edge, magnified: a spike and ringing · Un front agrandi : une pointe et des oscillations | spotlight on the ringing |
| s3 | p3 to p7 (held) | Is that the circuit, or did we bring it? · Est-ce le circuit, ou l’avons-nous apporté ? | both screens, no spotlight; they stay while the answers are sorted |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none, a spotlight | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | none, a spotlight | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |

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
| Steps | yes | the step's title | the 4 steps of §4a |
| The picture | yes | none: the figure names no value | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at s3, over the held pictures. No answer is revealed: the room’s words are sorted into three columns and stay on the wall for the module.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *The two screens are one wave: the corner lasts about 90 µs, a cycle of ringing about 8 ns, so no single sweep shows both. If someone asks which is the probe’s doing: both, and cards 3 and 5 show how.*
  - FR: *Les deux écrans montrent un seul signal : le coin dure environ 90 µs, une oscillation environ 8 ns ; aucun balayage ne montre les deux. Si l’on demande ce qui vient de la sonde : les deux, et les cartes 3 et 5 montrent comment.*
- **7e. Explore** (B11): none

## 8. Faithfulness (the quality bar)

From card 3’s model at r = 0.5 (C_comp 5 pF, 90 pF): a = 10r/(r + 9) = 0.526; the edge lands at 1 + 2(a − 1)/(1 + exp(−T/2τ)) = **0.055**, τ = 0.9 MΩ × 95 pF = **85.5 µs** ✓. From card 5’s at 150 nH, 10 pF, 20 Ω: **129.5 MHz**, first overshoot exp(−πζ/√(1−ζ²)) = **77 %**, envelope to 5 % in 3 × 2L/R = **45 ns** ✓. The ringing rides on the edge’s own jump (from −1 to 0.055).

**Sources**: Tektronix, *ABCs of Probes* (read 2026-12-23): tip capacitance 13 pF for a ×10 probe and 100 pF for a ×1 (Table 4.1), compensation at the head or at the scope end (Fig. 1.10), the ringing example and *connect probe ground leads to earth ground only*. Teledyne LeCroy, *Passive Probe Ground Lead Effects* (read 2026-12-23): 20 nH per inch, 10 to 20 nH for a ground spring, about 200 nH for a long lead. RG-58, 101 pF/m: Huber+Suhner, **read as a search extract only** (the download failed). The 90 pF, 20 Ω and 10 pF are example values of ours.

- [x] **Simplification, and what the room is told**: Simulated, and it says so. The two models are put end to end; the scope’s own bandwidth is taken as ideal (a 100 MHz scope would show much less of the ringing: Tektronix primer, p. 38).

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
| `two-sweeps`: two screens, a spotlight on each | SVG with a tour | the Benches lane, from §3 | asked by crossing 2887 |
| A real capture of the same two sweeps | PNG | the owner, if wanted | optional; it would replace the drawing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**, as far as this project can tell: an SVG with named parts, spotlight, tour. **New here**: the drawing.

## 13. Stand-in for the lecture

The brief page's drawing as a still (`p1`). It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- Neither screen names a cause (probe, cable, lead) at any step.
- The word *Simulated* is on the stage in every still.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
