<div align="center">

# Orbiscreen Documentation

[![Version](https://img.shields.io/badge/version-0.23.2-2563eb?style=flat-square&logo=semver)](https://github.com/shadow-x78/orbiscreen/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-dc2626?style=flat-square)](https://github.com/shadow-x78/orbiscreen/blob/main/LICENSE)
[![Rust](https://img.shields.io/badge/rust-1.75%2B-16a34a?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Android-9333ea?style=flat-square&logo=linux)](https://github.com/shadow-x78/orbiscreen)

**Turn any Android tablet or phone into a high-performance second monitor for Linux (Wayland & X11) with ultra-low latency, hardware encoding, and reverse touch & mouse control.**

[🌍 اقرأ باللغة العربية (Read in Arabic)](Home-Arabic) · [🚀 Getting Started](Getting-Started) · [🔧 Troubleshooting & FAQ](Troubleshooting-&-FAQ)

</div>

---

## 🌟 Key Highlights

- **Native Linux Virtual Displays**:
  - **KDE Plasma (Wayland)**: Zero-root virtual monitor via `zkde-screencast`, bypassing screen-share dialogs completely.
  - **wlroots (Sway / Hyprland)**: Headless virtual output created rootlessly.
  - **GNOME, COSMIC & X11**: Kernel-level virtual monitor powered by the `evdi` kernel driver.
- **Hardware-Accelerated Video Encoding**:
  - NVIDIA NVENC (`nvcodec`), Intel/AMD VA-API (`vaapi`), and OpenH264 / x264 software fallback.
  - Streamed as an ultra-low latency MPEG-TS / H.264 pipeline (~40ms latency).
- **Native Reverse Input Injection**:
  - **Virtual Touchscreen**: Evdev type-B multi-touch slots (`ABS_MT_SLOT`, `ABS_MT_TRACKING_ID`, `ABS_MT_POSITION_X/Y`) with 60Hz gesture coalescing.
  - **Virtual Touchpad & Mouse**: Smooth relative cursor navigation, scrolling, and clicks.
  - **Virtual Keyboard**: Full keyboard injection using XKB keymaps.
  - **Stylus & Drawing Tablet**: Pressure sensitivity and tilt angle support for graphic tablets and S-Pen.
- **Plug-and-Play USB (AOA) & Wireless (mDNS)**:
  - **Zero ADB Required**: Direct USB streaming via Android Open Accessory (AOA).
  - **mDNS Auto-Discovery**: Instant LAN connection via `_orbiscreen._tcp`.
  - **Dual-Channel USB Egress**: High-priority input/control ACKs sent ahead of video data.

---

## 📚 Wiki Navigation

| Section | Description |
| :--- | :--- |
| 🚀 **[Getting Started](Getting-Started)** | Installation guide for Linux distros and Android client, plus quick start. |
| 🖥️ **[Display Backends](Display-Backends)** | Detailed breakdown of Wayland (KDE Plasma, wlroots) and X11/EVDI backends. |
| ⚡ **[Hardware Video Encoding](Hardware-Video-Encoding)** | Configuring NVENC, VA-API, software encoding, and latency tuning. |
| 🔌 **[Transport & Connectivity](Transport-&-Connectivity)** | Direct USB (AOA) setup, udev rules, Wi-Fi mDNS discovery, and firewalls. |
| 👆 **[Reverse Input Control](Reverse-Input-Control)** | Multi-touch gestures, virtual mouse, keyboard injection, stylus pressure, and uinput. |
| ⚙️ **[CLI & Configuration](CLI-&-Configuration)** | Command-line options (`start`, `stop`, `status`, `doctor`), `config.toml`, and D-Bus. |
| 🔧 **[Troubleshooting & FAQ](Troubleshooting-&-FAQ)** | Diagnosing issues with `orbiscreen doctor`, solving black screens, and common questions. |
| 🌍 **[النسخة العربية](Home-Arabic)** | صفحة الدليل الشامل والمفصل باللغة العربية. |

---

## 🏗️ Architecture Overview

```mermaid
graph TD
    subgraph Linux Host
        Backend[Display Backend<br/>KDE KWin / wlroots / EVDI] -->|Frames| Capturer[Screen Capture Engine]
        Capturer -->|BGRA / Raw| Encoder[Hardware Video Encoder<br/>NVENC / VA-API / x264]
        Encoder -->|H.264| Transport[Orbiscreen Transport<br/>MPEG-TS Muxer]
        Transport -->|USB / TCP| NetOut[USB AOA Bridge / HTTP Server]
        InputServer[Input Receiver] -->|uinput injection| Kernel[Linux Kernel Input Device<br/>Virtual Touch / Mouse / Pen]
    end

    subgraph Android Client
        NetOut -->|USB AOA / Wi-Fi| Player[ExoPlayer / MediaCodec<br/>Hardware Video Decoder]
        TouchHandler[Touch & Gesture Handler] -->|MotionEvents 60Hz| InputClient[Input Sender]
        InputClient -->|USB / TCP| InputServer
    end
```

---

## 🤝 Community & Support

- **Repository**: [github.com/shadow-x78/orbiscreen](https://github.com/shadow-x78/orbiscreen)
- **Bug Reports & Feature Requests**: [GitHub Issues](https://github.com/shadow-x78/orbiscreen/issues)
- **Community Discussions**: [GitHub Discussions](https://github.com/shadow-x78/orbiscreen/discussions)
- **Code of Conduct**: [Contributor Covenant](https://github.com/shadow-x78/orbiscreen?tab=coc-ov-file#readme)
