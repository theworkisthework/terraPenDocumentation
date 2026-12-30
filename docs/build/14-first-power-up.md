---
template: guide.html
title: 14. First power-up
---

# 14. First power-up

Go slowly here. Ten careful minutes now saves a crashed gantry.
{: .tp-lead }

!!! danger "Keep a hand on the switch"
    Nothing stops this machine at the ends of its travel. Keep a hand on the rear right switch until homing has worked. If it drives into the frame, switch off.

## 14.1 Switch on

1. With the power off, push the carriage to the middle of the bed. Take the pen out.

    [![Pushing the tool head to the middle of the bed](../img/build/middle.jpg){ width="860" loading=lazy }](../img/build/middle.jpg)

2. Switch on. Look and smell for anything hot. If in doubt, switch off.

    [![The power switch and socket at the rear right of the machine](../img/build/pbrear.jpg){ width="860" loading=lazy }](../img/build/pbrear.jpg)

3. Connect to the machine's Wi-Fi, following [first time setup](../1sttimeuse.md).

4. Load `terrapen-z-stepper.yaml` from the [config files](https://github.com/theworkisthework/fluidnc-config-files), then restart.

## 14.2 Test the endstops

5. Slide a piece of paper into each endstop slot. A green light should come on for each. Don't home until both work.

    <figure markdown="span">
    [![Slip of paper going into the Y endstop](../img/build/paperY.jpg){ width="860" loading=lazy }](../img/build/paperY.jpg)
    <figcaption markdown="span">Y endstop, front left leg</figcaption>
    </figure>

    <figure markdown="span">
    [![Slip of paper going into the X endstop](../img/build/paperX.jpg){ width="860" loading=lazy }](../img/build/paperX.jpg)
    <figcaption markdown="span">X endstop, on the carriage</figcaption>
    </figure>

## 14.3 Test the motors

6. Jog 10 mm at a time in X, then Y. Compare what happens with the picture.

    [![Five possible results when you jog, and the cause of each](../img/build/jog.jpg){ width="860" loading=lazy }](../img/build/jog.jpg)

    | What you see when you jog | Likely cause |
    |---|---|
    | X goes right, Y goes to the back | Correct |
    | Moves diagonally | Only one motor is turning: check its plug and driver |
    | X moves the gantry, and Y moves the carriage | One motor runs backwards |
    | Only Y goes the wrong way | The two motor plugs are swapped |
    | Both go the wrong way | Both motors run backwards |

    To reverse a motor, change its `direction_pin` line in the config file: add or remove `:low`. Never unplug a motor with the power on.

7. Jog the pen up and down a few millimetres.

8. Home the machine. It should move to the front left and stop at both endstops.

    [![Homing: the tool head moves to the front left](../img/build/home.jpg){ width="860" loading=lazy }](../img/build/home.jpg)

## 14.4 Draw a test square

9. Fit a pen and tape down a sheet of paper.

    [![Pen in the holder and paper on the bed](../img/build/penin.jpg){ width="860" loading=lazy }](../img/build/penin.jpg)

10. Draw a 100 mm square. Measure the sides and both diagonals. Unequal diagonals mean the gantry isn't square: go back to section 11.

    [![Test square with sides of 100 mm and diagonals of 141.4 mm](../img/build/square.jpg){ width="554" loading=lazy }](../img/build/square.jpg)

## 14.5 Finishing touches

11. Switch off and unplug. Stand the machine on its back edge again and close the trunking.

12. Push the 12 hole caps into the corner cube holes: four on top, four on the right side and four on the front.

    [![Twelve hole caps: four on the top, four on the right side and four on the front](../img/build/b2.jpg){ width="860" loading=lazy }](../img/build/b2.jpg)

That's it: you've built a terraPen. Now make [your first plot](../1stPlot.md).

[![Finished terraPen A2 with a sheet of paper on the bed and a pen in the holder](../img/build/hero.jpg){ width="860" loading=lazy }](../img/build/hero.jpg)

<div class="tp-next" markdown="block">

[Back: 13. Wiring](13-wiring.md){ .tp-back }
[Next: your first plot](../1stPlot.md){ .tp-go }

</div>
