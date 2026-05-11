How to transcode files on Intel n100 using integrated graphics:

```bash
ffmpeg -hide_banner -loglevel error -stats \
-hwaccel vaapi -hwaccel_device /dev/dri/renderD128 -hwaccel_output_format vaapi \
-I "file_to_transcode.mkv" \
-c:v hevc_vaapi -qp 20 -map 0 -c:a copy -c:s copy \
result.mkv
```

Here is a breakdown of what each part is doing:

1. Hardware Acceleration (The "Heavy Lifting")

`-hwaccel vaapi: Tells FFmpeg to use the Video Acceleration API. Instead of using your CPU (which would be slow and hot), it uses the dedicated video chips inside your Intel processor.`

`-hwaccel_device /dev/dri/renderD128: Points specifically to your Intel GPU hardware address.`

`-hwaccel_output_format vaapi: Keeps the video data inside the GPU's memory throughout the process. This avoids "bottlenecks" where data has to travel back and forth to your RAM.`

2. Input and Quiet Mode

`-hide_banner -loglevel error: This silences the "wall of text." It hides the version info and technical metadata, showing you only errors or the progress bar.`

`-i "Buffy...mkv": The source file you are converting.`

3. Video Encoding (The "Shrinker")

`-c:v hevc_vaapi: This is the magic part. It uses the hardware to encode into HEVC (H.265). This format is roughly 50% more efficient than the older H.264 format your original file likely uses.`````````````

`-qp 20: Sets the Constant Quantization Parameter.`````````````

`Think of this as "Fixed Quality."`

`20 is very high quality (visually nearly identical to the original).`

`A lower number (like 18) would be even better quality but a larger file; a higher number (like 25) would be a smaller file but lower quality.`

4. Audio and Subtitles (The "Copy")

`-map 0: Explicitly tells FFmpeg to grab all streams from the source (Ukrainian audio, English audio, and all subtitle tracks).`

`-c:a copy -c:s copy: This tells FFmpeg not to touch the audio or subtitles. It simply "unplugs" them from the old file and "plugs" them into the new one. This is instant and uses 0% CPU.`

5. Progress and Output

`-stats: Forces the single-line progress bar to stay visible (since we hid everything else with loglevel error).`

`result.mkv: Your final, optimized file.`