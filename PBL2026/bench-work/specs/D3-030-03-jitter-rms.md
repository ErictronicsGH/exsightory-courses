# D3-030-03: Jitter error and averaging

```yaml
id: D3-030-03-jitter-rms
card: "Jitter error and averaging"
module: notes/Day03/030-sampling-instants/en.md
bench: Coding
library: "jitter-rms (a Coding Bench work, new: one program, `jitter-rms-run`, Python, profile python-p3@1, with three settings)"
dimensions: 2D
stand_in: "the brief page's panel (`p3`), live there: the same model in the page's own script"
optional_benches: []
real_thing: "a firmware loop computing the RMS of a 50 Hz, 1 V sine over 500 samples, its pass time either varying at random or longer on a high reading"
minutes: 6.7
card_minutes: 6.7
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F6, D1–D4)
learner_action: poe
predictions: [s1]
seeds: []
key_variable: "whether the timing depends on the signal"
time_scale: "none (each run prints its readings at once)"
steps: 10
```

The approved picture is this card's sketch (`p3`) on `bench-work/previews/u030-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Jitter error depends on the signal, and when the timing itself depends on the signal it does not average
> away the way independent noise does. The widget sweeps jitter magnitude against RMS error.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Coding Bench — a sampling loop on a simulated 50 Hz, 1 V sine at a nominal 200 µs interval, computing RMS
>          over 500 samples per window and printing its error against 0.7071 V. Two timing modes: (1) every interval off by a random
>          amount, independent of the signal (σ = 50 µs); (2) loop-paced, where the loop does 100 µs of extra work whenever
>          |v| > 0.7 (a branch that logs high readings). Averaging over 1, 16 or 256 windows. A size control: σ in
>          mode 1 (0 → 100 µs), the extra work in mode 2 (0 → 200 µs). A fixed seed, so every run prints the same
>          readings; each reading is also a dot against the true value. Drive: mode 1 at 1, 16, 256; then mode 2 at the
>          same three; then its extra work at 50 and 200 µs.
>          Look for: mode 1 scatters by about 0.5 % (single readings reach 2 %) and its average closes in on the true
>          value; mode 2 reads about 6.6 % low at every averaging count — the timing depends on the signal, so every
>          reading is wrong the same way — and lower still with more extra work: 3.6 % at 50 µs, 11.3 % at 200 µs.
>          Status: needs Coding Bench: jitter-rms (two timing modes, averaging count, size control, error printout)
> ASK      poe (before the statement) — "On Day 2 averaging beat noise down. So average many readings: does the
>          jitter error go away?"
>          options: yes, all of it | the scatter shrinks, but part of the error stays | no, none of it
>          answer: the scatter shrinks, but part of the error stays
>          reveal: the two runs at 1, 16 and 256 windows
>          explain: averaging removes what is independent from one reading to the next; when the sampling instants
>                   depend on the signal itself, the samples crowd into the same parts of every cycle, and that bias
>                   survives any amount of averaging.
>          depth: understand    practice: arguing from evidence

- **Insight**: Averaging removes the scatter of timing that is independent of the signal, and leaves untouched the error of timing that depends on it.
- **Kind of knowledge**: *a contrast between two states*.
- **Why this bench, and why not a still**: the room commits to a prediction, then sees the same averaging tighten two sets of readings: one onto the true value, the other 6.6 % below it.
- **Key variable**: whether the timing depends on the signal.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.98 | 258 words ÷ 130 wpm |
| the poe: predict, tally, discuss | 2.00 | estimate, from the brief's module estimate |
| the eight runs (the 256-window runs are the long ones) | 2.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **6.7 / 6.7** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 30`): the Flow is 990 words, 7.6 min; the four cards come to **20.3 min**, about 1.5 min more with the moves between cards: **about 22 of 30 min, some 8 min to spare**. Reported, not trimmed.

## 3. The scene: what is on the bench

**The program** `jitter-rms-run` (47 lines; the first sixteen are the firmware and are what the wall shows):

```python
def pass_time(v):
    # how long this pass of the loop takes, in seconds
    if MODE == 1:
        return 200e-6 + SIZE * noise()      # a little more or less, at random
    if MODE == 2 and abs(v) > 0.7:
        return 200e-6 + SIZE                # extra work on a high reading
    return 200e-6

