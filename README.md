# 4K Elite

Upscale a video in a single offline HTML file. A 16:9 clip exports at 3840 × 2160. Other aspect ratios keep their shape with 3840 pixels on the long side.

## Quick start

1. Download [index.html](./index.html) and open it in a recent desktop version of Chrome or Edge.
2. Drop in a video. Pause on a detailed frame and select **Auto tune**.
3. Drag the divider to compare the source on the left with the enhanced frame on the right. Select **1:1** to inspect individual output pixels. Drag away from the divider to pan.
4. Select **Export 4K**, then **Save video**. **Export now** finishes the portion already processed. For long clips, enable **Write directly to disk** if available.

## Picture and motion

**Local AI** uses a small neural network built into the file to refine edges and texture. No model download or server is required. If the browser cannot run it, the app switches to an adaptive filter or CPU rendering. Upscaling cannot recover every detail lost in the original.

**60 fps** is the default and maximum output rate. Frame interpolation estimates motion between source frames. Cuts and uncertain motion can produce repeated frames. The processing speed shown during export measures how fast your device is working.

Playback previews use source timing and may render at reduced resolution. Pause for the full 4K image. Motion cleanup and interpolation run during export.

## Formats

- **MP4** uses H.264 and copies compatible AAC audio.
- **WebM** uses VP9 and encodes audio as Opus.

Input support and 4K encoding depend on the browser and device. Output is 8-bit SDR.
