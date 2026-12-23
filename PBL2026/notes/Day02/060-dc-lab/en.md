---
targetMinutes: 25
motivates: We have met every DC error source one at a time — but when they all act together, does the number we finally earn land where our own budget said it would?
objectives:
  - Build the shunt → in-amp → ADC chain ideal, then inject non-idealities one at a time in attributable order and record the effect of each.
  - Carry the codes through firmware scaling and calibration to a number, and check its final error against an uncertainty window computed for this chain by the method of Day 1 · 020.
concepts: [uncertainty-budget, calibration]
---

# Lab: the DC chain end to end, ideal vs non-ideal

<!-- PATH: [ QUANTITY → SENSOR → SOURCE & LOADING → CONDITIONING → ADC INPUT → CONVERSION → REFERENCE
           → DIGITAL INTERFACE → FIRMWARE → NUMBER ]  — the whole DC path, walked end to end. Closes the DC pass.
     TOOL: Animation Bench (centrepiece: the lab chain, one scene for cards 1 and 2, with each row's reading beside
           it) · Coding Bench (`dc-lab`: scaling and two-point calibration) · Maths Bench's Graph (the readings against
           this chain's budget bands) · Draw (the path, closed).
     SOURCES: training-overview.md Day 1 Module 9 (the lab) and "Purpose" (ideal vs non-ideal as the teaching
              moment). No transcript yet. Concepts served again as practice: uncertainty-budget (D1·020),
              calibration (D2·050). -->

## Build the chain ideal

Participants build the full shunt → in-amp → ADC chain, with the shunt as its sensor, on the Animation Bench and
run it ideal. That reading is the baseline every later change is measured against.

<!-- PLAN
SHOW     Animation Bench — the lab chain, built stage by stage as the Flow names it: supply and load set to
         exactly 1.000 A (a calibrated bench ammeter gives the conventional true value), shunt R_S 10 mΩ with Kelvin sense leads (as in
         `four-wire-sensing`), an in-amp with G = 100, a 5.6 kΩ series resistor at the pin (no
         capacitor there), and a 12-bit ADC inside the
         microcontroller with a 3.300 V reference, whose code is the reading; everything ideal. Firmware (Coding Bench `dc-lab`): I = code × 3.3 / (4096 × 100 ×
         0.010) = code × 0.806 mA. Drive: build, run. Look for: code 1241, 0.9998 A: even ideal, 0.02 % low,
         which is quantization.
         Status: needs Animation Bench: scene `dc-chain` · needs Coding Bench: `dc-lab`
ASK      checkpoint (after the build) — "Record row 0."
         items: chain built | code recorded (1241) | current recorded (0.9998 A) | the budget method from D1·020 on the
                desk
         depth: use    practice: planning investigations
-->

<!-- FILLED 2026-10-07: drafted from training-overview Day 1 Module 9 (the lab); chain values chosen for this lab; tutor to review -->

```flow
Since yesterday at noon we have walked one path, one stage at a time: the quantity, the sensor, the
source and its loading, conditioning, the ADC input, conversion, the reference, the digital
interface, and, earlier today, the firmware that filters, scales and calibrates. Now we put the
measuring chain in one circuit, with the converter inside the microcontroller, and run it.

[[demo]] Animation Bench — the guided build of shunt → in-amp → ADC, everything ideal.

Here is the chain. A load draws 1.000 A, and a calibrated bench ammeter gives us our conventional
true value. The current flows through a 10 mΩ shunt, so the shunt gives 10 mV. An in-amp with a gain
of 100 lifts that to 1.000 V. A 12-bit converter with a 3.300 V reference converts it, and the
firmware turns the code back into amps: the code times 3.3 V over 4096, divided by the gain and by
the shunt. That is about 0.806 mA per count.

[[ask]] Run it, and write down row 0: the code, and the current.

[[pause]]

Code 1241, 0.9998 A. Even with every part ideal, the reading is 0.02 % low. That is quantization:
1.000 V sits between two codes. Every row after this one is measured against this baseline.
```

***

## One non-ideality at a time

