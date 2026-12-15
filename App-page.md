# App page

> [!TIP]
> **TL;DR:** every app has a page at `#app/<app id>`: an overview with what the App Store shows of it, its releases with their checks and its downloads, and a tab per measured version with its findings. Shipped and unlisted apps have pages too, and the server has one at `#server`.

Every app of the App Store catalogue has a page of its own at `#app/<app id>`, for example [`#app/files_sharing_raw`](https://ernolf.github.io/gh-stats/#app/files_sharing_raw).

* It opens without loading the database again.
* **All apps** or the back button of the browser returns to the start page with the same rows ticked and at the same scroll position.
* `#app/<app id>/<version>` opens the tab of a [measured version](#measured-versions), `#app/<app id>/<version>/<tab>` one of its tabs, for example `#app/files_sharing_raw/1.0.0/endpoints`.

## Overview

The first tab, **Overview**, shows what the App Store shows of the app, read from the catalogue the site was built with:

* name, summary and description in the first language of the browser the app has, else in English,
* a link to the app in the App Store, and the website, issue tracker, discussion and documentation links the app gives,
* the categories by name, the authors with their homepage, the licence, the rating overall and of recent ratings with the number of ratings, and when the app was added and last changed,
* where the licence changed between releases, each licence with the releases it covers, for example `agpl until 1.1.0` and `AGPL-3.0-or-later since 1.5.0`,
* the screenshots,
* for a shipped app, since which Nextcloud major the server ships it, and every server release whose archive ships it (see below),
* its [releases](#releases) with their downloads and the charts.

### Server releases of a shipped app

* Master and every release of each major the file lists, with its date, the version of the app in it, whether that release enables it always, by default or not, a link to its source and the checks of the app as that release ships it.
* Beside the checks, **check** or **recheck** opens a prefilled issue that asks to measure the app as that release ships it, and **remove check** one that asks to remove its result, except for the newest release of a major, the newest pre-release of a major without a release, and master, whose result stays unless they enable the app always.

### Releases

One table holds every release of the app, a row each: the release in the catalogue and the tag of its repository, joined by the version the tag names, else by the version the catalogue links the tag under.

* The catalogue gives the date, the channel (nightly, pre-release or stable, with ⚠ as on the start page), the Nextcloud and PHP range and the databases and PHP extensions it requires; the repository gives the tag, when it was published and the downloads in total and in the last 1, 7 and 30 days.
* A cell stays empty where one side has no value: a tag the catalogue does not list has no date, channel or requirements, a release in the catalogue without a tag no downloads.
* **Abandoned**, the columns of `php-audit` and [Style and Checks](Checks-and-findings) follow as on the start page.
* The rows are grouped by release line, the newest release of a line on its row and the older ones folded below; **older releases** opens them.
* Beside the checks of a stable release, or of the newest pre-release of an app without one, **check** or **recheck** opens a prefilled issue that asks to measure that version, and **remove check** one that asks to remove its result, except for the newest of them, whose result stays.

The tick in front of a release puts it into the [charts](Site-charts) below the table, each release a series of its own. The downloads of a line are not added up: each update of the same users would count again.

* The newest release of each line is ticked when the page opens.
* The tick in front of a line ticks the releases of the line with the most downloads, at most 10, as the chart draws no more, and clears its other releases. Once those are ticked, it clears them all.
* With other releases of a line ticked, its tick shows as partly ticked.
* The page has no **Clear**, so the part with the charts always stays; the start page gets back the rows ticked there when the app page closes.
* An app whose releases are not downloaded from a release on GitHub, Forgejo or Gitea has neither downloads nor ticks nor charts on its page.

## Apps outside the App Store

A shipped app the App Store does not list has a page as well, with its id, since when it is shipped and its server releases.

An app outside both has a page with its id, its kind where it is a template or developer tool or an ExApp, its repository, the Nextcloud versions and the version its default branch declares, and when its repository was last pushed.

* The tarball measured is a build of ncmake from a tag, or from the default branch where the repository has no tag, not one of the maintainer, and the page says so.
* Below follow the newest tags, as `gh-nc-unlisted` keeps them, each with the version it names and its checks.
* Beside the checks of a tag with a stable version, **check** or **recheck** opens a prefilled issue that asks ncmake to build and check the app from that tag, and **remove check** one that asks to remove its result, except for the newest tag, whose result stays.
* A repository without tags has one line, its default branch, which only the regular runs measure.
* A tool without tags has a line as well for each branch `stable<major>` of a major the server still ships, with the version its head declares.
* ncmake does not build an ExApp, so the page says it is not measured, and its tags have no checks and no requests.
* An app whose id is a placeholder, as `{{app_id}}`, is the template of an app, not an app, so the page says it is not measured, and its tags have no checks and no requests.

The prefilled issues are handled by the [[Request workflow]].

## Description and images

* The description is Markdown with HTML allowed. It is rendered with [marked](https://github.com/markedjs/marked) and sanitised with [DOMPurify](https://github.com/cure53/DOMPurify), which keeps text, structure, links and images and drops every style, class, id and element that loads anything by itself.
* Images in the description and the screenshots load with the page, lazily as they come into view and without a referrer, from the hosts the authors name, which thereby see the address of the visitor. A screenshot links to its image.
* The catalogue lists the screenshots through the image proxy of the App Store; the page loads them from the URL the author gave, which the proxy URL holds, so the browser never contacts the App Store.

## Measured versions

Beside **Overview**, every measured version has a tab of its own:

* the releases of the app, the newest first, then the server releases that ship it as **Nextcloud *x.y.z***, then a run of no release under the directory it is kept in;
* a run that names no app belongs to the app of its repository;
* a run that ended because the repository has no tag for the version it was asked for has no tab when the App Store does not list that version either: it measured a version that does not exist. A release the App Store lists without a tag keeps its tab.

A version shows its runs, the newest first. Above its tabs each run has its title: its name links the source tree at the tag the run measured, in the subdirectory of the app when the run names one, or, for an app the server ships, its tree at that server release; a host whose [forge](Release-sources#finding-the-forge) is unknown gets no link; then the run directory, the `info.xml` the checks read and, after **Checked:**, the date and time the run started. The badges and the release comparison follow, see [the findings of a version](Checks-and-findings#the-findings-of-a-version).

The findings are split into tabs, each with the number of its warnings. The titles and the tabs stay at the top of the window while everything below scrolls beneath them, so another tab is one click away anywhere in a long one. Of a version with several runs, each run opens in a tab with its name and start time, which stick below the tabs while its findings scroll beneath them; **↑ Start** goes back to where the run begins.

| Tab | Holds |
|---|---|
| **Endpoints** | the [endpoint table](#endpoint-table) and the findings of `php-audit` and `runtime-audit` on routes |
| **L10N** | the findings of `l10n-lint` and `l10n-check` |
| **Style** | the messages of the style lints |
| **Security** | the findings of `secrets-audit` and, in the [private copy](Private-site-copy), those of the security targets |
| **Licenses** | the licences of the shipped packages, the findings of `reuse`, the licence findings of `deps-audit` and `license-drift` of `consistency-audit` |
| **Agents** | the findings of `lint-agents` in the files for coding agents: `AGENTS.md`, `CLAUDE.md`, the rules of Copilot, Cursor and other agents, and the skills |
| **Checks** | everything else, see [the findings of a version](Checks-and-findings#the-findings-of-a-version) |

* A version opens on the first tab with a warning, else on **Checks**.
* A finding that fits several tabs is in the first of Security, Style, L10N, Endpoints, Licenses and Agents.

### Endpoint table

One row per endpoint, in two halves:

* **Source**, as `php-audit` reads it: verb, path, kind, controller, OpenAPI scope and **Declared in**, the file and line that declare it, linked where the repository is on GitHub.
* One group per server `runtime-audit` ran on: **Registered**, the status **Signed in** and **Anonymous**, a 5xx status in red, and the log lines of the app, which open in place.
* **Reached**, in that group, says whether the request reached its route, by the route `occ router:match` finds for it: `yes`, the route that comes first for the path instead, or `no route`, where the server answers 404 or 405 itself. The status of such a request is not that of the route, and `route-unreached` names it among the findings. A run from before `runtime-audit` asked `occ router:match`, or a server before Nextcloud 31, has no such column.
* A route `runtime-audit` did not call says `not called: no value for <parameter>`.
* An endpoint `runtime-audit` knows and `php-audit` does not list has a row without the source half.

A headline above it counts the endpoints by kind and, per server, the routes called, not called, not registered, not reached and answered with a server error; route, OCS route and OpenAPI scope are explained below it.

The tables of `runtime-audit` for commands, jobs, settings forms, steps, capabilities and DAV stay in **Checks**.

## Server page

The server has a page of its own at `#server`, linked from its name in the tab **Other**:

* the screenshots of the README of `nextcloud/server`, fetched when the page opens;
* a link to the tab [**Shipped Apps**](Start-page#shipped-apps) of the start page, which lists the apps it ships with their checks;
* the downloads of its release lines with their charts.

Its measured versions are its release lines, master first, at `#server/<line>` and `#server/<line>/<tab>`.
