# D2-050-11: Four ways to write one conversion

```yaml
id: D2-050-11-four-ways
card: "Four ways to write one conversion"
module: notes/Day02/050-calibration-and-maths/en.md
bench: Coding
library: "four-ways (Coding work)"
dimensions: 2D
stand_in: "the same program as text on today's Coding Bench"
optional_benches: []
real_thing: "one conversion, code to millivolts, on an 8-bit part with a signed 16-bit int and no FPU"
minutes: 4.0
card_minutes: 4.0
status: spec-ready   # owner 2026-12-22: "Apply all recommended" (F1–F12, D1–D3)
learner_action: "multi-select"
predictions: []
seeds: [S54]
key_variable: "how the same sum is written"
time_scale: "none (states, not a process in time)"
steps: 7
```

The approved picture is this card's sketch on `bench-work/previews/u023-preview.html` (owner, 2026-12-22).

## 1. What the room must understand

- **Statement** (verbatim):

> The conversion arithmetic itself throws bits away: dividing before multiplying, intermediate
> overflow, and floating point on a part with no FPU.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — `four-ways`: one conversion, code → millivolts at 3.3 V and 12 bits, written four ways
>          and run on a modelled 8-bit target with a signed 16-bit `int` and no FPU:
>          (A) `code / 4096 * 3300`  (B) `code * 3300 / 4096` in 16-bit `int`
>          (C) `(uint32_t)code * 3300 / 4096`, and its twin `((uint32_t)code * 52800) >> 16`
>          (D) `code * 3.3f / 4096.0f * 1000.0f`
>          each with its result for code 3102, the exact 2499.17 mV, the error and a cycle count.
>          Drive: the four listings → the prediction → live results → sweep the code from 0 to 4095 and plot each
>          version's error. Look for: A gives 0 for every code; B gives 3 mV (the product, 10,236,600, wrapped at
>          65,536); C gives 2499 mV, within 1 mV, at integer cost; D gives 2499.17 mV at several times C's cycles
>          (published figures for an 8-bit part, shown as "about", with their source).
>          Status: needs Coding Bench: `four-ways` (the four lines of C shown; a Python program models the 16-bit
>                  `int`; error sweep)
> ASK      multi-select (before the live errors) — "Which of the four return 2499 mV for code 3102, to within
>          1 mV?"
>          options: A | B | C | D
>          answer: C | D
>          reveal: the live results column
>          explain: A divides first and the integer 3102 / 4096 is 0, B's product does not fit in 16 bits, C keeps
>          it in 32 bits and D in floating point, which a part with no FPU pays for in cycles.
>          depth: understand    practice: computational thinking
> HARVEST  S54 — "In oversampling, 256 samples needed a twenty-bit sum. Here is the same trap in the conversion: a
>          product that outgrows its variable, silently."
> FAULT    Version B in production: small readings that wander between −7 and +7 mV whatever the input, and
>          no error flag anywhere; found by
>          checking one code by hand.

- **Insight**: the same formula written four ways gives four answers: the order, the size of the intermediate and the type decide.
- **Kind of knowledge**: *a contrast between states*: four versions of one sum, one axis (B17).
- **Why this bench, and why not a still**: two of the four lines hug the floor for every code there is, which no single result can show.
- **Key variable**: how the same sum is written.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow, the question included | 2.62 | 340 words ÷ 130 wpm |
| the multi-select: reading four lines, vote and reveal | 1.20 | estimate, by D2·030's and D2·040's figures |
| the sweep and the cycle figures | 0.20 | estimate, by D2·030's and D2·040's figures |
| **Card total / of which on the bench** | **4.0 / 4.0** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 35`): the Flow is 2,682 words, 20.6 min; the eleven cards come to **28.6 min** (card 3 has no bench). The brief page
said about 31, because it added time for changing benches. Reported, not trimmed.

## 3. The scene: what is on the bench

| Part (id) | What it is |
|---|---|
| `lines` | four lines of C, large: **A** `code / 4096 * 3300` · **B** `code * 3300 / 4096` · **C** `(uint32_t)code * 3300 / 4096` · **D** `code * 3.3f / 4096.0f * 1000.0f` |
| `results` | beside each, what it returns, and *within 1 mV* or *off by …* |
| `exact` | *3102 × 3300 / 4096 = 2499.17 mV* |
| `every-code` | right: each version's result for codes 0 to 4095; C and D one line, A and B on the floor |
| `floor` | s5: the same, −8 to +8 mV: B's wander, A at 0 |
| `why` | per line as it is explained: A *3102 / 4096 = 0*; B *10,236,600 does not fit: 16 bits stop at 32,767*; C *32 bits hold it*; D *2499.17, a software routine for every step* |
| `cycles` | s6: *about, on an 8-bit part with a hardware multiplier: 32-bit multiply 100 · float multiply 140 · float divide 465 cycles* |
| `model-note` | *modelled: a signed 16-bit int that wraps* · *modélisé : un int signé de 16 bits qui déborde en boucle* |

FR: *à moins de 1 mV · écart de … · environ · cycles*. **Colour**: A rose, B amber, C lime, D violet; right or wrong also ✓ or ✗. **Framing**: one.

**The program** `four-ways` (40 lines). The stage shows the C; this Python models it (owner's D3, 2026-12-22):

```python
CODE = 3102

