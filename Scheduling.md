# Scheduling

> [!TIP]
> **TL;DR:** Run `gh-release-sampler` from a drop-in in `/etc/cron.d/` under `flock -n`, half-hourly or hourly. Time one run first and pick the interval from it. A run costs at most a little over two API requests per repository, from the 5000 per hour of the account.

The sampler does one pass per call and exits; cron makes a series out of it. The interval is the time resolution of the data, and it is bounded by two things: how long a run takes, and how many GitHub API requests a run spends.

## The cron job

Files in `/etc/cron.d/` use the format of `/etc/crontab`, including the user column. A drop-in such as `/etc/cron.d/gh-stats`:

```cron
PATH=/usr/local/bin:/usr/bin:/bin
# GH_TOKEN=ghp_xxxxxxxx   # only if gh is not logged in for this user

# every 30 minutes, as root, never two runs at once
5,35 * * * * root flock -n /run/lock/gh-release-sampler.lock -c '/usr/local/bin/gh-release-sampler 2>&1 | logger -t gh-release-sampler'
```

* The sampler reports a run it skips, the requests that failed and the repositories that were not found.
* `logger` puts that into the journal, where `journalctl -t gh-release-sampler -n 30 -f` shows the latest.
* `flock -n` skips a run while the previous one still holds the lock.
* The sampler takes no lock of its own, and two overlapping runs would spend the API budget twice and contend for the same database.

For download counters, **half-hourly or hourly is plenty**.

* The values move slowly and what you chart is a rate, not a live number.
* Below 15 minutes the extra resolution rarely shows anything the coarser data would not, while the API cost per hour rises in proportion.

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

* The absolute path in the job line only lets cron start the script.
* The commands the script runs inside (`jq`, `sqlite3`, `gh`, `date`, ...) are looked up in the environment cron passes on.
* Drop-ins in `/etc/cron.d/` do not inherit the `PATH` of `/etc/crontab`, and cron's built-in default does not include `/usr/local/bin`.
* If any tool lives there, for example a `gh` installed by hand, set `PATH` as shown.
* Assignments go one per line above the job and apply to every job below them.

* `GH_TOKEN` is only needed when `gh` is not logged in for the user that runs the job.
* If you put a token in the file, note that `/etc/cron.d/*` is world-readable by default: make it `root:root` with mode `0600`.
* Cron still reads it; it rejects only files that group or others can write.

## The API budget

An authenticated account may make **5000 REST API requests per hour**.

* The budget belongs to the account, not to a token: the sampler, `gh` on your desktop and any other tool logged in as the same account all draw from it.
* Every request is conditional: the sampler sends along the ETag of the last answer to the same request, and GitHub answers a release list or a repository that has not changed since with `304 Not Modified`.
* A 304 does not count against the budget.

What a run spends at most, on its first run or when everything changed:

| Per | Requests |
|---|---|
| repository, releases | one per 100 releases (the list is paginated) |
| repository, stars, forks and watchers | one |
| bare owner in the target list | the listing of its repositories |
| repository in the database that is no target, once | its current name, see [[Data model]] |

So a run costs at most a little over **two requests per repository**.

* A few hundred repositories, as the whole Nextcloud App Store yields, come to over a thousand.
* What it actually costs is one request for every release list and every repository whose download counts, releases or popularity changed since the last run.

Before it starts, the sampler reads the budget and compares it with that most: two requests per repository, one for every further release page the last run saw and one for every repository it has to ask for its name.

* Only requests to GitHub count; a Forgejo or Gitea host has limits of its own, and a request it refuses is listed as failed.
* A release list there is read 50 releases per page.
* With less left, it reports `skipped: <n> API requests left, the run needs up to <m>; the budget resets at <HH:MM> UTC`, exits 0 and records no run.

The current state of the budget is one call away, and that call is free:

```sh
gh api rate_limit --jq '.resources.core | "\(.remaining)/\(.limit), reset \(.reset | todate)"'
```

The hour is not a clock hour. It starts with the first request after the previous window ran out, and `reset` says when the current one ends.

> [!WARNING]
> **A budget that runs out during a run leaves gaps that look like quiet hours.** That happens when something else spends from the same account while the sampler runs. Every remaining request fails; the sampler lists the failed requests at the end, the first 20 with path and HTTP status, and exits 1. The run itself is still recorded. Because a missing sample means "unchanged" in the [[Data model]], those repositories read as having had no downloads until their next successful sample. Nothing is lost, since the counter is cumulative and the next sample catches up, but those downloads land in a later time bucket.

## Running on GitHub Actions

Instead of cron on a host, the sampler can run on GitHub's runners, see [[Sampler workflow]] and [[Keeping the database]].
