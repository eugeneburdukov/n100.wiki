*   **`-hwaccel vaapi`**  Uses Intel's hardware acceleration. Instead of using the CPU, it offloads the work to the dedicated video chips.
*   **`-hwaccel_device /dev/dri/renderD128`**  Points to the N100 GPU hardware address on your system.
*   **`-c:v hevc_vaapi`**  Encodes the video to **H.265 (HEVC)** via hardware, which is much more efficient than the older H.264.
*   **`-qp 20`**  The "Sweet Spot" for quality. 
    *   **18** = Higher quality (larger file)
    *   **23** = Smaller file (lower quality)
*   **`-map 0 -c:a copy -c:s copy`**  Copies **all** audio tracks and subtitles exactly as they are without re-encoding them, preserving 100% quality and saving CPU time.