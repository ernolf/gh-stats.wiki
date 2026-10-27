# Web interface

The site at [ernolf.github.io/gh-stats](https://ernolf.github.io/gh-stats/) shows the series the [sampler workflow](Scheduling#running-on-github-actions) collects. It is static and has no server side: the browser loads one SQLite database and answers every view with a query against it, through [sql.js](https://github.com/sql-js/sql.js), SQLite compiled to WebAssembly.

## The start page

One row per **project**: the repositories that publish one app or one piece of software. Two repositories belong to one project when the App Store catalogue lists both for the same app, or when they share a name and their owners are listed together for one app elsewhere in the catalogue, which also covers projects that are no App Store app. Names compare without case, as the hosts do, and an owner is one owner on one host. The row names the apps of the project, each linked to [its page](#the-app-page), and links all of its repositories on their host, and the figures of a release add up the assets of all of them.

A repository the sampler holds under two spellings that differ only in case counts once, in the spelling sampled first. A renamed repository counts under its current name, the rows of its old name filling in what the new one lacks. A repository the last sampler run did not sample and the catalogue does not list is no project any more.

Five tabs split the projects: **Apps**, the projects with an ordinary App Store app; **ExApps**, those whose apps are all AppAPI apps; **Shipped Apps**, the apps that come with the Nextcloud server; **Tools**, the templates and developer tools outside the App Store; **Other**, the Nextcloud server, its clients and every other project without an app. An app of the catalogue that no project row shows, because its releases are downloaded from elsewhere, were not sampled yet, or it has none, gets a row of what the App Store lists, its newest release, the newest stable one where it has one, with empty download columns. Their tooltip gives the reason, by the download of that release: the App Store lists no release or names no download; the download is on another host than GitHub; it is a file on GitHub that is no release asset, such as a `/raw/` link; or it is a release asset whose repository gh-stats leaves out, because its newest release is too old or, on another host than GitHub, because the host does not answer as Forgejo or Gitea. An app that is neither in the catalogue nor shipped by the server, as [`gh-nc-unlisted`](#gh-nc-unlisted) finds it, and whose repository publishes no release tarball, has a row in **Apps** as well: the version of its newest tag, or, where the repository has no tag, the version its default branch declares, linked to its repository, with the Nextcloud versions its `info.xml` declares. Nobody downloads it from a release gh-stats samples, so its download columns stay empty. Such an app that is an ExApp has its row in **ExApps** instead, unmeasured, since gh-stats does not build ExApps. The apps of the repositories `UNLISTED_TOOLS` names are in **Tools**: a repository the sampler samples has the row of its project with the downloads of its releases, any other the row of its newest tag as above. An ExApp among them is marked **ExApp** and not measured, and the category filter is hidden there. Each tab keeps its own ticks, so the [charts](#the-charts) show the rows of the tab shown.

The tabs, the filters and the column headings stay at the top of the window while the rows scroll beneath them. Once the page header is out of view, **Back to top** in the lower right corner returns to the top of the page.

**Shipped Apps** has one row per app the server ships, with one line per server release whose archive ships it: the newest release of every maintained major, of the newest end-of-life major and master (see [`gh-nc-shipped`](#gh-nc-shipped)). A major the server tagged before its first release, from its first beta on, has a line of its own for its newest pre-release, `37.0.0rc1` or `37.0.0beta2`, below master, which already builds the major after it; once the major is released, its release takes that line's place. The older releases of a major are on the [app page](#the-app-page). The row shows master, and **older lines** folds out the majors below it, newest first; an app that master no longer ships shows its newest major on the row. A line gives the version of the app in that archive, linked to its source at the tag of the server release or at master, and the server release in the column **Nextcloud**, as the version string of its `version.php` gives it, `35.0.0 RC1` for a pre-release, for master `master 36.0.0 dev`. An app of the server tree links its directory `apps/<id>` in `nextcloud/server`, an app with a repository of its own that repository, and where an app lives can change from one major to the next. Nobody downloads the server archives from a host gh-stats samples, so the tab has no download columns, and there is nothing to tick or compare. In their place come four columns. **Shipped since**, on the row, gives the Nextcloud major the server ships the app since: the lowest major whose first release, or one of the archives read, lists the app in `core/shipped.json`. That file exists since Nextcloud 9, so 9 stands for 9 or earlier. The column sorts, the newest major first, so an app the newest major ships for the first time comes to the top. The other three are filled on every line. **Enabled** gives what the `core/shipped.json` of that server release says of the app, as a letter the legend beside the filters explains: **A**, always enabled, part of the server, which cannot be disabled, **E**, enabled by default, which a new installation enables, or **D**, disabled by default, which it leaves to be enabled. **Not restrictable** has an X where the server cannot restrict the app to groups (see below), and **Server tree** one where the app is developed in `nextcloud/server`. Each line has the **Checks** of the app as that server release ships it. An app the App Store lists as well keeps its App Store releases under **Apps**, so the two tabs overlap on purpose. In the other tabs, the row of a shipped app says below its name since which Nextcloud major the server ships it.

**cannot be restricted to groups** below the version of a release, in the tab **Apps** and on the app page, and an X in the column **Not restrictable** of the tab **Shipped Apps**, mark an app that an admin cannot limit to some groups: the `<types>` in its `appinfo/info.xml` hold `filesystem`, `prelogin`, `authentication`, `logging` or `prevent_group_restriction`, and the server refuses to restrict such an app. The App Store does not show this. A release from the App Store is read when it is measured, so a release not yet measured has no mark; a shipped app is read from the archive of each server release. Of a repository with several apps, the tooltip names those it applies to.

The filter and **Released since** stand beside the tabs and apply to every tab. Below them, in the tabs **Apps**, **ExApps**, **Shipped Apps** and **Tools** only, come the category and **Nextcloud**, and in **Shipped Apps** two more: whether the server release enables the app, **always enabled**, **can be disabled**, which takes both of the other two, **enabled by default** or **disabled by default**, and where the app is developed, in the **server tree** or in an **own repository**. Both judge an app by the line on its row. The legend of the column **Enabled** follows them in the same row. The category drop-down lists the categories of the App Store by their English names, after **All categories**. A category keeps the projects with an app that carries it and adds to the other filters. The tab **Other** has no categories and no Nextcloud versions, so that row is hidden there; the tools carry no category, so **Tools** has no category drop-down. A site built from a catalogue without the names of the categories has no category drop-down, and the app page then gives the ids.

A project has one **release line** per major.minor version. The row shows the newest line, and **older lines** folds out the others below it. Each line shows its newest release: the highest version that is not a pre-release. A repository may tag more than its app, a desktop client, a server or a branch, so the lines of a project with an app come from the releases the catalogue links. For a release the catalogue links, the App Store decides both: the version is the one the App Store lists, and the release is a pre-release unless the App Store lists it as stable. The App Store takes the version from the `info.xml` of the tarball, a version with a `-` suffix is a pre-release there, and a nightly upload is never stable, so the tag plays no part: a tag `v.387` shipping 3.87.0 sorts into the line 3.87, and a stable 1.7.0 tagged `v1.7.0-rc.1` is the newest release of its line. A release the catalogue does not link is a pre-release when its host flags it as one or its tag is named like one (`-dev`, `-rc`, `-beta`, `-alpha`, `-nightly`, `-pre`, `-snapshot`, as `gh-stats --stable=strict` decides). ⚠ marks a release the App Store lists as stable while its host flags it as a pre-release or its tag names one. Within a line, a release with counted assets goes before a newer one without, and a line without any counted assets is left out unless no line of its project has any. **Nextcloud** gives the Nextcloud versions the catalogue lists for that release; it stays empty for a release the catalogue does not know.

The columns are the downloads in total and in the last day, 7 days and 30 days. A period stays empty when the release is younger than it, or when a repository with assets of the release was not sampled yet at its start, since the whole total would otherwise count as new.

Downloads are the summed counters of the assets `gh-stats` counts by default: `zip`, `tar.bz2`, `tar.gz`, `tar.xz` and `tgz`.

The columns sort the projects on a click, each with its lines, and the filter narrows them by app name, owner or repository; with **Invert** ticked beside it, it keeps the projects the text does not match instead. **Compare with** adds a row below a line for any other release of the same project, with the same figures computed in the browser; the drop-down groups the releases by line, the row's own line first. No fixed rule picks the release worth comparing to: sometimes it is the previous one, sometimes the newest release of an older line, and sometimes the previous release says nothing because the newest replaced it after a few hours.

**Released since** keeps the lines whose release was published on or after a day, and the projects that have one. The newest line of such a project stays in its row even when only an older line is recent enough. The field takes

* a date, `2026-01-15` or `15.01.2026`,
* a period back from the last sample, in days, weeks, months or years: `30 days` or `30d`, `2 weeks` or `2w`, `6 months` or `6m`, `1 year` or `1y`, with any number, in upper or lower case, with or without a space before the unit, and the unit in the singular as well.

The day the limit starts shows beside the field, and text that is neither form marks the field invalid and limits nothing. An empty field sets no limit. The **?** button beside the field lists the forms.

The slider beside it sets the usual periods, 1 day, 1 week, 2 weeks, 1, 3 and 6 months and 1, 2 and 3 years, and no limit at **∞**, its right end. It writes the short form of its step into the field, and what is typed into the field moves it to the nearest step, a date included.

**Nextcloud**, in the tabs **Apps**, **ExApps**, **Shipped Apps** and **Tools**, keeps the lines whose release runs on the major picked, and the projects that have one, in the same way as Released since; **any** sets no limit. The majors compare as the App Store compares them: a release for `<=33` runs on every 33.x, one without an upper bound on every later major. A catalogue row counts by the release the App Store lists, a line of a shipped app by the major of its server release, and a line without Nextcloud versions does not count. The select offers the majors from the lowest to the highest a catalogue release requires as its minimum, since an upper bound such as `<=99` names no real major.

**Checks**, in the tabs **Apps** and **Shipped Apps** only, since only those apps are built and measured, gives the number of warnings [`gh-nc-appsdiag`](App-diagnostics) found in the release the row shows, and a tick when it found none. A line of a shipped app shows the run of the app [as its server release ships it](App-diagnostics#apps-the-server-ships), which compares the build with the directory of the app in the server archive; it is apart from the runs of the App Store releases, also where the version is the same. The App Store does not deliver such an app, so its changelog is judged by the server release: [https://nextcloud.com/changelog/](https://nextcloud.com/changelog/) lists the changes of a server release together with those of the apps it ships. A missing `CHANGELOG.md`, and a missing section in an app of the server tree, is a note that points there. A `CHANGELOG.md` without a section for the version is a warning only when the server release before, in the order of `shipped.json`, shipped another version of the app or none. The note on how the App Store shows a pre-release is left out, and a section found is said to be there. The host may have a newer release of a line than the App Store ships, which is not measured yet; the line row then shows the checks of the newest measured release of the line, with its version beside them. A line without any measured release stays empty. An unmeasured catalogue row names the reason in the cell instead, with the sentence as its tooltip: **no stable release** when the App Store lists only nightlies or pre-releases, since only stable releases are measured, else the reason its downloads are empty, the host for one on another host than GitHub. That of an app outside the App Store says **no release tarball**, or **no versioned tag** when no tag of its repository names a version, which leaves the app unmeasured. A version measured more than once counts with its newest run. A measurement belongs to the project of the repository it measured and to those of the repositories the catalogue links for its app. The column sorts by the number of warnings, the unmeasured rows last in either direction. Besides the warnings of the analysers, three things count as a warning, so a release never looks clean only because an analyser did not get to run: a run that did not complete, a target that failed without leaving a result, and a REUSE lint that found the checkout not compliant.

A click on the count opens a row below with one block per measured app, so a repository with [several apps](App-diagnostics#apps-below-the-repository-root) shows each of them:

* the warnings in full, grouped by the analyser that found them, the analysers with warnings first,
* the `ok` and `info` findings of each analyser as counts, which fold out on a click; a skipped result is an `info` finding with the reason it was skipped,
* the counts of the [release comparison](App-diagnostics#the-release-comparison) by kind and class, and whether the tarball is signed,
* a link to the run directory, which holds every [result](App-diagnostics#results) of the run.

## The charts

Ticking rows in the table puts them into the charts above it, in the order they were ticked; **Clear** unticks them all. **Each ticked row counts** picks what a row stands for: its release line, the release it shows, or its whole project. **Split by** divides each row into its releases or its asset types.

**Shares** is a ring of the downloads in the last 7, 30 or 90 days, in the last year or in total. A repository that was not sampled yet when the period began counts from its first sample. More than 10 series would repeat a colour, so the rest fold into one slice.

**Over time** shows the downloads per hour, day or week, or the downloads in total at the end of each, over the last 7, 30 or 90 days, the last year or since the sampling began, as lines or bars, optionally on a log scale. A bucket that would give more than 2500 points over the range is disabled, and a disabled choice moves to the finest one left. The first sample of a repository is where its counting begins, not downloads within its bucket. Of more than 10 series, the 10 with the most downloads are drawn, and a note below the chart says so.

## Across a reload

The start page keeps its settings across a reload: the tab, the filter and Invert, Released since, the category, Nextcloud, Enabled, the repository, the column and direction the table is sorted by, and every control of the charts. They live in the `localStorage` of the browser, under the key `gh-stats.settings`, and only those that differ from the defaults; no cookie is set and nothing leaves the browser. A stored choice the page no longer offers, such as a category the catalogue has dropped, falls back to its default. A browser that blocks the site data, or a private window once it is closed, keeps nothing, and the page starts from the defaults. **Reset**, beside Released since, sets every control back to its default and removes the key. The ticked rows are not kept.

## The app page

Every app of the App Store catalogue has a page of its own at `#app/<app id>`, for example [`#app/files_sharing_raw`](https://ernolf.github.io/gh-stats/#app/files_sharing_raw). It opens without loading the database again, and **All apps** or the back button of the browser returns to the start page with the same rows ticked and at the same scroll position.

The page shows what the App Store shows of the app, read from the catalogue the site was built with:

* name, summary and description in the first language of the browser the app has, else in English,
* a link to the app in the App Store, and the website, issue tracker, discussion and documentation links the app gives,
* the categories by name, the authors with their homepage, the rating overall and of recent ratings with the number of ratings, and when the app was added and last changed,
* the screenshots,
* for a shipped app, since which Nextcloud major the server ships it, and every server release whose archive ships it, master and every release of each major the file lists, with its date, the version of the app in it, whether that release enables it always, by default or not, a link to its source and the checks of the app as that release ships it; beside the checks, **check** or **recheck** opens a prefilled issue that asks to measure the app as that release ships it, and **remove check** one that asks to remove its result, except for the newest release of a major, the newest pre-release of a major without a release, and master, whose result stays unless they enable the app always,
* every release in the catalogue with its date, its channel (nightly, pre-release or stable, with ⚠ as on the start page), its Nextcloud and PHP range, the databases and PHP extensions it requires, its licences, and its [Checks](#the-start-page) as on the start page.

A shipped app the App Store does not list has a page as well, with its id, since when it is shipped and its server releases.

An app outside both has a page with its id, its kind where it is a template or developer tool or an ExApp, its repository, the Nextcloud versions and the version its default branch declares, and when its repository was last pushed. The tarball measured is a build of gh-stats from a tag, or from the default branch where the repository has no tag, not one of the maintainer, and the page says so. Below follow the newest tags, as `gh-nc-unlisted` keeps them, each with the version it names and its checks; beside the checks of a tag with a stable version, **check** or **recheck** opens a prefilled issue that asks to build and measure the app from that tag, and **remove check** one that asks to remove its result, except for the newest tag, whose result stays. A repository without tags has one line, its default branch, which only the regular runs measure. An ExApp is not built, so the page says it is not measured, and its tags have no checks and no requests.

The description is Markdown with HTML allowed. It is rendered with [marked](https://github.com/markedjs/marked) and sanitised with [DOMPurify](https://github.com/cure53/DOMPurify), which keeps text, structure, links and images and drops every style, class, id and element that loads anything by itself.

Images in the description and the screenshots stay placeholders until **Load images** is clicked, which loads all images of the page at once, without a referrer: loading an image tells its host the address of the visitor. The catalogue lists the screenshots through the image proxy of the App Store; the page loads them from the URL the author gave, which the proxy URL holds, so the browser never contacts the App Store.

Below follow the downloads: the release lines of the app's project with the figures and checks of the start page, and the charts for these lines. The charts are the ones of the start page, which get back the rows ticked there when the app page closes. An app whose releases are not downloaded from a release on GitHub, Forgejo or Gitea has no downloads on its page.

## How the site is built

The workflow `.github/workflows/gh-stats-site.yml` builds the site and deploys it to GitHub Pages. The sampler workflow dispatches it after every upload of its database; **Run workflow** starts it by hand. A new measurement shows on the site with the next build. A build

1. downloads the sampler database and `tools.json` from the release `sampler-db` and the App Store catalogue and the shipped and the unlisted apps from the release `catalogue`, and checks out the JSON results of the measurements and `tools.json` from the branch `data`, without `reuse.json`, which lists every file of a checkout and is by far the largest,
2. builds the site database with `gh-stats-site-db` (see below),
3. adds the libraries the pages use, sql.js, uPlot, marked and DOMPurify, each from its npm tarball, pinned to one version and checked against the integrity hash the npm registry lists for it, so visitors load nothing from a third-party host,
4. deploys the pages under `site/` together with the database as a Pages artifact.

Nothing of it is committed, so the git history does not grow with every build.

The database lies under `db/<run id>/` and `config.json` points to it. Pages lets a browser cache every file for 10 minutes; with a fixed name, a cached file of one build could meet a file of the next.

`config.json` also names the versions shown under **Built with** at the foot of the page: those of the four libraries from `site/package-lock.json`, those of the tools the sampler ran with from `tools.json` in the release `sampler-db`, and those of Podman and ncmake from `tools.json` on the branch `data`. ncmake runs from its main branch, so its commit stands in for a version. The SQLite version is the one sql.js reports. Every component is a badge in its brand colour, with its logo where it has one; the logos are served with the site, so the page loads no badge from a third-party service.

To deploy the site in a fork, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**.

## Why the database is loaded whole

Pages compresses every file with gzip when the browser accepts it, binary files included, and then counts a byte range in compressed bytes. A request for a part of the database would therefore return part of a gzip stream instead of database pages. Fetched whole, the file arrives compressed and the browser decompresses it on the fly; a database of 130 MB transfers as roughly a sixth of that. The progress bar counts the decompressed bytes against the size `config.json` announces.

## `gh-stats-site-db`

```sh
gh-stats-site-db -o <file> [-r <dir>]
```

Writes the database the site serves to `<file>`, which must not exist yet. It reads the sampler database (`GH_STATS_DB`), the App Store catalogue (`APPSTORE_CACHE`), the names of its categories when there is a `categories.json` (`APPSTORE_CATEGORIES_CACHE`), the shipped apps when there is a `shipped.json` of [`gh-nc-shipped`](#gh-nc-shipped) (`SHIPPED_CACHE`, by default beside `APPSTORE_CACHE`), the apps outside both when there is an `unlisted.json` of [`gh-nc-unlisted`](#gh-nc-unlisted) (`UNLISTED_CACHE`, likewise beside it) and, with `-r`, the run directories below `<dir>`, the directory `apps/` of a checkout of the branch `data`, and changes none of them. Without `-r` the three measurement tables stay empty. The copy is written without a journal and vacuumed, drops the tables `etags` and `repos`, which only the sampler needs, keeps only the spelling sampled first of a repository the sampler lists in two spellings, as the hosts do not tell them apart, moves the rows of a renamed repository to its current name, and adds what the browser cannot derive cheaply:

| Table or column | Holds |
|---|---|
| `apps` | app id, name, host, owner and repository of every App Store app, from `apps.json` and `appapi_apps.json`, whose releases are downloaded from a release on GitHub, Forgejo or Gitea |
| `platforms` | the Nextcloud version range the catalogue lists for every release whose download is a release asset |
| `releases.vkey` | the version sort key of `gh-stats`: the version from its first digit, without a suffix, its first four components zero-padded, taken from the highest App Store version the catalogue links the release under, or from the tag when the catalogue does not link it |
| `releases.pre_tag` | 1 when the tag is named like a pre-release |
| `releases.store` | 1 when the catalogue links the release as stable, 0 when only as a nightly or with a pre-release version, empty when it does not link it |
| `releases.pre` | 1 when the release is a pre-release: by `store` when the catalogue links it, else by the flag of its host or `pre_tag` |
| `releases.mismatch` | 1 when the App Store lists the release as stable while its host flags it as a pre-release or its tag names one |
| `projects` | the project every repository belongs to and when its sampling began |
| `summary` | one row per project and release line with its newest release, its Nextcloud range and the figures of the start page: `total`, `d1`, `d7`, `d30` |
| `measurements` | the newest run of every measured app version, from its `summary.json`: run directory, host, owner, repository, subdirectory, app id, the version the run was asked for (else the one its `info.xml` declares), whether the server can restrict the app to groups, the server release of a shipped app measured as that release ships it, tag, status and reason, the tarball, whether it is signed, and the counts of the release comparison |
| `targets` | the make targets of each run with exit code, why a result was skipped, and whether the target left a JSON result |
| `findings` | the findings of the analysers of each run with level, id and text, and one finding of its own for an incomplete run, a failed target, a skipped result, a JSON result the branch `data` no longer holds and the REUSE lint |
| `app_details` | what the [app page](#the-app-page) shows of every app in the catalogue, and in `exapp` whether it is an AppAPI app: categories, authors with name and homepage but without mail address, the links, the ratings with their counts, when it was added and last changed, and the screenshots with the URL the author gave instead of the proxy URL |
| `app_texts` | name, summary and description of every app per language |
| `categories` | the English name of every App Store category, which `app_details` lists by id, from `categories.json`; empty without it |
| `app_releases` | every release of every app in the catalogue: version, date, whether it is a nightly, whether the App Store lists it as stable, whether that contradicts its host, the host of its download and whether that is a release asset, licences, Nextcloud and PHP range, and the databases and PHP extensions with the versions it requires |
| `shipped` | every app the server ships, by server release: the server version, its major, its tag or master, the date of its archive, whether it is master or the newest release of its major, and the app's id, name and version with the repository, path and tag or branch its source is at, whether that release enables it always, by default or not, whether the server can restrict it to groups, and the server release before it that ships the app with the version it ships; empty without `shipped.json` |
| `shipped_since` | the Nextcloud major every shipped app is shipped since |
| `unlisted` | every app outside the catalogue and the server: its id, name and the version its default branch declares, its Nextcloud range in the form of a catalogue release, host, repository and directory, its newest tag, its newest tags as a JSON array, newest first, whether it is an ExApp and whether a template or developer tool, whether one of its newest releases carries a tarball, which leaves it unmeasured, and when it was last pushed; empty without `unlisted.json` |

The figures in `summary` refer to the last sampler run of the database, `max(ts)` of `runs`. The [[Data model]] describes the tables the copy keeps from the sampler.

## `gh-nc-shipped`

```sh
gh-nc-shipped [-f <file>]
gh-nc-shipped -x <server-version|master> <app-id> <dir>
```

Writes the apps the Nextcloud server ships to `<file>` as JSON, by default `shipped.json` in the state directory. It reads every release of each major the [maintenance schedule](https://github.com/nextcloud/server/wiki/Maintenance-and-Release-Schedule) lists as supported and of the newest major it lists as end of life, from the tags of `nextcloud/server`, and master from the daily archive `latest-master.zip`. A major newer than those counts as well: the server tags it from its first beta on, before the schedule lists it. While it has no release, it has its newest pre-release, `37.0.0beta2` or `37.0.0rc1`, from the archive under `prereleases/`, and no older one; alpha sorts before beta and beta before rc. The suffix is matched without case, since the tags and the archives spell it `rc` or `RC`, not always alike: the tag `v35.0.0rc2` has the archive `nextcloud-35.0.0RC2.zip`. A pre-release of a patch release, `35.0.2rc1`, is not read. `latest` marks the newest release of each of these majors and master. A release stays in the file once its major has left the schedule, no longer marked as `latest`; a pre-release stays only while it is the newest of a major without a release. Of each archive, `core/shipped.json` names the apps it ships, `version.php` the server version and, as `build`, its `$OC_Build`, the time the archive was built and the server commit it was built from, and `appinfo/info.xml` of each app its name and version. `core/shipped.json` also names under `alwaysEnabled` the apps that cannot be disabled and under `defaultEnabled` those a new installation enables, so each app of a release is kept as `always`, `default` or `optional`, and as `null` where the file lacks one of the two lists. `restrictable` is `false` for an app whose `<types>` in `appinfo/info.xml` hold a type the server never restricts to groups, `filesystem`, `prelogin`, `authentication`, `logging` or `prevent_group_restriction` (`AppManager::$protectedAppTypes`), and `true` for any other.

An archive is a zip with its directory at the end, so ranges of the archive read the directory and the files above without downloading the archive: for 35.0.2 that is 7.7 MB of 296 MB. Every range is bound to the ETag of the archive, so a file replaced in between fails instead of mixing two archives.

An app of the server tree has its source in `nextcloud/server`, at the path `apps/<id>`, at the tag of the release or at master. An app with a repository of its own under the owner of the server has that repository at the tag of the server release, or at its default branch for master. An app whose source is in neither is left out.

The lowest major whose first release, `M.0.0`, or one of the archives read lists an app is the one it is shipped since, for each app of a release marked as `latest`. The file keeps the `core/shipped.json` of every `M.0.0`, an empty list where the tag has none, so each one is fetched only once. A release whose archive the previous file holds is taken over unread, master only while its ETag is unchanged, unless the entry has no `build` yet or an app of it is not yet kept as enabled or not, or as restrictable or not, so a run without a new server release and without a new master archive reads none. The newest release of each major and master are read whatever the count; an older release only while the run has read fewer than `SHIPPED_MAX_READS` archives, the newest first, so the rest is left to the next run. A major whose newest tag has no archive yet, as a tag can come before it, has the release before it as its newest, and master without an archive keeps its previous entry.

| Variable | Default | Meaning |
|---|---|---|
| `SHIPPED_FILE` | `$GH_STATS_DIR/shipped.json` | as `-f` |
| `SERVER_REPO` | `nextcloud/server` | the server repository |
| `SERVER_APPS_OWNER` | the owner of `SERVER_REPO` | the owner of the apps with a repository of their own |
| `SERVER_SCHEDULE_URL` | the page `Maintenance-and-Release-Schedule` of the server wiki | the maintenance schedule |
| `SERVER_DOWNLOAD_URL` | `https://download.nextcloud.com/server` | the download base, with `releases/`, `prereleases/` and `daily/` below it |
| `SHIPPED_MAX_READS` | `5` | the archives a run reads besides the newest of each major and master |

`-x` unpacks `apps/<app-id>/` of the archive of one server release, `35.0.2` or `v35.0.2`, also of a pre-release such as `37.0.0rc1`, or of the daily archive of master, into `<dir>/<app-id>/` and prints the URL of the archive, then the `$OC_Build` of its `version.php`: the time the archive was built and the server commit it was built from. It reads and writes nothing else. The files of an app lie one after the other in the archive, so one range carries all of them, and each file is cut out of it locally. [`gh-nc-appsdiag -s`](App-diagnostics#apps-the-server-ships) compares that tree with what the app's source builds.

The workflow `gh-stats-catalogue.yml` runs it after every extract and keeps the file as an asset of the release `catalogue`, uploaded only when it changed.

## `gh-nc-unlisted`

```sh
gh-nc-unlisted [-f <file>]
```

Writes the Nextcloud apps that are neither in the App Store catalogue nor shipped by the server to `<file>` as JSON, by default `unlisted.json` in the state directory. Its owners are those the catalogue, `apps.json` and `appapi_apps.json`, names on GitHub through the download URL of a release, the website or the issue tracker of an app, the owners of the repositories in the `shipped.json` of [`gh-nc-shipped`](#gh-nc-shipped), those the catalogue names on another host that answers `/api/v1/version` as Forgejo and Gitea do, and those `UNLISTED_INCLUDE` names. Every repository of each owner is listed. One that is a fork, a mirror, archived, empty or private is left out, as is one `UNLISTED_EXCLUDE` names; a repository `UNLISTED_INCLUDE` names is read whatever it is, unless it is empty or private.

Of each repository the tree of the default branch is fetched without its blobs, which takes about two seconds, and every tracked `appinfo/info.xml`, at the root or in a directory below it, that declares a `<nextcloud>` dependency is an app: its id, name and version, the `min-version` and `max-version` of that dependency and whether it declares an `<external-app>`, which makes it an ExApp, are kept with the directory it is in. Of a repository with an app, its newest `UNLISTED_TAGS` tags, newest first, and whether one of its newest `UNLISTED_RELEASES` releases carries a `.tar.gz` or `.tgz` asset are kept as well. The tags are ordered by their name without a leading `v`, as `sort -V` orders it, with an `-alpha`, `-beta` or `-rc` version before its release.

`repos` holds every repository read, with or without an app, under `[<host>/]<owner>/<repo>` in lower case, with the times it was created and last pushed. A repository whose pushed time is unchanged is taken over from the previous file unread, unless it has an app and its entry no tags, or an app without the ExApp flag, as one written before these were kept. A run reads at most `UNLISTED_MAX_READS` repositories, the most recently pushed first, and leaves the rest to the next run; one that could not be read keeps its previous entry and is due again in the next run. The repositories of an owner whose listing failed are taken over, those of an owner that no longer exists are dropped.

`apps` lists the apps of `repos` whose id is neither in the catalogue nor in a server release of `shipped.json`, nor named by `UNLISTED_EXCLUDE`, sorted by id, each with `exapp` and with `tool`, which is true for the apps of the repositories `UNLISTED_TOOLS` names. Of several repositories with the same id, the one created first counts.

`UNLISTED_INCLUDE` and `UNLISTED_EXCLUDE` take owners and repositories as `owner`, `owner/repo`, `host/owner` or `host/owner/repo`, separated by spaces or line breaks; a first part with a dot is a host, without one the host is `github.com`. `UNLISTED_EXCLUDE` also takes app ids, as `id:<app-id>`, since a bare word is an owner. An entry of another form ends the run. `UNLISTED_TOOLS` takes repositories only, in the same forms, and they are read as those `UNLISTED_INCLUDE` names; an owner or an app id ends the run.

| Variable | Default | Meaning |
|---|---|---|
| `UNLISTED_FILE` | `$GH_STATS_DIR/unlisted.json` | as `-f` |
| `APPSTORE_CACHE` | `$GH_STATS_DIR/apps.json` | the App Store catalogue |
| `APPSTORE_APPAPI_CACHE` | beside `APPSTORE_CACHE` | the AppAPI catalogue `appapi_apps.json` |
| `SHIPPED_CACHE` | beside `APPSTORE_CACHE` | `shipped.json`, optional |
| `UNLISTED_INCLUDE` | unset | owners and repositories to scan as well |
| `UNLISTED_EXCLUDE` | unset | owners, repositories and app ids to leave out |
| `UNLISTED_TOOLS` | unset | the repositories of templates and developer tools |
| `UNLISTED_MAX_READS` | `3000` | the repositories a run reads |
| `UNLISTED_JOBS` | `8` | the listings and reads that run at once |
| `UNLISTED_RELEASES` | `10` | the releases looked at for a tarball |
| `UNLISTED_TAGS` | `20` | the newest tags kept of a repository with an app |

The workflow `gh-stats-unlisted.yml` runs it once a day, when `gh-stats-catalogue.yml` finds a new daily build of master, and keeps the file as an asset of the release `catalogue`.
