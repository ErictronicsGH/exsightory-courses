---
id: U032
title: Bench specs for D3·050 — Power on an MCU: real, reactive, and the phase-error trap
status: done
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

- [x] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [x] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [x] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [x] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [x] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [x] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress

- 2026-12-23: loaded; nothing done yet. U031 is finished and archived.
- 2026-12-23: crossings listed from the worktree: only **2898** open to us (information, nothing asked); next free id 2906.
- 2026-12-23: **A1–A7 run on D3·050**; the module's numbers hold; twelve findings **D3·050-F1 … F12 open** in `ACCURACY.md` (F1 the resistive check cannot see the delay: 0.9995; F2 *that error* must be the angle; F10 is DAY23-F1's two places). Brief built and checked in the browser (desktop and phone, no console errors): `bench-work/previews/u032-preview.html`, six live cards, decisions F1–F12 and D1–D5, six-gate report. Time: about 43 of 45 min (Flow 1,831 words).
- 2026-12-23 (done): owner *"Apply all recommended"*. F1–F12 and D1–D5 applied to `en.md`; `transcript.en.md`, `elements-by-section.md`, `course-plan.md`, `course-organization.md` and `draw-bench-status.md` synced. Re-checked: the Flow is 1,920 words, 14.8 min (+89 words); the six cards come to 40.6 min, **about 44 of 45 with the moves**. **Six specs spec-ready.**
- The program (`power`, spec `D3-050-06` §3) run on the bench's own Python machine (`@exsight/tools` 0.129.0, `PY_PROFILES.P3`) and on CPython 3.15.0: the same output in 15 states and with three rows printed; at most 14,927 steps.

## Handoff notes

- Asked of Benches: **2907** Maths (`instantaneous-power`, `distorted-current`, `sequential-sampler`), **2908** Draw (`power-triangle`, six stops, nothing turns: M59n is no longer needed by this course), **2909** Figure (`mux-timeline`, or a setting of `adc-sampler`), **2910** Coding (`power`, cards 2, 3, 6), **2911** Equation (`power-triangle-worked`).
- Sources: Infineon AN-1179 read in full text. ST AN3116 and Analog Devices AN-1118 seen only in search excerpts (the second refuses automated reading); nothing on a surface depends on AN-1118.
- The program puts the corrected voltage into V_RMS too; with the raw one a corrected resistive load still prints 0.9995. `ac-meter` (D3·060) should do the same.
- For D3·060 (U033): *"This morning"* at 248 and 282 (S71, DAY23-F1); its timing card says *"The 050 Plot"*, now a Maths Bench graph; its current path joins `capstone-voltage-path` (2892). For D3·070 (U034): fault 5 says *Plot*, now `sequential-sampler`.
- Benches' crossing **2898** stays open: information only.
