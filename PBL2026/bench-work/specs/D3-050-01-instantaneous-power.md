# D3-050-01: Why V × I stops being power once phase enters

```yaml
id: D3-050-01-instantaneous-power
card: "Why V × I stops being power once phase enters"
module: notes/Day03/050-power/en.md
bench: Maths (Graph)
library: "instantaneous-power (Maths work, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p1`), live there with its slider"
optional_benches: [Electronics]
real_thing: "an ideal 1 V, 1 A RMS, 50 Hz source and load, phase from −90° to +90°"
minutes: 5.5
card_minutes: 5.5
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F12, D1–D5)
learner_action: poe
predictions: [s2]
seeds: [S26 (harvest)]
key_variable: "the angle by which the current lags (φ)"
time_scale: "none"
steps: 6
```

The approved picture is this card's sketch on `bench-work/previews/u032-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Real power depends on voltage and current at corresponding points in time. Multiply each pair of
> samples, p_n = v_n · i_n, and power itself varies with time; once current is shifted from voltage, the
> product of the two RMS values is no longer the power.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Maths Bench — v(t) = √2·sin(ωt) and i(t) = √2·sin(ωt − φ) (1 V and 1 A RMS) over two cycles of 50 Hz, and
>          p(t) = v·i with fill, a dashed line at its average, cos φ. Slider: φ (−90° → +90°, start at 0). Drive:
>          φ = 0 (resistive: p never goes negative, its average is 1 W = V_RMS·I_RMS), then 60° (inductive), then
>          animate to 90°.
>          Look for: the negative lobes, where the load hands energy back; the average falls to 0.5 W at 60° and to
>          zero at 90°, while V_RMS·I_RMS stays 1 VA throughout.
>          Status: needs Maths Bench: the graph `instantaneous-power`. Ideal on-circuit version → needs Electronics:
>                  AC source, inductor class, scope with a v·i math trace.
> ASK      poe (before the statement) — "An inductive load: the current lags the voltage. Is V_RMS × I_RMS the power
>          it takes?"
>          options: yes | no — it takes more | no — it takes less | it depends only on the frequency
>          answer: no — it takes less
>          reveal: drag φ from 0 to 60°; the filled p(t) dips below zero and its average falls
>          explain: for part of every cycle v and i have opposite signs and energy flows back to the source, so the
>                   average of v·i is smaller than the product of the two RMS values.
>          depth: understand    practice: developing models
> HARVEST  S26 — "Equal heating defined RMS through an average of power. The watt on a meter is the same idea: real
>          power is average power, the mean of v·i, not the product of two RMS values."

- **Insight**: Once the current is shifted, part of the energy comes back every cycle, and the average falls while the two RMS values stand still.
- **Kind of knowledge**: *a relation between quantities*.
- **Why this bench, and why not a still**: the area below zero grows and the average sinks as the angle is dragged; a still shows one angle.
- **Key variable**: the angle by which the current lags (φ).

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.51 | 196 words ÷ 130 wpm |
| the prediction and its discussion | 2.00 | estimate, from the brief's module estimate |
| the resistive, the inductive and the 90° load | 2.00 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **5.5 / 5.5** | the picture stands for the whole card |

**Module check** (`targetMinutes: 45`): the Flow is 1,920 words, 14.8 min; the six cards come to **40.6 min**, about 3 min more with the moves between them: **about 44 of 45 min, little slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**Two graphs on one time axis, one slider.**

- **Upper**: v = √2·sin(ωt) (azure, *voltage*) and i = √2·sin(ωt − φ) (amber, *current*), 0 to 40 ms, two cycles of 50 Hz.
- **Lower**: p = v·i, −1 to 2 W; above zero teal, below zero rose (*handed back*); the average dashed (lime), cos φ.
- **Slider**: *The current lags by (φ)*, −90° to +90°, default 0°; stops 0°, 60°, 90°, −60°. A negative lag is a lead.
- **Readings**: *V_RMS × I_RMS* 1.00 VA (it never moves); *average power*; *handed back*, |φ|/180° of the time.

FR: *tension, courant, puissance, moyenne, énergie rendue, le courant est en retard de (φ).*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Titles are English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1 to p6 | Power, sample by sample · La puissance, échantillon par échantillon | both graphs at φ = 0; p between 0 and 2 W; **no average, no reading** |
| s1 | p7 | Resistive, inductive, capacitive · Résistive, inductive, capacitive | the upper graph alone: φ runs 0°, +60°, −60°; each named |
| s2 | p8 `[[ask]]`, p9 `[[pause]]` | Is V × I the power it takes? · V × I est-il la puissance absorbée ? | the upper graph held at 60°; **the lower graph stays away until the answers are in** |
| s3 | p10 `[[demo]]` | The resistive load: 1 W · La charge résistive : 1 W | φ = 0: average 1.00 W, equal to 1.00 VA |
| s4 | p10, p11 `[[reveal]]` | The inductive load: half · La charge inductive : la moitié | φ runs to 60°: average **0.50 W**; the rose lobes, 33 % of the time |
| s5 | p11 | At 90°, nothing · À 90°, plus rien | φ runs to 90°: 0.00 W, still 1.00 VA |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| every step | φ runs to its stop, 1.5 s; the current, the area and the average move with it; steps that only hold have none | 2 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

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
- **Locked**: the controls and every result while the question is open (s2).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the reading the step names | the parts of §3 |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: the prediction fires at s2, before the statement; revealed by s3 to s5. Quoted verbatim in §1.
- **7b. Prediction points on the bench**: s2, the PLAN’s own.
- **7c. After the reveal** (B10): in Study, done means predicted and s5 seen.
- **7d. Teacher tip** (B20; ours):
  - EN: *The lobes at 60° each last a sixth of a cycle; at 90° a quarter. Card 2 uses both numbers. If someone says “the current is negative there”, that alone is not it: it is v and i having opposite signs.*
  - FR: *À 60°, chaque lobe dure un sixième de période ; à 90°, un quart. La carte 2 utilise ces deux valeurs. Si l’on dit « le courant y est négatif », cela ne suffit pas : ce sont les signes opposés de v et i qui comptent.*
- **7e. Explore** (B11): after s5: the slider.

## 8. Faithfulness (the quality bar)

| φ | average | V_RMS × I_RMS | p below zero |
|---|---|---|---|
| 0° | 1.00 W | 1.00 VA | never |
| ±60° | 0.50 W | 1.00 VA | 33.3 % of the time, four lobes in two cycles, lowest −0.50 W |
| ±90° | 0.00 W | 1.00 VA | 50 % of the time, lowest −1.00 W |

p = cos φ − cos(2ωt − φ): the average is cos φ, and the lobe lasts φ/360° of a cycle ✓ (checked by counting 100,000 points).

- [x] **Simplification, and what the room is told**: ideal sines and a fixed angle; 1 V and 1 A, so that watts read as cos φ.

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
| the graph work `instantaneous-power`: two graphs, one slider, six steps | Maths (Graph) | the Benches lane, from §3 | asked by crossing 2907 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

Two graphs with one slider and one time axis; a fill of two colours, above and below zero; a graph that a step can hold back.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p1`), live there with its slider. English only.

## 14. Findings for the owner

None open. D1: Maths Bench.

## 15. Acceptance: how we know it is built right

- The lower graph and the average are away while the question is open.
- V_RMS × I_RMS reads 1.00 VA at every angle.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
