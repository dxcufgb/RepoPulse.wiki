# First steps

1. Open `/admin` and log in. If you skipped the admin account during install, open `http://localhost:8080/admin` **on the server itself** to create it, or run `sudo repopulse create-admin` (Linux) / `repopulse.cmd create-admin` (Windows, as administrator). For safety the page is refused from other machines, through a reverse proxy, and under any other address than `localhost`, `127.0.0.1` or `[::1]` (set `allow_remote_setup` to allow it, see [Configuration Reference](Configuration-Reference)).
2. Under **Repositories**, paste repositories (`owner/name` or GitHub links, one per line) or use **Browse a user or organisation**. They are collected straight away.
3. Under **Settings**, add a [GitHub token](GitHub-Token) (optional but recommended) and pick the time of the daily collection.
4. Under **Dashboard layout**, choose **Edit layout** to add, edit, reorder (drag the grip or use the arrows), duplicate and remove widgets, then **Save layout**. A starter layout is used until you save your own. See [Customising Charts](Customising-Charts).
5. Under **Appearance**, pick a preset or set the colours, fonts and shapes. The page and a preview change as you go; **Save appearance** shows it to visitors. See [Appearance](Appearance).
