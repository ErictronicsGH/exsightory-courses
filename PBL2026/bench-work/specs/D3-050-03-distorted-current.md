# D3-050-03: Power factor is P / S — and only sometimes cos φ

```yaml
id: D3-050-03-distorted-current
card: "Power factor is P / S — and only sometimes cos φ"
module: notes/Day03/050-power/en.md
bench: Maths (Graph), then Coding
library: "distorted-current (Maths work, new); then `power` (Coding, D3-050-06)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p3`), live there with its slider"
optional_benches: []
real_thing: "a clean 50 Hz sine of voltage feeding a load whose current carries a third harmonic, peaked at the voltage's crest"
minutes: 7.5
card_minutes: 7.5
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F12, D1–D5)
learner_action: poe
predictions: [s1]
seeds: []
key_variable: "the third harmonic as a fraction of the fundamental (h)"
time_scale: "none"
steps: 8
```

The approved picture is this card's sketch on `bench-work/previews/u032-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Power factor is P / S. For an ideal sinusoidal system with a linear load it equals cos φ. For distorted
> waveforms the current contains harmonics, cos φ no longer fully describes the true power factor, and
> the sampled-waveform P / (V_RMS I_RMS) is the general measurement.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — v = √2·sin(ωt) and a distorted current i = √2·(sin(ωt) − h·sin(3ωt))/√(1 + h²) (1 A RMS for
>          every h; the minus sign peaks the current at the voltage's crest, as a rectifier does), with p = v·i filled. Slider: h, the third-harmonic content (0 → 1). Beside it, against h: the power
>          factor 1/√(1 + h²) and cos φ₁ = 1. Drive: h = 0, then 0.5, then 0.8.
>          Look for: the fundamental stays in phase (cos φ = 1), yet PF falls to 0.89 at h = 0.5 and 0.78 at
>          h = 0.8 — the harmonic carries RMS current but no average power. Then Scenario 8 in the Coding Bench
>          power program: P/(V_RMS·I_RMS) from the samples reports the same 0.78 with no phase angle measured.
>          Status: needs Maths Bench: the graph `distorted-current`; needs Coding Bench: power (distorted-current load)
> ASK      poe (before the statement) — "A nonlinear load distorts the current waveform. Can we still get its power
>          factor from the phase angle between V and I?"
>          options: yes — cos φ of the fundamental is the power factor | no — the power factor is lower than cos φ |
>                   no — the power factor is higher than cos φ      answer: no — the power factor is lower than cos φ
>          reveal: raise h on the graph with the fundamental held in phase
>          explain: with a clean sine of voltage, the harmonic adds to the current's RMS, and so to S, without adding
>                   to the average of v·i, so P/S falls below cos φ: it is cos φ times the distortion power
>                   factor.
>          depth: understand    practice: arguing from evidence

- **Insight**: A harmonic adds to the current's RMS and nothing to the average power, so the power factor falls while cos φ stays at 1.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the fundamental stays put while the power factor slides away from cos φ; that is a movement.
- **Key variable**: the third harmonic as a fraction of the fundamental (h).

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 3.03 | 394 words ÷ 130 wpm |
| the prediction and its discussion | 2.00 | estimate, from the brief's module estimate |
| h raised to 0.5 and 0.8, then the program | 2.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **7.5 / 7.5** | the picture stands for the whole card |

**Module check** (`targetMinutes: 45`): the Flow is 1,920 words, 14.8 min; the six cards come to **40.6 min**, about 3 min more with the moves between them: **about 44 of 45 min, little slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**Three graphs, one slider.**

- **Upper left**: v = √2·sin(ωt) (azure); i = √2·(sin(ωt) **− h·sin(3ωt)**)/√(1 + h²) (amber), 1 A RMS for every h; its fundamental thin and dashed. The minus sign peaks the current at the voltage's crest, as a rectifier with a smoothing capacitor does.
- **Lower left**: p = v·i, filled teal above zero and rose below; the average dashed (lime).
- **Right**, against h from 0 to 1, axis 0.6 to 1.0: the power factor, 1/√(1 + h²) (teal); *cos φ of the fundamental*, 1 (dashed).
- **Slider**: *Third harmonic, as a fraction of the fundamental (h)*, 0 to 1, default 0; stops 0, 0.5, 0.8.
- **Readings**: power factor; cos φ 1.000; current 1.00 A RMS; its fundamental and its harmonic in amperes; average power.
- **Caption**: *One harmonic only; a real rectifier's current has many.* · *Un seul harmonique ; le courant d'un vrai redresseur en contient beaucoup.*

**Then the program** of D3-050-06, *Load: distorted*, *Sampling: simultaneous*.

FR: *troisième harmonique, fondamental, facteur de puissance, facteur de déplacement, facteur de distorsion.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 to p5 | P over S, and cos φ for sines · P sur S, et cos φ pour des sinusoïdes | h = 0: both sines in phase; *power factor 1.000 = cos φ*; no right-hand graph |
| s1 | p6 `[[ask]]`, p7 `[[pause]]` | Can the angle still give it? · L’angle suffit-il encore ? | held; **no harmonic, no curve until the answers are in** |
| s2 | p8 `[[demo]]`, p9 | A third harmonic is added · Un troisième harmonique s’ajoute | the slider starts from 0; the fundamental, dashed, does not move |
| s3 | p10 `[[reveal]]` | Half: 0.89 · La moitié : 0,89 | h = 0.5: **0.894**; the right-hand graph |
| s4 | p10 | 0.8: 0.78 · 0,8 : 0,78 | h = 0.8: **0.781**; cos φ still 1.000 |
| s5 | p11 | In S, not in P · Dans S, pas dans P | *fundamental 0.78 A: 0.78 W* · *harmonic 0.62 A: 0 W* |
| s6 | p12 | Displacement times distortion · Déplacement fois distorsion | *1.000 × 0.781 = 0.781* |
| s7 | p13 `[[demo]]` | The same 0.78, from samples · Le même 0,78, à partir des échantillons | the program: P 754 W, S 966 VA, PF **0.7810** |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | h runs to its stop, 1.5 s; the wave and the marker move with it; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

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
- **Locked**: the controls and every result while the question is open (s1).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 8 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the prediction fires at s1, before the statement; revealed by s3 and s4. Quoted verbatim in §1.
- **7b. Prediction points on the bench**: s1, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means predicted and s4 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *“Displacement times distortion” is for a clean sine of voltage. If someone asks for a real figure: application notes put supplies without power-factor correction near 0.5 to 0.6.*
  - FR: *« Déplacement fois distorsion » vaut pour une tension sinusoïdale. Si l’on demande un chiffre réel : les notes d’application situent les alimentations sans correction vers 0,5 à 0,6.*
- **7e. Explore** (B11): after s7: the slider and the program's settings.

## 8. Faithfulness (the quality bar)

| h | power factor | fundamental | harmonic |
|---|---|---|---|
| 0 | 1.000 | 1.00 A | 0 |
| 0.5 | 0.894 | 0.89 A | 0.45 A |
| 0.8 | 0.781 | 0.78 A | 0.62 A |

The sign of h changes the shape and not the power factor: with − h the current peaks at 1.99 A at h = 0.8, with + h at 1.49 A; the program gives 0.781 for both ✓.

**Sources (never on a surface)**: Infineon (International Rectifier), *AN-1179, IRPLPFC1 90-265VAC PFC Pre-regulator*, read 2026-12-23: p. 2 (without power-factor correction a switch-mode supply draws its current close to the line voltage peak, *“resulting in a power factor of around 0.5”*); p. 4 (PF = cos φ₁/√(1 + THD²), displacement times distortion). A. Levido, *Distortion Power Factor*, Circuit Cellar, 2025-09-18: a simulated rectifier with a capacitor, about 0.52. The tip’s 0.6: a second application note, in a search excerpt only.

- [x] **Simplification, and what the room is told**: one harmonic; the voltage stays a clean sine.

**A1–A7**: run on the module and on this spec, 2026-12-23: every number above recomputed (Node, and the program's own output where there is one); the course's converter (12 bits, 3.3 V, truncating); cross-references as in U032's brief. No open finding.

## 9. Faults and non-ideal behaviour

None staged; Scenario 8 of the capstone is this load.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step and of the reveal.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the graph work `distorted-current`: three graphs, one slider, seven steps, and the program's step | Maths (Graph), then Coding | the Benches lane, from §3 | asked by crossing 2907 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Three graphs with one slider; a graph held back by a step; one step list that holds a graph and then the Coding work (asked in 2901 too).

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p3`), live there with its slider. English only.

## 14. Findings for the owner

None open. F4 (cos φ times the distortion factor), F5 (− h; “without power-factor correction”) applied; D1: Maths Bench.

## 15. Acceptance: how we know it is built right

- The current peaks at the voltage's crest.
- The dashed fundamental does not move with h.
- No harmonic is shown while the question is open.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
