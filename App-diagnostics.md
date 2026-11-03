# App diagnostics

The download numbers say how much an app is used. Two further tools look at the release itself: what it is built from, and whether what the App Store ships matches what its source builds.

* **`gh-nc-appsdiag`** takes one Nextcloud app, clones it, runs the [ncmake](https://github.com/ernolf/ncmake) analysers on it and compares the tree its build stages with the tarball the App Store hands out for that version. It works on any app, whether or not the app was ever built with ncmake.
* **`gh-nc-appslist`** writes the list of apps for a batch run of `gh-nc-appsdiag`, from the same App Store catalogue the sampler's [target list](Monitoring-the-App-Store) comes from.

> [!WARNING]
> `gh-nc-appsdiag` builds third-party code with ncmake. The build installs each app's npm and composer dependencies and runs its build scripts. Run it on a machine or VM meant for that, not on a production server.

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

`https://github.com/nextcloud/calendar`, `git@github.com:nextcloud/calendar.git` and `nextcloud/calendar` all name the same app. A repository on another host is named by its URL or as `host/<path>`, such as `codeberg.org/owner/repo`, or `gitlab.com/group/subgroup/repo` for one in nested groups, and is cloned from that host. Without a version, the tool asks along the way; with one, it measures exactly that release.

A run goes through these steps:

1. **Clone.** The app is cloned into the checkout directory. An existing checkout is offered for removal and cloned afresh. Code kept in submodules is part of the release like any other file, so an app with a `.gitmodules` gets its submodules initialised at the commits the checked-out tree records, after the clone and again after every tag checkout. Where that fails, the run goes on and `console.log` says `submodules: not initialised`.
2. **Version.** With a version on the command line, its tag is checked out before anything is read, and a missing tag ends the run rather than measuring the default branch. The tag is the one the App Store download URL of that version names (`https://github.com/<owner>/<repo>/releases/download/<tag>/…`), also for an app whose releases come from one of the release repositories in `APPLIST_RELEASE_REPOS`. For a download that is no release asset it is the tag [`gh-nc-sources`](#gh-nc-sources) found for that version, read from `SOURCES_CACHE`. The store keeps one nightly per app, and it can carry the version of a stable release; the stable release is what was shipped, so the nightly counts only for a version the store has as nightly alone. For a version the store does not ship, it is `v<version>` or `<version>`, else the one tag whose version, read from its first digit on as `gh-stats` reads it, is this one, such as `v.<version>` or `<component>-v<version>`. Without a version, the tool lists the newest tags that name a version, by the pattern and in the order [`gh-nc-unlisted`](Web-interface#gh-nc-unlisted) keeps them with (12 by default, `TAG_MENU_MAX`), and marks each one the App Store has a tarball of. A repository without such a tag is measured as its default branch. The offered answer is the newest such tag; `0` keeps the default branch, which then has nothing to be compared against. The version of the run is the one asked for, else that of the tag picked, else the one `appinfo/info.xml` declares. It names the run directory and picks the App Store release and the tarball compared, also where `info.xml` declares another: an app that sets its version only when it builds a release declares the same placeholder in every tag.
3. **Inventory.** What the app states about itself before ncmake sees it: which build files it has (`package.json`, lock files, bundler configs, `composer.json`, `krankerl.toml`, `.gitmodules`, an own `GNUmakefile`, `makefile` or `Makefile` and more), which of those build files make reads and of which kind it is, whether `js/`, `dist/`, `vendor/` and similar directories are committed or ignored, the app id, version and the `min-version` and `max-version` bounds from `appinfo/info.xml`, and the npm scripts and engines.
4. **Stub.** On confirmation, the ncmake [bootstrap stub](https://github.com/ernolf/ncmake/blob/main/bootstrap/GNUmakefile) is added as `GNUmakefile`. GNU make reads the first of `GNUmakefile`, `makefile` and `Makefile` it finds, so the stub is read before any build file of the app, and an own `makefile` or `Makefile` stays where it is. Only an own `GNUmakefile` has to make room: it is moved aside to `GNUmakefile.orig`, unless it is the stub byte for byte, as in an app that commits the stub under that name; then it stays in place. A copy of every own build file is kept beside the results, except one that is the stub byte for byte. `make dev-init` then fetches the developer modules that carry the analysers. The tool compares the stub and the ncmake files in the cache with the tree of ncmake's main branch, after `make dev-init` and again at the end of the run, and records the head of main as the ncmake ref only when all of them match it. Nothing tracked goes missing, except where an own `GNUmakefile` was moved: every target that reads the tracked files then reports it as an uncommitted change.
5. **Targets.** Each target is offered in turn: `y` runs it, `n` skips it, `q` stops asking. Every target runs on an empty answer except `help`, which only lists targets and has to be said yes to. A failing target is a result, not the end of the run.
6. **Release comparison.** On confirmation, the tarball of this version is fetched and compared with what `make dist` stages. See [below](#the-release-comparison).
7. **Clean-up targets.** `clean` and `dist-clean` are offered last, because both remove what the comparison reads.
8. **Free targets.** Any further target can be typed, `ARGS=` included, one per line, until an empty line.
9. **Summary.** Exit code and duration of every target, and the location of the results. The checkout is then offered for removal; the results stay in either case.

### The targets

| Target | What it answers |
|---|---|
| `help` | which targets ncmake offers for this app |
| `consistency-audit` | whether the files of the app agree with each other, for instance the version in `info.xml` and `package.json`, or the PHP and Node versions named in several places |
| `reuse` | whether every file carries licence and copyright information, as the [REUSE](https://reuse.software/) specification asks |
| `changelog-lint` | whether the App Store finds this release in the changelog: `CHANGELOG.md` under exactly that name, a section for the version, translated `CHANGELOG.<code>.md` with a code the store reads |
| `lint-containerfiles` | what hadolint finds in the Containerfiles and Dockerfiles |
| `lint-markdown` | what markdownlint finds in the Markdown files |
| `lint-php-syntax` | whether every PHP file passes `php -l`, once per PHP version: those of a `.php-version` in the checkout, else the default of ncmake |
| `lint-shell` | what shellcheck finds in the shell scripts |
| `lint-vue-imports` | which files import from the root of `@nextcloud/vue` instead of the path of a component |
| `lint-web` | what ESLint, Stylelint and html-validate find in an app without a `package.json`, as the lint-web workflow of ncmake-workflows does |
| `lint-yaml` | what yamllint finds in the YAML files |
| `build` | builds the app with ncmake |
| `deps-audit` | which of the dependencies that ship are abandoned, and under which licences they ship |
| `build-audit` | why the bundle is the size it is: what in the bundler config, `package.json` and `src/` costs bytes in the delivered build |
| `bundle-report` | what a browser downloads when a page of the app opens |
| `build-verify` | whether the build output in the checkout comes from the source beside it; it builds the app twice in a scratch tree and compares |
| `php-compat` | whether the dependencies and the shipped PHP files work on the PHP floor of the app and on the newest PHP its highest declared server runs on, each checked in its own container |
| `dist` | stages the file set that would ship under `build/stage/<app_id>/` and packs it into a tarball |

In any ncmake checkout, `make help` lists the targets and `make help-<target>` describes one in full.

For `consistency-audit`, `build-audit`, `bundle-report`, `changelog-lint`, the `lint-*` targets, `deps-audit`, `build-verify` and `php-compat`, the target runs once with `JSON=<file>`: it prints its report as usual and writes the machine-readable result beside the log in the same run. `reuse` cannot do both in one run, so it runs a second time with `ARGS=--json` for the file, but only when the first run linted: every lint ends in a `# SUMMARY` section. Without one, the REUSE tool never got to the files, because the app is not set up for REUSE, the app check stopped the target or the tool refused its configuration. The log then says so in an `appsdiag:` line with the line the run stopped with, and there is no `reuse.json`. When `build` ran before `build-verify` in the same run and exited 0, `build-verify` also gets `--fresh`: from the files alone it cannot tell an ignored output that `make build` just wrote from a stale one. `build-audit` runs with `PROVE=1`: where a known defect of the toolchain leaves the source maps of the build short, it also builds a copy of the checkout with the versions that fix the defect and says whether that build succeeds and fixes the maps. The copy builds only where a defect applies, and the sizes of the run stay those of the app's own build.

The linters read the tracked files and run before the build. `deps-audit` runs after it, since it reads `composer.lock`, which `make build` writes in an app that does not commit it. It runs with `NO_ADVISORIES=1`: the results of a run are public, and a published vulnerability of a package that ships would be named there before the app has a release with the fix. The abandoned packages and the licences stay, and every result carries the note that the advisories were not checked. `secrets-audit`, `lint-actions` and `lint-actions-security` are not among them, since their findings show where an app can be attacked; they run among the [security targets](#the-security-targets).

The lists can be changed: `NC_APPSDIAG_TARGETS` sets the offered targets and their order, `NC_APPSDIAG_CLEAN_TARGETS` the clean-up ones, `NC_APPSDIAG_TARGETS_ASK` those that need an explicit yes, `NC_APPSDIAG_JSON` which results are kept as JSON and `NC_APPSDIAG_JSON_RERUN` which of those run a second time for it. Release and deploy targets are not offered by default, since they act outside the checkout.

### The security targets

`secrets-audit`, `lint-actions`, `lint-actions-security` and `deps-audit` a second time, now with the advisories, run once the other targets are done, and apart from them. Their output goes neither to the screen nor to the log: they write into a temporary directory outside the run directory, and what they printed and found leaves the run only as `security.json.age`, encrypted with [age](https://age-encryption.org/) to the recipient in `NC_APPSDIAG_AGE_RECIPIENT`. Without a recipient, or without `age` and `jq`, they do not run. Their exit codes are not in `summary.json`, since one other than 0 would say that something was found. Every run with a recipient writes the file, and its plain text is padded with blanks to a multiple of `NC_APPSDIAG_SECURITY_PAD` bytes before it is encrypted, so neither its presence nor its size tells anything. A finding that another target marks with `"security": true` is taken out of that target's result and goes into the encrypted file as well.

A run of `master` scans the whole history of the app with `secrets-audit` only once. It keeps that scan as `secrets-history.json.age`, encrypted like `security.json.age`, and beside it `secrets-history.json`, which holds only the newest commits the scan read and a checksum of the rules it scanned with, so it tells nothing about what was found. A later run of `master` looks for both in the newest earlier run of the same app below `NC_APPSDIAG_PRIOR`, copies them into its own run directory and scans only the commits that came since: every branch and tag without the commits of the kept scan. When the rules changed, through another version of gitleaks or of the analyser or a changed `.gitleaks.toml` or `.gitleaksignore`, it scans the whole history again and keeps that scan instead. A run of `master` without a kept scan clones the whole history; one with a kept scan clones without the contents of older files, and git fetches what the scan of the new commits needs. `gh-stats-security` adds the findings of the kept scan to those of the run. The runner cannot read the kept scan, so a finding in it stays even after its commit has left the repository, until the next scan of the whole history replaces it.

The measure workflow takes the recipient from the repository variable `SECURITY_AGE_RECIPIENT` and installs `age` for it. The key that opens the file is never on the runner. The site maintainer creates it once, on the machine that reads the findings:

```
age-keygen -o ~/.config/gh-stats/age-identity.txt
gh variable set SECURITY_AGE_RECIPIENT -R <owner>/gh-stats --body <the public key age-keygen printed>
```

`gh-stats-security` reads the findings. It fetches the data branch into a shallow clone in `~/.cache/gh-stats/data`, opens the `security.json.age` of the newest run of every version with the identity, together with the `secrets-history.json.age` a run of `master` carries, and prints what it decrypted; nothing of it is written to a file but by `--export` (see [below](#a-private-copy-of-the-site)). It needs `age`, `jq` and `git`.

```
gh-stats-security                        every app version with a result, warnings per target
gh-stats-security <app-id>               the warnings of each version of the app, and how to find them again
gh-stats-security -v <app-id> <version>  the same for one version, with the notes and the output of each target
```

`-i` names another identity file (default `$GH_STATS_AGE_IDENTITY`, else `~/.config/gh-stats/age-identity.txt`), `-d` another clone, and `-n` reads the clone without fetching.

#### The stages of a finding

A warning the site maintainer acts on goes through stages. Each warning of the view of an app names its finding, `<target>:<id>`, followed by `:<file>` where it names a file, and the stage commands take the app id and that finding:

```
gh-stats-security --confirm <app-id> <finding>                          the warning of the newest measured release is a real issue
gh-stats-security --report <app-id> <finding> <channel> [<YYYY-MM-DD>]  it was reported to the maintainer of the app, through <channel>, on that day or today
gh-stats-security --deadline <app-id> <finding> <YYYY-MM-DD>            moves the deadline of a reported finding, to shorten or extend it
gh-stats-security --forget <app-id> <finding>                           drops the finding from the stages
gh-stats-security --stages                                              every finding with a stage and what it is now
```

Only a warning of the newest measured release of the app can be confirmed, and only a confirmed finding reported. The deadline is `GH_STATS_SECURITY_DAYS` days after the report, 90 by default. Two stages are never stored but computed from the newest measured release of the app: **fixed** once that release no longer has the finding, and **overdue** once the deadline has passed and the finding is not fixed. A finding that was never confirmed never becomes overdue.

The stages are kept encrypted to the same recipient, in the variable `SECURITY_STAGES` of the environment `security` of the repository. `gh-stats-security` reads and writes it with `gh`, logged in with write access to the repository; nothing but the encrypted text leaves the machine, and a finding without a stage is not in it.

`--overdue <file>` writes the only part of the stages that is public: the ids of the apps with an overdue finding, each with the day its earliest overdue finding was reported, as JSON. The workflow `gh-stats-security.yml` (see [[Architecture]]) runs it on GitHub and keeps the file in the release `security`, from which the site build takes it. The site marks those apps and says nothing about the finding (see [Web interface](Web-interface#the-start-page)).

That workflow is the only place besides the machine of the site maintainer that holds the identity. It runs no code of an app, reads the branch `data` as data, and gets the identity from the secret `SECURITY_AGE_IDENTITY` of the environment `security`. To set it up, create the environment under **Settings** → **Environments**, limit its **Deployment branches** to `main`, and store the identity file in it:

```
gh secret set SECURITY_AGE_IDENTITY -e security -R <owner>/gh-stats < ~/.config/gh-stats/age-identity.txt
```

The measure workflow dispatches it after every push of new results, so a release that fixes a finding counts at once. A deadline passes without a measurement, so a cron on a host dispatches it once a day as well, for example with a drop-in `/etc/cron.d/gh-stats-security`:

```
23 4 * * * root gh workflow run gh-stats-security.yml -R <owner>/gh-stats >/dev/null 2>&1
```

The site shows the new list with its next build.

#### A private copy of the site

The terminal shows the findings app by app. To read them as a table that sorts and opens like the public site, `gh-stats-security-site` keeps a private copy of the whole site with the security results in it. It downloads the site that the newest successful run of `gh-stats-site.yml` uploaded for Pages, adds what `gh-stats-security --export` decrypted to its database, with the findings of each run in `security/<run dir>/findings.json` beside the output of its security targets, and switches `<site-dir>/current` to the new build. The build before it stays as the fallback, and a run that the database of the site does not hold is left out.

```
gh-stats-security-site [-i <identity>] [-d <dir>] [-g <group>] <site-dir>
```

`-i` and `-d` are passed to `gh-stats-security`, and `-g` names the group the web server reads the build as; the files are not readable for others. `gh` must be logged in to download the artifact. A call to GitHub that fails is tried again after a pause, up to `GH_STATS_SITE_ATTEMPTS` times, 5 by default, and `GH_STATS_SECURITY_ATTEMPTS` sets the same for the calls of `gh-stats-security`. `gh-stats-security --export <out-dir>` alone writes the same results as SQL, and the output of every security target as a file, into a new directory.

Everything below `<site-dir>` is plain text. Serve it only on a port that no router forwards, from a host that only the site maintainer reaches. [`etc/gh-stats-security-site.apache.conf.sample`](https://github.com/ernolf/gh-stats/blob/main/etc/gh-stats-security-site.apache.conf.sample) is an Apache virtual host for it: it serves `<site-dir>/current` over TLS on a port of its own, with basic authentication against `<site-dir>/htpasswd`. The authentication is on while the line `Define GH_STATS_SITE_AUTH` stands, and off once it is commented out, for a network that only the site maintainer reaches. A user is added with

```
htpasswd -c <site-dir>/htpasswd <user>
```

A drop-in `/etc/cron.d/gh-stats-security-site` refreshes the copy once an hour:

```
5 * * * * root /usr/local/bin/gh-stats-security-site -g www-data <site-dir> 2>&1 | logger -t gh-stats-security-site
```

`logger` puts the line of each build and every error into the journal, where `journalctl -t gh-stats-security-site` shows them.

The page shows the column **Security** (see [Web interface](Web-interface#the-start-page)) and the findings of each security target only where its database has security results, so the public site stays as it is.

Every line `gh-nc-appsdiag` writes itself, on the screen or in `console.log`, starts with `appsdiag: `: the prompts, the `=====` and `-----` lines around each target, the inventory, the release comparison and the summary. A warning reads `appsdiag: WARNING: `, an error `appsdiag: ERROR: `. A line without the prefix is the output of make or of a tool it runs.

### The release comparison

The App Store is what people install from, so its tarball is the only reference that matters. The tool takes the download URL of exactly this version from the App Store catalogue. If the catalogue has none, it falls back, for an app on GitHub, to a `.tar.gz` attached to the GitHub release of the tag, in the app's repository or in `nextcloud-releases/<repo>`.

The tarball is unpacked, `make dist` is run if nothing is staged yet, and the two trees are compared file by file. Every difference has a **kind**:

| Kind | Meaning |
|---|---|
| `shipped-only` | in the tarball, not in the staged tree |
| `staged-only` | in the staged tree, not in the tarball |
| `differ` | in both, with different content |

and a **class**, which separates what every comparison shows from what this app shows:

| Class | Covers | Why |
|---|---|---|
| `signature` | `appinfo/signature.json`, shipped only | only the App Store signs a release |
| `composer-autoload` | `vendor/autoload.php` and `vendor/composer/`, differing | another composer run writes another autoloader for the same packages |
| `sourcemap` | `*.map` | |
| `content` | everything else | the part worth reading |

The console lists the `content` differences in full and counts the rest; the files below carry every entry. The tarball and the unpacked tree are tens of megabytes and can be fetched again, so they are offered for removal afterwards, while the diff files stay.

### Apps below the repository root

Some repositories keep their app in a subdirectory, or several apps side by side. When the checkout has no `appinfo/info.xml` at its root, the tool looks for the apps below it, at any depth: every tracked `appinfo/info.xml` that declares a `<nextcloud>` dependency is one, so an ownCloud variant of the same app beside it is not. The run that found them measures nothing itself. Each app is measured in a run of its own, one after the other, as `<owner>/<repo>:<dir>` with the version given for the repository. Each of these runs clones the first checkout locally instead of GitHub again, into `<checkouts>/<repo>@<dir>/` with every `/` in `<dir>` turned into `-`, so one app's build never meets another's. Ctrl-C ends the remaining apps too; otherwise the exit code is that of the last app that failed.

`:<dir>` after the repository measures one of those apps directly, with the directory relative to the repository root:

```
gh-nc-appsdiag owner/repo:path/to/app 1.2.0
```

A run ends when that directory has no `appinfo/info.xml`. The tag is the repository's; the version, the App Store release and the results are the app's. Where the GitHub release of the tag carries a tarball for each app, the [comparison](#the-release-comparison) takes the one whose name contains the app id.

### Apps the server ships

```
gh-nc-appsdiag -s <server-version|master> <url|owner/repo>[:<dir>]
```

An app the Nextcloud server ships reaches its users in the server release archive, not through the App Store, so `-s` measures it as a server release ships it. The app is named as [`gh-nc-shipped`](Web-interface#gh-nc-shipped) lists it: `nextcloud/server:apps/<id>` for an app of the server tree, the app's own repository for one that has its own. A pre-release counts as a release, `36.0.0rc1` as well as `36.0.0beta2`. The checkout is the tag of the server release, `v35.0.2` for `35.0.2`, in either repository. The suffix of a pre-release is matched without case, since the server and an app's repository spell it `rc` or `RC`, not always alike, and the run takes the spelling of the server tag, which is the one `shipped.json` names the release by. For `master` it is the commit the daily archive was built from. The `$OC_Build` in `version.php` of the archive holds the time of the build and the server commit, and an app of the server tree is checked out at that commit. The archive records no commit of an app with a repository of its own, so of the first-parent commits of its default branch up to the time of the build, the newest whose files are those of the archive, compared by blob id wherever the commit tracks them, is checked out. Of the newest `SERVER_BUILD_CANDIDATES` commits up to that time, the one with the fewest files that differ is taken if none matches, with a warning. No tag is offered, and a version on the command line ends the run.

The targets run as for any other app. The [comparison](#the-release-comparison) holds what `make dist` stages against `apps/<id>/` of the archive of that server release, or of the daily archive `latest-master.zip`, which `gh-nc-shipped -x` unpacks from a single range of the archive before anything else is read, so the commit is chosen against the same archive the comparison reads. Of the archive only the name is recorded, as the tarball, and no size, since the archive holds the whole server.

With `-a`, `-s` applies to every app of the batch.

## Results

Each run writes one directory:

```
<logs>/[<host>/]<owner>/<repo>/<version>/<timestamp>/
    console.log         the full output of the run, without colours
    summary.json        what was measured and with what
    info.xml            appinfo/info.xml of the measured tree
    <target>.json       the machine-readable analyser results
    security.json.age   what the security targets found, encrypted
    secrets-history.json.age
                        the scan of the whole history by secrets-audit,
                        encrypted (master only)
    secrets-history.json
                        the newest commits and the rules of that scan
    <name>.orig         the app's own GNUmakefile, makefile and Makefile,
                        except one that is the ncmake stub byte for byte
    release/diff.txt    the comparison as diff wrote it
    release/diff.tsv    the same, one path per line: kind, class, path
    release/diff.json   the same, with tarball, signature and counts
```

A repository on another host gets a directory of its host above the owner, and one in nested groups a directory for each group; one on GitHub has none. For an app below the repository root, its app id comes between repository and version: `<logs>/[<host>/]<owner>/<repo>/<app-id>/<version>/<timestamp>/`. With `-s` the server release takes the place of the version, as `server-35.0.2` or `server-master`, because a shipped app keeps its version over several server releases. The version is that of the run, as asked for or picked, so two releases of an app never share a directory, also where their `info.xml` declares the same version, and a version measured twice gets two timestamps side by side, so an older release can be measured later without touching what a newer one wrote.

`info.xml` is the `appinfo/info.xml` of the checkout at the ref the run measured, the file the analysers read and their findings quote. For a run with `-s` that is the checkout at the commit the archive was built from, not the copy unpacked from the archive. `summary.json` lists it among the result files.

`summary.json` is the file to build on. It names the app, the host of its repository in `repo_host`, the directory of an app below the root in `subdir` (null for one at the root), app id, the version `info.xml` declares in `version` and the one asked for in `requested_version`, in `restrictable` whether the server can restrict the app to groups (`false` when the `<types>` of its `info.xml` hold `filesystem`, `prelogin`, `authentication`, `logging` or `prevent_group_restriction`, null without `info.xml`), the server release of a run with `-s` in `server` (`v35.0.2` or `master`, null otherwise) and the `$OC_Build` of its archive in `server_build` (null without one), the commit and tag measured, the ncmake ref (null where the files that ran differ from main), the head of main, the paths that differ and the stub URL, the host (name, CPU model, CPU count, memory), the inventory, every target with exit code and seconds (and in `json_skipped` why a target that keeps its JSON from a second run has none, null otherwise), the result files, and the release comparison with its counts. In the inventory, `build_file` names the file make read in the app as it came, before the stub went in, and its kind: `ncmake-stub` for a short file that names ncmake, `ncmake-copy` for a long one, a committed copy of the ncmake core, and `foreign` for any other. It is null for an app without a build file. Its `status` is `completed` for a run that got to the end, `stopped` for one that was declined before the stub went in, and `aborted` for one that ended early otherwise. `reason` holds the error message an aborted run ended with, and is null where there is none. A run that ends before the inventory has read the version still gets its directory, named after the requested version or `unversioned`, and an aborted run offers its checkout for removal like a finished one.

## Batch runs

```
gh-nc-appsdiag -a [-l <file>] [<url|[host/]owner/repo>[:<dir>] [version]] ...
```

With `-a` nothing is asked: every question takes its offered answer. The newest tag the App Store ships is measured, every target except `help` runs, and the release material and the checkout are removed afterwards. Any number of apps can follow, each optionally with a version, and `-l <file>` reads more from a list, one app per line with an optional version after it, `#` starting a comment. `-l` implies `-a`.

The apps run one after the other, each in a process of its own, so an app that fails does not end the batch; Ctrl-C does. Every app runs make with `KEEP=1`, so ncmake's idle clean-up leaves the container images in place from one app to the next. At the end, also after Ctrl-C, `make image-clean OWN=1` removes the images ncmake pulled itself, while those that were on the host before stay. A single app run without `-a` leaves the clean-up to ncmake. The batch summary goes to two files in the log directory:

* `batch-<timestamp>.txt` with one line per app, and for a repository with its apps below the root one line for each, named `[<host>/]<owner>/<repo>:<dir>`: exit code, seconds and the targets that failed, followed in brackets by the build file make read before the stub and its kind, such as `[Makefile: foreign]`. For a run that did not get to the end, the line starts with its status and the reason, or the exit code where there is no reason. Where images were removed, a last line counts them and names the space freed.
* `batch-<timestamp>.json` with the same and the run directory of each app.

A single app can also run unattended with `NC_APPSDIAG_AUTO=1`.

## The app list: `gh-nc-appslist`

```
gh-nc-appslist [-f] [-s <year>] [-L <n>] [-o <file>|-]
```

`gh-nc-appslist` writes one line per repository: the repository an app is developed in, as `host/<path>` for one on another host, and the newest stable version the App Store ships for it.

```
# App Store, ebtb source, releases since 2025, 2026-10-03: 564 repositories
nextcloud/calendar 6.6.2
nextcloud/cookbook 0.11.10
...
```

Which repositories qualify is decided by `gh-nc-appstore-targets` with the same rules as for the sampler: releases downloaded from GitHub, Forgejo or Gitea, the newest one from the cutoff year or later. Nightlies and versions with a suffix such as `-beta.1` or `-rc.1` do not count as stable. Of each app only the newest stable release counts: an app that moved to another repository keeps its old releases in the catalogue, and the repository it left drops out of the list. Where several apps come from one repository, the newest version among them stands for it, and a repository without a single stable release is left out.

With `-L <n>` a repository also gets a line for the newest stable version of each of the `<n>` release lines before its newest; a release line is the major.minor of a version. With 0.7.5, 0.7.6, 0.8.0 and 0.8.1 in the catalogue, `-L 1` lists 0.8.1 and 0.7.6.

The list is meant to be trimmed by hand before `gh-nc-appsdiag -l` works through it, so an existing file is only replaced with `-f`.

| Option | Effect |
|---|---|
| `-o <file>` | write to `<file>` instead of `<base>/apps-all.txt`; `-` writes to stdout |
| `-f` | replace an existing file |
| `-s <year>` | the cutoff year, by default last year |
| `-L <n>` | also list the newest version of each of `<n>` older release lines |

### Release repositories

Some apps are developed in one repository and publish their releases from another; the App Store then points at the release repository. The release repository carries the same tags on the same commits, so `gh-nc-appsdiag` could measure either, but the list names the repository the app is **developed** in: that is where its issues go and where its earlier runs were logged.

`APPLIST_RELEASE_REPOS` names the release repositories, each as a whole owner or as `owner/repo`, separated by spaces or commas. The default is `nextcloud-releases christianlupus-nextcloud/cookbook-releases`. For an app released from one of them, the development repository is taken from the app's issue tracker URL in the catalogue, or from its website when the issue tracker is not on GitHub. If neither names a GitHub repository, the release repository itself is listed. Setting the variable replaces the default, so to add one, repeat the default with it:

```sh
APPLIST_RELEASE_REPOS="nextcloud-releases christianlupus-nextcloud/cookbook-releases someone/app-releases" gh-nc-appslist -f
```

### Releases that are no release asset

A release downloaded from a host of its own, from a package registry or as a file in a repository names no repository the targets hold. `gh-nc-appslist` lists it under the repository [`gh-nc-sources`](#gh-nc-sources) found for it in `SOURCES_CACHE`, by default `sources.json` beside `APPSTORE_CACHE`, with the host in front unless it is GitHub, as long as that repository has a tag for it and the newest such release of the app is from the cutoff year or later. Without the file no such release is listed.

Some apps build several App Store versions from one tag. Where the App Store lists one tag under several versions, the newest of them stands for the tag, so the tag is measured once, and the site shows that result for every version built from it. With 2026.10.10 and 2026.10.20 both built from the tag 2026.10.0, the list names 2026.10.20.

### Where the catalogue comes from

`gh-nc-appslist` reads the App Store catalogue through the same `APPSTORE_*` variables as [`gh-nc-appstore-targets`](Monitoring-the-App-Store#where-appsjson-comes-from). With the `appdata` source it needs `APPSTORE_APPDATA_FILE`; deriving the path through `APPSTORE_OCC` is not supported here. `APPSTORE_TARGETS` names the `gh-nc-appstore-targets` command, if it is not on the `PATH`.

`gh-nc-appsdiag` reads the catalogue through the same `APPSTORE_*` variables and, like `gh-nc-appslist`, never asks the App Store for it, which rate-limits its catalogue strictly. `APPSTORE_SOURCE` picks the copy: `download` reads `APPSTORE_CACHE`, the file `gh-nc-appstore-targets` keeps; `appdata` reads `APPSTORE_APPDATA_FILE`; `ebtb` reads the catalogue `nc-apps` keeps, through its database `APPSTORE_EBTB_DB`. The file is looked up again on every read, so a batch picks up what `nc-apps` refreshes while it runs. Keeping that copy current is up to the source: a batch that runs for many hours with the `ebtb` source wants `nc-apps` run every half hour or hour meanwhile, otherwise a release published during the batch stays unmarked in the tag list.

## Finding the repository of a release: `gh-nc-sources`

```
gh-nc-sources [-f <file>]
```

`gh-nc-sources` writes the repository and the tag of every App Store release that is no release asset to `<file>` as JSON, by default `sources.json` beside `APPSTORE_CACHE`:

```json
{
  "scanned": "2026-11-01T00:20:00Z",
  "apps": [{"id": "passwords", "host": "git.example.org",
            "repo": "group/passwords", "checked": "2026-11-01T00:20:00Z",
            "versions": [{"version": "2026.10.20",
                          "download": "https://...", "tag": "2026.10.0"}]}]
}
```

A release counts when it is stable, no nightly and a version of numbers only, and its download is no release asset: neither one on GitHub nor one under `/releases/download/` of another host. An app counts when the newest of these releases is from `APPSTORE_SINCE_YEAR` or later, the cutoff `gh-nc-appslist` applies.

The repository is the first of these candidates that answers as a git repository:

1. the download URL of the newest release: the project of a GitLab package or release URL, read from the API of its host; the path in front of `/-/`, such as a release, a job artefact or an archive; the first two elements of a path on GitHub, also of `raw.githubusercontent.com`; the path in front of `/archive/`,
2. the issue tracker of the app,
3. the website of the app.

Of the issue tracker and the website, the host is read without `www.`, a path on GitHub by its first two elements, any other path in front of `/-/` or of `/issues`, `/pulls`, `/merge_requests`, `/tree`, `/src`, `/blob`, `/raw`, `/wiki`, `/releases` or `/archive` and without `.git`. It takes two elements at least, and groups in groups are kept.

The tag of a version is the first of these that the repository has: the tag the download URL names, as in `/packages/generic/<package>/<tag>/<file>` and `/-/releases/<tag>/downloads/<file>`, `v<version>`, `<version>`. Several versions can name the same tag, when the App Store lists one tarball under several versions. `host` and `repo` are null for an app that no candidate resolved, `tag` for a version without a tag.

A resolved app is taken over from the previous file while its versions and downloads are unchanged and it was checked less than `SOURCES_RECHECK_DAYS` days ago. Every other app is resolved again; one that resolved before with the same releases and does not now keeps its previous entry, so a host that does not answer for a while loses no app.

| Variable | Default | Meaning |
|---|---|---|
| `SOURCES_FILE` | `sources.json` beside `APPSTORE_CACHE` | as `-f` |
| `APPSTORE_CACHE` | `$GH_STATS_DIR/apps.json` | the App Store catalogue |
| `APPSTORE_SINCE_YEAR` | last year | the year the newest release is from at least |
| `SOURCES_RECHECK_DAYS` | `7` | the days a resolved app is taken over |

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `NC_APPSDIAG_DIR` | `~/Projekte/appstorestats` | base directory |
| `NC_APPSDIAG_CHECKOUTS` | `<base>/checkouts` | where apps are cloned |
| `NC_APPSDIAG_LOGS` | `<base>/logs` | where results are written |
| `NC_APPSDIAG_TARGETS` | `help consistency-audit reuse changelog-lint lint-containerfiles lint-markdown lint-php-syntax lint-shell lint-vue-imports lint-web lint-yaml build deps-audit build-audit bundle-report build-verify php-compat dist` | offered targets, in order |
| `NC_APPSDIAG_CLEAN_TARGETS` | `clean dist-clean` | targets offered after the release comparison |
| `NC_APPSDIAG_TARGETS_ASK` | `help` | targets that need an explicit yes |
| `NC_APPSDIAG_JSON` | `consistency-audit build-audit bundle-report reuse changelog-lint lint-containerfiles lint-markdown lint-php-syntax lint-shell lint-vue-imports lint-web lint-yaml deps-audit build-verify php-compat` | targets whose `--json` result is kept |
| `NC_APPSDIAG_JSON_RERUN` | `reuse` | of those, the targets that run a second time with `ARGS=--json` for it; `reuse` only after a run that linted |
| `NC_APPSDIAG_SECURITY_TARGETS` | `secrets-audit lint-actions lint-actions-security deps-audit` | the [security targets](#the-security-targets) |
| `NC_APPSDIAG_AGE_RECIPIENT` | none | the age recipient their results are encrypted to; without one they do not run |
| `NC_APPSDIAG_SECURITY_PAD` | `65536` | the plain text is padded to a multiple of this many bytes |
| `NC_APPSDIAG_PRIOR` | none | the results of earlier runs, laid out like the logs, such as `apps/` of the branch `data`; a run of `master` carries the [history scan](#the-security-targets) of its newest earlier run on from there |
| `AGE_BIN` | `/usr/bin/age` | the age binary |
| `NC_APPSDIAG_AUTO` | `0` | `1` answers every question with its default |
| `NC_APPSDIAG_SERVER` | none | the server release, as `-s` |
| `SHIPPED_BIN` | `gh-nc-shipped` beside `gh-nc-appsdiag` | unpacks an app from a server release archive |
| `SERVER_REPO` | `nextcloud/server` | the server repository; for `master`, an app of its tree is checked out at the commit the daily archive names |
| `SERVER_BUILD_CANDIDATES` | `50` | for `master`, how many commits of an app with a repository of its own, newest first, are held against the archive |
| `NC_APPSDIAG_STUB_URL` | the ncmake bootstrap stub on `main` | the stub that goes in as `GNUmakefile` |
| `NC_APPSDIAG_NCMAKE_REPO` | `https://github.com/ernolf/ncmake.git` | the repository whose main the run is compared with |
| `TAG_MENU_MAX` | `12` | how many tags the menu offers |
| `APPSTORE_SOURCE` | `download` | where the catalogue comes from: `download`, `appdata` or `ebtb` |
| `APPSTORE_CACHE` | `/var/lib/gh-stats/apps.json` | the catalogue of the `download` source |
| `APPSTORE_APPDATA_FILE` | none | the catalogue of the `appdata` source |
| `APPSTORE_EBTB_DB` | none | the `nc-apps` database of the `ebtb` source |
| `RUNTIME` | podman, else docker | the container runtime ncmake uses |
| `APPLIST_FILE` | `<base>/apps-all.txt` | `gh-nc-appslist`: the list file |
| `APPLIST_RELEASE_REPOS` | `nextcloud-releases christianlupus-nextcloud/cookbook-releases` | `gh-nc-appslist`: the release repositories |
| `APPLIST_LINES` | `0` | `gh-nc-appslist`: as `-L` |
| `SOURCES_CACHE` | `sources.json` beside `APPSTORE_CACHE` | `gh-nc-appslist` and `gh-nc-appsdiag`: the repositories and tags of the releases that are no release asset, from [`gh-nc-sources`](#gh-nc-sources) |

Like all others, they can be set in [`gh-stats.env`](Configuration#the-site-config-etcgh-statsgh-statsenv).
