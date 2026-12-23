# D3-020-02: Bandwidth is not sampling rate

```yaml
id: D3-020-02-bandwidth-not-sampling-rate
card: "Bandwidth is not sampling rate"
module: notes/Day03/020-ac-conditioning-and-aliasing/en.md
bench: Figure
library: "rate-and-bandwidth (Figure drawing with a tour, new)"
dimensions: 2D
stand_in: "the brief page's drawing as a still per step (`p2`), live there with its controls"
optional_benches: []
real_thing: "the two datasheet lines of a common 12-bit, 1 MS/s SAR converter"
minutes: 3.4
card_minutes: 3.4
status: spec-ready   # owner 2026-12-23: "Apply all recommended" (F1–F13, D1–D4)
learner_action: flash
predictions: [s4]
seeds: []
key_variable: "which of the two promises is being read"
time_scale: "none (no motion)"
steps: 6
```

The approved picture is this card's sketch (`p2`) on `bench-work/previews/u029-preview.html` (owner, 2026-12-23).

## 1. What the room must understand

- **Statement** (verbatim):

> Bandwidth tells us about the frequency content, or how rapidly the signal can change. Sampling rate
> tells us how frequently we take measurements of that signal. They are related, but they are not the
> same thing.

- **The PLAN** (verbatim; its *Look for*, *Status* and ASK included):

> SHOW     Figure — an ADC datasheet's two separate lines: the sampling rate, 1 MS/s, and the analog input's full-power
>          bandwidth, 13.5 MHz at −3 dB (a 12-bit SAR converter, unnamed), over one frequency scale. Drive: spotlight
>          the sample rate, then the bandwidth, then both.
>          Look for: two different promises — how fast the input can follow, and how often it is looked at.
>          Status: needs Figure Bench: the drawing `rate-and-bandwidth`
> ASK      flash (after the statement) — "An ADC's analog input handles frequencies far above its sampling rate.
>          Are those frequencies represented correctly in its output?"
>          options: yes — the input bandwidth covers them | no — they can turn up as other frequencies | only if the
>                   ADC has more bits      answer: no — they can turn up as other frequencies
>          explain: the wide input lets those frequencies reach the sampling capacitor intact, which is exactly why
>                   they have to be filtered out before conversion when the sample rate cannot represent them.
>          depth: understand    practice: constructing explanations

- **Insight**: A converter’s input can follow frequencies far above those its samples can represent, so what gets in may come out as something else.
- **Kind of knowledge**: *a contrast between two quantities*.
- **Why this bench, and why not a still**: the two numbers are read one at a time, then together on one scale, where the gap between them shows.
- **Key variable**: which of the two promises is being read.

## 2. Time

| Beat | Minutes | Source of the number |
|---|---|---|
| the card's Flow | 1.91 | 248 words ÷ 130 wpm |
| the flash: answer, tally | 1.00 | estimate, from the brief's module estimate |
| moving through the steps | 0.50 | estimate, from the brief's module estimate |
| **Card total / of which on the bench** | **3.4 / 3.4** | the picture stands for the whole card, from s0 |

**Module check** (`targetMinutes: 45`): the Flow is 2,503 words, 19.3 min; the ten cards come to **41.3 min**, about 3 min more with the moves between cards: **44.3 of 45 min, with no real slack**. Reported, not trimmed.

## 3. The scene: what is on the bench

**One drawing**, no maker or part named. Two datasheet lines: *Throughput rate, maximum: 1 MS/s* and *Full-power bandwidth, at −3 dB: 13.5 MHz, typical*. Below, one logarithmic frequency scale, 100 Hz to 100 MHz: *the signal, DC to 1 kHz* shaded; *sampling rate* at 1 MHz; *half of it, 500 kHz*; *input bandwidth* at 13.5 MHz; the band from 500 kHz to 13.5 MHz marked *These frequencies get in, and come out as other frequencies.* FR: *cadence maximale, bande passante pleine puissance à −3 dB, le signal, la moitié, ces fréquences entrent et ressortent à d’autres fréquences.*

**Framing**: whole.

## 4. The run: step by step, as the Flow goes

### 4a. Steps

Each title is given in English · French (B5, the `say`). The presenter's control is **Next** at every step. The Flow says both sentences in bold (p5, p6) before the question: s2 comes at p6 and s3 as they are repeated together. The PLAN names the sample rate first; the Flow’s order (bandwidth first) is followed.

| # | Flow paragraph | What changes | On the stage |
|---|---|---|---|
| s0 | p1, p2 | The signal: DC to 1 kHz · Le signal : du continu à 1 kHz | the scale and the signal’s band |
| s1 | p3 | How fast the input can follow: 13.5 MHz · À quelle vitesse l’entrée peut suivre : 13,5 MHz | the bandwidth line spotlit, its mark on the scale |
| s2 | p6 | How often it is looked at: 1 MS/s · À quelle fréquence on la regarde : 1 MS/s | the rate line spotlit, its mark and its half |
| s3 | p4, p5 | Two different promises · Deux promesses différentes | both lines and both marks |
| s4 | p7 `[[ask]]`, p8 `[[pause]]` | Do they come out correctly? · Ressortent-elles correctement ? | as s3; the gap not yet coloured |
| s5 | p9, p10 | They get in, and come out as others · Elles entrent, et ressortent à d’autres fréquences | the band from 500 kHz to 13.5 MHz coloured, with its words |

### 4b. Motion, cues and stills per step