def one_window():
    global t
    total = 0.0
    for i in range(500):
        v = math.sin(W * t)                 # the reading, in volts
        total += v * v
        t += pass_time(v)                   # the next read comes when the pass is over
    return math.sqrt(total / 500)

# The signal and the loop, modelled: a 50 Hz, 1 V sine; one pass nominally 200 µs.
import math
import random

MODE = 2            # 0 even · 1 random, independent of the signal · 2 extra work on a high reading
SIZE = 100e-6       # mode 1: the spread of each interval (σ); mode 2: the extra work; in seconds
N = 1               # windows averaged in each reading
READINGS = 4
W = 2.0 * math.pi * 50.0
TRUE = 1.0 / math.sqrt(2.0)
random.seed(7)
t = 0.0

def noise():
    # one sample of Gaussian noise, standard deviation 1
    u = 1.0 - random.random()
    v = random.random()
    return math.sqrt(-2.0 * math.log(u)) * math.cos(2.0 * math.pi * v)

errors = []
for r in range(READINGS):
    total = 0.0
    for n in range(N):
        total += one_window()
    rms = total / N
    error = (rms / TRUE - 1.0) * 100.0
    errors.append(error)
    print("RMS", f"{rms:.4f}", "V   error", f"{error:+.2f}", "%")
