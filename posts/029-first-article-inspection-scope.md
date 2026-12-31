date: 2026-12-31
description: How to pick the dimensions that belong on a first article report, which method fits each feature, and the gaps that turn a passing FAI into a production problem.

# First Article Inspection: What to Measure and What the Report Should Prove

A first article inspection is not a list of every dimension on the drawing. It is evidence that the tool produces parts that meet the drawing in the places that matter, measured in a way a customer can audit. A report with three hundred dimensions and no method notes proves less than a report with forty dimensions and a clear method for each.

## What the inspection is for

The FAI answers three questions: does the tool reproduce the drawing, are the critical interfaces within tolerance, and does the part function in the assembly it was designed for. Everything else on the drawing is secondary, and some of it is not measurable in a meaningful way at all.

That framing matters because it determines which dimensions get measured with a coordinate machine, which with a gauge, and which by assembling the part.

## Choose dimensions by function

A practical split:

- **Critical to function.** Sealing faces, connector openings, hinge points, screw boss positions, anything that mates with another part. Measure all of these, with the method stated.
- **Critical to fit.** Overall envelope, stack-up dimensions that chain into an assembly tolerance. Measure the ones in the chain, not the ones that merely describe it.
- **Cosmetic.** Texture, gloss, colour, visible parting lines. Judge against an approved sample, not a number.
- **Informative.** Wall thickness, radii, draft. Measure a sample, report it, do not treat a small deviation as a failure unless the drawing says so.

Over-specifying is a real risk. A dimension that cannot be measured repeatably, marked as critical, will fail eventually on a good part and force a deviation request that damages confidence.

## Match the method to the feature

| Feature | Sensible method | Trap |
| --- | --- | --- |
| Bore and boss positions | Coordinate measuring machine, datum-referenced | Measuring from a local edge instead of the stated datum |
| Flatness and warpage | Surface plate and indicator on a constrained fixture | Measuring a free part that relaxes differently |
| Threads | Go / no-go gauges, plus engagement check | Reporting a pitch diameter that the process cannot hold |
| Sealing surfaces | Profile scan plus a functional leak test | Passing the profile while the seal leaks |
| Snap fits and latches | Functional engagement test on a sample | Reporting dimensions only, never assembling |
| Texture and gloss | Approved master plaque, gloss meter at a stated angle | Comparing to a photograph |

The trap column is where most FAI disputes come from. The report is not wrong; the method does not match the claim.

## Reading a report properly

A useful FAI shows, for each dimension: nominal, tolerance, actual, deviation, and pass or fail. It also states the datum scheme, the instrument, the ambient condition, and the time between molding and measuring.

That last item is not bureaucracy. A part measured one hour after molding is still relaxing; a thin wall moves measurably in twenty-four hours. If the drawing tolerance is tight and the report was taken immediately, the report proves the part met tolerance once, not that it will at the customer's incoming inspection.

## The gaps that turn a pass into a problem

**Datum mismatch.** The drawing references datums that the tool shop measured from different features. Every number looks fine and the assembly still does not fit.

**Burr and flash left out.** The drawing calls out a cosmetic surface; the report lists dimensions only. The part passes measurement and fails the customer's hands.

**Warpage measured on an unconstrained part.** A part that is clamped flat measures flat. Whether it sits flat is a different question, and it is the one the assembly cares about.

**Threads and inserts checked visually.** A molded thread that engages two turns looks right and pulls out under torque.

**Texture judged by photo.** Grain and gloss cannot be approved from an image; they need a physical master under the same lighting.

Making the report usable:

State the sample size and which cavity each part came from. A single-cavity sample proves nothing about a four-cavity tool. Record the process settings the parts were molded at, because the FAI is only valid for that window.

Keep the raw measurement files. When a customer disputes a dimension six months later, the ability to re-open the measurement program is worth more than the signed report.

Shiny Mold issues first article reports with datum and method noted per feature, plus the molding window, so the evidence survives the project. Details of the process are at [www.shinymold.com](https://www.shinymold.com).

## Takeaway

An FAI is an argument, and the argument is stronger when it is narrow and explicit: these features matter, here is how each was measured, here is the result, here is the window it was produced in. Measuring everything proves little; measuring the right things with stated methods proves the tool.