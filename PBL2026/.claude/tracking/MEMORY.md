---
id: U026
title: Bench specs for D2·080 — Isolation and electrical safety
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day02/080-isolation-and-safety/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D2·080 (35 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Poll ×2, Draw Bench ×2, Numeric answer ×2, Equation Bench ×1, Analogy ×1, Flash quiz ×1, Figure Bench ×1, Predict–observe–explain ×1, Electronics Bench ×1, Circuit predict ×1.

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

- 2026-12-23: accuracy check A1–A7 run; F1–F9 and D2·090-F2 logged **open** in `ACCURACY.md`. Brief built and checked: `bench-work/previews/u026-preview.html` (F1–F9, 090-F2, D1–D4; feedback read with `u026Feedback()`). No spec written, `en.md` unchanged.
- Crossings listed: nothing owed; the 25 answers are Benches' (none new acted on).
- Sources not read in the original: IEC 60479-1 thresholds, IEC 61010 transient table (secondary sources only). No threshold goes on the wall until the owner has the standard.
- **Next:** the owner's choices on the brief. Then apply them to `en.md`, sync `transcript.en.md`, `elements-by-section.md` and `course-plan.md`, re-check, write the specs (card 6 deferred if D4 is as recommended), and ask Benches for `isolation-barrier` by crossing.
