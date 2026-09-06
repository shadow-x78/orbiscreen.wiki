# Display & Compositor Backends

Orbiscreen supports a diverse matrix of Linux display servers and desktop environments. This document explains how each backend functions and how to configure them for maximum performance.

---

## 📊 Backend Support Matrix

| Desktop Environment / Compositor | Protocol | Backend Type | Requires Root? | Requires EVDI? | Interactive Dialog? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **KDE Plasma (Wayland)** | Wayland | `KwinVirtual` (`zkde-screencast`) | ❌ No | ❌ No | ❌ None |
| **Sway / Hyprland** | Wayland | `WlrootsHeadless` | ❌ No | ❌ No | ❌ None |
| **GNOME (Wayland)** | Wayland | `Evdi` / `Portal` | ⚠️ For EVDI setup | ✅ Recommended | ❌ None with EVDI |
| **COSMIC (Wayland)** | Wayland | `Evdi` | ⚠️ For EVDI setup | ✅ Yes | ❌ None |
| **X11 (Any DE)** | X11 | `Evdi` / `X11` | ⚠️ For EVDI setup | ✅ Recommended | ❌ None |

---

## 1. KDE Plasma (Wayland) - `KwinVirtual`

### How It Works
KDE Plasma (Plasma 5.27+ and Plasma 6.x) provides the private `zkde_screencast_unstable_v1` Wayland protocol.
Orbiscreen leverages this protocol to dynamically request a genuine virtual output from KWin.
- **Zero Root Required**: Runs entirely under your standard user account.
- **No Dialogs**: No "Select a window or screen to share" popup dialogs.
- **Full Display Management**: The virtual screen appears in KDE System Settings -> Display & Monitor. You can drag it, set orientation, scale it, and configure refresh rates.

### Automatic Detection
Orbiscreen detects a running KDE Plasma Wayland session automatically:
```bash
orbiscreen start
# Log output:
# INFO orbiscreen_capture: KWin virtual display created via zkde-screencast: no root, no share dialog
```

---

## 2. wlroots Wayland (Sway & Hyprland)

### How It Works
wlroots-based compositors like Sway and Hyprland support headless output creation at runtime.
Orbiscreen communicates with the compositor protocol to spawn a headless display output and capture its buffer.

### Configuration

#### Sway
Add or verify headless outputs in `~/.config/sway/config` if you want a fixed geometry, or let Orbiscreen create it dynamically:
```bash
orbiscreen start --backend wlroots
```

#### Hyprland
Hyprland supports creating headless monitors via `hyprctl`:
```bash
hyprctl output create headless
```
Orbiscreen automatically detects and attaches to the created headless output.

---

## 3. GNOME, COSMIC & X11 (EVDI)

### How It Works
For desktop environments that do not yet expose a zero-root virtual output API (such as GNOME Wayland, COSMIC, or traditional X11 desktops like XFCE, Cinnamon, and MATE), Orbiscreen uses the **DisplayLink EVDI** (`Extended Virtual Display Interface`) kernel module.

EVDI creates a software DRM device node (e.g. `/dev/dri/cardX`) that Linux treats as a physical graphics card output.

### Installing EVDI Kernel Module
Orbiscreen includes an automated installer script:
```bash
# Automated via doctor:
orbiscreen doctor --fix

# Or run the script manually:
sudo /usr/share/orbiscreen/install-evdi-module.sh
```

#### Manual Package Installation:
- **Arch Linux**:
  ```bash
  yay -S evdi-dkms
  sudo modprobe evdi
  ```
- **Fedora**:
  ```bash
  sudo dnf install evdi dkms
  sudo modprobe evdi
  ```
- **Ubuntu / Debian**:
  ```bash
  sudo apt install evdi-dkms
  sudo modprobe evdi
  ```

---

## ⚙️ Selecting a Preferred Backend

You can force a specific backend using the `--capture` flag or via `~/.config/orbiscreen/config.toml`:

```bash
# Force KWin virtual display:
orbiscreen start --capture kwin-virtual

# Force EVDI kernel backend:
orbiscreen start --capture evdi

# Force X11 XTest / Composite capture:
orbiscreen start --capture x11
```

In `config.toml`:
```toml
[capture]
preferred = "auto" # Options: "auto", "kwin-virtual", "wlroots", "evdi", "portal", "x11"
```

