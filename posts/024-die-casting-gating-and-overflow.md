date: 2026-12-16
description: How gate velocity, fill time, gate type and overflow placement decide whether a die casting fills or scrapes, and how to read a defect back to the runner.

# Die Casting Gating and Overflow: Where the Metal Enters Decides the Rest

In die casting, the gate is the smallest opening in the whole process and the one that sets the most. Gate area and velocity fix fill time, fill time fixes whether the cavity fills before the metal skins over, and the location of the gate fixes where the last metal arrives — which is where the porosity, cold shuts and flow marks will be.

## Gate velocity and fill time come as a pair

Gate velocity is the speed of the metal through the gate throat. Typical production values sit in the range of roughly 30 to 60 m/s for general castings, higher for thin walls that would otherwise freeze before filling, lower where the alloy is prone to turbulence-related defects.

Fill time is the cavity volume divided by the flow rate the gate can deliver. For a wall in the 2 mm range, fill times commonly land between 20 and 60 ms. The exact window depends on alloy, wall thickness, and how far the metal has to travel from the gate, and every number here should be confirmed by flow simulation and then by trial, not copied from a table.

The trap is choosing velocity to fix a filling problem that is really a venting problem. Raising velocity fills the cavity faster but also entraps more air, and the porosity moves rather than disappears.

## Three gate types

| Gate type | Strength | Where it fits |
| --- | --- | --- |
| Fan gate | Spreads metal across a wide front, low turbulence | Flat, large-area parts such as covers and housings |
| Tapered runner with a narrow gate | Easy to trim, concentrates flow | Small, thick-section parts, brackets, bosses |
| Tangential gate | Directs flow along a wall, good for circular parts | Cylindrical or ring-shaped castings |

A fan gate is the default for thin, flat enclosures because a wide front arrives at the far wall at roughly the same time everywhere. A narrow gate feeding a big flat area produces a jet that runs to the far side, splashes, and leaves cold shuts where the two fronts meet without fusion.

## Overflow is the end of the flow path, not a dump

Overflow wells serve three purposes: they give the first, coldest metal somewhere to go, they carry air out of the cavity, and they hold the shrink porosity away from the casting.

Placement rules that hold up in practice:

- Put overflow at the last point to fill, verified in simulation rather than assumed from geometry.
- Put overflow where two flow fronts meet, because that is where cold shuts and oxide folds form.
- Keep overflows connected to the cavity with a short, generously sized neck so metal flows into them and does not freeze at the entrance.
- Do not place an overflow where it will be machined away later unless the porosity it holds is acceptable in the finished surface.

Venting is the other half: an overflow with no vent behind it is a dead end that fills and stops. Air has to leave through the die parting line, ejector pin clearances or dedicated vents, and it has to leave faster than the metal arrives.

## Reading defects back to the gate

Most casting defects point to a specific part of the gating system if you read them in the right order.

| Defect | First place to look |
| --- | --- |
| Cold shut or flow mark | Gate location and fill time; fronts meeting too cold |
| Gas porosity near the gate | Gate velocity too high, turbulence entraining air |
| Shrink porosity away from the gate | Insufficient intensification or missing overflow at the hot spot |
| Blisters after heat treatment | Entrapped gas; gating and venting together |
| Erosion at the gate | Velocity too high for the alloy and the die steel |

The sequence matters. Porosity near the gate and porosity at the far end are different problems with opposite fixes, and shot profile changes cannot compensate for a gate in the wrong place.

## Bringing gating into the DFM conversation

Gating is decided by the die caster, but part geometry constrains it. A boss on the far side of a deep pocket will not fill from a gate on the near wall. A wall that thins from 3 mm to 1.5 mm in one step gives the flow nowhere to go. Ribs that cross the flow path create weld lines exactly where the part needs strength.

[Shiny Mold](https://www.shinymold.com) reviews die-cast part geometry against the intended gate position before the die layout is frozen, because moving a gate costs a week while moving a boss costs a die insert. The review output is a gate and overflow concept the die caster can start from, not a finished runner design.

## Takeaway

Set gate velocity and fill time as a pair, pick the gate type to match the part's shape rather than its convenience, and place overflow at the last-to-fill point with a vent behind it. Then read every defect back to the gate before changing the shot profile — most casting problems are decided before the plunger moves.