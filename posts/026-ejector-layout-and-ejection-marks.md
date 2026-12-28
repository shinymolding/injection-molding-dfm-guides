date: 2026-12-28
description: How ejector layout decides where a part leaves the core, why ejector marks land on visible faces, and the four checks that belong on the drawing before the cavity is cut.

# Ejector Layout and Ejection Marks: Designing a Part Out of the Tool

Ejection is the last thing a tool does to a part and the first thing a customer sees. A part that sticks, bends on the way out, or carries a white ring around every pin is a part whose geometry made ejection hard and nobody planned for it. The fix is cheaper on the drawing than in the steel.

## Ejection force has to come from somewhere

A part grips the core because it shrinks onto it while cooling. The amount of grip depends on how much material is contracting across the core, how much draft the walls have, how rough the surface is, and whether any feature is undercut. Deep cores, textured sidewalls and thin ribs all raise the force needed to push the part off.

Ejector pins apply that force to a small area. If the part has no local structure where the pin lands — a rib, a boss, a thick section — the pin simply pushes a dent into a flat wall. That dent appears on the opposite face as a shiny patch or a stress-whitened circle, and no amount of polishing removes it.

## Decide which half keeps the part

Before placing a single pin, the tool has to decide which half the part stays on when the tool opens. The usual logic: the part stays on the side with more shape, more cores and more grip, because that side holds it during ejection and prevents it from being dragged.

That decision then constrains where pins can go. If the part stays on the core, pins push from the core side and the marks land on the core-side surface. If the visible face is on the core side, the pin marks are on the visible face — which is the wrong answer, and the reason a lot of tools get a stripper plate or a sleeve instead.

## Mark placement, honestly

| Placement | Effect |
| --- | --- |
| Under a rib or boss | Force goes into structure; mark is hidden or harmless |
| On a thick section near the gate | Low risk of whitening, but may leave a small witness ring |
| On a flat, unsupported wall | Dents the wall; shows as a shiny patch on the other face |
| On a textured cosmetic surface | Destroys the texture locally; almost impossible to hide |
| Close to an edge | Risk of chipping or bending the edge during ejection |

Three rules cover most cases: put pins where the part is stiff, keep them off the cosmetic face, and distribute them so the part leaves square rather than tilting. A part that lifts on one side before the other drags on the opposite wall and leaves scuff marks that look like a polishing defect.

## The alternatives, and when they are worth it

**Stripper plate.** Pushes the whole perimeter at once. Good for shallow, large-area parts and for thin walls that would dent under pins. Costs tool height and needs its own guiding.

**Sleeve ejection.** A sleeve around a core pin pushes a cylindrical feature off. Standard for deep, thin-walled tubes and for parts that cannot take a pin mark anywhere.

**Air ejection.** A puff of air breaks the vacuum and lifts a large flat part. Useful on textured or polished surfaces where any contact leaves a trace, but it needs a sealed cavity and a clean air supply.

Each of these adds cost and tool complexity. They are worth it when the part's visible surface is the product, and they are usually unnecessary for internal brackets.

## Where draft and texture change the answer

A wall with one degree of draft per side releases without help. A textured wall needs more: the pattern is a series of small undercuts, and a deep grain at half a degree of draft will drag no matter how many pins push it. The draft requirement and the texture specification have to be decided together, not in sequence.

Deep ribs are the other common trap. A rib is thin, so it cools fast and grips the core hard, but it is also too thin to take a pin. The usual solution is to run the rib to a boss or a small pad where a pin can land, which costs a few grams of material and saves the part.

Four checks belong before the cavity is cut:

1. Which half holds the part, and is that the half where marks are acceptable.
2. Every pin lands on structure, not on a flat wall.
3. Pin layout is balanced around the part's centroid so it leaves square.
4. Clearances through the ejector plate allow air to vent, and return pins are guided.

[Shiny Mold](https://www.shinymold.com) reviews ejector layout against the part's cosmetic callouts during DFM, because moving a pin after the tool is cut means welding and re-machining the core — a two-day job that a drawing check would have avoided.

## Takeaway

Ejection is a design decision, not a toolroom adjustment. Decide which half keeps the part, put the force where the part is stiff, keep the marks off the face the customer sees, and specify draft and texture as one decision. A part designed this way leaves the tool straight, at full rate, with nothing to polish.