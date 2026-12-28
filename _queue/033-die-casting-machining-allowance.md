date: 2026-12-29
description: How much machining allowance a die casting needs, where the casting actually moves, and why the datum should come from the casting rather than the drawing.

# Die Casting Machining Allowance and Datum Strategy

A die casting is almost never used as cast on its functional surfaces. It arrives at the machining centre with draft, parting-line flash and a shrinkage pattern, and the machinist has to find enough material to clean up every critical face. Allowance is the budget for that cleanup, and it is decided on the part drawing long before anyone sees a casting.

## Allowance is a design decision, not a shop preference

Too little allowance and the casting cleans up only partly: a machined face breaks out into as-cast skin, and the part is scrapped. Too much allowance and the casting gets heavier, fills worse at the far end, and costs more in metal and machining time.

The usual starting point for a machined face is a small allowance on each surface, larger on faces that will be milled flat than on faces that only need a skim. The number has to cover three separate movements: casting shrinkage, die-related variation between cavities and shots, and the geometric error introduced by draft and parting line.

## Where the casting actually moves

**Shrinkage.** Aluminium and magnesium alloys shrink as they solidify, and the amount depends on wall thickness and local thermal mass. A thick boss pulls more than a thin wall two centimetres away. Allowance on a face adjacent to a heavy section is not the same as on a thin flange.

**Draft.** Every vertical wall has draft, so the "as-cast" surface is not parallel to the nominal surface. A face drafted at one degree per side drifts by roughly a millimetre over fifty millimetres of height, which is often more than the machining allowance.

**Parting line and flash.** The parting line is a step, and the flash that forms there has to be removed or machined through. A face that sits exactly on the parting line is the worst place for a tight machining allowance.

**Die wear and thermal movement.** A die that has run a hundred thousand shots is not the die that made the first casting. Wear at the gate and on cores shifts local dimensions, and thermal growth during a run changes the casting slightly from cold-start parts.

## Allowance by surface

| Surface type | Typical allowance | Reason |
| --- | --- | --- |
| Flat face, milled | Moderate | Must clean up draft and parting step |
| Sealing face | Moderate, controlled flatness | Leak path needs full cleanup and flatness |
| Bore or boss to be drilled | Generous in diameter | Position comes from the casting, size from the tool |
| Cosmetic as-cast face | None | Any cleanup destroys the texture |
| Mating step or groove | Tight, well specified | Too much allowance destroys the feature |

These are starting values. The die caster's flow simulation and the machinist's setup plan together decide the final numbers, and both should see the drawing before the die is cut.

## Datum strategy: measure from the casting

The most common machining failure is a datum that exists only on the drawing. A datum defined on an as-cast surface is not a plane; it is a wavy, drafted skin. Clamping to it produces a setup that varies from part to part, and the machined features inherit that variation.

The practical approach is to define datums on features that will be machined in the first operation, then machine everything else from those. If a casting must be located on an as-cast surface, the drawing should say so and the fixture should use a three-point support rather than a full-face contact that rocks on the draft.

For a housing, the usual sequence is: locate on two as-cast pads and one cast boss, machine the main face and two bores, then use those machined features for every subsequent operation. This keeps the machined geometry consistent even when the casting moves.

## Fixture and first operation

The first operation sets everything. It needs enough clamping force to hold a part that is being cut on interrupted surfaces, and enough compliance that the casting is not distorted by clamping — a thin-walled enclosure clamped on its walls will spring back after machining and produce a bore that is round in the fixture and oval on the bench.

Where distortion is likely, the part should be rough machined, stress-relieved if the alloy and process allow, then finished. For most enclosures, a single finishing pass with light clamping is enough, provided the casting was stress-relieved by the die design rather than by hope.

What belongs on the drawing:

- Machining allowance stated per surface, not as one global note.
- Datum features identified as machined or as-cast, with the sequence stated.
- As-cast surfaces marked "no machining" so they are not cleaned up by habit.
- Casting tolerance separate from machining tolerance, so the two are inspected differently.
- Any feature that must be machined before or after another, in order.

Allowance tables and datum conventions for our die-cast programmes are described at [www.shinymold.com](https://www.shinymold.com).

## Takeaway

Allowance exists to cover shrinkage, draft, parting step and die wear, and it differs by surface. Define datums on machined features, sequence the operations so the first one holds, and write the allowance on the drawing per face. A casting that machines cleanly is one whose allowance was designed, not discovered at the machine.