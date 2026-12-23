---
id: U024
title: Bench specs for D2·060 — Lab: the DC chain end to end, ideal vs non-ideal
status: done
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

- [x] **Accuracy (blocking):** check A1–A7 of `.claude/standards/course-accuracy.md` run on the module before the brief and on everything produced; results in `tracking/ACCURACY.md`; **no open accuracy finding** on this module.
- [x] One spec per bench card, in the template's shape, named `D<day>-<module>-<card>-<slug>.md`.
- [x] Each spec gives the minutes on the bench, inside the module's budget, and says where they come from.
- [x] Each spec meets the quality bar: real values and units, the faithfulness checklist filled, the four views named.
- [x] Each spec's steps follow the card's Flow paragraph by paragraph; nothing in the owner's text is trimmed or reworded.
- [x] `bench-work/README.md` lists every new spec with bench, minutes and status.

## Out of scope

Building any bench or asset. Changing the owner's card text or Flow (report anything that looks wrong).

## Progress

- 2026-12-22: crossings listed: nothing new (2778, 2781, 2788, 2790, 2793, 2794, 2799, 2800, 2801 still await Benches).
- 2026-12-22: A1–A7 run; every number holds; **F1–F11 open** in `ACCURACY.md`. **Brief ready: `bench-work/previews/u024-preview.html`**
  (served on 8795; choices in localStorage `u024:*`, read with `u024Feedback()`), with design questions D1–D4: cards 1–2 as one
  Animation scene by Benches; budget bands held back until card 4; card 3's error graph; Explore on card 2.
- 2026-12-22 (later): owner said *"continue"*; the brief page holds **no choices** (`u024Feedback()` is `{}` on localhost and on
  127.0.0.1), so F1–F11 and D1–D4 stay open. Done meanwhile: Benches' answers **2788, 2793, 2794, 2799** read and recorded in §12 of the
  twelve specs they touch (D2-030-01, -02, -05; D2-040-01 to -07; D2-050-08, -11); nothing is built, so the pairs stay in `answered/`.
  Use them in this unit's Coding spec (`dc-lab`, card 3): a picture reads the program's names, controls set them, no program text is
  translated, `stage` is left out. Still await Benches: 2778, 2781, 2790, 2800, 2801.
- 2026-12-22 (decided): owner *"Apply all recommended"*. F1–F11 applied to D2·060, D1·020 (checkpoint, S5, Flow) and D2·050's transition, and
  re-checked (Flow 1,092 words, 8.4 min); D1–D4 taken. Panel, elements, course-plan, course-organization, studio-presentation-plan and spec
  D1-020-09 synced. **Five specs spec-ready** (19.8 of 25 min, about 3 more with changes of bench); README rows added. `dc-lab` run on
  `python-p3@1` and CPython, same output. Crossings **2803** (Animation `dc-chain`), **2804** (Graph `dc-budget`), **2805** (Coding `dc-lab`) pushed.
  Corrected in our own work: the brief called the 5.6 kΩ an *input filter*; it is a series resistor with no capacitor, or row 4 shows nothing.
  **The course's own to make**: card 5's layer of pins on `every-stage`, once `measurement-chain` is released.
- *(then)* F12, open with the owner (`notes/Day02/transcript.en.md` l. 20 and card 4's heading, *"the Day 1 budget"*). On the answer: change the heading in `en.md`, `transcript.en.md` (three
  places), `elements-by-section.md`, spec 04 and its README row; close F12; archive U024; load U025 (D2·070), listing the crossings first.
- 2026-12-23: parked on **F12** only (asked again at the end of `u025-preview.html`). Benches' 2804 and 2805 recorded in specs 04 and 03; `dc-lab` corrected on their two points and run again.
- 2026-12-23 (done): owner *"Apply all recommended"*: F12 applied in `en.md`, the panel (three places), the Day 2 overview, elements and spec 04. No open accuracy finding.
