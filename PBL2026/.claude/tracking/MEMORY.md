---
id: U029
title: Bench specs for D3·020 — Conditioning AC for the ADC: bias, aliasing and the anti-alias filter
status: in-progress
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

- [ ] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [ ] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [ ] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [ ] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [ ] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [ ] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress

- 2026-12-23: loaded; nothing done yet. U028 is finished and archived.
- 2026-12-23: crossings listed: nothing owed. Accuracy check A1–A7 run; **F1–F13 open** in `ACCURACY.md`. Brief built and checked (EN, every control state, desktop and phone): `bench-work/previews/u029-preview.html` (thirteen accuracy points, D1–D4; feedback read with `u029Feedback()`). No spec written, `en.md` unchanged.
- Draw’s `sampling/frequency-folding` serves card 7 as it is (tones at 0.3, 0.7 and 1.3 f_s: 3, 7, 13 kHz at 10 kHz).
- **Next:** the owner’s decisions. Then apply them (`en.md`, `transcript.en.md`, planning files, the AC document’s §9.2 figure), re-check, write ten specs, and send crossings for Maths, Equation, Figure, Animation and Draw. Before card 2’s spec, read 1 MS/s and 13.5 MHz in the original AD7476A datasheet (so far only a search extract). S71 and S72’s harvests (*“this morning”*, D3·060 and D3·040) belong to DAY23-F1 in those units.
