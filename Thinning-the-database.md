# Thinning the database

> [!TIP]
> **TL;DR:** `gh-stats-prune` keeps one value per hour for recent rows and one per day before that, without changing the value at the end of any kept bucket. Without an option it only reports; `-o <file>` writes a pruned copy, `--in-place` prunes the database itself, best once a day from cron under the sampler's lock.

The change-only series still grows with every change of every counter. A busy catalogue such as the whole Nextcloud App Store, sampled every 30 minutes, fills a few hundred megabytes within months, most of it in `samples`. `gh-stats-prune` thins it to what the older data is read at anyway: one value per hour for recent rows, one per day before that.

## What it keeps

Per series it keeps the **last row of each bucket** and the series' **first row**, which marks when it was first seen.

* Because a missing row means "unchanged" (see [[Data model]]), the value at the end of every kept hour, day or week is exactly the same before and after.
* What goes is the resolution inside a bucket: an hourly chart over a range that is now daily shows each day's downloads in its last hour.

| Rows | Keep one value per |
|---|---|
| younger than `GH_STATS_PRUNE_HOURLY_DAYS` days (default 35) | UTC hour |
| older | UTC day, the last one before midnight |
| older than `GH_STATS_PRUNE_DAILY_DAYS` days, when set (default 0: never) | week, Monday to Sunday, UTC |

* The limits fall on a UTC midnight and on a Monday, so no bucket spans two tiers.
* `samples`, `repo_stats` and `runs` are thinned; `releases` and `etags` stay, since an ETag only answers 304 for the data it was stored with.

## Running it

Without an option the tool changes nothing and prints the rows of each table and how many it would keep. Try it on a copy first:

```sh
gh-stats-prune
gh-stats-prune -o /var/tmp/downloads-pruned.sqlite
```

| Option | Effect |
|---|---|
| none | changes nothing, prints the rows of each table and how many it would keep |
| `-o <file>` | writes a pruned copy and leaves the database alone; the file must not exist yet |
| `--in-place` | prunes the database itself |

Both `-o` and `--in-place` end with `VACUUM`, so the file actually shrinks.

## From cron

Like the sampler, the tool takes no lock of its own: run in place, it goes under the sampler's lock, here once a day. When it runs does not matter for the result, since a bucket that is still open keeps its newest row:

```cron
15 0 * * * root flock /run/lock/gh-release-sampler.lock -c '/usr/local/bin/gh-stats-prune --in-place 2>&1 | logger -t gh-stats-prune'
```

Without `-n`, `flock` waits for a running sampler instead of skipping the prune.