Non-idealities are injected one at a time, in attributable order: shunt tolerance, lead resistance,
in-amp offset, source impedance against acquisition time, reference drift. The reading is recorded
after each, so every change has one cause.

<!-- PLAN
SHOW (centrepiece) Animation Bench, card 1's scene — inject in order, one row each, every row keeping the ones before:
         (1) R_S at +1 % (10.1 mΩ) → code 1253, 1.0095 A;
         (2) sense leads moved off the Kelvin pads, picking up 0.1 mΩ of copper (`lead_resistance` reveal) →
             1266, 1.0200 A;
         (3) in-amp V_os +100 µV → 1278, 1.0296 A;
         (4) a grounded channel converted just before ours, so the capacitor starts from 0 V each time; through the
             5.6 kΩ between in-amp and pin, the acquisition window shortened from 1 µs to 0.35 µs leaves the sample
             0.5 % short → 1272, 1.0248 A;
         (5) V_ref drifts 1 % low, 3.267 V, firmware still assumes 3.3 V → 1284, 1.0345 A.
         Beside it: the recording table and the reading against row number, with the conventional true value, 1.000 A,
         as a line. The budget bands are held back until card 4, whose question they answer. After row 5, Explore:
         any error switched on or off alone. Look for: each row moving for one reason; row 4
         moving the other way.
         Status: needs Animation Bench: scene `dc-chain`
ASK      poe (before each injection, five times) — "Which way will the reading move, and by roughly how much?"
         options: Up about 1 % | Down about 1 % | Up about 0.5 % | Down about 0.5 % | No change
         answer: rows 1, 2, 3, 5: up about 1 % · row 4: down about 0.5 %
         reveal: the row's reading, added to the table and the graph
         explain: Shunt, copper and offset each add to the voltage the in-amp sees, an unsettled sample is
         short of its target, and a low reference makes every code larger while the firmware still divides by
         3.3 V.
         depth: understand    practice: analysing data
ASK      flash (after each row) — "Where did this one enter: organ, pathway or processor?"
         options: Organ (the sensor) | Pathway (wiring, conditioning) | Processor (ADC, reference, firmware)
         answer: shunt → organ · leads → pathway · offset → pathway · settling → where pathway meets processor
         (the ADC input; let the room argue it) · reference → processor
         explain: Each row has one address on the path, which is what makes the table a diagnosis instead of a
         list of symptoms.
         depth: understand    practice: arguing from evidence
HARVEST  S3 — "On Day 1 the eye gave us three places information is spoiled: the organ, the pathway, the
         processor. Every row of this table has an address in one of them. Say which before we move on."
FAULT    Row 1, shunt at its tolerance limit: organ.
FAULT    Row 2, sense leads off the Kelvin pads: pathway.
FAULT    Row 3, in-amp offset: pathway.
FAULT    Row 4, acquisition window too short for the source: the ADC input.
FAULT    Row 5, reference drift: processor.
FAULT    Bonus row, firmware: 050's version B conversion in `dc-lab`: the reading collapses to a few
         milliamps, of either sign: 0.007 A on row 0's code, −0.005 A on row 5's; processor.
-->

<!-- FILLED 2026-10-07: drafted from training-overview Day 1 Module 9 (the lab); injected values chosen for this lab; tutor to review -->

