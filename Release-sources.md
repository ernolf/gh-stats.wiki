# Release sources

> [!TIP]
> **TL;DR:** `gh-nc-sources` finds the repository and the tag of every App Store release that is no release asset and writes them to `sources.json` beside `APPSTORE_CACHE`. `gh-nc-appslist` and `gh-nc-appsdiag` read it from there.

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
                          "download": "https://...", "tag": "2026.10.0"}]}]
}
```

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

## Taking over the previous file

* A resolved app is taken over from the previous file while its versions and downloads are unchanged and it was checked less than `SOURCES_RECHECK_DAYS` days ago.
* Every other app is resolved again.
* One that resolved before with the same releases and does not now keeps its previous entry, so a host that does not answer for a while loses no app.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `SOURCES_FILE` | `sources.json` beside `APPSTORE_CACHE` | as `-f` |
| `APPSTORE_CACHE` | `$GH_STATS_DIR/apps.json` | the App Store catalogue |
| `APPSTORE_SINCE_YEAR` | last year | the year the newest release is from at least |
| `SOURCES_RECHECK_DAYS` | `7` | the days a resolved app is taken over |
