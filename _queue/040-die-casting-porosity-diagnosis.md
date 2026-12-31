date: 2026-12-31
description: Gas porosity and shrink porosity look the same on a scrap report and need opposite fixes. How to tell them apart before changing the process.

# Die Casting Porosity: Telling Gas from Shrink

Porosity is the most common rejection reason in die casting and the most commonly misdiagnosed. Two mechanisms produce it, they appear in different places, and the process changes that fix one make the other worse. Rejecting a casting for "porosity" without naming the type is how a tool gets blamed for a process problem, and the other way round.

## Two porosities, two causes

**Gas porosity** is a bubble trapped in the metal. The gas comes from air pushed ahead of the flow front, from gases released by the die lubricant, or from gas dissolved in the melt. It forms where the flow front closes on itself, where vents cannot keep up, or where the shot profile lets the front run cold and fold.

**Shrink porosity** is a void left when metal contracts during solidification and no liquid metal is available to feed it. It forms in thick sections, at hot spots where two walls meet, and anywhere the casting is the last region to solidify while isolated from the biscuit.

The two look similar in a section — round voids, irregular voids — and completely different in where they sit and how they respond to a change.

## Where each type appears

Gas porosity clusters at the last point to fill and along the flow path where fronts meet. It is often near the surface, and it shows as blisters after a paint or powder coat cure.

Shrink porosity sits in the thick sections: boss roots, rib intersections, heavy flanges, and the thermal centre of a thick wall. It is usually internal and away from the surface, because the surface solidifies first and the shrinkage pulls metal inward.

A casting with porosity at a boss root and porosity at a far edge gate has two problems, not one, and fixing the gate first will not move the boss.

## X-ray and sectioning: what each proves

X-ray is the production check. It shows void location, size and distribution through the section, and it is fast enough to run on a sample from every shot. What it does not do is tell gas from shrink on its own.

Sectioning and microscopy do. Cut through the indicated void, polish, and look at the void wall: gas voids have smooth, rounded internal surfaces; shrink voids have dendritic, rough walls where the metal pulled apart while still partly liquid.

The practical sequence is X-ray to find and size the voids, then section one or two to classify them. Classifying every indication is unnecessary; classifying the ones that repeat is what changes the process.

## Process levers for gas porosity

Gas responds to flow and venting:

- **Shot profile.** A faster first stage fills before the front can freeze, but too fast entrains air. Slow-to-fast transitions that are too abrupt fold the front.
- **Venting and overflows.** Vent area and overflow volume decide whether the air has somewhere to go. A vent that is blocked by flash is not a vent.
- **Die lubricant.** Excess spray, or spray that does not flash off before the shot, adds gas directly to the cavity.
- **Vacuum assistance.** Where venting cannot keep up, vacuum reduces the gas available to be trapped, at the cost of maintenance on seals and valves.
- **Gate velocity.** Too high a gate velocity sprays metal and shears the front; the design range depends on wall thickness and alloy.

Note that increasing injection speed to fix a cold shut usually increases gas porosity. That trade is the reason the diagnosis has to come first.

## Process levers for shrink porosity

Shrink responds to feeding and thermal management:

- **Biscuit thickness and intensification.** Enough liquid metal behind the cavity, at enough pressure, to feed the last region to solidify.
- **Thermal balance.** Die temperature at the hot spot decides whether it solidifies last. Spot cooling or a die insert with better conductivity moves the thermal centre.
- **Wall thickness.** Thick sections cannot be fed from a thin one. Reducing a 6 mm boss wall to 4 mm does more than any pressure change.
- **Overflow placement.** An overflow at the hot spot can pull the shrink void out of the casting and into the overflow, which is the cheapest fix available.
- **Cycle time.** A shorter cycle leaves the hot spot hotter and the void larger.

Increasing intensification pressure to fix gas porosity will not help, and it can worsen flashing at the parting line.

## Writing a porosity acceptance spec

A casting drawing that says "no porosity" is not a specification, it is a rejection waiting to happen. A usable spec states:

- Which regions are critical: sealing faces, pressure-tight sections, machined surfaces, cosmetic areas.
- The allowed void size and density per region, by X-ray reference or by section.
- The test method and sampling: X-ray on every shot for critical parts, sectioning on first article and on change.
- What is acceptable if a void is opened by machining, and who decides.

A pressure-tight housing and a decorative bracket tolerate very different porosity, and the spec should say so rather than sharing one line on a general note.

[Shiny Mold](https://www.shinymold.com/die-casting/) reviews die casting porosity against a region-based spec, with X-ray evidence and sectioning on the first article, so the fix goes to the right mechanism instead of to whichever setting is closest to hand.