date: 2026-12-02
description: Design rules for insert moulding, covering metal insert preparation, wall thickness around inserts, thermal mismatch and the failures that appear after thermal cycling.

# Insert Moulding: Design Rules for the Metal-to-Plastic Interface

Insert moulding looks straightforward: put a metal part in the tool, close it, mould plastic around it. The failures that follow are rarely visible on the first inspection. They appear as cracked bosses after thermal cycling, water ingress at the interface, or a metal insert that rotates under torque three months later.

Almost all of them are decided by four design details.

## Rule 1: the plastic wall around the insert has a minimum, and it is not the same everywhere

The wall around an insert must absorb shrinkage stress. If the wall is too thin, it either cracks or shows a sink mark on the visible face. If it is too thick, it introduces a heavy section that cannot be packed, and the interface becomes a void.

The practical approach is to keep the wall around the insert roughly equal to the nominal wall of the part, and to add ribs or gussets outside the insert area rather than thickening around the metal. Thickness around an insert should be a specified minimum on the drawing, with a note about which direction is measured.

## Rule 2: the insert needs to be held, not just inserted

A cylindrical insert in a round pocket will rotate. Design against rotation mechanically:

- Knurling or a flat on the insert, matched by the pocket.
- A shoulder that seats against a machined face, so axial position is defined by steel rather than by plastic.
- A small interference where the insert is gripped, defined by tolerance, not by hope.

Rotation resistance should be verified by torque test on the first article, with the acceptance value written in the drawing notes.

## Rule 3: preheat the insert before moulding

A cold steel insert chills the melt that touches it. The result is a weak weld line at the insert boundary, uneven gloss, and sometimes a short shot in a thin section next to the metal. Preheating the insert to a defined temperature reduces that effect and stabilises the process. The preheat temperature belongs in the process sheet, not in the operator's judgement.

## Rule 4: design for the thermal expansion difference

Metal and plastic expand at different rates. A rigid interface that is fine at 20 °C can crack at 60 °C in service. The design responses:

| Situation | Risk | Countermeasure |
| --- | --- | --- |
| Large insert in rigid plastic | Interface stress, cracking after thermal cycling | Use a slightly compliant plastic, add a stress relief gap |
| Glass-filled plastic around steel | High shrinkage, high stress concentration | Radius every corner, avoid sharp step at the boundary |
| Insert with sharp corners | Crack initiation | Radius the metal, not only the plastic |
| Through-insert exposed on both faces | Water path along the interface | Seal by design: seat the insert against a machined land |
| Insert in a thin wall | Short shot, weld line at the metal | Increase local wall, adjust gate position |

## What to put on the drawing

- Insert material, finish and any knurl or flat, as a purchased-part specification.
- Insert seating face and axial datum.
- Minimum plastic wall around the insert, with the measurement direction.
- Preheat temperature range and maximum time out of the oven.
- Torque acceptance value and pull-out force, with the test method.

## Validate on the first article, then again after cycling

A first-article inspection proves the part as moulded. It says nothing about the interface after thermal cycling. Run a small batch through the service temperature range and inspect for cracks at the insert boundary and for movement under torque. That test is cheap and finds the failures that would otherwise appear in the field.

## Takeaway

Insert moulding is decided by wall thickness around the metal, mechanical retention against rotation, insert preheat and allowance for thermal mismatch. Write all four into the drawing, and test the interface after cycling, not only after moulding. Shiny Mold reviews insert designs in the same DFM pass as gating and cooling, and documents the preheat and torque acceptance criteria. More notes at [www.shinymold.com](https://www.shinymold.com).