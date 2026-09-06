# Transport & Connectivity

Orbiscreen offers two high-performance connectivity modes:
1. **Direct USB (Android Open Accessory - AOA)**: Ultra-low latency, zero root, zero ADB requirement.
2. **Local Network / Wi-Fi (mDNS)**: Fully wireless with instant auto-discovery.

---

## 🔌 1. Direct USB Transport (AOA)

### What is Android Open Accessory (AOA)?
AOA is a standard USB protocol supported by Android devices since Android 3.1. It allows the Linux host to act as a USB Host/Accessory to the Android device.
- **No ADB Required**: You do **not** need USB Debugging or the Android SDK installed.
- **Zero Configuration on Android**: Just plug in the USB cable and tap "Accept" on the popup.
- **High Throughput**: Directly utilizes USB 2.0 / USB 3.x bulk endpoints (up to 480 Mbps / 5 Gbps).

### Setting Up USB Permissions (`udev`)
To allow Orbiscreen to access USB accessories without requiring `sudo`, install the official udev rule:

```bash
# Automated installation:
orbiscreen doctor --fix
```

Or manually create `/etc/udev/rules.d/99-orbiscreen-usb.rules`:
```udev
# Google / AOA Accessory VID 0x18d1 (PIDs: 0x2d00, 0x2d01, 0x2d02, 0x2d03, 0x2d04, 0x2d05)
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", ATTR{idProduct}=="2d0[0-5]", MODE="0666", TAG+="uaccess"
```
Reload udev rules:
```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

### Dual-Channel USB Egress Architecture
To prevent heavy video bursts from causing mouse or touch lag, the USB bridge in Orbiscreen implements **Dual-Channel Prioritization**:
- **High-Priority Channel (`prio_tx`)**: Dispatches input event acknowledgments, control signals, and cursor updates immediately.
- **Video Channel (`video_tx`)**: Streams 8KB video payloads reliably over USB bulk endpoints.

---

## 📶 2. Wi-Fi & Local Network Transport

Orbiscreen can stream over your local area network (LAN) without any cables.

### mDNS Auto-Discovery
- The Linux daemon advertises its presence using DNS Service Discovery (DNS-SD / Avahi) under the service type `_orbiscreen._tcp.local.`.
- The Android client scans for this service upon launch. When detected, your computer's hostname appears on the Android screen.

### Port Requirements
Orbiscreen listens on the following ports:
- **Port 5900 (TCP)**: Primary HTTP/REST control and MPEG-TS video stream endpoint.
- **Port 5353 (UDP)**: Multicast DNS (mDNS) service advertisement.

### Firewall Configuration

#### UFW (Ubuntu / Debian):
```bash
sudo ufw allow 5900/tcp comment "Orbiscreen Stream"
sudo ufw allow 5353/udp comment "mDNS Discovery"
```

#### Firewalld (Fedora / RHEL):
```bash
sudo firewall-cmd --permanent --add-port=5900/tcp
sudo firewall-cmd --permanent --add-service=mdns
sudo firewall-cmd --reload
```

---

## 🔐 Security & Session Tokens

To prevent unauthorized devices on your network from viewing your screen:
1. **Dynamic Session Tokens**: Orbiscreen generates an ephemeral cryptographic token for each active session.
2. **Access Control**: Requests to `/stream.ts` or `/api/input` must provide the valid session token via the `Authorization: Bearer <token>` header or `?token=<token>` query parameter.
3. Over direct USB (AOA), the token is exchanged privately across the USB bulk pipe before streaming begins.

