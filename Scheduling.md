# Scheduling

The sampler does one pass per call and exits; cron makes a series out of it. The interval is the time resolution of the data, and it is bounded by two things: how long a run takes, and how many GitHub API requests a run spends.

## The cron job

Files in `/etc/cron.d/` use the format of `/etc/crontab`, including the user column. A drop-in such as `/etc/cron.d/gh-stats`:

```cron
PATH=/usr/local/bin:/usr/bin:/bin
# GH_TOKEN=ghp_xxxxxxxx   # only if gh is not logged in for this user

# every 30 minutes, as root, never two runs at once
5,35 * * * * root flock -n /run/lock/gh-release-sampler.lock -c '/usr/local/bin/gh-release-sampler 2>&1 | logger -t gh-release-sampler'
```

The sampler reports a run it skips, the requests that failed and the repositories that were not found; `logger` puts that into the journal, where `journalctl -t gh-release-sampler -n 30 -f` shows the latest. `flock -n` skips a run while the previous one still holds the lock. The sampler takes no lock of its own, and two overlapping runs would spend the API budget twice and contend for the same database.

For download counters, **half-hourly or hourly is plenty**. The values move slowly and what you chart is a rate, not a live number. Below 15 minutes the extra resolution rarely shows anything the coarser data would not, while the API cost per hour rises in proportion.

### Measure a run

The run time grows with the number of repositories walked. Do not guess it; time one run as the user cron uses:

```sh
sudo bash -c 'time /usr/local/bin/gh-release-sampler'
```

The `real` line is the wall-clock duration. Choose an interval with room to spare:

| Measured `real` | Interval |
|---|---|
| under about 7 min | half-hourly (`5,35 * * * *`) |
| about 7 to 20 min | hourly (`5 * * * *`) |
| over 20 min | every 2 to 3 hours, or a shorter target list |

Measure again whenever the target list grows substantially.

### `PATH` and `GH_TOKEN`

The absolute path in the job line only lets cron start the script. The commands the script runs inside (`jq`, `sqlite3`, `gh`, `date`, ...) are looked up in the environment cron passes on. Drop-ins in `/etc/cron.d/` do not inherit the `PATH` of `/etc/crontab`, and cron's built-in default does not include `/usr/local/bin`. If any tool lives there, for example a `gh` installed by hand, set `PATH` as shown. Assignments go one per line above the job and apply to every job below them.

`GH_TOKEN` is only needed when `gh` is not logged in for the user that runs the job. If you put a token in the file, note that `/etc/cron.d/*` is world-readable by default: make it `root:root` with mode `0600`. Cron still reads it; it rejects only files that group or others can write.

## The API budget

An authenticated account may make **5000 REST API requests per hour**. The budget belongs to the account, not to a token: the sampler, `gh` on your desktop and any other tool logged in as the same account all draw from it.

Every request is conditional: the sampler sends along the ETag of the last answer to the same request, and GitHub answers a release list or a repository that has not changed since with `304 Not Modified`. A 304 does not count against the budget. What a run spends at most, on its first run or when everything changed:

| Per | Requests |
|---|---|
| repository, releases | one per 100 releases (the list is paginated) |
| repository, stars, forks and watchers | one |
| bare owner in the target list | the listing of its repositories |
| repository in the database that is no target, once | its current name, see [[Data model]] |

So a run costs at most a little over **two requests per repository**. A few hundred repositories, as the whole Nextcloud App Store yields, come to over a thousand. What it actually costs is one request for every release list and every repository whose download counts, releases or popularity changed since the last run.

Before it starts, the sampler reads the budget and compares it with that most: two requests per repository, one for every further release page the last run saw and one for every repository it has to ask for its name. Only requests to GitHub count; a Forgejo or Gitea host has limits of its own, and a request it refuses is listed as failed. A release list there is read 50 releases per page. With less left, it reports `skipped: <n> API requests left, the run needs up to <m>; the budget resets at <HH:MM> UTC`, exits 0 and records no run.

The current state of the budget is one call away, and that call is free:

```sh
gh api rate_limit --jq '.resources.core | "\(.remaining)/\(.limit), reset \(.reset | todate)"'
```

The hour is not a clock hour. It starts with the first request after the previous window ran out, and `reset` says when the current one ends.

