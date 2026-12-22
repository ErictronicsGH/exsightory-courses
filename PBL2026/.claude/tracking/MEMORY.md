---
id: U023
title: Bench specs for D2·050 — Scaling, calibration and the maths that loses your precision
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day02/050-calibration-and-maths/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D2·050 (35 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Draw Bench ×3, Predict–observe–explain ×3, Figure Bench ×2, Plot Bench ×2, Coding Bench ×2, Poll ×1, Equation Bench ×1, Checkpoint ×1, Numeric answer ×1, Analogy ×1, Multi-select ×1.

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
- 2026-12-22: loaded after U022. Not started. **Start by listing the crossings** (2778, 2781, 2788, 2789, 2790, 2793, 2794 await Benches),
  then run A1–A7 on D2·050, then **brief the owner** on `bench-work/previews/u023-preview.html` and wait for direction. Watch for: the
  truncating converter (does a conversion or a calibration there need D2·040's half step?), S54's harvest (*"a twenty-bit sum"*), S22, and old tool
  names (Plot and Equation are the Maths Bench's Graph; *"Firmware sandbox"* is the Coding Bench).
  Reuse D2·040's way of making specs: the PLAN quoted by script, programs run on `@exsight/tools`' Python machine before they are quoted.
