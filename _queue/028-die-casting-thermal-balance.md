date: 2026-12-22
description: Where heat enters and leaves a die, why soldering, cold shuts and die cracks are thermal symptoms, and how spray and cycle time move the balance.

# Die Casting Thermal Balance: Where the Heat Actually Goes

A die casting die runs in a balance. Heat arrives with every shot, and it leaves through the die steel, the cooling lines and the spray. When the balance drifts, defects appear that read like metal problems or machine problems but are thermal: soldering on a core, cold shuts at the far wall, shrinkage porosity under a thick section, heat-check cracks on a sharp corner.

## Heat in, heat out

Every shot delivers heat proportional to the mass poured and the temperature drop between pouring and ejection. That heat has to leave before the next shot arrives, through four paths: water in the die, spray on the cavity, radiation from the open die, and conduction into the platens and the machine.

Water is the biggest and slowest lever. Spray is the fastest and least stable. Radiation depends on dwell time with the die open, which means cycle time is itself a thermal control.

The practical consequence: two dies with identical cooling layouts will run at different temperatures if one is sprayed heavily and the other is not. That is why a process sheet copied from another tool rarely transfers.

## The thermal map, and why it is not uniform

A die is not at one temperature. The gate area runs hottest because the metal arrives there first and stays longest. The far wall of a long flow path is coolest, because the metal reaches it last. Cores inside deep pockets are the hardest to cool, because the steel around them has nowhere to put a water line.

Those three zones set the failure modes. Hot gate area solders and erodes. Cold far wall produces cold shuts and flow marks. Hot cores produce shrinkage porosity and stick.

| Symptom | Thermal reading |
| --- | --- |
| Soldering or sticking on a core | Core too hot; cooling or spray insufficient |
| Cold shut or flow mark at the far wall | Die too cold there; fill too slow or spray too aggressive |
| Shrinkage porosity under a thick boss | Local hot spot; needs cooling or an overflow, not more pressure |
| Heat-check cracks on a sharp edge | Thermal cycling amplitude too high; edge too sharp |
| Blisters after heat treatment | Gas porosity from turbulence, often worse when the die runs hot |

## Spray is a process variable, not a cleanup step

Spray does two jobs: it cools the surface and it releases the part. Operators often increase spray to stop sticking, which cools the die further, which slows filling, which causes cold shuts — so they increase metal temperature, and the cycle drifts.

The useful discipline is to fix the spray pattern and time as part of the process sheet, and to treat any change as an engineering change. A die that needs more spray every week is telling you something is changing: a water line scaling up, a seal leaking, a core eroding.

Cycle time is a temperature setpoint.

Shortening the cycle raises die temperature because less heat escapes per unit time. Lengthening it lowers temperature. Most thermal problems that appear after a rate increase are simply the die running hotter than the spray and water can handle.

Before changing cycle time, check whether the die was at steady state at the old rate. A die that has run for two hours is not the die that ran the first twenty shots, and the difference is often several degrees at the core.

## Measuring instead of guessing

A handheld thermal camera on the open die after ejection gives the shape of the thermal map in seconds: which cores are hot, which corners run cold, whether the two halves differ. A thermocouple in a core gives the trend through the cycle, which is what predicts sticking.

Two measurements are usually enough to start: die surface temperature at the gate area and at the far wall, taken at steady state, and the same two points after a spray change. If the gap between them grows, the balance has moved.

## Change the process first, the die second

Most thermal fixes are process fixes: spray pattern, spray time, cycle time, metal temperature, or adding a water line to an insert that is still being designed. Changing the die means pulling it, welding, recutting a water line and re-qualifying — a week at least.

The exception is a core that is hot by design: a thin core in a deep pocket with no room for water. There the fix is a different core material, a baffle, or a change in the part geometry that gives the core somewhere to cool.

[Shiny Mold's die casting team](https://www.shinymold.com) reviews thermal balance together with gating, because a gate that puts metal in the wrong place creates a hot spot no water line can fix.

## Takeaway

Treat temperature as a measured process output, not a setting. Know where heat enters, know the four paths it leaves by, and read every defect as a thermal symptom before touching the die. A balanced die produces consistent castings at rate; an unbalanced one produces defects that move around as the operator chases them.