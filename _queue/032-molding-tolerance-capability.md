date: 2026-12-28
description: Which tolerances a molding process can actually hold, where the variation comes from, and how to set limits that survive capability studies instead of triggering rejections.

# Tolerances a Molded Part Can Actually Hold

A drawing tolerance is a promise, and the process has to keep it for the life of the tool. Most tolerance disputes are not about a part being "bad"; they are about a limit that was written without knowing what the process can hold, on a feature whose variation nobody measured before the tool was cut.

## The promise has three owners

Tolerance on a plastic part is shared between the tool, the process and the material. The tool decides position: where a boss sits relative to a datum is fixed by steel and does not drift. The process decides size: wall thickness, bore diameter and flatness move with packing, temperature and cycle. The material decides how much everything moves after ejection, through shrinkage and moisture absorption.

That split matters because it tells you which limits are easy and which are expensive. Position tolerances are cheap to hold once the tool is right. Size tolerances on a thin wall are expensive because they require a stable process window that the plant has to maintain on every shift.

## Where the variation actually comes from

- **Tool:** cavity-to-cavity differences, core shift, insert wear, ejector and slide repeatability.
- **Process:** melt temperature, mold temperature, packing pressure and time, cooling time, cycle-to-cycle drift.
- **Material:** batch-to-batch shrinkage, filler orientation, moisture content before molding.
- **Measurement:** fixture, datum choice, temperature at measurement, and how long after molding the part was measured.

The last one is the most underrated. A part measured one hour after ejection is still relaxing; a thin wall can move measurably in a day. A tolerance that is met at the machine and missed at incoming inspection is usually a measurement-timing problem before it is a molding problem.

## What a process can reasonably hold

Exact numbers depend on material, wall thickness and feature, so treat these as orders of magnitude rather than specifications:

| Feature | Reasonable band | Notes |
| --- | --- | --- |
| Overall dimensions on a stable wall | Tight on a well-controlled process | Improves with mold temperature control |
| Wall thickness | Moderate | Driven by tool and packing, hard to hold on thin sections |
| Bore diameter and roundness | Moderate to tight | Needs a well-cooled core and a round gate |
| Boss position | Tight | Tool-determined, does not drift |
| Flatness on a large panel | Loose to moderate | Warpage is the binding constraint, not the machine |
| Gate and parting line witness | Cosmetic, not dimensional | Judge against a sample, not a number |
| Surface texture and gloss | Cosmetic | Needs a master plaque |

A tolerance written tighter than the process can hold does not improve the part. It converts a good part into a rejected one, and it moves the argument from engineering to inspection.

## The stack-up that decides assembly

Individual tolerances are rarely the problem; the chain is. A cover that must sit flush against a frame is governed by the sum of the cover's own variation, the frame's variation and the locating features that position one against the other.

The right way to review a chain is to list every contributor with its tolerance, then ask which two or three dominate. Usually one contributor carries most of the stack, and tightening it is cheaper than tightening everything. Statistically stacked tolerances assume independence; molded features on the same part are often correlated, which is why a worst-case check is still worth doing for critical interfaces.

That conversation belongs in [the tolerance stack-up review behind a tool design](https://www.shinymold.com), not in a rejection report three months later.

## Measuring capability, not arguing about a part

Before accepting or rejecting a tolerance, run a capability check: mold thirty parts from the same cavity across several cycles, measure the feature with a defined method at a defined time, and compute the spread against the tolerance.

If the process spread consumes more than about three quarters of the tolerance band, the limit is at risk even when every part currently passes. If it consumes less than half, the limit is comfortable. Between those, the process needs tightening before the drawing is released for production.

Two practical rules: measure the feature the way the customer will, and state the time after molding in the report.

When to tighten and when to leave it:

Tighten a tolerance when the feature is functional — a sealing face, a bearing bore, an interface that carries a stack. Leave it loose when the feature is cosmetic or when a secondary operation sets the final size anyway.

The expensive mistake is tightening everything at once. It raises tool cost, slows the process, and makes the part harder to inspect without improving the assembly. The useful move is to find the two contributors that dominate the chain and control those.

## Takeaway

Set tolerances from measured capability, split them into tool-controlled and process-controlled features, and check the stack before the drawing is frozen. A tolerance the process can hold is a quality tool; a tolerance it cannot hold is a permanent argument.