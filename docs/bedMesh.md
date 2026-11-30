# Bed mesh calibration

No bed is perfectly flat. Across an A2 sheet, a pen that just kisses the paper in one
corner can skip in another, or press hard enough to bleed. **Bed mesh calibration**
fixes this: you measure the pen height at a grid of points across the bed once, and
[terraForge](terraForge.md) then raises and lowers the pen as it draws so that it
follows the surface.

It is worth doing once when your terraPen arrives, and again if you move the machine,
change the bed, or notice lines fading out in one area.

!!! note "Experimental"
    Bed mesh compensation is marked *Experimental* in terraForge. It works well on the
    terraPen, but take the latest release and tell us on
    [Discord](https://discord.gg/fEXrmUm5nR) if anything looks odd.

## Before you start

- Install the latest [terraForge](terraForge.md) release and connect to the terraPen.
- Fit a pen. You calibrate with the pen you plot with, so use your usual one.
- Clear the bed. You can calibrate on bare bed or on a sheet of your usual paper —
  paper gives the most accurate result for that paper.

The terraPen's stepper pen lift moves Z for pen up and pen down, which is what bed mesh
needs. (Older machines with a [solenoid pen lift](solenoid.md) cannot use it.)

## Calibrate

In terraForge, open the settings, select your terraPen's machine profile, and expand
**Bed Mesh Compensation → Configure Mesh**. It shows the current mesh — its name, number
of points and the date it was made — or *No mesh set*.

![Bed mesh compensation in the machine profile](img/terraforge-bed-mesh-section.png)

Click **Calibrate…** (or **Recalibrate…**). The wizard has four steps:

1. **Choose the points.** Give the mesh a name and set the number of X and Y points.
   **3 × 3 is a good start**; use more if your bed is uneven, at the cost of more time
   probing. The preview shows where the points fall, which is probed first, and where
   X0 Y0 is.

   ![Choosing the number of points](img/terraforge-bed-mesh-wizard.png)

2. **Set the origin.** The terraPen has end stops, so choose **Home Automatically**,
   raise the pen clear of the bed and press **Run Homing**. If terraForge says your
   X0 Y0 is somewhere else, choose **Set X0 Y0 at home** (see
   [the bed grid and zero](bedGrid.md)). **Next** moves the pen to the first point at
   its current height, so make sure it is raised first.

   ![Homed, with X0 Y0 at the home position](img/terraforge-bed-mesh-origin.png)

3. **Probe the bed.** The pen moves to each point in turn. Lower it with the pen
   buttons until it **just touches** the surface, then press **Record point**. Take your
   time: the result is only as good as these touches. The first point is the
   reference, and every other point is stored as an offset from it. If a move stopped
   short, press **Move to point *N*** to send it again.

   ![Probing a point](img/terraforge-bed-mesh-probe.png)

4. **Review.** terraForge shows a heat map and a table of the offsets. Click
   **Save and enable** to keep the mesh and switch compensation on (**Save** keeps it
   switched off; **Discard** throws it away).

   ![The probed offsets as a heat map](img/terraforge-bed-mesh-review.png)

While the wizard is moving the machine, **Cancel** becomes **Stop**, which stops the
machine at once. Clicking an earlier step goes back to it, but discards the points
probed so far.

!!! tip "Judging the touch"
    Slide a sheet of paper under the nib as you lower it. Stop at the point where the
    nib starts to drag on it — and use that same feel at every point.

## Using it

With **Enable bed mesh compensation** switched on, every job you **generate** follows
the mesh: the pen-down height is adjusted point by point, smoothly between the probed
points, and long lines are split so they follow it too. G-code generated before you calibrated, or with compensation off, is not
compensated — **generate it again** after you change the mesh.

The mesh is saved in the machine profile, so it goes with the profile if you export
it.

## More detail

The pen position marker in terraForge takes the mesh into account, so the pen still
shows as down when the mesh has nudged its height.

The [terraForge user guide](https://github.com/theworkisthework/terraForge/blob/main/docs/terraForge-user-guide.md#bed-mesh-compensation-experimental)
covers the wizard for other machines too.
