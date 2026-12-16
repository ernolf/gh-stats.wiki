# Start page

> [!TIP]
> **TL;DR:** one row per project, split into five tabs. Each row shows the newest release line, **older lines** folds out the others. Filter, **Released since** and **Nextcloud**, with or without **and newer**, narrow the rows; the settings survive a reload through `localStorage`.

A line above the charts says when the build on the page was made, in the time zone of the browser, and how long ago that was.

## Projects

One row per **project**: the repositories that publish one app or one piece of software.

* Two repositories belong to one project when the App Store catalogue lists both for the same app, or when they share a name and their owners are listed together for one app elsewhere in the catalogue, which also covers projects that are no App Store app.
* The repository an app is developed in belongs to the project of that app when its releases are downloaded from another one, as with `nextcloud-releases/<app>` and `nextcloud/<app>`. [`gh-nc-sources`](Release-sources#finding-the-development-repository) confirms it by a tag both repositories have.
* Names compare without case, as the hosts do, and an owner is one owner on one host.
* The row names the apps of the project, each linked to [its page](App-page), and links all of its repositories on their host.
* A link that leaves the site opens in a new tab, so the view keeps its open rows and its scroll position; a link to an app page stays in the tab, and so does a count, which opens the version it counts on the app page.
* The figures of a release add up the assets of all of them.
* A repository the sampler holds under two spellings that differ only in case counts once, in the spelling sampled first.
* A renamed repository counts under its current name, the rows of its old name filling in what the new one lacks.
* A repository the last sampler run did not sample and the catalogue does not list is no project any more.

## Tabs

| Tab | Holds |
|---|---|
| **Apps** | the projects with an ordinary App Store app |
| **ExApps** | those whose apps are all AppAPI apps |
| **Shipped Apps** | the apps that come with the Nextcloud server |
| **Tools** | the templates and developer tools outside the App Store |
| **Other** | the Nextcloud server, its clients and every other project without an app; the server has a row **master** below its newest line |

Each tab keeps its own ticks, so the [charts](Site-charts) show the rows of the tab shown.

The tabs, the filters and the column headings stay at the top of the window while the rows scroll beneath them. Once the page header is out of view, **Back to top** in the lower right corner returns to the top of the page.

### Catalogue apps without a project row

An app of the catalogue that no project row shows, because its releases are downloaded from elsewhere, were not sampled yet, or it has none, gets a row of what the App Store lists: its newest release, the newest stable one where it has one, else the newest that is no nightly, with empty download columns. Their tooltip gives the reason, by the download of that release:

* the App Store lists no release or names no download;
* the download is on another host than GitHub;
* it is a file on GitHub that is no release asset, such as a `/raw/` link;
* it is a release asset whose repository gh-stats leaves out, because its newest release is too old or, on another host than GitHub, because the host does not answer as Forgejo or Gitea.

Where the release is no release asset and [`gh-nc-sources`](Release-sources) found its repository and tag:

* the row says `from <repository>, tag <tag>`, linked to the repository;
* gh-stats builds and checks that tag and holds it against the tarball the App Store delivers, and its download columns stay empty;
* the app page marks each such release the same way, and a version built from the tag of another shows the checks of that tag.

### Apps outside the App Store

* An app that is neither in the catalogue nor shipped by the server, as [`gh-nc-unlisted`](Unlisted-apps-list) finds it, and whose repository publishes no release tarball, has a row in **Apps** as well: the version of its newest tag, or, where the repository has no tag, the version its default branch declares, linked to its repository, with the Nextcloud versions its `info.xml` declares.
* Nobody downloads it from a release gh-stats samples, so its download columns stay empty.
* Such an app that is an ExApp has its row in **ExApps** instead, unmeasured, since gh-stats does not build ExApps.
* An app whose id has a character other than a letter, a digit, `-` and `_`, as `{{app_id}}`, is the template of an app, whose id a generator fills in; it is not measured, and its row says **placeholder id**.

### Tools

* The apps of the repositories `UNLISTED_TOOLS` names are in **Tools**.
* A repository the sampler samples has the row of its project with the downloads of its releases, any other the row of its newest tag as above.
* A tool without a tag shows its default branch on the row, and **older lines** folds out its branches `stable<major>` of the majors the server still ships, newest first, each with the version and the Nextcloud versions its head declares and its checks.
* An ExApp among them is marked **ExApp** and not measured, and the category filter is hidden there.

## Shipped Apps

**Shipped Apps** has one row per app the server ships, with one line per server release whose archive ships it: the newest release of every maintained major, of the newest end-of-life major and master (see [`gh-nc-shipped`](Shipped-apps-list)).

* A major the server tagged before its first release, from its first beta on, has a line of its own for its newest pre-release, `37.0.0rc1` or `37.0.0beta2`, below master, which already builds the major after it; once the major is released, its release takes that line's place.
* The older releases of a major are on the [app page](App-page).
* The row shows master, and **older lines** folds out the majors below it, newest first; an app that master no longer ships shows its newest major on the row.
* A line gives the version of the app in that archive, linked to its source at the tag of the server release or at master, and the server release in the column **Nextcloud**, as the version string of its `version.php` gives it, `35.0.0 RC1` for a pre-release, for master `master 36.0.0 dev`.
* An app of the server tree links its directory `apps/<id>` in `nextcloud/server`, an app with a repository of its own that repository, and where an app lives can change from one major to the next.
* Beside its name, the row links the same: an app of the server tree its directory `apps/<id>` at the tag of the server release the row shows or at master, an app with a repository of its own that repository.
* Nobody downloads the server archives from a host gh-stats samples, so the tab has no download columns, and there is nothing to tick or compare.
* Each line has the **Checks** of the app as that server release ships it.
* An app the App Store lists as well keeps its App Store releases under **Apps**, so the two tabs overlap on purpose.
* In the other tabs, the row of a shipped app says below its name since which Nextcloud major the server ships it.

In place of the download columns come four columns:

| Column | On | Shows |
|---|---|---|
| **Shipped since** | the row | the Nextcloud major the server ships the app since: the lowest major whose first release, or one of the archives read, lists the app in `core/shipped.json`. That file exists since Nextcloud 9, so 9 stands for 9 or earlier. The column sorts, the newest major first, so an app the newest major ships for the first time comes to the top |
| **Enabled** | every line | what the `core/shipped.json` of that server release says of the app, as a letter the legend beside the filters explains: **A**, always enabled, part of the server, which cannot be disabled; **E**, enabled by default, which a new installation enables; **D**, disabled by default, which it leaves to be enabled |
| **Not restrictable** | every line | an X where the server cannot restrict the app to groups (see below) |
| **Server tree** | every line | an X where the app is developed in `nextcloud/server` |

## Marks below the name

### cannot be restricted to groups

**cannot be restricted to groups** below the version of a release, in the tab **Apps** and on the app page, and an X in the column **Not restrictable** of the tab **Shipped Apps**, mark an app that an admin cannot limit to some groups.

* The `<types>` in its `appinfo/info.xml` hold `filesystem`, `prelogin`, `authentication`, `logging` or `prevent_group_restriction`, and the server refuses to restrict such an app.
* The App Store does not show this.
* A release from the App Store is read when it is measured, so a release not yet measured has no mark; a shipped app is read from the archive of each server release.
* Of a repository with several apps, the tooltip names those it applies to.

### Known security issue

**Known security issue**, in red below the name of an app, in every tab, marks an app with a security finding that was reported to its maintainer and not fixed by its deadline.

* The tooltip says when it was reported and suggests disabling the app until a fixed release is available.
* The [app page](App-page) says the same in red below its name.
* The site names nothing of the finding itself.
* How a finding gets there is described in [Security findings](Security-findings#the-stages-of-a-finding).

## Filters

* The filter and **Released since** stand beside the tabs and apply to every tab.
* Below them, in the tabs **Apps**, **ExApps**, **Shipped Apps** and **Tools** only, come the category and **Nextcloud**.
* In **Apps** and **ExApps** the choice of [App Store](#app-store) follows **Nextcloud**.
* In **Shipped Apps** two more come, both judging an app by the line on its row:
  * whether the server release enables the app: **always enabled**, **can be disabled**, which takes both of the other two, **enabled by default** or **disabled by default**;
  * where the app is developed, in the **server tree** or in an **own repository**.
* The legend of the column **Enabled** follows them in the same row.
* The category drop-down lists the categories of the App Store by their English names, after **All categories**. A category keeps the projects with an app that carries it and adds to the other filters.
* The tab **Other** has no categories and no Nextcloud versions, so that row is hidden there; the tools carry no category, so **Tools** has no category drop-down.
* A site built from a catalogue without the names of the categories has no category drop-down, and the app page then gives the ids.
* The filter narrows the projects by app name, app id, owner or repository; with **Invert** ticked beside it, it keeps the projects the text does not match instead.

### Released since

**Released since** keeps the lines whose release was published on or after a day, and the projects that have one. The newest line of such a project stays in its row even when only an older line is recent enough. The field takes

* a date, `2026-01-15` or `15.01.2026`,
* a period back from the last sample, in days, weeks, months or years: `30 days` or `30d`, `2 weeks` or `2w`, `6 months` or `6m`, `1 year` or `1y`, with any number, in upper or lower case, with or without a space before the unit, and the unit in the singular as well.

* The day the limit starts shows beside the field, and text that is neither form marks the field invalid and limits nothing.
* An empty field sets no limit.
* The **?** button beside the field lists the forms.
* The slider beside it sets the usual periods, 1 day, 1 week, 2 weeks, 1, 3 and 6 months and 1, 2 and 3 years, and no limit at **∞**, its right end. It writes the short form of its step into the field, and what is typed into the field moves it to the nearest step, a date included.

### Nextcloud

**Nextcloud**, in the tabs **Apps**, **ExApps**, **Shipped Apps** and **Tools**, keeps the lines whose release runs on the major picked, and the projects that have one, in the same way as Released since; **any** sets no limit.

* With **and newer** ticked beside it, a line counts as well when its release needs a later major, so only releases whose newest major is below the one picked drop out. With **any** the checkbox is disabled.
* The majors compare as the App Store compares them: a release for `<=33` runs on every 33.x, one without an upper bound on every later major.
* A catalogue row counts by the release the App Store lists, a line of a shipped app by the major of its server release, and a line without Nextcloud versions does not count.
* The select offers the majors from the highest down to the lowest a catalogue release requires as its minimum, since an upper bound such as `<=99` names no real major.

### App Store

The choice beside **Nextcloud**, in the tabs **Apps** and **ExApps** only, keeps the apps by whether they are in the App Store.

| Choice | Shows |
|---|---|
| **All apps** (default) | the apps of the App Store and the [unlisted apps](Unlisted-apps-list) |
| **In the App Store** | the apps of the App Store only |
| **Not in the App Store** | the unlisted apps only |

* An unlisted app carries no category, so the category drop-down is hidden while **Not in the App Store** is chosen.

## Release lines

A project has one **release line** per major.minor version. The row shows the newest line, and **older lines** folds out the others below it. Each line shows its newest release: the highest version that is not a pre-release. A project without such a release has a single line, its newest pre-release.

* A repository may tag more than its app, a desktop client, a server or a branch, so the lines of a project with an app come from the releases the catalogue links.
* For a release the catalogue links, the App Store decides both: the version is the one the App Store lists, and the release is a pre-release unless the App Store lists it as stable.
* The App Store takes the version from the `info.xml` of the tarball, a version with a `-` suffix is a pre-release there, and a nightly upload is never stable, so the tag plays no part: a tag `v.387` shipping 3.87.0 sorts into the line 3.87, and a stable 1.7.0 tagged `v1.7.0-rc.1` is the newest release of its line.
* A release the catalogue does not link is a pre-release when its host flags it as one or its tag is named like one (`-dev`, `-rc`, `-beta`, `-alpha`, `-nightly`, `-pre`, `-snapshot`, as `gh-stats --stable=strict` decides).
* ⚠ marks a release the App Store lists as stable while its host flags it as a pre-release or its tag names one.
* Within a line, a release with counted assets goes before a newer one without, and a line without any counted assets is left out unless no line of its project has any.
* **Nextcloud** gives the Nextcloud versions the catalogue lists for that release; it stays empty for a release the catalogue does not know.

## Columns

* The columns are the downloads in total and in the last day, 7 days and 30 days.
* A period stays empty when the release is younger than it, or when a repository with assets of the release was not sampled yet at its start, since the whole total would otherwise count as new.
* Downloads are the summed counters of the assets `gh-stats` counts by default: `zip`, `tar.bz2`, `tar.gz`, `tar.xz` and `tgz`.
* **Stars** are the stars of the repositories of the project, as the sampler last recorded them, summed over its repositories; forks and watchers stand in the tooltip of the cell. They belong to the project, not to a release, so only its row shows them, and it stays empty while the sampler has no snapshot of any of its repositories.
* The columns sort the projects on a click, each with its lines.
* **Abandoned**, **Endpoints**, **Class loader**, **Unreferenced routes**, **Style**, **Checks** and **Security** are described in [[Checks and findings]].

### Compare with

**Compare with** adds a row below a line for any other release of the same project, with the same figures computed in the browser.

* The drop-down groups the releases by line, the row's own line first.
* The figures follow once the downloads of the project have arrived, as in the [charts](Site-charts#loading).
* No fixed rule picks the release worth comparing to: sometimes it is the previous one, sometimes the newest release of an older line, and sometimes the previous release says nothing because the newest replaced it after a few hours.

## Across a reload

The start page keeps its settings across a reload: the tab, the filter and Invert, Released since, the category, Nextcloud with its checkbox and newer, the App Store choice, Enabled, the repository, the column and direction the table is sorted by, and every control of the charts.

* They live in the `localStorage` of the browser, under the key `gh-stats.settings`, and only those that differ from the defaults; no cookie is set and nothing leaves the browser.
* A stored choice the page no longer offers, such as a category the catalogue has dropped, falls back to its default.
* A browser that blocks the site data, or a private window once it is closed, keeps nothing, and the page starts from the defaults.
* The ticked rows are not kept, except across the reload after a rebuild.

| Button | Effect |
|---|---|
| **Reset**, in the top right corner of the window, on the page of an app as well | sets every control back to its default and removes the key; it also closes the older lines, the comparisons and the help of Released since, and then loads the start page anew, from the page of an app as well, its scripts and styles included, so a newer build of the site shows without a reload by hand |
| **Collapse**, beside it | closes every open older line and leaves the controls as they are |

Both reach the rows the filter hides as well.

### After a rebuild

A rebuild of the site removes the files of the build before it. A page loaded before the rebuild notices when it next needs one of them, for the findings of a version, a chart or a comparison, then reloads by itself and opens again what was open, on the start page and on the page of an app:

* the older lines and the comparisons with the release they compared to;
* the ticked rows;
* the part that was asked for, at the same place in the window.

What was unfolded inside the findings of a version closes, and a part the rebuilt site no longer has stays closed.

* The tab keeps what was open in its `sessionStorage`, under the key `gh-stats.reopen`, for the one load that follows. A browser that blocks the site data reloads with all closed.
* Where a file is missing again within a minute of such a reload, the page offers **Reload** instead of reloading once more, so it never reloads in a loop.
