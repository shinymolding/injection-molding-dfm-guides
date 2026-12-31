date: 2026-12-31
description: Four cavities that fill unevenly are a runner problem, not a press problem. How balance is judged, adjusted and accepted on a real tool.

# Multi-Cavity Balance: Why Four Cavities Do Not Fill Equally

A four-cavity tool that fills one cavity first and one last is not a four-cavity tool. It is a one-cavity tool with three parts attached, and the customer discovers it when the last cavity flashes while the first is still short. Balance is a tooling property, decided by runner geometry long before anyone touches a process setting.

## What balance means in practice

Balance is the difference in fill time and part weight between cavities, measured on the same shot. A tool is balanced when every cavity fills at the same moment, packs at the same pressure, and produces parts within the same weight band.

Two numbers describe it: weight spread across cavities on a short-shot series, and cavity pressure difference at the end of packing. A practical acceptance target for commodity parts is within 2–3 percent on weight; engineering parts with tight tolerance stack-ups want better.

## Runner layout: naturally balanced vs trapezoid

A naturally balanced runner splits flow geometrically. Every path from sprue to gate has the same length and the same number of turns, so the melt arrives together. It costs more steel and more scrap, and it is the only layout that stays balanced across materials and melt temperatures.

A trapezoid, or H-pattern, runner is shorter and cheaper but balances only at one flow rate. Change the material, the melt temperature or the injection speed and the cavities separate. Most tools that "lose balance after a material change" are trapezoid layouts being asked to behave like naturally balanced ones.

Full-round runners balance better than trapezoid cross-sections because the flow front stays symmetric. Half-round and modified trapezoid runners introduce a shear layer that makes the two sides of the runner fill differently, which shows up as a cavity-to-cavity difference that no amount of gate trimming fully removes.

## The first shot tells you more than the simulation

Fill simulation is useful for choosing a layout. It is not evidence that the tool is balanced, because it assumes a melt temperature and a viscosity the press will not reproduce exactly.

The measurement is cheap: run a short-shot series, stop the shot at 60, 70, 80 and 90 percent fill, weigh the parts from each cavity, and record fill order. A tool that fills all cavities within one short-shot step is balanced in practice. A tool that needs three steps of pressure increase to fill the last cavity is not.

Do this before texture, before polishing, and before the customer sees a sample. Balance adjustments mean cutting steel, and cutting steel after texture means re-texturing.

## Balancing by gate size, not by pressure

The instinct when one cavity is short is to raise injection pressure. That fills the short cavity and overpacks the others, and it hides the problem until the tool runs in a different press.

The correct lever is gate size. Enlarging the gate on the late cavity reduces its pressure drop and brings it forward; reducing the gate on the early cavity slows it. Gate land length matters as much as diameter — a long land adds resistance that a diameter change does not fix.

Gate trimming is iterative and directional: change one gate, run the short-shot series again, compare weights. Expect two or three rounds on a trapezoid runner and one on a naturally balanced layout.

## Family molds and the balance trade-off

A family mold puts different parts in one tool, which is why it never balances in the strict sense. The cavities have different volumes, so they need different gates, and the pressure that fills the largest cavity overpacks the smallest.

The workable approach is to balance fill time rather than pressure: size each gate so all cavities finish filling together, accept that packing pressure will differ, and dimension the small parts so they still meet tolerance at the pressure the big cavity needs. If the small part's tolerance cannot survive that, it does not belong in the family mold.

## Acceptance criteria for a balanced tool

Write the criteria into the tool approval rather than leaving them to the trial report:

- Short-shot series fills all cavities within one step.
- Part weight spread across cavities within the agreed band, measured on ten consecutive shots.
- No cavity requires more than the agreed pressure to fill at the production settings.
- Cavity pressure difference recorded at the end of packing, with the value stated.
- Balance verified with the production material, not a substitute.

A tool accepted on those five points rarely develops balance problems later, because the evidence exists and can be rechecked after a material change.

Balance is part of [custom injection mold engineering](https://www.shinymold.com/custom-injection-mold/) rather than a process setting, which is why Shiny Mold balances runners on the short-shot series before texture and reports the weight spread per cavity with the trial samples. If your current tool fills unevenly after a resin change, the runner layout in the DFM file is the first place to look.