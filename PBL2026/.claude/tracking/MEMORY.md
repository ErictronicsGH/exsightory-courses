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
- 2026-12-23: crossings listed: nothing owed. Accuracy check A1–A7 run; **F1–F11 open** in `ACCURACY.md`. Brief built and checked (EN, desktop and phone): `bench-work/previews/u028-preview.html` (eleven accuracy points, D1–D5; feedback read with `u028Feedback()`). No spec written, `en.md` unchanged.
- Sources read as search extracts only, to be read in the original before the specs cite them: Tektronix probe tables (8–13 pF ×10, 100 pF ×1), Huber+Suhner RG-58 (101 pF/m), Teledyne LeCroy ground leads (10–20 nH spring, over 200 nH long lead), the trimmer's place (Teledyne LeCroy, Wikipedia *Test probe*). The 1 nH/mm rule was **not** found in a source yet.
- **Next:** wait for the owner's choices. Then apply them to `en.md`, sync `transcript.en.md`, `elements-by-section.md` and `course-plan.md` (S70), re-check A1–A7, write the six specs, list them in `bench-work/README.md`, and ask Benches by crossing: D2 one Draw library (×10 / plain cable), D3 three Maths works, D1 the scope pictures.
