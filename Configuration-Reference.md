# Configuration reference

`config.json` holds the server settings (everything else is edited in the admin area):

| Installed as | File |
| --- | --- |
| Linux | `/etc/repopulse/config.json` |
| Windows | `C:\ProgramData\RepoPulse\config.json` |
| From a folder | `config.json` next to the program |

Restart RepoPulse after changing it (Linux: `sudo systemctl restart repopulse`, see [Install on Linux](Install-on-Linux)).

`python -m repopulse --config FILE` (or the environment variable `REPOPULSE_CONFIG`) names another file; a relative `data_dir` is relative to the file's folder. It is plain UTF-8 JSON (a byte-order mark, as Notepad or Windows PowerShell may add, is fine). Each value can also be set with an environment variable such as `REPOPULSE_PORT=9000`.

| Setting | Default | Meaning |
|---|---|---|
| `host` | `0.0.0.0` | Network address to listen on. `127.0.0.1` = this computer only. |
| `port` | `8080` | Port number. |
| `data_dir` | `data` | Folder for the database and the session key (the installers set it). |
| `behind_proxy` | `false` | Set to `true` behind nginx, Caddy, IIS or similar so client addresses and https are detected. |
| `trusted_proxies` | `[]` | With `behind_proxy`: addresses or networks (`"10.0.0.5"`, `"10.0.0.0/8"`) of the proxies whose `X-Forwarded-*` headers count. This computer always counts; from anyone else the headers are ignored. |
| `secure_cookies` | `false` | Set to `true` when the site is served over https. |
| `allow_remote_setup` | `false` | Allow creating the first admin account from another computer. |
| `github_api_url` | `https://api.github.com` | Change for GitHub Enterprise Server. |
| `threads` | `8` | Web server worker threads (1–256). |

## Reachable from the internet

If the dashboard is reachable from the internet, put it behind a reverse proxy with https and set `behind_proxy` and `secure_cookies` to `true`, and let RepoPulse listen on `127.0.0.1` only (or list the proxy in `trusted_proxies`), so nobody can reach it around the proxy. Example for Caddy: `stats.example.com { reverse_proxy localhost:8080 }`.

The update e-mail settings are not in `config.json`; they are stored in the database. See [Update E-mails](Update-E-mails).
