Here is the standalone documentation for monitoring your N100's GPU performance.

---

# Monitoring Intel GPU Usage (N100)

`intel_gpu_top` is a real-time monitoring tool for Intel graphics processors. It is essential for verifying that **Jellyfin** or other media applications are correctly using **Hardware Acceleration** (QuickSync/VA-API) rather than stressing the CPU.

## 1. Installation

The tool is part of the `intel-gpu-tools` package.

```bash
sudo apt update && sudo apt install intel-gpu-tools

```

## 2. Usage

You must run this command with `sudo` to grant the tool access to the GPU's performance counters.

```bash
sudo intel_gpu_top

```

## 3. Key Metrics to Watch

When the interface opens, look for the following engines to confirm activity:

* **Video:** This is the most critical metric for media servers. If this percentage is above 0%, the GPU is actively **decoding or encoding** video (transcoding).


* **Render/3D:** Shows the load for general graphical processing and UI rendering.


* **VideoEnhance:** Indicates activity for video post-processing, such as scaling or deinterlacing.


* **Power:** Displays the real-time wattage consumption of the integrated GPU (iGPU).



## 4. Permission Troubleshooting

If the command fails or shows "No GPU found," ensure your user has permission to access the render nodes:

```bash
# Add your user to the necessary groups
sudo usermod -aG render,video $USER

```

(Note: You must log out and back in for these group changes to take effect).

---

### Summary Table



| Engine | If Active (>0%) |
| --- | --- |
| **Video** | Jellyfin/Plex is successfully using Hardware Transcoding. |
| **Render/3D** | The GPU is handling graphical computations. |
| **Power** | Shows the power efficiency of the N100 chip. |