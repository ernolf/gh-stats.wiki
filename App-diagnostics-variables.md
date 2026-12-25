# App diagnostics variables

> [!TIP]
> **TL;DR:** every variable of `gh-nc-appsdiag` and `gh-nc-appslist`, with its default. Like all others, they can be set in [`gh-stats.env`](Configuration#the-site-config-etcgh-statsgh-statsenv).

## Directories

| Variable | Default | Meaning |
|---|---|---|
| `NC_APPSDIAG_DIR` | `~/Projekte/appstorestats` | base directory |
| `NC_APPSDIAG_CHECKOUTS` | `<base>/checkouts` | where apps are cloned |
| `NC_APPSDIAG_LOGS` | `<base>/logs` | where results are written |

## Targets

| Variable | Default | Meaning |
|---|---|---|
| `NC_APPSDIAG_TARGETS` | `help consistency-audit reuse changelog-lint lint-agents lint-containerfiles lint-markdown lint-php-syntax lint-shell lint-version lint-vue-imports lint-web lint-yaml l10n-lint build deps-audit build-audit bundle-report build-verify php-compat install-test dist` | offered targets, in order; `l10n-lint` is skipped without `.tx/config` |
| `NC_APPSDIAG_CLEAN_TARGETS` | `clean dist-clean` | targets offered after the release comparison |
| `NC_APPSDIAG_TARGETS_ASK` | `help` | targets that need an explicit yes |
| `NC_APPSDIAG_SERVER_TARGETS` | `reuse lint-agents lint-markdown lint-shell lint-yaml` | the targets of a run of the [server repository](App-diagnostics#the-server-repository), in place of `NC_APPSDIAG_TARGETS` |
| `NC_APPSDIAG_JSON` | `consistency-audit build-audit bundle-report reuse changelog-lint lint-agents lint-containerfiles lint-markdown lint-php-syntax lint-shell lint-version lint-vue-imports lint-web lint-yaml l10n-lint deps-audit build-verify php-compat install-test install-test-tarball integrity-check` | targets whose `--json` result is kept; `install-test-tarball` and `integrity-check` run in the [release comparison](Release-comparison) only |
| `NC_APPSDIAG_JSON_RERUN` | `reuse` | of those, the targets that run a second time with `ARGS=--json` for it; `reuse` only after a run that linted |

## Security targets

| Variable | Default | Meaning |
|---|---|---|
| `NC_APPSDIAG_SECURITY_TARGETS` | `secrets-audit lint-actions lint-actions-security php-audit runtime-audit deps-audit` | the [security targets](Security-findings#the-security-targets) |
| `NC_APPSDIAG_SERVER_SECURITY_TARGETS` | `lint-actions` | the security targets of a run of the [server repository](App-diagnostics#the-server-repository) |
| `NC_APPSDIAG_AGE_RECIPIENT` | none | the age recipient their results are encrypted to; without one they do not run |
| `NC_APPSDIAG_SECURITY_PAD` | `65536` | the plain text is padded to a multiple of this many bytes |
| `NC_APPSDIAG_PRIOR` | none | the results of earlier runs, laid out like the logs, such as `apps/` of the branch `data`; a run of `master` carries the [history scan](Security-findings#the-history-scan) of its newest earlier run on from there |
| `AGE_BIN` | `/usr/bin/age` | the age binary |

## Run behaviour

| Variable | Default | Meaning |
|---|---|---|
| `NC_APPSDIAG_AUTO` | `0` | `1` answers every question with its default |
| `NC_APPSDIAG_SERVER` | none | the server release, as `-s` |
| `NC_APPSDIAG_BRANCH` | none | the branch, as `-b` |
| `SHIPPED_BIN` | `gh-nc-shipped` beside `gh-nc-appsdiag` | unpacks an app from a server release archive |
| `SERVER_REPO` | `nextcloud/server` | the server repository; for `master`, an app of its tree is checked out at the commit the daily archive names; its `resources/codesigning/root.crt` is the root of the [signature check](Release-comparison#signature) |
| `SERVER_BUILD_CANDIDATES` | `50` | for `master`, how many commits of an app with a repository of its own, newest first, are held against the archive |
| `NC_APPSDIAG_STUB_URL` | the ncmake bootstrap stub on `main` | the stub that goes in as `GNUmakefile` |
| `NC_APPSDIAG_TARBALL_MAX_BYTES` | `209715200` | the largest tarball of a release without a tag that is downloaded |
| `RETRY_MAX` | `30` | how many tries a download gets; ncmake reads it as well |
| `RETRY_MAX_TIME` | `600` | the seconds after which no further try of a download starts; ncmake reads it as well |
| `NC_APPSDIAG_NCMAKE_REPO` | `https://github.com/ernolf/ncmake.git` | the repository whose main the run is compared with |
| `TAG_MENU_MAX` | `12` | how many tags the menu offers |
| `RUNTIME` | podman, else docker | the container runtime ncmake uses |

## Catalogue

| Variable | Default | Meaning |
|---|---|---|
| `APPSTORE_SOURCE` | `download` | where the catalogue comes from: `download`, `appdata` or `ebtb` |
| `APPSTORE_CACHE` | `/var/lib/gh-stats/apps.json` | the catalogue of the `download` source |
| `APPSTORE_APPDATA_FILE` | none | the catalogue of the `appdata` source |
| `APPSTORE_EBTB_DB` | none | the `nc-apps` database of the `ebtb` source |
| `SOURCES_CACHE` | `sources.json` beside `APPSTORE_CACHE` | `gh-nc-appslist` and `gh-nc-appsdiag`: the repositories and tags of the releases that are no release asset, and the repositories the apps are developed in, from [`gh-nc-sources`](Release-sources) |

## `gh-nc-appslist`

| Variable | Default | Meaning |
|---|---|---|
| `APPLIST_FILE` | `<base>/apps-all.txt` | the list file |
| `APPLIST_LINES` | `0` | as `-L` |
