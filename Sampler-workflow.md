# Sampler workflow

> [!TIP]
> **TL;DR:** `gh-stats-sampler.yml` runs the sampler on GitHub's runners every 30 minutes, dispatched from a cron on a host. It keeps the catalogue and the database as release assets, dispatches the catalogue extract and the site build. It needs the secret `SAMPLER_TOKEN` and a seeded `sampler-db` release.

## What it does

Instead of cron on a host, the workflow `.github/workflows/gh-stats-sampler.yml` runs the sampler on GitHub's runners. A run:

1. restores the catalogue, with the `sources.json` that names the development repositories, and fetches the App Store catalogue;
2. adds the releases `apps.json` leaves out with `gh-nc-platforms` (see [[Platform lists]]) and derives the targets with `gh-nc-appstore-targets` (see [[Monitoring the App Store]]);
3. keeps each changed file of the catalogue;
4. dispatches the extract of the catalogue, [[Catalogue workflow]], also when nothing changed, since the catalogue may hold versions that were never measured;
5. restores the database, samples with `gh-release-sampler`;
6. thins the database with `gh-stats-prune --in-place` (see [[Thinning the database]]);
7. stores it with `gh-stats-db`, which backs it up first (see [[Keeping the database]]);
8. dispatches the build of the [[Web interface]], [[Site workflow]].

* Only `apps.json` goes into the extract: an ExApp is not built, so it is never measured.
* The concurrency group `sampler` lets a running sample finish and upload before the next one restores the database.

## When it runs

* The workflow has no `schedule` trigger: in this repository a schedule never started a single run.
* It starts on `workflow_dispatch` only, every 30 minutes from a cron on a host (step 6 of [Setting it up](#setting-it-up)) and on demand through **Run workflow**.
* It has no inputs.

## What it writes

A runner keeps nothing between runs, so what has to survive lives as assets of prereleases of the repository:

| Release | Assets | Created by |
|---|---|---|
| `catalogue` | `apps.json`, `appapi_apps.json`, `categories.json`, each with its `.etag` | the workflow, on its first run |
| `catalogue` | `platforms.json` | the workflow, on its first run (see [[Platform lists]]) |
| `catalogue` | `shipped.json` | `gh-stats-catalogue.yml`, on its first run (see [[Catalogue workflow]]) |
| `catalogue` | `sources.json` | `gh-stats-catalogue.yml`, on its first run (see [[Release sources]]) |
| `catalogue` | `unlisted.json` | `gh-stats-unlisted.yml`, on its first run (see [[Unlisted workflow]]) |
| `catalogue` | `unlisted-orgs.json.gz.enc` | `gh-stats-unlisted.yml`, on its first run with `UNLISTED_ORGS` (see [[Unlisted workflow]]) |
| `sampler-db` | `downloads.sqlite.zst` | you, once (see below) |
| `sampler-db` | `tools.json` | the workflow |
| `sampler-db-backup` | `downloads-<UTC time>.sqlite.zst`, the backups of the database | the workflow, on its first upload of the database |
| `security` | `security-overdue.json` | `gh-stats-security.yml`, on its first run (see [Security findings](Security-findings#the-stages-of-a-finding)) |

* Each file of the catalogue is fetched with the ETag of its last answer and uploaded again only when its content changed, since GitHub Pages answers with another ETag on each of its hosts.
* `apps.json` is uploaded with the releases `gh-nc-platforms` added, also when only a platform list changed; `apps.json.etag` stays the ETag of the answer of `APPSTORE_API_URL`.
* A run in which the platform lists cannot be read warns and samples with the catalogue as it is.
* `bin/gh-stats-db` restores and stores the database, here and wherever a workflow reads or writes it (see [[Keeping the database]]).
* A run that reported failed requests still uploads what it sampled.
* After the upload, `tools.json` records the versions of GitHub CLI, curl, OpenSSL, jq, sqlite3, zstd and git the run sampled with, uploaded only when one of them changed; the site lists them under **Built with**.

## Progress of a run

The step **Sample** takes 10 to 16 minutes for the App Store targets.

* Before the first request it names the repositories it samples, those it only asks for their name, the API requests the run needs at most and the budget left.
* Then it writes a line every `SAMPLER_PROGRESS` seconds (default 60):

```
progress: 1210 of 2950 repositories, 2468 requests (2101 answered 304), 0 failed, 4389 API requests left
```

* The repositories count both kinds.
* The failed requests are those that got neither a 200, a 304 nor a 404.
* The budget is the one the last GitHub answer named, so a progress line costs no request.
* A run that hangs stops writing them.

## Setting it up

1. Create a personal access token (classic) without scopes and without expiry, and store it as the repository secret `SAMPLER_TOKEN`.
   * The `GITHUB_TOKEN` of a workflow is limited to 1000 requests per hour and repository, too few for the App Store targets.
   * The token draws from the 5000 per hour of its account, shared with every other sampler of that account (see [The API budget](Scheduling#the-api-budget)).
   * Every request is conditional and a run starts only when the remaining budget covers it, so two runs per hour fit.
2. Optionally, create the Actions variable `SAMPLER_TARGETS` (**Settings** → **Secrets and variables** → **Actions** → **Variables**) with the hand-curated targets, as owners or `[host/]owner/repo` slugs separated by spaces or line breaks. Without it, the sampler samples only the App Store targets.
3. Optionally, create the Actions variable `APPSTORE_API_URL` with the base URL of a mirror of the App Store API, such as `https://ernolf.github.io/mirror/appstore/api/v1/`, from which the catalogue and the platform lists are read. Without it, both come from `apps.nextcloud.com`. With a mirror that keeps a `manifest.json`, also create `CONDITIONAL_REQUEST_CHECK` with the value `manifest`; without it, `header` asks for each list with `If-None-Match` (see [Platform lists](Platform-lists#which-lists-it-reads)).
4. Seed the database from an existing one. The workflow never starts an empty database: without an intact copy in either release the run stops with an error.

   ```sh
   gh-stats-prune -o /var/tmp/downloads.sqlite
   zstd -19 -T0 /var/tmp/downloads.sqlite -o /var/tmp/downloads.sqlite.zst
   gh release create sampler-db /var/tmp/downloads.sqlite.zst -R <owner>/gh-stats --prerelease --title "Sampler database" --notes "The sampler database, kept by the sampler workflow between runs."
   ```

5. Start the first run with `gh workflow run gh-stats-sampler.yml -R <owner>/gh-stats`.
6. Dispatch the workflow from cron on a host whose `gh` is authenticated for the repository, for example with a drop-in `/etc/cron.d/gh-stats-sampler`:

   ```
   17,47 * * * * root gh workflow run gh-stats-sampler.yml -R <owner>/gh-stats >/dev/null 2>&1
   ```

   * A dispatch that fails is lost, so a wrapper that repeats a failed command a few times is worth putting in front of `gh`.
   * A run that is still going when the next one is dispatched finishes first; the next one waits.

## Querying the series locally

Download and unpack the current database:

```sh
gh release download sampler-db -R <owner>/gh-stats -p downloads.sqlite.zst && zstd -d downloads.sqlite.zst
GH_STATS_DB=./downloads.sqlite gh-stats
```
