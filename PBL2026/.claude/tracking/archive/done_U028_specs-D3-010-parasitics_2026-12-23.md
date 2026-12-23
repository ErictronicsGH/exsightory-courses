---
id: U028
title: Bench specs for D3·010 — Parasitic C and L: what probes and wiring add
status: done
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

- [x] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [x] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [x] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [x] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [x] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [x] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress

- 2026-12-23: loaded; nothing done yet. U027 is finished and archived.
- 2026-12-23: crossings listed: nothing owed. Accuracy check A1–A7 run; **F1–F11 open** in `ACCURACY.md`. Brief built and checked (EN, desktop and phone): `bench-work/previews/u028-preview.html` (eleven accuracy points, D1–D5; feedback read with `u028Feedback()`). No spec written, `en.md` unchanged.
- 2026-12-23 (done): owner *"Apply all recommended"*. F1–F11 and D1–D5 applied; re-checked (Flow 1,433 words, 11.0 min; about 28 of 35 min). Panel and planning files synced. **Six specs spec-ready.**
- Read in the original: Tektronix *ABCs of Probes*; Teledyne LeCroy *Passive Probe Ground Lead Effects*. RG-58’s 101 pF/m only as a search extract (the download failed).

## Handoff notes

- Asked of Benches: **2885** Draw (`probe-parasitics`, four changes; `wire-as-rlc` serves as it is), **2886** Maths (`wiring-reactance`, `probe-compensation`, `cable-edge`, `lead-ringing`, with six questions on what the graph can do), **2887** Figure (`two-sweeps`).
- Benches had already drawn `circuit-ideas` (Thévenin, wire as R, L, C, probe parasitics, wired-AND), `isolation`, `sampling`, `sensing`, `measurement-chain`: **look there before asking for a drawing.**
- Kept and noted, not a finding: card 4’s *"can barely charge in time"* (86 % at 50 kΩ), heard as *hardly*.
