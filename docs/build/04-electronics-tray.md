---
template: guide.html
title: 4. Electronics tray
---

# 4. Electronics tray

The controller goes on now, while you can turn the frame over and work on it flat.
{: .tp-lead }

!!! need "What you need"

    **Parts:** electronics tray (TP-141), Emerald Dingo, Z-axis add-on, three TMC2130 drivers, micro SD card, one 18 mm and one 16 mm standoff.

    | Fixing | Qty | Hex key | For |
    |---|---|---|---|
    | M5 × 8 button head | 2 | 3 mm | tray, into the centre rail |
    | M3 × 6 button head | 1 | 2 mm | controller |
    | M3 × 8 button head | 1 | 2 mm | controller and Z-axis add-on |

[![Frame turned over and standing on its legs, with the electronics tray on the front face of the centre rail](../img/build/d3a.jpg){ width="860" loading=lazy }](../img/build/d3a.jpg)

<figure markdown="span" class="tp-map">
[![Nut map for the electronics tray](../img/build/n4.jpg){ width="860" loading=lazy }](../img/build/n4.jpg)
<figcaption markdown="span">Nuts for this section. Solid: used now. Hollow: waiting for later. Grey: already used.</figcaption>
</figure>

The frame is turned over here, so the machine's right-hand side is on your left. The tray's open side faces up.

## 4.1 Fit the tray

1. Turn the frame over so it stands on its four legs. The bed stays clear of the bench.

    <div class="tp-pair" markdown="block">

    <figure markdown="span" class="tp-half">
    [![The frame on its feet, with an arrow turning it over](../img/build/turn1-1.jpg){ width="860" loading=lazy }](../img/build/turn1-1.jpg)
    <figcaption markdown="span">1. On its feet</figcaption>
    </figure>

    <figure markdown="span" class="tp-half">
    [![The frame upside down on its four legs](../img/build/turn1-2.jpg){ width="860" loading=lazy }](../img/build/turn1-2.jpg)
    <figcaption markdown="span">2. Turned over, on its legs</figcaption>
    </figure>

    </div>

2. Fix the empty tray to the front face of the centre rail with two M5 × 8 button head screws. Leave them loose.

    [![Tray and its two screws in front of the upside-down centre rail](../img/build/trayfix.jpg){ width="860" loading=lazy }](../img/build/trayfix.jpg)

3. Slide the tray to about 130 to 150 mm from the right-hand side. Hold the Y motor lead (515 mm, the shortest) along its route to check it reaches the controller, then tighten. †

    [![Tray position, about 130 to 150 mm from the machine's right-hand side](../img/build/traydist.jpg){ width="860" loading=lazy }](../img/build/traydist.jpg)

## 4.2 Fit the controller

4. Flash the firmware if your board needs it. Boards bought from terraPen come with it already on. It is easier to do now, with the board in your hand. See [hardware and source files](../hardware.md#software).

5. Sit the controller on the four bosses in the tray, with the ESP32 end towards the centre rail.

    [![Emerald Dingo controller above the four bosses in the tray](../img/build/bd1.jpg){ width="860" loading=lazy }](../img/build/bd1.jpg)

6. Fit the M3 × 6 button head screw in the hole next to the Y motor socket, and the 18 mm standoff in the hole next to the pen lift socket. Leave the other two holes empty for now.

    [![M3 × 6 screw and 18 mm standoff on the motor socket side of the controller](../img/build/bd4.jpg){ width="860" loading=lazy }](../img/build/bd4.jpg)

7. Push the X and Y drivers into their sockets. Match the pin names printed on the driver to those on the board: a driver fitted backwards can be destroyed.

    [![Two drivers above their sockets on the controller](../img/build/bd2.jpg){ width="860" loading=lazy }](../img/build/bd2.jpg)

8. Push the micro SD card into its slot, with its contacts facing the board.

    [![Micro SD card sliding into its slot on the controller](../img/build/bd3.jpg){ width="860" loading=lazy }](../img/build/bd3.jpg)

## 4.3 Fit the Z-axis add-on

9. Push the third driver into the Z-axis add-on. Then lay the add-on on top of the controller, with its two arms over the empty holes. Fix it with the 16 mm standoff at the power end and the M3 × 8 button head screw at the ESP32 end.

    [![Z-axis add-on above the controller, held by the 16 mm standoff and an M3 × 8 screw](../img/build/bd5.jpg){ width="860" loading=lazy }](../img/build/bd5.jpg)

    The add-on is about 2 mm thick, so its standoff is 2 mm shorter and both finish level for the cover. If you only have 18 mm ones, trim 2 mm off the female end with a utility knife.

    [![Side view of the 18 mm and 16 mm standoffs finishing level under the cover](../img/build/stand.jpg){ width="860" loading=lazy }](../img/build/stand.jpg)

10. Leave the pins J7 and J9 without jumpers. They are for homing without endstops.

    [![J7 and J9 on the controller, with no jumpers fitted](../img/build/j79.jpg){ width="860" loading=lazy }](../img/build/j79.jpg)

11. Leave the tray cover (TP-142) and the cable cap off until the wiring is done.

    [![Finished electronics tray with both boards and all three drivers](../img/build/bd6.jpg){ width="860" loading=lazy }](../img/build/bd6.jpg)

12. Turn the frame back onto its feet.

    <div class="tp-pair" markdown="block">

    <figure markdown="span" class="tp-half">
    [![The frame on its legs with the tray fitted, with an arrow turning it back](../img/build/turn2-1.jpg){ width="860" loading=lazy }](../img/build/turn2-1.jpg)
    <figcaption markdown="span">1. Standing on its legs</figcaption>
    </figure>

    <figure markdown="span" class="tp-half">
    [![The frame back on its feet](../img/build/turn2-2.jpg){ width="860" loading=lazy }](../img/build/turn2-2.jpg)
    <figcaption markdown="span">2. Back on its feet</figcaption>
    </figure>

    </div>

<div class="tp-next" markdown="block">

[Back: 3. Legs and power box](03-legs-and-power-box.md){ .tp-back }
[Next: 5. Top back rail](05-back-rail.md){ .tp-go }

</div>
