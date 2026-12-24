# Platform lists

> [!TIP]
> **TL;DR:** `gh-nc-platforms` adds the releases the App Store's `apps.json` leaves out to the catalogue, so every version of an app can be listed and measured. It reads them from the platform lists of the App Store API that `APPSTORE_API_URL` names, the App Store itself or a mirror of it, each only when it changed; `CONDITIONAL_REQUEST_CHECK` names how a change is told.

## What `apps.json` leaves out

* Of the releases of an app that declare the same Nextcloud range, the same PHP range and the same stability, `apps.json` lists only the highest version, the one a server can pick.
* The others are still in the App Store, but no tool that reads the catalogue finds them.
* A platform list, `platform/<version>/apps.json`, names every release that runs on one server version, in the form `apps.json` has.

## Running it

```sh
gh-nc-appstore-targets
gh-nc-platforms
APPSTORE_SOURCE=appdata APPSTORE_APPDATA_FILE=/var/lib/gh-stats/apps.json gh-nc-appstore-targets
```

* The first call fetches the catalogue, `gh-nc-platforms` adds the releases to `APPSTORE_CACHE`, and the last call derives the targets from the result without a request.
* Each added release carries `"platformOnly": true`; the rest of the file is what the App Store answered.
* Only releases of apps that `apps.json` lists are added.
* The [[Sampler workflow]] runs these three steps on every run.

## Which lists it reads

* Each list is `<APPSTORE_API_URL>/platform/<version>/apps.json`, one for the newest release of each Nextcloud major from 11 on.
* The App Store itself, `https://apps.nextcloud.com/api/v1`, holds them, and so does a mirror of it such as [ernolf/mirror](https://github.com/ernolf/mirror), which copies them from there.
* `CONDITIONAL_REQUEST_CHECK` names how a run tells a changed list from the one it read before: `header` (the default) or `manifest`.
* A list a run does not read keeps the releases it named before.

### `header`: If-None-Match

* Every list is asked for with `If-None-Match` and the ETag of its last answer. An unchanged list costs a `304` and no transfer; a changed one is read with its new ETag.
* The versions are the newest release of each major in `platforms.json` of the API, which learns of a new release late and of the development major not at all, and in `SHIPPED_FILE`, the server releases (see [[Shipped apps list]]).
* `apps.nextcloud.com` allows 10 requests for the lists in 10 minutes and blocks the address for an hour beyond that. A run therefore asks it for `PLATFORM_APPSTORE_READS` lists, in turn by the time of the run, `PLATFORM_RUN_INTERVAL` seconds apart; every list comes round once in `PLATFORM_RUN_INTERVAL × lists ÷ PLATFORM_APPSTORE_READS` seconds.
* A mirror is asked for every list on every run.
* This works with every App Store API, but on GitHub Pages it reads unchanged lists again: Pages answers with another ETag on each of its hosts.

### `manifest`: the manifest of the mirror

* A mirror on GitHub Pages cannot set its own headers, so [ernolf/mirror](https://github.com/ernolf/mirror) keeps a `manifest.json` above `appstore/api/v1` instead.
* `majors` in the manifest names for each Nextcloud major the version whose list the mirror holds, and `files` the sha256 of each file.
* A run reads only the lists whose sha256 in the manifest differs from that of the list it read before, so a run in which nothing changed reads no list.
* The sha256 also finds a list unchanged that the App Store answered with a new ETag.
* Without a manifest, as with `apps.nextcloud.com`, or when it cannot be read, the run warns, reads no list and keeps the releases the lists named before.

## What it keeps

`platforms.json` beside the catalogue:

```json
{
  "lists": {"32": {"version": "32.0.15", "etag": "\"2026-12-24 16:31:02.326416+00:00\""}},
  "releases": {"cookbook 0.11.11 false": ["31", "32"]}
}
```

* `lists` holds the list read for each major with the ETag of its answer, for `header`, or the sha256 of what was read, for `manifest`, so an unchanged list is not read again. A list kept with the other of the two, after a change of `CONDITIONAL_REQUEST_CHECK`, or in a `platforms.json` of an earlier form, is read once in full.
* `releases` holds the majors whose lists name each release, by app id, version and nightly flag.
* A list is not kept. The added releases live in the catalogue file and in `PLATFORMS_PREVIOUS`, the catalogue file as the run before left it, since a changed `apps.json` replaces the file.
* A release leaves the catalogue once the list of every major that named it was read again without it.
* A list that cannot be read, does not parse or names no release changes nothing; the next run asks for it again.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `APPSTORE_CACHE` | `/var/lib/gh-stats/apps.json` | the catalogue file, read and replaced |
| `PLATFORMS_FILE` | `platforms.json` beside `APPSTORE_CACHE` | what the lists named |
| `PLATFORMS_PREVIOUS` | `<APPSTORE_CACHE>.before` | the catalogue file as the run before left it |
| `APPSTORE_API_URL` | `https://apps.nextcloud.com/api/v1` | the App Store API or a mirror of it |
| `PLATFORM_URL` | `platform` beside `APPSTORE_URL` | the base URL of the lists, `<PLATFORM_URL>/<version>/apps.json` |
| `CONDITIONAL_REQUEST_CHECK` | `header` | `header` or `manifest`, see [Which lists it reads](#which-lists-it-reads); another value stops the run |
| `APPSTORE_PLATFORMS_URL` | `platforms.json` beside `APPSTORE_URL` | `header`: the server versions the App Store knows |
| `SHIPPED_FILE` | `shipped.json` beside `APPSTORE_CACHE` | `header`: the server releases |
| `PLATFORM_APPSTORE_READS` | `1` | `header`: the lists a run asks `apps.nextcloud.com` for |
| `PLATFORM_RUN_INTERVAL` | `1800` | `header`: the seconds between two runs, by which those lists take turns |
| `APPSTORE_MANIFEST_URL` | `manifest.json` above `appstore/api/v1` when `APPSTORE_API_URL` ends with it, else none | `manifest`: the manifest of the mirror |
