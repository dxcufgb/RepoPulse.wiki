# Install on Windows

Windows 10/11 (64-bit). Download [repopulse-setup.exe](https://github.com/dxcufgb/RepoPulse/releases/latest/download/repopulse-setup.exe), an installer that brings its own Python.

## Install

Run **repopulse-setup.exe** (it asks for administrator rights). The wizard asks for:

- the port (8080),
- an optional folder of an earlier RepoPulse (see [Moving an Older Install](Moving-an-Older-Install)),
- an admin account (or leave it empty and create it in the browser, see [First Steps](First-Steps)),

and offers to open the port in Windows Firewall and to turn on [automatic updates](Updating#automatic-updates). When it finishes, RepoPulse runs and the browser opens the admin page.

## Where things are

| What | Where |
| --- | --- |
| Program, with its own Python and packages | `C:\Program Files\RepoPulse\` |
| Settings | `C:\ProgramData\RepoPulse\config.json` |
| Database and session key | `C:\ProgramData\RepoPulse\data\` |
| The server | Task Scheduler task **RepoPulse**: starts at boot, runs as `LOCAL SERVICE`, restarts if it stops |
| Install log, updater | `C:\ProgramData\RepoPulse\install.log`, `C:\ProgramData\RepoPulse\updater\` |

`LOCAL SERVICE` can read the settings and write only the data folder; the program and the settings can only be changed by administrators.

## Changing the installation

The command line is `C:\Program Files\RepoPulse\repopulse.cmd` (in an administrator command prompt, for example `repopulse.cmd status`). See [Command Line](Command-Line).

In an administrator PowerShell in that folder, `.\install.ps1` changes the installation (`-Port 9000`, `-OpenFirewall`, `-EnableAutoUpdate`; `Get-Help .\install.ps1 -Detailed` lists all).

## Uninstall

Uninstall from **Settings → Apps**; it asks whether to delete the settings and data too.

## Unattended

`repopulse-setup.exe /VERYSILENT /SUPPRESSMSGBOXES [/PORT=8080] [/TASKS="firewall,autoupdate"] [/MIGRATEFROM=C:\path\to\old]`, with the admin account in the environment variables `REPOPULSE_ADMIN_USERNAME` and `REPOPULSE_ADMIN_PASSWORD`; uninstall with `unins000.exe /VERYSILENT [/PURGE]`.

Next: [First Steps](First-Steps).
