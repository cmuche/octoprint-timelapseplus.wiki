Without Stabilization a snapshot will immediately captured when a snapshot command is triggered, regardless of the current print head (and heat bed) position. This can result in a 'shaky' timelapse with the print head jumping around in each frame.

When the Stabilization feature is enabled, Timelapse+ will park the print head in a controlled and predefined position before capturing the snapshot. This ensures that, in the final timelapse, only your model moves or grows over time. Additionally, this feature enables certain effects, such as smooth print head animations, which will be explained here. Once the snapshot has been captured, the print will resume. However, please note that this may slightly extend the total print time and could potentially introduce some print artifacts in certain cases. Nevertheless, it will result in much nicer timelapses overall.

To get an idea what a stabilized timelapse looks like, you can have a look at [the examples page here](https://github.com/cmuche/octoprint-timelapseplus/wiki/Examples-Stabilization).

## Concept

In genreral, the process for a stabilized snapshot is this:

1. Calculate the parking position for the current snapshot
2. Retract (and lift print head)
3. Move to the calculated parking position
4. Wait a defined amount of time
5. Take the snapshot
6. Wait a defined amount of time
7. Move back to the printing position
8. Unretract (and lower print head)
9. Continue print

## Stabilization Settings

### Printer
Here you need to set up your printer's behavior.

#### G90/G91 Extruder Overwrite
Activate this option if the extruder mode is also determined by `G90`/`G91` commands. The GCODE Commands `G90` and `G91` specify whether movement commands should be interpreted as relative or absolute values. In certain firmwares (e.g. Marlin-based firmwares), this setting also applies to the behavior of the extruder, which can only be exclusively set through `M82`/`M83` commands. This setting is necessary for the stabilization feature to work properly.

### Parking Position
In this section you configure the position in which the print head should be parked for the snapshot capturing. Every axis can be controlled individually (with some limitations fpr the Z-axis).

##### Fixed
If the value for an axis is fixed, it means that the print head will be consistently parked in that position for every snapshot. The axis remains stationary throughout the final timelapse.

_Note: If you set the Z-value to an absolute (non-relative) value, you must ensure that this value is greater than the size of your final model. Otherwise, there is a risk of the print head crashing into your print. Exercise caution and verify the value to avoid any potential damage._

##### Relative
If you select relative positioning, the value for the axis is calculated relative to the current position when a stabilized snapshot is initiated. This is particularly useful for the Z-axis to ensure that the print head is always positioned above your model, regardless of the current height.

##### Animation
The Animation type creates an animation of the axis throughout the duration of all the snapshots. When the print starts, Timelapse+ determines the number of snapshots it will capture during the entire print time and dynamically calculates the corresponding position for each snapshot. You need to set a start and end value that define the starting and ending points for the animation. For cyclic animations, you can also specify the number of cycles, which determines how many times the animation should be repeated. A preview graph of your selected animation will also be displayed.

### Movement
In this section you define the parameters for moving to the parking position.

#### Move Speed
This is the speed at which Timelapse+ tries to move to the parking position.

#### Waiting
Timelapse+ has the capability to introduce small delays before and after capturing the actual snapshot while the print head is parked. This feature helps eliminate minor issues or imperfections that may arise due to limitations of your printer or camera. Adjust these values accordingly if you encounter blurry snapshots (where the head moves back before the snapshot is fully captured) or if the print head hasn't reached its parking position yet (resulting in snapshots taken too early). Additionally, you can try enabling Timelapse+ to wait for the printer's movement by adding an M400 command, ensuring that the printer doesn't execute further GCODE commands until it has finished its movement. But keep in mind that longer wait times may lead to more filament oozing out your nozzle.

### Retraction
A retraction (as well as unretraction) will be performed when parking the print head. You can adjust the settings for this operation here. As a starting point, it is a good idea to replicate the retraction settings you have configured in your slicer for your printer.

### Infill Look-Ahead
To minimize the impact of the stabilization process on the print quality, Timelapse+ can try to perform stabilized snapshot capturing when printing the infill rather than the perimeters. Therefore, it will scan your GCODE file when a print is started and tries to detect where infill blocks are. Your slicer needs to write the infill block information into the produced GCODE file. If a snapshot is triggered which should be stabilized, Timelapse+ then tries to delay the capturing process until the next time your printer prints an infill. If there won't be any infill before the snapshot after that, Timelapse+ will perform the snapshot capturing immediately.

### Oozing Compensation
While the print head is parked, it is mostly unavoidable that your nozzle oozes some filament during the movement process. To countersteer against that, Timelapse+ can calculate how long the parking and capturing process will last and how much filament will ooze out of the nozzle in that time. When retracting before parking, this additional amount will be retracted. Be careful with this feature: A value too high can lead to under-extrusion when resuming after a snapshot. You will need to play around with this value a bit until it fits your printer.