---
id: U026
title: Bench specs for D2·080 — Isolation and electrical safety
status: done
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

- [x] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [x] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [x] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [x] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [x] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [x] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress

- 2026-12-23: accuracy check A1–A7 run; F1–F9 and D2·090-F2 logged **open** in `ACCURACY.md`. Brief built and checked: `bench-work/previews/u026-preview.html` (F1–F9, 090-F2, D1–D4; feedback read with `u026Feedback()`). No spec written, `en.md` unchanged.
- Crossings listed: nothing owed; the 25 answers are Benches' (none new acted on).
- Sources not read in the original: IEC 60479-1 thresholds, IEC 61010 transient table (secondary sources only). No threshold goes on the wall until the owner has the standard.
- 2026-12-23 (done): owner *"Apply all recommended"*. F1–F9 and D1–D4 applied to D2·080, F2 of D2·090 to D2·090; re-checked (Flow 1,395 words, 10.7 min; about 29 of 35 min).
  Panel, elements, course-plan, course-organization, studio-presentation-plan and draw-bench-status synced. **Five specs spec-ready.** Card 6 deferred (Electronics).
  Asked of Benches: **2876** `isolation-barrier` (cards 2, 3, 4), **2877** `body-current` (card 1), **2878** `cat-locations` (card 5), **2879** does `overpower` still exist (card 6).
- **Left to the owner before delivery:** read IEC 60479-1 (shock thresholds) and the current IEC 61010 transient table; both rest on secondary sources.
