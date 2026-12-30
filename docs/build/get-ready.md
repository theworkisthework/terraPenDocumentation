---
template: guide.html
title: Get ready
---

# Get ready

Lay everything out first. It is much easier to spot a missing part now than halfway up the frame.
{: .tp-lead }

## Tools

- Hex keys: 1.5, 2, 2.5, 3 and 4 mm
- Soldering iron with a normal tip, and M3 and M2 heat-set insert tips
- Crimper: IWISS SN-2549, a ratcheting crimper for JST PH and JST SM contacts ([Amazon UK](https://www.amazon.co.uk/IWISS-Crimping-0-08-1-0-Ratcheting-Connector/dp/B01N4L8QMW?th=1))
- Multimeter, side cutters, craft knife, tape measure, metre rule and a square
- M3 and M5 taps
- Drill bits: 2.5, 3, 4 and 4.2 mm

[![Hex key sizes: 1.5 mm for M2 socket heads, 2 mm for M3 countersunk and button heads, 2.5 mm for M3 socket heads, 3 mm for M5 countersunk and button heads](../img/build/hexkeys.jpg){ width="860" loading=lazy }](../img/build/hexkeys.jpg)

## Extrusions

[![The extrusions to scale: four at 760 mm, one at 710 mm, four at 560 mm and four at 50 mm](../img/build/bars.jpg){ width="860" loading=lazy }](../img/build/bars.jpg)

One 760 mm extrusion is the **centre rail**. It has a cable notch, which you cut below.

## Screws

All the screws, drawn to the same scale. Countersunk screws are measured over the whole length, head included. The others are measured under the head.

[![Every screw used in the build, side by side, from M2 to M5](../img/build/screws.jpg){ width="560" loading=lazy }](../img/build/screws.jpg)

## Nuts and inserts

[![The M5 and M3 T-slot nuts, the nyloc nut and the two sizes of heat-set insert](../img/build/nutkit.jpg){ width="860" loading=lazy }](../img/build/nutkit.jpg)

## Printed parts

Print all the parts below, plus the five jigs. The [bill of materials](../buildBillOfMaterials.md#printed-parts) has the files.

**Corners and motors**

[![Printed corner and motor parts, TP-101 to TP-108](../img/build/parts1.jpg){ width="860" loading=lazy }](../img/build/parts1.jpg)

**Gantry**

[![Printed gantry parts, TP-111 to TP-117](../img/build/parts2.jpg){ width="860" loading=lazy }](../img/build/parts2.jpg)

**Tool head**

[![Printed tool head parts, TP-121 to TP-130](../img/build/parts3.jpg){ width="860" loading=lazy }](../img/build/parts3.jpg)

**Belts and power**

[![Printed belt clamp, tensioner and power box parts](../img/build/parts4.jpg){ width="860" loading=lazy }](../img/build/parts4.jpg)

**Electronics**

[![Printed electronics tray, its cover and the cable cap](../img/build/parts5.jpg){ width="860" loading=lazy }](../img/build/parts5.jpg)

!!! warning "Left and right are different parts"
    The corners and gantry ends are not mirror images of each other. Write the number on each part as it comes off the printer.

## Jigs

These five make the machine square without measuring. Print one of each. The files are in the `solidcraft/tools` folder of the mechanical design files.

[![The five printed jigs: pulley gauge, rail jig, two corner jigs and the leg jig](../img/build/jigs.jpg){ width="860" loading=lazy }](../img/build/jigs.jpg)

## Cut the cable notch

Cut the notch in one 760 mm extrusion: 20 mm across and 10 mm deep, centred about 30 mm from its right-hand end. It goes on the underside, between the controller and the edge, in line with the cable trunking.

[![Notch in the centre rail, seen from the front with the rail upside down: 20 mm wide, 10 mm deep, centre 30 mm from the end](../img/build/notch2.jpg){ width="860" loading=lazy }](../img/build/notch2.jpg)

A small printed cap covers it once the wiring is done.

[![Cable cap above the notch in the centre rail, upside down](../img/build/notch.jpg){ width="860" loading=lazy }](../img/build/notch.jpg)

[![Cable cap pushed into the notch](../img/build/notch3.jpg){ width="860" loading=lazy }](../img/build/notch3.jpg)

This is the notch on a real machine, seen from underneath:

![The notch cut in the centre rail of a real terraPen](../img/buildWireSlot.jpg){ width="620" loading=lazy }

## Prepare the bed

A bed supplied by terraPen comes already countersunk with its vinyl on, so skip this. If you had yours cut, countersink the eight holes first, then apply the vinyl.

[![Vinyl going onto the metal bed after its holes are countersunk](../img/build/vinyl.jpg){ width="860" loading=lazy }](../img/build/vinyl.jpg)

## Make the leads

Make the leads, following [cables and wiring](../buildCables.md). Leave the housings off the machine end of all five long leads. The two motor leads and the Y endstop lead have to pass through the bed first, and the Z motor and X endstop leads go through the energy chain, which doesn't open.

[![The five long leads with their controller housings on and bare contacts at the machine end](../img/build/leads.jpg){ width="860" loading=lazy }](../img/build/leads.jpg)

<div class="tp-next" markdown="block">

[Back: Assembly guide](index.md){ .tp-back }
[Next: Tap and insert](tap-and-insert.md){ .tp-go }

</div>
