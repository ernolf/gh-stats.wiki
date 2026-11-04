# Shipped apps list

> [!TIP]
> **TL;DR:** `gh-nc-shipped` writes the apps the Nextcloud server ships, per server release, to `shipped.json`. It reads only byte ranges of the release archives. `-x` unpacks one app from one archive for `gh-nc-appsdiag -s`, and `-b` reads only the build of one archive.

## Running it

```sh
gh-nc-shipped [-f <file>]
gh-nc-shipped -x <server-version|master> <app-id> <dir>
gh-nc-shipped -b <server-version|master>
```

Writes the apps the Nextcloud server ships to `<file>` as JSON, by default `shipped.json` in the state directory.

The workflow `gh-stats-catalogue.yml` runs it after every extract and keeps the file as an asset of the release `catalogue`, uploaded only when it changed (see [[Catalogue workflow]]).

## Which server releases

* Every release of each major the [maintenance schedule](https://github.com/nextcloud/server/wiki/Maintenance-and-Release-Schedule) lists as supported and of the newest major it lists as end of life, from the tags of `nextcloud/server`.
* Master from the daily archive `latest-master.zip`.
* A major newer than those counts as well: the server tags it from its first beta on, before the schedule lists it. While it has no release, it has its newest pre-release, `37.0.0beta2` or `37.0.0rc1`, from the archive under `prereleases/`, and no older one; alpha sorts before beta and beta before rc.
* The suffix is matched without case, since the tags and the archives spell it `rc` or `RC`, not always alike: the tag `v35.0.0rc2` has the archive `nextcloud-35.0.0RC2.zip`.
* A pre-release of a patch release, `35.0.2rc1`, is not read.
* `latest` marks the newest release of each of these majors and master.
* A release stays in the file once its major has left the schedule, no longer marked as `latest`; a pre-release stays only while it is the newest of a major without a release.

## What it reads of each archive

| File | Gives |
|---|---|
| `core/shipped.json` | the apps it ships; under `alwaysEnabled` the apps that cannot be disabled and under `defaultEnabled` those a new installation enables |
| `version.php` | the server version and, as `build`, its `$OC_Build`, the time the archive was built and the server commit it was built from |
| `appinfo/info.xml` of each app | its name and version |

* Each app of a release is kept as `always`, `default` or `optional`, and as `null` where `core/shipped.json` lacks one of the two lists.
* `restrictable` is `false` for an app whose `<types>` in `appinfo/info.xml` hold a type the server never restricts to groups, `filesystem`, `prelogin`, `authentication`, `logging` or `prevent_group_restriction` (`AppManager::$protectedAppTypes`), and `true` for any other.

### Ranges instead of downloads

* An archive is a zip with its directory at the end, so ranges of the archive read the directory and the files above without downloading the archive: for 35.0.2 that is 7.7 MB of 296 MB.
* Every range is bound to the ETag of the archive, so a file replaced in between fails instead of mixing two archives.

## Where the source of an app is

* An app of the server tree has its source in `nextcloud/server`, at the path `apps/<id>`, at the tag of the release or at master.
* An app with a repository of its own under the owner of the server has that repository at the tag of the server release, or at its default branch for master.
* An app whose source is in neither is left out.

## Shipped since

* The lowest major whose first release, `M.0.0`, or one of the archives read lists an app is the one it is shipped since, for each app of a release marked as `latest`.
* The file keeps the `core/shipped.json` of every `M.0.0`, an empty list where the tag has none, so each one is fetched only once.

## What a run reads again

* A release whose archive the previous file holds is taken over unread, master only while its ETag is unchanged, unless the entry has no `build` yet or an app of it is not yet kept as enabled or not, or as restrictable or not, so a run without a new server release and without a new master archive reads none.
* The newest release of each major and master are read whatever the count; an older release only while the run has read fewer than `SHIPPED_MAX_READS` archives, the newest first, so the rest is left to the next run.
* A major whose newest tag has no archive yet, as a tag can come before it, has the release before it as its newest, and master without an archive keeps its previous entry.

## Unpacking one app: `-x`

`-x` unpacks `apps/<app-id>/` of the archive of one server release, `35.0.2` or `v35.0.2`, also of a pre-release such as `37.0.0rc1`, or of the daily archive of master, into `<dir>/<app-id>/`.

* It prints the URL of the archive, then the `$OC_Build` of its `version.php`: the time the archive was built and the server commit it was built from.
* It reads and writes nothing else.
* The files of an app lie one after the other in the archive, so one range carries all of them, and each file is cut out of it locally.
* [`gh-nc-appsdiag -s`](App-diagnostics#apps-the-server-ships) compares that tree with what the app's source builds.

## The build of one archive: `-b`

`-b` prints the same two lines as `-x` for the archive of one server release or the daily archive of master, and unpacks nothing. [`gh-nc-appsdiag -s`](App-diagnostics#the-server-repository) checks the server repository out at the commit it names.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `SHIPPED_FILE` | `$GH_STATS_DIR/shipped.json` | as `-f` |
| `SERVER_REPO` | `nextcloud/server` | the server repository |
| `SERVER_APPS_OWNER` | the owner of `SERVER_REPO` | the owner of the apps with a repository of their own |
| `SERVER_SCHEDULE_URL` | the page `Maintenance-and-Release-Schedule` of the server wiki | the maintenance schedule |
| `SERVER_DOWNLOAD_URL` | `https://download.nextcloud.com/server` | the download base, with `releases/`, `prereleases/` and `daily/` below it |
| `SHIPPED_MAX_READS` | `5` | the archives a run reads besides the newest of each major and master |
