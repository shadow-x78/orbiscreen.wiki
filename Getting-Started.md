# Getting Started with Orbiscreen

This guide covers everything you need to install, configure, and launch Orbiscreen on Linux and your Android device.

---

## 📋 Prerequisites

### Linux Host
- **Operating System**: Modern Linux distribution (Fedora, Arch Linux, Ubuntu 22.04+, Debian 12+, openSUSE, etc.)
- **Display Server**:
  - **Wayland**: KDE Plasma (recommended, zero-root), Sway, Hyprland, or COSMIC/GNOME (requires EVDI).
  - **X11**: Supported on all desktop environments via the `evdi` kernel module.
- **Hardware Acceleration**:
  - NVIDIA GPU with proprietary drivers (`nvcodec` / NVENC).
  - Intel or AMD GPU with VA-API drivers (`libva`).
  - CPU encoding fallback is available if no GPU encoder is detected.
- **Kernel Permissions**: Read/write access to `/dev/uinput` for input injection.

### Android Client
- Android 8.0 (Oreo / API 26) or newer.
- USB-C or Micro-USB cable supporting data transfer (for USB connection), or a shared 5GHz Wi-Fi network.

---

## 🐧 Linux Installation

### 1. Arch Linux (AUR)
Install using your preferred AUR helper:
```bash
yay -S orbiscreen
# Or via paru:
paru -S orbiscreen
```

### 2. Fedora & RHEL Derivatives (COPR)
Enable the official COPR repository and install:
```bash
sudo dnf copr enable shadow-x78/orbiscreen
sudo dnf install orbiscreen
```

### 3. Ubuntu & Debian Derivatives (PPA)
Add the PPA repository and install:
```bash
sudo add-apt-repository ppa:shadow-x78/orbiscreen
sudo apt update
sudo apt install orbiscreen
```

### 4. AppImage / Standalone Binary
Download the pre-compiled binary or AppImage from the [Latest GitHub Releases](https://github.com/shadow-x78/orbiscreen/releases):
```bash
chmod +x orbiscreen
sudo mv orbiscreen /usr/local/bin/
```

### 5. Build from Source (Rust & Cargo)
```bash
git clone https://github.com/shadow-x78/orbiscreen.git
cd orbiscreen
cargo build --release -p orbiscreen-daemon
sudo cp target/release/orbiscreen /usr/local/bin/
```

---

## 📱 Android Client Installation

### Option 1: GitHub Releases (Recommended)
1. Download the latest `orbiscreen-vX.Y.Z.apk` from [GitHub Releases](https://github.com/shadow-x78/orbiscreen/releases).
2. Open the APK on your Android device and install it (allow installation from unknown sources if prompted).
3. The app includes an **In-App Updater** with SHA-256 integrity verification that automatically notifies you of new releases.

### Option 2: Build APK from Source
```bash
cd clients/android
./gradlew assembleRelease
# APK is generated at:
# clients/android/app/build/outputs/apk/release/app-release.apk
```

---

## 🚀 First Connection

### Step 1: Run Doctor Setup
Before starting Orbiscreen for the first time, run the built-in doctor diagnostic tool:
```bash
orbiscreen doctor
```
If any missing udev rules or uinput permissions are reported, run:
```bash
orbiscreen doctor --fix
```

### Step 2: Start the Server
Start Orbiscreen with default settings (1080p @ 60Hz, auto-detected hardware encoder):
```bash
orbiscreen start
```
To specify custom display dimensions or framerate:
```bash
orbiscreen start --width 1920 --height 1080 --fps 60
```

### Step 3: Connect Android Device

#### Over USB (AOA - Recommended for zero latency):
1. Plug your Android tablet/phone into your Linux PC via a USB cable.
2. Open the **Orbiscreen** app on Android.
3. Accept the USB Accessory permission prompt.
4. Your second monitor appears instantly!

#### Over Wi-Fi:
1. Ensure both devices are on the same Wi-Fi network.
2. Launch the Orbiscreen app on Android.
3. The app will automatically discover your Linux PC via mDNS (`_orbiscreen._tcp`).
4. Tap the discovered host to begin streaming.

---

## ⏹️ Stopping Orbiscreen

To gracefully terminate the session and restore your display configuration:
```bash
orbiscreen stop
```
You can also check the live session stats at any time:
```bash
orbiscreen status
```

