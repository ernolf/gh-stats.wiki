# Installation

> [!TIP]
> **TL;DR:** Every tool is a single bash script: put it on the `PATH` and make it executable. Install `gh`, `jq`, `sqlite3` and the other requirements, authenticate `gh`, then write the target list described in [[Configuration]].

Every tool is a single bash script with no build step. Installing one means putting it on the `PATH` and making it executable; there is nothing to compile and no package to register.

## Requirements

All tools assume a **Linux** host: they rely on GNU coreutils (`date -d`, `env -S`), and BSD or macOS `date` will not work without changes.

| Tool | Needs |
|---|---|
| `gh-release-sampler` | `bash`, [`gh`](#installing-gh) (authenticated, see below), `jq`, `sqlite3` |
| `gh-stats` | `bash`, `sqlite3`, `gawk` for `--plot` |
| `gh-stats-prune` | `bash`, `sqlite3` 3.27 or later for `-o` |
| `gh-stats-site-db` | `bash`, `jq`, `sqlite3` 3.33 or later |
| `gh-nc-appstore-targets` | `bash`, `jq`, `curl` for the `download` source, `sqlite3` for the `ebtb` source |
| `gh-nc-platforms` | `bash`, `curl`, `jq` |
| `gh-nc-appslist` | `bash`, `jq`, `gh-nc-appstore-targets` |
| `gh-nc-appsdiag` | `bash`, `git`, `curl`, `jq`, `gh`, `make`, `rsync`, plus what [ncmake](https://github.com/ernolf/ncmake) needs to build an app: a container runtime (podman or docker), or `composer` and `npm` on the `PATH` with `RUNTIME=bare` |
| `gh-nc-shipped` | `bash`, `curl`, `gzip`, `git`, `jq` |
| `gh-nc-unlisted` | `bash`, `curl`, `git`, `jq`, `gh` |
| `gh-nc-sources` | `bash`, `curl`, `git`, `jq` |
| `gh-stats-measure-lines` | `bash`, `jq` |
| `gh-stats-db` | `bash`, `gh`, `sqlite3`, `zstd` |
| `gh-stats-data-prune` | `bash` |
| `gh-stats-security` | `bash`, `age`, `jq`, `git`; for the stages also `gh` and `age-keygen` |
| `gh-stats-security-site` | `bash`, `gh` (authenticated), `jq`, `sqlite3`, `tar`, `flock`, `gh-stats-security`, a web server for the result |

On Debian or Ubuntu the packaged tools are one line:

```sh
apt-get install -y jq sqlite3 gawk curl git zstd age
```

## Installing `gh`

For a recent [`gh`](https://cli.github.com/) on a server, the ncmake Makefile can install it: fetch its bootstrap stub into any directory, run two targets, and delete the stub again.

```sh
curl -fLO https://raw.githubusercontent.com/ernolf/ncmake/main/bootstrap/GNUmakefile && make dev-init && make gh-install
```

## Getting the scripts

Each script can be fetched on its own from the repository. `main` always serves the newest revision, so the same command updates a script later:

```sh
R=https://raw.githubusercontent.com/ernolf/gh-stats/main/bin
for t in gh-release-sampler gh-stats; do sudo curl -fL "$R/$t" -o "/usr/local/bin/$t"; done
sudo chmod 0755 /usr/local/bin/gh-release-sampler /usr/local/bin/gh-stats
```

Add `gh-stats-prune`, `gh-stats-site-db`, `gh-nc-appstore-targets`, `gh-nc-platforms`, `gh-nc-appslist`, `gh-nc-appsdiag`, `gh-nc-shipped`, `gh-nc-unlisted`, `gh-nc-sources`, `gh-stats-measure-lines`, `gh-stats-db`, `gh-stats-data-prune`, `gh-stats-security` or `gh-stats-security-site` to the loop when you use them. Alternatively clone the repository and install from the tree:

```sh
git clone https://github.com/ernolf/gh-stats.git && cd gh-stats && sudo make install
```

`make install` copies every tool in `bin/` to `/usr/local/bin/` with mode 0755. The repository's Makefile is the [ncmake](https://github.com/ernolf/ncmake) bootstrap stub, which fetches ncmake from GitHub on its first call.

`etc/` in the repository holds a sample of both configuration files, [`targets.sample.json`](https://github.com/ernolf/gh-stats/blob/main/etc/targets.sample.json) and [`gh-stats.env.sample`](https://github.com/ernolf/gh-stats/blob/main/etc/gh-stats.env.sample). Both are described in [[Configuration]]. The Apache virtual host beside them is described in [[Private site copy]].

## Authenticating `gh`

The sampler reads releases and repository data through the GitHub API, so `gh` must be authenticated **as the user that runs the cron job**; for a root cron job, log in as root. Any credential `gh` accepts works. A minimal one that never expires:

Create a **classic** token at <https://github.com/settings/tokens> with **no scopes** and the expiration set to **No expiration**. A token without scopes can read all public data, and being authenticated at all raises the API budget from 60 to 5000 requests per hour. Fine-grained tokens work too, but they always expire.

```sh
echo "ghp_xxxxxxxx" | gh auth login --with-token
gh auth status
```

Instead of logging in, `GH_TOKEN=ghp_xxxxxxxx` can be set in the environment the job runs in; [[Scheduling]] shows where.

> [!NOTE]
> The budget of 5000 requests per hour belongs to the **account**, not to the token. Every token of that account, and every other tool or person using it, draws from the same budget as the sampler. [[Scheduling]] explains how much a run costs.

## Files and directories

| Path | Written by | Holds |
|---|---|---|
| `/etc/gh-stats/targets.json` | you | the hand-curated target list |
| `/etc/gh-stats/targets.d/*.json` | you, `gh-nc-appstore-targets` | further target lists, merged with the main one |
| `/etc/gh-stats/gh-stats.env` | you | optional site config for all tools |
| `/var/lib/gh-stats/downloads.sqlite` | `gh-release-sampler`, `gh-stats-prune` | the time series |
| `/var/lib/gh-stats/apps.json` | `gh-nc-appstore-targets`, `gh-nc-platforms` | the cached App Store catalogue, with its ETag beside it |
| `/var/lib/gh-stats/platforms.json`, `apps.json.before` | `gh-nc-platforms` | what the [[Platform lists]] named, and the catalogue as the run before left it |
| `${TMPDIR:-/tmp}/gh-stats-cache-<uid>/` | `gh-stats` | snapshots and cached results of `--table` and `--plot` |

The state directory is created on the first sampler run and must be writable by whoever runs the sampler. Every path can be moved; [[Configuration]] lists the variables.
