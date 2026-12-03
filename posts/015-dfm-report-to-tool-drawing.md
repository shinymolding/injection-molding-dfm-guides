date: 2026-12-03
description: Why DFM recommendations disappear between the review and the tool drawing, and a traceable format that keeps every accepted recommendation attached to a drawing feature.

# From DFM Report to Tool Drawing: Closing the Gap Between Review and Steel

A DFM review that produces a good report and no drawing change is a wasted review. The failure mode is consistent across programmes: the review identifies real risks, the report is sent, everyone agrees, and three weeks later the tool is cut with the original geometry because no one translated the recommendation into a drawing requirement.

The fix is not a better report. It is a format where every recommendation owns a place on the drawing.

## Why recommendations disappear

Three mechanisms account for most of it:

- **The recommendation is written as advice.** "Consider increasing the boss radius" cannot be inspected, so it cannot be closed. "Boss corner radius R1.5 minimum at four positions" can be.
- **Ownership is unclear.** The moulder identifies the risk, the product designer owns the drawing, and nobody owns the translation. The gap is organisational, not technical.
- **The change is not dated.** Without a revision and a date, there is no way to prove which version was reviewed and which version was cut.

## A format that survives

Every accepted recommendation becomes one row with four fields, and that row is quoted in the drawing note or the tool drawing's change table.

| DFM finding | Drawing location | Requirement written on the drawing | Verification |
| --- | --- | --- | --- |
| Boss wall too thick, sink risk | Section view of boss | Boss wall 1.2 mm nominal, gussets 4x | CMM section, first article |
| Gate position causes weld line on class A face | Gating layout note | Gate at X, overflow at Y | Visual standard, boundary sample |
| No core-side cooling at deep core | Cooling circuit sheet | Baffle in core, circuit 7 independent | Inlet/outlet temperature record |
| Sharp corner at rib root, crack risk | Detail view | Radius R0.8, polished along stress | Visual + dye penetrant on sample |
| Flatness not measurable after conditioning | Inspection plan | Flatness 0.3 mm over perimeter, measured 24 h after moulding | CMM, conditioned part |

The fourth column matters as much as the third: a requirement without a verification method is a preference.

## The review meeting that produces drawings

Run the review in the order of the drawing, not the order of the report. For each drawing feature, ask: what does the DFM analysis say about this feature, and what number goes on the drawing because of it? If there is no number, either the risk is accepted explicitly — and that acceptance is written down — or the review is not finished.

Two habits make this work in practice:

- **Close every row.** Accepted, rejected with reason, or deferred with a date. An open row at the end of the meeting is a decision that will be made by default later.
- **Reissue the same document at T1.** The trial report references the same row numbers, so a defect found at trial maps back to the recommendation that predicted it — or to the one that was rejected.

## What this changes downstream

When a dimensional or cosmetic problem appears at T1, the team can immediately separate three cases: the design requirement was correct and the tool did not meet it, the requirement was never written, or the requirement was written and knowingly rejected. Each has a different cost owner and a different fix. Without traceability, all three look like "the tool is wrong", and the argument takes a week.

## Takeaway

A DFM review is finished when each accepted recommendation has a drawing location, a number and a verification method. Anything else is a conversation, not a specification. Shiny Mold issues reviews in this traceable form and carries the same row numbers into the first-article report, so a trial finding can be traced back to a decision. Related notes at [www.shinymold.com](https://www.shinymold.com).