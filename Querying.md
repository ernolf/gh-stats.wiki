# Querying

`gh-stats` answers questions over the series the sampler collected. It reads the database, never writes to it, and needs nothing but `sqlite3` (plus `gawk` for charts).

```
gh-stats <when> [options]
```

`<when>` says which point or which interval to look at, the options say what to include and how to present it. Options may come before or after `<when>`. `gh-stats --help` prints the complete reference.

## Choosing `<when>`

| `<when>` | Shows |
|---|---|
| `now` | the current cumulative counters |
| `days` | the daily course of the cumulative counters, the last sample of each day |
| `repo-stats` | the current stars, forks and watchers per repository, see [below](#repository-popularity-repo-stats) |
| `<N>m`, `<N>h`, `<N>d`, `<N>w` | a moving interval ending now: `30m`, `1h`, `1d`, `7d`, `4w` |
| `YYYY-MM-DD` | one calendar day, 00:00 to 23:59:59 |
| `last_week` | the previous ISO week, Monday 00:00 to Sunday 23:59:59 |
| `<start> +<N>u` | from `<start>` for the given length, e.g. `2026-07-13_12:00 +12h` |
| `<start> -<N>u` | the given length up to `<start>`, e.g. `2026-07-13_12:00 -12h` |
| `<A> <B>` | between two timestamps; a ` - ` between them is ignored |

All times are UTC. A timestamp is a date, optionally followed by `_HH:MM` or `_HH:MM:SS`; the underscore keeps it one shell word.

Everything except `now`, `days` and `repo-stats` is an interval, and for an interval `gh-stats` reports the **downloads within it**, not the totals.

## What an interval value means

For an interval from `A` to `B`, the value of an asset at a point in time is its last sample at or before that point, and the result is `value(B) - value(A)`. A release or asset that did not exist yet at `A` counts from 0, so a release published inside the interval is included with all its downloads. Assets without a single download in the interval are left out rather than printed as `0`.

The [[Data model]] explains why a missing sample means "unchanged", which is what makes this work.

## Filtering

### Host, owner, repository and tag

`--host`, `--owner`, `--repo` and `--tag` each filter their own column. `--host` takes `github.com` or the name of a Forgejo or Gitea host, `--owner` the owner without its host. A plain value matches exactly. A `*` anywhere in the value turns that filter into a case-sensitive glob, where `*` stands for any run of characters:

```
--owner=nextcloud     exactly the owner "nextcloud", not nextcloud-releases
--owner=nextcloud*    "nextcloud" and "nextcloud-releases"
--owner=*cloud*       every owner containing "cloud"
--repo=*sync*         every repository whose name contains "sync"
--tag=v34*            every tag starting with "v34"
--host=codeberg.org   only the repositories on codeberg.org
```

A comma-separated value is a set: each item is matched on its own, exactly or as a glob, and a row matches if any item does. One query can thus span several owners, repositories or tags:

```
--owner=nextcloud-releases,ernolf   either of the two owners
--repo=spreed,talk*                 "spreed" plus every repository starting with "talk"
```

`--exclude-repo` is the negated `--repo`, with the same syntax. When both are given, `--repo` narrows first and `--exclude-repo` then removes. This is handy when a whole owner is wanted except for one or two repositories:

```
--owner=nextcloud --exclude-repo=all-in-one       every nextcloud repository except all-in-one
--exclude-repo=*-old                              drop every repository ending in "-old"
```

### Release kind

`--stable` and `--prerelease` filter on the pre-release flag of the release, which the sampler stores as the host reports it. That flag is only as good as the release workflow behind it: a tag like `v1.2.3-beta.1` counts as stable whenever nobody ticked "Set as a pre-release", and such tags then appear under `--stable`, usually with conspicuously low numbers.

`--stable=strict` adds a heuristic on top of `--stable`: it also drops every tag whose name carries a common pre-release marker (`-dev`, `-rc`, `-beta`, `-alpha`, `-nightly`, `-pre`, `-snapshot`), whatever the flag says. Plain `--stable` still trusts the flag alone.

`--major=<n>` keeps one major version.

### Active repositories only

A ranking of current totals is dominated by whatever collected the most downloads ever, which need not be what is in use today. Apps that were merged into the Nextcloud server or retired years ago can top the list on a counter that stopped moving long ago.

`--published-since=<date>` keeps only releases published on or after `<date>` (UTC, `YYYY-MM-DD` or `YYYY-MM-DD_HH:MM`). Combined with `--latest`, which first reduces every repository to its newest release, it reads as "only repositories whose newest release is at least this recent", and a repository whose last release predates the cutoff drops out entirely.

This is the query-time counterpart of `APPSTORE_SINCE_YEAR` in [[Monitoring the App Store]]. That one decides what is collected; this one filters what you look at, so a series can be cut at any date without sampling again.

### Further filters

| Option | Effect |
|---|---|
| `--latest` | only the newest release of each repository, by publication date |
| `--latest-per-major` | only the newest release of each major version of each repository |
| `--min=<n>` | drop rows below `<n>` downloads; `--min=1` hides rows with no downloads, such as releases that were never published |
| `--assets=<list>` | which assets count, as a comma-separated list of file extensions; default `zip,tar.bz2,tar.gz,tar.xz,tgz`, `all` counts every asset |

With the default, files with other extensions, such as checksums or signatures, are not counted.

A repository the sampler holds under two spellings that differ only in case counts once, in the spelling sampled first.

## Shaping the output

### Grouping: `--by`

By default every row is one release, with the counted assets summed up. The `owner` column shows `host/owner` for a repository on a Forgejo or Gitea host, so the hosts stay apart. `--by` picks another level:

| `--by=` | One row per |
|---|---|
| `asset` | release asset |
| `tag` | release, the same as the default |
| `major` | major version of a repository |
| `repo` | repository |
| `owner` | owner |

### Sorting: `--sort-by`

```
--sort-by=<column>[:asc|desc][,<column>[:asc|desc]]...
```

The leftmost column is the primary key. The columns are `owner`, `repo`, `tag`, `published`, `major`, `asset` and `downloads`, as far as they exist at the chosen `--by` level: `published` only at release and asset level, `tag` not with `--by=owner`, `repo` or `major`. Without a direction, `downloads` and `published` sort descending and every other column ascending. Without `--sort-by` the order is `downloads:desc`, and unless `downloads` is one of the keys it is added as the last one, so equal rows keep a stable order.

`tag` sorts by version, not as text: `v10` comes after `v9`, and any text in front of the version (`helm-chart-13.2.1`) is ignored. `owner`, `repo` and `asset` sort without regard to case.

### Thinning the version tree

An app maintained for several Nextcloud versions at once produces dozens of tags, most of them old patch releases. Two options prune that tree without hiding which branches exist:

* `--max-patches=<n>` keeps the `<n>` newest patch releases of each minor series. At `4`, the `v5.10.x` line shows `.10`, `.9`, `.8`, `.7` and stops.
* `--max-minor=<n>` keeps the `<n>` newest minor series of each major version. At `2`, `v5.10.x` and `v5.9.x` remain and `v5.8.x` drops out.

Together they give a compact overview: the newest minor branches, each with its newest patches. "Newest" is by version, not by date, so a late backport does not push an old series to the top. Both work only where there are releases to thin, that is at the default level and with `--by=tag` or `--by=asset`; with `--by=owner`, `repo` or `major` they are rejected.

### Shorter tags: `--sanitize-tags`

Some maintainers put a word in front of the version in their tag: `atrium-secureshare-v0.0.2`, `nc-v0.3.30`, `nextcloud-9.2.5`, `Release-4.4.0`. Sorting copes with that, but the `tag` column gets wide. `--sanitize-tags` shortens the displayed tag:

* `PREFIX-v<version>` becomes `v<version>` for any prefix, since the `v` marks where the version starts: `nc-v0.3.30` becomes `v0.3.30`.
* `PREFIX-<version>` becomes `<version>` only when the prefix is the owner or the repository name, ignoring case, or a known word (currently `Release`): `nextcloud-9.2.5` in an owner `nextcloud` becomes `9.2.5`.

Anything else stays as it is. `helm-chart-13.3.1` in `nextcloud/all-in-one` is neither a `v` form, nor the owner or repository, nor a known word, so it is unchanged.

Only the display changes. Sorting, grouping and `--tag=` always work on the full tag, so to match `--tag=atrium-secureshare-v0.0.2`, simply leave the option out and the full tag is shown again.

## Repository popularity: `repo-stats`

`repo-stats` is a mode of its own. It ignores releases and prints the current stars, forks and watchers of each repository, from the most recent values the sampler recorded:

```
owner   repo                     stars  forks  watchers
------  -----------------------  -----  -----  --------
ernolf  NcDavTray                16     0      1
ernolf  files_sharing_raw        9      0      1
ernolf  twofactor_oath           4      1      0
ernolf  admin_audit_http_client  1      0      0
```

Only the repository filters apply here: `--host`, `--owner`, `--repo` and `--exclude-repo`, matched as described above. `--sort-by` takes `stars`, `forks`, `watchers`, `owner` and `repo`. The three numbers sort descending by default, so the most popular come first. Without `--sort-by` the order is `stars:desc`. All release options are ignored in this mode.

```sh
# every repository, most stars first
gh-stats repo-stats

# one owner's repositories, ranked by forks
gh-stats repo-stats --owner=nextcloud-releases --sort-by=forks

# by watchers, then by name, without one noisy repository
gh-stats repo-stats --sort-by=watchers,repo --exclude-repo=all-in-one
```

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
