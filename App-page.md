# App page

> [!TIP]
> **TL;DR:** every app has a page at `#app/<app id>` with what the App Store shows of it, its releases with their checks, and its downloads. Images load only after **Load images**; shipped and unlisted apps have pages too.

Every app of the App Store catalogue has a page of its own at `#app/<app id>`, for example [`#app/files_sharing_raw`](https://ernolf.github.io/gh-stats/#app/files_sharing_raw).

* It opens without loading the database again.
* **All apps** or the back button of the browser returns to the start page with the same rows ticked and at the same scroll position.

## What the page shows

The page shows what the App Store shows of the app, read from the catalogue the site was built with:

* name, summary and description in the first language of the browser the app has, else in English,
* a link to the app in the App Store, and the website, issue tracker, discussion and documentation links the app gives,
* the categories by name, the authors with their homepage, the rating overall and of recent ratings with the number of ratings, and when the app was added and last changed,
* the screenshots,
* for a shipped app, since which Nextcloud major the server ships it, and every server release whose archive ships it (see below),
* every release in the catalogue with its date, its channel (nightly, pre-release or stable, with ⚠ as on the start page), its Nextcloud and PHP range, the databases and PHP extensions it requires, its licences, and its [Style and Checks](Checks-and-findings) as on the start page.
* Beside the checks of a stable release, or of the newest pre-release of an app without one, **check** or **recheck** opens a prefilled issue that asks to measure that version, and **remove check** one that asks to remove its result, except for the newest of them, whose result stays.

### Server releases of a shipped app

* Master and every release of each major the file lists, with its date, the version of the app in it, whether that release enables it always, by default or not, a link to its source and the checks of the app as that release ships it.
* Beside the checks, **check** or **recheck** opens a prefilled issue that asks to measure the app as that release ships it, and **remove check** one that asks to remove its result, except for the newest release of a major, the newest pre-release of a major without a release, and master, whose result stays unless they enable the app always.

## Apps outside the App Store

A shipped app the App Store does not list has a page as well, with its id, since when it is shipped and its server releases.

An app outside both has a page with its id, its kind where it is a template or developer tool or an ExApp, its repository, the Nextcloud versions and the version its default branch declares, and when its repository was last pushed.

* The tarball measured is a build of ncmake from a tag, or from the default branch where the repository has no tag, not one of the maintainer, and the page says so.
* Below follow the newest tags, as `gh-nc-unlisted` keeps them, each with the version it names and its checks.
* Beside the checks of a tag with a stable version, **check** or **recheck** opens a prefilled issue that asks ncmake to build and check the app from that tag, and **remove check** one that asks to remove its result, except for the newest tag, whose result stays.
* A repository without tags has one line, its default branch, which only the regular runs measure.
* ncmake does not build an ExApp, so the page says it is not measured, and its tags have no checks and no requests.

The prefilled issues are handled by the [[Request workflow]].

## Description and images

* The description is Markdown with HTML allowed. It is rendered with [marked](https://github.com/markedjs/marked) and sanitised with [DOMPurify](https://github.com/cure53/DOMPurify), which keeps text, structure, links and images and drops every style, class, id and element that loads anything by itself.
* Images in the description and the screenshots stay placeholders until **Load images** is clicked, which loads all images of the page at once, without a referrer: loading an image tells its host the address of the visitor.
* The catalogue lists the screenshots through the image proxy of the App Store; the page loads them from the URL the author gave, which the proxy URL holds, so the browser never contacts the App Store.

## Downloads

* Below follow the downloads: the release lines of the app's project with the figures, the **Abandoned** packages, the columns of `php-audit` and the **Style** and **Checks** of the start page, and the charts for these lines.
* The charts are the ones of the start page, which get back the rows ticked there when the app page closes.
* An app whose releases are not downloaded from a release on GitHub, Forgejo or Gitea has no downloads on its page.
