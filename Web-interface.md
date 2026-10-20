# Web interface

The site at [ernolf.github.io/gh-stats](https://ernolf.github.io/gh-stats/) shows the series the [sampler workflow](Scheduling#running-on-github-actions) collects. It is static and has no server side: the browser loads one SQLite database and answers every view with a query against it, through [sql.js](https://github.com/sql-js/sql.js), SQLite compiled to WebAssembly.

## The start page

One row per **project**: the repositories that publish one app or one piece of software. Two repositories belong to one project when the App Store catalogue lists both for the same app, or when they share a name and their owners are listed together for one app elsewhere in the catalogue, which also covers projects that are no App Store app. The row names the apps of the project and links all of its repositories, and the figures of a release add up the assets of all of them.

A project has one **release line** per major.minor version. The row shows the newest line, and **older lines** folds out the others below it. Each line shows its newest release: the highest version that is neither flagged as a pre-release on GitHub nor named like one (`-dev`, `-rc`, `-beta`, `-alpha`, `-nightly`, `-pre`, `-snapshot`, as `gh-stats --stable=strict` decides). Within a line, a release with counted assets goes before a newer one without, and a line without any counted assets is left out unless no line of its project has any. **Nextcloud** gives the Nextcloud versions the catalogue lists for that release; it stays empty for a release the catalogue does not know.

The columns are the downloads in total and in the last day, 7 days and 30 days. A period stays empty when the release is younger than it, or when a repository with assets of the release was not sampled yet at its start, since the whole total would otherwise count as new.

Downloads are the summed counters of the assets `gh-stats` counts by default: `zip`, `tar.bz2`, `tar.gz`, `tar.xz` and `tgz`.

The columns sort the projects on a click, each with its lines, and the filter narrows them by app name, owner or repository. **Compare with** adds a row below a line for any other release of the same project, with the same figures computed in the browser; the drop-down groups the releases by line, the row's own line first. No fixed rule picks the release worth comparing to: sometimes it is the previous one, sometimes the newest release of an older line, and sometimes the previous release says nothing because the newest replaced it after a few hours.

**Checks** gives the number of warnings [`gh-nc-appsdiag`](App-diagnostics) found in the release the row shows, a tick when it found none, and stays empty for a release that was not measured. A version measured more than once counts with its newest run. Besides the warnings of the analysers, three things count as a warning, so a release never looks clean only because an analyser did not get to run: a run that did not complete, a target that failed without leaving a result, and a REUSE lint that found the checkout not compliant.

A click on the count opens a row below with one block per measured app, so a repository with [several apps](App-diagnostics#apps-below-the-repository-root) shows each of them:

* the warnings in full, grouped by the analyser that found them, the analysers with warnings first,
* the `ok` and `info` findings of each analyser as counts, which fold out on a click; a skipped result is an `info` finding with the reason it was skipped,
* the counts of the [release comparison](App-diagnostics#the-release-comparison) by kind and class, and whether the tarball is signed,
* a link to the run directory, which holds every [result](App-diagnostics#results) of the run.

## How the site is built

The workflow `.github/workflows/site.yml` builds the site and deploys it to GitHub Pages. The sampler workflow dispatches it after every upload of its database; **Run workflow** starts it by hand. A new measurement shows on the site with the next build. A build

1. downloads the sampler database from the release `sampler-db` and the App Store catalogue from the release `catalogue`, and checks out the JSON results of the measurements from the branch `data`, without `reuse.json`, which lists every file of a checkout and is by far the largest,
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
gh-stats-site-db -o <file> [-r <dir>]
```

Writes the database the site serves to `<file>`, which must not exist yet. It reads the sampler database (`GH_STATS_DB`), the App Store catalogue (`APPSTORE_CACHE`) and, with `-r`, the run directories below `<dir>`, the directory `apps/` of a checkout of the branch `data`, and changes none of them. Without `-r` the three measurement tables stay empty. The copy is written without a journal and vacuumed, drops the table `etags`, which only the sampler needs, keeps only the spelling sampled first of a repository the sampler lists in two spellings, as GitHub does not tell them apart, and adds what the browser cannot derive cheaply:

| Table or column | Holds |
|---|---|
| `apps` | app id, name, owner and repository of every App Store app whose releases are downloaded from GitHub |
| `platforms` | the Nextcloud version range the catalogue lists for every release it downloads from GitHub |
| `releases.vkey` | the version sort key of `gh-stats`: the version from the first digit of the tag, without a suffix, its first four components zero-padded |
| `releases.pre_tag` | 1 when the tag is named like a pre-release |
| `projects` | the project every repository belongs to and when its sampling began |
| `summary` | one row per project and release line with its newest release, its Nextcloud range and the figures of the start page: `total`, `d1`, `d7`, `d30` |
| `measurements` | the newest run of every measured app version, from its `summary.json`: run directory, owner, repository, subdirectory, app id, version, tag, status and reason, the tarball, whether it is signed, and the counts of the release comparison |
| `targets` | the make targets of each run with exit code, why a result was skipped, and whether the target left a JSON result |
| `findings` | the findings of the analysers of each run with level, id and text, and one finding of its own for an incomplete run, a failed target, a skipped result and the REUSE lint |

The figures in `summary` refer to the last sampler run of the database, `max(ts)` of `runs`. The [[Data model]] describes the tables the copy keeps from the sampler.
