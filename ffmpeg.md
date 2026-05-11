How to transcode files on Intel n100 using integrated graphics:

```bash
ffmpeg -hwaccel vaapi -hwaccel_device /dev/dri/renderD128 -hwaccel_output_format vaapi \
-i "file_to_transcode.mkv" \
-c:v hevc_vaapi -qp 20 \
-map 0 \
-c:a copy -c:s copy \
-stats \
result.mkv`
```