---
id: U031
title: Bench specs for D3·040 — True RMS on an MCU vs on a meter
status: in-progress
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day03/040-true-rms/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D3·040 (40 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Predict–observe–explain ×3, Plot Bench ×2, Equation Bench ×2, Coding Bench ×1, Numeric answer ×1, Draw Bench ×1, Flash quiz ×1, Figure Bench ×1, Checkpoint ×1.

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

- 2026-12-23: loaded; nothing done yet. U030 is finished and archived.
- 2026-12-23: crossings listed from the worktree (next free id 2899). One open to us, **2898** (adc-sampler 0.2.0 released with the four-channel stage for D1·070 card 5; *"Nothing is asked of you now"*; the bench itself not released, a second crossing will say so): left open, reported to the owner.
- 2026-12-23: **A1–A7 run on D3·040**; the module's main numbers hold; nine findings **D3·040-F1 … F9 open** in `ACCURACY.md` (F1 rounded codes, F6 the firmware must drop the mean for the PWM comparison). Brief built and checked in the browser (desktop and phone, no console errors): `bench-work/previews/u031-preview.html`, seven live cards, decisions F1–F9 and D1–D5, six-gate report. Time: about 39 of 40 min (Flow 1,480 words).
- **Next:** wait for the owner's decisions (the page's feedback: `window.u031Feedback()` at http://localhost:8795/u031-preview.html, or the chat). Then apply F1–F9 to `notes/Day03/040-true-rms/en.md` and `transcript.en.md`, mark them applied in `ACCURACY.md` (DAY23-F1's D3·040 entry too), write the seven specs `D3-040-01 … 07` (generator pattern: U030's handoff notes), list them in `bench-work/README.md`, raise the crossings to Benches (Coding `true-rms`, Maths graphs for cards 2 and 5, Equation cards 4 and 6, Figure card 7; Draw `half-wave-mean` is reused), then close U031 and load U032 (D3·050). Before card 7's spec: read a true-RMS handheld meter's data sheet for the crest-factor and bandwidth lines (the page's figures are illustrative).
