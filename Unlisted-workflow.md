# Unlisted workflow

> [!TIP]
> **TL;DR:** `gh-stats-unlisted.yml` runs `gh-nc-unlisted` once a day and keeps `unlisted.json`, the Nextcloud apps that are neither in the App Store catalogue nor shipped by the server, in the release `catalogue`.

## What it does

It runs [`gh-nc-unlisted`](Unlisted-apps-list):

1. It fetches `apps.json`, `appapi_apps.json`, `shipped.json` and the `unlisted.json` of the previous run from the release `catalogue`.
2. It lists the apps that are neither in the catalogue nor shipped by the server.
3. It marks those of the repositories `UNLISTED_TOOLS` names as templates and developer tools.
4. It uploads `unlisted.json` again, also after a listing that left out a list entry of the wrong form; that run fails afterwards (see [Include, exclude, tools](Unlisted-apps-list#include-exclude-tools)).

* A repository not pushed since the previous run is taken over unread.
* Once the first runs, which read at most `UNLISTED_MAX_READS` repositories each, have read every repository, a run reads only those that changed.
* The listings on GitHub run with `GITHUB_TOKEN`, the clones need no token.
* Every run reports in a notice how much of the core and GraphQL limits of the token it used.
* The concurrency group `unlisted` keeps two runs apart.

## When it runs

* Once a day, dispatched by `gh-stats-catalogue.yml` on a new daily build of master (see [[Catalogue workflow]]).
* On demand through **Run workflow**.
* It has no inputs.

## Commands

```sh
gh workflow run gh-stats-unlisted.yml -R <owner>/gh-stats
```

## What it reads and writes

| Reads | Writes |
|---|---|
| release `catalogue`, the repositories of the owners the catalogue and the shipped apps name | `unlisted.json` in release `catalogue` |

* Permissions: `contents: write`.
* The variables `UNLISTED_EXCLUDE`, `UNLISTED_INCLUDE` and `UNLISTED_TOOLS` are described in [Architecture](Architecture#repository-variables).
