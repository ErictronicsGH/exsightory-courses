---
id: U023
title: Bench specs for D2·050 — Scaling, calibration and the maths that loses your precision
status: done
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

- [x] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [x] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [x] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [x] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [x] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [x] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress
- 2026-12-22: loaded after U022. Not started. **Start by listing the crossings** (2778, 2781, 2788, 2789, 2790, 2793, 2794 await Benches),
  then run A1–A7 on D2·050, then **brief the owner** on `bench-work/previews/u023-preview.html` and wait for direction. Watch for: the
  truncating converter (does a conversion or a calibration there need D2·040's half step?), S54's harvest (*"a twenty-bit sum"*), S22, and old tool
  names (Plot and Equation are the Maths Bench's Graph; *"Firmware sandbox"* is the Coding Bench).
  Reuse D2·040's way of making specs: the PLAN quoted by script, programs run on `@exsight/tools`' Python machine before they are quoted.
- 2026-12-22 (later): crossing 2789 answered by Benches and closed (the Maths Graph's missing features are their unit MTH19c, not started; a
  Maths work in a course card, M1/G3, is Core's and Studio's: told to the owner). **A1–A7 run on D2·050**; F1–F12 logged, **all twelve open**.
  **Brief sent**: `bench-work/previews/u023-preview.html` (F1–F12, D1–D3 with recommendations, six gates). About 31 of 35 min (Flow 2,657
  words, 20.4 min). `en.md` is untouched and no spec is written. **Waiting for the owner's direction**: the chat, or
  `u023Feedback()` on the page (choice 1 is the recommendation). Then: apply, sync the companions, re-check, write **ten specs** (every card but
  3), raise crossings (Graph for 4, 5, 7; Coding `two-point`, `four-ways` for 8, 11; Draw for 1, 6, 9; Figure for 2, 10). The system of
  cards 7 and 8 is 1.8 + 0.966 T + 0.0004 T² exactly. The Coding Bench runs Python only: no C machine.
- 2026-12-22 (decided, done): owner *"Apply all recommended"*. F1–F12 applied to `en.md` and re-checked (Flow 2,682 words, 20.6 min); D1–D3 taken.
  Panel, elements, course-plan, D2·040's path line and three Day 1 specs synced (filter → scale → calibrate). **Ten specs spec-ready** (28.6 of 35
  min; card 3 has no bench). Crossings **2799** (Coding `two-point`, `four-ways`), **2800** (Maths Graph for cards 4, 5, 7) and **2801**
  (`measurement-chain`: FIRMWARE's order) pushed. **The course's own to make**: two figure SVGs (cards 2, 10), a drawing (card 9), two layers
  on `every-stage` (cards 1, 6).
