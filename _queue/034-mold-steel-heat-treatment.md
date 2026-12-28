date: 2026-12-30
description: How hardening and nitriding change what a mold steel can tolerate, where distortion comes from, and how to specify treatment so the cavity does not move after polishing.

# Heat Treatment and Surface Treatment for Mold Steel

Steel selection gets the attention, but treatment decides what that steel can actually survive. The same H13 block runs for a month or a decade depending on how it was hardened, tempered and surface treated — and a cavity that was polished to a mirror finish can come back from treatment measurably out of shape.

## What treatment is buying

Three properties are being bought, and they conflict with each other: hardness (wear resistance), toughness (resistance to cracking), and dimensional stability (the cavity stays where it was designed).

Hardening raises hardness and lowers toughness. Tempering trades some hardness back for toughness. Surface treatments add wear or corrosion resistance without changing the core, which is why they are attractive on large tools — but they add a thin layer whose thickness and adhesion matter as much as the hardness number.

## Through-hardening versus surface treatment

A through-hardened block is uniform: hardness is the same at the surface and twenty millimetres in. That is what you want for a cavity that will be re-polished several times over its life, because each polish removes material and a shallow hardened case disappears with it.

A nitrided surface is a thin case, typically a fraction of a millimetre, on a tougher core. It gives excellent wear and a degree of corrosion resistance, and it is common on slides, lifters, gates and cores where abrasion is the failure mode. The trade-off is that the case is thin: a heavy polish after nitriding removes the benefit, and a re-nitriding cycle is needed after any significant rework.

| Treatment | What it improves | Main risk |
| --- | --- | --- |
| Through-hardening and tempering | Wear resistance through the section | Distortion during quench; cracking if tempered too hard |
| Nitriding | Surface wear, mild corrosion resistance | Thin case lost to polishing; growth changes dimensions slightly |
| PVD coating | Sliding wear, release in some resins | Adhesion and edge coverage; cost per area |
| Polishing to a high finish | Release, corrosion resistance | Reveals subsurface defects; time intensive |

## Where distortion comes from

Distortion is not a defect of the treatment; it is the predictable result of heating and cooling a shape with unequal sections. A block with a thin wall next to a heavy boss will move, because the thin section reaches temperature first and the thick one catches up later.

Three practical controls reduce it: rough machine with generous stock before hardening, keep section changes gradual, and finish machine after treatment rather than before. A tool shop that hardens a near-finished cavity and then discovers it has moved has bought itself a welding job.

For long, slender cores and thin blades, the distortion can exceed the machining allowance. Those parts are usually made from pre-hardened stock or are nitrided instead of hardened, precisely to avoid the quench.

## When a surface treatment pays

Nitriding pays when the failure mode is wear: gates eroding, slides galling, cores rubbing against ejector sleeves. It also helps with mildly corrosive resins, though it is not a substitute for a corrosion-resistant grade.

Coating pays when sliding contact is the problem or when release is difficult in a sticky resin. It does not fix a draft problem, and it does not compensate for a cavity that is already polishing badly.

Neither treatment fixes a design issue. A tool that solders because the gate is in the wrong place will still solder after nitriding; it will simply take longer to show.

## Specifying treatment on the drawing

A treatment note that says "harden" is not a specification. Useful notes state the process, the target hardness range, the depth where relevant, the surfaces to be treated, and what is masked off.

For a cavity block: through-harden and temper to a stated range, with the range tied to the steel grade's data sheet rather than to habit. For a core or slide: nitriding with stated case depth and a note that threads and locating bores are masked. For surfaces that must stay soft, the drawing should say so explicitly, because "harden all over" is the default reading.

The toolroom at [Shiny Mold's toolroom](https://www.shinymold.com) records the treatment route per tool, including the post-treatment dimensions, because the same steel treated twice by different suppliers does not behave identically.

Common failures and their causes:

| Failure | Usual cause |
| --- | --- |
| Cavity cracked at a sharp internal corner | Insufficient radius, high hardness, no tempering after EDM |
| Surface spalling on a slide | Case too thin for the load, or poor adhesion |
| Dimensions out of tolerance after hardening | Finish machining before treatment, no allowance for movement |
| Corrosion in storage despite treatment | Nitride case not continuous, or no rust preventive applied |
| Wear returning within weeks | Case removed by polishing after treatment |

## Takeaway

Choose treatment from the failure mode, not from a catalogue: through-harden where the cavity will be reworked, nitride where abrasion dominates, coat where sliding contact or release is the problem. Then state the hardness range, the case depth and the masked surfaces on the drawing, and leave machining stock for the movement that treatment will cause.