def int16(v):
    # a signed 16-bit int keeps 16 bits, and wraps
    v = v & 0xFFFF
    return v - 65536 if v > 32767 else v

def div(a, b):
    # C divides integers towards zero
    return a // b if a >= 0 else -(-a // b)

def A(code):    # code / 4096 * 3300
    return int16(div(code, 4096) * 3300)

def B(code):    # code * 3300 / 4096
    return div(int16(code * 3300), 4096)

def C(code):    # (uint32_t)code * 3300 / 4096
    return ((code * 3300) & 0xFFFFFFFF) // 4096

def C2(code):   # ((uint32_t)code * 52800) >> 16
    return ((code * 52800) & 0xFFFFFFFF) >> 16

def D(code):    # code * 3.3f / 4096.0f * 1000.0f
    return code * 3.3 / 4096.0 * 1000.0

exact = CODE * 3300 / 4096
print(f"code {CODE}: exactly {exact:.2f} mV")
for name, way in [("A", A), ("B", B), ("C", C), ("D", D)]:
    mv = way(CODE)
    ok = "within 1 mV" if abs(mv - exact) < 1 else f"off by {abs(mv - exact):.0f} mV"
    print(name, f"{mv:.2f}" if name == "D" else mv, "mV ", ok)

low, high, worst, same = 0, 0, 0.0, True
for code in range(4096):
    b, c = B(code), C(code)
    low, high = min(low, b), max(high, b)
    worst = max(worst, code * 3300 / 4096 - c)
    same = same and c == C2(code)
