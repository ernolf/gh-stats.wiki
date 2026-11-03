# Time series and charts

> [!TIP]
> **TL;DR:** `--table` and `--plot` split an interval into buckets and show the downloads of each, as a table or as a bar chart in the terminal. `--by` gives one coloured bar per group, `--log` shows peaks and quiet hours in one view. Results are cached for 15 minutes; `--no-cache` skips that.

An interval query on the [[Querying]] page answers how many downloads there were. `--table` and `--plot` answer when: they split the interval into buckets and show the downloads of each.

## `--table` and `--plot`

```
--table[=<G>]   the series as numbers
--plot[=<G>]    the same series as a column chart
```

`G` is the bucket width, `1h` if left out: `--plot=3h`, `--table=30m`. Each bucket holds the **downloads per hour** within it, a rate, so buckets of different widths stay comparable.

Both work on any interval, `3d`, `12h`, a `<start> +<N>u` window or two explicit timestamps, but not on `now` or `days`. Choose `G` so the number of buckets fits the terminal: three days at `3h` are 24 columns, at `1h` they are 72.

All filters apply as usual. Without `--by`, the whole selection is summed into **one curve**. For `--table` that is the only mode, since a table is one column of numbers, and `--by` is ignored there. To compare two repositories in a table, run one query each:

```sh
gh-stats --table=1h 3d --repo=twofactor_oath
gh-stats --table=1h 3d --repo=files_sharing_raw
```

> [!NOTE]
> **The first sample of an asset is a baseline, not a bucket value.** A bucket shows the change between two observations, and the first sample ever written for an asset has nothing before it. It holds the entire count from before sampling began, so it serves only as the reference for the following changes and is never drawn. Otherwise a range reaching back to the moment an owner was first sampled would put its whole back catalogue into one bucket and flatten every real day next to it. This applies to `--table` and `--plot`; the plain interval query still reports `value(B) - value(A)`.

## One coloured bar per group: `--plot --by`

With `--by=<dim>` (`tag`, `major`, `asset`, `owner` or `repo`), `--plot` splits each bucket into one thin bar per group, drawn side by side. A bucket in which several releases were downloaded then shows several bars next to each other:

```sh
gh-stats --plot=3h --by=tag 3d --repo=twofactor_oath
```

Every group gets a colour of its own, explained in a legend below the chart, and the groups are ordered by their total activity in the range. The colours are ANSI escape codes and need a real terminal; copied into a text file they are lost.

Mind the width: every bucket now holds one bar per group plus a gap, so the chart grows with the number of groups. Six tags over 24 buckets already need about 160 columns. Narrow the selection (`--tag=`, `--major=`, `--latest`) or widen `G` to keep it on screen.

One bar per major version of the Nextcloud server, v30 to v34:

```sh
gh-stats --plot=3h --by=major --owner=nextcloud-releases --repo=server 3d
```

![gh-stats --plot --by=major: one coloured bar per major version](https://global-social.net/raw/gh-stats/screenshots/by-major-server.png)

The two assets of a single release side by side:

```sh
gh-stats --plot=3h --by=asset --owner=nextcloud-releases --repo=server --tag=v34.0.2 3d
```

![gh-stats --plot --by=asset: the two assets of one release](https://global-social.net/raw/gh-stats/screenshots/by-asset-server.png)

## Peaks and quiet hours in one view: `--log`

Downloads come in bursts. A new release brings a short peak while clients pick up the update, and quiet hours sit near zero. On a linear axis the tallest bucket sets the scale and squashes all others into a single row of cells. `--log` draws the y-axis on a `log(1+x)` scale, so high peaks and low troughs stay readable side by side:

```sh
gh-stats --plot=3h --log 3d --repo=twofactor_oath
```

```
ernolf/twofactor_oath   [dl/h]   2026-07-25 17:05 .. 2026-07-28 14:05   log
 81 | █
    | █
    | █
    | █
 26 | █
    | █
    | █
    | █
8.0 | █
    | █
    | █
    | █           █    █  █
2.0 | █     █     █ ██ █  █
    | █ █   █  █  █ ████  █
0.3 | █ █ █ ████  █ █████ ██
    +------------------------
     25 26      27      28
     (day of month, UTC)
```

The tall bucket is one busy window, 81 downloads per hour or 241 in those three hours. On the log axis the quieter buckets next to it remain visible instead of collapsing onto the baseline.

> [!NOTE]
> In a terminal the bars are drawn with partial blocks (`▁▂▃▄▅▆▇█`) for a finer vertical resolution. The chart above uses full blocks only, because the font GitHub uses for code renders the partial blocks at varying widths, which breaks the columns. The terminal output is not affected.

A single burst like this also explains why a plain interval query (`gh-stats 3d --repo=<app>`) can show more than the day-to-day activity suggests. There the burst is spread over the release rows, with no way to place it in time; the series isolates it as one tall bucket.

`--log` combines with `--by`. The two assets from above on a log axis, where the small `.tar.bz2` share stays readable next to the dominant `.zip`:

```sh
gh-stats --plot=3h --log --by=asset --owner=nextcloud-releases --repo=server --tag=v34.0.2 3d
```

![gh-stats --plot --log --by=asset: two assets on a logarithmic y-axis](https://global-social.net/raw/gh-stats/screenshots/by-asset-server-log.png)

The difference is clearest side by side: one owner's apps, one bar per repository, with `--log` at the top and the linear axis below.

```sh
gh-stats --plot=4h --log --by=repo --owner=ernolf 3d
gh-stats --plot=4h --by=repo --owner=ernolf 3d
```

![gh-stats --plot --by=repo: log scale on top, linear below](https://global-social.net/raw/gh-stats/screenshots/by-repo-apps.png)

## Chart height

A chart is 16 rows high. `GH_STATS_PLOT_HEIGHT` changes that, for one call or permanently in [`gh-stats.env`](Configuration#the-site-config-etcgh-statsgh-statsenv):

```sh
GH_STATS_PLOT_HEIGHT=24 gh-stats --plot 2d --repo=twofactor_oath
```

## Snapshot and result cache

A series walks every bucket of the grid, so a fine granularity over a long range is real work. Two measures keep that work off the live database and make a repeated call cheap:

* **Snapshot.** Before computing, `gh-stats` takes a consistent copy of the database with SQLite's online `.backup`, which is safe while the sampler writes, and reads only that copy. The long query therefore never holds a lock the sampler is waiting for.
* **Result cache.** The finished output is kept for `GH_STATS_CACHE_TTL` seconds, by default 900, keyed by the exact arguments and the chart height. An identical call within that time returns at once, which helps when a chart came out too wide and is called again after widening the terminal.

Both live in `${TMPDIR:-/tmp}/gh-stats-cache-<uid>/` and are cleaned up by later runs.

> [!TIP]
> A relative range like `3d` is frozen for the lifetime of the cache entry: the same call ten minutes later still returns the old window. `--no-cache` computes afresh.
