# 🥽 VR Screen Streamer

**Turn a phone and a phone-in-headset VR viewer into a wireless screen for your PC.**

VR Screen Streamer captures your PC screen and sends it to your phone's browser over a local HTTPS server, with a side-by-side view (one image per eye). It can also stream PC audio and use the phone's gyroscope to move the mouse. The phone needs no app.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6)
![Client](https://img.shields.io/badge/Phone-Browser_only-22c55e)

## ⬇️ Try it (Windows)

**[Download VR Screen Streamer.exe](https://drive.google.com/file/d/1BZlarMjFRJ8C4HESVOuqTHX-92GLHYqK/view?usp=sharing)** (Google Drive)

The `.exe` runs without installing Python. Because it is not code-signed, Windows SmartScreen or your antivirus may warn you. Only run it if you trust the source. You can also [run from source](#-run-from-source).

## ✨ Features

| Feature | Details |
|---|---|
| **VR and normal modes** | Side-by-side stereo view, or a single full screen |
| **Low-latency design** | WebSocket + canvas, newest frame wins, at most 3 unacknowledged frames per phone, so old frames don't pile up |
| **PC audio** | System sound sent as 48 kHz, 16-bit stereo PCM, with adjustable gain and phone buffer |
| **Head-tracking mouse** | The phone gyroscope moves the PC mouse. Toggle with `Ctrl` + `Alt` + `G` |
| **Headset calibration** | Zoom, eye spacing, per-eye trim, lens distortion (`k1`, `k2`) and a calibration grid |
| **Live PC control panel** | All image settings are changed on the PC, with FPS, frame time, frame size and round-trip stats |
| **Multi-monitor** | Stream one monitor or all screens |
| **USB option** | Android connection through `adb reverse` |

## 🚀 Quick start

You need a Windows PC, a phone with a modern browser, both on the same Wi-Fi network, and a phone VR headset for VR mode.

1. Start **VR Screen Streamer** on the PC. If Windows Firewall asks, allow access on **private networks** only.
2. On the phone, open the address shown in the control panel, such as `https://192.168.1.20:8443`.
3. Accept the certificate warning. It appears because the app creates its own self-signed certificate. Check that the address matches the one in your panel.
4. Tap once to start fullscreen, sound and motion sensors. Allow motion access if asked.
5. Put the phone in the headset.
6. For head tracking, enable **Head mouse** in the panel or press `Ctrl` + `Alt` + `G`.

> Browser support for fullscreen, orientation lock, motion sensors and wake lock varies between phones.

## 🎛️ Calibration

Enable **Calibration grid** in the **Display** tab, then adjust until both images merge comfortably. Press **Save** to keep your settings. They are also saved when you close the window.

These keys work while the control panel is focused:

| Keys | Action |
|---|---|
| `A` / `D` | Eye spacing: together / apart |
| `W` / `S` | Vertical position: up / down |
| `Q` / `E` | Zoom: out / in |
| `Z` / `C` | Lens distortion `k1`: decrease / increase |

## ⚡ Reducing lag

| Setting | Default | Range |
|---|---|---|
| Stream width | 1440 px | 640–2400 |
| Max FPS | 60 | 10–90 |
| JPEG quality | 65 | 30–95 |
| Phone audio buffer | 80 ms | 20–300 |

- Lower the stream width and JPEG quality.
- Use 5 GHz Wi-Fi.
- Lower the audio buffer. Raise it again if the sound crackles.
- When running from source, install `bettercam` for faster screen capture.
- On Android, try USB with USB debugging enabled:

  ```bash
  adb reverse tcp:8443 tcp:8443
  ```

  Then open `https://localhost:8443` on the phone.

FPS is a maximum. Actual performance depends on your PC, phone and connection.

## 🐍 Run from source

```bash
pip install mss opencv-python numpy aiohttp cryptography soundcard pynput
pip install bettercam   # optional, Windows: faster capture
python "vr_firas 2.0.py"
```

You can also use `pip install -r requirements.txt`.

| Option | Description | Default |
|---|---|---|
| `--port` | HTTPS port | `8443` |
| `--width` | Stream width in pixels | Saved value, or `1440` |
| `--capture` | `auto`, `mss` or `dxcam`. Both `auto` and `dxcam` try `bettercam`, then `dxcam`, and fall back to `mss` | `auto` |
| `--no-audio` | Don't start audio capture | Off |

The code is mainly aimed at Windows. It includes fallbacks for other systems (`mss` capture, and X11 for mouse control on Linux), but this README makes no claim that they have been tested.

## 📦 Build the `.exe`

Install the dependencies and PyInstaller, then run the build script:

```bat
pip install -r requirements.txt pyinstaller
build_exe.bat
```

The output is `dist\VR Screen Streamer.exe`.

> **Note:** the app imports `bettercam` / `dxcam` dynamically, and the build script doesn't collect them explicitly, so PyInstaller may leave them out. To include `bettercam`, install it and add `--collect-all bettercam` to the PyInstaller command. Check the panel's status line while a phone is connected to see which capture backend is in use.

## 🏗️ How it works

```mermaid
flowchart LR
    subgraph PC
        A[Screen capture] --> B[Stereo render + JPEG]
        C[System audio] --> D[PCM chunks]
        M[Mouse control]
    end
    subgraph Phone browser
        E[Canvas]
        F[AudioWorklet]
        G[Gyroscope]
    end
    B -- "WebSocket /ws" --> E
    E -- "frame acknowledgment" --> B
    D -- "WebSocket /audio" --> F
    G -- "WebSocket /ws" --> M
```

**Stack:** Python, aiohttp, OpenCV, NumPy, mss, SoundCard, pynput, cryptography, Tkinter, and plain JavaScript on the phone.

## 🔒 Security

**Use this app only on a network you trust.**

- The server has **no password or pairing step**. It listens on all network interfaces.
- While it runs, any device that can reach the port can view your screen and hear your PC audio if audio streaming is on.
- While head mouse is enabled, such a device can also send mouse movements.
- HTTPS encrypts the connection, but it does not control who can connect.
- Don't use it on public or shared Wi-Fi, and don't forward the port to the internet.
- Close the app when you're done.
- Never share or commit `vr_key.pem`, the certificate's private key.

## 🛠️ Troubleshooting

| Problem | What to try |
|---|---|
| Page doesn't load | Check that you typed `https://`, both devices are on the same network, and the firewall allows the app. Some guest networks block device-to-device traffic |
| No sound | Check the **Audio** tab for an error, and the default Windows output device. From source, run `pip install -U soundcard` |
| Head tracking doesn't move the mouse | Enable it on the PC, tap the phone page and allow motion access |
| Mouse drifts | Increase the deadzone |
| Movement is reversed | Use the invert options |

Settings and certificate files are stored in `%LOCALAPPDATA%\VR Screen Streamer` for the `.exe`, or next to the script when run from source.

## 👤 Author

Built by **Firas Souissi**, [Souissi Technologies Development Group](https://www.linkedin.com/company/souissi-technologies-development-group).
