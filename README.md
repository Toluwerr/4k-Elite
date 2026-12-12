# 4K Elite

4K Elite upscales video locally in your browser. The entire app runs offline from a single HTML file. It scales the longer side to 3840 pixels and preserves the original aspect ratio.

## Getting started

1. Download [index.html](./index.html) and open it in a recent desktop version of Chrome or Edge.
2. Drop a video into the preview and pause on a frame with fine detail.
3. Select **Auto tune** or adjust the sliders manually. Drag the divider to compare the result with the source at **1:1**.
4. Choose **Export 4K**. Keep the tab open until processing finishes, then select **Save video**.

For longer videos, enable **Write directly to disk** if available. You’ll choose the destination before the export starts.

## How Auto tune works

Auto tune makes a smaller copy of the selected frame, then tries 12 combinations of edge definition, fine detail, and noise reduction. It compares each reconstruction with the original frame and applies the closest match to the entire video.

## Format support

- **MP4** uses H.264 and copies compatible AAC audio without re-encoding it.
- **WebM** uses VP9 and encodes audio as Opus.

Leave the format on **Automatic** unless you need a specific container. Available codecs and 4K encoding support depend on your browser and hardware. Output is 8-bit SDR.
