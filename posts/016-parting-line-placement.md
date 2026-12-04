date: 2026-12-04
description: How parting line placement decides cosmetics, flash location, venting and tool strength, and the four checks that belong on the drawing before the cavity is cut.

# Parting Line Placement: Where to Split the Tool and Why It Matters

The parting line is usually decided early and often casually: it follows the largest outline, and everyone moves on. That decision then fixes where flash appears, which faces can be polished, where air can escape, and how strong the tool is around deep cores. Changing it later means recutting steel, so it is worth thirty minutes on the drawing.

## The four things the parting line decides

- **Where flash will be.** Flash forms along the split. On a visible face, it means a finishing operation on every part. On a hidden edge, it costs nothing.
- **Which surfaces can be polished.** A parting line across a Class A face puts a witness line where nobody wants one; the fix is a different split, not more polishing.
- **Whether the tool can vent.** Air has to leave along the split. A parting line that lands on a sealing land or a machined face gives trapped air nowhere to go.
- **How the tool handles ejection.** The split defines what stays on the core and what stays in the cavity, which decides ejector layout and the risk of drag marks.

## Placement options and their costs

| Split location | Advantage | Cost |
| --- | --- | --- |
| Along the largest outline, at mid-height | Simple tool, easy machining | Flash often lands on a visible face |
| At a natural edge or a designed step | Flash hidden by design intent | Adds a small step to the part geometry |
| On a machined face that is already finished | Flash removed with the machining operation | Requires the machining step to be planned |
| Offset to keep the visible face in one half | Cosmetic surface has no witness line | Tool becomes asymmetric, cooling and ejection harder |
| Split around an insert | Metal-to-plastic interface hidden | Insert seating and flash control become critical |

## The cosmetic rule that saves arguments

If a face is grained or textured, the parting line must be placed where the grain break hides it, and the draft has to be designed against that texture. A parting line moved after texturing is a tool modification, not a design change. Freeze texture, then fix the split, then cut.

## Venting follows the split

Vents are cut along the parting line at the last points to fill. If the split runs against a sealing land, or if the shut-off is a hard vertical face, the air has nowhere to escape and venting has to be solved with ejector clearances and insert gaps instead — a compromise, not a design.

Decide the vent locations and the split at the same time. A split that looks clean on the drawing but leaves the last fill point against a shut-off is the reason a tool burns at one corner.

## What to put on the drawing

1. The parting line location, with dimensions to datum, not "along the outline".
2. A note on which face is cosmetic and which is machined, so the tool maker can prioritise.
3. Vent locations with depth and land length, and the expected vent maintenance interval.
4. Shut-off angles and the contact width on any vertical shut-off, since these decide both flash control and tool life.

## Takeaway

The parting line decides flash, cosmetics, venting and ejection at once, so it deserves a drawing callout and a short review rather than a default. Shiny Mold reviews parting line placement together with gating, venting and ejection in the same DFM pass, because those four decisions constrain each other and the cheapest fix is the one made on paper. More notes from [Shiny Mold](https://www.shinymold.com).