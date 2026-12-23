---
id: U027
title: Bench specs for D2·090 — Ground as an impedance: returns, loops and differential sensing
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day02/090-ground/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D2·090 (40 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Electronics Bench ×4, Circuit predict ×2, Equation Bench ×1, Numeric answer ×1, Draw Bench ×1, Checkpoint ×1.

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

- 2026-12-23: loaded; nothing done yet. U026 is finished and archived.
- **Next:** list the crossings (from the worktree), then run A1–A7 on D2·090 before its brief. Known already: **D2·090-F1 is open** in `ACCURACY.md`; *"this morning"* (DAY23-F1: S23, S51 and four places in the Flow);
  D2·090-F2 is applied. Card 1 and others name the Electronics Bench, which is deferred, while the `ground-return` Animation scene (D2·030, answer 2790) is this module's centrepiece too: reuse it.
  The brief's pattern is `bench-work/previews/u026-preview.html`.
