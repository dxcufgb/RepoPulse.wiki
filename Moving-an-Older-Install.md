# Moving an older install

Before these installers, RepoPulse ran from the folder it was unpacked in (for example `~/Downloads/repopulse-1.1.0` or `C:\Users\you\Downloads\repopulse-1.1.0`), with `data/` and `config.json` inside it.

## What the installers look for

When the new install has no data yet, both installers look for such a folder:

- the one `install.sh` runs from,
- the folder of an existing `repopulse.service` or **RepoPulse** startup task,
- RepoPulse folders in the home folders (Downloads, Desktop, Documents), `/opt` and `/srv`.

## What they copy

From the most recently used one, they copy:

- the database (a consistent copy, even while the old RepoPulse still runs) with every repository, its history, the dashboard layouts and the admin accounts;
- the session key, so you stay logged in;
- the settings of its `config.json` (port, `behind_proxy`, `secure_cookies` …; the data folder becomes the new one).

## Afterwards

The old startup service or task is replaced by the new one. The old folder is not changed apart from a `MOVED.txt` in its data folder that says where the data went; delete it once everything is there.

## Choosing or skipping

- Choose the folder yourself with `--migrate-from DIR` (Linux) or the wizard's **Earlier RepoPulse** page / `/MIGRATEFROM=DIR` (Windows).
- Skip the search with `--no-migrate` / `-NoMigrate`.

On Linux the files of the old folder are read as their owner, never as root.
