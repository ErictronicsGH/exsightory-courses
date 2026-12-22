---
id: U022
title: Bench specs for D2·040 — Oversampling, dither and digital filtering
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day02/040-oversampling/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D2·040 (40 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Coding Bench ×6, Predict–observe–explain ×5, Numeric answer ×2, Flash quiz ×1, Equation Bench ×1, Analogy ×1.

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
- 2026-12-22: loaded after U021. Not started. **Start by listing the crossings** (2778, 2781, 2788, 2789, 2790 await
  Benches), then run A1–A7 on D2·040 (`ACCURACY.md` already holds **D2·040-F2**, from U021: its `bobble` rounds, the
  course's converter truncates), then **brief the owner** on `bench-work/previews/u022-preview.html` and wait for
  direction. D2·040 reuses U021's converter model and its Coding work `noise-bobble` (specs D2-030-01, 02, 05): read
  them before specifying; the chattering relay of D2·030 card 2 (seed S53) is harvested here.
- 2026-12-22 (later): crossings listed (nothing owed; 2778, 2781, 2788, 2789, 2790 still open with Benches). **A1–A7 run on
  D2·040**: the arithmetic holds; F3–F13 logged beside F1 and F2, **all thirteen open** in `ACCURACY.md`. **Brief sent**:
  `bench-work/previews/u022-preview.html` (live sketches, F1–F13, D1–D4 with recommendations, six gates), checked in the
  browser pane. About 26 of 40 min. `en.md` is untouched and no spec is written. **Waiting for the owner's direction**: the
  chat, or `u022Feedback()` on the page (a button lights only when pressed; `F2:choice` = 1 is the recommendation).
  Then: apply the decisions to `en.md`, sync `transcript.en.md`, `elements-by-section.md` and `course-plan.md`, re-check
  A1–A7, and write seven specs (Coding works `oversample` and `filters` on `noise-bobble`'s converter; card 2 a Maths Graph).
  F5, if taken, also touches D3·070.
