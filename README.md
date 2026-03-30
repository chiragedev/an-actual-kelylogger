# 🔑 Keylogger MVP — Cross-Platform Educational Project

> **⚠️ DISCLAIMER:** This software is strictly for **educational purposes only**, built as a school project.
> Unauthorized use of keyloggers on devices you do not own, or without explicit consent, is **illegal**.

---

## Features

| Feature | Description |
|---|---|
| **Cross-platform** | Auto-detects Windows or Debian/Linux and adapts its behaviour |
| **Active window tracking** | Logs *which application* was focused when keys were typed |
| **Word reconstruction** | Buffers characters into readable words/sentences instead of raw key dumps |
| **Backspace simulation** | A `Backspace` removes the last character from the buffer, mirroring real typing |
| **Session banners** | Logs OS, hostname, username, session start/end, and duration |
| **Readable timestamps** | Each window-focus change is timestamped so you can follow the typing timeline |
| **Special key notation** | Arrow keys, function keys, etc. are shown as `[↑]`, `[F1]`, `[TAB]`, etc. |
| **Configurable** | Log file path, exit key, flush interval — all in one place at the top of the script |
| **Graceful exit** | Stop with `Esc` or `Ctrl-C`; both write a clean session-end banner |

---

## Sample Output

```
────────────────────────────────────────────────────────────────────────────
  SESSION START : 2026-03-30 20:00:12
  System        : Debian GNU/Linux 12 (bookworm) (x86_64)
  Hostname      : lab-pc-07
  User          : student
────────────────────────────────────────────────────────────────────────────

[20:00:15]  ▸ Mozilla Firefox
hello world this is a test

[20:00:22]  ▸ Terminal — bash
ls -la
cd /home/student

────────────────────────────────────────────────────────────────────────────
  SESSION END   : 2026-03-30 20:01:45
  Duration      : 00:01:33
────────────────────────────────────────────────────────────────────────────
```

---

## Setup

### 1. Clone & create virtual environment
```bash
cd /home/chiv4g/keylogger
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. (Debian only) Install `xdotool` for active-window detection
```bash
sudo apt install xdotool
```

### 3. Run the keylogger
```bash
source venv/bin/activate
python3 keylogger.py
```

Press **Esc** (or **Ctrl-C**) to stop.

---

## Linux / Debian Notes

- **Active window detection** uses `xdotool`, which works on **X11**.
  On **Wayland** desktops, `xdotool` will not work — window titles will simply be omitted.
- **Global keystroke capture** relies on `evdev` (reading `/dev/input/`).
  You may need to run with `sudo` or add your user to the `input` group:
  ```bash
  sudo usermod -aG input $USER   # then log out and back in
  # or run directly with sudo:
  sudo ./venv/bin/python3 keylogger.py
  ```

## Windows Notes

- Active window detection uses the Win32 API (`ctypes`).
- No extra dependencies or elevated privileges are needed — `pynput` works out of the box.

---

## Project Structure

```
keylogger/
├── keylogger.py        # Main script (single-file MVP)
├── requirements.txt    # Python dependencies
├── README.md           # This file
├── keylog.txt          # Generated log output (created on first run)
└── venv/               # Python virtual environment
```
