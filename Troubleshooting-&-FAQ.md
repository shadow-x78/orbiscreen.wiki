# Troubleshooting & FAQ

This guide helps you identify and resolve common issues encountered when using Orbiscreen.

---

## 🩺 Quick Diagnostic: `orbiscreen doctor`

The first step in resolving any issue is to run the built-in diagnostic tool:
```bash
orbiscreen doctor
```
If doctor finds any issues (such as missing udev rules or input permissions), run:
```bash
orbiscreen doctor --fix
```

---

## 🔌 USB Troubleshooting

### 1. "Device or resource busy (os error 16)"
- **Cause**: Another kernel driver or ADB daemon claimed USB interface 0.
- **Fix**:
  - In `v0.23.0+`, Orbiscreen automatically uses `USBDEVFS_DISCONNECT_CLAIM` with retry backoff to detach kernel drivers cleanly.
  - If ADB is running in the background, kill the ADB server:
    ```bash
    adb kill-server
    ```
  - Unplug and re-plug the USB cable.

### 2. "Permission denied (os error 13)" accessing USB
- **Cause**: User lacks read/write permissions to the USB device node.
- **Fix**:
  - Run `orbiscreen doctor --fix` to install `/etc/udev/rules.d/99-orbiscreen-usb.rules`.
  - Reload udev rules:
    ```bash
    sudo udevadm control --reload-rules && sudo udevadm trigger
    ```

### 3. Android Doesn't Prompt for USB Accessory
- Ensure your cable supports data transfer (some cheap cables are charge-only).
- Make sure USB Tethering or File Transfer (MTP) mode is set if your device requires it.
- Open the Orbiscreen Android app manually.

---

## 🖥️ Display & Video Issues

### 1. Black Screen or Frozen Picture on Android
- **Cause**: In previous releases (`v0.23.0`), aggressive buffer drops mid-stream corrupted the MPEG-TS bitstream, and ExoPlayer's buffer duration was set below single-frame duration.
- **Fix**:
  - Upgrade to **`v0.23.2`** or newer on both the Linux host and the Android app.
  - `v0.23.2` eliminates arbitrary TCP chunk dropping and tunes ExoPlayer buffer thresholds to 40ms, providing stutter-free 60 FPS playback.

### 2. Virtual Display Doesn't Appear in KDE Plasma
- Make sure you are running a Wayland session:
  ```bash
  echo $XDG_SESSION_TYPE # Should print "wayland"
  ```
- Orbiscreen uses `zkde-screencast`. Verify KWin is running Plasma 5.27 or Plasma 6+.

### 3. Screen Distortion or Glitches ("تشويش")
- Ensure your GPU hardware encoder is selected:
  ```bash
  orbiscreen start --encoder auto
  ```
- If you are on an NVIDIA GPU, ensure the proprietary NVIDIA driver and `libnvidia-encode` are installed.

---

## 👆 Input & Touch Issues

### 1. "Cannot open /dev/uinput: Permission denied"
- **Fix**: Run `orbiscreen doctor --fix` or add your user to the `input` group:
  ```bash
  sudo usermod -aG input $USER
  ```
  Log out and log back in to apply group changes.

### 2. Direct Touch Moves the Mouse Pointer
- In `v0.23.1+`, Direct Touch injects native multi-touch slots (`ABS_MT_SLOT`) onto `Orbiscreen Virtual Touchscreen` instead of routing through the virtual mouse.
- Update both your host daemon and Android app to `v0.23.2`.
- In the Android app, verify that you are in **Direct Touch** mode rather than **Touchpad** mode.

---

## ❓ Frequently Asked Questions (FAQ)

### Is Orbiscreen free and open-source?
Yes, Orbiscreen is completely free and licensed under the GNU General Public License v3.0 ([GPL-3.0](https://github.com/shadow-x78/orbiscreen/blob/main/LICENSE)).

### Can I connect multiple Android tablets at the same time?
Yes! Orbiscreen supports multiple simultaneous clients. Each connected device can either mirror or display a dedicated virtual monitor depending on your configuration.

### Does Orbiscreen support audio redirection?
Currently, Orbiscreen focuses on ultra-low latency video and reverse input injection. PulseAudio / PipeWire audio streaming to Android can be paired alongside Orbiscreen using standard tools like `AudioRelay` or `Scream`.

### Why does Orbiscreen not require ADB?
Orbiscreen uses the native **Android Open Accessory (AOA)** protocol. AOA turns your Linux PC into a USB host accessory, allowing direct bi-directional USB communication without Developer Options, USB Debugging, or ADB tools.

