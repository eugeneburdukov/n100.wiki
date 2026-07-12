# Hardware Transcoding Guide

This guide explains how to leverage the **Intel N100 (Alder Lake-N)** integrated graphics to transcode video files using `FFmpeg` with **VA-API** (Video Acceleration API). This method ensures high efficiency, low CPU usage, and fast processing.

---

## The Core Transcode Command
Use this for testing single files. It uses the GPU to shrink the video while keeping all audio and subtitle tracks original.

```bash
ffmpeg -hide_banner -loglevel error -stats \
-hwaccel vaapi -hwaccel_device /dev/dri/renderD128 -hwaccel_output_format vaapi \
-i "input_file.mkv" \
-c:v hevc_vaapi -qp 20 -map 0 -c:a copy -c:s copy \
result.mkv
```

## HDR

```bash
ffmpeg -hide_banner -loglevel error -stats \
-hwaccel vaapi -hwaccel_device /dev/dri/renderD128 -hwaccel_output_format vaapi \
-i "Sleepy_Hollow_(1999).mkv" \
-map 0 \
-c:v hevc_vaapi -qp 20 -profile:v main10 \
-color_primaries bt2020 -color_trc smpte2084 -colorspace bt2020nc \
-c:a copy -c:s copy \
result.mkv
```

### Command Breakdown
*   **`-hwaccel vaapi`**  Uses Intel's hardware acceleration. Instead of using the CPU, it offloads the work to the dedicated video chips.
*   **`-hwaccel_device /dev/dri/renderD128`**  Points to the N100 GPU hardware address on your system.
*   **`-c:v hevc_vaapi`**  Encodes the video to **H.265 (HEVC)** via hardware, which is much more efficient than the older H.264.
*   **`-qp 20`**  The "Sweet Spot" for quality. 
    *   **18** = Higher quality (larger file)
    *   **23** = Smaller file (lower quality)
*   **`-map 0 -c:a copy -c:s copy`**  Copies **all** audio tracks and subtitles exactly as they are without re-encoding them, preserving 100% quality and saving CPU time.