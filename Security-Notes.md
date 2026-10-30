# Security notes

- Passwords are hashed (PBKDF2-SHA256, 600,000 rounds). Five failed logins (or wrong current passwords when changing it) from one address lock that address out for five minutes.
- Admin requests need both the session cookie and a CSRF token; the page sends a strict Content-Security-Policy.
- Sessions are kept on the server as well as in the cookie: **Log out** ends the session for good, so a copy of the cookie stops working at once, and changing a password (in Settings or with `set-password`) logs out every other session of that account, for the admin pages and for hidden repositories alike. Sessions last at most 30 days. (Updating from a version without server-side sessions logs everyone out once.)
- `X-Forwarded-*` headers count only with `behind_proxy` and only from this computer or `trusted_proxies`.
- The [GitHub token](GitHub-Token) is sent only to the configured API address: a redirect to another host drops it.
- The installed server runs as its own unprivileged account (`repopulse` on Linux, `LOCAL SERVICE` on Windows) that can write only its data folder; the program and the settings belong to root / the administrators.
- `serve` warns when it listens on a network address over plain HTTP: put it behind a reverse proxy with https (see [Configuration Reference](Configuration-Reference#reachable-from-the-internet)) or bind it to `127.0.0.1`.
- The public dashboard can be switched off in Settings, which puts the whole page behind the login.
- The first admin account can only be created on the server itself, unless `allow_remote_setup` is on (see [First Steps](First-Steps)).

Security problems are reported privately: see [SECURITY.md](https://github.com/dxcufgb/RepoPulse/blob/main/.github/SECURITY.md).
