date: 2026-12-31
description: Clamp force is a calculation, not a guess. How to estimate projected area and cavity pressure, and when tonnage is the wrong constraint to chase.

# Clamp Force and Machine Tonnage: How to Size a Mold Before You Quote

Tonnage arguments usually start late, after a tool exists and a molder says the press is too small. The number that decides the argument can be estimated from the part in ten minutes, before the mold is quoted, and it belongs in the RFQ rather than in the first trial report.

## What clamp force actually has to overcome

The clamp does one job: hold the two halves of the tool shut while the melt pushes them apart. The separating force is the cavity pressure multiplied by the projected area of everything the pressure acts on — part, runner, and any overflow.

Two things get forgotten in that sentence. Projected area is measured on the parting plane, so a deep part with a small footprint needs less force than its volume suggests. And cavity pressure is not injection pressure: pressure drops across the sprue, runner and gate, so the pressure at the gate is lower than the pressure at the nozzle. Sizing on machine pressure overstates the requirement, sometimes by a factor of two.

## A working estimate you can do from the part

Multiply projected area by an assumed cavity pressure, then add a margin:

- **Projected area.** Part footprint on the parting line, plus runner area, times the number of cavities.
- **Cavity pressure.** Rough ranges that hold for most commodity work: unfilled PP 300–500 bar, ABS 400–600 bar, PC and glass-filled engineering resins 500–800 bar. Thin walls and long flow paths push toward the top of the range.
- **Margin.** 1.1 to 1.2 on the result. Higher if the part has a large flat face that deflects easily.

A 200 × 150 mm housing is 300 cm² of projected area. At 400 bar — about 400 kgf/cm² — the separating force is roughly 120 tonnes. With a 1.2 margin the requirement is about 144 tonnes, which puts the tool on a 150 to 180 tonne press rather than a 250 tonne one. That difference is usually visible in the price.

## Cavity count changes the number, not the method

Four cavities means four times the part area, plus the runner. A four-cavity version of that housing needs around 500 tonnes before margin, which is why cavity count and press size are negotiated together rather than separately.

Family molds behave worse than the sum of their parts. The largest cavity sets the pressure requirement, but the smallest cavity suffers first when you run at that pressure, so a family tool is often sized for the biggest part and then run below its capability to protect the rest.

## When tonnage is not the constraint

A press can have enough clamp force and still be the wrong machine. The binding limits are usually:

- **Shot capacity.** Total shot weight, including runner, against barrel capacity at 20–80 percent of rating.
- **Tie bar spacing and platen size.** Mold base width plus clearance for clamps, hoses and hot runner wiring.
- **Daylight and clamp stroke.** Enough opening to clear the part and the runner handling.
- **Ejector stroke and pattern.** Whether the ejector plate can reach the part and whether the pattern matches the mold.
- **Access.** Robot entry, slide clearance, and room for a hose manifold on the operator side.

A tool built for a 180 tonne press with a 400 mm tie bar gap will not fit a 250 tonne press with narrow bars, no matter how much force the bigger machine has.

## Signals that the quoted machine is too small

When a mold runs on a press at its limit, the symptoms appear in a predictable order:

- Flash at the parting line, worst near the gate and on the side farthest from the sprue.
- Short shots that disappear when injection pressure is raised, then return when pressure is reduced to control flash.
- Visible mold breathing — the plates separate slightly during fill and slap shut at the end of injection.
- Part weight drifting between shots while settings are unchanged.
- Burn or discolouration at the last point to fill, from air pushed ahead of the melt.
- Uneven flash left to right, which usually points at platen or tie bar deflection rather than at the tool.

Any two of those together are worth a clamp force check before adjusting the process.

## What to send a molder with your RFQ

Give the molder the inputs, not the conclusion: part volume and material, wall thickness, projected area on the parting plane, intended cavity count, annual volume and expected shot count over tool life, texture and colour requirements, and the press range you expect to run in.

A molder who receives those numbers can size the tool and the press together and quote a machine hour rate that will hold. A molder who receives a 3D file and a target price will size the tool to the price, which is how tools end up on presses they cannot run.

[Shiny Mold](https://www.shinymold.com/injection-molding/) builds custom injection molds sized against the press they will run on, with clamp force, shot capacity and mold base dimensions checked at quotation. If the RFQ stage is where your tonnage questions start, send the projected area with the part.