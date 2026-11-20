# Batch runs

> [!TIP]
> **TL;DR:** `gh-nc-appslist` writes the list of apps, `gh-nc-appsdiag -l <file>` works through it unattended. `-a` answers every question with its default. The batch summary goes to `batch-<timestamp>.txt` and `.json` in the log directory.

## Running a batch

```
gh-nc-appsdiag -a [-l <file>] [<url|[host/]owner/repo>[:<dir>] [version]] ...
```

* With `-a` nothing is asked: every question takes its offered answer.
* The newest tag the App Store ships is measured, every target except `help` runs, and the release material and the checkout are removed afterwards.
* Any number of apps can follow, each optionally with a version.
* `-l <file>` reads more from a list, one app per line with an optional version after it, `#` starting a comment. `-l` implies `-a`.
* A single app can also run unattended with `NC_APPSDIAG_AUTO=1`.

### How the apps run

* The apps run one after the other, each in a process of its own, so an app that fails does not end the batch; Ctrl-C does.
* Every app runs make with `KEEP=1`, so ncmake's idle clean-up leaves the container images in place from one app to the next.
* At the end, also after Ctrl-C, `make image-clean OWN=1` removes the images ncmake pulled itself, while those that were on the host before stay.
* A single app run without `-a` leaves the clean-up to ncmake.

### The batch summary

The batch summary goes to two files in the log directory:

* `batch-<timestamp>.txt` with one line per app, and for a repository with its apps below the root one line for each, named `[<host>/]<owner>/<repo>:<dir>`:
  * exit code, seconds and the targets that failed;
  * followed in brackets by the build file make read before the stub and its kind, such as `[Makefile: foreign]`;
  * for a run that did not get to the end, the line starts with its status and the reason, or the exit code where there is no reason;
  * where images were removed, a last line counts them and names the space freed.
* `batch-<timestamp>.json` with the same and the run directory of each app.

## The app list: `gh-nc-appslist`

```
gh-nc-appslist [-f] [-s <year>] [-L <n>] [-o <file>|-]
```

`gh-nc-appslist` writes one line per repository: the repository an app is developed in, as `host/<path>` for one on another host, and the newest stable version the App Store ships for it, or the newest pre-release of an app without one.

```
# App Store, ebtb source, releases since 2025, 2026-10-03: 564 repositories
nextcloud/calendar 6.6.2
nextcloud/cookbook 0.11.10
...
```

| Option | Effect |
|---|---|
| `-o <file>` | write to `<file>` instead of `<base>/apps-all.txt`; `-` writes to stdout |
| `-f` | replace an existing file |
| `-s <year>` | the cutoff year, by default last year |
| `-L <n>` | also list the newest version of each of `<n>` older release lines |

The list is meant to be trimmed by hand before `gh-nc-appsdiag -l` works through it, so an existing file is only replaced with `-f`.

### Which repositories qualify

* `gh-nc-appstore-targets` decides, with the same rules as for the sampler: releases downloaded from GitHub, Forgejo or Gitea, the newest one from the cutoff year or later.
* Nightlies and versions with a suffix such as `-beta.1` or `-rc.1` do not count as stable.
* An app without a stable release counts with its newest pre-release, the newest version anyone can install; a nightly never counts.
* Of each app only the newest of them counts: an app that moved to another repository keeps its old releases in the catalogue, and the repository it left drops out of the list.
* Where several apps come from one repository, the newest version among them stands for it.
* A repository without a single release that counts is left out.

### Older release lines: `-L`

With `-L <n>` a repository also gets a line for the newest stable version of each of the `<n>` release lines before its newest; a release line is the major.minor of a version. With 0.7.5, 0.7.6, 0.8.0 and 0.8.1 in the catalogue, `-L 1` lists 0.8.1 and 0.7.6.

## Release repositories

Some apps are developed in one repository and publish their releases from another; the App Store then points at the release repository. Some organisations publish their releases from a separate release repository, so that the Actions secrets a release needs are not stored in the repository where many people contribute code.

* The release repository carries the same tags on the same commits, so `gh-nc-appsdiag` could measure either.
* The list names the repository the app is **developed** in: that is where its issues go and where its earlier runs were logged.
* **Before:** a variable named the release repositories by hand, and the development repository was taken from the issue tracker or the website of the app, unverified.
* **Now:** [`gh-nc-sources`](Release-sources#finding-the-development-repository) finds and confirms it for every app, and the list reads it from `developed` in `SOURCES_CACHE`.
* An app without a confirmed development repository is listed under the repository its release is downloaded from, and so is every app when there is no `sources.json`.

## Releases that are no release asset

A release downloaded from a host of its own, from a package registry or as a file in a repository names no repository the targets hold.

* `gh-nc-appslist` lists it under the repository [`gh-nc-sources`](Release-sources) found for it in `SOURCES_CACHE`, by default `sources.json` beside `APPSTORE_CACHE`.
* The host comes in front unless it is GitHub.
* It is listed as long as the newest such release of the app is from the cutoff year or later.
* A release that repository has no tag for is listed too, and measured from its tarball (see [[Release comparison]]).
* Without the file no such release is listed.

### Several versions from one tag

Some apps build several App Store versions from one tag. Where the App Store lists one tag under several versions, the newest of them stands for the tag, so the tag is measured once, and the site shows that result for every version built from it. With 2026.10.10 and 2026.10.20 both built from the tag 2026.10.0, the list names 2026.10.20.

## Where the catalogue comes from

`gh-nc-appslist`:

* reads the App Store catalogue through the same `APPSTORE_*` variables as [`gh-nc-appstore-targets`](Monitoring-the-App-Store#where-appsjson-comes-from);
* with the `appdata` source needs `APPSTORE_APPDATA_FILE`; deriving the path through `APPSTORE_OCC` is not supported here;
* takes the `gh-nc-appstore-targets` command from `APPSTORE_TARGETS`, if it is not on the `PATH`.

`gh-nc-appsdiag` reads the catalogue through the same `APPSTORE_*` variables and, like `gh-nc-appslist`, never asks the App Store for it, which rate-limits its catalogue strictly. `APPSTORE_SOURCE` picks the copy:

| `APPSTORE_SOURCE` | Reads |
|---|---|
| `download` | `APPSTORE_CACHE`, the file `gh-nc-appstore-targets` keeps |
| `appdata` | `APPSTORE_APPDATA_FILE` |
| `ebtb` | the catalogue `nc-apps` keeps, through its database `APPSTORE_EBTB_DB` |

* The file is looked up again on every read, so a batch picks up what `nc-apps` refreshes while it runs.
* Keeping that copy current is up to the source: a batch that runs for many hours with the `ebtb` source wants `nc-apps` run every half hour or hour meanwhile, otherwise a release published during the batch stays unmarked in the tag list.
