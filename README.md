# 🎹 Piano Recorder

A browser-based piano recorder that connects to real MIDI keyboards, plays back high-quality Grand Piano sounds, and exports recordings as standard `.mid` files.

## Features

- **MIDI Keyboard Support** — connects to any USB/MIDI piano keyboard via Web MIDI API
- **Grand Piano Sound** — loads the FluidR3_GM SoundFont for realistic acoustic piano (requires internet on first load, then cached)
- **Synth Fallback** — built-in triangle-wave synthesizer works fully offline
- **Sustain Pedal** — MIDI CC#64 sustain pedal is detected and applied during playback
- **Record & Playback** — records all note-on, note-off, and pedal events with precise timing; plays them back with visual key highlighting
- **Export MIDI** — saves recordings as standard `.mid` files compatible with any DAW
- **On-screen Piano** — clickable C2–C7 keyboard to test sounds without a physical keyboard
- **Velocity Display** — real-time velocity bar and note indicator

## Requirements

- **Google Chrome** or **Microsoft Edge** (Web MIDI API is not supported in Firefox or Safari)
- A USB or Bluetooth MIDI piano keyboard (optional — the on-screen keyboard works without one)
- Internet connection on first use (to download the SoundFont); afterwards it is cached by the browser

## Usage

1. Open `piano_recorder.html` in Chrome or Edge
2. Click **"Tải Grand Piano"** to load the SoundFont (only needed once)
3. Plug in your MIDI keyboard via USB
4. Click **"Kết nối"** and select your device from the dropdown
5. Press **"⏺ Ghi âm"** to start recording
6. Play your keyboard
7. Press **"⏹ Dừng"** to stop — the recording appears in the list below
8. Use **▶ Phát** to replay, or **⬇ MIDI** to download the `.mid` file

## Tech Stack

- Vanilla HTML/CSS/JavaScript — no build tools, no dependencies to install
- [soundfont-player](https://github.com/danigb/soundfont-player) for SoundFont loading and decoding
- [Web MIDI API](https://developer.mozilla.org/en-US/docs/Web/API/Web_MIDI_API) for MIDI device access
- Web Audio API for both SoundFont playback and the synth fallback

## Running Locally

No server required — just open the file directly:

```bash
# Clone the repo
git clone https://github.com/HongTr/Piano-Recoder.git
cd Piano-Recoder

# Open in browser
start piano_recorder.html   # Windows
open piano_recorder.html    # macOS
```

Or simply drag `piano_recorder.html` into a Chrome/Edge window.
