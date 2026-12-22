---
id: U024
title: Bench specs for D2·060 — Lab: the DC chain end to end, ideal vs non-ideal
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day02/060-dc-lab/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D2·060 (25 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Electronics Bench ×2, Checkpoint ×2, Plot Bench ×2, Predict–observe–explain ×2, Flash quiz ×1, Coding Bench ×1, Multi-select ×1, Draw Bench ×1.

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

- 2026-12-22: loaded after U023. Not started. **Start by listing the crossings** (2778, 2781, 2788, 2790, 2793, 2794, 2799, 2800, 2801 await Benches),
  then run A1–A7 on D2·060, then **brief the owner** on `bench-work/previews/u024-preview.html` and wait. Watch for: DAY23-F1 (*"this morning"*, line 46); every
  code under the truncating converter (1241, 1284, 12, 2557); S55's answer against D2·050 card 8; the order scaled → calibrated (now the course's);
  whether calibrating at codes 12 and 2557 needs D2·040's half step; the uncertainty band against D1·020.
