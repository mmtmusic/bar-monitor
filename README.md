# Bar Monitor (macOS) — v0.1.1-beta

A lightweight, native macOS bar, beat, and subdivision display for **Logic Pro** with customizable typography, LED colors, dual-pass bloom, ghost backlighting, a resizable always-on-top window, and a local Wi-Fi **Remote Display (Beta)** for tablets and phones.

<img width="814" height="206" alt="image" src="https://github.com/user-attachments/assets/5283d69d-9c43-4644-82f0-6705239bf55d" /> 
<img width="411" height="144" alt="image" src="https://github.com/user-attachments/assets/1c9cafab-353a-48e2-97ab-3d798a808c3f" />



## Install

### Option 1: Homebrew
```bash
brew tap mmtmusic/tap
brew trust mmtmusic/tap
brew install --cask bar-monitor
```

### Option 2: Direct Download (DMG)
[Download Bar_Monitor_Installer.dmg (Latest Release)](https://github.com/mmtmusic/Bar-Monitor/releases/latest)

> **Gatekeeper Note:** Because this build is not Apple-notarized, macOS will block the first launch. Open **System Settings → Privacy & Security → Open Anyway**, or strip the quarantine flag in Terminal:
> ```bash
> xattr -cr "/Applications/Bar Monitor.app"
> ```

## Features
* **Logic Pro Sync:** Real-time `Bar | Beat | Subdivision` tracking over MIDI / MTC.
* **Custom Typography & LED Display:** Switch between **Digital** (DSEG7 7-segment with ghosting), **Myriad Pro Semibold** (upright, no ghosting), and **Futura Bold** (upright, no ghosting), with custom LED color wheel, dual-pass neon bloom, clean borderless view, and **Keep Window on Top**.
* **Remote Display (Beta):** Mirror the live counter, font style, color, and glow in real time on any iPad, phone, or browser over local Wi-Fi on port `8080`.

## Quick Usage
* **Logic Pro Setup:** Enable the macOS **IAC Driver** in *Audio MIDI Setup*, route MIDI / MTC output from Logic Pro to that port, and leave **Transmit MMC** disabled to avoid transport loops.
* **Display & Window:** Right-click the window (or use the menu bar) to switch fonts, pick custom LED colors, toggle **Bloom**, **Ghost Segments**, **Clean View** (borderless), or **Keep Window on Top**.
* **Remote Display:** Open `http://<your-mac-ip>:8080` in a browser on your iPad, Android phone, or secondary screen on the same local network to follow the live readout, font style, color, and glow.

## Disclaimer & Feature Requests
Works on my machine. Vibecoded by `mmtmusic` — provided **"AS IS"**, without warranty of any kind, and completely unsupported (`WONTFIX`). Tested on Apple Silicon (macOS 15.7.7). YMMV.

Got a feature idea? Open a [GitHub Issue](https://github.com/mmtmusic/Bar-Monitor/issues). Absolutely no promises I'll bother implementing it, but feel free to throw it in the pile anyway.

---

If this saves you staring at a tiny DAW transport bar on a gig: [Buy me a coffee via PayPal](https://www.paypal.com/donate/?hosted_button_id=YOUR_BUTTON_ID)
