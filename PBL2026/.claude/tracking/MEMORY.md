---
id: U033
title: Bench specs for D3·060 — Capstone: build an AC power meter
status: in-progress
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

- [ ] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [ ] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [ ] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [ ] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [ ] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [ ] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress

- 2026-12-23: loaded; nothing done yet. U032 is finished and archived.
- 2026-12-23: crossings listed from the worktree: only **2898** open to us (information, nothing asked); next free id 2912.
- 2026-12-23: **A1–A7 run on D3·060**; the module's arithmetic holds; thirteen findings **D3·060-F1 … F13 open** in `ACCURACY.md` (F1 at 60 S/s only the frequency is wrong; F2 the bias missing from the code-to-volts chain, 813 V; F3 a fixed 1.65 V, never the window's mean; F12 is DAY23-F1's two places). Brief built and checked in the browser (desktop and phone, every control state, no console errors): `bench-work/previews/u033-preview.html`, fifteen live cards on one simulated meter, decisions F1–F13 and D1–D6, six-gate report (gate 1 not met: the faces and blocks are sketches, D5). Time: **about 79 of 70 min** (Flow 2,410 words, 18.5 min); reported, the owner cuts.
- **Next:** wait for the owner's choices on the brief (page boxes, or the chat). Then apply them to `en.md` and sync `transcript.en.md`, `elements-by-section.md`, `course-plan.md`, `course-organization.md` and `draw-bench-status.md`; re-check A1–A7; write the specs, one per bench card (all fifteen show one); run `ac-meter` on the bench's own Python machine as `power` was (`D3-050-06` §8), with the corrected voltage in V_RMS too; ask Benches by crossing. The page's engine (`win`, `freq`, `meter`) is the model to port: 5 A RMS → ±0.8 V, 0.1131 V per ampere, 60° loads.
