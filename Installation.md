# Installation

Download the newest release (the links always point at the latest one; every release also lists versioned files and `SHA256SUMS.txt`):

| System | Download |
| --- | --- |
| Windows 10/11 (64-bit) | [repopulse-setup.exe](https://github.com/dxcufgb/RepoPulse/releases/latest/download/repopulse-setup.exe) — an installer that brings its own Python |
| Linux, Raspberry Pi (systemd) | [repopulse-linux.tar.gz](https://github.com/dxcufgb/RepoPulse/releases/latest/download/repopulse-linux.tar.gz) |

Both install RepoPulse as a server that starts with the computer, in the same places on every machine, and keep the settings and data apart from the program, so installing a newer release (or an automatic update) never touches them.

- [Install on Windows](Install-on-Windows)
- [Install on Linux / Raspberry Pi](Install-on-Linux)
- [Moving an Older Install](Moving-an-Older-Install): RepoPulse used to run from the folder it was unpacked in; both installers can copy its data.

## Without the installer

On macOS, a Linux without systemd, or for development, run it from the source folder:

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m repopulse create-admin
.venv/bin/python -m repopulse serve          # config.json and data/ in this folder
```

The other commands are on [Command Line](Command-Line). [Automatic updates](Updating#automatic-updates) are for the installed server: a git checkout is updated with `git pull`, never automatically.

Next: [First Steps](First-Steps).
