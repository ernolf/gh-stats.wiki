# Web interface

The site at [ernolf.github.io/gh-stats](https://ernolf.github.io/gh-stats/) shows the series the [sampler workflow](Scheduling#running-on-github-actions) collects. It is static and has no server side: the browser loads one SQLite database and answers every view with a query against it, through [sql.js](https://github.com/sql-js/sql.js), SQLite compiled to WebAssembly.

## The start page

One row per repository, for its **newest release**: the highest version that is neither flagged as a pre-release on GitHub nor named like one (`-dev`, `-rc`, `-beta`, `-alpha`, `-nightly`, `-pre`, `-snapshot`, as `gh-stats --stable=strict` decides). The columns are its downloads in total and in the last day, 7 days and 30 days. A period stays empty when the release is younger than it, or when the repository was not sampled yet at its start, since the whole total would otherwise count as new.

Downloads are the summed counters of the assets `gh-stats` counts by default: `zip`, `tar.bz2`, `tar.gz`, `tar.xz` and `tgz`.

The columns sort on a click, and the filter narrows the rows by app name, owner or repository. **Compare with** adds a row below for any other release of the same repository, with the same figures computed in the browser. No fixed rule picks the release worth comparing to: sometimes it is the previous one, sometimes the newest release of an older stable line, and sometimes the previous release says nothing because the newest replaced it after a few hours.

## How the site is built

The workflow `.github/workflows/site.yml` builds the site and deploys it to GitHub Pages. The sampler workflow dispatches it after every upload of its database; **Run workflow** starts it by hand. A build

1. downloads the sampler database from the release `sampler-db` and the App Store catalogue from the release `catalogue`,
2. builds the site database with `gh-stats-site-db` (see below),
3. adds sql.js from its npm tarball, pinned to one version and checked against the integrity hash the npm registry lists for it, so visitors load nothing from a third-party host,
4. deploys the pages under `site/` together with the database as a Pages artifact.

Nothing of it is committed, so the git history does not grow with every build.

The database lies under `db/<run id>/` and `config.json` points to it. Pages lets a browser cache every file for 10 minutes; with a fixed name, a cached file of one build could meet a file of the next.

To deploy the site in a fork, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**.

## Why the database is loaded whole

Pages compresses every file with gzip when the browser accepts it, binary files included, and then counts a byte range in compressed bytes. A request for a part of the database would therefore return part of a gzip stream instead of database pages. Fetched whole, the file arrives compressed and the browser decompresses it on the fly; a database of 130 MB transfers as roughly a sixth of that. The progress bar counts the decompressed bytes against the size `config.json` announces.

## `gh-stats-site-db`

```sh
gh-stats-site-db -o <file>
```

Writes the database the site serves to `<file>`, which must not exist yet. It reads the sampler database (`GH_STATS_DB`) and the App Store catalogue (`APPSTORE_CACHE`) and changes neither. The copy is written without a journal and vacuumed, drops the table `etags`, which only the sampler needs, and adds what the browser cannot derive cheaply:

| Table or column | Holds |
|---|---|
| `apps` | app id, name, owner and repository of every App Store app whose releases are downloaded from GitHub |
| `releases.vkey` | the version sort key of `gh-stats`: the version from the first digit of the tag, without a suffix, its first four components zero-padded |
| `releases.pre_tag` | 1 when the tag is named like a pre-release |
| `summary` | one row per repository with its newest release and the figures of the start page: `total`, `d1`, `d7`, `d30` |

The figures in `summary` refer to the last sampler run of the database, `max(ts)` of `runs`. The [[Data model]] describes the tables the copy keeps from the sampler.
