# App diagnostics

> [!TIP]
> **TL;DR:** `gh-nc-appsdiag <owner/repo> <version>` clones a Nextcloud app, runs the [ncmake](https://github.com/ernolf/ncmake) analysers on it and compares its build with the tarball the App Store ships. `-a` runs unattended, `-l <file>` works through a list that `gh-nc-appslist` writes. Results go to `~/Projekte/appstorestats/logs/`.

The download numbers say how much an app is used. Two further tools look at the release itself: what it is built from, and whether what the App Store ships matches what its source builds.

* **`gh-nc-appsdiag`** takes one Nextcloud app, clones it, runs the [ncmake](https://github.com/ernolf/ncmake) analysers on it and compares the tree its build stages with the tarball the App Store hands out for that version. It works on any app, whether or not the app was ever built with ncmake.
* **`gh-nc-appslist`** writes the list of apps for a batch run of `gh-nc-appsdiag`, from the same App Store catalogue the sampler's [target list](Monitoring-the-App-Store) comes from.

> [!WARNING]
> `gh-nc-appsdiag` builds third-party code with ncmake. The build installs each app's npm and composer dependencies and runs its build scripts. Run it on a machine or VM meant for that, not on a production server.

## Pages on app diagnostics

| Page | What it covers |
|---|---|
| **[[Diagnostic targets]]** | the make targets a run offers, what each one answers, which keep a JSON result |
| **[[Release comparison]]** | the staged tree against the App Store tarball, by kind and class |
| **[[Run results]]** | the run directory and `summary.json` |
| **[[Batch runs]]** | `-a`, `-l` and the app list of `gh-nc-appslist` |
| **[[Release sources]]** | `gh-nc-sources`, the repository and tag of a release that is no release asset |
| **[[Security findings]]** | the security targets, `gh-stats-security` and the stages of a finding |
| **[[Private site copy]]** | `gh-stats-security-site`, the site with the security results in it |
| **[[App diagnostics variables]]** | every variable of `gh-nc-appsdiag` and `gh-nc-appslist` |

## Requirements and setup

`gh-nc-appsdiag` needs `git`, `curl`, `jq`, `gh`, `make` and `rsync`, plus whatever ncmake needs to build an app: podman or docker, or `composer` and `npm` on the `PATH` with `RUNTIME=bare`. `gh-nc-appslist` needs `jq` and calls `gh-nc-appstore-targets`, so both must be installed. [[Installation]] has the commands.

Both tools work in one base directory, by default `~/Projekte/appstorestats`:

| Path | Holds | Variable |
|---|---|---|
| `<base>/checkouts/<repo>/` | the clone of the app under test, a throwaway; `<repo>@<dir>/` for an app [below the root](#apps-below-the-repository-root) | `NC_APPSDIAG_CHECKOUTS` |
| `<base>/logs/` | the results, which outlive the checkouts | `NC_APPSDIAG_LOGS` |
| `<base>/apps-all.txt` | the list written by `gh-nc-appslist` | `APPLIST_FILE` |

`NC_APPSDIAG_DIR` moves the base directory and with it all three.

## Diagnosing one app

```
gh-nc-appsdiag <url|[host/]owner/repo>[:<dir>] [version]
```

* `https://github.com/nextcloud/calendar`, `git@github.com:nextcloud/calendar.git` and `nextcloud/calendar` all name the same app.
* A repository on another host is named by its URL or as `host/<path>`, such as `codeberg.org/owner/repo`, or `gitlab.com/group/subgroup/repo` for one in nested groups, and is cloned from that host.
* Without a version, the tool asks along the way; with one, it measures exactly that release.

### The steps of a run

1. **Clone.** The app is cloned into the checkout directory. An existing checkout is offered for removal and cloned afresh. Code kept in submodules is part of the release like any other file, so an app with a `.gitmodules` gets its submodules initialised at the commits the checked-out tree records, after the clone and again after every tag checkout. Where that fails, the run goes on and `console.log` says `submodules: not initialised`. Before a tag is checked out, the submodules of the tree at hand are removed, since one of them can be a tracked directory at that tag.
2. **Version.** Which tag is checked out:
   * With a version on the command line, its tag is checked out before anything is read, and a missing tag ends the run rather than measuring the default branch.
   * The tag is the one the App Store download URL of that version names (`https://github.com/<owner>/<repo>/releases/download/<tag>/…`), also for an app [`gh-nc-sources`](Release-sources#finding-the-development-repository) confirmed is developed in this repository while the release is downloaded from another one.
   * For a download that is no release asset it is the tag [`gh-nc-sources`](Release-sources) found for that version, read from `SOURCES_CACHE`.
   * The store keeps one nightly per app, and it can carry the version of a stable release. The stable release is what was shipped, so the nightly counts only for a version the store has as nightly alone.
   * For a version the store does not ship, it is `v<version>` or `<version>`, else the one tag whose version, read from its first digit on as `gh-stats` reads it, is this one, such as `v.<version>` or `<component>-v<version>`.
   * Without a version, the tool lists the newest tags that name a version, by the pattern and in the order [`gh-nc-unlisted`](Unlisted-apps-list) keeps them with (12 by default, `TAG_MENU_MAX`), and marks each one the App Store has a tarball of. The offered answer is the newest such tag; `0` keeps the default branch, which then has nothing to be compared against.
   * A repository without such a tag is measured as its default branch.
   * The version of the run is the one asked for, else that of the tag picked, else the one `appinfo/info.xml` declares. It names the run directory and picks the App Store release and the tarball compared, also where `info.xml` declares another: an app that sets its version only when it builds a release declares the same placeholder in every tag.
3. **Inventory.** What the app states about itself before ncmake sees it: which build files it has (`package.json`, lock files, bundler configs, `composer.json`, `krankerl.toml`, `.gitmodules`, an own `GNUmakefile`, `makefile` or `Makefile` and more), which of those build files make reads and of which kind it is, whether `js/`, `dist/`, `vendor/` and similar directories are committed or ignored, the app id, version and the `min-version` and `max-version` bounds from `appinfo/info.xml`, and the npm scripts and engines.
4. **Stub.** On confirmation, the ncmake [bootstrap stub](https://github.com/ernolf/ncmake/blob/main/bootstrap/GNUmakefile) is added as `GNUmakefile`.
   * GNU make reads the first of `GNUmakefile`, `makefile` and `Makefile` it finds, so the stub is read before any build file of the app, and an own `makefile` or `Makefile` stays where it is.
   * Only an own `GNUmakefile` has to make room: it is moved aside to `GNUmakefile.orig`, unless it is the stub byte for byte, as in an app that commits the stub under that name; then it stays in place.
   * A copy of every own build file is kept beside the results, except one that is the stub byte for byte.
   * `make dev-init` then fetches the developer modules that carry the analysers.
   * The tool compares the stub and the ncmake files in the cache with the tree of ncmake's main branch, after `make dev-init` and again at the end of the run, and records the head of main as the ncmake ref only when all of them match it.
   * Nothing tracked goes missing, except where an own `GNUmakefile` was moved: every target that reads the tracked files then reports it as an uncommitted change.
   * `make reuse` lints the tree as the app has it. For its run the stub is taken out again, an own `GNUmakefile` is back in place, and make reads the stub from outside the checkout; afterwards the stub is back. Otherwise the stub would count as one more file, with a license of its own, MIT, whose text an app under another license does not ship. A stub the app commits is the app's own and counts.
5. **Targets.** Each target is offered in turn: `y` runs it, `n` skips it, `q` stops asking. Every target runs on an empty answer except `help`, which only lists targets and has to be said yes to. A failing target is a result, not the end of the run. See [[Diagnostic targets]].
6. **Release comparison.** On confirmation, the tarball of this version is fetched and compared with what `make dist` stages. See [[Release comparison]].
7. **Clean-up targets.** `clean` and `dist-clean` are offered last, because both remove what the comparison reads.
8. **Free targets.** Any further target can be typed, `ARGS=` included, one per line, until an empty line.
9. **Summary.** Exit code and duration of every target, and the location of the results. The checkout is then offered for removal; the results stay in either case.

### Reading the output

Every line `gh-nc-appsdiag` writes itself, on the screen or in `console.log`, starts with `appsdiag: `: the prompts, the `=====` and `-----` lines around each target, the inventory, the release comparison and the summary.

* A warning reads `appsdiag: WARNING: `, an error `appsdiag: ERROR: `.
* A line without the prefix is the output of make or of a tool it runs.

## Apps below the repository root

Some repositories keep their app in a subdirectory, or several apps side by side.

* When the checkout has no `appinfo/info.xml` at its root, the tool looks for the apps below it, at any depth: every tracked `appinfo/info.xml` that declares a `<nextcloud>` dependency is one, so an ownCloud variant of the same app beside it is not.
* The run that found them measures nothing itself. Each app is measured in a run of its own, one after the other, as `<owner>/<repo>:<dir>` with the version given for the repository.
* Each of these runs clones the first checkout locally instead of GitHub again, into `<checkouts>/<repo>@<dir>/` with every `/` in `<dir>` turned into `-`, so one app's build never meets another's.
* Ctrl-C ends the remaining apps too; otherwise the exit code is that of the last app that failed.

`:<dir>` after the repository measures one of those apps directly, with the directory relative to the repository root:

```
gh-nc-appsdiag owner/repo:path/to/app 1.2.0
```

A run ends when that directory has no `appinfo/info.xml`. The tag is the repository's; the version, the App Store release and the results are the app's. Where the GitHub release of the tag carries a tarball for each app, the [comparison](Release-comparison) takes the one whose name contains the app id.

## Apps the server ships

```
gh-nc-appsdiag -s <server-version|master> <url|owner/repo>[:<dir>]
```

An app the Nextcloud server ships reaches its users in the server release archive, not through the App Store, so `-s` measures it as a server release ships it.

* **Naming.** The app is named as [`gh-nc-shipped`](Shipped-apps-list) lists it: `nextcloud/server:apps/<id>` for an app of the server tree, the app's own repository for one that has its own.
* **Pre-releases.** A pre-release counts as a release, `36.0.0rc1` as well as `36.0.0beta2`. The suffix of a pre-release is matched without case, since the server and an app's repository spell it `rc` or `RC`, not always alike, and the run takes the spelling of the server tag, which is the one `shipped.json` names the release by.
* **Checkout of a release.** The checkout is the tag of the server release, `v35.0.2` for `35.0.2`, in either repository.
* **Checkout of master.** It is the commit the daily archive was built from. The `$OC_Build` in `version.php` of the archive holds the time of the build and the server commit, and an app of the server tree is checked out at that commit.
* **Master, app with its own repository.** The archive records no commit of such an app, so of the first-parent commits of its default branch up to the time of the build, the newest whose files are those of the archive, compared by blob id wherever the commit tracks them, is checked out. Of the newest `SERVER_BUILD_CANDIDATES` commits up to that time, the one with the fewest files that differ is taken if none matches, with a warning.
* No tag is offered, and a version on the command line ends the run.

The targets run as for any other app. The [comparison](Release-comparison) holds what `make dist` stages against `apps/<id>/` of the archive of that server release, or of the daily archive `latest-master.zip`, which `gh-nc-shipped -x` unpacks from a single range of the archive before anything else is read, so the commit is chosen against the same archive the comparison reads. Of the archive only the name is recorded, as the tarball, and no size, since the archive holds the whole server.

With `-a`, `-s` applies to every app of the batch.

### The server repository

```
gh-nc-appsdiag -s <server-version|master> nextcloud/server
```

`nextcloud/server` without a directory measures the server repository itself. It is the REUSE project of every app of its tree, so its run gives their REUSE result.

* **Checkout.** The tag of the server release, or for master the commit the `$OC_Build` of the daily archive names, which `gh-nc-shipped -b` reads. The apps of master are measured at the same commit.
* **Targets.** No app is measured and nothing is unpacked. The run takes `NC_APPSDIAG_SERVER_TARGETS` in place of the target list and `NC_APPSDIAG_SERVER_SECURITY_TARGETS` in place of the security targets (see [[App diagnostics variables]]).
* **Apps of the server tree.** Their runs leave out `reuse`, and the site takes their REUSE result from this run (see [[Checks and findings]]).

## Apps without releases

```
gh-nc-appsdiag -b <branch> <url|[host/]owner/repo>[:<dir>]
```

A tool without releases, such as one with a branch `stable<major>` per server major, is measured with `-b` at the head of that branch.

* The branch is cloned with its history, as the default branch is.
* No tag is offered, and a version on the command line ends the run; `-b` and `-s` exclude each other.
* The run directory is `branch-<branch>`, since the head moves on under the version its `info.xml` declares.

With `-a`, `-b` applies to every app of the batch.
