# Install on Linux / Raspberry Pi

Linux with systemd, including a Raspberry Pi. Download [repopulse-linux.tar.gz](https://github.com/dxcufgb/RepoPulse/releases/latest/download/repopulse-linux.tar.gz).

## Install

```bash
curl -fLO https://github.com/dxcufgb/RepoPulse/releases/latest/download/repopulse-linux.tar.gz
tar xzf repopulse-linux.tar.gz && cd repopulse-*/
sudo ./install.sh
```

It installs Python 3.9+ and its `venv` module with the package manager if they are missing (it asks first), creates the system user `repopulse`, installs and starts the `repopulse` service, asks for the admin account and whether to turn on [automatic updates](Updating#automatic-updates). When the new install has no data yet, it looks for an older RepoPulse that ran from its own folder and copies its data: see [Moving an Older Install](Moving-an-Older-Install).

## Where things are

Like the other dxcufgb servers and bots:

| What | Where |
| --- | --- |
| Program and its Python environment (owned by root) | `/opt/repopulse/` |
| Settings (`root:repopulse`, 640) | `/etc/repopulse/config.json` |
| Database and session key (owned by `repopulse`, 750) | `/var/lib/repopulse/` |
| The command line | `/usr/local/bin/repopulse` — runs as `repopulse` with the installed settings |
| The service | `repopulse.service` (sandboxed: it can write only `/var/lib/repopulse`) |

## Day to day

| Task | Command |
| --- | --- |
| Status, logs | `systemctl status repopulse` · `journalctl -u repopulse -f` |
| Restart (after changing the settings) | `sudo systemctl restart repopulse` |
| Commands | `sudo repopulse status`, `sudo repopulse create-admin`, `sudo repopulse set-password` |
| Another port | `sudo /opt/repopulse/install.sh --port 9000` |
| Upgrade | `sudo ./install.sh` from a newer release's folder, or `sudo /opt/repopulse/install.sh --update-now` |
| Uninstall | `sudo /opt/repopulse/install.sh --uninstall` (`--purge` also deletes the settings, data and user) |

## Installer options

`sudo ./install.sh --help` lists every option. The update options are on [Updating](Updating#automatic-updates), `--set-notify` on [Update E-mails](Update-E-mails) and `--migrate-from DIR` / `--no-migrate` on [Moving an Older Install](Moving-an-Older-Install).

Unattended: `--yes` asks nothing; the admin account comes from `REPOPULSE_ADMIN_USERNAME` and `REPOPULSE_ADMIN_PASSWORD`:

```bash
sudo --preserve-env=REPOPULSE_ADMIN_USERNAME,REPOPULSE_ADMIN_PASSWORD ./install.sh --yes
```

Next: [First Steps](First-Steps).
