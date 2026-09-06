# Reverse Input Control

Orbiscreen allows your Android tablet or phone to act as an active input device for your Linux computer, supporting multi-touch gestures, mouse control, keyboard shortcuts, and pressure-sensitive drawing styluses.

---

## 👆 1. Virtual Touchscreen (Direct Touch)

In Direct Touch mode, Orbiscreen creates an independent virtual touchscreen device (`Orbiscreen Virtual Touchscreen`) via the Linux kernel's `uinput` subsystem.

### Multi-Touch Slot Protocol (Evdev Type-B)
- Touches are processed using the Linux kernel's multi-touch Type-B slot protocol.
- Events injected:
  - `ABS_MT_SLOT` (identifying which finger index is updating)
  - `ABS_MT_TRACKING_ID` (unique finger session identifier)
  - `ABS_MT_POSITION_X` & `ABS_MT_POSITION_Y` (normalized to virtual screen coordinates)
  - `BTN_TOUCH` (global contact indicator)
- **60Hz Motion Coalescing**: Android motion events are batched and dispatched at 60Hz, keeping latency minimal without flooding the network or USB bus.
- **Native Gestures**: Pinch-to-zoom, two-finger scrolling, multi-finger window management, and direct tapping are processed natively by your desktop environment (GNOME, KDE, Wayland).

---

## 🖱️ 2. Virtual Touchpad & Mouse

When switched to Touchpad mode, your Android screen behaves like a laptop touchpad:
- **Relative Cursor Movement**: Dragging one finger moves the mouse pointer smoothly across displays.
- **Tapping & Clicking**: Tap to left-click, two-finger tap to right-click, three-finger tap to middle-click.
- **Two-Finger Scroll**: Vertical and horizontal inertial scrolling.
- **Pointer Classification**: Configured with proper `EV_REL` and `BTN_MOUSE` capabilities so `libinput` recognizes it as a true hardware mouse.

---

## ⌨️ 3. Virtual Keyboard

The Android client can send keystrokes from the soft keyboard or a connected Bluetooth/USB keyboard:
- Key events carry XKB keycodes, scancodes, and modifier states (`Shift`, `Ctrl`, `Alt`, `Super`).
- Injected into `Orbiscreen Virtual Keyboard` via `uinput`.
- Supports key press, repeat, and release cycles.

---

## 🖊️ 4. Stylus & Drawing Tablet

For Android tablets equipped with an active stylus (e.g. Samsung Galaxy Tab S-Pen, Lenovo Precision Pen):
- **Pressure Sensitivity**: Transmits normalized pressure levels (0.0 to 1.0) mapped to `ABS_PRESSURE` (up to 4096 or 8192 levels).
- **Stylus Tilt**: Transmits `ABS_TILT_X` and `ABS_TILT_Y` angles for realistic brush simulation in apps like Krita, GIMP, and Blender.
- **Eraser & Barrel Buttons**: Secondary stylus buttons map to `BTN_STYLUS` and `BTN_TOOL_RUBBER`.

---

## 🛡️ 5. Setting Up `uinput` Permissions

Linux requires write permissions to `/dev/uinput` to create virtual input devices.

### Automated Setup
```bash
orbiscreen doctor --fix
```

### Manual Setup
1. Add your user to the `input` group:
   ```bash
   sudo usermod -aG input $USER
   ```
2. Create `/etc/udev/rules.d/99-uinput.rules`:
   ```udev
   KERNEL=="uinput", MODE="0660", GROUP="input", OPTIONS+="static_node=uinput"
   ```
3. Load the uinput kernel module:
   ```bash
   sudo modprobe uinput
   echo "uinput" | sudo tee /etc/modules-load.d/uinput.conf
   ```
4. Log out and log back in for group membership to take effect.

