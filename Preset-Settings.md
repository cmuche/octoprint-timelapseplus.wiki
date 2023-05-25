# Enhancement Presets
Enhancement presets define how the single frames stored in a Frame Collection are preprocessed and enhanced before the rendering starts.

## Name
A recognizable name for your Enhancement Preset

## Enhancing
Brightness and contrast settings can be adjusted. The values are usually around `1.00`.
Histogram Equalization tries to optimize the image histogram. See [this link](https://pillow.readthedocs.io/en/stable/reference/ImageOps.html#PIL.ImageOps.equalize) for more information. This can help with Frame Collections captured in low light conditions.

## Blur
You can blur parts of your video. This is helpful if your webcam not only captures your printbed but also sensitive things next to your printer and you want to share the video with others.

For this you can change the blur radius (higher values mean blurrier areas). You need to upload a grayscale blur mask image. Keep in mind that it should have the same dimensions as your webcam image (at least the same aspect ratio). Otherwise Timelapse+ has to resize it every time you render a video.
White areas in your mask define on which areas of vour video the blur effect applies, black means no blur. Grayscale images represent values in between, e.g. for smooth masks.

## Timecodes
When Timelapse+ captures a snapshot it also stores the current timestamp and stores it (along other metadata) within the Frame Collection. This can then be used to add Timecodes to the final timelapse in the form of an overlay in one of the video's corners.

### Size
Defines the height of the Timecode overlay in percent. A size of `15` means that the overlay height is `15%` of the image height.

### Margin
Defines the spacing between the border and the overlay.

### Position
The overlay can be snapped to one of the 8 borders or edges of the video.

### Type
Timelapse+ offers many Timecode types. 

#### Print Time
Displays the elapsed print time for each frame.

#### Time
Displays the time of the day when the frame was captured.

#### Percent
Displays how much of the print is done.

#### Progress bar
A visual representation of _Percent_.

#### Analog Clock
A visual representation of _Time_.

### Colors
Here you can define any color as the scheme for the overlay.

# Render Presets
A Render preset defines how the timelapse should be rendered.

## Name
A recognizable name for your Render Preset

## Framerate
This is the base framerate of the timelapse. Corresponds to how many of your snapshots will be used to create one second of the final timelapse (FPS). If you don't use the Frame Interpolation, this will be the final framerate of your video.

## Resize
Resizes your video. This also defines the final resolution of your timelapse. It's helpful when creating for example a small GIF image from frames captured with your 1080p webcam.

## Combine Frames
If you want to make your timelapse shorter or if you have too many snapshots, you can reduce the number of input frames for the timelapse rendering. When combining frames, chunks of frames will be generated and the frames in each of these chunks will be merged to create a single frame.

### Chunk Size
This defines how many input frames will be chunked and combined together. If you have for example `1000` frames in your Frame Collection and you combine them with a Chunk Size of `5`, the timelapse will consist of `20` frames (if you would then choose a framerate of 10, your timelapse would have a duration of 2 seconds). 

### Method
Timelapse+ can combine frames in a chunk in multiple ways:

#### Drop Frames
Only the last frame of a chunk is used, the other frames will be dropped. This just reduces the number of total frames.

#### Blend
Frames in a chunk are blended together to create a motion-blur-like effect.

#### Weighted Blend
This is similar to _Blend_ but weights the last frames of a chunk more and therefore adds a little more motion perception than the _Blend_ effect.

## Fade
This adds a Fade-In and/or Fade-Out effect to the start and/or end of the video. The color can be customized.

## Pre/Post Roll

### Max Blur Radius / Zoom Factor

### Pre-Roll and Post-Roll Settings

#### Duration
#### Type
#### Ease Function

### Text Settings

#### Size
#### Colors
#### RegEx

## Frame Interpolation

### Interpolated Framerate

### Mode

#### Motion Compensation Settings
* Motion Estimation
* Motion Search Algorithm
* Motion Compensation