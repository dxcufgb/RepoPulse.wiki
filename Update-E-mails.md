# Update e-mails

Every automatic or **Update now** run that **installs a version**, **rolls back** or **fails** e-mails the addresses under Admin, Settings, **Notifications**, with the log of the run. The subject is one of:

- `RepoPulse (<host name>): updated to X.Y.Z`
- `...: update to X.Y.Z failed, W restored`
- `...: automatic update failed`

No addresses, no e-mails. A failure to send is shown under Updates and never changes the outcome. (A check that keeps failing e-mails you every day until it is fixed.)

## Setting them up

Set the addresses and the mail server:

- on that page, Admin, Settings, **Notifications** (**Send test e-mail** tries them),
- with `repopulse set-notify` (asks; `--from-env` reads `REPOPULSE_*`); the command line also has `repopulse test-email` (see [Command Line](Command-Line)),
- with `sudo /opt/repopulse/install.sh --set-notify` / `.\install.ps1 -SetNotify`,
- or when turning updates on: the installer asks.

Unattended installs read these environment variables:

- `REPOPULSE_NOTIFY_EMAILS` (comma separated)
- `REPOPULSE_SMTP_HOST`
- `REPOPULSE_SMTP_PORT`
- `REPOPULSE_SMTP_SECURITY` (`starttls`, `tls` or `none`)
- `REPOPULSE_SMTP_USER`
- `REPOPULSE_SMTP_PASSWORD`
- `REPOPULSE_SMTP_FROM`

## How the mail is sent

The mail goes out with Python's `smtplib`: `starttls` (port 587) or `tls` (port 465) with a verified certificate; a password is only ever sent over TLS, so `none` is for a local relay without login.

For Gmail use `smtp.gmail.com`, port 587, `starttls` and an *app password*.

The settings are stored in the database; the SMTP password is never shown again, logged or printed.
