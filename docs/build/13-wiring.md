---
template: guide.html
title: 13. Wiring
---

# 13. Wiring

Everything runs along the underside. Standing the machine on its back edge puts it all at a comfortable height.
{: .tp-lead }

!!! need "What you need"

    **Parts:** all the leads, eight 11 mm rubber bungs, about 1.6 m of D-Line 20 × 10 mm trunking and two flat corners, energy chain with its end pieces, tray cover (TP-142), cable cap, cable ties.

    | Fixing | Qty | Hex key | For |
    |---|---|---|---|
    | M3 × 6 countersunk | 3 | 2 mm | tray cover |
    | M3 × 8 countersunk | 1 | 2 mm | energy chain end 1 |
    | M3 × 5 countersunk | 4 | 2 mm | energy chain ends 3 and 4 |

!!! danger "Keep the power unplugged"
    Don't plug the supply in until section 14.

| Lead | Length | Controller socket |
|---|---|---|
| X motor | 920 mm | J12 |
| Y motor | 515 mm | J13 |
| Z motor | 2100 mm | Z-axis add-on |
| X endstop | 2100 mm | J5 |
| Y endstop | 920 mm | J19 |
| Z add-on, 6-way | 40 mm | J16 |
| Z add-on, 8-way | 40 mm | J6 |
| 12 V in, through the switch | about 750 mm | J2 |

## 13.1 Stand the machine on its back edge

1. Push the eight 11 mm rubber bungs into the corner cubes: four on the left side and four on the back.

    [![Eight rubber bungs, four on the left side and four on the back](../img/build/b1.jpg){ width="860" loading=lazy }](../img/build/b1.jpg)

2. Slide the gantry to the back.

    [![Sliding the gantry all the way to the back](../img/build/back.jpg){ width="860" loading=lazy }](../img/build/back.jpg)

3. Tip the machine up onto its back edge, so it rests on the four back bungs. Have someone steady it. The controller now faces you.

    <div class="tp-pair" markdown="block">

    <figure markdown="span" class="tp-half">
    [![Machine on its feet, with an arrow tipping it back](../img/build/tip-1.jpg){ width="860" loading=lazy }](../img/build/tip-1.jpg)
    <figcaption markdown="span">1. Gantry pushed to the back</figcaption>
    </figure>

    <figure markdown="span" class="tp-half">
    [![Machine standing on its back edge](../img/build/tip-2.jpg){ width="560" loading=lazy }](../img/build/tip-2.jpg)
    <figcaption markdown="span">2. Standing on the back bungs</figcaption>
    </figure>

    </div>

    [![Machine standing on its back edge, seen from underneath](../img/build/w1.jpg){ width="860" loading=lazy }](../img/build/w1.jpg)

## 13.2 Wire the underside

4. Stick the trunking to the underside of the bed: 250 mm up each side at the front, then along the front of the centre rail to the tray, about 600 mm from the left and a short piece from the right. The last 300 mm runs from the notch to the back right corner. Use a flat 90° corner where it turns. †

    [![Trunking layout on the underside, with the length of each run](../img/build/trunk.jpg){ width="860" loading=lazy }](../img/build/trunk.jpg)

    [![Close-up of the trunking at the notch in the centre rail](../img/build/trunk2.jpg){ width="860" loading=lazy }](../img/build/trunk2.jpg)

5. Check each endstop lead with a multimeter against the endstop pinout. One core crosses over, and a wrong lead can damage the board.

    [![Endstop lead wiring: 3V3 to VCC, limit to SIG, GND to GND, so one core crosses the other two](../img/build/eswire.jpg){ width="860" loading=lazy }](../img/build/eswire.jpg)

6. Feed the machine end of the X motor, Y motor and Y endstop leads up through the gaps in the bed, beside the front legs. This is why their housings are still off.

    [![Motor lead coming up through the gap in the bed beside the front right leg](../img/build/feed.jpg){ width="860" loading=lazy }](../img/build/feed.jpg)

7. Fit the housings now: a 6-way on each motor lead, using pins 1, 3, 4 and 6, and a 3-way on the endstop lead. See [cables and wiring](../buildCables.md). Plug in both motors and the Y endstop.

    [![6-way housing going into the back of the Y motor](../img/build/house.jpg){ width="860" loading=lazy }](../img/build/house.jpg)

    [![Y endstop beside the gap in the bed where its lead comes up](../img/build/esplug.jpg){ width="860" loading=lazy }](../img/build/esplug.jpg)

8. Take the power lead out of its bag. Feed it down through the gap at the back right. Check its polarity: the centre of the plug is positive.

    [![End of the 12 V plug: positive in the centre, negative outside](../img/build/pol12.jpg){ width="860" loading=lazy }](../img/build/pol12.jpg)

