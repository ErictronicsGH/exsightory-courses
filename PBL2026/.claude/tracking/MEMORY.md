---
id: U032
title: Bench specs for D3·050 — Power on an MCU: real, reactive, and the phase-error trap
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day03/050-power/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D3·050 (45 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Plot Bench ×3, Predict–observe–explain ×3, Numeric answer ×2, Draw Bench ×1, Figure Bench ×1, Coding Bench ×1, Checkpoint ×1.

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

- 2026-12-23: loaded; nothing done yet. U031 is finished and archived.
- 2026-12-23: crossings listed from the worktree: only **2898** open to us (information, nothing asked); next free id 2906.
- 2026-12-23: **A1–A7 run on D3·050**; the module's numbers hold; twelve findings **D3·050-F1 … F12 open** in `ACCURACY.md` (F1 the resistive check cannot see the delay: 0.9995; F2 *that error* must be the angle; F10 is DAY23-F1's two places). Brief built and checked in the browser (desktop and phone, no console errors): `bench-work/previews/u032-preview.html`, six live cards, decisions F1–F12 and D1–D5, six-gate report. Time: about 43 of 45 min (Flow 1,831 words).
- **Waiting for the owner's decisions** (page or chat). **Next, once decided:** apply them to `en.md`, sync `transcript.en.md`, `elements-by-section.md`, `course-plan.md`, `draw-bench-status.md`; re-check; write six specs `D3-050-01 … 06`; crossings to Benches (Maths: three graphs; Draw: the power triangle; Figure: the MUX timeline; Coding: `power`; Equation: the worked example of card 2). To source for the specs (A7): MCUs with two converters triggered together; phase calibration at a power factor of 0.5; which supplies draw the pulsed current. The program must use the corrected voltage in V_RMS too, or a corrected resistive load still prints 0.9995.
- If F1 or F9 is applied, look at D3·060 and D3·070 for the same check when their units open.
