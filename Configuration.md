# Configuration

> [!TIP]
> **TL;DR:** The sampler needs only `/etc/gh-stats/targets.json`, the owners and repositories to watch. Drop-ins in `/etc/gh-stats/targets.d/` add to it. Every default can be changed in `/etc/gh-stats/gh-stats.env` or in the environment.

The sampler needs one thing: a list of what to watch. Everything else has a built-in default, and any default can be changed in one site config file or in the environment.

## The target list: `/etc/gh-stats/targets.json`

```json
{
  "targets": [
    "ernolf",
    "nextcloud-releases/server",
    "nextcloud-releases/desktop"
  ]
}
```

Only the `targets` array is read; any other key is ignored, so keys like `_doc` can carry notes, as in [`targets.sample.json`](https://github.com/ernolf/gh-stats/blob/main/etc/targets.sample.json). Each entry is one of three forms, and all can be mixed freely:

* **A bare owner**, a user or an organisation, such as `"ernolf"` or `"nextcloud-releases"`. The sampler expands it on every run to all of that owner's non-archived repositories (`gh repo list <owner> --no-archived`), so new repositories are picked up without touching the list.
* **An explicit `"owner/repo"`**, such as `"nextcloud-releases/desktop"`. It is used as it is.
* **A `"host/owner/repo"`** names a repository on a Forgejo or Gitea host, such as `"codeberg.org/owner/repo"`. The sampler reads it through the API of that host, `https://<host>/api/v1`, in the same way as one on GitHub. A host that does not answer its version as Forgejo and Gitea do is reported as `hosts without a Forgejo or Gitea API, their repositories are not sampled:` and left out, and the run goes on. Where the host counts the downloads of the source archives of a release, as Forgejo does, they are sampled beside its release assets, see [`asset`](Data-model#asset). A bare owner is listed whole on GitHub only.

Each part is made of letters, digits, `_`, `.` and `-`. A target of another form, such as a directory of a repository (`owner/repo/<directory>`) or an owner on another host, is left out before the API is asked, and the other targets are sampled:

* The report names the file or the variable it comes from and the forms it takes, on GitHub Actions as an error annotation and a line of the step summary. For a directory, it names the repository to enter instead.
* Once the run has committed what it sampled, it exits with 1.

There is deliberately no include or exclude filter at this level. The sampler collects, and [`gh-stats`](Querying) filters at query time.

> [!TIP]
> **Collect broadly.** The target list decides what gets collected, not what you look at later. Anything sampled can be narrowed down or left out in a query; anything never sampled is gone, because GitHub only exposes the counter as it is now. Listing a whole owner instead of a handful of its repositories costs a few more API requests per run and, because only changes are stored, next to nothing on disk. Mind the API budget, though: [[Scheduling]] shows how to estimate it.

### Drop-in files: `/etc/gh-stats/targets.d/*.json`

Besides the main file, the sampler reads every `*.json` in `/etc/gh-stats/targets.d/`. A drop-in has the same `{"targets": [...]}` shape. Its entries are appended to the main list and the whole list is de-duplicated without regard to case, as the hosts resolve names, first occurrence wins. A repository the database already holds is sampled under the spelling it was sampled first, whatever the list spells, so its series goes on.

This keeps a generated list apart from the hand-curated one: [`gh-nc-appstore-targets`](Monitoring-the-App-Store) writes `targets.d/appstore.json`, and `targets.json` stays yours.

### `SAMPLER_TARGETS` and `UNLISTED_TOOLS`

The sampler also samples the targets of the variables `SAMPLER_TARGETS` and `UNLISTED_TOOLS`, separated by spaces or line breaks, from the environment or from [`gh-stats.env`](#the-site-config-etcgh-statsgh-statsenv). They are merged and de-duplicated with the files.

* `SAMPLER_TARGETS` takes the same forms as `targets.json`.
* `UNLISTED_TOOLS` names the repositories of the templates and developer tools, as [`gh-nc-unlisted`](Unlisted-apps-list#include-exclude-tools) reads it, so the downloads of their releases are sampled as well. It takes repositories only; both tools leave out the same entries of it.

All sources are optional. The sampler stops with an error only when together they yield no target at all.

Overlap is harmless. If an owner is listed whole and some of its repositories also appear as explicit pairs, for instance from the App Store drop-in, the sampler expands the owner first and then de-duplicates, so each repository is sampled once per run.

## The site config: `/etc/gh-stats/gh-stats.env`

A variable exported in a shell lasts for that session, and cron starts every job from a bare environment. For settings that should stick, every tool sources the optional file `/etc/gh-stats/gh-stats.env` on startup. Without the file nothing changes and the built-in defaults apply.

The file is a plain shell fragment: one `KEY=value` per line, `#` starts a comment. The repository ships [`gh-stats.env.sample`](https://github.com/ernolf/gh-stats/blob/main/etc/gh-stats.env.sample) with every variable commented out at its default; copy it and uncomment what you change.

The order of precedence is

**built-in default < `gh-stats.env` < environment**

so a value set in the cron drop-in, exported in the shell or put in front of a single call still beats the file. That makes it easy to override a pinned value for one run:

```sh
GH_STATS_CACHE_TTL=60 gh-stats --plot 2d --repo=twofactor_oath
```

To keep the file somewhere else, point `GH_STATS_ENV` at it.

## Variables

### Sampler and query tool

| Variable | Default | Used by | Meaning |
|---|---|---|---|
| `GH_STATS_CONFIG` | `/etc/gh-stats/targets.json` | sampler | the main target list |
| `GH_STATS_TARGETS_DIR` | `/etc/gh-stats/targets.d` | sampler | the drop-in directory |
| `SAMPLER_TARGETS` | unset | sampler | further targets, see [`SAMPLER_TARGETS` and `UNLISTED_TOOLS`](#sampler_targets-and-unlisted_tools) |
| `UNLISTED_TOOLS` | unset | sampler, `gh-nc-unlisted` | the repositories of the templates and developer tools, see [`SAMPLER_TARGETS` and `UNLISTED_TOOLS`](#sampler_targets-and-unlisted_tools) |
| `GH_STATS_DIR` | `/var/lib/gh-stats` | sampler, `gh-stats-prune` | state directory; the sampler creates it if missing |
| `GH_STATS_DB` | `${GH_STATS_DIR}/downloads.sqlite` in the sampler and `gh-stats-prune`, `/var/lib/gh-stats/downloads.sqlite` in `gh-stats` | sampler, `gh-stats`, `gh-stats-prune` | the database |
| `GH_BIN` | `/usr/bin/gh` | sampler, `gh-nc-appsdiag` | the `gh` binary |
| `SQLITE_BIN` | `/usr/bin/sqlite3` | sampler, `gh-stats`, `gh-stats-prune`, `gh-nc-appstore-targets`, `gh-nc-appslist` | the `sqlite3` binary |
| `GH_STATS_RETRY_DELAYS` | `2 5 10` | sampler | pauses in seconds before each repetition of a request that got a server error, no answer or a 401 of GitHub; one repetition per pause |
| `GH_STATS_RETRY_GIVE_UP` | `5` | sampler | after this many requests failed through all their repetitions, the run repeats no further request |
| `SAMPLER_PROGRESS` | `60` under GitHub Actions, `0` otherwise | sampler | seconds between the progress lines of a run, `0` for none; see [[Sampler workflow]] |
| `GH_STATS_CACHE_TTL` | `900` | `gh-stats` | lifetime of a cached `--table` or `--plot` result, in seconds |
| `GH_STATS_PLOT_HEIGHT` | `16` | `gh-stats` | chart height in rows |
| `GH_STATS_PRUNE_HOURLY_DAYS` | `35` | `gh-stats-prune` | days that keep one value per hour, see [[Thinning the database]] |
| `GH_STATS_PRUNE_DAILY_DAYS` | `0` | `gh-stats-prune` | age in days beyond which one value per week stays; `0` keeps one per day without end |

> [!NOTE]
> `gh-stats` does not derive the database path from `GH_STATS_DIR`. When you move the state directory, set `GH_STATS_DB` as well, best in `gh-stats.env`, so the sampler and the query tool keep reading the same file.

### App Store and app diagnostics

The `APPSTORE_*` variables of `gh-nc-appstore-targets` are listed in [[Monitoring the App Store]]; the `NC_APPSDIAG_*`, `APPLIST_*` and `SOURCES_*` variables of `gh-nc-appsdiag`, `gh-nc-appslist` and `gh-nc-sources` in [[App diagnostics]]. They all belong in the same `gh-stats.env`.
