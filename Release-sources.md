# Release sources

> [!TIP]
> **TL;DR:** `gh-nc-sources` finds the repository and the tag of every App Store release that is no release asset and writes them to `sources.json` beside `APPSTORE_CACHE`. `gh-nc-appslist` and `gh-nc-appsdiag` read it from there. It also finds the repository an app is developed in when a release of it is downloaded from another one, which the list, the sampler and the site read from the same file, and the forge of every host besides GitHub, by which the site links the source tree a run measured.

## Running it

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
                          "download": "https://...", "tag": "2026.10.0"}]}],
  "developed": [{"id": "mail", "host": "github.com", "repo": "nextcloud/mail",
                 "tag": "v5.13.2", "checked": "2026-11-01T00:20:00Z",
                 "download": "https://github.com/nextcloud-releases/mail/...",
                 "candidates": ["github.com/nextcloud/mail"]}],
  "forges": {"git.example.org": "gitlab", "codeberg.org": "gitea"}
}
```

* `apps` holds the releases that are no release asset.
* `developed` holds the [development repositories](#finding-the-development-repository).
* `forges` holds the [forge of each host](#finding-the-forge).

## Which releases count

* A release counts when it is stable, no nightly and a version of numbers only, and its download is no release asset: neither one on GitHub nor one under `/releases/download/` of another host.
* An app counts when the newest of these releases is from `APPSTORE_SINCE_YEAR` or later, the cutoff `gh-nc-appslist` applies.

## Finding the repository

The repository is the first of these candidates that answers as a git repository:

1. the download URL of the newest release:
   * the project of a GitLab package or release URL, read from the API of its host;
   * the path in front of `/-/`, such as a release, a job artefact or an archive;
   * the first two elements of a path on GitHub, also of `raw.githubusercontent.com`;
   * the path in front of `/archive/`;
2. the issue tracker of the app;
3. the website of the app.

Of the issue tracker and the website:

* the host is read without `www.`;
* a path on GitHub by its first two elements;
* any other path in front of `/-/` or of `/issues`, `/pulls`, `/merge_requests`, `/tree`, `/src`, `/blob`, `/raw`, `/wiki`, `/releases` or `/archive`, and without `.git`;
* it takes two elements at least, and groups in groups are kept.

## Finding the tag

The tag of a version is the first of these that the repository has:

1. the tag the download URL names, as in `/packages/generic/<package>/<tag>/<file>` and `/-/releases/<tag>/downloads/<file>`;
2. `v<version>`;
3. `<version>`.

* Several versions can name the same tag, when the App Store lists one tarball under several versions.
* `host` and `repo` are null for an app that no candidate resolved, `tag` for a version without a tag.

## Finding the development repository

Some apps publish their releases in a repository of their own, as `nextcloud-releases/<app>` does for `nextcloud/<app>`.

* **Before:** the repository of the releases stood alone, without a link to the repository the app is developed in and without its stars.
* **Now:** `gh-nc-sources` finds that repository itself, so no list of release owners is kept.

How it is found:

* An app counts when its stable releases are release assets, the newest of them from `APPSTORE_SINCE_YEAR` or later, and its issue tracker or its website names a repository other than one a release from `APPSTORE_SINCE_YEAR` or later is downloaded from.
* So an app that releases from its development repository again counts as well, as long as such a release lies in the repository it left.
* The candidates are read as [above](#finding-the-repository), the issue tracker first.
* A candidate is confirmed when a listed release, newest first, names a tag that the candidate and the repository of that download both have at the same object, the commit of an annotated tag.
* The first confirmed candidate is the development repository, with the tag that confirmed it.
* A release from the candidate itself under an older name, which its host redirects, confirms nothing.
* A renamed candidate is entered under its current name, once that has the tag at the same object.
* `host`, `repo` and `tag` are null for an app no candidate confirmed.

What reads it:

* [`gh-nc-appslist`](Batch-runs#release-repositories) lists the app under it, and `gh-nc-appsdiag` then finds the tag of a version in the download from the release repository.
* [`gh-nc-appstore-targets`](Monitoring-the-App-Store) makes each confirmed repository a target of the sampler.
* [`gh-stats-site-db`](Site-build) puts it into the project of its app, so the [start page](Start-page#projects) links it and counts its stars.

## Finding the forge

The path of the source tree at a tag differs between forges: `/tree/<tag>` on GitHub, `/src/tag/<tag>` on Forgejo and Gitea, `/-/tree/<tag>` on GitLab, `/src/<tag>` on Bitbucket.

* **Before:** the title of a run linked the release of its tag, the one path the site could build for every host.
* **Now:** the site links the tree at the tag, by the forge of the host.

How it is found, for every host besides GitHub that an entry under `apps` or `developed` names:

| Forge | The host answers |
|---|---|
| `gitea` | `/api/v1/version` with a version: Forgejo and Gitea |
| `gitlab` | `/api/v4/projects/<repo>` with the project of the entry |
| `bitbucket` | for `bitbucket.org`, `api.bitbucket.org/2.0/repositories/<repo>` with the repository |

* A host that answers as none of them keeps its forge of the previous file, and is left out without one.
* [`gh-stats-site-db`](Site-build) adds `github.com` and, as `gitea`, the other hosts of the projects and of the unlisted apps, which are found only on Forgejo and Gitea.

## Taking over the previous file

* A resolved app is taken over from the previous file while its versions and downloads are unchanged and it was checked less than `SOURCES_RECHECK_DAYS` days ago.
* Every other app is resolved again.
* One that resolved before with the same releases and does not now keeps its previous entry, so a host that does not answer for a while loses no app.
* A development repository is taken over while the newest download of its app and its candidates are unchanged and it was checked less than `SOURCES_RECHECK_DAYS` days ago, confirmed or not.
* One that was confirmed before with the same download and is not now keeps its previous entry.
* A run confirms for `SOURCES_CONFIRM_SECONDS` seconds; the apps it does not reach keep the entry they had and wait for the next run.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `SOURCES_FILE` | `sources.json` beside `APPSTORE_CACHE` | as `-f` |
| `APPSTORE_CACHE` | `$GH_STATS_DIR/apps.json` | the App Store catalogue |
| `APPSTORE_SINCE_YEAR` | last year | the year the newest release is from at least |
| `SOURCES_RECHECK_DAYS` | `7` | the days a resolved app or a development repository is taken over |
| `SOURCES_CONFIRM_SECONDS` | `300` | the seconds a run spends on confirming development repositories |
