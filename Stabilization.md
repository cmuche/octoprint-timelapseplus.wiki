Without Stabilization a snapshot will immediately captured when a snapshot command is triggered, regardless of the current print head (and heat bed) position. This can result in a 'shaky' timelapse with the print head jumping around in each frame.

When the Stabilization feature is enabled, Timelapse+ will park the print head in a controlled and predefined position before capturing the snapshot. This ensures that, in the final timelapse, only your model moves or grows over time. Additionally, this feature enables certain effects, such as smooth print head animations, which will be explained here. Once the snapshot has been captured, the print will resume. However, please note that this may slightly extend the total print time and could potentially introduce some print artifacts in certain cases. Nevertheless, it will result in much nicer timelapses overall.

To get an idea what a stabilized timelapse looks like, you can have a look at [the examples page here](https://github.com/cmuche/octoprint-timelapseplus/wiki/Examples-Stabilization).

## Stabilization Settings

### Printer
...

### G90/G91 Extruder Overwrite
....

### Parking Position
...

#### X/Y/Z-Value
...

##### Fixed
...

##### Relative
...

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