---
id: U029
title: Bench specs for D3·020 — Conditioning AC for the ADC: bias, aliasing and the anti-alias filter
status: done
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day03/020-ac-conditioning-and-aliasing/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D3·020 (45 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Plot Bench ×4, Predict–observe–explain ×3, Numeric answer ×2, Flash quiz ×2, Equation Bench ×2, Draw Bench ×2, Figure Bench ×1, Analogy ×1, Checkpoint ×1.

## Acceptance criteria

- [x] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [x] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [x] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [x] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [x] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [x] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress

- 2026-12-23: loaded; nothing done yet. U028 is finished and archived.
- 2026-12-23: crossings listed: nothing owed. Accuracy check A1–A7 run; **F1–F13 open** in `ACCURACY.md`. Brief built and checked (EN, every control state, desktop and phone): `bench-work/previews/u029-preview.html` (thirteen accuracy points, D1–D4; feedback read with `u029Feedback()`). No spec written, `en.md` unchanged.
- Draw’s `sampling/frequency-folding` serves card 7 as it is (tones at 0.3, 0.7 and 1.3 f_s: 3, 7, 13 kHz at 10 kHz).
- 2026-12-23 (done): owner *"Apply all recommended"*. F1–F13 and D1–D4 applied; re-checked (Flow 2,503 words, 19.3 min; about 44 of 45 min, no real slack). The project document's §9.2 figure corrected to 2.65 V. Panel and planning files synced. **Ten specs spec-ready.**
- Read in the original: Analog Devices AD7476A data sheet, Rev. F, pp. 3–4 (1 MSPS maximum; 13.5 MHz typical at 3 dB; successive approximation).

## Handoff notes

- Asked of Benches: **2889** Maths (`bias-window`, `sampling-a-sine`, `alias-fold`, `filter-attenuation`, with six questions), **2890** Figure (`rate-and-bandwidth`), **2891** Animation (`looks-per-day`), **2892** Draw (`filter-before-the-sampler`, `capstone-voltage-path`; `frequency-folding` serves as it is).
- For D3·060: `capstone-voltage-path` leaves room for the current path; the S71 harvest still says *"this morning"* (DAY23-F1). For D3·040: S72 likewise. For D3·050: both channels need the same anti-alias filter (a first-order 1 kHz one turns 50 Hz by 2.9°).
- The spec generator's pattern: sections 5, 6 and 10 are shared text; everything else is written per card.
