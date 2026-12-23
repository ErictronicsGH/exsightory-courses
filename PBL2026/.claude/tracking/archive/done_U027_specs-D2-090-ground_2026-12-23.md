---
id: U027
title: Bench specs for D2·090 — Ground as an impedance: returns, loops and differential sensing
status: done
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

- [x] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [x] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [x] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [x] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [x] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [x] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress

- 2026-12-23: loaded. Crossings listed: nothing owed (2869, 2876–2879 still open with Benches).
- 2026-12-23: accuracy check A1–A7 run; **F1 and F3–F12 open** in `ACCURACY.md`. Brief built and checked (EN, desktop and phone): `bench-work/previews/u027-preview.html` (eleven accuracy points, D1–D4; feedback read with `u027Feedback()`). No spec written, `en.md` unchanged.
- Read for it: SBAS444E §5.3, §7.3.1, §9.1.1–9.1.2 (no negative voltage on any input). `ground-return` 0.1.0 is released and has every setting cards 1, 2 and 4 need (`meter: ground-to-ground | sensor | differential`, `counts`, `hide`), except the track's rating.
- 2026-12-23 (done): owner *"Apply all recommended"*. F1, F3–F12 and D1–D4 applied; re-checked (Flow 1,058 words, 8.1 min; about 22 of 40 min). Panel and planning files synced. **Four specs spec-ready.**

## Handoff notes

- Asked of Benches: **2880** `ground-loop` (card 3), **2881** `ground-counts` (card 2), **2882** `single-or-differential` (card 4). Told: **2883**, `trace-cu-0r5mm` says 1.3 A where its own formula gives 1.45 A.
- **Not done:** the `ground-return` sequences of cards 1, 2 and 4 are written as stops in the specs, computed with the library's `model.js` but **never played**; play them once a course can use Animation 0.39.0.
- Not read in the original: IPC-2221 (the formula is as commonly published). The 100 mV and 0.2 Ω of card 3 are example values of ours.
- Card 1's vote is asked with the load off, about the load on; the scene hides both readings until s3.
