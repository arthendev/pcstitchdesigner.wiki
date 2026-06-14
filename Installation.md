This page describes how to install and run PC Stitch Designer on Windows, macOS, and Linux.

---

## Windows

A standalone executable is provided — no Python installation required.

1. Download the latest `PCStitchDesigner_vX.Y.Z_Windows_x64.zip` from the [Releases](https://github.com/arthendev/pcstitchdesigner/releases) page.
2. Extract the ZIP archive to a folder of your choice.
3. Double-click `PCStitchDesigner.exe` to launch.

> **Note:** Windows SmartScreen may show a warning because the executable is unsigned. Click *More info* → *Run anyway*.

---

## macOS

The application runs directly from source. Python 3.10 or later is required.

### Step 1 — Install Python

Check if Python 3 is already available:

```bash
python3 --version
```

If not installed, use [Homebrew](https://brew.sh):

```bash
brew install python@3.12
```

### Step 2 — Install dependencies

```bash
pip3 install PyQt5 pyserial
```

### Step 3 — Run

```bash
cd /path/to/pcstitchdesigner
python3 pc_designer.py
```

### macOS-specific notes

- **Serial ports** are named `/dev/tty.usbserial*` or `/dev/tty.SLAB_USBtoUART*` (instead of `COM3`). The app detects them automatically — just select the correct port in the Machine Communication dialog.
- **Apple Silicon (M1/M2/M3):** If `pip3 install PyQt5` fails, use a virtual environment with Conda:

  ```bash
  conda create -n pcstitch python=3.12
  conda activate pcstitch
  conda install pyqt pyserial
  python3 pc_designer.py
  ```

---

## Linux

The application runs directly from source. Python 3.10 or later is required.

### Step 1 — Install Python & PyQt5

**Debian / Ubuntu / Linux Mint:**

```bash
sudo apt update
sudo apt install python3 python3-pip python3-pyqt5
pip3 install pyserial
```

**Fedora:**

```bash
sudo dnf install python3 python3-pip python3-pyqt5
pip3 install pyserial
```

**Arch Linux / Manjaro:**

```bash
sudo pacman -S python python-pip python-pyqt5
pip3 install pyserial
```

### Step 2 — Run

```bash
cd /path/to/pcstitchdesigner
python3 pc_designer.py
```

### Linux-specific notes

- **Serial ports** are named `/dev/ttyUSB0`, `/dev/ttyACM0`, etc. Ensure your user has permission to access them:

  ```bash
  sudo usermod -a -G dialout $USER
  ```

  Then log out and back in for the change to take effect.

---

## Running from Source (All Platforms)

If you prefer to run from source on any platform, the only dependencies are:

| Package  | Purpose                              |
|----------|--------------------------------------|
| PyQt5    | GUI framework                        |
| pyserial | Communication with the sewing machine |

Install them with your Python package manager of choice, then run:

```bash
python3 pc_designer.py
```

No build step or compilation is required.
