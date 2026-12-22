---
id: U016
title: Bench specs for D1·070 — The ADC input: sample-and-hold and acquisition time
status: done
depends_on: [U002, U003]
refs:
  - .claude/standards/bench-spec-template.md
  - .claude/standards/bench-quality-bar.md
  - .claude/standards/authoring-digest.md
  - notes/Day01/070-adc-input/en.md
  - elements-by-section.md
---

## Goal

Write one spec in `bench-work/specs/` for every card of D1·070 (45 min) that shows a bench, so each
activity can be built straight from its file when its bench is ready.

Elements in this module (from elements-by-section.md): Plot Bench ×4, Predict–observe–explain ×3, Draw Bench ×2, Numeric answer ×2, Equation Bench ×2, Analogy ×1, Electronics Bench ×1, Multi-select ×1.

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

- 2026-10-20: loaded after U014. Not started. **Start by briefing the owner** (memory brief-before-each-unit): D1·070's
  cards, their benches, what is deferred (Electronics ×1), the visuals and design choices, then wait for direction.
  Check crossings 493–496 first (D1·050's findings were decided and appended to them on 2026-10-20).
- 2026-10-20 (session 2): crossings checked — nothing owed, nothing answered; 493–496 still open on Benches' side.
  Every number in the Flow re-computed and correct (incl. 040's 270 k "a quarter low": 73 kΩ source, 1.35 τ, 26 %).
  Estimate ≈ 21 of 45 min used (Flow 1,768 words ≈ 13.6 min + activities). **Owner briefed** (rendered card map +
  live centrepiece sketch). Findings raised, awaiting direction: F1 ATmega328P named but 12-bit/3.3 V numbers used
  (the UNO library says 10-bit); F2 card 8's leftover direction "[[demo]] Widget (#2)…"; F3 ≈ 24 min unused;
  F4 card 8 Electronics deferred → crossing for its demonstration, as D1·050. Proposed specs: 01, 02 (holds time
  table + centrepiece library), 03, 04, 05, 06, 07, 08. Next: owner's design direction, then write specs.
- 2026-10-20: owner asked for the brief **in the browser, interactive, with feedback on the page**. Built
  `bench-work/previews/u016-preview.html` (card 1 S/H stepper + timing play, centrepiece Plot with every card's
  preset and a ghost, card 5 MUX timeline with the CH3 50 kΩ crosstalk, cards 6–7 equation graph, card 8 sketch,
  findings F1–F4 as choice buttons, feedback boxes). Served by launch.json `previews` (port 8795). **Read the owner's
  answers with javascript_tool `u016Feedback()` on http://localhost:8795/u016-preview.html**, then write the specs.
- 2026-10-20: owner asked for a full correctness review and a rule. **New rule: a course cannot misinform**
  (`.claude/standards/course-accuracy.md`, register `tracking/ACCURACY.md`, blocking criterion added to this unit and
  every backlog unit, CLAUDE.md, six-gates.md widened to everything sent). The review found accuracy findings F5
  (1.65 V on the 2047|2048 edge; truncating converter → 2047, 1759), F6 (card 3's "our 2047" vs its own 1760; cold open
  was 3.585 V, 1.29 µs), F7 (9 τ full-scale rule on a half-scale demo); F1 now marked accuracy. Nine faults in my own page
  fixed (see its gate report). **This unit cannot be done while F1, F5, F6, F7 are open.** Page re-verified in the browser.
- 2026-10-20: owner: sliders side by side (done); **every card now plays** like the bench (Prev/Play/Replay/Next/Reset,
  one stop per Flow paragraph, captions injected verbatim from en.md by `bench-work/previews/make_u016.mjs` from
  `u016-preview.src.html`; edit the .src and rebuild); **IEC symbols by default, US on a bench-level switch**; circuit
  signal effects (dots/glows) **paused: the bench handles them** (`CIRCUIT_FX=false`). New accuracy finding **F8** (meter
  1.650 vs 1.642 V). Verified: 392 frames (every stop × 4 points × IEC/US) clean, Play/hold/speed tested. Open: the
  bench needs the Symbols switch (a crossing to Benches when the specs are written).
- 2026-10-20 (session 3): the page held no answers; the owner answered in chat. **All findings decided**: F1 name the class
  (*"A 12-bit MCU converter, like most…"*; no chip name in card 7 either); F2 *"Electronics Bench: …"*; F3 noted; F4
  schematic + board pin; F5 *"2047 or 2048"* on the edge; F6 the cold-open run added to card 3; F7 show both (full-scale
  ghost on the zoom); F8 *"Nearly the same voltage on a meter"*. **Applied to en.md** and ACCURACY.md (no open finding on
  D1·070; F6/F7 to be checked in the card-3/card-2/card-7 specs). **Target for the centrepiece (cards 2, 3, 4, 7, 8's
  Plot beat): an Animation Bench (2D) demonstration by Benches, the Plot block as stand-in, but the owner said to wait
  for Benches' check on how first** → **crossing 505** pushed (asks the shape: one `adc-sampler` unit + a sequence per
  card; asks whether cards 1 and 5 join). **Cards 2, 3, 4, 7, 8 wait for 505's answer.** Cards 1, 5, 6 specified from
  their PLAN (Draw, Draw, Equation) meanwhile. Still to raise: the bench-level Symbols switch (IEC/US), unless 505's
  answer takes it.
- 2026-10-20 (session 3, end): specs **D1-070-01** (Draw, `adc-input-inside-the-pin`, 1.4/3.0 min), **-05** (Draw,
  `mux-one-capacitor`, 1.7 min), **-06** (Equation, `max-source-impedance`, 1.4/2.3 min) written (spec-draft; README rows
  added). They raised F9, F10, F11, which the owner decided and which are applied (no open finding on D1·070). Their
  design proposals (each spec's §14) are still open for the owner. Page updated (findings decided, the full-scale ghost on
  cards 2 and 7, card 1's strip one sample) and re-verified. Committed and pushed (4a3ce69). **Next session: list crossings;
  when 505 is answered, write specs 02 (holds D1·070's module time table: cards 1 3.0, 5 1.7, 6 2.3 so far), 03, 04, 07,
  08 to Benches' shape (each with the Plot stand-in), revise 01 and 05 if they join the family, then raise the Symbols
  switch (and `{en, fr}` text in a `.benchdrawing`) as crossings unless 505 took them.**
- 2026-10-20 (session 3, later): owner *"go with your recommendations on the proposals"*: specs 01, 05, 06 → **spec-ready**
  (decisions at the end of each §14). Card 6's 5 kΩ reference line → **X21, crossing 506** pushed. Waiting on 505 as above.
- 2026-10-20: **parked, blocked on crossing 505** (owner: *"go to the next unit while we wait"*). Resume when Benches
  answers 505: specs 02 (module time table), 03, 04, 07, 08; revise 01/05 if they join the family. U017 loaded.
- 2026-10-21: **unblocked: crossing 505 answered** (Benches, 2026-10-21; `answered/505-benches-to-pbl2026-…`). Build as
  proposed, with four corrections: (a) **plots (a) v_C(t) and (b) the shortfall 0–20 LSB belong to the scene**, drawn under
  its circuit on its clock; write **no X10, X12 or X13 dependency**; (b) **cards 1 and 5 join** the scene (card 1 its
  `reveal` build-up, card 5 `channels: 4`, the crosstalk fault by the same law): revise specs 01 and 05 to it, Draw stays
  their stand-in; (c) **codes exact on a code edge** (integer arithmetic; *2047 or 2048* at 1.65 V); (d) **controls as
  quantities with ranges** (R_s 500 Ω–270 kΩ, t_acq 0.5–5 µs, …), placed on the hardware (R_s a part; window and rate on
  the firmware rows) in Benches' brief. Settled: scene `adc-sampler` (kind scene) and its `params`, one sequence library
  per card, ghosts grey cleared by Reset, time slowed 2,500,000× at 1× and stated, IEC (US by **B064**, do not raise the
  Symbols switch), no charge dots. Units **B054** (scene, cards 2, 3, 4) and **B055** (cards 1, 5, 7, 8). **506**
  answered too: card 6's 5 kΩ line is B060's `references` with a `from` step (the harvest). Loaded after U020.
  **Next:** write specs 02 (D1·070's module time table: cards 1 3.0, 5 1.7, 6 2.3 so far), 03, 04, 07, 08 to the scene,
  each with the Plot block as stand-in; revise 01 and 05 to the family; update 06 for B060's shape; run A1–A7 on what is
  produced; render the round on `u016-preview.html` for the owner.

- 2026-12-22 (the course resumed after two months): **session start.** The worktree `C:\ExSightory\lanes\pbl2026-x` was
  gone; recreated (`git -C C:\ExSightory worktree add --detach lanes/pbl2026-x origin/main`). Benches had three requests
  open to us, all **answered and pushed**: **2639** (`sar-binary-search` built and released: the six steps' params fit;
  spec `D1-080-05` §16), **2647** (`tour-mode: cumulative`: fits, except that **card 2's opening must look quiet before
  the first stop**: said to Benches; spec `D2-010-02` §16), **2715** (three libraries released: pin `@0.1.1`; 510 and 516
  to close when D1·090 and D2·010's specs record the released libraries).
- 2026-12-22: **the eight specs of D1·070 exist.** New, to 505's shape (one scene `adc-sampler`, defined in
  `D1-070-02` §3; a sequence per card; Plot stand-ins): **02** (also the module's time table: ≈ 19.6 of 45 min), **03**,
  **04**, **07**, **08**, all **spec-draft**. Revised with a §0: **01** and **05** (the scene is the target, their Draw
  drawings the stand-ins; card 1 is 3.1 min, p7 is 35 words), **06** (the 5 kΩ `references` line as 506/526 built it on
  the Maths Bench's Graph, unreleased). A1–A7 run on all of it, every number recomputed in Node: **F5, F6, F7
  re-checked; no open finding**; **F12** (card 8: the 4 µs window misses ½ LSB by only 0.8 LSB) found and resolved on
  the bench's options table, the owner may overrule. `bench-work/README.md` lists all eight.
- 2026-12-22: **round two is on the brief page** (`u016-preview.html`, section *Round two*, with the linear and log axes
  of plot (b) drawn side by side): ten choices, keys `r2-p1` (axis of (b): log recommended), `r2-p2` (the 0.01 LSB edge
  rule), `r2-p3` (the words naming the bench when the scene lands), `r2-c3` (meter), `r2-c7` (overlay), `r2-c8a`, `r2-c8b`,
  `r2-c8c`, `r2-f12`, `r2-tips`, and the box `round2`. **Crossing 2778** pushed to Benches: the specs, the correction to
  505 (card 1 is one sample, F11), four things to confirm.
  **Next:** read the owner's answers (`u016Feedback()` on http://localhost:8795/u016-preview.html, or the chat); apply
  them; five specs → spec-ready; if the log axis is taken, a crossing to Benches and the specs' §3a/§10 rewritten; read
  2778's answer. Then U016 is done (criteria below), archive it and load U021 (D2·030).
- 2026-12-22 (later): the owner saw the ten recommendations listed and said *"go with all your recommendations"*. Applied:
  specs 02, 03, 04, 07, 08 → **spec-ready**; plot (b) **logarithmic, 0.1 to 4,096 LSB** on every card (the PLAN's line in
  `en.md` changed; the brief page redrawn and verified in the browser, every stop of every card, no console error);
  F12 applied; **crossing 2781** pushed to Benches (the log axis and the other decisions).

## Handoff notes

- **What exists**: eight specs for D1·070 in `bench-work/specs/`, all spec-ready. `D1-070-02` §3 defines the
  `adc-sampler` scene for seven cards and §2 holds the module's time table (≈ 19.6 of 45 min; reported, not cut).
- **Deviations from the unit as written**: (1) the target is one Animation scene by Benches (crossing 505), not the
  PLAN's Plot and Draw; those are the stand-ins. (2) Cards 1 and 5 were specified twice: as Draw (2026-10-20), then
  revised by a §0 to the scene; the Draw text was kept as the stand-in's description rather than rewritten. (3) The
  owner changed the PLAN's axis for plot (b) to a log scale. (4) The session of 2026-12-22 also answered three crossings
  that were not this unit's (2639, 2647, 2715).
- **Open with Benches** (not blocking): **2778** (the specs, the card-1 correction to 505, four things to confirm) and
  **2781** (the log axis). **2647**: we said card 2 of D2·010 needs its lines quiet before the first stop; watch for
  Benches' reply. 510 and 516 to close when D1·090's and D2·010's specs record the released libraries (`@0.1.1`).
- **To do when the scene lands** (STATE item 14): the owner's wording for the lines that name the Plot Bench or a slider.
- **Not checked by the course**: `sar-binary-search`'s stills against `D1-080-05` (its §16 says so).
- **For the next unit**: Plot and Equation are the Maths Bench's Graph since 2026-12-18 (Maths 0.2.0 unreleased): read
  its fields before writing a Plot or Equation spec. `ACCURACY.md` carries D2·030-F1, flagged from U020.
