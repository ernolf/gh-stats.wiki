# Checks and findings

> [!TIP]
> **TL;DR:** **Checks** counts the warnings the ncmake analysers found in the release a row shows, a tick means none. **Style** counts the rules of the style lints it breaks. **Abandoned** counts abandoned packages; **Endpoints**, **Class loader** and **Unreferenced routes** come from `php-audit`. A click on a count opens the app page in a new browser tab, at the version and the tab of that count.

## Abandoned

**Abandoned**, in the same tabs as Checks, gives the number of packages that ship with the release the row shows and that `deps-audit` names as abandoned by their maintainers.

* The row of a line sums it over the apps of its release.
* It stays empty while no run of the release kept a `deps-audit` result, and sorts like Checks.

## Endpoints, Class loader, Unreferenced routes

Three columns beside Abandoned, from the public result of `php-audit`, which holds the number of endpoints but not the endpoints and their access (see [[Security findings]]).

| Column | Shows |
|---|---|
| **Endpoints** | the routes, OCS routes, DAV plugins and capabilities the release offers |
| **Class loader** | ✓ where `php-audit` made no class loading finding, `[!]` where it did; the tooltip names them |
| **Unreferenced routes** | the routes outside OCS that nothing in the release calls (`route-unreferenced`) |

* The row of a line sums Endpoints and Unreferenced routes over the apps of its release; Class loader is ✓ only where every app has it.
* All three stay empty for a run whose `php-audit` result has no count, Unreferenced routes also where routes that are no constants kept `php-audit` from looking (`routes-unreadable`).
* They sort like Checks.
* The [endpoint table](App-page#endpoint-table) of the app page shows the endpoints themselves. A run from before **Declared in** has it empty until the app is measured again. A route outside OCS is `route` there, whether a page, an API or a public page, since that kind tells its access.

## Style

**Style**, beside **Checks**, counts the rules of the style lints the release shown breaks: every rule of `lint-markdown`, every rule of `lint-yaml` but `syntax` and `key-duplicates`, and the Stylelint rules of `lint-web`.

* A rule counts once, however many places in however many files break it; a tick means none.
* These messages do not count in **Checks**.
* A click opens the tab **Style** of the version, where each lint shows its style messages apart from its warnings.
* It sorts like Checks.

## Checks

**Checks**, in the tabs **Apps**, **Shipped Apps**, **Tools** and **Other**, since only those projects are built or measured, gives the number of warnings the [ncmake](https://github.com/ernolf/ncmake) analysers found when [`gh-nc-appsdiag`](App-diagnostics) ran them on the release the row shows, and a tick when it found none.

### How the count is made

* A version measured more than once counts with its newest run.
* A measurement belongs to the project of the repository it measured and to those of the repositories the catalogue links for its app.
* One cause counts as one warning:
  * a `lint-*` target with warnings counts one warning, however many messages it has in however many files; the messages of a style lint count under **Style** instead;
  * a warning that another warning of the run names as covered, the same cause found by another target, does not count; the warning that covers it counts.
* Besides the warnings of the analysers, five things count as a warning, so a release never looks clean only because an analyser did not get to run:
  * a run that did not complete;
  * a target that failed without leaving a result; its finding names the line it stopped with, and for an analyser it says that this is no finding in the app but a check that did not run, whose cause lies with ncmake or the run. A target whose last line starts with `SKIPPED:` found nothing to check and did not fail: it is an `info` finding with the reason;
  * a target whose result jq cannot read, which was not kept; its finding names the jq error;
  * a REUSE lint that found the checkout not compliant, and for an app of the server tree, files of its directory that are not;
  * a server of `install-test` or `runtime-audit` that did not start or stopped before a request, and a PHPUnit suite of `install-test` that did not run because the server stopped before it or the checkout could not be copied into the server; its finding says that this is no finding in the app.
* The column sorts by the number of warnings, the unmeasured rows last in either direction.

### Lines and unmeasured rows

* The host may have a newer release of a line than the App Store ships, which is not measured yet; the line row then shows the checks of the newest measured release of the line, with its version beside them.
* A line without any measured release stays empty.
* The server, in the tab **Other**, is measured in `nextcloud/server` at the newest release of each major and at master. A line shows the run of its newest release, and the row **master** below the newest line that of master.
* An unmeasured catalogue row names the reason in the cell instead, with the sentence as its tooltip:
  * **nightly only** when the App Store lists only nightlies, since no nightly is measured;
  * else the reason its downloads are empty, the host for one on another host than GitHub.
* That of an app outside the App Store says **not measured yet** while the build ncmake makes of it has no result, or **no versioned tag** when no tag of its repository names a version, which leaves the app unmeasured.

### Shipped apps

A line of a shipped app shows the run of the app [as its server release ships it](App-diagnostics#apps-the-server-ships), which compares the build with the directory of the app in the server archive; it is apart from the runs of the App Store releases, also where the version is the same.

* **Changelog.** The App Store does not deliver such an app, so its changelog is judged by the server release: [https://nextcloud.com/changelog/](https://nextcloud.com/changelog/) lists the changes of a server release together with those of the apps it ships.
  * A missing `CHANGELOG.md`, and a missing section in an app of the server tree, is a note that points there.
  * A `CHANGELOG.md` without a section for the version is a warning only when the server release before, in the order of `shipped.json`, shipped another version of the app or none.
  * The note on how the App Store shows a pre-release is left out, and a section found is said to be there.
* **Links.** Its links reach the users with the `info.xml` of the server release, not with an App Store page, and a server release never changes again: a dead link or a screenshot URL that serves no image is a warning only on the newest release of its major and on master, and a note on every older release.
* **Version range.** A range of exactly the major of its server release, as min-version and max-version, is right for such an app, also on master, whose major is not released yet, so it is a note; any other range keeps the level the audit gave.
* **Repository.** An app of the server tree has no repository of its own, since its source is `nextcloud/server`, so a missing `<repository>` is a note there; a missing `<bugs>`, and a missing `<repository>` of a shipped app with a repository of its own, stay warnings.
* **Name.** The App Store rules keep Nextcloud out of the name of an app it offers. An app of the server tree is part of Nextcloud and not offered by the App Store, so such a name is a note there; a shipped app with a repository of its own keeps the warning.
* **Class map.** Such an app is replaced together with the server, so an authoritative class map cannot go stale on an upgrade of the app alone: `autoloader-authoritative` is a note there.
* **REUSE.** An app of the server tree is no REUSE project of its own, `nextcloud/server` is, so its run leaves out the REUSE lint.
  * Its result comes from the [run of `nextcloud/server`](App-diagnostics#the-server-repository) at the same server release, by the files below `apps/<id>/`.
  * The app is compliant when none of them lacks copyright or licensing information and none of the licences they name is missing from `LICENSES/`.
  * The finding names the files that are not and the server run it comes from, and **REUSE compliant** follows from it.
  * Without a run of `nextcloud/server` at its server release that has a REUSE result, the app has none, and its finding says so.

## Security

**Security** is there only in the [private copy of the site](Private-site-copy), whose database holds the decrypted security results; the public site has neither the column nor the results.

* It stands beside **Checks**, also on the app page.
* It gives the number of security findings in the release the row shows: the warnings a security target marks with `"security": true`, counted as **Checks** counts, a security target of `lint-*` once.
* A secret in the history of the repository is found again by every run of the app that reads the history. It counts once per app, in the newest release it was found in, by version, then by the time of the run. That release lists the releases it was found in beneath it; every other release names the release it counts in and leaves it out of both numbers.
* The other warnings of the security targets follow as a number of their own, `+N`, such as a licence warning of `deps-audit` or a security target that failed without leaving a result.
* These warnings do not count in **Checks**.
* A click opens the tab **Security** of the version. It lists the security targets first, those with a security finding before the others, and within each target the security findings first, with both counts beside its name. A `lint-*` security target shows one entry with the number of its findings, files and rules, which folds out to one entry per rule and from there to one per file, for `lint-actions-security` per workflow, with its numbered findings, the security findings of a file apart from its others. It names each security target with its exit code and a link to its output.
* A release without security results stays empty, and the column sorts as **Checks** does.

## The findings of a version

A click on a count opens the [page of the app](App-page#measured-versions) at the version the row shows: **Checks**, **Style**, **Security**, **Endpoints** and **Unreferenced routes** on their tabs, and **Abandoned** on **Checks**.

* A count over the runs of several apps, such as those of a repository with [several apps](App-diagnostics#apps-below-the-repository-root), links the page of each by its name, one beneath the other.

Above the tabs of a version stands, for each of its runs:

1. its title: the name, linked to the source tree at the tag the run measured or, for an app the server ships, to its tree at that server release, a link to the run directory, one to the `info.xml` the checks read (see below), and after **Checked:** the date and time the run started, in the time zone of the reader, so that after a recheck the title shows whether it is the new run;
2. the badges (see below);
3. a note for the maintainer where `build-audit` found a known defect of the toolchain that leaves the source maps short: the package and the version the lock file holds, what the defect does, how far the map falls short, the version that fixes it with the link to where it is tracked, and what the build with the fixing versions showed. The frameworks and libraries of the badges are then read from the `.license` files, and the sizes stay those of the app's own build;
4. the counts of the [release comparison](Release-comparison) by kind and class, whether the tarball is signed and the [version](Release-comparison#version) its `info.xml` declares.

The tab **Licenses** opens with the licences of the packages that ship, with the number of packages under each, as `deps-audit` counts them.

Each run of a version holds in every tab, in this order:

1. of a version with several runs, its name and the date and time it started, to tell the runs apart;
2. the warnings of the tab in full, grouped by the ncmake analyser that found them, the analysers with warnings first. Every section is titled by what the analyser checks, such as **Routes, commands, jobs and settings**, with the name of the target small beside it, such as `runtime-audit`, and opens with the same head: the commands that produce its findings in a checkout of the release, `make dev-init` first for a target of a developer module, for a `lint-*` target the [ncmake-workflows](https://github.com/ernolf/ncmake-workflows) workflow that runs the same check on every pull request, and a **wiki** link to the page that explains the check. A `lint-*` target shows one entry with the number of its messages, files and rules, which folds out to one entry per rule, the most frequent first, and from there to one entry per file, for `lint-actions-security` per workflow, with its numbered messages. The messages of a style lint follow apart, folded the same way under the level `style`. A finding of 200 lines or more shows the first entries and folds the rest where the analyser folds them, behind the number of entries, and a finding of `integrity-check` that groups files folds its list of files; a shorter finding shows whole. A finding covered by a finding of another analyser shows only beneath that one, folded as **Also reported by**, and an analyser all of whose findings are covered has no section. Beneath `version-drift` stands the note on the [version](Release-comparison#version) the tarball declares, where it is not the release or the `info.xml` of the tag declares another one. Beneath `ocp-missing`, `ocp-since-above-min` and `ocp-removed-soon` of `php-audit` stands a table of their uses of the public API of the server: the class, method or constant, its place, linked like **Declared in** of the [endpoint table](App-page#endpoint-table), the majors of Nextcloud that have it and, in red, the majors on which it is missing.
   In **Checks**, beneath the head of `runtime-audit` and `install-test`, follow the tables of their runs, one fold per server with Nextcloud and PHP version:
   * `runtime-audit`: the commands, background jobs and settings forms with their result and log lines; the steps enable, upgrade, disable and re-enable, setup checks, capabilities and DAV; the commands, settings and capabilities the app added; its routes are in the [endpoint table](App-page#endpoint-table);
   * `install-test`: every request with its status, `occ app:enable` and `cron.php` with exit code and output, the log lines with level, app, URL, message and whether they name the app, and the PHPUnit suite with its configuration, exit code and the numbers of tests, assertions, failures, errors and skipped tests, or why it did not run; the head of the fold says whether the suite passes, and an app without a PHPUnit configuration shows **no PHPUnit suite**, which is no failure;
3. the `ok` and `info` findings of each analyser as counts, which fold out on a click; a skipped result, or a target that stopped with `SKIPPED:`, is an `info` finding with the reason it was skipped.

The run directory holds every [result](Run-results) of the run.

### Badges

The badges are a positive list for what the run found to hold: a badge appears only when its check passed, and a check that failed, did not run or does not apply leaves it out rather than showing it red. The tooltip of a badge is the finding behind it.

| Badge | When |
|---|---|
| **Reproducible** | every committed file in `js/` is what the source builds |
| **Clean build** | the build left the checkout as it was |
| **REUSE compliant** | the REUSE lint found the checkout compliant, for an app of the server tree the files of its directory |
| **PHP** | with the range of PHP minors the app passed |
| **PHP *x.y* ready** | it also passed the next PHP release |
| **Changelog** | the App Store finds the release in `CHANGELOG.md` |
| **Installs** | `install-test` enabled the app on every server it started, the requests and `cron.php` ran without a server error, and the log has no error that names the app; the PHPUnit suite does not count here |
| **Tests pass** | the app's PHPUnit suite passed on every server `install-test` ran it on; an app without a suite has no badge |
| **Runs clean** | `runtime-audit` found no failure in what the app registers and no error in the log that reaches the app, on every server it started |
| **Class map** | `php-audit` read the app and found nothing to change in its class loading: `composer/autoload.php` loads the classes from an optimized class map |
| **Versions agree** | `info.xml`, `composer.json`, `package.json` and `package-lock.json` name the same version, and `lint-version` has no warning either |
| **App icon** | the icon keeps its look in the app list of Nextcloud 34 and later, which inlines it and removes its fill declarations first; a release whose range reaches none of those majors has no badge. An icon that draws differently there is a finding of `consistency-audit`, `app-icon-inline` |
| **Lean bundle** | the bundle holds no module twice and no stale file |
| **Signed** | the signature of the release holds, see [signature](Release-comparison#signature) |
| **Transifex** | the app has `.tx/config` for the Nextcloud translation sync: **translated** when `l10n/` holds translations, **ready** when none has arrived yet and `l10n-lint` found no source string the translation team rejects |

Badges for facts, not checks:

* A first badge in the brand colour of the bundler names the bundler the app is built with and the version range `package.json` declares for it, or for the Nextcloud wrapper of it.
* Facts of the same kind follow it: one badge for each framework the delivered packages are written against, by name and major version, such as **Vue 3**, **React 17** or **AngularJS 1**, with the version the build used beside it, and **Libraries** with the number of the other delivered libraries.
* A click on one of them unfolds the delivered packages behind it with their versions and the bytes of the page that loads the most of each.
* A package that only its `.license` file names, where a known defect of the toolchain leaves the source maps short, has no bytes there.
* A run measured before `build-audit` named them shows neither.

### The `info.xml` link

* It links the copy the run kept.
* A run from before such copies links the file at the ref it measured on GitHub instead: for a shipped app the tag or branch of the server release in its repository, which for master is the branch as it stands now, not the build the run measured, and for any other app the tag measured.
* A run of a repository on another host without a copy has no such link.

### Loading

* The findings, and the badges taken from them, follow once their file has arrived.
* A file that could not be loaded is named in their place, with **Try again** beside it.
* A rebuild of the site removes the files of the build before it. A page loaded before the rebuild reloads by itself and opens the version again, see [after a rebuild](Start-page#after-a-rebuild).
