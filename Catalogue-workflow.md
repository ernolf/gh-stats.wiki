# Catalogue workflow

> [!TIP]
> **TL;DR:** `gh-stats-catalogue.yml` writes the extract of the App Store catalogue to the branch `data` and sends every new or unmeasured version to the [[Measure workflow]]. It also keeps `shipped.json`, the apps the Nextcloud server ships, and dispatches the [[Unlisted workflow]] on a new daily build of master.

## What it does

1. It finds the repository and the tag of each release that is no release asset.
2. It writes the extract `catalogue/releases.jsonl`.
3. It sends the versions to measure as `measure` events.
4. It thins the results with `gh-stats-data-prune` and commits.
5. It updates `shipped.json` and, on a new daily build of master, dispatches the [[Unlisted workflow]].

### The extract

* `catalogue/releases.jsonl` holds one sorted line per release with app id, version, nightly flag, release date and download URL, sorted, so that two extracts compare line by line.
* A stable version, or the newest pre-release of an app without one, that was not in the previous extract is new and goes out as a `repository_dispatch` event of the type `measure`, at most 256 versions per event.
* Nightlies are not sent, since they are replaced under the same version.
* A release [`gh-nc-platforms`](Platform-lists) added to the catalogue, marked there with `"platformOnly": true`, carries `"platform": true` in its line and is never new: it is an older version that shares its ranges with a higher one. It is measured as [what is sent again](#what-is-sent-again) or on request.
* The first extract sends nothing; existing versions are measured by starting `gh-stats-measure.yml` by hand.

### What is sent again

* Every run also sends the newest stable version of each app, or the newest pre-release of an app without one, and that of each of the `MEASURE_LINES` release lines before its newest, when the branch `data` has no complete run for it, whatever its status.
* A run is complete while it holds every result its `summary.json` lists and none of the findings `STALE_FINDINGS` names.
* A version with an incomplete run is sent as well, also one that is not the newest of its line.
* So a run that lost a report, or that still shows a finding an analyser no longer reports, is measured again and replaced on the site.
* These versions go out in one event, the list as the artifact `apps` of the run, since it can exceed what a `repository_dispatch` event carries.

Not sent are:

* a version `gh-stats-measure.yml` gave up on and listed in its issue;
* a version whose check a request removed;
* any version while a measurement runs, since its versions have no result yet.

### Releases that are no release asset

* A release whose download is no release asset, from a host of its own, a package registry or a file in a repository, names no repository the sampler holds.
* Before the versions are sought, [`gh-nc-sources`](Release-sources) finds the repository and the tag of each such release and keeps them as `sources.json` in the release `catalogue`, uploaded again only when an entry changed.
* `gh-nc-appslist` lists such a version under that repository, so it is sent as one of a release asset is.
* Where the App Store lists one tag under several versions, the newest of them is sent for the tag.
* In the same file it keeps the [repository each app is developed in](Release-sources#finding-the-development-repository), which `gh-nc-appslist`, the sampler and the site read from there.
* An app whose development repository is confirmed later is listed under that one from then on, so its versions are measured there once more; the site shows the newest run of a version.

### Shipped apps

The same holds for the apps the server ships, each as a server release ships it:

* An app of the newest release of each server major in the `shipped.json` of the release `catalogue`, the newest pre-release of a major without a release among them, is sent with that server release when no complete run of the release names it.
* An app of the server tree is sent from `nextcloud/server` with its directory.
* `nextcloud/server` itself is sent the same way, once per such server release and for master, since the REUSE result of every app of its tree comes from that run.
* An app of master is sent when no complete run names the build of its daily archive or a later one, the `build` that `shipped.json` keeps and `server_build` in `summary.json`, so each new build of master is measured again.
* An older release of a major is measured on request only.

### Unlisted apps

* An app of the `unlisted.json` of the release `catalogue` whose repository publishes no release tarball, that is no ExApp, which gh-stats does not build, and whose id is no [placeholder](Glossary), as `{{app_id}}` of a template, is sent by its repository, with its directory for an app below the root, and the version of its newest tag, when no complete run of that version names it; gh-nc-appsdiag builds it from that tag.
* A repository without any tag is sent without a version and built from its default branch, which is measured again once the version its `info.xml` declares changes.
* A tool without any tag is sent once more for each branch `stable<major>` of a major the server still ships and built from the head of that branch, which is measured again once its head changes.
* An older tag is measured on request only.
* The lines of the shipped and the unlisted apps come from `gh-stats-measure-lines`, which `gh-stats-measure.yml` reads them from as well.

### Thinning

Before it commits, it thins the results with `gh-stats-data-prune`, so a run started by hand with **Run workflow** cleans up the branch `data` even when the catalogue did not change.

### The list of shipped apps

Last, it runs [`gh-nc-shipped`](Shipped-apps-list) on the `shipped.json` it fetched from the release `catalogue` at the start.

* It lists the apps the server ships from the archives of every release of its maintained majors and of its newest end-of-life major, of the newest pre-release of a major without a release, and of master.
* It uploads the file again only when it changed.
* A release already read is not read again, nor master while its ETag is unchanged, so a run without a new server release and without a new master archive reads none.
* Besides the newest release of each major and master, a run reads at most `SHIPPED_MAX_READS` archives, as one takes about a minute, and leaves the rest to the next run.
* The apps of a new server release therefore go to the measurement with the run after the one that found it.
* When the ETag of master changed, a new daily build, it dispatches `gh-stats-unlisted.yml` after the upload.

## When it runs

* `gh-stats-sampler.yml` dispatches it on every run (see [[Sampler workflow]]).
* On demand through **Run workflow**.
* It has no inputs.

## Commands

```sh
gh workflow run gh-stats-catalogue.yml -R <owner>/gh-stats
```

## What it reads and writes

| Reads | Writes |
|---|---|
| release `catalogue`, branch `data`, the runs of `gh-stats-measure.yml`, the issue of the versions without a result, the server archives, the unlisted apps | `catalogue/releases.jsonl` and the thinned `apps/` on branch `data`, `measure` events, `shipped.json` in release `catalogue` |

* Permissions: `contents: write`, `actions: write`, `issues: read`.
* The variables `MEASURE_LINES`, `MEASURE_PRUNE_LINES` and `STALE_FINDINGS` are described in [Architecture](Architecture#repository-variables).
