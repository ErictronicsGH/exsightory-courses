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

- 2026-12-23: loaded. Crossings listed: nothing owed (2869, 2876–2879 still open with Benches).
- 2026-12-23: accuracy check A1–A7 run; **F1 and F3–F12 open** in `ACCURACY.md`. Brief built and checked (EN, desktop and phone): `bench-work/previews/u027-preview.html` (eleven accuracy points, D1–D4; feedback read with `u027Feedback()`). No spec written, `en.md` unchanged.
- Read for it: SBAS444E §5.3, §7.3.1, §9.1.1–9.1.2 (no negative voltage on any input). `ground-return` 0.1.0 is released and has every setting cards 1, 2 and 4 need (`meter: ground-to-ground | sensor | differential`, `counts`, `hide`), except the track's rating.
- **Next:** the owner's choices. Then apply them to `en.md` (sync `transcript.en.md`, `elements-by-section.md`, `course-plan.md`, `course-organization.md`, `studio-presentation-plan.md`, `draw-bench-status.md`), re-check, write the four specs, raise the crossings (`ground-loop` scene; the graph; the figure; and **tell Benches that `trace-cu-0r5mm` says 1.3 A where IPC-2221 gives 1.45 A**), and close D2·090's part of DAY23-F1.
