# CLI & Configuration Reference

Orbiscreen provides an intuitive command-line interface (`orbiscreen`), a central configuration file (`config.toml`), and a D-Bus IPC service.

---

## 💻 CLI Commands

### 1. `orbiscreen start`
Starts the Orbiscreen daemon and virtual display.

```bash
orbiscreen start [OPTIONS]
```

#### Flags & Options:
| Flag | Short | Default | Description |
| :--- | :--- | :--- | :--- |
| `--width <PX>` | `-w` | `1920` | Virtual display width in pixels |
| `--height <PX>` | `-h` | `1080` | Virtual display height in pixels |
| `--fps <NUM>` | `-f` | `60` | Stream framerate in Hertz |
| `--encoder <NAME>` | `-e` | `auto` | Preferred encoder (`auto`, `nvenc`, `vaapi`, `openh264`, `x264`) |
| `--capture <NAME>` | `-c` | `auto` | Capture backend (`auto`, `kwin-virtual`, `wlroots`, `evdi`, `portal`, `x11`) |
| `--port <PORT>` | `-p` | `5900` | HTTP streaming port |
| `--daemon` | `-d` | `false` | Run the process in the background as a daemon |

---

### 2. `orbiscreen stop`
Stops any currently running Orbiscreen server and removes the virtual display from your desktop.

```bash
orbiscreen stop
```

---

### 3. `orbiscreen status`
Displays the current status of the daemon, active backends, connected clients, and streaming statistics.

```bash
orbiscreen status
```

**Example Output:**
```json
{
  "running": true,
  "uptime_secs": 142,
  "clients_connected": 1,
  "capture_backend": "KwinVirtual",
  "encoder": "Nvenc",
  "resolution": "1920x1080@60Hz",
  "fps_rendered": 59.94
}
```

---

### 4. `orbiscreen doctor`
Runs a comprehensive system diagnostic check:
- Validates kernel modules (`uinput`, `evdi`).
- Checks desktop environment and compositor capabilities.
- Probes GPU hardware encoders.
- Verifies udev USB and input permissions.
- Checks network port availability.

```bash
orbiscreen doctor
```

#### Auto-Fixing Issues:
To automatically repair missing udev rules, install required permissions, or configure EVDI modules:
```bash
orbiscreen doctor --fix
```

---

### 5. `orbiscreen version`
Displays the version and build commit.
```bash
orbiscreen version
```

---

## 📄 Configuration File (`config.toml`)

Orbiscreen reads its configuration from `~/.config/orbiscreen/config.toml`. If the file does not exist, defaults are used.

```toml
# ─────────────────────────────────────────────
# Orbiscreen Configuration File
# ─────────────────────────────────────────────

[display]
width = 1920
height = 1080
fps = 60
scale = 1.0

[encoder]
preferred = "auto"       # "auto" | "nvenc" | "vaapi" | "openh264" | "x264"
bitrate_kbps = 8000      # 8 Mbps default
gop_size = 60            # Keyframe interval

[capture]
preferred = "auto"       # "auto" | "kwin-virtual" | "wlroots" | "evdi" | "portal" | "x11"

[transport]
port = 5900
enable_mdns = true
enable_aoa_usb = true

[input]
enable_touch = true
enable_mouse = true
enable_keyboard = true
enable_stylus = true
```

---

## 📡 D-Bus IPC Interface

The Orbiscreen daemon exposes a D-Bus service on the session bus:
- **Service Name**: `org.orbiscreen.Daemon`
- **Object Path**: `/org/orbiscreen/Daemon`
- **Interface**: `org.orbiscreen.Daemon`

### Methods:
- `GetStatus() -> (s)`: Returns JSON status string.
- `GetConfig() -> (s)`: Returns the current active configuration as TOML.
- `ListClients() -> (as)`: Returns array of connected client IP addresses and descriptors.
- `Stop() -> ()`: Gracefully stops the daemon.

