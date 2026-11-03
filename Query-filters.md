# Query filters

> [!TIP]
> **TL;DR:** `--host`, `--owner`, `--repo` and `--tag` match exactly, with `*` as a glob, with commas as a set. `--exclude-repo` removes. `--stable`, `--prerelease` and `--major` pick releases, `--latest --published-since=<date>` keeps only active repositories.

These options belong to [`gh-stats`](Querying).

## Host, owner, repository and tag

`--host`, `--owner`, `--repo` and `--tag` each filter their own column.

* `--host` takes `github.com` or the name of a Forgejo or Gitea host, `--owner` the owner without its host.
* A plain value matches exactly.
* A `*` anywhere in the value turns that filter into a case-sensitive glob, where `*` stands for any run of characters:

```
--owner=nextcloud     exactly the owner "nextcloud", not nextcloud-releases
--owner=nextcloud*    "nextcloud" and "nextcloud-releases"
--owner=*cloud*       every owner containing "cloud"
--repo=*sync*         every repository whose name contains "sync"
--tag=v34*            every tag starting with "v34"
--host=codeberg.org   only the repositories on codeberg.org
```

### Sets

A comma-separated value is a set: each item is matched on its own, exactly or as a glob, and a row matches if any item does. One query can thus span several owners, repositories or tags:

```
--owner=nextcloud-releases,ernolf   either of the two owners
--repo=spreed,talk*                 "spreed" plus every repository starting with "talk"
```

### `--exclude-repo`

`--exclude-repo` is the negated `--repo`, with the same syntax. When both are given, `--repo` narrows first and `--exclude-repo` then removes. This is handy when a whole owner is wanted except for one or two repositories:

```
--owner=nextcloud --exclude-repo=all-in-one       every nextcloud repository except all-in-one
--exclude-repo=*-old                              drop every repository ending in "-old"
```

## Release kind

| Option | Keeps |
|---|---|
| `--stable` | releases without the pre-release flag, which the sampler stores as the host reports it |
| `--prerelease` | releases with that flag |
| `--stable=strict` | as `--stable`, and also drops every tag whose name carries a common pre-release marker (`-dev`, `-rc`, `-beta`, `-alpha`, `-nightly`, `-pre`, `-snapshot`), whatever the flag says |
| `--major=<n>` | one major version |

* The flag is only as good as the release workflow behind it: a tag like `v1.2.3-beta.1` counts as stable whenever nobody ticked "Set as a pre-release", and such tags then appear under `--stable`, usually with conspicuously low numbers.
* `--stable=strict` adds a heuristic on top of `--stable`. Plain `--stable` still trusts the flag alone.

## Active repositories only

A ranking of current totals is dominated by whatever collected the most downloads ever, which need not be what is in use today. Apps that were merged into the Nextcloud server or retired years ago can top the list on a counter that stopped moving long ago.

* `--published-since=<date>` keeps only releases published on or after `<date>` (UTC, `YYYY-MM-DD` or `YYYY-MM-DD_HH:MM`).
* Combined with `--latest`, which first reduces every repository to its newest release, it reads as "only repositories whose newest release is at least this recent", and a repository whose last release predates the cutoff drops out entirely.
* This is the query-time counterpart of `APPSTORE_SINCE_YEAR` in [[Monitoring the App Store]]. That one decides what is collected; this one filters what you look at, so a series can be cut at any date without sampling again.

## Further filters

| Option | Effect |
|---|---|
| `--latest` | only the newest release of each repository, by publication date |
| `--latest-per-major` | only the newest release of each major version of each repository |
| `--min=<n>` | drop rows below `<n>` downloads; `--min=1` hides rows with no downloads, such as releases that were never published |
| `--assets=<list>` | which assets count, as a comma-separated list of file extensions; default `zip,tar.bz2,tar.gz,tar.xz,tgz`, `all` counts every asset |

* With the default, files with other extensions, such as checksums or signatures, are not counted.
* A repository the sampler holds under two spellings that differ only in case counts once, in the spelling sampled first.
