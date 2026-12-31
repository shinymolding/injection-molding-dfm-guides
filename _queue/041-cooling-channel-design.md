date: 2026-12-31
description: Cooling decides cycle time. How circuit layout, baffles, bubblers and flow rate determine whether a tool ever hits its quoted cycle.

# Cooling Channel Design: Where the Heat Actually Leaves the Part

Cycle time is mostly a cooling question, and cooling is mostly a layout question settled at design. A tool with generous circuits and enough flow runs near its thermal limit; a tool with a lazy layout runs at whatever the steel allows, and no amount of process tuning moves it much.

## What the cooling circuit has to achieve

The circuit has one job: remove heat at the same rate the melt delivers it, so the part is stiff enough to eject without distortion. Two numbers describe whether it can.

The first is the temperature difference between the part surface and the coolant, which sets the heat flux. The second is the difference along the circuit — inlet to outlet — which sets how uneven the two ends of the tool run. A circuit with a large rise along its length produces a mold that is cold at one end and hot at the other, which shows up as warpage before it shows up on a thermometer.

A practical target for most commodity parts is a coolant rise of 2 to 5 °C across the circuit, with turbulent flow throughout.

## Series or parallel: the pressure drop trade

A series circuit pushes all the water through one path. Flow is guaranteed and turbulence is easy to hold, but the pressure drop adds up and the last cavities see warmer water than the first.

A parallel circuit splits the flow. Pressure drop falls, but flow distributes according to resistance, not intention: the path with the least restriction takes most of the water, and the cavity that needs cooling most may get the least.

The usual compromise is a manifold that feeds short parallel branches of equal length, or a series circuit split into two or three zones with separate controls. Equal length matters more than equal diameter, because a longer branch has more resistance regardless of bore.

## Baffles, bubblers and fountains

Deep cores and tall bosses cannot be cooled by a straight drilled line, so the coolant is redirected:

- **Baffle.** A plate inserted into a drilled hole forces water up one side and down the other. Cheap and effective to about two times the hole diameter in depth.
- **Bubbler.** A tube stands inside the hole and water sprays from its top, then returns down the annulus. Better for deep, narrow cores, and the standard answer for boss cooling beyond 2.5 times diameter.
- **Fountain.** A variation with a shaped outlet that directs flow at the tip. Used where the hot spot is at the very end of a core.

All three lose effectiveness if the clearance around the insert is too large: water takes the easy path and the tip stays hot. Fit tolerances on baffles and bubblers are cooling decisions, not machining conveniences.

## Why conformal cooling pays only sometimes

Conformal cooling puts channels where the heat is, following the part surface instead of drilling straight lines. It solves real problems — long thin cores, deep draw walls, hot spots at rib intersections — and it costs real money.

It pays when the part has a hot spot that limits cycle, when scrap from warpage is expensive, or when a family of similar parts justifies the design work. It does not pay when geometry is simple, the base cycle is already short, or volume is low.

The honest test is arithmetic: how many seconds does it remove, what is the machine hour rate, how many parts a year. A conformal insert that removes six seconds on a 30-second cycle at high volume repays quickly; the same insert on a 2,000-part-per-year part never does.

## Flow rate is the number nobody checks

Most tools are designed with adequate channel size and run with whatever pump and manifold the press happens to have. Flow, not channel size, decides whether the water is turbulent.

Reynolds number above roughly 4,000 marks the transition to turbulent flow, and turbulent water carries heat far better than laminar. For a 10 mm channel, that means about 4 to 6 litres per minute; for a 12 mm channel, 6 to 9. A tool running at half those rates behaves like a tool with half the cooling.

Two cheap checks: a flow meter on each circuit at setup, and a thermocouple on inlet and outlet. If the outlet is more than 5 °C above the inlet on a production tool, the flow is too low or the circuit is blocked.

## Reviewing a cooling layout at DFM

Ask for the circuit drawing with channel diameters, lengths, and the intended flow per circuit. Then check five things:

- Every thick section has a channel within two diameters of the surface.
- Bosses deeper than 2.5 times diameter have bubblers, not blind holes.
- Circuits are balanced so the coolant rise is even across the tool.
- Core and cavity have separate control, so the side that shrinks can be run differently.
- The layout shows where the water enters and leaves the plate, and whether hoses will interfere with ejection or robot access.

A layout that cannot answer those five cannot be argued with at trial, and trial is the wrong place to discover a cooling problem.

[Shiny Mold](https://www.shinymold.com/injection-molding/) reviews cooling circuits against part geometry at DFM and specifies flow rates per circuit, so cycle time quoted at RFQ is the cycle the tool actually runs.