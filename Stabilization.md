Without Stabilization a snapshot will immediately captured when a snapshot command is triggered, regardless of the current print head (and heat bed) position. This can result in a 'shaky' timelapse with the print head jumping around in each frame.

When the Stabilization feature is enabled, Timelapse+ will park the print head in a controlled and predefined position before capturing the snapshot. This ensures that, in the final timelapse, only your model moves or grows over time. Additionally, this feature enables certain effects, such as smooth print head animations, which will be explained here. Once the snapshot has been captured, the print will resume. However, please note that this may slightly extend the total print time and could potentially introduce some print artifacts in certain cases. Nevertheless, it will result in much nicer timelapses overall.

To get an idea what a stabilized timelapse looks like, you can have a look at [the examples page here](https://github.com/cmuche/octoprint-timelapseplus/wiki/Examples-Stabilization).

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
...

### Movement
...

#### Move Speed
...

#### Waiting
...

### Retraction
...

### Infill Look-Ahead
...

### Oozing Compensation
...