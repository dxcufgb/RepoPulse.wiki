# Data and backups

Everything lives in `repopulse.db` in the data folder, plus `secret.key`, which signs login sessions:

| Installed as | Data folder |
| --- | --- |
| Linux | `/var/lib/repopulse` |
| Windows | `C:\ProgramData\RepoPulse\data` |
| From a folder | `data/` next to the program |

Copy that folder to back up (stop RepoPulse first, or copy the `.db-wal` file too). The admin Settings page and the public dashboard also offer a CSV export.

The folder is set with `data_dir` in the [Configuration Reference](Configuration-Reference). Installing a newer release (by hand or as an [automatic update](Updating#automatic-updates)) keeps the settings and the data.
