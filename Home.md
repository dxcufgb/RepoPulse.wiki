# RepoPulse

**See how often your GitHub releases are downloaded, day by day.** A small self-hosted dashboard: one Python process, one SQLite file, no cloud service.

GitHub shows only a running total of downloads for each release file; it never tells you *when* they happened. RepoPulse asks GitHub once a day, keeps every day's numbers in a single SQLite file, and turns them into a public page with charts and tables: new downloads per day, which release people are moving to, which file they actually download. An admin area behind a login lets you add repositories and build the dashboard from widgets.

![The RepoPulse dashboard: total downloads with a daily pulse, single-number widgets, downloads over time and per repository](https://github.com/dxcufgb/RepoPulse/blob/main/docs/screenshots/dashboard-light.png?raw=true)

| | |
| --- | --- |
| **Runs on** | Windows 10/11 (64-bit), with an installer that brings its own Python; Linux, including a Raspberry Pi (Python 3.9 or newer; the installer needs systemd); macOS or a Linux without systemd from the source folder |
| **Needs** | only Flask and Waitress |
| **Port** | `8080` by default |
| **Admin area** | `/admin` |
| **Latest release** | [Releases](https://github.com/dxcufgb/RepoPulse/releases/latest) |

The page loads nothing from the internet: fonts and Chart.js are included.

## Start here

1. [Installation](Installation): download the newest release, then install [on Windows](Install-on-Windows) or [on Linux / Raspberry Pi](Install-on-Linux). Coming from an older RepoPulse that ran from its unpacked folder: [Moving an Older Install](Moving-an-Older-Install).
2. [First Steps](First-Steps): log in, add repositories, build the dashboard.
3. [GitHub Token](GitHub-Token): optional but recommended.

## Using it

- [Features](Features): what the dashboard and the admin area can do, with screenshots.
- [Customising Charts](Customising-Charts): every widget's settings.
- [Appearance](Appearance): the look of the whole page.
- [Repository Pages](Repository-Pages): a page per repository.
- [How the Numbers Work](How-the-Numbers-Work): new downloads per day and *Files to count*.

## Running it

- [Configuration Reference](Configuration-Reference): `config.json`, environment variables, reverse proxy.
- [Command Line](Command-Line)
- [Data and Backups](Data-and-Backups)
- [Updating](Updating): by hand or automatically.
- [Update E-mails](Update-E-mails)
- [Security Notes](Security-Notes)
- [Credits](Credits)

**Help:** [Troubleshooting](Troubleshooting) · [Report a bug](https://github.com/dxcufgb/RepoPulse/issues)