| # | Motion | Movers (≤ 2, B7) | Cue and its second channel (B6) | Hold | Under reduced motion | Still |
|---|---|---|---|---|---|---|
| s0 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s0 |
| s1 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s1 |
| s2 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s2 |
| s3 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s3 |
| s4 | none | 0 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s4 |
| s5 | the band fills, 0.8 s | 1 | what arrives is at full ink with its words; the rest a tone back | hold | lands whole | s5 |

## 5. Pacing and interaction, by surface and view

**Who paces** (B12): the presenter on the wall, with Next and Back; the learner in Study Mode and Scope. The wall computes nothing.

| View | Who | Controls (each with its range, default and states) |
|---|---|---|
| Preview (in the slide) | everyone | the stage, *back*, *next*, the step's title, *open details* |
| View (details) | everyone | the bench's own transport and steps; the controls of §3 after the walk; EN \| FR (hidden when hosted) |
| Edit (session only) | everyone; a student's own copy | ink; nothing is saved to the course |
| Authoring | authors | the stops, their `say`, the values, the words |

- **The presenter's strip** (B20): the next step's title and the teacher tip (§7d); keys: arrows, Page Up/Down, the clicker.
- **Phone** (C6): portrait, the picture first and full width, two-part pictures stacked; Back and Next at 44 px.
- **Locked**: nothing beyond §7a.

## 6. The frame

| Tile / panel | Used? | Selected item (one large value) | List / contents |
|---|---|---|---|
| Steps | yes | the step's title | the 6 steps of §4a |
| The picture | yes | the key reading of §3, where there is one | the parts of §3 |
| Controls | no | — | — |

## 7. Thinking, not watching

- **7a. The PLAN's ASK**: It fires at s4; s5 is its answer. It is quoted verbatim in §1.
- **7b. Prediction points on the bench**: none beyond the ASK.
- **7c. After the reveal** (B10): the PLAN's own explain or items, over the answer; in Study, done means answered.
- **7d. Teacher tip** (B20; ours):
  - EN: *At 13.5 MHz the input still passes 71 % of the amplitude: that is what −3 dB means, so the frequencies between arrive nearly whole. Card 5 says why half the rate is the limit; here it is enough that the rate is far below the bandwidth. The course’s own converter model is alike: 1 kΩ and 10 pF alone give 16 MHz.*
  - FR: *À 13,5 MHz, l’entrée laisse encore passer 71 % de l’amplitude : c’est ce que veut dire −3 dB, donc les fréquences intermédiaires arrivent presque entières. La carte 5 dit pourquoi la limite est la moitié de la cadence ; ici, il suffit de voir que la cadence est très inférieure à la bande passante. Le modèle de convertisseur du cours est semblable : 1 kΩ et 10 pF seuls donnent 16 MHz.*
- **7e. Explore** (B11): none

## 8. Faithfulness (the quality bar)

500 kHz is half of 1 MS/s ✓; 1/(2π × 1 kΩ × 10 pF) = 15.9 MHz ✓; −3 dB is 0.707 ✓. The scale is logarithmic and labelled.

**Sources**: the sampling theorem and the Butterworth response are textbook results, recomputed here; the course’s converter (12 bits, 3.3 V, truncating, 0.806 mV per LSB) is `course-accuracy.md` §3. The two lines: Analog Devices AD7476A data sheet, Rev. F, pp. 3–4 (**read in the original 2026-12-23**): successive approximation, 12 bits, throughput rate 1 MSPS maximum, full-power bandwidth 13.5 MHz typical at 3 dB, 2 MHz at 0.1 dB. The part is cited here only.

- [x] **Simplification, and what the room is told**: An extract of ours with real values, not a photograph of a page.

**A1–A8**: A1 ✓ (recomputed in Node, above); A2 ✓ (the course's models); A3 ✓; A4 ✓ (U029's cross-reference check); A5 ✓ (the yaml's time scale); A6 ✓ (the stage's notes, §3); A7 ✓ (F1–F13 applied and re-checked 2026-12-23; sources above); A8 ✓.

## 9. Faults and non-ideal behaviour

*None in the PLAN.*

## 10. Accessibility, legibility and print

- **Wall** (C2): 32 pt and 7:1 for everything the room reads; checked at 1920 × 1080 and 1024 × 768, EN and FR. **Reduced motion** (C3): every step lands whole.
- **Colour** (C4): every coloured part carries its words. Checked under protanopia, deuteranopia and tritanopia. **Keyboard** (C5): Next and Back.
- **Print** (C8): the still of the last step, and of the step that asks.
- **Languages**: titles, labels and tips in `en` and `fr` (the French is our draft). Units are not translated.

## 11. Assets to make or source

| Asset | Format | Made by | Status |
|---|---|---|---|
| the two lines, the scale, six stops | rate-and-bandwidth | the Benches lane, from §3 | asked by crossing 2890 |
| Stills of every step, EN and FR | PNG | the Benches lane | after the build |
| The card's `bench` block in `en.md` | YAML | this project | once the block's spelling is known |

## 12. Bench capabilities this needs

**Exists**, as far as we can tell: a tour with spotlights. The drawing is the work.

## 13. Stand-in for the lecture

The brief page's drawing as a still per step (`p2`), live there with its controls. It is a schematic of the finished work, in English only.

## 14. Findings for the owner

None open.

## 15. Acceptance: how we know it is built right

- No maker’s or part’s name anywhere.
- The coloured band does not show before the flash is answered.
- The run matches §4 on the wall, the presenter's window and Study Mode, step for step, with §8's numbers.
- B1, B5, B6, B7, B8, B9, B12, B16 and C1–C8 checked on the built bench; ExSight's definition of done (E1–E6).
- The stand-in (§13) checked on the lecture laptop before the day.
