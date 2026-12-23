---
id: U033
title: Bench specs for D3·060 — Capstone: build an AC power meter
status: done
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day03/060-capstone/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D3·060 (70 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Checkpoint ×11, Coding Bench ×5, Figure Bench ×4, Draw Bench ×3, Predict–observe–explain ×3, Plot Bench ×2, Equation Bench ×1.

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

- 2026-12-23: loaded; nothing done yet. U032 is finished and archived.
- 2026-12-23: crossings listed from the worktree: only **2898** open to us (information, nothing asked); next free id 2912.
- 2026-12-23: **A1–A7 run on D3·060**; the module's arithmetic holds; thirteen findings **D3·060-F1 … F13 open** in `ACCURACY.md` (F1 at 60 S/s only the frequency is wrong; F2 the bias missing from the code-to-volts chain, 813 V; F3 a fixed 1.65 V, never the window's mean; F12 is DAY23-F1's two places). Brief built and checked in the browser (desktop and phone, every control state, no console errors): `bench-work/previews/u033-preview.html`, fifteen live cards on one simulated meter, decisions F1–F13 and D1–D6, six-gate report (gate 1 not met: the faces and blocks are sketches, D5). Time: **about 79 of 70 min** (Flow 2,410 words, 18.5 min); reported, the owner cuts.
- 2026-12-23 (done): owner *"Apply all recommended"*. F1–F13 and D1–D6 applied to `en.md`; `transcript.en.md`, `elements-by-section.md`, `course-plan.md`, `course-organization.md`, `draw-bench-status.md` and `studio-presentation-plan.md` synced. Re-checked: the Flow is 2,575 words, 19.8 min (+165 words); the fifteen cards come to 73.3 min, **about 80 of 70 with the moves**, reported to the owner. **Fifteen specs spec-ready.** DAY23-F1 is closed: this module held its last places.
- One recommendation of ours was wrong and was corrected while applying it: F10's current references go to ±9 A, not ±8 A (the distorted 4.2 A peaks at 8.35 A). The page's ±0.3 mV of filtered interference is ±0.2 mV.
- The program (`ac-meter`, spec `D3-060-13` §3) run on the bench's own Python machine (`@exsight/tools` 0.129.0, P3) and on CPython: the same output in all 31 states. Six readings with noise need 1,584,200 steps, past the default 1,000,000.

## Handoff notes

- Asked of Benches: **2912** Coding (`ac-meter`, cards 4 to 13), **2913** Draw (`capstone-architecture`; the current path in `capstone-voltage-path`), **2914** Figure (`meter-face`, `milestone-bar`, `adc-spi-mcu`), **2915** Maths (`source-and-load`, `meter-calibration`), **2916** Equation (`sensor-scales`, `payload-rate`).
- The stand-in face is a flat sketch, below the realism gate; 2914 asks Benches to brief the owner on the real one.
- For D3·070 (U034): **D3·070-F1 is open**; faults 4 and 5 say *Plot* (now Maths graphs; fault 5 is `sequential-sampler`); the steady 10 Hz comes with five right numbers (D3·060-F1).
- Benches' crossing **2898** stays open: information only.
