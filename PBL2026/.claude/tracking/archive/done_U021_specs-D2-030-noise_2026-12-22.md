---
id: U021
title: Bench specs for D2·030 — Noise: thermal, coupled and self-inflicted
status: done
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day02/030-noise/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D2·030 (35 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Predict–observe–explain ×4, Equation Bench ×3, Coding Bench ×2, Numeric answer ×2, Electronics Bench ×2, Circuit predict ×1.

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
- 2026-12-22: loaded after U016. Not started. **Start by listing the crossings** (2778, 2781 and our answer to 2647 await
  Benches), then run A1–A7 on D2·030 (`ACCURACY.md` already flags D2·030-F1, from U020), then **brief the owner** on an
  interactive page, `bench-work/previews/u021-preview.html`, and wait for direction. Plot and Equation are now the Maths
  Bench's Graph (unreleased): read its fields before specifying either.
- 2026-12-22 (later): crossings listed (nothing owed; 2778 and 2781 still open with Benches). **A1–A7 run on D2·030**: the arithmetic
  holds; ten findings open in `ACCURACY.md` (F1 from U020, F2–F10 new; F2 is the model point: cards 1 and 2 compute on a
  rounding converter). **Brief sent**: `bench-work/previews/u021-preview.html` (seven live sketches, F1–F10 and D1–D4 with
  recommendations, six gates passed), opened in the browser pane. Flow 1,122 words (8.6 min); about 24 of 35 min in all.
  **Waiting for the owner's direction**: read it with `u021Feedback()` on the page, apply the accuracy decisions to
  `en.md` (sync `transcript.en.md`, `elements-by-section.md`), then read the Coding Bench's codebook fields
  (`benches/coding/work/codebook.schema.json`) and the Graph's (`benches/maths/work/maths.schema.json`: log scale,
  params, points, references, play) and write the specs. No spec is written yet.
- 2026-12-22 (round one decided): owner *"Apply all recommended"*. F1–F10 applied to `en.md` (panel and elements synced),
  re-checked; D1–D4 decided (Coding work `noise-bobble`; Maths Graph works; scene library `ground-return`; the model
  stated on the stage). D2·040-F2 logged (its `bobble` rounds too). **Seven specs written** (D2-030-01 to 07,
  spec-draft; README lists them; 19.5 of 35 min). **Round two is with the owner** on the brief page (`#specs`):
  F11–F25 open in `ACCURACY.md`, proposals C1–C7. Next: read the answer (`u021Feedback()`), apply the accuracy
  decisions to `en.md` and the specs, mark the specs spec-ready, then raise **three crossings** to Benches (Coding:
  `noise-bobble`, each spec's §12 list; Maths Graph: D2-030-03 §12 M1–M10 and D2-030-05 G1–G6; Animation:
  `ground-return`, D2-030-06 §12d, with the two errors found in Benches' own files), then archive U021. Datasheet
  figures in specs 02 and 06 are from memory: confirm before spec-ready.
- 2026-12-22 (datasheets): owner said *"continue"*; the brief page holds **no round-two answer** (`u021Feedback()` is
  `{}`; the lit first buttons are the page's defaults, not choices). Done meanwhile: the from-memory figures confirmed
  and written into specs 02 and 06 (relay 10 ms / 5 ms max; MOSFETs ≤ 44 mΩ and ≤ 22 mΩ at 10 V, 62 °C/W; the 25 W
  resistor is 25 W only on 535 cm² × 1 mm of aluminium, 9 W bare: RL's plate is about 231 mm square; meter's 10 GΩ
  input; 90 kΩ 0.1 % stocked as chips). **Still open**: the meter's accuracy row (range term) and 90 kΩ 0.1 % as an
  axial part. **Waiting for the owner on F11–F25 and C1–C7**; then as the entry above (apply, spec-ready, three
  crossings from id ≥ 2787, archive).
- 2026-12-22 (round two decided, done): owner *"Apply all recommended"* in the chat. F11–F25 closed in `ACCURACY.md` (eleven
  applied to `en.md`, four kept with the point on the bench); every proposal at (a): drafted paragraphs in cards 1, 2, 5,
  fences split 3 / 6 / 2 / 3, cards 6 and 7 on the Animation scene (S1 switches the gate; the predict is a poe). Panel,
  elements and course-plan synced. Seven specs **spec-ready**. Crossings **2788** (Coding `noise-bobble`), **2789** (Maths
  Graph, three works) and **2790** (Animation `ground-return`, with the two errors in the Electronics baseline) pushed.
  **Left open, in spec 06 and crossing 2790**: the bench meter's accuracy row on the 1 V range (range term unread) and
  90 kΩ 0.1 % as an axial part (found only as chips); RL's plate is about 231 mm square. F15's cue follows the brief
  page (*"[[demo]] Maths Bench: …"*), not spec 03's own option (a): told to the owner.
