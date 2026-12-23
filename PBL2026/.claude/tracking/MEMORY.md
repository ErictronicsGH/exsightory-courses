---
id: U025
title: Bench specs for D2·070 — AC as the quantity: RMS and crest factor
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day02/070-ac-quantity/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D2·070 (30 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Predict–observe–explain ×3, Plot Bench ×2, Draw Bench ×1, Equation Bench ×1.

## Acceptance criteria

- [ ] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [ ] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [ ] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [ ] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [ ] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [ ] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress

- 2026-12-23: A1–A7 run; every number holds; **F1–F9 open** in `ACCURACY.md`. **Brief ready: `bench-work/previews/u025-preview.html`**
  (served on 8795; choices in localStorage `u025:*`, read with `u025Feedback()`), with design questions D1–D4: card 2 as one Animation scene
  (two heated resistors, then v, v², mean, root); the same scene with a choice of shape for cards 3 and 4; `half-wave-mean` as Explore; the
  phasor as animation. Benches has an unreleased video, `rms-of-a-sine` (325 V, sine only): name it in the crossing as the starting point.
- 2026-12-23: Benches' answers 2778, 2781, 2790, 2800, 2804, 2805 recorded in the specs' §12; request 2853 answered (no circuit here names the library).
- **U024 (D2·060) is parked in the backlog on F12 alone**; the brief's last question asks it.
- **Next: the owner's choices** (F1–F9, D1–D4, F12). Then: apply to `en.md` (and D3·040 for F2), sync the companions, write the four specs
  (generator: the U024 specs are the pattern), send the crossing, close F12 and archive U024.
