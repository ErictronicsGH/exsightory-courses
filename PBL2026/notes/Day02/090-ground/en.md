---
targetMinutes: 40
motivates: Every reading is taken against "ground" — but if ground is not the same 0 V everywhere, every reading can carry an error nobody drew on the schematic.
objectives:
  - Explain ground as a chosen reference with resistance and inductance, and compute the error a return current makes in an ADC reading.
  - Recognise a ground loop as two paths to earth forming a closed circuit.
  - Use differential sensing as the structural fix, and say why external ADCs offer paired inputs.
concepts: [ground-impedance, ground-loop]
---

# Ground as an impedance: returns, loops and differential sensing

<!-- PATH: [ QUANTITY → SENSOR → **the PATH: wiring and returns** → CONDITIONING → … ]  — what the wiring adds,
     starting with the return.
     TOOL: Animation (centrepiece: the `ground-return` scene from 030, its meter moved; new scene `ground-loop`,
           drawn as DC) · Maths Bench (current → counts) · Figure (single-ended against differential). The
           Electronics fixtures are deferred with that bench.
     SOURCES: transcripts/Chapter 15 - measurement_errors.md ("Dealing with measurement errors": ground loop
              voltage drop and ground plane noise — tutor's note "this needs modern touch");
              training-overview.md Day 3 Module 3. -->

## What is 0 V?

Ground is a chosen reference, not a physical zero. Copper has resistance and inductance, so "ground"
at one point is not the same voltage as "ground" at another when current flows.

<!-- PLAN
SHOW     Animation — `ground-return` (first met in 030): a DMM between the supply's ground and the far end
         of the return trace TR, where the load and the ADC's ground both land. Drive: load off (0 mV) → load
         on, 2 A (about 20 mV) → the voltage along the track → the meter back on the sensor. Look for: a voltage
         between two points that are both called ground.
         Status: ready (scene library `ground-return` 0.1.0, Animation Bench 0.39.0)
ASK      poe (before the load switches on) — "Ground right at the supply, and ground at the far end
         where the load returns. With the load running, is it the same 0 V?"
         options: The same 0 V | Different by millivolts | Different only with AC | Different by volts
         answer: Different by millivolts
         reveal: the DMM across TR with the load on
         explain: The load's 2 A returns through the same copper, and copper has resistance, so the two ends
         of "ground" differ by the current times that resistance.
         depth: understand    practice: developing models
HARVEST  S23 — "Earlier today I said return current makes a voltage in the ground path, and the converter reads
         it as signal. Here it is: a voltage between two points we both call 0 V."
-->

<!-- FILLED 2026-10-07: drafted from training-overview Day 3 Module 3; tutor to review -->

```flow
On every schematic you have ever drawn there is a little symbol at the bottom, and we call it ground.
Almost every voltage in this course has been measured against it. Earlier today, in the noise module, I
promised we would come back to it.

[[ask]] Suppose you touch a probe to ground right at the supply, and then to ground at the far end of
the board, where the load returns. With the load running, is it the same 0 V?

[[pause]]

[[demo]] On the bench: a meter between ground at the supply and ground at the far end of the return
track, where the load and the ADC's ground both land. Load off: zero. Now the load on, two amps.

[[reveal]] About 20 millivolts. Two points we both call 0 V, and they are not the same.

Ground is a **chosen reference**, not a physical zero. We pick one point and call it zero. Everywhere
else is joined to it by copper, and copper has resistance, and inductance too. When a steady
current flows through it, the two ends differ by that current times that resistance. While the current is
changing, the inductance adds its share.

And here is why it matters. The ADC reads its input against *its own* ground pin. Any voltage between
that pin and the sensor's ground ends up in the reading, as if it were signal.
```

***

## How much is ten milliohms worth?

Two amps through ten milliohms of return trace is twenty millivolts. At 12 bits on 3.3 V that is
about twenty-five counts of pure error, in every reading taken while the load runs.

<!-- PLAN
SHOW (centrepiece) Maths Bench + Animation — Graph first: 2 A × 10 mΩ = 20 mV; 1 LSB = 3.3 V / 4096 ≈
         0.806 mV; 20 mV ≈ 25 counts, the error in counts drawn against the current, with I, R and N on three
         sliders side by side. Then `ground-return`: TR 10.00 mΩ (by
         ρL/(w·t), 10.2 mm of 0.5 mm, 1 oz track), RL drawing 2 A, the sensor divider at 1.000 V against its own
         ground, the DMM standing in for the ADC against the far end of TR, its reading also shown as the course's
         12-bit code. Drive: compute → scene: load off, 1.0000 V, code 1241 → load on, about 0.980 V, code 1216.
         The track's warming is said, not shown.
         Look for: the hand number and the bench number agreeing, 20 mV of error in the reading of a sensor from a
         load it does not measure.
         Status: scene ready (`ground-return` 0.1.0, `counts` on) · needs Maths Bench: the graph
                 `ground-counts`
ASK      numeric (before the reveal) — "2 A of return current through 10 mΩ of return trace. How many counts
         of error is that at 12 bits on 3.3 V?"
         answer: 25 counts ± 1
         reveal: the graph, then the DMM on the bench
         explain: 2 A × 10 mΩ = 20 mV, and 20 mV / 0.806 mV ≈ 24.8, so about 25 counts in every reading taken
         while the load runs.
         depth: use    practice: computational thinking
HARVEST  S51 — "Two amps through ten milliohms: on the INA226 earlier today that was eight thousand counts of
         signal. Same numbers, other copper, and here every one of them is error."
FAULT    The ADC's ground pin returned at the load end of a shared trace: readings 25 counts low only while the
         load runs; found by measuring ground to ground under load.
-->

<!-- FILLED 2026-10-07: drafted from training-overview Day 3 Module 3; tutor to review -->

```flow
[[ask]] Here are the numbers. Two amps of return current flow through ten milliohms of return trace.
What voltage does that make? And on a 12-bit converter with a 3.3 V reference, how many counts is
that?

[[pause]]

[[reveal]] Two amps through ten milliohms is twenty millivolts. One LSB at 12 bits on 3.3 V is
3.3 V / 4096, about 0.81 mV. So twenty millivolts is about twenty-five counts — twenty-five counts of
pure error, in every reading taken while the load runs.

[[demo]] Animation Bench — the same return trace drawn as a lumped resistance. The number we just computed
by hand, now modelled.

On the bench the reading is about 0.980 V instead of 1.000 V. The hand calculation and the circuit
agree.

And one more thing: by the usual design formula, a half-millimetre track like this warms by 10 °C at about
1.45 A. At two amps a long one warms by about twenty, and warm copper has more resistance, so the error
grows too.

Think how hard we have fought for single counts since yesterday: the acquisition time, the reference,
the oversampling, the calibration. A return trace can take twenty-five of them without anyone
noticing.

Two amps through ten milliohms is the same pair of numbers as the INA226 earlier today. There it was
eight thousand counts of signal across a shunt. Here, across a ground trace, every one of them is
error.
```

***

## Ground loops

A ground loop is two paths to earth forming a closed circuit. Ground-loop voltage drop and
ground-plane noise are a significant source of measurement error in some circuits.

<!-- PLAN
SHOW     Animation — new scene `ground-loop`: instrument A (a sensor at 1.000 V) and instrument B (the ADC) joined
         by a 2 m signal cable whose return is 0.168 Ω. A runs on its battery, B is bonded to earth. An example
         100 mV, marked as an example, stands between the two earth points, and the earth wiring is 0.2 Ω in all.
         Drawn as DC. Drive: one earth (1.000 V) → A bonded to earth too (271 mA round the loop, 1.046 V) → the
         general picture, two mains leads, the loop shaded → the drop along the return → the protective earth
         crossed out, never → an isolator in the signal path (1.000 V).
         Look for: current in a wire that carries no signal, and the reading moving by
         that current times the cable's resistance.
         Status: needs Animation: scene library `ground-loop` (stand-in: the brief page's drawings as stills)
ASK      poe (before the second earth connection) — "I am adding one wire: a connection from the first
         instrument to earth. What happens to the reading?"
         options: Nothing: ground is ground | A current circulates and the reading shifts | The reading goes
         to zero | The reading becomes more accurate
         answer: A current circulates and the reading shifts
         reveal: the second earth connection added, the current named on the cable's return
         explain: Two connections to earth at points that are not at the same potential close a loop, a
         current flows round it, and part of that loop is the signal's own return, so its drop ends up in the
         reading.
         depth: understand    practice: developing models
HARVEST  S57 — "In the last module the optocoupler gave its two sides two different grounds. That is one way out
         of a loop: break the path, keep the information."
-->

<!-- FILLED 2026-10-07: drafted from training-overview Day 3 Module 3; tutor to review -->

<!-- Tutor's note in Chapter 15: "this needs modern touch". The GAP below is that modern treatment. -->

```flow
A significant source of measurement error in some electronic circuits is ground-loop voltage drop and
ground-plane noise.

[[demo]] Animation Bench — two instruments joined by a signal cable. The first runs on its battery, so only
the second is connected to earth.

[[ask]] I am about to add one wire: a connection from the first to earth. What happens to the reading?

[[pause]]

[[reveal]] A current starts to flow round the loop, and the reading shifts.

[[demo]] Here is the picture. Two instruments, each connected to earth through its own mains lead. A
signal cable joins them, and its return conductor connects their grounds a second time. Now there are
two paths between the two grounds, and together they form a closed loop.

Two earth points are rarely at exactly the same potential. So a current flows round the loop, and part
of the loop is the signal's own return conductor. The current makes a voltage in that conductor, and
the reading picks it up: the same mechanism as the shared return track, and as the switching noise
earlier today.

On a real installation the difference between two earth points is mostly at mains frequency, so a
ground loop usually shows up as hum: a 50 Hz ripple riding on the measurement.

The fix is to break the loop without breaking the signal. And never by disconnecting an instrument's
protective earth: that wire is there to keep you alive. Break the loop in the signal path. You have already seen one way: in the last
module, the optocoupler gave its two sides two different grounds. Break the path, keep the information.
```

***

## Differential sensing: the structural fix

Differential sensing measures the difference between two inputs rather than one input against
ground, so the ground difference is rejected rather than read. That is one reason an external ADC's paired
inputs exist.

<!-- PLAN
SHOW     Animation — `ground-return` again: the DMM's high lead stays on the sensor output, its low lead
         moves from the far end of TR to the
         sensor's own ground. Drive: single-ended, load on (about 0.980 V) → differential, load on and off
         (1.000 V both times). Then Figure: the same sensor wired single-ended and differentially across the
         drop, the ADS1115's AIN0–AIN1 pair, and its allowed input range beside each.
         Look for: the drop leaving the reading without anything in the copper changing.
         Status: scene ready (`ground-return` 0.1.0) · needs asset: single-ended against
                 differential SVG (`single-or-differential`, ours to draw)
ASK      checkpoint (before the statement's explanation) — "Where on the path have we already met a difference
         measured instead of a level against ground?"
         items: D1·050 Kelvin sense leads | D1·060 the in-amp and CMRR | D2·020 the ADS1115's input pairs |
         D2·020 the INA226's shunt inputs
         depth: understand    practice: constructing explanations
HARVEST  S16 — "Differential gain ignores what both inputs share; on Day 1 that was CMRR. The ground drop is
         shared by both of our wires, so a differential input ignores it. That is one reason an external ADC
         gives you paired inputs."
FAULT    A ground difference large enough to push one input outside the converter's allowed input range
         (for the ADS1115, anything below its own ground or above its supply; a few tenths of a volt beyond,
         its protection diodes conduct: SBAS444E): the reading can no longer be trusted.
-->

<!-- FILLED 2026-10-07: drafted from training-overview Day 3 Module 3; tutor to review -->

```flow
[[ask]] Where on the path have we already met a circuit that measures a *difference* rather than a
level against ground?

[[pause]]

On Day 1 (060) the in-amp did exactly that, and CMRR told us how well it ignored what the two inputs
had in common. Earlier today (020) we saw that the ADS1115's multiplexer offers two differential input
pairs.

[[demo]] Back to the shared return track, with the load running. The meter, measuring single-ended
against the far end of the track, reads about 0.980 V. Now move its reference lead to the sensor's own
ground, so that it measures the difference between the sensor's two wires.

[[reveal]] 1.000 V, load on or off. Nothing in the copper changed. The ground drop is still there; we
have simply stopped measuring it.

That is differential sensing. Both of the measured wires carry the ground drop in common, and a
differential input ignores what its two inputs share: CMRR, from Day 1. It is the structural fix,
because it does not depend on making the ground perfect.

And that is one reason an external ADC gives you paired inputs. On the ADS1115, wire the sensor's output to
AIN0 and the sensor's own ground to AIN1, and the ground drop is rejected instead of read, as long as
both inputs stay between the converter's own ground and its supply. Check the sign: in our circuit the
sensor's ground is twenty millivolts below the converter's, and the ADS1115 does not allow that. There,
move the converter's ground to the sensor's end of the track, or choose a converter whose inputs may go
below ground.

[[transition]] So ground is not nothing: it is a piece of wire with resistance and inductance, and it
is on the path whether we draw it or not. Tomorrow we keep walking that same stretch of the path,
because the return is not the only thing the wiring adds. The probes and leads themselves bring
capacitance and inductance, and with a quantity that moves, those start to matter.
```