print(f"every code: B from {low} to {high} mV; C at most {worst:.3f} mV low; its twin the same: {same}")
```

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step.

| # | Flow paragraph | What changes | Values on the stage |
|---|---|---|---|
| s0 | p1, p2 `[[demo]]`, `[[ask]]`, `[[pause]]` | One conversion, written four ways · Une conversion, écrite de quatre façons | the four lines |
| s1 | p3 `[[reveal]]` | Two of the four give 2499 mV · Deux des quatre donnent 2499 mV | 0 · 3 · 2499 · 2499.17 |
| s2 | p4 *"Version A divides first…"* | A: 3102 / 4096 is zero, for every code · A : 3102 / 4096 vaut zéro, pour tout code | 0 |
| s3 | p5 *"Version B…"* | B: the product outgrows 16 bits and wraps · B : le produit dépasse 16 bits et reboucle | 10,236,600 → 3 mV |
| s4 | p6 *"Version C…"* | C: the same product, in 32 bits · C : le même produit, sur 32 bits | 2499 |
| s5 | p6, end | Every code there is: C follows, A and B stay on the floor · Tous les codes : C suit, A et B restent au sol | −7 to +7 mV |
| s6 | p7 *"Version D…"* `[[demo]]`, p8, p9 `[[transition]]` | D: right, at several times the cycles · D : juste, pour plusieurs fois plus de cycles | the cycle figures |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | the parts' labels | hold | lands whole | s0 |
| s1 | the results land together | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | A lit, its reason | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | B lit, its reason | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | C lit, its reason and its twin | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the sweep draws left to right, 2 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |
| s6 | the figures; held for the rules | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s6 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, **Run**, *full screen* |
| View (details) | everyone | the whole program and its text output, **Run**; *Code* 0 to 4095 (3102) |
| Edit (session only) | everyone; a student's own copy | the editor on this program, **Run**, **reset**, **compare**; nothing is saved to the course |
| Authoring | authors | cells, stops and titles, controls, presenter's notes, Finish |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; then the controls, one per line; Back and Next at 44 px.
- **Locked**: what the activity asks for, until it is answered (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 7 steps of §4a |
| The picture | yes | the four results | the parts of §3 |
| Controls | in View and Study | each control's value | §5 |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: verbatim in §1. It fires at p2 on s0, with no result on the stage (B9).
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's explain, over the held picture; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *Expect B: "multiply first" is the right rule. Ask how big the product gets. The wrap is what usually happens; the C standard promises nothing for a signed overflow. On a 32-bit part B is correct, so the bug appears when code moves to a smaller one.*
  - FR: *Attendez-vous à B : « multiplier d'abord » est la bonne règle. Demandez la taille du produit. Le rebouclage est l'usage ; la norme C ne promet rien. Sur une puce 32 bits, B est juste : le défaut apparaît quand on porte le code vers une plus petite.*
- **7e. Explore** (B11; ours): find the largest code for which B is right (9: 29,700 still fits; 10 gives − 7 mV).

## 8. Faithfulness (the quality bar)

3102 × 3300 = 10,236,600; mod 65,536 = 12,984; ÷ 4096 = **3** ✓. Exact 2499.1699 ✓. All 4,096 codes: A = 0; B from **−7 to +7 mV**, negative for 44 % of them; C at most **0.999 mV** low; the 52,800 twin equal for every code
✓ (3300 × 16 = 52,800; 4095 × 52,800 = 216,216,000 fits in 32 bits). D in 32-bit floats differs from the exact value by at most 0.00025 mV. The half step (D2·040) would add 0.4 mV: inside the *within 1 mV*, and an offset that calibration takes out.

**Cycles** (A7): avr-libc's manual, *Benchmarks* (read 2026-12-22): `__mulsf3` 138, `__divsf3` 465 on an AVR with a hardware multiplier. A published timing test on a 16 MHz ATmega32u4: 151 `uint32_t` multiplies a
millisecond, 16,000/151 ≈ 106 cycles each, loop included (gist cellularmitosis/506c8786). D is two float multiplies and a divide, 138 × 2 + 465 = 741 and a conversion, against about 106 and a shift: about seven times; if the compiler turns the
divide by 4096.0f into a multiply, about four. *"Several times"* ✓. No cycle count is computed by the bench.

- [x] The numbers on the stage are the numbers the program prints.
- [x] **Run on the bench's own machine** (`@exsight/tools` 0.103.1, `python-p3@1`) and on **CPython**: the same output in every state (2026-12-22).
- [n/a] *Compiles for the named MCU*: a Python model; the stage says *modelled*.

**A1–A8**: A1 ✓ (above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U023's cross-reference check); A5 ✓ (no time axis); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F12 applied and
re-checked 2026-12-22); A8 ✓ (sources above).

## 9. Faults and non-ideal behaviour

**FAULT** as in the PLAN (§1): version B in production; its look is s5's floor.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): each line keeps its letter; right and wrong are ✓ and ✗. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| `four-ways` (Coding work) | `.codebook` format 1 | the Benches lane, from this spec | asked by crossing |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists** (D2-030-01 §12): the work format, `label`, `reveal`, `editable`, `presenter`; the Python machine, on which this program runs unchanged; text output; stops; four views. **Asked already** (crossings 2788 and 2793): a picture drawn from the program's data, stops that set the controls, layers and locks by stop, a computed curve that redraws when a value changes (2793 (o)).

**New here**: (y) lines of another language shown on the stage as text, with the program's results set beside them; (z) a sweep of several results over every input as one picture, with a zoomed window.
**Would help, later**: a C machine with a chosen `int` width and a cycle count.

**Benches' answer (crossing 2799, 2026-12-22; nothing built, the stand-in stays)**: (y) a `lines` mark: rows of C as text, each with a name's value beside it, plain until COD20a, the word *modelled* always shown: COD14d. (z) `line` marks with an `inset` window: COD14d. The wall is sent at most a few hundred points a line, extremes kept, so over all 4,096 codes B's sawtooth reads there as its band, −7 to +7 mV; the inset is where single codes are read. The sweep's steps fit (a million is the default).

## 13. Stand-in for the lecture

The same program as text on today's Coding Bench. It loses the drawn part; the numbers are all there.

## 14. Findings for the owner

None open. The Flow has no cue for some of these steps; as in D2·040 (owner, 2026-12-22: *"Leave them out"*), none is proposed and the presenter presses Next on the words of §4a.

## 15. Acceptance: how we know it is built right

- No result shows before the multi-select closes.
- The stage says *modelled* and *about*.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
