date: 2026-12-29
description: Boss diameter, wall thickness, thread engagement and gusset geometry for plastic screw bosses — and how to stop the sink mark appearing on the opposite face.

# Screw Boss Design: Diameter, Depth and the Sink Mark Behind It

A screw boss is the cheapest way to join two plastic parts and one of the easiest features to design badly. Done well, it holds torque through service and vibration. Done badly, it cracks at the root on the first assembly, or it pulls a visible dimple into the cosmetic face directly opposite.

## Start from the screw, not from the boss

Boss geometry is derived from the screw that goes into it. Three numbers drive everything: the screw's nominal diameter, the material it has to hold in, and whether the joint will be assembled once or reopened.

| Parameter | Common starting point |
| --- | --- |
| Boss outer diameter | Roughly twice the screw's nominal diameter, adjusted for material |
| Boss wall thickness | A fraction of the nominal wall, kept below the thickness that causes sink |
| Pilot hole diameter | Sized for the screw type; thread-forming screws need a smaller hole than machine screws |
| Thread engagement depth | Long enough to develop the screw's load, typically one to two times nominal diameter |

These are starting values, not specifications. A glass-filled grade needs more wall because it is brittle; an unfilled grade needs less because it yields. The screw supplier's data sheet and a torque test on real parts settle the rest.

## The wall thickness problem

Every boss is a local mass of material thicker than the wall around it. Thick sections cool last, and as they shrink they pull the adjacent surface inward. That is the sink mark: a shallow dimple on the face opposite the boss, visible only under grazing light, and impossible to polish out of a textured surface.

Three ways to remove it, in order of preference:

1. **Core the boss out.** A boss with a deep pilot hole and a thin wall is not a thick section. The steel that forms it is a sleeve, not a lump, and the sleeve cools at nearly the same rate as the wall.
2. **Add gussets and let them do the stiffening.** A thin boss with three or four ribs is stiffer than a thick boss alone, and the ribs can taper to the nominal wall thickness at their outer end.
3. **Accept the sink and hide it.** A matte texture hides shallow sinks; a textured boss area opposite a cosmetic face is a design decision, not an accident.

What does not work is packing harder to fill the sink. The sink is caused by volumetric shrinkage after the gate freezes, and more packing pressure at that point only raises stress elsewhere.

## Depth, draft and the core pin

The boss is formed by a core pin in the tool, which is a thin, tall steel feature. That pin has three constraints: it must be draftable, it must be strong enough not to bend under injection pressure, and it must be cooled or it will run hot and produce a sticky boss.

Deep bosses need draft on the inside wall, and the pin needs a support shoulder or a stepped diameter so it does not deflect. A boss deeper than roughly three times its diameter starts to need a stepped pin or a separate insert, and that is a tool cost that belongs in [the design review behind a tool drawing](https://www.shinymold.com), not in a conversation three weeks into machining.

## Assembly and service loads

A screw boss carries load in three ways: torque during driving, pull-out along the screw axis, and side load from the joint. Each has a different failure mode.

- **Torque** cracks the boss at the root or strips the thread. The fix is more wall, a deeper pilot, or a screw with a lower drive torque.
- **Pull-out** strips the thread or pulls the boss off the wall. The fix is more engagement depth and a fillet where the boss meets the wall.
- **Side load** bends the boss and cracks the root. The fix is a gusset aligned with the load, not a thicker circular wall.

For parts that are reopened in service — a smart lock cover, a battery enclosure lid — a threaded insert is usually better than a thread-forming screw, because each re-assembly degrades the molded thread.

Small details decide yield.

A boss flush with the parting line avoids a shut-off and a potential flash line across the thread. A boss standing proud of the wall needs a fillet at the base, not a sharp corner. And the boss should not sit directly opposite a gate, where the weld line runs through the root and halves the burst strength.

## Checking the design

- Boss outer diameter and wall thickness checked against the nominal wall for sink risk.
- Pilot hole sized for the specific screw, with engagement depth confirmed on a molded sample.
- Core pin draftable, supported and cooled; depth-to-diameter ratio reviewed for tooling cost.
- Gussets aligned with load, tapering to the nominal wall.
- Boss position checked against gate and weld line location.
- Torque and pull-out tested on production material, not on a proxy grade.

## Takeaway

Design the boss from the screw outward, keep the wall thin and core it out, and put the stiffness in gussets rather than in mass. Then test torque and pull-out on the real material. A boss that holds its thread and leaves no dimple on the visible face is the result of four numbers chosen deliberately, not of a default that happened to work once.