# Repository pages

Every repository has its own page at `/repo/<owner>/<name>`. Open it by clicking the repository in a table, a chart legend, a bar or a ring slice, or with the repository menu at the top of any repository page. It shows:

- a header with the name, description, total and new downloads, stars, forks, newest release and a pulse of new downloads per day;
- downloads per release tag, as bars or a table;
- **releases over time**: how each release tag is picked up, day by day, which shows how quickly people move to a new version;
- **downloads per file**, including which files count towards the totals;
- the running total over time and a full release list.

![A repository page: header with totals, downloads per release and new downloads per release](https://github.com/dxcufgb/RepoPulse/blob/main/docs/screenshots/repository-light.png?raw=true)

The widgets are the same kind as on the overview, plus three that only make sense for one repository (repository header, releases over time, files). On a repository page every widget automatically shows the repository being viewed.

## Editing them

In the admin area, open **Dashboard layout** and pick a repository from **Open a repository page**, or click **Page** next to a repository under **Repositories**. Choose **Edit repository pages**, change the widgets (see [Customising Charts](Customising-Charts)), then:

- **Save for all repositories** sets the layout every repository page shares;
- **Save for &lt;repository&gt; only** gives that one repository its own layout (marked "own page layout" in the repository list). **Use the shared layout** removes it again.

Until you save anything, repository pages use a starter layout.
