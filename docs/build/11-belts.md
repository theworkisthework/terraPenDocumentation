---
template: guide.html
title: 11. Belts
---

# 11. Belts

Two belts cross the machine at different heights. They are mirror images and never touch.
{: .tp-lead }

!!! need "What you need"

    **Parts:** two lengths of GT2 belt, about 2.7 m each, belt clamp (TP-131, TP-132), tensioner (TP-133, two of TP-134), motor tops (TP-102, TP-104), gantry tops (TP-112, TP-114), X beam-break tab, superglue.

    | Fixing | Qty | Hex key | For |
    |---|---|---|---|
    | M5 × 8 countersunk | 8 | 3 mm | motor and gantry tops, into the M5 nuts |
    | M3 × 30 countersunk | 4 | 2 mm | motor tops |
    | M3 × 8 countersunk | 2 | 2 mm | gantry tops |
    | M3 × 6 countersunk | 4 | 2 mm | belt clamp and tensioner |
    | M3 × 5 countersunk | 1 | 2 mm | belt clamp plate |
    | M3 × 12 socket head, length to be confirmed † | 2 | 2.5 mm | tensioner |

<figure markdown="span" class="tp-map">
[![Nut map for the motor and gantry tops](../img/build/n11.jpg){ width="860" loading=lazy }](../img/build/n11.jpg)
<figcaption markdown="span">Nuts for this section. Solid: used now. Hollow: waiting for later. Grey: already used.</figcaption>
</figure>

The left (X) motor drives the upper belt and the right (Y) motor drives the lower one. The belts feed through the back corners with their tops already on. Leave the motor and gantry tops off until both belts are in: pushing a belt round the motor pulleys afterwards is awkward.

## 11.1 Which way the teeth face

Belt teeth face the toothed idlers and the pulleys. The smooth idlers touch the smooth side of the belt.

[![Belt teeth meshing with a toothed idler, and the smooth side of the belt on a smooth idler](../img/build/teeth.jpg){ width="860" loading=lazy }](../img/build/teeth.jpg)

To check, stand at the front and look towards the back of the machine: you should see teeth on the long run across the back, with the smooth side to the rear.

[![The back run of the belt seen from the front, showing its teeth](../img/build/teethview.jpg){ width="860" loading=lazy }](../img/build/teethview.jpg)

## 11.2 Thread the belts

1. Cut two lengths of about 2.7 m. The path in the CAD is about 2.6 m per belt. †

2. Thread the upper belt. Start at the right side of the carriage and follow the numbers.

    [![Upper belt seen from above, numbered 1 to 7 from the right side of the carriage round to the left](../img/build/belt1.jpg){ width="860" loading=lazy }](../img/build/belt1.jpg)

    1. Along the gantry to the toothed idler at its right end, then to the back.
    2. Up the right side to the back right corner.
    3. Along the back, and round the back left corner.
    4. Down the left side to the front left toothed idler.
    5. Round the X motor pulley.
    6. Round the front left smooth idler, then back to the smooth idler at the left end of the gantry.
    7. Along the gantry to the left side of the carriage.

3. Thread the lower belt. It takes the same route mirrored, starting at the left side of the carriage and going round the Y motor.

    [![Lower belt seen from above, numbered 1 to 7 from the left side of the carriage round to the right](../img/build/belt2.jpg){ width="860" loading=lazy }](../img/build/belt2.jpg)

4. Check both belts sit on every idler and pulley.

## 11.3 Fit the motor and gantry tops

5. Fit TP-102 (left) and TP-104 (right) over the motors. Each takes two M5 × 8 screws into the extrusions and two M3 × 30 screws down into the motor.

    <figure markdown="span">
    [![Left motor top and its four screws](../img/build/tp1.jpg){ width="860" loading=lazy }](../img/build/tp1.jpg)
    <figcaption markdown="span">Front left, TP-102</figcaption>
    </figure>

    <figure markdown="span">
    [![Right motor top and its four screws](../img/build/tp2.jpg){ width="860" loading=lazy }](../img/build/tp2.jpg)
    <figcaption markdown="span">Front right, TP-104</figcaption>
    </figure>

6. Fit TP-112 (left) and TP-114 (right) on the gantry with two M5 × 8 screws each. One M3 × 8 screw clamps each top to its lower part.

    <figure markdown="span">
    [![Left gantry top and its three screws](../img/build/tp3.jpg){ width="860" loading=lazy }](../img/build/tp3.jpg)
    <figcaption markdown="span">Left, TP-112</figcaption>
    </figure>

    <figure markdown="span">
    [![Right gantry top and its three screws](../img/build/tp4.jpg){ width="860" loading=lazy }](../img/build/tp4.jpg)
    <figcaption markdown="span">Right, TP-114</figcaption>
    </figure>

7. Slide the carriage to the left. Hold the X beam-break tab on the left gantry top, at the end nearest the carriage, and check it passes through the endstop slot without touching. Then superglue it there. †

    [![Sliding the carriage left towards the end of the left gantry top, where the tab goes](../img/build/carl.jpg){ width="860" loading=lazy }](../img/build/carl.jpg)

## 11.4 Clamp and tension

8. Start with the two belt ends on the X side of the carriage, the left. Clamp both between the two halves of the belt clamp with the M3 × 5 screw.

    [![Belt clamp pulled apart, with both belt ends between the toothed half and the plate](../img/build/cl1.jpg){ width="860" loading=lazy }](../img/build/cl1.jpg)

9. Screw the clamp to the back of the carriage with two M3 × 6 countersunk screws.

    [![Belt clamp going onto the back of the carriage, seen from behind](../img/build/cl2.jpg){ width="860" loading=lazy }](../img/build/cl2.jpg)

10. Feed the two belt ends on the Y side, the right, into the tensioner housing, each around its own tensioner bit.

    [![See-through tensioner housing with each belt wrapped round its own bit](../img/build/cl3.jpg){ width="860" loading=lazy }](../img/build/cl3.jpg)

11. Screw the housing to the back of the carriage with two M3 × 6 countersunk screws.

    [![Tensioner going onto the back of the carriage beside the belt clamp](../img/build/cl4.jpg){ width="860" loading=lazy }](../img/build/cl4.jpg)

12. Fit the two tensioner screws and tighten both belts evenly. Pluck the long runs: they should sound the same. †

    [![Hex key in one of the two tensioner screws at the side of the housing](../img/build/cl5.jpg){ width="860" loading=lazy }](../img/build/cl5.jpg)

13. Push the gantry to the front stops again. If one side touches first, even up the belts until both touch together.

!!! check "Check"

    Move the carriage to all four corners by hand. No belt should rub, climb an idler or skip a tooth.

[![Moving the carriage by hand to all four corners](../img/build/four.jpg){ width="860" loading=lazy }](../img/build/four.jpg)

<div class="tp-next" markdown="block">

[Back: 10. Tool carriage](10-tool-carriage.md){ .tp-back }
[Next: 12. Tool head](12-tool-head.md){ .tp-go }

</div>
