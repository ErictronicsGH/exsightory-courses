# D3-050-02: Real, reactive and apparent power

```yaml
id: D3-050-02-power-triangle
card: "Real, reactive and apparent power"
module: notes/Day03/050-power/en.md
bench: Draw, then Equation, then Coding
library: "power-triangle (Draw drawing, new); `power-triangle-worked` (Equation, new); then `power` (Coding, D3-050-06)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p2`), live there; the program's printed lines from §8 of D3-050-06"
optional_benches: []
real_thing: "the capstone's example load: 230 V, 4.2 A, power factor 0.86, lagging"
minutes: 6.6
card_minutes: 6.6
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F12, D1–D5)
learner_action: none
predictions: []
seeds: []
key_variable: "which part of the current is being multiplied"
time_scale: "none"
steps: 10
```

The approved picture is this card's sketch on `bench-work/previews/u032-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Real power is the average of the instantaneous power, in watts. Apparent power is V_RMS × I_RMS, in
> volt-amperes. Below unity power factor, real power is less than apparent power. Real, reactive and
> apparent power are derived together.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Draw — the voltage phasor (the turning phasor was Day 2's; nothing turns here); add a current
>          phasor lagging by φ; resolve it into I·cos φ along V and I·sin φ across it; scale both by V into P and Q,
>          and close the triangle with S. Drive: one step per quantity. Then Equation — S = √(P² + Q²), P = S·cos φ,
>          Q = S·sin φ, worked example 230 V, 4.2 A, PF 0.86: S = 966 VA, P = 831 W, Q = 493 var. Then the Coding
>          Bench power program: P as the mean of v_n·i_n, S from the two RMS values, on a resistive and an
>          inductive load.
>          Look for: P and Q come from the same current, split by the angle; the wiring has to carry the whole 4.2 A; in phase, 3.6 A would do the same work.
>          Status: needs Draw: `power-triangle` (new, six steps); needs Equation: `power-triangle-worked`; needs
>                  Coding Bench: power (accumulates v·i, v², i² over whole cycles; load selector)

- **Insight**: P and Q come from the same current, split by the angle; only the part along the voltage does work.
- **Kind of knowledge**: *a construction*.
- **Why this bench, and why not a still**: each side of the triangle is seen to be one part of the current times V; a finished triangle is a formula in disguise.
- **Key variable**: which part of the current is being multiplied.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 2.64 | 343 words ÷ 130 wpm |
| the construction, six stops | 2.00 | estimate, from the brief's module estimate |
| the worked example | 0.75 | estimate, from the brief's module estimate |
| the program on two loads | 1.25 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **6.6 / 6.6** | the picture stands for the whole card |

**Module check** (`targetMinutes: 45`): the Flow is 1,920 words, 14.8 min; the six cards come to **40.6 min**, about 3 min more with the moves between them: **about 44 of 45 min, little slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The drawing**, two halves, each to one scale.

- **Left, *the phasors***: V = 230 V along the axis (azure); I = 4.2 A, 30.7° below it, lagging (amber); its part along V, *I cos φ = 3.61 A* (teal); its part at right angles, *I sin φ = 2.14 A* (violet).
- **Right, *the same two parts, each times 230 V***: *P = 831 W* (teal), *Q = 493 var* (violet), the right angle marked, *S = 966 VA* (white) closing it. Lagging, so both triangles hang below the axis, and are similar.
- Nothing turns: the turning phasor was D2·070's. Same colours as there where it has them.

**The Equation** `power-triangle-worked`: S = √(P² + Q²), P = S·cos φ, Q = S·sin φ, with 230 V, 4.2 A, 0.86. Assumption shown: *sine waves only*.

**The program** of D3-050-06, *Sampling: simultaneous*, on the resistive load and then the inductive one.

FR: *les phaseurs, les deux mêmes parties multipliées par 230 V, puissance active (W), réactive (var), apparente (VA).*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 to p7 | Where does the rest of S go? · Où va le reste de S ? | the two formulas, P = (1/N) Σ v·i and S = V_RMS × I_RMS; no drawing yet |
| s1 | p8 `[[demo]]` | The voltage · La tension | the voltage phasor |
| s2 | p8 | The current, lagging by φ · Le courant, en retard de φ | the current phasor; φ = 30.7° |
| s3 | p9 | Split the current in two · Le courant en deux parties | 3.61 A along V, 2.14 A across it |
| s4 | p10 | The part along V does the work · La partie le long de V travaille | *P = 831 W*, on the right |
| s5 | p11 | The part across it comes and goes · L’autre partie va et vient | *Q = 493 var*, at right angles to P |
| s6 | p12 `[[demo]]`, p13 | Close the triangle · Fermer le triangle | *S = 966 VA*; *S² = P² + Q²* |
| s7 | p13 | The capstone’s example · L’exemple du projet final | the Equation: 966 VA, 831 W, 493 var |
| s8 | p14 `[[demo]]` | From the samples · À partir des échantillons | the program: resistive P 966 W, S 966 VA; inductive P **483 W**, S 966 VA |
| s9 | p15 | Sine waves only · Sinusoïdes seulement | the triangle again, tagged *sine waves only*; *P from samples, and S: any wave* |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | what is named draws in, 0.8 s, and lands whole; the program prints; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, pictures of several parts stacked; Back and Next at 44 px.
- **Locked**: nothing: the card asks no question.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 10 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: none in the PLAN.
- **7b. Prediction points on the bench**: none.
- **7c. After the reveal** (B10): in Study, done means s7 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *The drawing’s load is 0.86, the program’s inductive load is 0.50 (60°): say so when you change bench. The triangle fails for a distorted current: S² is then more than P² + Q².*
  - FR: *La charge du dessin est à 0,86, la charge inductive du programme à 0,50 (60°) : dites-le en changeant de banc. Pour un courant déformé, le triangle ne tient plus : S² dépasse alors P² + Q².*
- **7e. Explore** (B11): none on the drawing; the program's settings after s8.

## 8. Faithfulness (the quality bar)

230 × 4.2 = **966.0 VA**; × 0.86 = **830.8 W**; √(966² − 830.8²) = **492.9 var**; φ = arccos 0.86 = **30.7°**; 4.2 × 0.86 = 3.612 A; 4.2 × sin 30.7° = 2.143 A ✓. The Flow's *3.6 A in phase* is 3.612 A ✓. Program lines: D3-050-06 §8.

- [x] **Simplification, and what the room is told**: phasors for steady sine waves; the angle and lengths are to scale, V and I each on its own.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U032's brief. No open finding.

## 9. Faults and non-ideal behaviour

None in the PLAN.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the drawing `power-triangle`: six stops, two halves, two scales; the Equation work `power-triangle-worked` | Draw, then Equation, then Coding | the Benches lane, from §3 | asked by crossing 2908; the Equation by 2911 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**: arrows, tags, an arc for the angle. **Asked**: nothing that moves; a step list that holds a drawing, an equation and a program (else three blocks).

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p2`), live there; the program's printed lines from §8 of D3-050-06. English only.

## 14. Findings for the owner

None open. F6 (energy by quarters), F7 (4.2 A), F8 (bias off, whole cycles) applied; D2: stepped, nothing turns.

## 15. Acceptance: how we know it is built right

- P is parallel to V and Q at right angles to it, both to one scale.
- No side of the triangle is on the stage before the part of the current it comes from.
- The wires are said to carry amperes, never volt-amperes.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
