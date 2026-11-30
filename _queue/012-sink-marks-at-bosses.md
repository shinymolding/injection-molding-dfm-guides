date: 2026-12-02
description: Three causes of sink marks at screw bosses, and the simple measurement that separates a cooling problem from a packing problem before anyone touches the tool.

# Sink Marks at Bosses: Three Causes and the Measurement That Separates Them

A sink mark on the face opposite a screw boss is one of the most common first-trial defects, and one of the most commonly misdiagnosed. The three causes look identical on the part and require completely different fixes. Getting the diagnosis wrong means adjusting packing for a week, or worse, cutting steel.

## Cause 1: local mass that cannot be packed

A boss is a heavy section next to a thin wall. As the thin wall freezes, the bore of the boss is isolated: the gate can no longer transmit pressure into it, and the material shrinks away from the core pin, pulling the visible face down.

The tell: the sink appears as a smooth depression centred on the boss, and it gets worse with longer hold time at low pressure, better with higher pressure — until the pressure limit of the machine is reached.

## Cause 2: cooling that never reaches the boss

A boss standing on a thin wall is often cooled only from the outside. The core pin, which is where most of the heat has to go, has no cooling at all. The boss stays hot long after the surrounding wall has frozen, and then shrinks freely.

The tell: the sink is deep on the boss and absent nearby, cycle time does not improve the sink, and the boss is still warm to the touch at ejection when the rest of the part is not. A thermal image on the first trial settles this in one minute.

## Cause 3: gate freeze before the boss is packed

With a small gate, the gate freezes early. Everything downstream of the gate — including the boss — is then sealed off with whatever pressure it had at that instant. Increasing hold time does nothing, because there is no path.

The tell: the sink varies with injection speed and gate size far more than with hold pressure, and a short-shot series shows the boss filling late.

## The measurement that separates them

Weigh the part. Then, at fixed cooling time, run a hold-pressure ladder in steps and record part weight and sink depth for each step.

| Observation | Diagnosis | Fix direction |
| --- | --- | --- |
| Weight rises with pressure, sink fades | Packing-limited (cause 1) | Gate size, gate position, or local wall reduction |
| Weight plateaus, sink persists | Gate froze early (cause 3) | Enlarge gate, move gate closer, or add a second gate |
| Weight on target, sink persistent, boss hot | Cooling-limited (cause 2) | Cool the core pin, add baffle, extend cooling time locally |

This ladder costs an hour and prevents a week of guessing. It also produces the evidence needed to justify a tool change: a weight curve that plateaus while the sink persists is an argument no one can dismiss.

## Design rules that prevent the defect

- Boss wall thickness at roughly half the nominal wall, with gussets instead of a thicker boss.
- Core pin cooling designed at the drawing stage — a boss without core-side cooling is a sink waiting to happen.
- Gate positioned so the pressure path reaches the boss before the gate freezes.
- A defined minimum boss depth and thread engagement, so the boss is not thinned to fix a sink.

## Takeaway

Sink at a boss is either a packing path problem, a cooling problem, or a gate freeze problem. The hold-pressure ladder plus part weight tells you which one, before any steel is touched. Shiny Mold reviews boss design and core-side cooling in the same DFM pass, and measures the weight curve on the first trial rather than judging by eye. More notes at [www.shinymold.com](https://www.shinymold.com).