```flow
Now we break it, carefully. One thing at a time, and in a set order, so that when the reading moves
we know exactly why it moved.

[[ask]] Before each injection, write down your prediction: which way will the reading move, and
roughly by how much?

[[pause]]

A recording table for the room to fill in:

(Table on the script panel: Stage · Non-ideality injected · Prediction · Reading · Change from previous row.)

Row 1: the shunt at the edge of its 1 % tolerance, 10.1 mΩ.

[[reveal]] Up about 1 %: code 1253, 1.0095 A. The shunt makes 1 % more voltage for the same current,
and the firmware still assumes 10 mΩ.

Row 2: the in-amp's sense leads moved off the shunt's Kelvin pads, so they pick up 0.1 mΩ of copper.

[[reveal]] Up about 1 % again: 1266, 1.0200 A. The copper has become part of the shunt: Day 1's
two-wire measurement.

Row 3: the in-amp's input offset, 100 µV.

[[reveal]] Up about 1 %: 1278, 1.0296 A. The offset is amplified exactly like the signal, and 100 µV
is 1 % of a 10 mV signal.

Row 4: the converter reads a grounded channel just before ours, so its capacitor starts from 0 V each
time. I shorten the acquisition window, and it settles 0.5 % short of its target.

[[reveal]] This one goes the other way: down about 0.5 %, 1272, 1.0248 A. A source that cannot settle
reads low.

Row 5: the reference drifts 1 % low, to 3.267 V, while the firmware still divides by 3.3.

[[reveal]] Up about 1 %: 1284, 1.0345 A. Reference error is measurement error, one-for-one.

[[ask]] After each row: where on the path did this one enter? The organ, the pathway, or the
processor?

[[pause]]

That is the eye from Day 1, used as a diagnosis. The shunt is the sense organ. The leads and the
in-amp are the pathway. The reference belongs to the processor. And the settling? It happens where the
pathway meets the processor, at the converter's input. Argue that one out.
```

***

## Through the firmware to a number

The codes are carried through the firmware: scaled to engineering units and calibrated, until the
chain produces a number, not just a code.

<!-- PLAN
SHOW     Coding Bench — `dc-lab`: row 5's code scaled by the 050 equation (1.0345 A), then a two-point
         calibration taken through the whole chain at 0 A and 2 A (codes 12 and 2557) and applied.
         Beside the program, the error of the reported current from 0 to 2 A.
         Drive: scaled → calibrated (0.9996 A) → let the reference drift a further 0.5 % after calibration
         (1.0051 A). Look for: five injected errors removed by two constants, to within one count, and a new one
         appearing as soon as something moves after the constants were stored.
         Status: needs Coding Bench: `dc-lab`
ASK      multi-select (before the calibration runs) — "Which of the five injected errors can the two-point
         calibration remove?"
         options: Shunt tolerance | Lead resistance | In-amp offset | Incomplete settling | Reference drift
         answer: all five, as they stood when the constants were taken
         reveal: the calibrated reading, then the drift after calibration
         explain: At the moment of calibration each of the five is either an offset or a proportional error,
         so two constants absorb them all; what two constants cannot touch is a bend in the line, and no
         calibration can touch what moves after the constants were stored.
         depth: understand    practice: arguing from evidence
HARVEST  S55 — "In 050 we asked which errors two points can remove. Here is the answer for this chain,
         measured: all five, until one of them moves."
-->

<!-- FILLED 2026-10-07: drafted from training-overview Day 1 Module 9 and Day 2 Module 4; tutor to review -->

```flow
On Day 1 this lab would have stopped at an ADC code. Today it does not have to.

[[demo]] Coding Bench — the codes from the lab chain fed through the scaling and the two-point
calibration from 050.

So far the scaling assumes a perfect chain, and row 5 says 1.0345 A.

[[ask]] Before we calibrate: which of the five injected errors can a two-point calibration remove?

[[pause]]

[[demo]] Two reference currents through the whole chain, 0 A and 2 A. The codes are 12 and 2557. Two
constants come out, and we apply them to row 5.

[[reveal]] 0.9996 A. All five errors are gone, to within one count. At the moment of calibration
each one was either an offset, like the in-amp's, or proportional to the reading, and two constants
absorb both kinds.

[[demo]] Now let the reference drift another 0.5 % after the constants were stored.

1.0051 A. An error is back. Calibration removes what is stable at the moment you calibrate. Two
constants cannot touch a bend in the line, and no calibration can touch what moves afterwards.
```

***

## Checking against an uncertainty budget

The final error should land inside an uncertainty window computed for this chain, the way Day 1 ·
020 computed one. Ideal against non-ideal, the gap between what the datasheet says and what the
firmware reports is the lesson.

