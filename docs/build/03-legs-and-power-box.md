---
template: guide.html
title: 3. Legs and power box
---

# 3. Legs and power box

Four legs, the Y endstop and the power socket. The power box goes on now because its screws are hard to reach once the machine is built.
{: .tp-lead }

!!! need "What you need"

    **Parts:** four 50 mm legs, Y endstop mount (TP-116), one optical endstop, power box and its back (TP-143, TP-144), rocker switch, power socket and plug, about 750 mm of 2-core power wire, heat shrink, a small bag and tape.

    **Jig:** leg jig (TP-165).

    | Fixing | Qty | Hex key | For |
    |---|---|---|---|
    | M5 × 12 button head | 4 | 3 mm | legs |
    | M5 × 8 countersunk | 2 | 3 mm | Y endstop mount, power box |
    | M5 × 12 countersunk | 1 | 3 mm | power box back |
    | M3 × 6 button head | 2 | 2 mm | endstop |

[![Four legs on the corner cubes, with the Y endstop on the front left one and the power box on the rear right one](../img/build/d4.jpg){ width="860" loading=lazy }](../img/build/d4.jpg)

<figure markdown="span" class="tp-map">
[![Nut map for the legs: one nut for the Y endstop, two for the power box](../img/build/n3.jpg){ width="860" loading=lazy }](../img/build/n3.jpg)
<figcaption markdown="span">Nuts for this section</figcaption>
</figure>

## 3.1 Legs

1. Stand a leg on each corner cube.

    [![Four legs above the corner cubes, with their screws coming up from below](../img/build/legs.jpg){ width="860" loading=lazy }](../img/build/legs.jpg)

2. Bolt each leg to its corner cube with one M5 × 12 button head screw, up through the cube's spare hole. Let that corner hang over the edge of the bench so you can reach the screw.

    [![Leg screw being tightened from below with the corner over the edge of the bench](../img/build/legbolt.jpg){ width="860" loading=lazy }](../img/build/legbolt.jpg)

3. Hold the leg jig (TP-165) against the cube and the leg while you tighten the screw, so the leg stands in line. It pulls straight off afterwards.

    [![Leg jig held against the leg and corner cube while the leg screw is tightened from below](../img/build/lj.jpg){ width="860" loading=lazy }](../img/build/lj.jpg)

## 3.2 Y endstop, front left leg

4. Screw the endstop to its mount (TP-116) with two M3 × 6 button head screws, into the threads you tapped.

    [![Endstop and its two screws in front of the mount](../img/build/es1.jpg){ width="860" loading=lazy }](../img/build/es1.jpg)

5. Slide an M5 nut into the slot that faces the back, from the top of the leg.

    [![M5 nut dropping into the rear slot of the front left leg](../img/build/legnut.jpg){ width="860" loading=lazy }](../img/build/legnut.jpg)

6. Fix the mount to the leg with an M5 × 8 countersunk screw, about 30 mm up from the bottom of the leg. Leave it loose enough to slide.

    [![Endstop mount pulled apart from the back of the front left leg, with the nut about 30 mm up](../img/build/es2.jpg){ width="860" loading=lazy }](../img/build/es2.jpg)

7. Set the middle of the slot about 27 mm above the bed for now. You set it exactly in section 9.

    [![Finished Y endstop, with the middle of its slot about 27 mm above the bed](../img/build/es3.jpg){ width="860" loading=lazy }](../img/build/es3.jpg)

## 3.3 Wire the power box

8. Fit the round socket in the round hole of the power box (TP-143), and the rectangular switch upright in the slot beside it.

    [![Socket and switch going into the back of the power box](../img/build/pbfit.jpg){ width="860" loading=lazy }](../img/build/pbfit.jpg)

9. Find the socket's three pins with a multimeter, before anything is soldered. Push the lead's loose plug into the socket. The pin that beeps with the plug's centre contact is positive. The pin that beeps with its outer contact is negative. The pin that beeps with neither stays empty.

    [![Finding the socket pins with a multimeter: centre is positive, outer is negative, the third stays empty](../img/build/pinmeter.jpg){ width="860" loading=lazy }](../img/build/pinmeter.jpg)

10. Pass the 2-core wire through the small hole in the box back (TP-144) before you put the plug on its far end.

    [![Both cores leaving through the small hole in the power box back](../img/build/pbback.jpg){ width="860" loading=lazy }](../img/build/pbback.jpg)

11. With nothing plugged in, solder the wiring as shown. Positive goes from the socket's centre pin to the switch, then to the centre of the plug. Negative goes straight from the socket's outer pin to the outside of the plug. Leave the third pin empty. Cover every joint with heat shrink. †

    [![Inside the wired power box: positive through the switch, negative straight out](../img/build/pbwired.jpg){ width="860" loading=lazy }](../img/build/pbwired.jpg)

    [![Wiring diagram for the power box: positive through the switch, third pin empty](../img/build/wire.jpg){ width="860" loading=lazy }](../img/build/wire.jpg)

12. Test it with a multimeter before you close the box. Centre to centre should beep with the switch on and not with it off. Outer to outer should always beep. Centre to outer should never beep.

    [![Four multimeter tests and what each one should do](../img/build/pbtest.jpg){ width="860" loading=lazy }](../img/build/pbtest.jpg)

## 3.4 Fit the power box, rear right leg

13. Slide two M5 nuts into the rear right leg from the top: one in the front face and one in the inner face.

    [![Two M5 nuts in the rear right leg, about 17 mm and 36 mm up](../img/build/pbnut.jpg){ width="860" loading=lazy }](../img/build/pbnut.jpg)

14. Sit the box on the bed against the inner face of the leg. Fix it through its tab with an M5 × 8 countersunk screw.

    [![Power box sitting on the bed, with its screw going through the tab into the leg](../img/build/pbleg.jpg){ width="860" loading=lazy }](../img/build/pbleg.jpg)

15. Close it with the back and the M5 × 12 countersunk screw, into the front face of the leg.

    [![Power box back and its M5 × 12 screw, with the lead coming out through the hole](../img/build/pbclose.jpg){ width="860" loading=lazy }](../img/build/pbclose.jpg)

16. Check the switch and socket face the back of the machine.

    [![The finished power box from behind, with the socket next to the leg and the switch beside it](../img/build/pbrear.jpg){ width="860" loading=lazy }](../img/build/pbrear.jpg)

17. Coil the loose power lead, put it in a small bag and tape the bag to the bed beside the rear right leg. It stays there until section 13.

    [![Closed power box with its lead coiled in a bag on the bed](../img/build/pbdone.jpg){ width="860" loading=lazy }](../img/build/pbdone.jpg)

!!! check "Check"

    Nothing stands higher than the legs. The frame stands on them in the next section.

<div class="tp-next" markdown="block">

[Back: 2. Bed](02-bed.md){ .tp-back }
[Next: 4. Electronics tray](04-electronics-tray.md){ .tp-go }

</div>
