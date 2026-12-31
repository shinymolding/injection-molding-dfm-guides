date: 2026-12-31
description: Draft angles fail at the texture, the boss and the deep core, not on the average wall. Rules that hold up in a real tool and on a real drawing.

# Draft Angle Rules That Survive Real Tooling

Draft is the one dimension everyone agrees on in design review and argues about at trial. The arguments come from treating draft as a single number for the whole part, when it is a set of numbers that depend on surface, depth and finish. Getting those numbers onto the drawing early is cheaper than polishing them into the tool later.

## Why draft is a tolerance, not a suggestion

A molded part shrinks onto the core as it cools. Without draft, the part grips the steel, and the force needed to eject it rises until something gives: the part scuffs, the ejector pin pushes through, or the tool is polished back and rebuilt.

Draft buys clearance. Each degree on a 50 mm deep wall gives roughly 0.9 mm per side, enough for the part to release before the surface drags. Below that, release depends on surface finish and on how much the part is still shrinking when the tool opens.

## Minimum angles by surface and depth

Practical minimums that hold for most work:

- **Vertical walls, smooth finish.** 1° per side minimum, 1.5° preferred. Below 1° the surface drags and leaves polish marks.
- **Deep cores and long draws.** Add 0.5° for every 25 mm of depth beyond the first 25 mm, or hold 2° and accept the extra material at the base.
- **Ribs and bosses.** 0.5° per side on ribs is common in glass-filled resins; 1° otherwise. On bosses, 0.5–1° on the outside and 1–2° inside, because the core side has less room.
- **Textured surfaces.** Draft must be added on top of the texture depth, not included in it.

The last point is the one that causes most late rework, so it gets its own rule below.

## Texture changes the number

A texture is a series of undercuts at micro scale. Every 0.025 mm of texture depth needs roughly 0.5° of additional draft to release cleanly, and coarse textures are worse than their depth suggests because the peaks bite.

A VDI 3400 reference of 27 is about 0.025 mm deep and needs roughly 1.5° of draft on top of the base minimum. Reference 33 is around 0.075 mm and typically needs 3° or more. A leather grain on a 2° wall will drag and shear at the parting line even though the drawing says 2° everywhere.

If the texture is specified after the tool is cut — which happens when a customer approves a sample finish late — expect to either reduce the texture depth, add draft by welding and recutting, or accept a visible drag line.

## Draft on bosses, ribs and deep cores

Bosses combine two problems: they are deep relative to their diameter, and the core pin is thin. A 6 mm boss 12 mm deep needs 1° or more inside and a polished core pin; a draft of 0.5° will hold the pin in the part and pull the boss off at ejection.

Ribs are similar but worse, because a rib is a thin wall between two thick ones and shrinks onto the core from both sides. Deep ribs with 0.5° draft and a rough finish will scuff on the first shot. Polish the rib cores and keep the draft at 0.75–1°.

Deep cores — a 150 mm draw on a housing — need a draft check along the full length, not just at the top. A wall drafted 1.5° at the opening can measure 0.8° at the bottom if the model was built from a loft rather than a draft feature.

## Measuring draft on a drawing

Draft rarely appears as a dimension. It appears as a note like "all vertical walls 1° minimum", which cannot be inspected and is routinely violated.

Three habits fix that:

- Dimension draft on the critical walls with a reference angle and a tolerance, the same way you would dimension a radius.
- Call out texture depth and the draft that assumes it, in the same note.
- Ask for a section view through the deepest core at DFM, with the measured angle printed on it.

A molder who returns a DFM report without a draft section has not checked it, regardless of what the report says.

## Where draft gets negotiated away

The pressure to remove draft comes from function, not from tooling. A sealing face wants to be vertical. A snap fit wants a straight wall. A visible surface wants a crisp edge.

The workable answers:

- **Keep the function vertical, draft the rest.** A 5 mm vertical band on a sealing face with 1.5° above and below usually seals and releases.
- **Use a slide instead of draft.** Where a wall must be truly vertical, a side action costs less than a scrapped part run, but adds maintenance and cycle time.
- **Trade draft for polish.** A mirror-polished core can release at 0.5° in some resins; the same wall in a textured tool will not. This is a tooling decision, not a design one, and should be recorded.

[Shiny Mold](https://www.shinymold.com/precision-mold-making/) checks draft by surface and depth at DFM, before the tool is cut, and returns the section views with the angles marked. If a wall must stay vertical, say so at quotation so the slide or the polish is priced in rather than added later.