# Architecture

This page shows how the hosted setup of gh-stats fits together: the sampler on GitHub Actions, the measurement of new App Store releases and the site on GitHub Pages. It is an overview; each part has its own page with the details. Running the tools on a host of your own needs none of this, see [[Installation]] and [[Scheduling]].

## Where things live

| Place | What it holds | Written by |
|---|---|---|
| branch `main` | the tools under `bin/`, the site under `site/`, the workflows | the maintainer |
| release `catalogue` | `apps.json` and `apps.json.etag`, the App Store catalogue with the ETag of its last answer | `sampler.yml` |
| release `sampler-db` | `downloads.sqlite.zst`, the sampler database | `sampler.yml` |
| branch `data` | `catalogue/releases.jsonl`, an extract of the catalogue, and `apps/`, the results of the measurements | `catalogue.yml`, `measure.yml` |
| GitHub Pages | the site with its database, built fresh by every run | `site.yml` |

The branch `data` shares no history with `main`. The download counters are not in it: they live only in the sampler database.

## The workflows

```
cron on a host, 17 and 47 past the hour
        │ gh workflow run
        ▼
sampler.yml ──────────────── catalogue changed? ──► catalogue.yml
  catalogue ⇄ release catalogue                       extract ──► branch data
  database  ⇄ release sampler-db                      new stable versions
        │                                                    │ repository_dispatch measure
        │ gh workflow run                                    ▼
        ▼                                             measure.yml
site.yml ◄── branch data (results)                    plan ─► measure × 256 ─► collect
  build ─► deploy ─► GitHub Pages                       results ──► branch data
                                                        more than 256? dispatch the rest
```

Every workflow starts on `workflow_dispatch` or `repository_dispatch` only. A `schedule` trigger never started a single run in this repository, so a cron on a host dispatches the sampler, and the sampler dispatches the rest. Of the events a workflow causes with its `GITHUB_TOKEN`, only these dispatches start another workflow.

| Workflow | Started by | Reads | Writes | Permissions |
|---|---|---|---|---|
| `sampler.yml` | the cron, **Run workflow** | release `catalogue`, release `sampler-db`, the App Store catalogue | both releases | `contents: write`, `actions: write`, the secret `SAMPLER_TOKEN` |
| `catalogue.yml` | `sampler.yml`, when the catalogue changed | release `catalogue`, branch `data` | `catalogue/releases.jsonl` on branch `data`, `measure` events | `contents: write` |
| `measure.yml` | `measure` events, **Run workflow** | release `catalogue` | `apps/` on branch `data` | `contents: read`; only its `collect` job has `contents: write` |
| `site.yml` | `sampler.yml`, after every database upload | both releases, branch `data` | GitHub Pages | `contents: read`, `pages: write`, `id-token: write` |

### `sampler.yml`

One run every 30 minutes. It restores the catalogue, derives the targets with `gh-nc-appstore-targets` (see [[Monitoring the App Store]]), keeps a changed catalogue and dispatches `catalogue.yml`. Then it restores the database, runs `gh-release-sampler`, thins the database with `gh-stats-prune` and uploads it, and dispatches `site.yml`. The concurrency group `sampler` lets a running sample finish and upload before the next one restores the database. Setting it up is described in [Scheduling](Scheduling#running-on-github-actions).

### `catalogue.yml`

Writes `catalogue/releases.jsonl`, one sorted line per release with app id, version, nightly flag, release date and download URL, so the history of the store is a readable diff on the branch `data`. A stable version that was not in the previous extract is new and goes out as a `repository_dispatch` event of the type `measure`, at most 256 versions per event. Nightlies are not sent, since they are replaced under the same version. The first extract sends nothing; existing versions are measured by starting `measure.yml` by hand.

### `measure.yml`

Measures app versions with `gh-nc-appsdiag` (see [[App diagnostics]]), in three jobs:

1. `plan` lists the versions from the event or from the input `versions`; without either, the newest stable version of every app.
2. `measure` runs one matrix job per version, at most 8 at a time, and uploads its run directory as an artifact.
3. `collect` commits all results in one commit to `apps/` on the branch `data` and dispatches the versions beyond the first 256 as a new run.

Results that are kept are `summary.json`, the analyser results and the release diff; a file above 1 MiB is stored as `<name>.gz`. The console log and the build output stay in the artifact.

### `site.yml`

Builds the site database with `gh-stats-site-db` from the sampler database, the catalogue and the results on the branch `data`, adds sql.js, uPlot, marked and DOMPurify from the npm registry, each checked against its integrity, and deploys everything to GitHub Pages. Nothing of it is committed. The details are in [Web interface](Web-interface#how-the-site-is-built).

## Design decisions

### The measure jobs hold no secret and cannot write

A measure job builds a foreign app: it runs that app's composer and npm scripts, which is code from outside this repository. So the job gets a read-only `GITHUB_TOKEN`, no secret and no credentials in its checkout. It hands its results on as an artifact, and only `collect`, which runs no app code and reads the artifacts as data, gets write access to push them. The matrix itself never pushes.

### The database is a release asset, not a file in git

The sampler database changes with every run, 48 times a day. Committed, each version would stay in the history for good, and git warns at 50 MiB per file and refuses 100 MiB. A release asset is replaced in place and may be up to 2 GiB. The upload goes to a second name first and is renamed afterwards, so the only copy is never deleted before the new one is complete. A run without the asset stops instead of starting an empty database, since an empty one would replace the whole history.

The catalogue is kept the same way: its ETag lets an unchanged catalogue cost one conditional request.

### The branch `data` holds text, written by two workflows

The extract and the results are text that is worth a history: the diff of the extract shows how the store changed, and every run directory is written once and never changed. `catalogue.yml` and `measure.yml` write disjoint paths, so each rebases onto the other's push without a conflict and retries up to five times.

### The site database lives under a directory of its own per build

Pages lets browsers cache a file for 10 minutes. With a fixed name, a cached `config.json` could point to a newer or older database. Each build therefore puts its database under `db/<run id>/` and `config.json` names that path.

## Limits

The limits of GitHub that shape this setup, as documented by GitHub:

| Limit | Value | Where it matters |
|---|---|---|
| File in git | warning above 50 MiB, blocked above 100 MiB | why the database is a release asset |
| Release asset | under 2 GiB each, up to 1000 per release | the database and the catalogue |
| Job on a GitHub-hosted runner | 6 hours | `measure.yml` stops a measurement after 330 minutes, so it still writes its `summary.json` |
| Job matrix | 256 jobs per run | `measure.yml` splits a longer list into runs that follow one another |
| Concurrent jobs, GitHub Free | 20 | `measure.yml` runs at most 8 at once, leaving room for the sampler and the other workflows |
| `GITHUB_TOKEN` | 1000 requests per hour and repository | why the sampler uses `SAMPLER_TOKEN`, see [Scheduling](Scheduling#the-api-budget) |
| GitHub Pages | 1 GB per site, 10 minutes per deployment, 100 GB per month soft bandwidth | the site and its database |

The App Store limits its catalogue strictly, see [[Monitoring the App Store]]. Only the sampler asks it, conditionally; every other workflow reads the copy in the release `catalogue`.
