# Site build

> [!TIP]
> **TL;DR:** the [[Site workflow]] downloads the sampler database and the catalogue files, builds the site database with `gh-stats-site-db` and deploys it to GitHub Pages. Nothing is committed. The database is loaded whole, the findings of each run and the download samples of each project lie beside it as JSON.

## How the site is built

The workflow `.github/workflows/gh-stats-site.yml` builds the site and deploys it to GitHub Pages. The sampler workflow dispatches it after every upload of its database; **Run workflow** starts it by hand. A new measurement shows on the site with the next build. A build

1. downloads
   * the sampler database and `tools.json` from the release `sampler-db`,
   * the App Store catalogue, the shipped and the unlisted apps and the sources of the releases that are no release asset from the release `catalogue`,
   * the apps with an overdue security finding from the release `security`,
   * and checks out the JSON results of the measurements and `tools.json` from the branch `data`, without `reuse.json`, which lists every file of a checkout and is by far the largest, except that of the runs of `nextcloud/server`, from which the apps of its tree take their REUSE result,
2. builds the site database with `gh-stats-site-db` (see below),
3. adds the libraries the pages use, sql.js, uPlot, marked and DOMPurify, each from its npm tarball, pinned to one version and checked against the integrity hash the npm registry lists for it, so visitors load nothing from a third-party host,
4. deploys the pages under `site/` together with the database as a Pages artifact, in up to three tries (see [Site workflow](Site-workflow#retries-of-the-deployment)),
5. checks that GitHub Pages serves this build (see [Site workflow](Site-workflow#check-of-the-deployment)).

Nothing of it is committed, so the git history does not grow with every build.

To deploy the site in a fork, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**.

### Paths and `config.json`

* The database lies under `db/<run id>/`, with the findings of each measurement, the runs of its `runtime-audit` and `install-test` and the samples of each project beside it, and `config.json` points to it.
* Pages lets a browser cache every file for 10 minutes; with a fixed name, a cached file of one build could meet a file of the next.

### Built with

`config.json` also names the versions shown under **Built with** at the foot of the page:

* those of the four libraries from `site/package-lock.json`;
* those of the tools the sampler ran with from `tools.json` in the release `sampler-db`;
* those of Podman and ncmake from `tools.json` on the branch `data`. ncmake runs from its main branch, so its commit stands in for a version;
* the SQLite version is the one sql.js reports.

Every component is a badge in its brand colour, with its logo where it has one; the logos are served with the site, so the page loads no badge from a third-party service.

### Updates of the libraries

Dependabot opens one pull request per library. A workflow of each, `site-deps-<library>.yml`, tests the new version, since the required checks never run a library:

| Library | What the test checks |
| --- | --- |
| sql.js | the WASM loads, a table takes and gives back rows, a database opens from its bytes |
| uPlot | the script and the stylesheet the site ships exist, the script exposes `uPlot` |
| marked | a fixed piece of Markdown renders to the same HTML |
| DOMPurify | with the configuration of the site, known XSS probes come back without script, event handler or `javascript:` URL |

* A patch or minor update that passes gets auto-merge, which still waits for the required checks.
* A major update, a failed test and an update of `jsdom`, which the tests run on, wait for a merge by hand.
* Patch and minor updates of the actions group merge on their own too (`actions-deps.yml`); the workflow updater then brings them to `.github/workflows/`.

## Why the database is loaded whole

* Pages compresses every file with gzip when the browser accepts it, binary files included, and then counts a byte range in compressed bytes.
* A request for a part of the database would therefore return part of a gzip stream instead of database pages.
* Fetched whole, the file arrives compressed and the browser decompresses it on the fly; a database of 130 MB transfers as roughly a sixth of that.
* The progress bar counts the decompressed bytes against the size `config.json` announces.

### The findings beside it

* The findings of the measurements are most of what the analysers write, while only an opened measurement needs them.
* They are therefore not in the database: each measurement has them in a JSON file of its own beside it, `findings/<run dir>.json.gz`, which the page fetches when the row of the measurement opens.
* The counts of the overview are columns of `measurements`.

### The runs of runtime-audit and install-test beside it

* The [endpoint table](App-page#endpoint-table) and the tables of the [findings of a version](Checks-and-findings#the-findings-of-a-version) show every route, command, job and step of these two runs, which the findings only count.
* A measurement with either result has them in `tables/<run dir>.json.gz`, which the page fetches with its findings when `run_tables` names the measurement.
* The setup checks and background jobs of the whole server, most of a `runtime-audit` result, are left out.
* The section of `php-audit` gets a table of the endpoints the source declares, from `endpointList` of its public result: verb, path, kind, controller, OpenAPI scope and the place that declares it, without access (see [[Security findings]]).

### The samples beside it

* The download samples are the other large part of the sampler database, while only the charts and **Compare with** read them.
* They are therefore not in the database either: each project has them in a JSON file of its own beside it, `samples/<project>.json.gz`, which the page fetches the first time a chart or a comparison needs the project.
* The page writes them into the table `samples`, which the database brings empty, so the charts and the comparison query it as before.
* The figures of the start page are columns of `summary`.

### The files beside it are compressed

* As JSON, the findings and the runs took the site past 1.25 GB, and Pages left such a build unserved while its deployment reported success.
* `gh-stats-site-db` therefore writes the findings, the runs and the samples gzip-compressed, at about a tenth of the size.
* Pages serves a `.gz` file as `application/gzip` without a `Content-Encoding`, and the page inflates it with `DecompressionStream`.

## `gh-stats-site-db`

```sh
gh-stats-site-db -o <file> [-r <dir> [-u <file>]]
```

Writes the database the site serves to `<file>`, the findings of each measurement to `findings/<run dir>.json.gz`, the runs of its `runtime-audit` and `install-test` and the endpoints of `php-audit` to `tables/<run dir>.json.gz` and the samples of each project to `samples/<project>.json.gz` beside it, none of which may exist yet.

### What it reads

It changes none of these:

| Input | Variable | When |
|---|---|---|
| the sampler database | `GH_STATS_DB` | always |
| the App Store catalogue | `APPSTORE_CACHE` | always |
| the names of its categories | `APPSTORE_CATEGORIES_CACHE` | when there is a `categories.json` |
| the shipped apps | `SHIPPED_CACHE`, by default beside `APPSTORE_CACHE` | when there is a `shipped.json` of [`gh-nc-shipped`](Shipped-apps-list) |
| the apps outside both | `UNLISTED_CACHE`, likewise beside it | when there is an `unlisted.json` of [`gh-nc-unlisted`](Unlisted-apps-list) |
| the repositories and tags of the releases that are no release asset, and the repositories the apps are developed in | `SOURCES_CACHE`, likewise beside it | when there is a `sources.json` of [`gh-nc-sources`](Release-sources) |
| the apps with an overdue security finding | `SECURITY_OVERDUE_CACHE`, likewise beside it | when there is a `security-overdue.json` of [`gh-stats-security`](Security-findings#the-public-part---overdue) |
| the run directories below `<dir>`, the directory `apps/` of a checkout of the branch `data` | `-r` | with `-r`; without it the four measurement tables stay empty |
| the head of each tool section on the site, `site/tool-heads.json` beside it in the checkout | | always; a tool the findings name without an entry there, or with an entry without a title, stops the build |

### Results jq cannot read

* A result below `<dir>` that jq cannot read is left out, so one file does not stop the build: a `summary.json` with its whole run, any other result alone.
* Each file left out is named on standard error and, with `-u <file>`, in that file, one path relative to `<dir>` per line; the file is empty when none is left out.
* The [[Site workflow]] reports them in an issue.

### What the copy changes

* It is written without a journal and vacuumed.
* It drops the tables `etags` and `repos`, which only the sampler needs.
* It empties the table `samples`, after writing the samples of each project to its file.
* It keeps only the spelling sampled first of a repository the sampler lists in two spellings, as the hosts do not tell them apart.
* It moves the rows of a renamed repository to its current name.
* It adds what the browser cannot derive cheaply:

| Table or column | Holds |
|---|---|
| `apps` | app id, name, host, owner and repository of every App Store app, from `apps.json` and `appapi_apps.json`, whose releases are downloaded from a release on GitHub, Forgejo or Gitea |
| `platforms` | the Nextcloud version range the catalogue lists for every release whose download is a release asset |
| `releases.vkey` | the version sort key of `gh-stats`: the version from its first digit, without a suffix, its first four components zero-padded, taken from the highest App Store version the catalogue links the release under, or from the tag when the catalogue does not link it |
| `releases.pre_tag` | 1 when the tag is named like a pre-release |
| `releases.store` | 1 when the catalogue links the release as stable, 0 when only as a nightly or with a pre-release version, empty when it does not link it |
| `releases.pre` | 1 when the release is a pre-release: by `store` when the catalogue links it, else by the flag of its host or `pre_tag` |
| `releases.mismatch` | 1 when the App Store lists the release as stable while its host flags it as a pre-release or its tag names one |
| `projects` | the project every repository belongs to and when its sampling began; the repository [`gh-nc-sources`](Release-sources#finding-the-development-repository) confirmed an app is developed in belongs to the project of that app, also before it was sampled |
| `summary` | one row per project and release line with its newest release, its Nextcloud range and the figures of the start page: `total`, `d1`, `d7`, `d30`, and `stars`, `forks` and `watchers` of the project, the newest `repo_stats` row of each of its repositories summed, NULL without one |
| `measurements` | the newest run of every measured app version, also when its runs lie under two repositories of one project, from its `summary.json`: run directory, host, owner, repository, subdirectory, app id, the version the run was asked for (else the one its `info.xml` declares), whether the server can restrict the app to groups, the server release of a shipped app measured as that release ships it, the branch of an app measured at the head of a branch, tag, status and reason, the tarball, whether it is signed, the counts of the release comparison, whether the run kept the `info.xml` it read, the version the `info.xml` of the checkout declares, and the one the `info.xml` of the shipped tarball declares |
| `measurements.warn`, `measurements.abandoned` | the warnings of the run as **Checks** counts them, and the abandoned packages `deps-audit` found, empty without its JSON result |
| `measurements.endpoints`, `measurements.loader`, `measurements.unreferenced` | the endpoints `php-audit` counted, `optimized` or the ids of its class loading warnings, and the routes it found unreferenced; empty without the count, `unreferenced` also with `routes-unreadable` |
| `measurements.sec`, `measurements.sec_other` | the security findings of the security targets and their other warnings, set only in the [private copy of the site](Private-site-copy), empty for a run without security results |
| `targets` | the make targets of each run with exit code, why a result was skipped, whether the target left a JSON result, whether it is an analyser with a JSON result, the line a failed one stopped with, and the jq error of one whose result jq could not read |
| `findings/<run dir>.json.gz` | not a table but a file beside the database for each run: the findings of the ncmake analysers with tool, level, id, text, the file and line they name, the findings of other targets they cover and the number of files a grouped finding names, where the analyser folds the entries of a finding where each fold starts and how many entries it holds, and one finding of its own for an incomplete run, a failed target, a skipped result, a JSON result the branch `data` no longer holds and the REUSE lint |
| `run_tables` | the measurements with a file in `tables/`, by tool |
| `tables/<run dir>.json.gz` | not a table but a file beside the database for each run with a result of `runtime-audit` or `install-test` or the endpoints of `php-audit`, as an object by tool: per server the routes with controller, user, whether public, the status with credentials and, on a public page, without, whether registered and the log lines of the app, the routes skipped for a missing parameter, the commands, jobs, settings forms and steps with result and log lines of the app, and what the app added; of `install-test` the requests with status, enable and `cron.php` with exit code and output, the log lines and the PHPUnit suite with state, configuration, exit code and counts; of `php-audit` the endpoints with verb, path, kind, controller and OpenAPI scope |
| `samples/<project>.json.gz` | not a table but a file beside the database for each project, named by the lowercase `owner/repo` of one of its repositories, with the host in front off GitHub: the samples of the assets the summary counts, one entry per asset as `[host, owner, repo, tag, asset, [[ts, downloads], ...]]`; a project without samples has an empty array |
| `fields` | the fields of the analyser results the findings of a version read, as JSON, by run, analyser and field name: `toolchain`, `frameworks`, `libraries` and `defects` of `build-audit`, `range` and `next` of `php-compat`, `state`, `certificate` and `files` of `integrity-check`, `strings` of `l10n-lint`, `endpoints` of `php-audit`, and `licence-summary/licences` of `deps-audit` and `route-unreferenced/places`, `ocp-missing/uses`, `ocp-since-above-min/uses` and `ocp-removed-soon/uses` of `php-audit`, the field of one finding named by its id; and `transifex` of `summary`, from `summary.json` |
| `app_details` | what the [app page](App-page) shows of every app in the catalogue, and in `exapp` whether it is an AppAPI app: categories, authors with name and homepage but without mail address, the links, the ratings with their counts, when it was added and last changed, and the screenshots with the URL the author gave instead of the proxy URL |
| `app_texts` | name, summary and description of every app per language |
| `categories` | the English name of every App Store category, which `app_details` lists by id, from `categories.json`; empty without it |
| `app_releases` | every release of every app in the catalogue: version, date, whether it is a nightly, whether the App Store lists it as stable, whether that contradicts its host, the host of its download and whether that is a release asset, licences, Nextcloud and PHP range, and the databases and PHP extensions with the versions it requires |
| `shipped` | every app the server ships, by server release: the server version, its major, its tag or master, the date of its archive, whether it is master or the newest release of its major, and the app's id, name and version with the repository, path and tag or branch its source is at, whether that release enables it always, by default or not, whether the server can restrict it to groups, and the server release before it that ships the app with the version it ships; empty without `shipped.json` |
| `shipped_since` | the Nextcloud major every shipped app is shipped since |
| `unlisted` | every app outside the catalogue and the server: its id, name and the version its default branch declares, its Nextcloud range in the form of a catalogue release, host, repository and directory, its newest tag, its newest tags as a JSON array, newest first, whether it is an ExApp and whether a template or developer tool, whether one of its newest releases carries a tarball, which leaves it unmeasured, when it was last pushed, and the stable branches of a tool without a tag as a JSON array, newest first, each with its head commit, the version and the Nextcloud range; empty without `unlisted.json` |
| `sources` | every App Store release that is no release asset whose tag `gh-nc-sources` found: app id, version, host, repository, which on GitLab can hold groups, and tag; empty without `sources.json` |
| `developed` | every app a release of which is downloaded from another repository than the one [`gh-nc-sources`](Release-sources#finding-the-development-repository) confirmed it is developed in: app id, host, owner, repository and the tag that confirmed it; empty without `sources.json` |
| `security_overdue` | the id of every app with an overdue security finding and the day its earliest overdue finding was reported; empty without `security-overdue.json` |
| `forges` | the [forge](Release-sources#finding-the-forge) of every host, by which the site links the source tree a run measured: `github.com`, the hosts of `forges` in `sources.json`, and as `gitea` the other hosts of `projects` and `unlisted` |

The figures in `summary` refer to the last sampler run of the database, `max(ts)` of `runs`. The [[Data model]] describes the tables the copy keeps from the sampler.
