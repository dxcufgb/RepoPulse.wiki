# Updating

## By hand

Run the newer release's installer: `sudo ./install.sh` in its folder (Linux) or its `setup.exe` (Windows). It replaces the program and keeps the settings and the data.

## Automatic updates

Off by default. When on, the machine checks once a day whether [dxcufgb/RepoPulse](https://github.com/dxcufgb/RepoPulse/releases) has a newer release and, if so, installs it. They are for the installed server (a git checkout is updated with `git pull`, never automatically).

| | Linux (`sudo /opt/repopulse/install.sh …`) | Windows (administrator PowerShell in `C:\Program Files\RepoPulse`) |
| --- | --- | --- |
| turn on while installing | `--auto-update` (a first install asks) | the wizard's **Install new RepoPulse releases automatically** |
| turn on later | `--enable-auto-update` | `.\install.ps1 -EnableAutoUpdate` |
| turn off | `--disable-auto-update` | `.\install.ps1 -DisableAutoUpdate` |
| check only (exit 0 = up to date, 10 = available) | `--check-update` | `.\install.ps1 -CheckUpdate` |
| update now | `--update-now`, or **Check for update**, **Update now** under Admin, Settings | `.\install.ps1 -UpdateNow`, or the admin page |
| log | `journalctl -u repopulse-update` | `C:\ProgramData\RepoPulse\updater\auto-update.log` |

Installing again keeps the choice (`--no-auto-update` / `-NoAutoUpdate` turn it off); uninstalling removes them.

- **Linux:** the timer `repopulse-update.timer` (daily, up to 6 hours of random delay) starts `repopulse-update.service`.
- **Windows:** the task `RepoPulse-Update` runs daily at 03:00 plus up to 6 hours.

Admin, Settings, Updates shows the installed version, whether updates are on and how the last one went.

From the command line, `repopulse check-update` also checks: exit 10 = a newer release exists, 0 = up to date, 1 = could not check (see [Command Line](Command-Line)).

## What an update does

It asks `https://api.github.com/repos/dxcufgb/RepoPulse/releases/latest` (drafts and pre-releases never count) and only installs a strictly newer version.

1. It downloads `SHA256SUMS.txt` and `repopulse-<version>-linux.tar.gz` (Linux) or `repopulse-<version>-setup.exe` (Windows), refuses anything that is not HTTPS, larger than 50 MB, or does not match its SHA-256, and unpacks the archive refusing paths outside its folder.
2. It backs up the program folder (`/var/backups/repopulse-update/`, `C:\ProgramData\RepoPulse\updater\backup`).
3. It runs the release's own installer (`install.sh --yes`, `setup.exe /VERYSILENT`: the same steps as a manual upgrade, which keep the settings and the data).
4. It waits for the new version to answer.

If it does not, the backup is put back and RepoPulse is restarted; if that also fails, the log says `ROLLBACK FAILED` and how to restore the backup by hand. Only one update runs at a time.

## Who runs what

**Linux:** the updater runs as root from a root-owned copy in `/usr/local/lib/repopulse-update/` (each install refreshes it) with the system Python, settings in `/etc/repopulse/auto-update.conf`. Everything it runs or reads belongs to root: the program, the settings, the verified release. The service account `repopulse` can write only its data folder, and the result is recorded through `repopulse update-event`, which runs as that account.

**Windows:** the updater runs as SYSTEM from `C:\ProgramData\RepoPulse\updater\` (Administrators and SYSTEM only) and RepoPulse itself as `LOCAL SERVICE`.

## Update now

**Update now** on the admin page does not update anything itself (RepoPulse has no rights to):

- on Linux it writes the time into `/var/lib/repopulse/update-request`, which the systemd path unit `repopulse-update-now.path` watches;
- on Windows it starts the task `RepoPulse-UpdateNow` (the only task `LOCAL SERVICE` may start).

Either runs the same update as the daily one. It can be asked for again after two minutes. The page reloads when the new version answers.

## Token (optional)

The repository is public, so no GitHub token is needed (GitHub allows 60 requests an hour per address; a run needs at most three). To use one anyway, set `UPDATER_GITHUB_TOKEN` in the environment when turning updates on:

```bash
sudo --preserve-env=UPDATER_GITHUB_TOKEN /opt/repopulse/install.sh --enable-auto-update
```

It is stored in `/etc/repopulse/updater-token` (root only) or `C:\ProgramData\RepoPulse\updater\updater-token` (Administrators and SYSTEM), sent only to `api.github.com` and never logged. If GitHub rejects it, the run goes on without it. RepoPulse's own token (Settings, see [GitHub Token](GitHub-Token)) is not used for updates.

## Limits

- The checksum comes from the same release, so it guards against broken downloads, not against someone who can publish releases in the repository.
- An update restarts RepoPulse (a few seconds without the dashboard; logins stay valid).
- The first update **to** this version is done by the previous version's updater, if any.

E-mails about installed, rolled-back and failed updates: see [Update E-mails](Update-E-mails).
