# How the numbers work

- GitHub reports, for every file attached to a release, a running total of downloads. RepoPulse stores those totals per file per day; *new downloads* on a day is the difference from the previous collection. If the server was off for a few days, the difference is spread evenly over those days.
- History starts the day a repository is added; GitHub doesn't provide past daily numbers. The total itself (all downloads since the release was published) is right from day one.
- Only release assets are counted. Clones, source-code archives (the automatic "Source code (zip)" links) and package registries are not part of GitHub's download counts.

## Counting only some files

A repository's *Files to count* setting takes patterns such as `*.zip`, `module.zip, *.exe`, or exclusions such as `!module.json` (`*` and `?` are wildcards; `[` and `]` match themselves). Changing it recalculates the whole history.

For FoundryVTT modules, `*.zip` is usually what you want: the `module.json` manifest is typically fetched on every update check, which inflates its count.
