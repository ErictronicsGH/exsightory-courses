---
id: U028
title: Bench specs for D3·010 — Parasitic C and L: what probes and wiring add
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day03/010-parasitics/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D3·010 (35 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Plot Bench ×3, Predict–observe–explain ×3, Draw Bench ×2, Figure Bench ×1, Poll ×1, Checkpoint ×1.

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

- 2026-12-23: loaded; nothing done yet. U027 is finished and archived.
- **Next:** list the crossings (from the worktree), then run A1–A7 on D3·010 before its brief. Known already: *"This morning"* at l. 47 (DAY23-F1). Its opening recalls D2·090 (ground is an impedance): check it against the text as corrected on 2026-12-23.
  The brief's pattern is `bench-work/previews/u027-preview.html`.
