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
- **Next:** list the crossings (from the worktree: 2901–2904 went out on 2026-12-23; 2898 is information only), then run A1–A7 on D3·050 before its brief. Known already: S73's harvest and one more line say *"This morning"* (DAY23-F1); S73's product is *slope times lateness* (D3·030's 100 µs and 31.4 mV); D3·040 gave the voltage and current RMS from two 20-code buffers (spec `D3-040-01`) and hands off with *when each channel is sampled*. Look at Draw's `waveform-construction` (exists) for card 2. The brief's pattern is `bench-work/previews/u031-preview.html`.
