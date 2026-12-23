---
id: U034
title: Bench specs for D3·070 — Wrap-up: staged faults, the checklist and Q&A
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day03/070-wrap-up/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D3·070 (35 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Figure Bench ×2, Checkpoint ×2, Benches already used ×1, Predict–observe–explain ×1, Poll ×1, Q&A ×1, Draw Bench ×1.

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

- 2026-12-23: loaded; nothing done yet. U033 is finished and archived.
- **Next:** list the crossings (from the worktree: 2912–2916 went out on 2026-12-23; 2898 is information only), then run A1–A7 on D3·070 before its brief. Known already: **D3·070-F1 is open** (*"less than an LSB of noise"* against D2·040's *"about half an LSB RMS or more"*, three places); faults 4 and 5 and the TOOL line say *Plot* (now Maths graphs; fault 5 is `sequential-sampler`, D3-050-05); fault 4's steady 10 Hz comes beside five right numbers on a sine (D3·060-F1); S4 says *"On the first morning"* (l. 278: every day starts at 12:00 GMT); the closing drawing is the Day 1 path. The brief's pattern is `bench-work/previews/u033-preview.html`. This is the last module: afterwards D1·040-F1 is the only other open accuracy finding, and it blocks publishing.
