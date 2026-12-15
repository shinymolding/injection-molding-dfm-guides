date: 2026-12-15
description: What the SPI finish scale actually specifies, why texture depth forces extra draft, and how to write a surface callout a toolmaker can cut and a molder can inspect.

# SPI Mold Finish and Texture: Writing a Surface Callout That Works

Most drawings carry a note like "SPI B-1" or a texture number, and everyone signs off. Then the first samples come back glossy where the customer expected matte, or the texture drags near the end of the cavity and leaves a polished streak on every part. The finish callout is a manufacturing instruction, and like any other instruction it has to be complete enough to execute.

## The SPI scale describes the steel, not the part

The SPI mold finish scale runs from A-1, a mirror polish, through the B range of semi-gloss finishes, the C range of matte finishes, and the D range of patterned textures. Each step is defined by the abrasive sequence applied to the steel and by the visual result it produces.

The part surface is a consequence of that steel surface, not a copy of it. Material, flow, mold temperature and packing all shift gloss. A B-2 steel that molds a satin part in ABS can mold a noticeably glossier part in a high-flow grade, and a glass-filled material will never reproduce fine polish because the filler shows at the surface.

This is why a customer sample cannot be matched by naming a finish alone. A gloss target has to be translated into a steel finish plus a material plus a process window, and the three are confirmed together on the first trial.

## Texture depth sets the draft requirement

A texture is a pattern etched into the steel, and every peak of that pattern is an undercut against the draw direction. The deeper the pattern, the more draft the wall needs, or the more the surface drags during ejection.

A common industry starting point is roughly one additional degree of draft per 0.001 inch of texture depth, about 25 µm. It is a rule of thumb rather than a guarantee: a fine, dense pattern releases more easily than a coarse one of the same depth, and a textured wall in a filled material needs more draft than the same wall unfilled because the material shrinks onto the core and grips.

| Surface | Effect on release | Typical use |
| --- | --- | --- |
| A-1 to A-3 polish | Lowest drag, shows every flow mark | Optical and visible cosmetic faces |
| B-1 to B-3 semi-gloss | Moderate drag, hides fine flow lines | Housings with a satin look |
| C-1 to C-3 matte | Higher drag, needs draft | Enclosures, panels, parts handled often |
| D-range texture, deep grain | Highest drag, draft is critical | Interior trim, grip surfaces |

## What texture hides and what it cannot

Texture is the cheapest cosmetic fix available, and it is often oversold. It genuinely hides sink marks, faint weld lines and flow marks, because the pattern breaks up the light that would otherwise reveal them. It does not hide warpage, short shots, gate blush or silver streaks; it makes some of them harder to see at inspection, which is worse.

A part that is textured to hide a sink mark is still a part with a sink mark. The sink is a packing problem at a boss or a thick section, and the texture only buys the molder permission to stop chasing it.

## Matching finish to function

For a BESS enclosure the usual choice is a C-range matte or a light texture: it hides handling marks, avoids the mirror-like gloss that makes a large plastic panel look cheap, and gives the paint or laser marking something to key into.

For automotive interior trim the driver is reflection. A low-gloss, fine-grain surface keeps the panel from throwing light onto the windshield, and the grain has to match adjacent parts molded in different materials, which is a color and texture approval problem as much as a tooling one.

For a smart lock cover the visible face is usually a polished or semi-gloss A/B finish with the texture confined to grip areas and hidden faces, so a scratch on the bezel does not become a service complaint.

## Writing the callout

A complete note names the standard and the number, states which faces it applies to, and says what happens after a repair. Specifically:

- Standard, number and, for textures, the depth or the texture film reference.
- The faces covered, with a datum or a view rather than "cosmetic surfaces" alone.
- Whether re-polishing or welding is permitted after texture, and who approves a re-texture.
- The inspection method: visual sample, gloss meter at a stated angle, or a approved master plaque.

How finish sits alongside draft, parting line and the rest of the DFM items is described at [www.shinymold.com](https://www.shinymold.com), where the review sequence is set out in the same order the tool is actually built.

## Takeaway

Name the steel finish, the faces, the draft that goes with the texture, and the way the result will be judged. A finish note that survives trial is one a toolmaker can cut without asking a question and an inspector can check without an argument.