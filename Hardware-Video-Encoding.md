# Hardware Video Encoding & Pipeline Tuning

Orbiscreen employs a hardware-accelerated video encoding pipeline based on GStreamer to stream H.264 video with sub-frame encoding latency.

---

## 🚀 Supported Hardware Encoders

Orbiscreen automatically probes your GPU hardware at startup and selects the fastest available encoder.

| Encoder | Backend Element | Supported Hardware | Requirements |
| :--- | :--- | :--- | :--- |
| **NVENC** | `nvh264enc` / `nvcodec` | NVIDIA GeForce GTX 600+ / RTX | NVIDIA proprietary driver (`nvidia`) |
| **VA-API** | `vaapih264enc` / `vah264enc` | Intel HD/UHD/Iris Graphics, AMD Radeon | `libva-intel-driver` or `mesa-va-drivers` |
| **Software** | `openh264enc` / `x264enc` | Any CPU | GStreamer plugins installed |

---

## ⚙️ Encoder Configuration

### Automatic Selection (Default)
When set to `auto`, Orbiscreen probes the system in the following order:
1. `nvh264enc` (NVIDIA NVENC)
2. `vaapih264enc` / `vah264enc` (VA-API)
3. `openh264enc` (Cisco OpenH264)
4. `x264enc` (CPU fallback)

### Forcing an Encoder
You can explicitly override the encoder from the CLI:
```bash
# Force NVIDIA NVENC:
orbiscreen start --encoder nvenc

# Force Intel / AMD VA-API:
orbiscreen start --encoder vaapi

# Force Software x264:
orbiscreen start --encoder x264
```

Or via `~/.config/orbiscreen/config.toml`:
```toml
[encoder]
preferred = "auto" # Options: "auto", "nvenc", "vaapi", "openh264", "x264"
bitrate_kbps = 8000
gop_size = 60
```

---

## ⚡ Low-Latency Architecture

Orbiscreen is designed from the ground up for interactive real-time desktop use:

### 1. Zero Accumulated Frame Queues
- Encoders are configured for zero-latency tuning (`tune=zerolatency` or `rc-mode=cbr`).
- Frame generation is tied directly to the display refresh rate (e.g. 60 FPS = 16.67ms per frame).

### 2. MPEG-TS Muxing Alignment
- Video frames are packetized into **MPEG-TS** containers using `mpegtsmux alignment=7` (7 packets × 188 bytes = 1316 bytes, fitting perfectly within standard Ethernet / USB MTUs).
- GStreamer `appsink` buffers are backpressured cleanly to prevent packet drops and maintain 188-byte alignment.

### 3. Clean Frame-Dropping at H.264 Boundaries
- To prevent video tearing or stream corruption ("تشويش"), frame dropping on network or USB congestion occurs **only** before multiplexing at the H.264 packet boundary.
- When the internal broadcast queue (`capacity = 64`) lags behind real-time, stale GOPs are discarded, and the pipeline cleanly resumes on the next IDR Keyframe.

### 4. Android Client ExoPlayer Tuning
- On Android, ExoPlayer's `DefaultLoadControl` is tuned to maintain a steady ~2.5 frame buffer (`40ms` target offset, `25ms` min, `120ms` max).
- This prevents decoder starvation (which causes black screens or freezes) while delivering instant cursor tracking.

---

## 🔍 Verifying Hardware Acceleration

To verify that your GPU is actively handling video encoding:

### For NVIDIA GPUs:
Run `nvidia-smi` while Orbiscreen is running:
```bash
nvidia-smi
# Check the "ENC" column under GPU utilization; it should show active percentage.
```

### For Intel / AMD GPUs:
Install and run `intel_gpu_top` or `radeontop`:
```bash
sudo intel_gpu_top
# Check the "Video" engine utilization.
```

