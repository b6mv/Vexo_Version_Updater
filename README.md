# VEXO App

A hardware monitor and gaming companion for Windows. It shows what your PC is doing (load,
temperatures, clocks, fans, power draw, FPS), lets you control your fans, and tells you why a game
stutters instead of just that it does.

Everything runs locally. No account, no cloud, no telemetry. The only things it talks to over the
network are your router (for the ping graph) and this repository (to check for updates, which you can
turn off).

**[Download the latest version](https://github.com/b6mv/Vexo_Version_Updater/releases/latest)**: grab
`VEXO-App-Setup-<version>.exe` from the release and run it. After that the app updates itself.

> The UI is currently German and English only.

![Dashboard](screenshots/dashboard.png)

## What it does

**Monitoring**
- CPU, GPU, RAM, drives, mainboard, network and fans on one dashboard, with a detail page for each
- Works with NVIDIA, AMD and Intel graphics cards and with boards from MSI, ASUS, Gigabyte, ASRock
  and others (whatever [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)
  can read)
- System information page with your full specs, copyable as plain text for forum posts or support
- History of the last hour up to 7 days, process list with per-process CPU/RAM/GPU, autostart manager

**Fans**
- Presets (Quiet, Standard, Gaming, Auto), a manual slider, or your own temperature curve
- Hard limits that can't be turned off: pumps are never touched, CPU fans never go below 30 %,
  and everything goes back to BIOS control when the app quits or stops responding

![Fan control](screenshots/fans.png)

**Gaming**
- FPS, frame time and 1 % lows for the game in the foreground (DirectX 9–12, measured via ETW)
- Every session is saved: duration, average FPS, 1 % low, max temperatures, power draw, ping
- Stutter analysis: each hitch is logged together with what was going on at that moment
  (CPU throttling, GPU too hot, VRAM full, a background process eating the CPU, disk busy …)
- Overlay you can place anywhere on screen, in-game menu on Alt+X, Game Boost on Alt+B
  (high-performance power plan + pauses the apps you pick, undone when the game closes)
- Per-game profiles for fan mode, overlay and boost
- Weekly/monthly stats: play time, FPS and what each game cost you in electricity

![Session with stutter analysis](screenshots/session.png)

**Maintenance**
- Performance check for the usual mistakes: monitor stuck at 60 Hz, RAM running without XMP/EXPO,
  power saving plan, Game Mode off, GPU in a slower PCIe slot
- Driver overview with dates, health score with plain-language hints, Windows notifications for
  critical temperatures, full RAM or a full system drive

## Requirements

- Windows 10 or 11, 64-bit
- Administrator rights once, during setup. The installer sets up a small background service
  (`VexoService`) so the app can read sensors without a UAC prompt on every start.
- The setup also installs [PawnIO](https://pawnio.eu/), the driver LibreHardwareMonitor uses for CPU
  temperatures and mainboard sensors, if it isn't there yet.

## Updates

The app checks `releases/latest/download/update.json` from this repo 15 seconds after start and every
6 hours after that. A release contains two files:

| File | |
| --- | --- |
| `VEXO-App-Setup-<version>.exe` | the installer |
| `update.json` | version, release notes, SHA-256 of the installer, ECDSA P-256 signature |

An update is only installed if the signature matches the key built into the app, the hash of the
downloaded installer matches, and the version is newer than the installed one. A swapped installer or
an edited `update.json` gets rejected. The app and the background service both check this
independently.

## Known limitations

- The installer isn't code-signed yet, so SmartScreen warns on first run
  ("More info" → "Run anyway").
- FPS needs DirectX 9–12. Vulkan/OpenGL games without DXGI aren't picked up, and frame generation
  is counted as real frames.
- The overlay and the in-game menu work in borderless and windowed mode. In exclusive fullscreen the
  game may minimise when the menu opens.
- Fans on USB controllers (Corsair iCUE LINK, NZXT, Lian Li, …) usually can't be read or controlled.
  The app detects these controllers and tells you which software runs them.
- Power and cost figures only include CPU and GPU, so the real draw at the wall is higher.
