# Platform lists

> [!TIP]
> **TL;DR:** `gh-nc-platforms` adds the releases the App Store's `apps.json` leaves out to the catalogue, so every version of an app can be listed and measured. It reads them from the platform lists of the App Store, those of the end-of-life server versions from a mirror.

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

| Lists | From | Per run |
|---|---|---|
| the last release of each end-of-life major | the mirror `PLATFORM_MIRROR` | each one, with a conditional request |
| the newest release of each later major in `shipped.json`, and master | the App Store | `PLATFORM_APPSTORE_READS` of them, in turn |

* The end-of-life versions are those `LATEST_EOL` names in [`modules/nc/versions`](https://github.com/ernolf/ebtb/blob/main/modules/nc/versions) of ebtb, whose `tools/update_appstore_platforms` keeps such a mirror.
* Without `PLATFORM_MIRROR` these lists take their turn at the App Store as well.
* Without a [`shipped.json`](Shipped-apps-list) only the end-of-life lists are read.

> [!CAUTION]
> The App Store allows 10 requests for platform lists in 10 minutes and bans the address for an hour beyond them. Leave `PLATFORM_APPSTORE_READS` at `1` unless the runs are hours apart.

## What it keeps

`platforms.json` beside the catalogue:

```json
{
  "eol": ["11.0.8", "32.0.15"],
  "lists": {"32": {"version": "32.0.15", "source": "mirror", "etag": "\"6af7640e-1221956\""}},
  "releases": {"cookbook 0.11.11 false": ["31", "32"]}
}
```

* `lists` holds the list read for each major with the ETag of its answer, so an unchanged list is not read again.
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
| `SHIPPED_FILE` | `shipped.json` beside `APPSTORE_CACHE` | the server releases, for the lists of the App Store |
| `PLATFORM_URL` | `platform` beside `APPSTORE_URL` | the base URL of the lists of the App Store |
| `PLATFORM_MIRROR` | empty | the base URL of the mirror, `<PLATFORM_MIRROR>/<version>/apps.json` |
| `PLATFORM_VERSIONS_URL` | `modules/nc/versions` of ebtb | the file whose `LATEST_EOL` names the versions the mirror holds |
| `PLATFORM_APPSTORE_READS` | `1` | the lists a run asks the App Store for |
| `PLATFORM_RUN_INTERVAL` | `1800` | the seconds between two runs, by which those lists take turns |
