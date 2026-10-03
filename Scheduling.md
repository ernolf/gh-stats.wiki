# Scheduling

The sampler does one pass per call and exits; cron makes a series out of it. The interval is the time resolution of the data, and it is bounded by two things: how long a run takes, and how many GitHub API requests a run spends.

## The cron job

Files in `/etc/cron.d/` use the format of `/etc/crontab`, including the user column. A drop-in such as `/etc/cron.d/gh-stats`:

```cron
PATH=/usr/local/bin:/usr/bin:/bin
# GH_TOKEN=ghp_xxxxxxxx   # only if gh is not logged in for this user

# every 30 minutes, as root, never two runs at once
5,35 * * * * root flock -n /run/lock/gh-release-sampler.lock /usr/local/bin/gh-release-sampler >/dev/null 2>&1
```

`flock -n` skips a run while the previous one still holds the lock. The sampler takes no lock of its own, and two overlapping runs would spend the API budget twice and contend for the same database.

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

What a run spends:

| Per | Requests |
|---|---|
| repository, releases | one per 100 releases (the list is paginated) |
| repository, stars, forks and watchers | one |
| bare owner in the target list | the listing of its repositories |

So a run costs a little over **two requests per repository**. A few hundred repositories, as the whole Nextcloud App Store yields, come to over a thousand requests per run: two runs per hour are fine, four already use most of the budget, and anything else you do with the same account in that hour has to fit into the rest.

The current state of the budget is one call away, and that call is free:

```sh
gh api rate_limit --jq '.resources.core | "\(.remaining)/\(.limit), reset \(.reset | todate)"'
```

The hour is not a clock hour. It starts with the first request after the previous window ran out, and `reset` says when the current one ends.

> [!WARNING]
> **An exhausted budget leaves gaps that look like quiet hours.** When the budget runs out during a run, every remaining request fails, and the sampler currently skips those repositories without a message. The run itself is still recorded. Because a missing sample means "unchanged" in the [[Data model]], those repositories read as having had no downloads until their next successful sample. Nothing is lost, since the counter is cumulative and the next sample catches up, but those downloads land in a later time bucket. A sampler that checks the budget before a run and skips the run when it would not get through is on the [[Roadmap]].
