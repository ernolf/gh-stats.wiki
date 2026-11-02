# Architecture

This page shows how the hosted setup of gh-stats fits together: the sampler on GitHub Actions, the measurement of new App Store releases and the site on GitHub Pages. It is an overview; each part has its own page with the details. Running the tools on a host of your own needs none of this, see [[Installation]] and [[Scheduling]].

## Where things live

| Place | What it holds | Written by |
|---|---|---|
| branch `main` | the tools under `bin/`, the site under `site/`, the workflows in `.ncmake/workflows/` | the maintainer |
| release `catalogue` | `apps.json` and `appapi_apps.json`, the App Store catalogue and its ExApps, and `categories.json`, the names of its categories, each with the ETag of its last answer in a `.etag` beside it | `gh-stats-sampler.yml` |
| release `catalogue` | `shipped.json`, the apps the Nextcloud server ships, by server release | `gh-stats-catalogue.yml` |
| release `catalogue` | `unlisted.json`, the Nextcloud apps that are neither in the catalogue nor shipped by the server | `gh-stats-unlisted.yml` |
| release `sampler-db` | `downloads.sqlite.zst`, the sampler database, and `tools.json`, the versions of the tools the last run sampled with | `gh-stats-sampler.yml` |
| release `security` | `security-overdue.json`, the apps with an overdue security finding | `gh-stats-security.yml` |
| release `sampler-db-backup` | the backups of the sampler database, one for each upload, thinned to the newest and one per day | `gh-stats-sampler.yml` |
| branch `data` | `catalogue/releases.jsonl`, an extract of the catalogue, `apps/`, the results of the measurements, and `tools.json`, the versions of Podman and ncmake the newest results were measured with | `gh-stats-catalogue.yml`, `gh-stats-measure.yml` |
| GitHub Pages | the site with its database, built fresh by every run | `gh-stats-site.yml` |

The branch `data` shares no history with `main`. The download counters are not in it: they live only in the sampler database.

## The workflows

```
cron on a host, 17 and 47 past the hour
        │ gh workflow run
        ▼
gh-stats-sampler.yml ─────── every run ──────────► gh-stats-catalogue.yml
  catalogue ⇄ release catalogue                       extract ──► branch data
  database  ⇄ release sampler-db                      new and unmeasured versions
        │                                             shipped apps ⇄ release catalogue
        │                                                    │ repository_dispatch measure
        │ gh workflow run                                    ▼
        ▼                                             gh-stats-measure.yml
gh-stats-site.yml ◄── branch data (results)           plan ─► measure × 256 ─► collect
  build ─► deploy ─► GitHub Pages                       results ──► branch data
                                                        more than 256? dispatch the rest
                                                        no result? measure again

gh-stats-catalogue.yml ── new daily build of master ──► gh-stats-unlisted.yml
                                                          unlisted apps ⇄ release catalogue

gh-stats-measure.yml ── new results ──► gh-stats-security.yml ◄── cron on a host, daily
                                          overdue apps ──► release security
```

