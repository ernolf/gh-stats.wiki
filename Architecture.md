# Architecture

> [!TIP]
> **TL;DR:** In the hosted setup a cron on a host dispatches the sampler on GitHub Actions every 30 minutes, and the sampler dispatches the rest. The databases and catalogues live as release assets, the results on the branch `data`, the site on GitHub Pages. Each workflow has a page of its own.

This page shows how the hosted setup of gh-stats fits together: the sampler on GitHub Actions, the measurement of new App Store releases and the site on GitHub Pages.

* It is an overview; each part has its own page with the details.
* Running the tools on a host of your own needs none of this, see [[Installation]] and [[Scheduling]].

## Where things live

| Place | What it holds | Written by |
|---|---|---|
| branch `main` | the tools under `bin/`, the site under `site/`, the workflows in `.ncmake/workflows/` | the maintainer |
| release `catalogue` | `apps.json` and `appapi_apps.json`, the App Store catalogue and its ExApps, and `categories.json`, the names of its categories, each with the ETag of its last answer in a `.etag` beside it | `gh-stats-sampler.yml` |
| release `catalogue` | `platforms.json`, what `gh-nc-platforms` read from the [[Platform lists]]; the releases it found are part of `apps.json` | `gh-stats-sampler.yml` |
| release `catalogue` | `shipped.json`, the apps the Nextcloud server ships, by server release | `gh-stats-catalogue.yml` |
| release `catalogue` | `unlisted.json`, the Nextcloud apps that are neither in the catalogue nor shipped by the server | `gh-stats-unlisted.yml` |
| release `catalogue` | `unlisted-orgs.json.gz.enc`, the repositories without an app of the members of the organisations `UNLISTED_ORGS` names, encrypted | `gh-stats-unlisted.yml` |
| release `sampler-db` | `downloads.sqlite.zst`, the sampler database, and `tools.json`, the versions of the tools the last run sampled with | `gh-stats-sampler.yml` |
| release `security` | `security-overdue.json`, the apps with an overdue security finding | `gh-stats-security.yml` |
| release `sampler-db-backup` | the backups of the sampler database, one for each upload, thinned to the newest and one per day | `gh-stats-sampler.yml` |
| branch `data` | `catalogue/releases.jsonl`, an extract of the catalogue, `apps/`, the results of the measurements, and `tools.json`, the versions of Podman and ncmake the newest results were measured with | `gh-stats-catalogue.yml`, `gh-stats-measure.yml` |
| GitHub Pages | the site with its database, built fresh by every run | `gh-stats-site.yml` |

* The branch `data` shares no history with `main`.
* The download counters are not in it: they live only in the sampler database.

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
                                                    ▲
gh-stats-deps-recheck.yml ── new results ───────────┘
  ◄── cron on a host, daily
  deps-audit again ──► branch data (encrypted)

gh-stats-watch.yml ◄── cron on a host, every 15 minutes
  runs of the gh-stats-* workflows ──► issue "Workflows that stop passing"