<!-- PLAN
SHOW     Maths Bench: Graph — a budget for this chain, built by D1·020's method, as two bands round 1.000 A: worst case ±4.6 % (1 + 1 + 1 +
         0.5 + 1 % plus one count) and RSS ±2.1 %; then the uncalibrated row 5 (+3.4 %), the calibrated
         reading (−0.04 %) and the reading after post-calibration drift (+0.5 %) as points.
         Drive: bands → row 5 → calibrated → drifted. Look for: the uncalibrated number landing between the
         two bands.
         Note: D1·020's own example was another chain (±3.0 %, ±1.58 %); its method is used here, not its window.
         Status: needs Maths Bench: Graph work `dc-budget`
ASK      poe (before the comparison) — "Stack this chain's five tolerances the Day 1 way, worst case and RSS.
         Will the uncalibrated final error land inside your window?"
         options: Inside the RSS band | Inside the worst-case band, outside RSS | Outside both
         answer: Inside the worst-case band, outside RSS
         reveal: row 5 plotted against the bands
         explain: Four of the five errors were injected at full size and in the same direction, which is the
         case the worst-case band is built for and the case RSS treats as unlikely.
         depth: understand    practice: analysing data
HARVEST  S5 — "On Day 1 you built an uncertainty budget and I asked you to keep it, and how you built it. Here
         the method is doing its job: the number we earned either lands inside it, or tells us which assumption did not hold."
-->

<!-- FILLED 2026-10-07: drafted from training-overview Day 1 Modules 2 and 9; tutor to review -->

```flow
On Day 1 (020) you stacked tolerances along a chain and drew an uncertainty window around the true
value. Do the same for this chain.

[[ask]] Stack them. Will your final error land inside your window?

[[pause]]

[[demo]] Here is the budget for this chain: 1 % for the shunt, 1 % for the leads, 1 % for the offset,
0.5 % for settling, 1 % for the reference, and one count of quantization. Worst case, everything lined
up: about ±4.6 %. Root-sum-of-squares: about ±2.1 %.

[[reveal]] The uncalibrated reading, +3.4 %, lands inside the worst-case band and outside the RSS
band. That is not a contradiction. RSS assumes independent errors pointing in random directions. We
injected four of the five at full size and in the same direction, which is exactly the case the
worst-case band is built for.

The calibrated reading, −0.04 %, lands well inside both. The reading after the drift, +0.5 %, is
inside both too, and now we know where it came from.

On Day 1 I asked you to keep your budget, and how you built it. Here the method is doing its job: the
number we earned either lands inside the window, or tells us which assumption did not hold.
```

***

## The DC pass, closed

The path has now been walked once with a quantity that stands still: every error we injected located,
quantified and, where it can be, fixed. A number that appears is not the same as a number you have
earned.

<!-- PLAN
SHOW     Draw — the course path drawing complete, each stage lit with the row number that entered there, and
         the thesis written underneath. Status: needs Draw: path drawing, final state (reuse)
ASK      checkpoint (after the statement) — "Look down your table: which single stage moved the reading the
         most?"
         items: largest row found | its place named (organ, pathway, processor) | whether calibration removed it
         explain: In this chain four rows moved it by about 1 % each, so no single stage dominates: the error
         is a sum of small, ordinary things. Row 2 looks largest by one count, which is the converter's rounding,
         not the leads.
         depth: understand    practice: analysing data
HARVEST  S4 — "A number that appears is not a number you have earned. This afternoon we earned one: every
         error we injected located, quantified, and where it could be, fixed, and we can say how far to trust what is
         left."
-->

<!-- FILLED 2026-10-07: drafted from training-overview Purpose ("a number that appears is not the same as a number you have earned"); tutor to review -->

```flow
[[ask]] Look down your table. Which single stage moved the reading the most?

[[pause]]

The path has now been walked once, with a quantity that stands still. Every error we put in
has been located, quantified, and where it can be, fixed.

In this chain no single stage dominated: four rows each moved the reading by about 1 %. The error was a
sum of small, ordinary things, each of which looked harmless on its own.

Day 1 began with a microcontroller reading 2047, and nothing anywhere saying whether to believe it.
**A number that appears is not the same as a number you have earned.** This afternoon we earned one.
We know what went into it, where each error entered, which ones calibration removed, and how far to
trust what is left.

[[transition]] The DC pass is complete. But everything we have done so far has had one quiet
assumption in it: that the quantity holds still while we measure it. After the break, it starts to
move.
```
