# Opties

Opties is a lightweight screen recorder with an OBS-style interface. It provides a live preview, screen recording, audio controls, pause/resume, saved recording sources, and a built-in media preview.

## Current support

- **Linux:** supported and recommended (KDE Wayland tested).
- **Windows:** not supported yet. The current recording backend uses `gpu-screen-recorder`, `pactl`, Unix sockets, and Linux desktop tools. Windows support will require a Windows capture backend.

## Linux installation

### Arch Linux / EndeavourOS / CachyOS

Install Python, PySide6, the recording engine, and FFmpeg:

```bash
sudo pacman -S python python-pyside6 ffmpeg
paru -S gpu-screen-recorder
```

Clone and start Opties:

```bash
git clone https://github.com/kinkywitho-ai/Opties.git
cd Opties
python3 Opties.py
```

For microphone and desktop-volume controls, install PipeWire PulseAudio compatibility:

```bash
sudo pacman -S pipewire-pulse
```

### Other Linux distributions

Install these packages using your distribution's package manager:

- Python 3
- PySide6
- FFmpeg
- `gpu-screen-recorder`
- PipeWire PulseAudio compatibility (`pipewire-pulse`) for volume controls

Then run:

```bash
python3 Opties.py
```

## Windows installation

Windows is not supported by the current version yet. Running the Python file alone will not provide working recording because the application depends on Linux-only tools and APIs.

Windows support will be added by replacing the Linux capture backend with a Windows-compatible backend and replacing the Linux audio-volume commands.

## Usage

1. Open Opties.
2. Choose FPS, resolution, format, and codec.
3. Enable desktop audio or microphone if needed.
4. Press **Start recording**.
5. Use **Pause** or **Stop** when needed.
6. Select a saved video in **Sources** to preview it in the center panel.

Hotkeys:

- `Ctrl + R` — start/stop recording
- `Ctrl + T` — pause/resume recording

## License

Choose a license before publishing the project publicly. MIT is a simple option for an open-source utility.
