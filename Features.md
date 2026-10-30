# Features

- **Public dashboard** with a range switch (7 days to all time), CSV download, light and dark theme, and a layout that works on phones.
- **Widgets you can arrange:** headline total with a daily pulse, single numbers (new downloads, downloads per day, stars, forks, most downloaded repository…), line, area and bar charts over time (per day, week or month, per repository or combined), per-repository bars or ring charts, per-release charts for one repository, sortable tables, and text notes. The charts over time, per repository and per release can switch to a table view.
- **Charts you can tune** per widget: lines, stacked or overlapping areas, stacked, side-by-side or 100% bars, rings, pies, polar areas and ranked lists; how many repositories (or releases, files) get a series of their own and whether the rest become "Other" or are left out; order, legend position, chart height, grid and axes, linear or logarithmic scale, smooth, straight or stepped lines, moving averages, a total line, values written on the chart, colours and the card style. See [Customising Charts](Customising-Charts).
- **A look of your own** under Admin, Appearance: presets, accent colour, chart palette, page and card colours, background, fonts, corners, spacing, page width, card and headline styles, and what visitors see (starting range, range switch, CSV button, animations). See [Appearance](Appearance).
- **Automatic updates** (optional, Linux with systemd and Windows): a daily check for a new release, installed after its checksum is verified, with a rollback if it does not start; **Update now** on the admin page; e-mails when an update is installed or fails. See [Updating](Updating#automatic-updates) and [Update E-mails](Update-E-mails).
- **A page per repository** with downloads per release tag, how each release is picked up over time, downloads per file and more. Click any repository on the dashboard to open it. See [Repository Pages](Repository-Pages).
- **Admin area** (login required): add repositories by name or link, browse all public repositories of a user or organisation and pick several at once, rename and recolour them, pause collection, hide them from the public page, choose which release files count, reorder them, run a collection by hand, see the collection log, change the collection time, GitHub token and password.

The page loads nothing from the internet: fonts and Chart.js are included.

## Screenshots

The dashboard (light and dark theme):

![The RepoPulse dashboard: total downloads with a daily pulse, single-number widgets, downloads over time and per repository](https://github.com/dxcufgb/RepoPulse/blob/main/docs/screenshots/dashboard-light.png?raw=true)

![The RepoPulse dashboard in the dark theme](https://github.com/dxcufgb/RepoPulse/blob/main/docs/screenshots/dashboard-dark.png?raw=true)

A repository page:

![A repository page: header with totals, downloads per release and new downloads per release](https://github.com/dxcufgb/RepoPulse/blob/main/docs/screenshots/repository-light.png?raw=true)

The admin area (dark theme):

![The admin area: adding repositories and the list of tracked repositories](https://github.com/dxcufgb/RepoPulse/blob/main/docs/screenshots/admin-dark.png?raw=true)

The screenshots show made-up example repositories.