> [!WARNING]
> **A budget that runs out during a run leaves gaps that look like quiet hours.** That happens when something else spends from the same account while the sampler runs. Every remaining request fails; the sampler lists the failed requests at the end, the first 20 with path and HTTP status, and exits 1. The run itself is still recorded. Because a missing sample means "unchanged" in the [[Data model]], those repositories read as having had no downloads until their next successful sample. Nothing is lost, since the counter is cumulative and the next sample catches up, but those downloads land in a later time bucket.

## Running on GitHub Actions

Instead of cron on a host, the workflow `.github/workflows/gh-stats-sampler.yml` runs the sampler on GitHub's runners. A run fetches the App Store catalogue, derives the targets with `gh-nc-appstore-targets` (see [[Monitoring the App Store]]), dispatches the extract of the catalogue (see [[Architecture]]), samples, thins the database with `gh-stats-prune --in-place` (see [[Data model]]), puts it back and dispatches the build of the [[Web interface]].

The workflow has no `schedule` trigger: in this repository a schedule never started a single run. It starts on `workflow_dispatch` only, every 30 minutes from a cron on a host (step 5 below) and on demand through **Run workflow**.

A runner keeps nothing between runs, so what has to survive lives as assets of two prereleases of the repository:

| Release | Assets | Created by |
|---|---|---|
| `catalogue` | `apps.json`, `appapi_apps.json`, `categories.json`, each with its `.etag` | the workflow, on its first run |
| `catalogue` | `shipped.json` | `gh-stats-catalogue.yml`, on its first run (see [[Architecture]]) |
| `sampler-db` | `downloads.sqlite.zst` | you, once (see below) |
| `sampler-db` | `tools.json` | the workflow |

Each file of the catalogue is fetched with the ETag of its last answer and uploaded again only when it changed. The database is uploaded under the name `downloads.sqlite.zst.next` and renamed once the old asset is deleted, so an upload that breaks off never removes the only copy. A run that reported failed requests still uploads what it sampled. After the upload, `tools.json` records the versions of GitHub CLI, curl, OpenSSL, jq, sqlite3, zstd and git the run sampled with, uploaded only when one of them changed; the site lists them under **Built with**.

### Setting it up

1. Create a personal access token (classic) without scopes and without expiry, and store it as the repository secret `SAMPLER_TOKEN`. The `GITHUB_TOKEN` of a workflow is limited to 1000 requests per hour and repository, too few for the App Store targets. The token draws from the 5000 per hour of its account, shared with every other sampler of that account (see [The API budget](#the-api-budget)). Every request is conditional and a run starts only when the remaining budget covers it, so two runs per hour fit.
2. Put the hand-curated targets into `SAMPLER_TARGETS` in the workflow, separated by spaces, as owners or `[host/]owner/repo` slugs.
3. Seed the database from an existing one. The workflow never starts an empty database: without the asset the run stops with an error.

   ```sh
   gh-stats-prune -o /var/tmp/downloads.sqlite
   zstd -19 -T0 /var/tmp/downloads.sqlite -o /var/tmp/downloads.sqlite.zst
   gh release create sampler-db /var/tmp/downloads.sqlite.zst -R <owner>/gh-stats --prerelease --title "Sampler database" --notes "The sampler database, kept by the sampler workflow between runs."
   ```

4. Start the first run with `gh workflow run gh-stats-sampler.yml -R <owner>/gh-stats`.
5. Dispatch the workflow from cron on a host whose `gh` is authenticated for the repository, for example with a drop-in `/etc/cron.d/gh-stats-sampler`:

   ```
   17,47 * * * * root gh workflow run gh-stats-sampler.yml -R <owner>/gh-stats >/dev/null 2>&1
   ```

   A dispatch that fails is lost, so a wrapper that repeats a failed command a few times is worth putting in front of `gh`. A run that is still going when the next one is dispatched finishes first; the next one waits.

To query the series locally, download and unpack the current database:

```sh
gh release download sampler-db -R <owner>/gh-stats -p downloads.sqlite.zst && zstd -d downloads.sqlite.zst
GH_STATS_DB=./downloads.sqlite gh-stats
```

If a run stops with `No downloads.sqlite.zst in the release sampler-db` while the release holds `downloads.sqlite.zst.next`, a run broke off between deleting the old asset and renaming the new one. Rename the asset back to `downloads.sqlite.zst` in the release.
