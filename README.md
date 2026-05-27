# AUTO-REFRESH-RATE-SWITCH-CACHYOS-KDE
![Arch Linux](https://img.shields.io/badge/Arch-Linux-blue?logo=arch-linux)
![CachyOS](https://img.shields.io/badge/CachyOS-Optimized-brightgreen)
![KDE Plasma](https://img.shields.io/badge/Desktop-KDE_Plasma-1D99F3?logo=kde)
![Wayland](https://img.shields.io/badge/Display-Wayland-purple)
![ASUS](https://img.shields.io/badge/Laptop-ASUS_ROG-red)

Automatically switch a laptop display between **high refresh rate on AC power** and **low refresh rate on battery** using `kscreen-doctor`, `systemd --user`, and `udev`.

This setup was created and tested on:

- CachyOS / Arch Linux
- KDE Plasma 6
- Wayland
- ASUS ROG Zephyrus Duo 15 SE
- Main panel: `eDP-1`
- Battery mode: `1920x1080@60`
- AC mode: `1920x1080@300`

---

# Automatic Refresh Rate Switching

## The Goal

When the laptop is:

- **Plugged in** → automatically switch to **300Hz**
- **On battery** → automatically switch to **60Hz**

This improves battery life while keeping full smoothness and responsiveness on AC power.

---

# Check Your Display Modes

First, verify your display output name and refresh modes.

Run:

```bash
kscreen-doctor -o
```

Example output:

```text
Output: 1 eDP-1
Modes: 1:1920x1080@60.04*! 2:1920x1080@300.18
```

In this example:

| Mode | Refresh Rate |
|---|---|
| Mode 1 | 60Hz |
| Mode 2 | 300Hz |

Your main display output is:

```text
eDP-1
```

---

# Create The Refresh Switch Script

Create the script directory:

```bash
mkdir -p ~/.local/bin
```

Create the script:

```bash
nano ~/.local/bin/refresh-switch.sh
```

Paste this entire script:

```bash
#!/bin/bash

OUTPUT="eDP-1"

AC_PATH=""

for p in /sys/class/power_supply/*/online; do
    if [ -f "$p" ]; then
        AC_PATH="$p"
        break
    fi
done

if [ -z "$AC_PATH" ]; then
    exit 1
fi

if [ "$(cat "$AC_PATH")" = "1" ]; then
    # Plugged in → 300Hz
    kscreen-doctor output.$OUTPUT.mode.2
else
    # Battery → 60Hz
    kscreen-doctor output.$OUTPUT.mode.1
fi
```

Save the file.

Make it executable:

```bash
chmod +x ~/.local/bin/refresh-switch.sh
```

---

# Test The Script Manually

Run:

```bash
~/.local/bin/refresh-switch.sh
```

If plugged in:

```text
Display switches to 300Hz
```

If on battery:

```text
Display switches to 60Hz
```

You should see output similar to:

```text
kscreen.doctor: Taddaaa! Found mode "2" "1920x1080@300"
kscreen.doctor: Output 1 set mode "2"
```

---

# Create The User Systemd Service

Create the user systemd directory:

```bash
mkdir -p ~/.config/systemd/user
```

Create the service:

```bash
nano ~/.config/systemd/user/refresh-switch.service
```

Paste:

```ini
[Unit]
Description=Switch laptop refresh rate based on AC power

[Service]
Type=oneshot
ExecStart=%h/.local/bin/refresh-switch.sh
Environment=DISPLAY=:0
Environment=XDG_CURRENT_DESKTOP=KDE
```

Reload user systemd:

```bash
systemctl --user daemon-reload
```

Test the service:

```bash
systemctl --user start refresh-switch.service
```

Check status:

```bash
systemctl --user status refresh-switch.service
```

Example successful output:

```text
Active: inactive (dead)
status=0/SUCCESS
```

This is NORMAL because it is a `oneshot` service.

---

# Create The Udev Rule

Check your username:

```bash
whoami
```

Check your user ID:

```bash
id -u
```

Most systems use:

```text
1000
```

Create the udev rule:

```bash
sudo nano /etc/udev/rules.d/99-refresh-switch.rules
```

Paste this:

```udev
SUBSYSTEM=="power_supply", ATTR{online}=="*", RUN+="/usr/bin/su aris -c 'XDG_RUNTIME_DIR=/run/user/1000 systemctl --user start refresh-switch.service'"
```

---

# IMPORTANT

Replace:

```text
aris
```

with YOUR username.

Replace:

```text
1000
```

with YOUR user ID if different.

Example:

| Username | UID |
|---|---|
| aris | 1000 |
| mitchel | 1001 |

---

# Reload Udev

Run:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger -s power_supply
```

---

# How It Works

```text
AC adapter plugged/unplugged
            ↓
        udev event
            ↓
Triggers refresh-switch.service
            ↓
Runs refresh-switch.sh
            ↓
Changes display refresh rate
```

---

# Verify It Works

Unplug charger:

```text
Display automatically switches to 60Hz
```

Plug charger back in:

```text
Display automatically switches to 300Hz
```

Verify current mode:

```bash
kscreen-doctor -o
```

Example on battery:

```text
1:1920x1080@60.04*!
```

Example on AC:

```text
2:1920x1080@300.18*!
```

The `*!` indicates the active mode.

---

# Notes

This setup only changes the main laptop display:

```text
eDP-1
```

It does NOT modify secondary displays such as the Zephyrus Duo ScreenPad:

```text
DP-2
```

The ScreenPad remains at:

```text
1920x550@60Hz
```

---

# Why Use Udev?

`udev` listens directly to hardware power events from the kernel.

This means:

- No polling
- No constantly running scripts
- No background watcher service
- Instant switching on plug/unplug events
- Lightweight and reliable behavior

---

# Manual Commands

## Force 300Hz

```bash
kscreen-doctor output.eDP-1.mode.2
```

---

## Force 60Hz

```bash
kscreen-doctor output.eDP-1.mode.1
```

---

# Remove / Undo Everything

Remove the udev rule:

```bash
sudo rm /etc/udev/rules.d/99-refresh-switch.rules
sudo udevadm control --reload-rules
```

Remove the service:

```bash
rm ~/.config/systemd/user/refresh-switch.service
```

Remove the script:

```bash
rm ~/.local/bin/refresh-switch.sh
```

Reload systemd:

```bash
systemctl --user daemon-reload
```

---

# Summary

| Power State | Refresh Rate |
|---|---|
| Plugged In | 300Hz |
| Battery | 60Hz |

This setup provides:

- Automatic refresh switching
- Better battery life
- Full smoothness on AC
- KDE Plasma Wayland compatibility
- No constantly running background process
- Lightweight and reliable behavior on CachyOS / Arch Linux
