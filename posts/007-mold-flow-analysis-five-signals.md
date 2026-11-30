date: 2026-11-27
description: Five mold flow outputs that should change tool design, and the three inputs that make an analysis trustworthy in the first place.

# Reading a Mold Flow Analysis Result: Five Signals That Change Tool Design

A simulation report has value only if it changes a decision that is expensive to reverse later. Most reports contain dozens of plots; the ones that matter to a tool designer are few. These five, read in this order, are what turn a colour map into a steel decision.

## First, check the three inputs that decide whether the result means anything

Before reading any output, confirm the material card, the mesh and the boundary conditions. A simulation built on a generic viscosity curve, a coarse mesh across thin ribs, and a fill time guessed from a similar part will produce confident-looking plots that describe a different part.

- **Material card**: the grade, filler content and lot-to-lot variation. A 30% glass-filled grade does not behave like an unfilled one, especially across the flow direction.
- **Mesh**: thin ribs and bosses need enough elements through thickness to predict a weld line position. If the mesh coarsens where the part is most critical, the output is decorative.
- **Boundary conditions**: melt temperature, mold temperature, injection time and packing profile. These are the variables the process engineer will own, so they must be stated explicitly.

## Signal 1: pressure at the end of fill

The pressure at the last point to fill tells you whether the part can be packed at all. If end-of-fill pressure is a large fraction of the available injection pressure, packing has almost no headroom, and every cosmetic or dimensional problem will be blamed on the machine. The design response is a gate position change or an additional gate, decided before the cavity is cut.

## Signal 2: weld line location and meeting angle

Weld lines are not automatically defects, but their location is a design decision. A weld line across a Class A face, across a sealing land, or along a snap feature will fail either cosmetically or mechanically. Move the gate, change the part thickness locally, or add an overflow well — all three are tool decisions, not process settings.

## Signal 3: air trap points

Air traps predict burn marks, short shots and, in severe cases, corrosion at the tool surface. The correct response is venting designed at those exact locations, plus a check that the parting line can actually vent there. A report that shows air traps and a tool drawing without vents at those points is a report nobody read.

## Signal 4: volumetric shrinkage and warp tendency

Shrinkage maps hide the important detail: the difference between regions, not the average. A part with uniform 1.8% shrinkage still warps if one end is held by a rib and the other is free. The design response is to balance wall thickness and cooling, and to define the fixture or checking method that will hold the part during measurement.

## Signal 5: shear rate and shear stress at the gate and in thin sections

High shear at the gate causes stress marks, gate blush and, in glass-filled grades, filler orientation that changes local shrinkage. Shear stress above the material's limit in a thin section predicts delamination or short shots at the boundary of the process window. The response is gate size and land length, decided while the gate insert is still a drawing.

## What the report cannot decide for you

| Signal | Misread as | Correct reaction |
| --- | --- | --- |
| End-of-fill pressure | "The press is too small" | Change gate position or gate count |
| Weld line | "We will run it hotter" | Accept, relocate, or add overflow |
| Air trap | "Increase venting at the parting line" | Vent at the specific trap location |
| Shrinkage map | "Use the average for the tool" | Build a shrinkage map by region and wall |
| Shear stress | "Slow the injection" | Enlarge the gate, shorten the land |

## Takeaway

Read the inputs before the outputs, then ask of every plot: which drawing dimension changes because of this? If nothing changes, the plot is not a finding. Mold flow is a design-review tool, not a report to file. Related DFM notes are published at [www.shinymold.com](https://www.shinymold.com).