```

* Every `gh-stats-*` workflow but `gh-stats-request.yml` and `gh-stats-watch.yml` starts on `workflow_dispatch` or `repository_dispatch` only; the first starts on the issues the buttons of the site open, the second on a `schedule` as well, see [[Warnings and alarms]].
* A `schedule` trigger never started a single run in this repository, so a cron on a host dispatches the sampler, and the sampler dispatches the rest; `gh-stats-security.yml` and `gh-stats-deps-recheck.yml` have a daily cron of their own, and `gh-stats-watch.yml` one every 15 minutes.
* Of the events a workflow causes with its `GITHUB_TOKEN`, only these dispatches start another workflow.
* The other workflows of the repository are the checks and the upkeep ncmake installs; they touch no data and are described in the [ncmake wiki](https://github.com/ernolf/ncmake/wiki/Workflows).

| Workflow | Started by | Reads | Writes | Permissions |
|---|---|---|---|---|
| `gh-stats-sampler.yml` | the cron, **Run workflow** | release `catalogue`, release `sampler-db`, the App Store catalogue | the three releases | `contents: write`, `actions: write`, the secret `SAMPLER_TOKEN` |
| `gh-stats-catalogue.yml` | `gh-stats-sampler.yml` on every run, **Run workflow** | release `catalogue`, branch `data`, the runs of `gh-stats-measure.yml`, the issue of the versions without a result, the server archives, the unlisted apps | `catalogue/releases.jsonl` and the thinned `apps/` on branch `data`, `measure` events, `shipped.json` in release `catalogue` | `contents: write`, `actions: write`, `issues: read` |
| `gh-stats-unlisted.yml` | `gh-stats-catalogue.yml` on a new daily build of master, **Run workflow** | release `catalogue`, the repositories of the owners the catalogue, the shipped apps and the code search of GitHub name and of the members of the organisations `UNLISTED_ORGS` names | `unlisted.json` and `unlisted-orgs.json.gz.enc` in release `catalogue` | `contents: write`, the secret `UNLISTED_TOKEN` |
| `gh-stats-request.yml` | an issue opened from a button of the site, the label `approved` | release `catalogue`, branch `data`, release `sampler-db` | `requests/` and `apps/` on branch `data`, `measure` events, release `sampler-db`, the request issue, the labels `appsdiag`, `sampler` and `approved` | `contents: read`; its `permission` job has `issues: write`, its `request` and `remove` jobs `contents: write`, `issues: write` and `actions: write` |
| `gh-stats-measure.yml` | `measure` events, **Run workflow** | release `catalogue` | `apps/` on branch `data`, the issue of the versions without a result, the label `appsdiag` | `contents: read`; only its `collect` job has `contents: write`, `issues: write` and `actions: write` |
| `gh-stats-deps-recheck.yml` | a daily cron, **Run workflow** | branch `data` | `deps-recheck.json.age` in `apps/` on branch `data` | `contents: read`; only its `collect` job has `contents: write` and `actions: write` |
| `gh-stats-security.yml` | `gh-stats-measure.yml` and `gh-stats-deps-recheck.yml` after new results, a daily cron, **Run workflow** | branch `data`, the variable `SECURITY_STAGES` | `security-overdue.json` in release `security` | `contents: read`; its `overdue` job has `contents: write` and, in the environment `security`, the secret `SECURITY_AGE_IDENTITY` |
| `gh-stats-site.yml` | `gh-stats-sampler.yml`, after every database upload | releases `catalogue`, `sampler-db` and `security`, branch `data` | GitHub Pages, the issue of the results left out, the issue of the site size, the labels `appsdiag`, `warn` and `alarm` | `contents: read`; only its `deploy` job has `pages: write` and `id-token: write`, its `report` job `issues: write`, and its `verify` job `pages: read` and `deployments: read` |
| `gh-stats-watch.yml` | the cron, its `schedule` every 6 hours, **Run workflow** | the runs of the `gh-stats-*` workflows, the open issues | the issue of the workflows that stop passing, the labels `warn` and `alarm` | `contents: read`; its `watch` job has `actions: read`, `checks: read` and `issues: write` |

### The workflow pages

Each workflow has a page of its own with what it does, when it runs, its inputs, its commands and what it writes:

| Workflow | Page |
|---|---|
| `gh-stats-sampler.yml` | [[Sampler workflow]], with [[Keeping the database]] |
| `gh-stats-catalogue.yml` | [[Catalogue workflow]] |
| `gh-stats-unlisted.yml` | [[Unlisted workflow]] |
| `gh-stats-request.yml` | [[Request workflow]] |
| `gh-stats-measure.yml` | [[Measure workflow]] |
| `gh-stats-security.yml` | [[Security workflow]] |
| `gh-stats-deps-recheck.yml` | [[Deps recheck workflow]] |
| `gh-stats-site.yml` | [[Site workflow]] |
| `gh-stats-watch.yml` | [[Warnings and alarms]] |

### Labels

The `gh-stats-*` workflows set five labels. Right before a step sets one, `gh-stats-label` creates it where the repository lacks it, so a new repository or a copy needs no setup for them. A label that exists already, in any case, is left as it is, with its colour and description.

| Label | Colour | Description | Set by |
|---|---|---|---|
| `alarm` | `B60205` | Crossed an alarm threshold | `gh-stats-alert`, see [[Warnings and alarms]] |
| `appsdiag` | `1D76DB` | gh-nc-appsdiag and the measurement of apps | `gh-stats-request.yml` on a request to measure or to remove a check, `gh-stats-measure.yml` and `gh-stats-site.yml` on their issues |
| `approved` | `C2E0C6` | Approves a request of the site when a user with write access adds it | a user with write access, see [Who may ask](Request-workflow#who-may-ask); `gh-stats-request.yml` creates it as soon as a request waits |
| `sampler` | `0E8A16` | gh-release-sampler and the download samples | `gh-stats-request.yml` on a request to remove a repository |
| `warn` | `FF8C00` | Crossed a warn threshold | `gh-stats-alert`, see [[Warnings and alarms]] |

* `gh-stats-label <label>...` takes only the labels of this list, and `gh-stats-label --help` prints it.
* A step that only lists the issues of a label needs none: `gh issue list --label` finds nothing for a label the repository lacks.

### Repository variables

The workflows read their settings from the Actions variables of the repository. None is required.

#### Setting one

* In the browser: **Settings** → **Secrets and variables** → **Actions** → **Variables**.
* With `gh`:

  ```sh
  gh variable set <NAME> -R <owner>/gh-stats --body "<value>"
  ```

* A list takes its entries separated by spaces or line breaks.
* Setting a variable replaces its whole value, so a list is entered complete every time.
* A new value counts from the next run of the workflow that reads it.
* An owner or a repository without a host is one on GitHub; `host/` before it names a Forgejo or Gitea host, as in `codeberg.org/<owner>`.

#### Which one for what

| To | Variable | Its entries |
|---|---|---|
| sample the downloads of releases the App Store does not name | `SAMPLER_TARGETS` | `owner`, `[host/]owner/repo` |
| read the catalogue and the platform lists from a mirror of the App Store | `APPSTORE_API_URL` | a base URL |
| tell a changed platform list by the manifest of the mirror instead of its ETag | `CONDITIONAL_REQUEST_CHECK` | `header` or `manifest` |
| ask `apps.nextcloud.com` for more platform lists per run, or let them take turns at another interval | `PLATFORM_APPSTORE_READS`, `PLATFORM_RUN_INTERVAL` | a number; seconds |
| search further owners or repositories for unlisted apps | `UNLISTED_INCLUDE` | `[host/]owner[/repo]` |
| search the members of an organisation for unlisted apps | `UNLISTED_ORGS` | `[host/]org` |
| keep an owner, a repository or an app out of the unlisted apps | `UNLISTED_EXCLUDE` | `[host/]owner[/repo]`, `id:<app-id>` |
| list a repository in the tab **Tools** and sample the downloads of its releases | `UNLISTED_TOOLS` | `[host/]owner/repo` |
| measure older release lines as well | `MEASURE_LINES` | a number from `0` to `4` |
| remove the results of the release lines beyond `MEASURE_LINES` | `MEASURE_PRUNE_LINES` | `true` |
| run more or fewer measurements at once | `MEASURE_MAX_PARALLEL` | a number, for example `16` |
| run more or fewer jobs of the deps recheck at once | `DEPS_RECHECK_MAX_PARALLEL` | a number up to `16` |
| repeat a failed download more or less often | `RETRY_MAX`, `RETRY_PAUSE`, `RETRY_MAX_TIME` | a number; seconds |
| measure again what carries a finding an analyser no longer reports | `STALE_FINDINGS` | `<tool>:<finding id>` |
| run the security targets | `SECURITY_AGE_RECIPIENT` | an age recipient |
| warn or alarm at another site size | `SITE_SIZE_WARN`, `SITE_SIZE_ALARM` | a size, for example `1.1GB` |
| warn or alarm after another time a workflow fails | `WORKFLOW_FAIL_WARN`, `WORKFLOW_FAIL_ALARM` | a duration, for example `2h` |
| dispatch the sampler, the security check or the deps recheck from a cron at other times | `INTERVAL_SAMPLER`, `INTERVAL_SECURITY`, `INTERVAL_DEPS_RECHECK` | a duration, for example `1h` |

* `UNLISTED_INCLUDE` and `UNLISTED_ORGS` only tell where to look for [unlisted apps](Unlisted-apps-list); the sampler does not read them.
* The sampler samples the releases of a repository outside the App Store once `SAMPLER_TARGETS` or `UNLISTED_TOOLS` names it.

#### What each one does

| Variable | Read by | Without it | Details |
|---|---|---|---|
| `SAMPLER_TARGETS` | `gh-stats-sampler.yml` | only the App Store targets and the repositories of `UNLISTED_TOOLS` are sampled | an owner stands for all its repositories, on GitHub only |
| `APPSTORE_API_URL` | `gh-stats-sampler.yml` | the catalogue and the platform lists come from `apps.nextcloud.com` | `<APPSTORE_API_URL>/apps.json` is the catalogue, `<APPSTORE_API_URL>/platform/<version>/apps.json` the list of one version, see [Platform lists](Platform-lists#which-lists-it-reads) |
| `CONDITIONAL_REQUEST_CHECK` | `gh-stats-sampler.yml` | `header`: each platform list is asked for with `If-None-Match` and the ETag of its last answer | `manifest`: a list is read only when the `manifest.json` of the mirror gives it another sha256, since GitHub Pages answers with another ETag on each of its hosts; another value stops the run |
| `PLATFORM_APPSTORE_READS` | `gh-stats-sampler.yml` | a run asks `apps.nextcloud.com` for one platform list | `header`: the lists a run asks `apps.nextcloud.com` for, in turn; a mirror is asked for every list |
| `PLATFORM_RUN_INTERVAL` | `gh-stats-sampler.yml` | the lists take turns as if a run came every 1800 seconds | `header`: the seconds between two runs, by which the lists take turns |
| `UNLISTED_INCLUDE` | `gh-stats-unlisted.yml` | only the owners the catalogue, the shipped apps and the code search of GitHub name are scanned | a repository it names is read even when it is a fork, a mirror or archived |
| `UNLISTED_ORGS` | `gh-stats-unlisted.yml` | no member of an organisation is scanned | needs the secret `UNLISTED_TOKEN`, see [The members of organisations](Unlisted-workflow#the-members-of-organisations) |
| `UNLISTED_EXCLUDE` | `gh-stats-unlisted.yml` | nothing is left out | `id:<app-id>` leaves out one app, whatever repository holds it |
| `UNLISTED_TOOLS` | `gh-stats-unlisted.yml`, `gh-stats-sampler.yml` | no repository is a template or developer tool | the first scans them and marks their apps, the second samples them, and the site lists them in the tab **Tools** |
| `MEASURE_LINES` | `gh-stats-catalogue.yml`, `gh-stats-measure.yml` | `1` | the release lines before the newest whose newest version is measured as well; `gh-stats-catalogue.yml` fails on another value, `gh-stats-measure.yml` keeps every line |
| `MEASURE_PRUNE_LINES` | `gh-stats-catalogue.yml`, `gh-stats-measure.yml` | a lowered `MEASURE_LINES` only stops new measurements of the lines beyond it | `true` removes their results |
| `MEASURE_MAX_PARALLEL` | `gh-stats-measure.yml` | `8` | the matrix jobs of a measurement that run at once; GitHub Free runs 20 jobs of the account at once, so a higher value leaves less room for the sampler and the other workflows |
| `DEPS_RECHECK_MAX_PARALLEL` | `gh-stats-deps-recheck.yml` | `8` | the matrix jobs of the deps recheck that run at once, at most the 16 lists it splits the releases into; a higher value leaves less room for the sampler, a measurement and the other workflows |
| `RETRY_MAX`, `RETRY_PAUSE`, `RETRY_MAX_TIME` | `gh-stats-measure.yml`, `gh-stats-deps-recheck.yml`, `gh-stats-site.yml` (without `RETRY_PAUSE`) and the workflows of ncmake | `30`, `10`, `600` | a download with curl gets `RETRY_MAX` tries within `RETRY_MAX_TIME` seconds, the pause doubling from one second, whatever failed, a missing file too; the retry script of ncmake pauses 1, 2 and 5 seconds, then `RETRY_PAUSE` seconds |
| `STALE_FINDINGS` | `gh-stats-catalogue.yml` | no run is measured again for a finding | for example `bundle-report:split-not-effective`; every run that still carries a named finding is measured again, and the workflow fails on an entry of another form |
| `SECURITY_AGE_RECIPIENT` | `gh-stats-measure.yml`, `gh-stats-deps-recheck.yml` | the [security targets](Security-findings#the-security-targets) do not run, and `gh-stats-security.yml` is not dispatched | the age recipient they encrypt their findings to |
| `SITE_SIZE_WARN`, `SITE_SIZE_ALARM` | `gh-stats-site.yml` | `1GB`, `1.2GB` | the site size from which the issue of the site size is `warn` and `alarm`, see [[Warnings and alarms]] |
| `WORKFLOW_FAIL_WARN`, `WORKFLOW_FAIL_ALARM` | `gh-stats-watch.yml` | `1h`, `4h` | how long a workflow fails before the issue of the workflows is `warn` and `alarm` |
| `INTERVAL_SAMPLER`, `INTERVAL_SECURITY`, `INTERVAL_DEPS_RECHECK` | `gh-stats-watch.yml` | `30m`, `24h`, `24h` | how often a cron dispatches `gh-stats-sampler.yml`, `gh-stats-security.yml` and `gh-stats-deps-recheck.yml`; a workflow whose newest run is one interval old fails, so a changed cron entry needs its variable changed as well |

* An entry of another form in `SAMPLER_TARGETS` or in one of the `UNLISTED_` variables is left out and reported, and the other entries are used.
* Such a run fails once it has kept its result, the database or `unlisted.json`.
* A `_WARN`, `_ALARM` or `INTERVAL_` value that cannot be read fails the run that reads it, see [Thresholds](Warnings-and-alarms#thresholds).

#### Secrets

They are stored in the same place, under **Secrets**.

| Secret | Used by | What it is |
|---|---|---|
| `SAMPLER_TOKEN` | `gh-stats-sampler.yml` | a personal access token without scopes, see [Setting it up](Sampler-workflow#setting-it-up) |
| `UNLISTED_TOKEN` | `gh-stats-unlisted.yml` | a personal access token with the scope `read:org`, see [The members of organisations](Unlisted-workflow#the-members-of-organisations) |
| `SECURITY_AGE_IDENTITY` | `gh-stats-security.yml`, in the environment `security` | what decrypts the security findings, see [[Security workflow]] |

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

Pages lets browsers cache a file for 10 minutes. With a fixed name, a cached `config.json` could point to a newer or older database. Each build therefore puts its database, with the findings of its measurements and the samples of its projects, under `db/<run id>/` and `config.json` names that path.

## Limits

The limits of GitHub that shape this setup, as documented by GitHub:

| Limit | Value | Where it matters |
|---|---|---|
| File in git | warning above 50 MiB, blocked above 100 MiB | why the database is a release asset |
| Release asset | under 2 GiB each, up to 1000 per release | the database and the catalogue |
| Job on a GitHub-hosted runner | 6 hours | `gh-stats-measure.yml` stops a measurement after 330 minutes, so it still writes its `summary.json` |
| Job matrix | 256 jobs per run | `gh-stats-measure.yml` splits a longer list into runs that follow one another |
| `repository_dispatch` | `client_payload` below 64 KB | a list of versions goes to `gh-stats-measure.yml` as the artifact `apps` of the run that sends it |
| Concurrent jobs, GitHub Free | 20 | `gh-stats-measure.yml` runs at most 8 at once, leaving room for the sampler and the other workflows |
| `GITHUB_TOKEN` | 1000 requests per hour and repository | why the sampler uses `SAMPLER_TOKEN`, see [The API budget](Scheduling#the-api-budget) |
| GitHub Pages | 1 GB per site, 10 minutes per deployment, 100 GB per month soft bandwidth | the site and its database; the issue of the site size warns before the limit, see [[Warnings and alarms]] |

The App Store limits its catalogue strictly, see [[Monitoring the App Store]]. Only the sampler asks it, conditionally; every other workflow reads the copy in the release `catalogue`.
