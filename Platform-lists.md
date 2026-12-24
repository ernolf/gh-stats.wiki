# Platform lists

> [!TIP]
> **TL;DR:** `gh-nc-platforms` adds the releases the App Store's `apps.json` leaves out to the catalogue, so every version of an app can be listed and measured. It reads them from the platform lists of the mirror of the App Store API that `APPSTORE_API_URL` names, each only when the mirror's manifest says it changed.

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

* The lists come from a mirror of the App Store API, such as [ernolf/mirror](https://github.com/ernolf/mirror), whose `manifest.json` lies above `appstore/api/v1`.
* `majors` in the manifest names for each Nextcloud major the version whose list the mirror holds, and `files` the sha256 of each file.
* Each list is `<APPSTORE_API_URL>/platform/<version>/apps.json`. A run reads only the lists whose sha256 in the manifest differs from that of the list it read before, so a run in which nothing changed reads no list.
* The sha256 decides, not the ETag: GitHub Pages answers with another ETag on each of its hosts, so a conditional request would read unchanged lists again.
* Without a manifest, as with `apps.nextcloud.com`, or when it cannot be read, the run warns, reads no list and keeps the releases the lists named before.

## What it keeps

`platforms.json` beside the catalogue:

```json
{
  "lists": {"32": {"version": "32.0.15", "sha256": "cb137e0b5a3937c6434c1d63e37700e8c1f8147aaef1f87512d682cad3d6f32e"}},
  "releases": {"cookbook 0.11.11 false": ["31", "32"]}
}
```

* `lists` holds the list read for each major with the sha256 of what was read, so an unchanged list is not read again; a `platforms.json` of an earlier form makes the next run read every list once.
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
| `APPSTORE_API_URL` | `https://apps.nextcloud.com/api/v1` | the mirror of the App Store API; the App Store itself has no manifest, so no list is read |
| `PLATFORM_URL` | `platform` beside `APPSTORE_URL` | the base URL of the lists, `<PLATFORM_URL>/<version>/apps.json` |
| `APPSTORE_MANIFEST_URL` | `manifest.json` above `appstore/api/v1` when `APPSTORE_API_URL` ends with it, else none | the manifest of the mirror |
