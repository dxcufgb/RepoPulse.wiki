# Troubleshooting

**I skipped the admin account during install.**
Open `http://localhost:8080/admin` **on the server itself** to create it, or run `sudo repopulse create-admin` (Linux) / `repopulse.cmd create-admin` (Windows, as administrator). See [First Steps](First-Steps).

**The page to create the first admin account is refused.**
For safety it is refused from other machines, through a reverse proxy, and under any other address than `localhost`, `127.0.0.1` or `[::1]`. Open it on the server itself, or set `allow_remote_setup` (see [Configuration Reference](Configuration-Reference)).

**I forgot the password.**
`set-password` is also the way to reset a forgotten password: `sudo repopulse set-password` on Linux, `repopulse.cmd set-password` in an administrator command prompt on Windows. See [Command Line](Command-Line).

**Logins from my address are refused for a while.**
Five failed logins (or wrong current passwords when changing it) from one address lock that address out for five minutes. See [Security Notes](Security-Notes).

**Everyone was logged out after an update.**
Updating from a version without server-side sessions logs everyone out once. See [Security Notes](Security-Notes).

**`serve` warns about plain HTTP.**
It listens on a network address over plain HTTP. Put it behind a reverse proxy with https (see [Configuration Reference](Configuration-Reference#reachable-from-the-internet)) or bind it to `127.0.0.1`.

**I track more than about 30 repositories and have no token.**
Without a token GitHub allows 60 API requests per hour per IP address, which is about 30 repositories per collection. Add a [GitHub token](GitHub-Token).

**A file's count looks far too high.**
For FoundryVTT modules the `module.json` manifest is typically fetched on every update check, which inflates its count. Set *Files to count* to `*.zip`. See [How the Numbers Work](How-the-Numbers-Work#counting-only-some-files).

**The update log says `ROLLBACK FAILED`.**
The new version did not answer and putting the backup back failed too. The log says how to restore the backup (in `/var/backups/repopulse-update/` or `C:\ProgramData\RepoPulse\updater\backup`) by hand. See [Updating](Updating#what-an-update-does).

**The updater's GitHub token is rejected.**
The run goes on without it. See [Updating](Updating#token-optional).

**I get an update e-mail every day.**
A check that keeps failing e-mails you every day until it is fixed. The log of the run is in the e-mail. See [Update E-mails](Update-E-mails).
