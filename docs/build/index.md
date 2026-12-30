---
template: guide.html
title: Assembly guide
---

# Assembly guide

Build an A2 coreXY terraPen with the stepper tool head, from cut parts to its first plot.
{: .tp-lead }

[![Finished terraPen A2 with a sheet of paper on the bed and a pen in the holder](../img/build/hero.jpg){ width="860" loading=lazy }](../img/build/hero.jpg)

!!! note "Version 0.1, 30 December 2026"
    This guide is new. The order follows how terraPen builds its machines, but a first-time builder hasn't tried it yet. Lines marked **†** are still being checked on a finished machine. It is written for **bed version 1**, where the motor and endstop leads pass through small gaps in the bed before their housings go on.

## How to use it

There is a picture for nearly every step. Select a picture to see it full size.

1. Work through [Get ready](get-ready.md), [Tap and insert](tap-and-insert.md) and [Load the nuts](nuts.md) first.
2. Then follow sections 1 to 14 in order. Each one starts with its parts, its fixings and a map of the nuts it uses.
3. Don't skip the lines marked **Check**. They are quick, and they catch the mistakes that are slow to undo later.

## What the colours mean

<div class="tp-key" markdown>
<span class="k new"></span> The part you add now
<span class="k old"></span> Already in place
<span class="k fix"></span> Screws, and centrelines to their holes
<span class="k nut"></span> Nuts and inserts
<span class="k lime"></span> Toothed idlers
<span class="k smo"></span> Smooth idlers
</div>

Lime arrows show which way to move or turn something. Extrusions are drawn see-through where that helps you see the nuts inside. A real terraPen has black extrusion and white printed parts: these colours are only there to make the steps clear.

## Which way round

Left, right, front and back are as you stand at the front, the side with no top rail. The X motor is front left and the Y motor is front right. Power goes in at the rear right.

[![The finished machine with its left, right, front and back named, and the two motors and the power box highlighted](../img/build/orient.jpg){ width="860" loading=lazy }](../img/build/orient.jpg)

## Names used in this guide

- **Gantry frame:** the two top side extrusions with the gantry fixed between them. You build it upside down in section 7, then lower it on as one piece in section 8.
- **Part numbers:** TP numbers match the drawings and models in the [mechanical design files](https://github.com/theworkisthework/terraPen-mechanical-design-files).
- **Block:** the carriage that slides along a linear rail.
- **Cube:** a 2020 corner cube, which joins three extrusions.

[![The gantry frame on its own, upside down](../img/build/66.jpg){ width="860" loading=lazy }](../img/build/66.jpg)

## How long it takes

Allow about 9 to 10 hours for a first build, over a weekend. Someone who has built one before should need about 4 to 5. This is an estimate, not a timed build. It assumes every part is printed, the leads are made and everything is on the bench.

| Stage | First build |
|---|---|
| Tap the holes, fit the inserts, load the nuts | 1 h 10 min |
| Bottom frame, bed, legs, tray and back rail (1 to 5) | 2 h 5 min |
| Motors and gantry frame (6 to 8) | 1 h 45 min |
| Idlers, carriage and belts (9 to 11) | 1 h 50 min |
| Tool head (12) | 1 h |
| Wiring and energy chain (13) | 1 h 15 min |
| First power-up and test plot (14) | 45 min |

!!! warning "Before you pick anything up"
    Keep the power supply unplugged until the first power-up section. Never let the blocks run off the ends of the linear rails: the bearings can fall out.

<div class="tp-next" markdown="block">

[Next: Get ready](get-ready.md){ .tp-go }

</div>
