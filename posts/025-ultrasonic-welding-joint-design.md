date: 2026-12-17
description: Energy director versus shear joint, the geometry that decides weld strength and seal, material pairs that weld cleanly, and the tolerances that keep flash off the visible face.

# Ultrasonic Welding Joint Design: Energy Director or Shear Joint

Ultrasonic welding joins two molded halves without screws, inserts or adhesive, in well under a second. It also fails in ways that look like material problems and are almost always joint design problems: a weld that is strong at the gate end and weak at the far corner, flash on a visible face, or a seal that holds on the first ten parts and leaks on the hundredth.

## Two joint types, two jobs

**Energy director.** A triangular ridge molded on one mating face. It touches the opposing surface first, concentrates the ultrasonic energy into a small volume, and melts before the surrounding walls do, flowing into the gap and bonding the two faces. It is fast, simple and the default for joints that carry load but do not have to seal.

**Shear joint.** A stepped interference fit where one wall slides inside another and the two melt against each other along a vertical face. It is slower and far more sensitive to molding tolerance, but it produces a continuous weld line around the whole perimeter, which is why sealed enclosures use it.

Choosing between them is a sealing decision first and a strength decision second. An energy director joint can be strong in tension but will not hold a water seal; a shear joint seals but needs the walls to be stiff enough that they do not deflect away from each other under the horn.

## Energy director geometry

The ridge has to be tall enough to fill the joint gap and small enough to melt completely rather than collapse and flood the surrounding area. Useful starting ranges:

- Height scaled to wall thickness, commonly a fraction of a millimeter on small enclosures and up to about 1 mm on larger parts.
- Apex angle between roughly 60° and 90°; a sharper apex concentrates energy faster but is harder to mold and more prone to breaking in handling.
- Base width proportional to height, with the ridge centered on the mating face, not at its edge.
- A flat, supported land on either side of the ridge so the parts can register before melting starts.

The mating face must be flat. Draft, a step or a sink mark behind it creates an uneven gap, so the weld runs hot on one side and cold on the other.

## Shear joint geometry

The shear joint works by interference: the inner wall is molded slightly larger than the recess it enters, so the two surfaces rub and melt as the horn pushes them together. Typical interference is small — a few tenths of a millimeter — and the joint needs a shoulder or a stop to control how far the parts collapse.

Two failures dominate: a thin outer wall deflects outward instead of melting, and excessive interference jams the parts before the interface reaches welding temperature, leaving a partial weld and a visible gap.

## Material pairs

| Material pair | Weld result | Note |
| --- | --- | --- |
| ABS to ABS, PC to PC | Excellent | Same amorphous material, wide process window |
| PC to ABS | Fair to good | Bonds, but the interface is brittle; avoid for structural joints |
| PP, PE, POM | Poor to fair | Semi-crystalline; melts sharply and needs higher amplitude |
| Glass-filled grades | Reduced | Filler absorbs energy and interrupts the bond |
| Very different melt temperatures | Not recommended | One side melts before the other softens |



## Details that decide the result

**Locate before you melt.** A tongue-and-groove or a step should bring the two halves into position before the ridge touches down. If the parts can shift sideways during the weld cycle, the joint will be strong on one side and open on the other.

**Keep flash away from the visible face.** Melt has to go somewhere. A small overflow groove on the inside face captures it; if the only path is outward, it appears on the cosmetic surface and has to be trimmed, which is exactly where a trimmed witness line shows.

**Support the wall.** The anvil must back the joint directly; an unsupported thin wall flexes, absorbs the energy and welds unevenly, or melts through. A joint on a 1 mm wall needs local thickening, not a longer weld time.

**When welding is the wrong answer.** Do not weld parts that must be reopened, parts containing components sensitive to 20 kHz vibration, or joints between materials with very different melt temperatures. In those cases a snap fit with screws, or an insert-molded threaded boss, is more predictable.

[Shiny Mold's toolroom](https://www.shinymold.com) builds welding joints into the tool from the start — the ridge, the groove, the locating step and the flash channel are all steel features, and adding them after the tool is cut usually means a weld insert and a week of schedule. Reviewing the joint on the drawing costs an afternoon.

## Takeaway

Pick the joint from the sealing requirement, size the energy director or the interference from the wall thickness, confirm the material pair will bond, and design a place for the melt to go that is not the visible face. A welded joint that holds is one where the tool made room for the process.