centre = sum(errors) / READINGS
print("N =", N, "  mean error", f"{centre:+.2f}", "%")
```

**Three settings**, side by side, each named in words: *Timing* (`MODE`: even · random, independent of the signal · extra work on a high reading), *Size* (`SIZE`: in mode 1 the spread of each interval, σ, 0 to 100 µs, default 50; in mode 2 the extra work, 0 to 200 µs, default 100), *Windows averaged in each reading* (`N`: 1, 16, 256). A run changes only these three lines.

**The model** (F2, owner 2026-12-23): in mode 1 **every interval** is 200 µs plus its own random amount, so the lateness adds up along the window. In mode 2 the pass is longer by `SIZE` whenever `abs(v) > 0.7`: both half-cycles (F1). The seed is fixed (7), so every run prints the same readings.

**The picture beside the output** (D3): each printed reading is a dot against a line at the true value, 0.7071 V, on an axis of error in percent (−4 to +4 % in modes 0 and 1; −13 to +3 % in mode 2), with the run's mean error in large figures. The dots are the program's `errors`; the stage adds no number of its own.

Notes on the stage: *modelled: a 50 Hz, 1 V sine; one pass nominally 200 µs; four seeded readings* · *modélisé : une sinusoïde de 50 Hz, 1 V ; un tour de 200 µs en principe ; quatre lectures à graine fixe*. FR: *cadence, taille, fenêtres moyennées par lecture, la vraie valeur, erreur moyenne.*

**Framing**: the firmware lines and the output on the left, the dots on the right.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next**; at s2 to s9 Next sets the three settings and runs the program.

| # | Flow paragraph | What changes | Settings | Errors printed (%) · mean |
|---|---|---|---|---|
| s0 | p1 | The loop: 500 readings, one RMS · La boucle : 500 lectures, une valeur efficace | — | the firmware lines only |
| s1 | p2 `[[ask]]`, p3 `[[pause]]` | Does the jitter error go away? · L'erreur de gigue disparaît-elle ? | locked | nothing run |
| s2 | p4 `[[demo]]`, p5 | Random timing, one window · Cadence aléatoire, une fenêtre | 1, 50 µs, 1 | −0.91, +0.69, −0.01, +0.55 · +0.08 |
| s3 | p5, *“then 16”* | Sixteen windows averaged · Seize fenêtres moyennées | 1, 50 µs, 16 | −0.00, −0.04, +0.05, +0.10 · +0.02 |
| s4 | p5, *“then 256”*; p6 | 256 windows: on the true value · 256 fenêtres : sur la vraie valeur | 1, 50 µs, 256 | −0.01, +0.01, +0.02, −0.01 · +0.00 |
| s5 | p7 | Extra work on a high reading, one window · Du travail en plus sur une lecture haute, une fenêtre | 2, 100 µs, 1 | −6.79, −6.78, −6.76, −6.72 · −6.76 |
| s6 | p7, *“16”* | Sixteen windows averaged · Seize fenêtres moyennées | 2, 100 µs, 16 | −6.56, −6.64, −6.66, −6.58 · −6.61 |
| s7 | p7, *“256”*; p8 `[[reveal]]`; p9, first sentence | 256 windows: still 6.6 % low · 256 fenêtres : toujours 6,6 % trop bas | 2, 100 µs, 256 | −6.61, −6.60, −6.61, −6.61 · −6.60 |
| s8 | p9, *“with 50 µs”* | Less extra work, less error · Moins de travail en plus, moins d'erreur | 2, 50 µs, 256 | −3.60, −3.60, −3.61, −3.60 · −3.60 |
| s9 | p9, *“with 200 µs”*; p10 | More extra work, more error · Plus de travail en plus, plus d'erreur | 2, 200 µs, 256 | −11.32, −11.32, −11.32, −11.32 · −11.32 |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0, s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0, s1 |
| s2–s9 | the output prints line by line and each dot lands as its line prints | 2 | the changed setting is at full ink with its words; the rest a tone back | hold | lands whole | one per step |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing: it shows the output the presenter's run produced.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | the three settings and the program text, in the student's own copy; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: the three settings and Run, until the prediction is in (§7a).

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 10 steps of §4a |
| The program | yes | — | the firmware lines; the model below them, folded |
| The picture | yes | the run's mean error, in percent | the dots, the true value's line |
| Controls | after the walk | — | §7e |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: it fires at s1, before any run; s2 to s7 are its reveal (*“the two runs at 1, 16 and 256 windows”*). It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none beyond the ASK. p8's *“Name what the averaging did, and did not, remove”* is spoken over s7.
- **7c. After the reveal** (B10): the PLAN's explain, over s7; in Study, done means answered and the six runs made.
- **7d. Teacher tip** (B20; ours):
  - EN: *Both halves of the answer are on the stage: the scatter shrank (s4), and part of the error stayed (s7). Mode 2 also samples more slowly on average; the error is not that, it is where the samples crowd: fewer near the peaks. If asked why 0.7: it is an arbitrary “high reading” threshold, close to the RMS itself.*
  - FR: *Les deux moitiés de la réponse sont à l'écran : la dispersion a diminué (s4), et une partie de l'erreur est restée (s7). Le mode 2 échantillonne aussi plus lentement en moyenne ; l'erreur ne vient pas de là, mais de l'endroit où les échantillons se concentrent : moins près des crêtes.*
- **7e. Explore** (B11): the three settings, after s9; in a student's own copy, the program text (changing `abs(v) > 0.7` to `v > 0.7` gives about 2.9 % low).

## 8. Faithfulness (the quality bar)

**The program's runs**, as the bench prints them (four readings each):

s2 (MODE 1, SIZE 50e-6, N 1):

```
RMS 0.7007 V   error -0.91 %
RMS 0.7120 V   error +0.69 %
RMS 0.7070 V   error -0.01 %
RMS 0.7110 V   error +0.55 %
N = 1   mean error +0.08 %
```

s4 (MODE 1, SIZE 50e-6, N 256):

```
RMS 0.7071 V   error -0.01 %
RMS 0.7072 V   error +0.01 %
RMS 0.7072 V   error +0.02 %
RMS 0.7070 V   error -0.01 %
N = 256   mean error +0.00 %
```

s5 (MODE 2, SIZE 100e-6, N 1):

```
RMS 0.6591 V   error -6.79 %
RMS 0.6592 V   error -6.78 %
RMS 0.6593 V   error -6.76 %
RMS 0.6596 V   error -6.72 %
N = 1   mean error -6.76 %
```

s7 (MODE 2, SIZE 100e-6, N 256):

```
RMS 0.6604 V   error -6.61 %
RMS 0.6604 V   error -6.60 %
RMS 0.6604 V   error -6.61 %
RMS 0.6604 V   error -6.61 %
N = 256   mean error -6.60 %
```

| Step | MODE, SIZE, N | Mean error | Steps spent |
|---|---|---|---|
| s2 | 1, 50e-6, 1 | +0.08 % | 144,396 |
| s3 | 1, 50e-6, 16 | +0.02 % | 2,306,016 |
| s4 | 1, 50e-6, 256 | +0.00 % | 36,891,936 |
| s5 | 2, 100e-6, 1 | −6.76 % | 90,028 |
| s6 | 2, 100e-6, 16 | −6.61 % | 1,436,230 |
| s7 | 2, 100e-6, 256 | −6.60 % | 22,975,398 |
| s8 | 2, 50e-6, 256 | −3.60 % | 23,011,056 |
| s9 | 2, 200e-6, 256 | −11.32 % | 22,915,724 |

**Checked against the integral** (Node): with the pass longer by e whenever |sin θ| > 0.7, the samples' density is 1/200 µs below the threshold and 1/(200 µs + e) above it; the mean square is ∫sin²·density ÷ ∫density over a half-cycle, with arcsin 0.7 = 0.7754 rad. That gives −3.61 % at 50 µs, **−6.60 % at 100 µs**, −11.29 % at 200 µs: the program's −3.60, −6.60 and −11.32 ✓ (the Flow's 3.6, 6.6 and 11.3). With only the positive half slowed (`v > 0.7`) it is −2.94 %.

**Mode 1**: over 4,096 windows in Node the single readings scatter with a standard deviation of 0.54 % and reach −1.84 and +1.95 % (the PLAN's *“about 0.5 % (single readings reach 2 %)”* ✓; the four printed here are −0.91 to +0.69). Their mean is 0.00 %: 500 samples at 200 µs cover five whole cycles, so even timing is exact, and random timing is unbiased. With each sample only moved about a fixed grid the scatter would be 0.05 %: not this model.

- [x] The numbers on the stage are the numbers the program prints; the stage adds none of its own.
- [x] **Run on the bench's own machine** (`@exsight/tools` 0.129.0, `code/python-machine`, profile P3, static check: no issue) and on **CPython 3.15.0**: the same output, byte for byte, in all eight states (2026-12-23).
- [x] **The step budget**: the default million is not enough. The longest run (s4) spends 36,891,936 steps; the work sets its `steps` budget to the ceiling, 50,000,000. With six readings s4 would pass the ceiling, hence four.
- [n/a] *Compiles for the named MCU*: the program models the loop and runs in Python; the stage says *modelled*.

**Sources**: computed; nothing here needs a datasheet.

- [x] **Simplification, and what the room is told**: an ideal sine and ideal samples (no noise, no quantization), so that everything on the stage is the timing; the extra work is a fixed 100 µs; the stage says *modelled*.

**A1–A8**: A1 ✓ (the program on both machines, and the integral in Node, above); A2 ✓ (the course's models: 12 bits on 3.3 V, 0.806 mV per LSB); A3 ✓; A4 ✓ (U030's cross-reference check: D3·020's hand-off, the 13:20 break, S17, D2·040, S73); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F4 applied and re-checked 2026-12-23: “more than 0.7 V from zero, either way”; “every interval off by a random amount”; the size control and its sentence; the statement); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN.* The card's second mode is the fault: a branch whose time depends on the value just read.

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of s4 beside that of s7.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Numbers, units and program text are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| The work `jitter-rms`: the program of §3, its three settings, ten stops and notes in EN and FR | `.codebook` format 1 | the Benches lane, from this spec | asked by crossing 2896 |
| Stills of every stop, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists** (D2-030-01 §12): the work format, code cells with `label`, `reveal`, `editable` and `presenter`; the Python machine, on which this program runs unchanged; text output; the story's stops; four views; a work's own budgets, up to the ceiling.

**Asked already** (crossing 2788 and D2·040's): a picture on the stage drawn from the program's data; stops that set the controls; locks by stop; a control's value as its decimal; a program's words in two languages.

**New here**: a run of 23 to 37 million steps on the wall (how long it takes there, and whether the output of such a stop may be the work's recorded output, are questions in crossing 2896).

## 13. Stand-in for the lecture

The brief page's panel (`p3`), live there: the same model in the page's own script, 24 readings per run where the bench prints four, so its figures differ in the last digit (mean −6.60 % at 256 windows on both). English only.

## 14. Findings for the owner

None open. F1 to F4 (owner, 2026-12-23), all applied in `en.md`. D3: a seeded Python model, a dot for each reading, and the size control.

## 15. Acceptance: how we know it is built right

- Nothing is run before the prediction is in.
- The eight runs print the lines of §8, byte for byte.
- Each dot is one printed reading; the mean on the stage is the program's last line.
- The firmware lines show `abs(v) > 0.7`, and the stage says *modelled*.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
