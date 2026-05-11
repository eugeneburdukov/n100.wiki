# Hardware Transcoding Guide

This guide explains how to leverage the **Intel N100 (Alder Lake-N)** integrated graphics to transcode video files using `FFmpeg` with **VA-API** (Video Acceleration API). This method ensures high efficiency, low CPU usage, and fast processing.

---

## 1. The Core Transcode Command
Use this for testing single files. It uses the GPU to shrink the video while keeping all audio and subtitle tracks original.

```bash
ffmpeg -hide_banner -loglevel error -stats \
-hwaccel vaapi -hwaccel_device /dev/dri/renderD128 -hwaccel_output_format vaapi \
-i "input_file.mkv" \
-c:v hevc_vaapi -qp 20 -map 0 -c:a copy -c:s copy \
result.mkv
```