# Data model

Everything the sampler collects lives in one SQLite file, by default `/var/lib/gh-stats/downloads.sqlite`. The sampler creates the tables on its first run and, apart from `etags`, only ever adds rows; only [`gh-stats-prune`](#thinning-the-database) removes any. All timestamps are Unix epoch seconds, UTC.

## Tables

```sql
samples(ts, owner, repo, tag, asset, downloads)       -- change-only download counters
releases(owner, repo, tag, published, prerelease, major)
runs(ts)                                              -- one row per sampler run
repo_stats(ts, owner, repo, stars, forks, watchers)   -- change-only repository popularity
etags(path, etag, next)                               -- the last answer per API request
```

| Table | One row per | Written |
|---|---|---|
| `samples` | asset and change | when an asset's `download_count` differs from its last stored value |
| `releases` | release | once, the first time the release is seen |
| `runs` | sampler run | on every run, whether anything changed or not; a run skipped for lack of budget leaves none |
| `repo_stats` | repository and change | when stars, forks or watchers differ from the last stored values |
| `etags` | API request | replaced whenever a request gets a full answer |

`etags` is bookkeeping, not data. Per request path it keeps the ETag of the last full answer and whether that answer linked a next page. The next run sends the ETag along, and an answer of `304 Not Modified`, which carries neither body nor page links, takes the page flag from here. The table is written in the same transaction as the samples, so a run that does not commit asks again. Emptying it makes the next run cost as much as a first one, nothing else.

## The change-only series

A download counter of an old release may not move for weeks. Storing it on every run would fill the database with copies of the same number, so the sampler writes a row to `samples` **only when the value changed**. Every run, on the other hand, is recorded in `runs`.

Together this means: a missing sample between two runs stands for **"unchanged"**, not for "not looked at". The value of an asset at any point in time is its last sample at or before that point. This is how `gh-stats` reads the series, and it is why the sampling rate barely affects the size of the database.

The interval values in [[Querying]] follow directly: the downloads between `A` and `B` are `value(B) - value(A)`, where an asset that did not exist at `A` starts from 0.

> [!WARNING]
> "Unchanged" is only true if the sampler actually got an answer. When a request fails, for example because the [API budget](Scheduling#the-api-budget) is exhausted, the run is still recorded but the repository has no new sample, and it reads as unchanged for that time. The sampler lists such requests at the end of the run and exits 1. The counter is cumulative, so the next successful sample catches up and the total stays right, but those downloads appear later in the series than they happened.

## Thinning the database

The change-only series still grows with every change of every counter. A busy catalogue such as the whole Nextcloud App Store, sampled every 30 minutes, fills a few hundred megabytes within months, most of it in `samples`. `gh-stats-prune` thins it to what the older data is read at anyway: one value per hour for recent rows, one per day before that.

Per series it keeps the **last row of each bucket** and the series' **first row**, which marks when it was first seen. Because a missing row means "unchanged", the value at the end of every kept hour, day or week is exactly the same before and after. What goes is the resolution inside a bucket: an hourly chart over a range that is now daily shows each day's downloads in its last hour.

| Rows | Keep one value per |
|---|---|
| younger than `GH_STATS_PRUNE_HOURLY_DAYS` days (default 35) | UTC hour |
| older | UTC day, the last one before midnight |
| older than `GH_STATS_PRUNE_DAILY_DAYS` days, when set (default 0: never) | week, Monday to Sunday, UTC |

The limits fall on a UTC midnight and on a Monday, so no bucket spans two tiers. `samples`, `repo_stats` and `runs` are thinned; `releases` and `etags` stay, since an ETag only answers 304 for the data it was stored with.

Without an option the tool changes nothing and prints the rows of each table and how many it would keep. Try it on a copy first:

```sh
gh-stats-prune
gh-stats-prune -o /var/tmp/downloads-pruned.sqlite
```

`-o` writes a pruned copy and leaves the database alone; the file must not exist yet. `--in-place` prunes the database itself. Both end with `VACUUM`, so the file actually shrinks. Like the sampler, the tool takes no lock of its own: run in place, it goes under the sampler's lock, here once a day. When it runs does not matter for the result, since a bucket that is still open keeps its newest row:

```cron
15 0 * * * root flock /run/lock/gh-release-sampler.lock -c '/usr/local/bin/gh-stats-prune --in-place 2>&1 | logger -t gh-stats-prune'
```

Without `-n`, `flock` waits for a running sampler instead of skipping the prune.

## Releases and tags

`releases` holds what describes a release rather than its counter: the publication time, GitHub's pre-release flag and the major version. It is written the first time a release is seen and not updated afterwards.

* **`tag`** is the release's git tag. A release published without a tag gets a synthetic `untagged-<sha>` name from GitHub; in that case the sampler stores the release **title** instead. A maintainer who named the release `v1.3.1` but never pushed the tag thus still lands under `v1.3.1`, and the version and its sort order are kept.
* **`major`** is the leading number of the tag, after an optional `v` or `V`. A tag that does not start with a number has no major.
* **`prerelease`** is `1` when the release was marked as a pre-release on GitHub. How reliable that flag is, and how `--stable=strict` compensates, is explained in [[Querying]].

## Repository popularity

`repo_stats` is a series of its own, independent of releases. On every run the sampler reads each repository once more and stores **stars**, **forks** and **watchers**. Like `samples` it is change-only: a row is written when at least one of the three changed, and each row holds all three, so the values at any time are those of the last row at or before it. `gh-stats repo-stats` shows the current ones.

`watchers` is GitHub's `subscribers_count`, the real number of people watching the repository. The API's field named `watchers_count` is a legacy alias of the star count and is not stored.

Repository traffic (clones and page views) is not collected. GitHub only reveals it to accounts with push access, so it is unavailable for other people's repositories.

## What `download_count` measures

GitHub's `download_count` is a cumulative counter that any download increments: real installations, CI pipelines, mirrors, security and integrity scanners, and services that walk a catalogue and fetch every release asset. It is not a count of human installs. gh-stats records the numbers as GitHub reports them and does not guess at the intent behind a download.

## Running your own SQL

The database runs in SQLite's WAL mode. `gh-stats` reads it safely while the sampler writes: the heavy `--table` and `--plot` modes work on a snapshot, the light modes read the live file, which WAL allows alongside a writer.

For queries of your own, take a consistent copy with SQLite's online backup and query the copy:

```sh
sqlite3 /var/lib/gh-stats/downloads.sqlite ".backup /var/tmp/gh-stats-copy.sqlite"
sqlite3 /var/tmp/gh-stats-copy.sqlite "SELECT owner, repo, count(*) FROM samples GROUP BY owner, repo"
```

> [!CAUTION]
> Do not `cp` the database file: copying a WAL database while it is being written can produce a torn copy. Do not open the original read-only either: in WAL mode the reader has to create the `-wal` and `-shm` side files, which can fail while the sampler writes.
