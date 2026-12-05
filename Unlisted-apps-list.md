# Unlisted apps list

> [!TIP]
> **TL;DR:** `gh-nc-unlisted` finds the Nextcloud apps that are neither in the App Store catalogue nor shipped by the server, by reading every repository of the owners the catalogue names, and writes them to `unlisted.json`.

## Running it

```sh
gh-nc-unlisted [-f <file>]
```

Writes the Nextcloud apps that are neither in the App Store catalogue nor shipped by the server to `<file>` as JSON, by default `unlisted.json` in the state directory.

The workflow `gh-stats-unlisted.yml` runs it once a day, when `gh-stats-catalogue.yml` finds a new daily build of master, and keeps the file as an asset of the release `catalogue` (see [[Unlisted workflow]]).

## Which owners

* those the catalogue, `apps.json` and `appapi_apps.json`, names on GitHub through the download URL of a release, the website or the issue tracker of an app;
* the owners of the repositories in the `shipped.json` of [`gh-nc-shipped`](Shipped-apps-list);
* those the catalogue names on another host that answers `/api/v1/version` as Forgejo and Gitea do;
* those `UNLISTED_INCLUDE` names;
* those the code search of GitHub has named (see [The code search](#the-code-search));
* the members of the organisations `UNLISTED_ORGS` names: on GitHub those the token of `gh` lists, which are all of them for a member with the scope `read:org` and the public ones otherwise, on a Forgejo or Gitea host the public ones.

## Which repositories

* Every repository of each owner is listed.
* One that is a fork, a mirror, archived, empty or private is left out, as is one `UNLISTED_EXCLUDE` names.
* A repository `UNLISTED_INCLUDE` names is read whatever it is, unless it is empty or private.

## What makes an app

Of each repository the tree of the default branch is fetched without its blobs, which takes about two seconds.

* Every tracked `appinfo/info.xml`, at the root or in a directory below it, that declares a `<nextcloud>` dependency is an app.
* Its id, name and version, the `min-version` and `max-version` of that dependency and whether it declares an `<external-app>`, which makes it an ExApp, are kept with the directory it is in.
* An `info.xml` below a directory named `test`, `tests`, `fixture`, `fixtures`, `example`, `examples` or `e2e`, or one whose name starts or ends with one of these joined by `-` or `_`, such as `test-fixtures` or `integration_tests`, makes no app, since it is a test or an example of the repository.

### Tags and releases

* Of a repository with an app, its newest `UNLISTED_TAGS` tags, newest first, and whether one of its newest `UNLISTED_RELEASES` releases carries a `.tar.gz` or `.tgz` asset are kept as well.
* Only a tag that names a version counts: `[v]<number>`, more numbers each after a dot, and a suffix after `-`, `+`, `.` or `~`, so `v1.2.0` and `2.0.0-rc.1` count and `theming-1.4.5`, `helm-chart-13.4.0` or `archive/spec` do not.
* The tags are ordered by their name without a leading `v`, as `sort -V` orders it, with an `alpha`, `beta` or `rc` version before its release, in any case and after a digit, a `-` or a `.`, as in `2.0.0-rc.1`, `35.0.2rc2` or `1.4.0.RC1`.

## `repos` in the file

`repos` holds every repository read, with or without an app, under `[<host>/]<owner>/<repo>` in lower case, with the times it was created and last pushed.

* A repository whose pushed time is unchanged is taken over from the previous file unread, unless it has an app and its entry no tags, or an app without the ExApp flag, as one written before these were kept, or it is a tool with an app and no tag, whose branches move on without a push to its default branch.
* A run reads at most `UNLISTED_MAX_READS` repositories: those `UNLISTED_INCLUDE` and `UNLISTED_TOOLS` name first, so a run that stops at the limit never leaves a tool to the next, then the most recently pushed, and leaves the rest to the next run.
* One that could not be read keeps its previous entry and is due again in the next run.
* The repositories of an owner whose listing failed are taken over, those of an owner that no longer exists are dropped.

## The members of organisations

* An owner only `UNLISTED_ORGS` adds is in `repos`, with all its repositories, once one of them has an app.
* Until then its repositories are kept in `unlisted-orgs.json` in the state directory, with the members of each organisation, and taken over from there as from `repos`.
* That file tells who is a member, so it is not published; the workflow keeps it encrypted (see [The members of organisations](Unlisted-workflow#the-members-of-organisations)).
* A warning about such an owner or one of its repositories does not name it.
* An organisation whose members could not be listed keeps those of the previous run.

## The code search

Without it, an app of an owner nothing names stays unknown until that owner is entered in `UNLISTED_INCLUDE`. With it, every run asks the code search of GitHub for the files `info.xml` in a directory `appinfo` that mention `nextcloud`, and scans the owners of their repositories as well.

* A hit only names an owner. Its repositories are listed and read as those of every other owner, so a fork, an archived repository or an app written for another server stays out.
* `found` in the file holds the owners the search has named, in this run or an earlier one.
* The search does not return every repository on every request, so an owner stays in `found` until it no longer exists.
* A query returns 1000 results at most, so the files are asked for in ranges of their size, each halved until it holds no more.
* Two requests are seven seconds apart, which keeps a run within the ten requests a minute the search allows; a search takes about two minutes.
* A search that fails is reported in a warning, and the owners found so far are scanned.
* Only GitHub is searched, since Forgejo and Gitea offer no code search in their API.

## `apps` in the file

* `apps` lists the apps of `repos` whose id is neither in the catalogue nor in a server release of `shipped.json`, nor named by `UNLISTED_EXCLUDE`, sorted by id.
* A repository that holds an app of the catalogue or of the server lists none of its apps, since its other apps are its test and helper apps.
* Each app comes with `exapp` and with `tool`, which is true for the apps of the repositories `UNLISTED_TOOLS` names.
* An app of such a repository without a tag comes with `branches`: for each branch `stable<major>` of a major a release of `shipped.json` still ships besides master, newest first, the branch, its head commit, and the version and the Nextcloud range its `info.xml` declares there, where the branch holds the app at the same path.
* Of several repositories with the same id, the one created first counts.

## Include, exclude, tools

* `UNLISTED_INCLUDE` and `UNLISTED_EXCLUDE` take owners and repositories as `owner`, `owner/repo`, `host/owner` or `host/owner/repo`, separated by spaces or line breaks; a first part with a dot is a host, without one the host is `github.com`.
* `UNLISTED_EXCLUDE` also takes app ids, as `id:<app-id>`, since a bare word is an owner.
* `UNLISTED_TOOLS` takes repositories only, in the same forms, and they are read as those `UNLISTED_INCLUDE` names.
* `UNLISTED_ORGS` takes organisations only, as `org` or `host/org`.
* An entry of another form, an app id in `UNLISTED_INCLUDE`, an owner or an app id in `UNLISTED_TOOLS` and a repository or an app id in `UNLISTED_ORGS` are left out, and the other entries are used.
  * Each one is reported with its variable and the forms it takes, on GitHub Actions as an error annotation and a line of the step summary.
  * For a directory of a repository, such as `owner/repo/<directory>`, the report names the repository to enter instead.
  * Once `unlisted.json` is written, the run exits with 1.
* [`gh-release-sampler`](Configuration#the-target-list-etcgh-statstargetsjson) leaves out the same entries of `UNLISTED_TOOLS`.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `UNLISTED_FILE` | `$GH_STATS_DIR/unlisted.json` | as `-f` |
| `APPSTORE_CACHE` | `$GH_STATS_DIR/apps.json` | the App Store catalogue |
| `APPSTORE_APPAPI_CACHE` | beside `APPSTORE_CACHE` | the AppAPI catalogue `appapi_apps.json` |
| `SHIPPED_CACHE` | beside `APPSTORE_CACHE` | `shipped.json`, optional |
| `UNLISTED_INCLUDE` | unset | owners and repositories to scan as well |
| `UNLISTED_EXCLUDE` | unset | owners, repositories and app ids to leave out |
| `UNLISTED_TOOLS` | unset | the repositories of templates and developer tools |
| `UNLISTED_ORGS` | unset | the organisations whose members are scanned as well |
| `UNLISTED_ORGS_CACHE` | `$GH_STATS_DIR/unlisted-orgs.json` | the members and their repositories that stay out of `unlisted.json` |
| `UNLISTED_MAX_READS` | `3000` | the repositories a run reads |
| `UNLISTED_JOBS` | `8` | the listings and reads that run at once |
| `UNLISTED_RELEASES` | `10` | the releases looked at for a tarball |
| `UNLISTED_TAGS` | `20` | the newest tags kept of a repository with an app |