9. Lay the leads in the trunking. The power, Z motor and X endstop leads pass through the notch. Bring the machine end of the Z motor and X endstop leads out at the back right, next to the power box.

    [![Route of each lead on the underside, with the controller at the centre rail](../img/build/route.jpg){ width="860" loading=lazy }](../img/build/route.jpg)

10. Plug every lead into the controller, using the table above.

    [![Controller sockets named: J5, J12, J19 and J13 on one side, J2, J16 and J6 on the other](../img/build/plugs.jpg){ width="860" loading=lazy }](../img/build/plugs.jpg)

11. Join the Z-axis add-on to J16 and J6 with its two short leads. Plug the Z motor lead into the add-on. Check pin 1 goes to pin 1 with a multimeter first: these sockets carry 12 V.

    [![The two short leads join J16 and J6 to the sockets on the Z-axis add-on](../img/build/link.jpg){ width="860" loading=lazy }](../img/build/link.jpg)

12. Fit the tray cover with three M3 × 6 countersunk screws: two into the standoffs and one into the tray.

    [![Tray cover and its three screws above the tray](../img/build/cover.jpg){ width="860" loading=lazy }](../img/build/cover.jpg)

13. Push the cable cap into the notch. Leave the trunking lids off until everything works.

    [![Cable cap in the notch of the centre rail](../img/build/notch3.jpg){ width="860" loading=lazy }](../img/build/notch3.jpg)

14. Lower the machine back onto its feet.

    <div class="tp-pair" markdown="block">

    <figure markdown="span" class="tp-half">
    [![Machine on its back edge, with an arrow lowering it](../img/build/down-1.jpg){ width="560" loading=lazy }](../img/build/down-1.jpg)
    <figcaption markdown="span">1. Standing on its back edge</figcaption>
    </figure>

    <figure markdown="span" class="tp-half">
    [![Machine back on its feet](../img/build/down-2.jpg){ width="860" loading=lazy }](../img/build/down-2.jpg)
    <figcaption markdown="span">2. Lowered onto its feet</figcaption>
    </figure>

    </div>

## 13.3 Know the energy chain

There are two lengths of chain: one for Y, down the right side, and one for X, behind the gantry. The bill of materials allows 1.4 m for both. Each length has an end piece at both ends. Unclip the end pieces, screw them on by themselves, then clip the chain back in.

[![Energy chain in two lengths, with its four end pieces numbered](../img/build/x1.jpg){ width="860" loading=lazy }](../img/build/x1.jpg)

## 13.4 Fit the energy chain

<figure markdown="span" class="tp-map">
[![Nut map for the first energy chain end, right-hand bottom extrusion](../img/build/n134.jpg){ width="860" loading=lazy }](../img/build/n134.jpg)
<figcaption markdown="span">Nuts for this section. Solid: used now. Hollow: waiting for later. Grey: already used.</figcaption>
</figure>

15. End 1 goes on the right-hand bottom extrusion, near the power box, with one M3 × 8 countersunk screw and the M3 nut.

    [![Energy chain end 1 above the right-hand bottom extrusion](../img/build/ch1.jpg){ width="860" loading=lazy }](../img/build/ch1.jpg)

16. End 2 is already under the right gantry end, from section 7.

    [![Energy chain end 2 under the right gantry end, seen from below](../img/build/ch2.jpg){ width="860" loading=lazy }](../img/build/ch2.jpg)

17. End 3 goes on the back of the right gantry end, with two M3 × 5 countersunk screws from above.

    [![Energy chain end 3 above the back of the right gantry end](../img/build/ch3.jpg){ width="860" loading=lazy }](../img/build/ch3.jpg)

18. End 4 goes on top of the carriage, at the back, with two M3 × 5 countersunk screws. † The current print file has no holes for it: drill two 2.5 mm holes, 8 mm apart, and tap them M3.

    [![Energy chain end 4 above the back of the carriage](../img/build/ch4.jpg){ width="860" loading=lazy }](../img/build/ch4.jpg)

19. Thread the Z motor and X endstop leads through the Y chain, then the X chain. Label the cores, then fit the housings.

20. Clip the Y chain between ends 1 and 2, and the X chain between ends 3 and 4.

21. Rest the X chain in the four supports under the gantry. Hold the wires at the right gantry end with a cable tie.

    [![X chain resting in a chain support behind the gantry](../img/build/chsup.jpg){ width="860" loading=lazy }](../img/build/chsup.jpg)

22. Plug in the Z motor and the X endstop.

!!! check "Check"

    Move the carriage to all four corners. Both chains should follow without pulling, and no wire should touch the bed or a belt.

<div class="tp-next" markdown="block">

[Back: 12. Tool head](12-tool-head.md){ .tp-back }
[Next: 14. First power-up](14-first-power-up.md){ .tp-go }

</div>
