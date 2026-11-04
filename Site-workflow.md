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
* It deploys everything to GitHub Pages.
* `config.json` names the versions of these libraries and of the tools from both `tools.json`, which the page shows under **Built with**.
* Nothing of it is committed.

### Results left out

* A measurement result jq cannot read is left out of the database, so one file does not stop the site.
* Its `report` job names every one left out in one open issue titled **Measurement results the site leaves out**, labelled `appsdiag` and assigned to the owner of the repository.
* It comments there when the list changes, so a notification goes out only then.
* It closes the issue once a build leaves nothing out.

The details are in [[Site build]].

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
| releases `catalogue`, `sampler-db` and `security`, branch `data` | GitHub Pages, the issue of the results left out |

* Permissions: `contents: read`; only its `deploy` job has `pages: write` and `id-token: write`, and its `report` job `issues: write`.
* Each build puts its database under `db/<run id>/`, see [Architecture](Architecture#the-site-database-lives-under-a-directory-of-its-own-per-build).
