---
id: U033
title: Bench specs for D3·060 — Capstone: build an AC power meter
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day03/060-capstone/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D3·060 (70 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Checkpoint ×11, Coding Bench ×5, Figure Bench ×4, Draw Bench ×3, Predict–observe–explain ×3, Plot Bench ×2, Equation Bench ×1.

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

- 2026-12-23: loaded; nothing done yet. U032 is finished and archived.
- **Next:** list the crossings (from the worktree: 2907–2911 went out on 2026-12-23; 2898 is information only), then run A1–A7 on D3·060 before its brief. Known already: *"This morning"* at 248 and 282 (S71, DAY23-F1); the timing card's *"050 Plot"* is now the Maths graph `sequential-sampler`; the program `power` (spec `D3-050-06`) is what `ac-meter` grows from, with the corrected voltage in V_RMS too; D3·040's 12.5 A per volt against this module's *"5 A → ±0.8 V"*; the room must be told RMS or peak; a resistive load cannot show the V-to-I delay (0.9995). The brief's pattern is `bench-work/previews/u032-preview.html`.
