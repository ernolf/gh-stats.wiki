# Unlisted workflow

> [!TIP]
> **TL;DR:** `gh-stats-unlisted.yml` runs `gh-nc-unlisted` once a day and keeps `unlisted.json`, the Nextcloud apps that are neither in the App Store catalogue nor shipped by the server, in the release `catalogue`.

## What it does

It runs [`gh-nc-unlisted`](Unlisted-apps-list):

1. It fetches `apps.json`, `appapi_apps.json`, `shipped.json` and the `unlisted.json` of the previous run from the release `catalogue`, and with `UNLISTED_ORGS` also `unlisted-orgs.json.gz.enc`, which it decrypts.
2. It lists the apps that are neither in the catalogue nor shipped by the server.
3. It marks those of the repositories `UNLISTED_TOOLS` names as templates and developer tools.
4. It uploads `unlisted.json` again, also after a listing that left out a list entry of the wrong form; that run fails afterwards (see [Include, exclude, tools](Unlisted-apps-list#include-exclude-tools)).
5. With `UNLISTED_ORGS`, it encrypts and uploads `unlisted-orgs.json.gz.enc` again.

* A repository not pushed since the previous run is taken over unread.
* Once the first runs, which read at most `UNLISTED_MAX_READS` repositories each, have read every repository, a run reads only those that changed.
* Every run also asks the code search of GitHub for further owners and scans them (see [The code search](Unlisted-apps-list#the-code-search)).
* The listings and the search on GitHub run with the secret `UNLISTED_TOKEN`, without it with `GITHUB_TOKEN`; the clones need no token.
* Every run reports in a notice how much of the core and GraphQL limits of that token was used while it listed; with `UNLISTED_TOKEN` this counts what else its user did meanwhile.
* The concurrency group `unlisted` keeps two runs apart.

## The members of organisations

Without `UNLISTED_ORGS`, an app of an owner neither the catalogue nor the code search names is found only after that owner is entered in `UNLISTED_INCLUDE`. With it, every run scans the members of the organisations it names as well, so the next run finds a new app of one of them.

1. Create a personal access token (classic) with the scope `read:org` only, as a user that belongs to the organisations, and store it as the repository secret `UNLISTED_TOKEN`.
2. Create the variable `UNLISTED_ORGS` with the organisations, as `org` or `host/org` (see [Repository variables](Architecture#repository-variables)).

* The token lists every member of an organisation its user belongs to, and the public members of another.
* With it, the listings draw from the limits of its user instead of those of `GITHUB_TOKEN`.
* Without it, `UNLISTED_ORGS` is left out, and the run says so in a warning.
* The repositories of a member are in `unlisted.json` once one of them has an app.
* Until then they are kept in `unlisted-orgs.json.gz.enc`, encrypted with the token, since they would tell who is a member.
* A new token does not decrypt that file, so the next runs read those repositories again.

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
| release `catalogue`, the repositories of the owners the catalogue, the shipped apps and the code search of GitHub name and of the members of the organisations `UNLISTED_ORGS` names | `unlisted.json` and `unlisted-orgs.json.gz.enc` in release `catalogue` |

* Permissions: `contents: write`, the secret `UNLISTED_TOKEN`.
* The variables `UNLISTED_EXCLUDE`, `UNLISTED_INCLUDE`, `UNLISTED_ORGS` and `UNLISTED_TOOLS` are described in [Architecture](Architecture#repository-variables).
