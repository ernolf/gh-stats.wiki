# Monitoring the App Store

> [!TIP]
> **TL;DR:** `gh-nc-appstore-targets` reads the Nextcloud App Store catalogue and writes every app whose releases are downloaded from GitHub, Forgejo or Gitea as a drop-in target list. Run it from cron once a night; the sampler then watches the whole store.

The Nextcloud App Store publishes its catalogue in two files with every app, its releases and the download URL of each: `apps.json`, and `appapi_apps.json` with the AppAPI apps (ExApps), which `apps.json` leaves out. Of the releases that share their Nextcloud range, PHP range and stability, `apps.json` lists only the highest; [`gh-nc-platforms`](Platform-lists) adds the others. `gh-nc-appstore-targets` reads both, picks every app whose releases are downloaded from a release on GitHub or on a Forgejo or Gitea host, and writes them as a [drop-in](Configuration#drop-in-files-etcgh-statstargetsdjson) the sampler merges with its own list. The download numbers of the whole store can then be watched without listing a single repository by hand, and the list follows the store as apps come and go.

The result goes to `/etc/gh-stats/targets.d/appstore.json`, written atomically. Your `targets.json` is never touched.

## What ends up in the list

* **Only apps that release on GitHub, Forgejo or Gitea.** The download counter is that of a release asset. Forgejo and Gitea, Codeberg among them, serve release assets under the path GitHub uses, `<host>/<owner>/<repo>/releases/download/<tag>/<file>`. Apps hosted elsewhere (GitLab, own servers) are skipped, and so are the few that link a file under `/raw/` or `/blob/` instead of attaching it to a release, because those files carry no counter. Whether a host really runs Forgejo or Gitea, the sampler finds out on its run.
* **Each app as an explicit `owner/repo`**, or `host/owner/repo` with the host in lower case for one on a Forgejo or Gitea host. That is precise and does not pull in an owner's unrelated repositories. The hosts resolve names without case and the catalogue links some repositories under several spellings; each becomes one entry, spelled as its newest release.
* **Whole owners where that is the better fit.** `nextcloud-releases` publishes so many apps that a single bare owner is shorter and is what you want anyway, so it is emitted whole by default (`APPSTORE_WHOLE_OWNERS`). Every other owner, including `nextcloud` with its own apps, stays a list of pairs, which keeps the organisation's many non-app repositories out.
* **Only active apps.** An `owner/repo` is kept only if its newest release in the catalogue is from `APPSTORE_SINCE_YEAR` or later, by default **last year**, so the window moves forward with the calendar. Whole owners are not subject to this cutoff; the sampler expands them itself.
* **The repository an app is developed in.** Where [`gh-nc-sources`](Release-sources#finding-the-development-repository) confirmed the repository an app is developed in, that repository is a pair as well, so the sampler records its stars. It is read from `SOURCES_CACHE`, and only on a host the release assets come from, since the sampler asks no other.

The whole owners come first, then the pairs, sorted so that an owner's repositories stay together and the list reads alphabetically. Depending on the cutoff year this is a few hundred repositories, which matters for the [API budget](Scheduling#the-api-budget).

## Where `apps.json` comes from

The evaluation is the same for everyone; only the way the catalogue is obtained differs. `APPSTORE_SOURCE` picks one of three, and only the first one touches the network:

| `APPSTORE_SOURCE` | How the catalogue is obtained | Needs |
|---|---|---|
| `download` (default) | Fetches `apps.json` and `appapi_apps.json` beside it from `APPSTORE_API_URL`, the App Store API `https://apps.nextcloud.com/api/v1` or a mirror of it, and caches each, following the redirects of the App Store's load balancer to another of its hosts. The next fetch sends `If-None-Match`, so an unchanged file costs a `304` and no transfer. With them comes `categories.json`, the names of the App Store categories, which only the [site](Web-interface) reads; when it cannot be fetched and has no cache, the targets are written all the same. | network access |
| `appdata` | Reads a Nextcloud instance's own copy under `<datadir>/appdata_<instanceid>/appstore/apps.json`, and the `appapi_apps.json` beside it, which only the AppAPI app writes. | a local Nextcloud |
| `ebtb` | Reads the copy kept by the [ebtb](https://github.com/ernolf/ebtb#nc-apps) `nc-apps` tool, found through its `apps.db` because the file name changes on every refresh. It keeps no `appapi_apps.json`, so no ExApp becomes a target. | `nc-apps` in use |

> [!CAUTION]
> The App Store's `apps.json` endpoint is **strictly rate-limited**. Fetching it too often earns your IP address a ban of one hour (a Fail2Ban jail on the App Store's side). With `download`, fetch it a few times a day at most and let the ETag cache do its work. `gh-nc-appstore-targets` already treats a rate-limit reply or any other error as "keep the cached copy" and tries again on its next run. If you run a Nextcloud instance or `nc-apps` anyway, prefer `appdata` or `ebtb`: their copy is kept current for you, and they add no requests of their own.

For `appdata`, either set `APPSTORE_APPDATA_FILE` to the file, or set `APPSTORE_OCC` to a working `occ` call such as `sudo -u www-data php /var/www/nextcloud/occ`, and the path is derived from the instance's `datadir` and `instanceid`.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `APPSTORE_SOURCE` | `download` | `download`, `appdata` or `ebtb` |
| `APPSTORE_TARGETS_FILE` | `/etc/gh-stats/targets.d/appstore.json` | where the list is written |
| `APPSTORE_WHOLE_OWNERS` | `nextcloud-releases` | owners emitted whole instead of as pairs, separated by spaces or commas |
| `APPSTORE_SINCE_YEAR` | last year | drop an `owner/repo` whose newest release is older than this year |
| `APPSTORE_API_URL` | `https://apps.nextcloud.com/api/v1` | `download`: the App Store API or a mirror of it |
| `APPSTORE_URL` | `apps.json` under `APPSTORE_API_URL` | `download`: the catalogue URL |
| `APPSTORE_CACHE` | `/var/lib/gh-stats/apps.json` | `download`: the cached catalogue, with its ETag beside it as `.etag` |
| `APPSTORE_APPAPI_URL` | `appapi_apps.json` beside `APPSTORE_URL` | `download`: the URL of the ExApps |
| `APPSTORE_APPAPI_CACHE` | `appapi_apps.json` in the directory of `APPSTORE_CACHE` | `download`: the cached ExApps, with their ETag beside it as `.etag` |
| `APPSTORE_CATEGORIES_URL` | `categories.json` beside `APPSTORE_URL` | `download`: the URL of the category names |
| `APPSTORE_CATEGORIES_CACHE` | `categories.json` in the directory of `APPSTORE_CACHE` | `download`: the cached category names, with their ETag beside them as `.etag` |
| `APPSTORE_INCLUDE_ENTERPRISE` | `true` | `download`: include enterprise-only apps (`?include_enterprise=true`), in both files |
| `SOURCES_CACHE` | `sources.json` in the directory of `APPSTORE_CACHE` | the development repositories [`gh-nc-sources`](Release-sources#finding-the-development-repository) confirmed, when the file exists |
| `APPSTORE_APPDATA_FILE` | empty | `appdata`: the path of `apps.json` |
| `APPSTORE_OCC` | empty | `appdata`: an `occ` command to derive the path from, when the file is not set |
| `APPSTORE_EBTB_DB` | empty | `ebtb`: the path of the `nc-apps` `apps.db` |

They belong in [`gh-stats.env`](Configuration#the-site-config-etcgh-statsgh-statsenv) with the rest.

## Running it

```sh
R=https://raw.githubusercontent.com/ernolf/gh-stats/main/bin
sudo curl -fL "$R/gh-nc-appstore-targets" -o /usr/local/bin/gh-nc-appstore-targets && sudo chmod 0755 /usr/local/bin/gh-nc-appstore-targets
```

Run it on a schedule of its own, at a minute that does not collide with the sampler. The catalogue changes slowly, so once or a few times a day is enough. The run itself is a local `jq` pass; the only real cost is the fetch with the `download` source. A drop-in `/etc/cron.d/gh-stats-appstore`:

```cron
PATH=/usr/local/bin:/usr/bin:/bin

# rebuild the App Store target list every night at 04:10
10 4 * * * root /usr/local/bin/gh-nc-appstore-targets >/dev/null 2>&1
```

It reports on stderr how many targets it wrote and from which source.

> [!IMPORTANT]
> The whole store adds a few hundred repositories to every sampler run. Measure a run afterwards (see [[Scheduling]]) and check the interval against the [API budget](Scheduling#the-api-budget): at a little over two requests per repository, the store alone takes a large part of the hourly budget at a half-hourly interval.
