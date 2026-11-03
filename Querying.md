# Querying

> [!TIP]
> **TL;DR:** `gh-stats <when> [options]` reads the sampler database and prints the counters. `now` gives the totals, an interval such as `7d` or `last_week` the downloads within it. Filters narrow the rows, `--by` and `--sort-by` shape them, `repo-stats` shows stars, forks and watchers.

`gh-stats` answers questions over the series the sampler collected.

* It reads the database, never writes to it.
* It needs nothing but `sqlite3` (plus `gawk` for charts).

```
gh-stats <when> [options]
```

* `<when>` says which point or which interval to look at, the options say what to include and how to present it.
* Options may come before or after `<when>`.
* `gh-stats --help` prints the complete reference.

## Pages on querying

| Page | What it covers |
|---|---|
| **[[Query filters]]** | host, owner, repository, tag, release kind, active repositories, `--latest`, `--min`, `--assets` |
| **[[Query output]]** | `--by`, `--sort-by`, `--max-patches`, `--max-minor`, `--sanitize-tags` |
| **[[Repository popularity]]** | `repo-stats`: stars, forks and watchers |
| **[[Time series and charts]]** | how the downloads were spread over time inside an interval |

## Choosing `<when>`

| `<when>` | Shows |
|---|---|
| `now` | the current cumulative counters |
| `days` | the daily course of the cumulative counters, the last sample of each day |
| `repo-stats` | the current stars, forks and watchers per repository, see [[Repository popularity]] |
| `<N>m`, `<N>h`, `<N>d`, `<N>w` | a moving interval ending now: `30m`, `1h`, `1d`, `7d`, `4w` |
| `YYYY-MM-DD` | one calendar day, 00:00 to 23:59:59 |
| `last_week` | the previous ISO week, Monday 00:00 to Sunday 23:59:59 |
| `<start> +<N>u` | from `<start>` for the given length, e.g. `2026-07-13_12:00 +12h` |
| `<start> -<N>u` | the given length up to `<start>`, e.g. `2026-07-13_12:00 -12h` |
| `<A> <B>` | between two timestamps; a ` - ` between them is ignored |

* All times are UTC.
* A timestamp is a date, optionally followed by `_HH:MM` or `_HH:MM:SS`; the underscore keeps it one shell word.
* Everything except `now`, `days` and `repo-stats` is an interval, and for an interval `gh-stats` reports the **downloads within it**, not the totals.

## What an interval value means

For an interval from `A` to `B`, the value of an asset at a point in time is its last sample at or before that point, and the result is `value(B) - value(A)`.

* A release or asset that did not exist yet at `A` counts from 0, so a release published inside the interval is included with all its downloads.
* Assets without a single download in the interval are left out rather than printed as `0`.

The [[Data model]] explains why a missing sample means "unchanged", which is what makes this work.

## Examples

```sh
# current totals per release for one owner
gh-stats now --owner=ernolf

# rank the apps by current total, leaving out those without a release since 2025
gh-stats now --owner=nextcloud-releases --latest --published-since=2025-01-01

# per repository, then the most downloaded release within each
gh-stats now --owner=nextcloud-releases --latest --sort-by=repo,downloads

# all releases, newest version first per repository, without the never-downloaded ones
gh-stats now --owner=nextcloud-releases --sort-by=owner,repo,tag:desc --min=1

# per app the two newest minor series with four patch releases each
gh-stats now --repo=mail --sort-by=repo,tag:desc --max-minor=2 --max-patches=4

# the last hour, newest releases first
gh-stats 1h --owner=ernolf --sort-by=published

# the last seven days, one row per repository
gh-stats 7d --by=repo --owner=ernolf

# one calendar day, per asset
gh-stats 2026-07-13 --by=asset --owner=ernolf

# the previous week, one row per owner
gh-stats last_week --by=owner

# twelve hours from, and twelve hours up to, a fixed point in time
gh-stats 2026-07-13_12:00 +12h --owner=ernolf
gh-stats 2026-07-13_12:00 -12h --owner=ernolf
```

How the downloads were spread over time inside an interval is the subject of [[Time series and charts]].