Every `gh-stats-*` workflow but `gh-stats-request.yml` starts on `workflow_dispatch` or `repository_dispatch` only; that one starts on the issues the buttons of the site open. A `schedule` trigger never started a single run in this repository, so a cron on a host dispatches the sampler, and the sampler dispatches the rest; `gh-stats-security.yml` has a daily cron of its own. Of the events a workflow causes with its `GITHUB_TOKEN`, only these dispatches start another workflow. The other workflows of the repository are the checks and the upkeep ncmake installs; they touch no data and are described in the [ncmake wiki](https://github.com/ernolf/ncmake/wiki/Workflows).

| Workflow | Started by | Reads | Writes | Permissions |
|---|---|---|---|---|
| `gh-stats-sampler.yml` | the cron, **Run workflow** | release `catalogue`, release `sampler-db`, the App Store catalogue | the three releases | `contents: write`, `actions: write`, the secret `SAMPLER_TOKEN` |
| `gh-stats-catalogue.yml` | `gh-stats-sampler.yml` on every run, **Run workflow** | release `catalogue`, branch `data`, the runs of `gh-stats-measure.yml`, the issue of the versions without a result, the server archives, the unlisted apps | `catalogue/releases.jsonl` and the thinned `apps/` on branch `data`, `measure` events, `shipped.json` in release `catalogue` | `contents: write`, `actions: write`, `issues: read` |
| `gh-stats-unlisted.yml` | `gh-stats-catalogue.yml` on a new daily build of master, **Run workflow** | release `catalogue`, the repositories of the owners the catalogue and the shipped apps name | `unlisted.json` in release `catalogue` | `contents: write` |
| `gh-stats-request.yml` | an issue opened from a button of the site, the label `approved` | release `catalogue`, branch `data`, release `sampler-db` | `requests/` and `apps/` on branch `data`, `measure` events, release `sampler-db`, the request issue | `contents: read`; its `permission` job has `issues: write`, its `request` and `remove` jobs `contents: write`, `issues: write` and `actions: write` |
| `gh-stats-measure.yml` | `measure` events, **Run workflow** | release `catalogue` | `apps/` on branch `data`, the issue of the versions without a result | `contents: read`; only its `collect` job has `contents: write`, `issues: write` and `actions: write` |
| `gh-stats-security.yml` | `gh-stats-measure.yml` after new results, a daily cron, **Run workflow** | branch `data`, the variable `SECURITY_STAGES` | `security-overdue.json` in release `security` | `contents: read`; its `overdue` job has `contents: write` and, in the environment `security`, the secret `SECURITY_AGE_IDENTITY` |
| `gh-stats-site.yml` | `gh-stats-sampler.yml`, after every database upload | releases `catalogue`, `sampler-db` and `security`, branch `data` | GitHub Pages | `contents: read`; only its `deploy` job has `pages: write` and `id-token: write` |

### `gh-stats-sampler.yml`

One run every 30 minutes. It restores the catalogue, derives the targets with `gh-nc-appstore-targets` (see [[Monitoring the App Store]]), keeps each changed file of the catalogue and dispatches `gh-stats-catalogue.yml`, also when nothing changed, since the catalogue may hold versions that were never measured. Only `apps.json` goes into the extract: an ExApp is not built, so it is never measured. Then it restores the database, runs `gh-release-sampler`, thins the database with `gh-stats-prune` and stores it with `gh-stats-db`, which backs it up first (see [Keeping the database](Scheduling#keeping-the-database)), and dispatches `gh-stats-site.yml`. The concurrency group `sampler` lets a running sample finish and upload before the next one restores the database. Setting it up is described in [Scheduling](Scheduling#running-on-github-actions).

### `gh-stats-catalogue.yml`

Writes `catalogue/releases.jsonl`, one sorted line per release with app id, version, nightly flag, release date and download URL, sorted, so that two extracts compare line by line. A stable version that was not in the previous extract is new and goes out as a `repository_dispatch` event of the type `measure`, at most 256 versions per event. Nightlies are not sent, since they are replaced under the same version. The first extract sends nothing; existing versions are measured by starting `gh-stats-measure.yml` by hand. Every run also sends the newest stable version of each app, and that of each of the `MEASURE_LINES` release lines before its newest, when the branch `data` has no complete run for it, whatever its status. A run is complete while it holds every result its `summary.json` lists and none of the findings `STALE_FINDINGS` names. A version with an incomplete run is sent as well, also one that is not the newest of its line. So a run that lost a report, or that still shows a finding an analyser no longer reports, is measured again and replaced on the site. A version `gh-stats-measure.yml` gave up on and listed in its issue is not sent again, nor one whose check a request removed, and while a measurement runs none is sent, since its versions have no result yet. A release whose download is no release asset, from a host of its own, a package registry or a file in a repository, names no repository the sampler holds. Before the versions are sought, [`gh-nc-sources`](App-diagnostics#gh-nc-sources) finds the repository and the tag of each such release and keeps them as `sources.json` in the release `catalogue`, uploaded again only when an entry changed. `gh-nc-appslist` lists such a version under that repository, so it is sent as one of a release asset is; where the App Store lists one tag under several versions, the newest of them is sent for the tag. The same holds for the apps the server ships, each as a server release ships it: an app of the newest release of each server major in the `shipped.json` of the release `catalogue`, the newest pre-release of a major without a release among them, is sent with that server release when no complete run of the release names it, from `nextcloud/server` with its directory for an app of the server tree, and an app of master when no complete run names the build of its daily archive or a later one, the `build` that `shipped.json` keeps and `server_build` in `summary.json`, so each new build of master is measured again. An older release of a major is measured on request only, as is an app the server release enables always: such an app is part of the server. An app of the `unlisted.json` of the release `catalogue` whose repository publishes no release tarball and that is no ExApp, which gh-stats does not build, is sent by its repository, with its directory for an app below the root, and the version of its newest tag, when no complete run of that version names it; gh-nc-appsdiag builds it from that tag. A repository without any tag is sent without a version and built from its default branch, which is measured again once the version its `info.xml` declares changes. An older tag is measured on request only. The lines of the shipped and the unlisted apps come from `gh-stats-measure-lines`, which `gh-stats-measure.yml` reads them from as well. Before it commits, it thins the results with `gh-stats-data-prune`, so a run started by hand with **Run workflow** cleans up the branch `data` even when the catalogue did not change.

Last, it runs [`gh-nc-shipped`](Web-interface#gh-nc-shipped) on the `shipped.json` it fetched from the release `catalogue` at the start, which lists the apps the server ships from the archives of every release of its maintained majors and of its newest end-of-life major, of the newest pre-release of a major without a release, and of master, and uploads the file again only when it changed. A release already read is not read again, nor master while its ETag is unchanged, so a run without a new server release and without a new master archive reads none. Besides the newest release of each major and master, a run reads at most `SHIPPED_MAX_READS` archives, as one takes about a minute, and leaves the rest to the next run. The apps of a new server release therefore go to the measurement with the run after the one that found it. When the ETag of master changed, a new daily build, it dispatches `gh-stats-unlisted.yml` after the upload.

### `gh-stats-unlisted.yml`

Runs [`gh-nc-unlisted`](Web-interface#gh-nc-unlisted) once a day, dispatched by `gh-stats-catalogue.yml` on a new daily build of master. It fetches `apps.json`, `appapi_apps.json`, `shipped.json` and the `unlisted.json` of the previous run from the release `catalogue`, lists the apps that are neither in the catalogue nor shipped by the server, marks those of the repositories `UNLISTED_TOOLS` names as templates and developer tools and uploads `unlisted.json` again. A repository not pushed since the previous run is taken over unread, so once the first runs, which read at most `UNLISTED_MAX_READS` repositories each, have read every repository, a run reads only those that changed. The listings on GitHub run with `GITHUB_TOKEN`, the clones need no token; every run reports in a notice how much of the core and GraphQL limits of the token it used. The concurrency group `unlisted` keeps two runs apart.

### `gh-stats-measure.yml`

Builds and checks app versions with ncmake through `gh-nc-appsdiag` (see [[App diagnostics]]), in three jobs:

1. `plan` lists the versions from the event or from the input `versions`; without either, the apps of the input `scope`: `appstore`, the default, the newest stable version of every App Store app, `shipped` the apps the server ships and `unlisted` the apps outside the App Store, both as `gh-stats-catalogue.yml` sends them but whether or not they have a complete run, and `all` the three. With the `sources.json` of the release `catalogue` it lists the releases that are no release asset as well, and `measure` checks out the tag the file names for them. After a change to ncmake, `gh workflow run gh-stats-measure.yml -f scope=all` measures every app again.
2. `measure` runs one matrix job per version, at most 8 at a time, with `SECURITY_AGE_RECIPIENT` set checks out the history scans the branch `data` keeps, and uploads its run directory as an artifact.
3. `collect` adds all results to `apps/` on the branch `data`, thins them with `gh-stats-data-prune`, records the versions of Podman and ncmake in `tools.json` and dispatches the versions beyond the first 256 as a new run.

A version whose run says nothing about the app is measured again: one that did not complete, whose rebuild was stopped at its time limit, or whose job left no outcome. A failed target or an app that does not build is a result and stays as it is. `collect` dispatches the versions to measure again as a new run, up to three attempts in all. What still has no result then goes into one open issue titled **App versions without a result**, labelled `appsdiag` and assigned to the owner of the repository; later reports go into it as comments, so a notification goes out only then. Once the issue is closed, `gh-stats-catalogue.yml` sends those versions again.

Results that are kept are `summary.json`, the results of the ncmake analysers, the `info.xml` they read, the release diff and, with the variable `SECURITY_AGE_RECIPIENT` set, the encrypted `security.json.age` of the [security targets](App-diagnostics#the-security-targets), and of a run of `master` the [history scan](App-diagnostics#the-security-targets) of `secrets-audit` it carries on, `secrets-history.json.age` and `secrets-history.json`; a file above 1 MiB other than the encrypted ones is stored as `<name>.gz`. The console log and the build output stay in the artifact.

### `gh-stats-security.yml`

Decides which apps have an overdue security finding with `gh-stats-security --overdue` (see [The stages of a finding](App-diagnostics#the-stages-of-a-finding)) and uploads the list as `security-overdue.json` to the release `security`, which its first run creates. It checks out only `summary.json`, `security.json.age` and `secrets-history.json.age` of the branch `data`, decrypts them and the variable `SECURITY_STAGES` with the secret `SECURITY_AGE_IDENTITY`, and writes nothing it decrypts to the log or to a file beyond that list. Without the secret it fails. The concurrency group `security` keeps two runs apart.

### `gh-stats-site.yml`

Builds the site database with `gh-stats-site-db` from the sampler database, the catalogue, the shipped and the unlisted apps, the sources of the releases that are no release asset and the results on the branch `data`, adds sql.js, uPlot, marked and DOMPurify from the npm registry, each checked against its integrity, and deploys everything to GitHub Pages. `config.json` names the versions of these libraries and of the tools from both `tools.json`, which the page shows under **Built with**. Nothing of it is committed. The details are in [Web interface](Web-interface#how-the-site-is-built).

### Repository variables

| Variable | Default | Meaning |
|---|---|---|
| `MEASURE_LINES` | `1` | release lines before the newest whose newest version is measured as well, 0 to 4; `gh-stats-catalogue.yml` fails on another value, `gh-stats-measure.yml` keeps every line |
| `MEASURE_PRUNE_LINES` | unset | `true` removes the results of the release lines beyond `MEASURE_LINES`; otherwise a lowered value only stops new measurements of them |
| `SECURITY_AGE_RECIPIENT` | unset | the age recipient the [security targets](App-diagnostics#the-security-targets) encrypt their findings to; without it they do not run, and `gh-stats-measure.yml` does not dispatch `gh-stats-security.yml` |
| `SAMPLER_TARGETS` | unset | the hand-curated targets `gh-stats-sampler.yml` samples besides the App Store targets and the repositories of `UNLISTED_TOOLS`, as owners or `[host/]owner/repo` slugs separated by spaces or line breaks |
| `STALE_FINDINGS` | unset | findings an analyser no longer reports, as `<tool>:<finding id>` separated by spaces, for example `bundle-report:split-not-effective`; `gh-stats-catalogue.yml` measures again every run that still carries one and fails on an entry of another form |
| `UNLISTED_EXCLUDE` | unset | owners, repositories and app ids that `gh-stats-unlisted.yml` leaves out, as `[host/]owner[/repo]` or `id:<app-id>` separated by spaces or line breaks; it fails on an entry of another form |
| `UNLISTED_INCLUDE` | unset | owners and repositories that `gh-stats-unlisted.yml` scans besides those the catalogue and the shipped apps name, as `[host/]owner[/repo]` separated by spaces or line breaks |
| `UNLISTED_TOOLS` | unset | the repositories of templates and developer tools, as `[host/]owner/repo` separated by spaces or line breaks; `gh-stats-unlisted.yml` scans them and marks their apps, `gh-stats-sampler.yml` samples them, and the site lists them in the tab **Tools**; it fails on an entry of another form |

## Design decisions

### The measure jobs hold no secret and cannot write

A measure job builds a foreign app with ncmake: it runs that app's composer and npm scripts, which is code from outside this repository. So the job gets a read-only `GITHUB_TOKEN`, no secret and no credentials in its checkout. It hands its results on as an artifact, and only `collect`, which runs no app code and reads the artifacts as data, gets write access to push them. The matrix itself never pushes.

### Only one workflow holds the key to the security findings

The findings of the security targets and their stages are public only as encrypted text. The identity that opens them is a secret of the environment `security`, which only jobs on `main` can use and only `gh-stats-security.yml` does. That workflow builds nothing and runs no code of an app, so no code from outside the repository runs next to the key. What it makes public is the list of the overdue apps, the one thing the site shows.

### The database is a release asset, not a file in git

The sampler database changes with every run, 48 times a day. Committed, each version would stay in the history for good, and git warns at 50 MiB per file and refuses 100 MiB. A release asset is replaced in place and may be up to 2 GiB. The upload goes to a second name first and is renamed afterwards, so the only copy is never deleted before the new one is complete. A run without the asset stops instead of starting an empty database, since an empty one would replace the whole history.

The catalogue is kept the same way: its ETag lets an unchanged catalogue cost one conditional request.

### The branch `data` is a single commit, written by two workflows

The extract and the results are generated output. In a history every result that was ever removed would stay for good, and the repository would only grow. So every write replaces the branch with one new commit that holds its new tree and no parent. Before that, `gh-stats-data-prune` removes the older runs of a version that was measured again; the site shows only the newest run of a version anyway. The newest run of a version keeps every file it holds.

The push is a force-push with `--force-with-lease` against the commit the write started from, so it goes through only while no other write got ahead. When one did, the write fetches the new branch, applies its own change to it again and retries, up to five times. `gh-stats-catalogue.yml` and `gh-stats-measure.yml` write disjoint paths, so applying the change again never conflicts.

### The site database lives under a directory of its own per build

Pages lets browsers cache a file for 10 minutes. With a fixed name, a cached `config.json` could point to a newer or older database. Each build therefore puts its database under `db/<run id>/` and `config.json` names that path.

## Limits

The limits of GitHub that shape this setup, as documented by GitHub:

| Limit | Value | Where it matters |
|---|---|---|
| File in git | warning above 50 MiB, blocked above 100 MiB | why the database is a release asset |
| Release asset | under 2 GiB each, up to 1000 per release | the database and the catalogue |
| Job on a GitHub-hosted runner | 6 hours | `gh-stats-measure.yml` stops a measurement after 330 minutes, so it still writes its `summary.json` |
| Job matrix | 256 jobs per run | `gh-stats-measure.yml` splits a longer list into runs that follow one another |
| Concurrent jobs, GitHub Free | 20 | `gh-stats-measure.yml` runs at most 8 at once, leaving room for the sampler and the other workflows |
| `GITHUB_TOKEN` | 1000 requests per hour and repository | why the sampler uses `SAMPLER_TOKEN`, see [Scheduling](Scheduling#the-api-budget) |
| GitHub Pages | 1 GB per site, 10 minutes per deployment, 100 GB per month soft bandwidth | the site and its database |

The App Store limits its catalogue strictly, see [[Monitoring the App Store]]. Only the sampler asks it, conditionally; every other workflow reads the copy in the release `catalogue`.
