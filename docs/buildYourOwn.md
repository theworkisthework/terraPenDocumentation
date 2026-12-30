# Build your own

The terraPen is open source, so you can build your own. This section is the build
guide for the **A2 coreXY** plotter, and it is still being written. Pages are added as
each part of the build is documented.

!!! note "Work in progress"
    The step-by-step build is here, but a first-time builder hasn't followed it all the
    way through yet. Where something is still being checked it says so.

## Explore the 3D model

<!--- cSpell:ignore SolidCraft CERN -->

![The terraPen A2 model moving on all three axes: the gantry and tool carriage travel to each corner, then trace a circle](img/terraPenMotion.gif)

!!! note "New: the whole machine in SolidCraft"
    The A2 terraPen is now modelled in [SolidCraft](https://github.com/tangency-labs/solidcraft),
    a free, open source CAD program. All three axes move, and the belts and energy chains
    follow them. It includes the printed parts, frame, screws, electronics and wiring.

| File | What it is |
|---|---|
| [Everything in one ZIP](https://github.com/theworkisthework/terraPen-mechanical-design-files/archive/refs/heads/main.zip) | The easiest way to get it. The model is in the `solidcraft` folder |
| [Assembly file](https://github.com/theworkisthework/terraPen-mechanical-design-files/blob/main/solidcraft/TP-100%20terraPen%20A2%20assembly.sc) | The complete machine. It needs the `parts` and `bought` folders beside it to open properly |
| [Printed parts and bed](https://github.com/theworkisthework/terraPen-mechanical-design-files/tree/main/solidcraft/parts) | One SolidCraft file for each terraPen part |
| [Bought parts](https://github.com/theworkisthework/terraPen-mechanical-design-files/tree/main/solidcraft/bought) | Extrusions, rails, screws, motors, electronics, belts and leads |
| [STEP files](https://github.com/theworkisthework/terraPen-mechanical-design-files/tree/main/solidcraft/step) | The same parts for any other CAD program |
| [Drawings](https://github.com/theworkisthework/terraPen-mechanical-design-files/tree/main/solidcraft/drawings) | PDF drawings of the parts and the assembly |
| [Assembly jigs](https://github.com/theworkisthework/terraPen-mechanical-design-files/tree/main/solidcraft/tools) | Printed jigs used in the assembly guide |

To see it move, open the assembly and play the motion study called "Travel and circle".

Some bought parts are simple outlines, and the drawings haven't been checked by hand. The
[model's README](https://github.com/theworkisthework/terraPen-mechanical-design-files/blob/main/solidcraft/README.md) lists what is simplified or missing.
The `solidcraft` folder is licensed under CERN-OHL-S v2, except the 12 mm aperture bung (TP-129).

## Build guide pages

| Page | What's in it |
|---|---|
| [Bill of materials](buildBillOfMaterials.md) | Every part, with sizes and quantities, and where to buy it |
| [Cables and wiring](buildCables.md) | The lengths, connectors and wiring of each lead |
| [Assembly guide](build/index.md) | The whole build, step by step, with a picture for nearly every step |

## Source files

The print files (STL) and the spreadsheet version of the bill of materials are in the
[mechanical design files](https://github.com/theworkisthework/terraPen-mechanical-design-files)
repository. The electronics and software are listed on
[Hardware and source files](hardware.md).

## What you will need to be able to do

- 3D print parts, including in **TPU**
- Cut and tap **2020 aluminium extrusion**, or have it cut and tapped for you
- Crimp **JST** connectors onto wire
- Fit threaded inserts into printed parts with heat
