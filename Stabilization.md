Without Stabilization a snapshot will immediately captured when a snapshot command is triggered, regardless of the current print head (and heat bed) position. This can result into a 'shaky' timelapse and the print head will jump around in each frame.

With the Stabilization feature turned on Timelapse+ will park the print head in a controlled and defined position when a snapshot should be taken and then capture the snapshot. This ensures that in the final timelapse only your model moves (grows) over time. This also enables some effects (like smooth print head animations) which will be explained here. After the snapshot has been captured the print will be continued. This will add some seconds to your total print time and may lead to some print artifacts in some cases but results in much nicer timelapses.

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