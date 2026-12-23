---
id: U030
title: Bench specs for D3·030 — Sampling instants: timing and jitter
status: done
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day03/030-sampling-instants/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D3·030 (30 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Predict–observe–explain ×2, Draw Bench ×1, Plot Bench ×1, Poll ×1, Coding Bench ×1, Equation Bench ×1, Checkpoint ×1.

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

- 2026-12-23: loaded; nothing done yet. U029 is finished and archived.
- 2026-12-23: crossings listed from the worktree: nothing owed (25 answered stay answered; next free id 2893). **A1–A7 run on D3·030**: card 4’s numbers all hold; six findings, **D3·030-F1 – F6, open** in `ACCURACY.md` (F1: “above 0.7 V” gives 2.9 %, the 6.6 % needs \|v\| > 0.7; F2: “half a percent” needs accumulating intervals; F3: nothing is swept; F4: the statement’s “so”; F5 and F6: bench captions). **Brief sent**: `bench-work/previews/u030-preview.html` (four cards live, F1–F6 and D1–D4 with choices, six-gate report; checked in the browser at desktop and phone width, console clean). Draw’s `sampling/loop-or-timer-sampling` already has cards 1 and 4 (steps assumed, loop, reads, drift, timer; no time scale).
- 2026-12-23 (done): owner *"Apply all recommended"*. F1–F6 and D1–D4 applied to `en.md`; `transcript.en.md` and the planning files synced (card 2 is a Maths Bench graph; the Flow’s *“on the Plot bench”* now says *“on the Maths Bench”*, a consequence of D2). Re-checked: the Flow is 990 words, 7.6 min (+28 words); the four cards come to 20.3 min, about 22 of 30 with the moves. **Four specs spec-ready.**
- Card 3’s program (`jitter-rms-run`, in spec `D3-030-03` §3) run on the bench’s own Python machine (`C:\ExSightory\src\es-tools\dist\code\python-machine.js`, `@exsight/tools` 0.129.0, profile P3) and on CPython 3.15.0: the same output in the eight states of the walk. It needs the step budget at its ceiling (36.9 million steps at 256 windows of random timing), hence four readings a run.
- A7 for *“tens of nanoseconds”*: the STM32F103 datasheet’s regular-trigger latency (2 periods of the ADC clock, 0.143 µs at 14 MHz; one period is 71 ns), **read on third-party copies only**, said so in spec `D3-030-04` §8.

## Handoff notes

- Asked of Benches: **2894** Draw (a time scale with real durations on `sampling/loop-or-timer-sampling`, which exists and serves cards 1 and 4; three questions), **2895** Maths (`jittered-samples`), **2896** Coding (`jitter-rms`; the step budget and recorded output are its first question), **2897** Equation (`slope-times-lateness`, a logarithmic graph; a Maths graph serves if Equation cannot). 2893 was taken by another lane.
- For D3·050 (U032): its S73 harvest says *“This morning”* (the time of day depends on where each person is); S73’s product is *slope times lateness*, and the 100 µs / 31.4 mV pair of cards 2 and 4 is the number the room saw.
- For D3·040 (U031): the samples it starts from are evenly spaced (this module’s transition); card 3 here already computes an RMS over 500 samples of a 50 Hz sine at 200 µs (five whole cycles), against 0.7071 V.
- The spec generator’s pattern held: sections 5, 6 and 10 shared, the rest per card; the statement and PLAN quoted from `en.md` by script; a Coding spec’s numbers are the program’s own printed output.
