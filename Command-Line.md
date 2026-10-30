# Command line

Installed: `sudo repopulse <command>` on Linux, `"C:\Program Files\RepoPulse\repopulse.cmd" <command>` in an administrator command prompt on Windows; both use the installed settings. From a source folder: `.venv/bin/python -m repopulse <command>`.

```
repopulse collect          # collect now, e.g. from cron
repopulse create-admin     # unattended: REPOPULSE_ADMIN_USERNAME and REPOPULSE_ADMIN_PASSWORD
repopulse set-password     # also the way to reset a forgotten password
repopulse status
repopulse check-update     # exit 10 = a newer release exists, 0 = up to date, 1 = could not check
repopulse set-notify       # update e-mails: addresses and mail server (asks; --from-env reads REPOPULSE_*)
repopulse test-email
repopulse serve [--host 127.0.0.1] [--port 9000] [--no-scheduler]   # what the service runs
repopulse --config FILE ... / --version
```

`set-notify` and `test-email` belong to the [Update E-mails](Update-E-mails); `--config` is on [Configuration Reference](Configuration-Reference). The installer options are on [Install on Windows](Install-on-Windows), [Install on Linux](Install-on-Linux) and [Updating](Updating).
