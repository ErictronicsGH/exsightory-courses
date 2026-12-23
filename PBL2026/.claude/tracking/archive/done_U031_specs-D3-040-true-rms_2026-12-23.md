---
id: U031
title: Bench specs for D3·040 — True RMS on an MCU vs on a meter
status: done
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

- [x] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [x] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [x] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [x] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [x] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [x] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress

- 2026-12-23: loaded; nothing done yet. U030 is finished and archived.
- 2026-12-23: crossings listed from the worktree (next free id 2899). One open to us, **2898** (adc-sampler 0.2.0 released with the four-channel stage for D1·070 card 5; *"Nothing is asked of you now"*; the bench itself not released, a second crossing will say so): left open, reported to the owner.
- 2026-12-23: **A1–A7 run on D3·040**; the module's main numbers hold; nine findings **D3·040-F1 … F9 open** in `ACCURACY.md` (F1 rounded codes, F6 the firmware must drop the mean for the PWM comparison). Brief built and checked in the browser (desktop and phone, no console errors): `bench-work/previews/u031-preview.html`, seven live cards, decisions F1–F9 and D1–D5, six-gate report. Time: about 39 of 40 min (Flow 1,480 words).
- 2026-12-23 (done): owner *"Apply all recommended"*. F1–F9 and D1–D5 applied to `en.md`; `transcript.en.md`, `elements-by-section.md` and `course-organization.md` synced (the Flow's two *"On the Plot bench"* now say *"On the Maths Bench"*, D2). Re-checked: the Flow is 1,583 words, 12.2 min (+103 words, not the brief's 70); the seven cards come to 37.2 min, **about 40 of 40 with the moves: no slack**. **Seven specs spec-ready.**
- The program (`true-rms-run`, spec `D3-040-01` §3) run on the bench's own Python machine (`@exsight/tools` 0.129.0, profile P3) and on CPython 3.15.0: the same output in the ten states cards 1, 2 and 6 use.
- A7 for card 7: a real true-RMS handheld's manual and data sheet read on the maker's own domains (spec `D3-040-07` §8). It states no bandwidth, only accuracy bands ending at 1 kHz; the spec's table replaces the brief page's illustrative one.

## Handoff notes

- Asked of Benches: **2901** Coding (`true-rms`, cards 1, 2, 6), **2902** Maths (`rms-window`, `pwm-two-readings`), **2903** Equation (`form-factor`, `dc-and-ac`), **2904** Figure (`two-meters`). Card 3 reuses Draw's `half-wave-mean` (steps axis, half-cycle, mean).
- Crossing **2898** (Benches: adc-sampler 0.2.0 has D1·070 card 5's eight stops as settings) stays in `open/`: nothing is asked; the bench's release will come as a second crossing, and then the card's `bench` block can be written.
- For D3·050 (U032): S73's harvest and one more line say *"This morning"* (DAY23-F1). For D3·060 (U033): the 12.5 A per volt (10 A peak on 0.8 V) in the current buffer is our example; the capstone has I_pk as a slider.
- Specs come from a generator (shared sections 5, 6, 10; the statement and PLAN quoted from `en.md` by script).
