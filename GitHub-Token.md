# GitHub token

Without a token GitHub allows 60 API requests per hour per IP address, which is about 30 repositories per collection (two requests each). With a token it is 5,000 per hour, and private repositories become readable.

A fine-grained personal access token with read-only access to public repositories is enough (GitHub → Settings → Developer settings → Personal access tokens). Add it in the admin area under **Settings**.

The token is stored in the database on your server, never sent to the browser, and sent to GitHub only as a header (a redirect to another host drops it). It goes only to the configured API address (`github_api_url`, see [Configuration Reference](Configuration-Reference)).

RepoPulse's own token (Settings) is not used for [automatic updates](Updating#token-optional); the updater has its own optional token.
