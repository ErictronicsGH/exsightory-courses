---
id: U030
title: Bench specs for D3·030 — Sampling instants: timing and jitter
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day03/030-sampling-instants/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D3·030 (30 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Predict–observe–explain ×2, Draw Bench ×1, Plot Bench ×1, Poll ×1, Coding Bench ×1, Equation Bench ×1, Checkpoint ×1.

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

- 2026-12-23: loaded; nothing done yet. U029 is finished and archived.
- 2026-12-23: crossings listed from the worktree: nothing owed (25 answered stay answered; next free id 2893). **A1–A7 run on D3·030**: card 4’s numbers all hold; six findings, **D3·030-F1 – F6, open** in `ACCURACY.md` (F1: “above 0.7 V” gives 2.9 %, the 6.6 % needs \|v\| > 0.7; F2: “half a percent” needs accumulating intervals; F3: nothing is swept; F4: the statement’s “so”; F5 and F6: bench captions). **Brief sent**: `bench-work/previews/u030-preview.html` (four cards live, F1–F6 and D1–D4 with choices, six-gate report; checked in the browser at desktop and phone width, console clean). Draw’s `sampling/loop-or-timer-sampling` already has cards 1 and 4 (steps assumed, loop, reads, drift, timer; no time scale).
- **Next:** wait for the owner’s choices (read them back with `u030Feedback()` on the page, or from the chat). Then apply the chosen wording to `en.md` and sync `transcript.en.md`, re-run A1–A7 on the applied text, mark F1–F6 applied, write the four specs (`D3-030-01` … `-04`) and list them in `bench-work/README.md`, and raise the crossings from id 2893 on (Draw: a time scale on `loop-or-timer-sampling`; Maths: the jittered-samples graph and card 4’s graph; Coding: `jitter-rms`). Before the spec for card 4, read a microcontroller datasheet’s trigger latency for “tens of nanoseconds” (A7). For U032: D3·050’s S73 harvest says “This morning”.
