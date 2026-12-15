# Site workflow

> [!TIP]
> **TL;DR:** `gh-stats-site.yml` builds the site database with `gh-stats-site-db`, adds the libraries of the page from the npm registry and deploys everything to GitHub Pages. The sampler dispatches it after every database upload.

## What it does

* It builds the site database with `gh-stats-site-db` from:
  * the sampler database;
  * the catalogue;
  * the shipped and the unlisted apps;
  * the sources of the releases that are no release asset;
  * the results on the branch `data`.
* It adds sql.js, uPlot, marked and DOMPurify from the npm registry, each checked against its integrity.
* It deploys everything to GitHub Pages, in up to three tries, see [Retries of the deployment](#retries-of-the-deployment).
* It checks that GitHub Pages serves this build, see [Check of the deployment](#check-of-the-deployment).
* `config.json` names the versions of these libraries and of the tools from both `tools.json`, which the page shows under **Built with**.
* Nothing of it is committed.

### Results left out

* A measurement result jq cannot read is left out of the database, so one file does not stop the site.
* Its `report` job names every one left out in one open issue titled **Measurement results the site leaves out**, labelled `appsdiag` and assigned to the owner of the repository.
* It comments there when the list changes, so a notification goes out only then.
* It closes the issue once a build leaves nothing out.

The details are in [[Site build]].

### Site size

* The `build` job sums the sizes of the files of the site.
* The `report` job keeps the issue **The site nears the size Pages serves** with that sum: `warn` from `SITE_SIZE_WARN`, `alarm` from `SITE_SIZE_ALARM`, closed by the first build below `SITE_SIZE_WARN`, see [[Warnings and alarms]].
* It runs as well when the report of the results left out fails.

### Retries of the deployment

* The `deploy` job deploys through the REST API of GitHub Pages, with a build version unique for each try: `<commit>-<run id>-<run attempt>-<try>`.
* `actions/deploy-pages` takes the commit as build version, so every build of one commit shared it. GitHub Pages then reported earlier deployments as done while it served none of the new ones ([#567](https://github.com/ernolf/gh-stats/issues/567)).
* GitHub Pages sometimes keeps a deployment in `syncing_files` for long, while the same artifact goes through on a later try within minutes.
* Each try therefore waits 4 minutes at most and cancels the deployment when the time runs out, or when GitHub Pages fails to answer 10 status requests. A status that ends the deployment ends the try at once.
* The next try starts after a pause of 30 seconds. The job fails only when the third try fails.

### Check of the deployment

* GitHub Pages has reported a deployment as done that it never served.
* The `verify` job asks the site itself: every 30 seconds it fetches `config.json` until it names the database of this run, then checks that the database answers.
* If it does not within 15 minutes, the run fails. The cache of GitHub Pages keeps `config.json` for up to 10 minutes.
* Each try is logged with what the site and its cache answered, and the job summary lists them as a table.
* Before that it logs the status GitHub Pages reports for the build version of this run.

## When it runs

* `gh-stats-sampler.yml` dispatches it after every database upload (see [[Sampler workflow]]).
* On demand through **Run workflow**.
* It has no inputs.

## Commands

```sh
gh workflow run gh-stats-site.yml -R <owner>/gh-stats
```

## What it reads and writes

| Reads | Writes |
|---|---|
| releases `catalogue`, `sampler-db` and `security`, branch `data`, the variables `SITE_SIZE_WARN` and `SITE_SIZE_ALARM` | GitHub Pages, the issue of the results left out, the issue of the site size, the labels `appsdiag`, `warn` and `alarm` where the repository lacks them |

* Permissions: `contents: read`; only its `deploy` job has `pages: write` and `id-token: write`, its `report` job `issues: write`, and its `verify` job `pages: read` and `deployments: read`.
* Each build puts its database under `db/<run id>/`, see [Architecture](Architecture#the-site-database-lives-under-a-directory-of-its-own-per-build).
