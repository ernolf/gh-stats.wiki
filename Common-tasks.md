# Common tasks

> [!TIP]
> **TL;DR:** one heading per task, each with its command and the page that explains it. Terms are explained in the [[Glossary]].
>
> `-R <owner>/gh-stats` names the repository; in a clone of it, `gh` takes it from the remote and `-R` can be left out.

## Setting up

### Install the packaged requirements

On Debian or Ubuntu. See [[Installation]].

```sh
apt-get install -y jq sqlite3 gawk curl git zstd age
```

### Install `gh`

Through the ncmake Makefile. See [Installation](Installation#installing-gh).

```sh
curl -fLO https://raw.githubusercontent.com/ernolf/ncmake/main/bootstrap/GNUmakefile && make dev-init && make gh-install
```

### Install the sampler and the query tool

See [Installation](Installation#getting-the-scripts).

```sh
R=https://raw.githubusercontent.com/ernolf/gh-stats/main/bin
for t in gh-release-sampler gh-stats; do sudo curl -fL "$R/$t" -o "/usr/local/bin/$t"; done
sudo chmod 0755 /usr/local/bin/gh-release-sampler /usr/local/bin/gh-stats
```

### Install every tool from a clone

See [Installation](Installation#getting-the-scripts).

```sh
git clone https://github.com/ernolf/gh-stats.git && cd gh-stats && sudo make install
```

### Authenticate `gh`

With a classic token without scopes. See [Installation](Installation#authenticating-gh).

```sh
echo "ghp_xxxxxxxx" | gh auth login --with-token
gh auth status
```

### Write the target list

`/etc/gh-stats/targets.json`, owners and repositories to watch. See [[Configuration]].

```json
{
  "targets": [
    "ernolf",
    "nextcloud-releases/server",
    "nextcloud-releases/desktop"
  ]
}
```

## Sampling

### Run the sampler from cron

A drop-in such as `/etc/cron.d/gh-stats`. See [[Scheduling]].

```cron
PATH=/usr/local/bin:/usr/bin:/bin
# GH_TOKEN=ghp_xxxxxxxx   # only if gh is not logged in for this user

# every 30 minutes, as root, never two runs at once
5,35 * * * * root flock -n /run/lock/gh-release-sampler.lock -c '/usr/local/bin/gh-release-sampler 2>&1 | logger -t gh-release-sampler'
```

### Read the sampler output

See [[Scheduling]].

```sh
journalctl -t gh-release-sampler -n 30 -f
```

### Time one run

Pick the interval from the `real` line. See [Scheduling](Scheduling#measure-a-run).

```sh
sudo bash -c 'time /usr/local/bin/gh-release-sampler'
```

### Check the API budget

The call is free. See [Scheduling](Scheduling#the-api-budget).

```sh
gh api rate_limit --jq '.resources.core | "\(.remaining)/\(.limit), reset \(.reset | todate)"'
```

### Watch the whole App Store

Rebuild the target list every night. See [[Monitoring the App Store]].

```cron
PATH=/usr/local/bin:/usr/bin:/bin

# rebuild the App Store target list every night at 04:10
10 4 * * * root /usr/local/bin/gh-nc-appstore-targets >/dev/null 2>&1
```

## Reading the numbers

### Current totals

See [[Querying]].

```sh
gh-stats now --owner=ernolf
```

### Downloads of the last seven days per repository

See [[Querying]].

```sh
gh-stats 7d --by=repo --owner=ernolf
```

### Only repositories with a recent release

See [Query filters](Query-filters#active-repositories-only).

```sh
gh-stats now --owner=nextcloud-releases --latest --published-since=2025-01-01
```

### A chart of the last three days

See [[Time series and charts]].

```sh
gh-stats --plot=3h --by=tag 3d --repo=twofactor_oath
```

### Stars, forks and watchers

See [[Repository popularity]].

```sh
gh-stats repo-stats
```

### Run SQL of your own on a copy

See [[Data model]].

```sh
sqlite3 /var/lib/gh-stats/downloads.sqlite ".backup /var/tmp/gh-stats-copy.sqlite"
sqlite3 /var/tmp/gh-stats-copy.sqlite "SELECT owner, repo, count(*) FROM samples GROUP BY owner, repo"
```

## Keeping the database small

### See what thinning would keep

Changes nothing. See [[Thinning the database]].

```sh
gh-stats-prune
```

### Thin the database once a day

Under the sampler's lock. See [Thinning the database](Thinning-the-database#from-cron).

```cron
15 0 * * * root flock /run/lock/gh-release-sampler.lock -c '/usr/local/bin/gh-stats-prune --in-place 2>&1 | logger -t gh-stats-prune'
```

## App diagnostics

### Diagnose one app release

See [[App diagnostics]].

```
gh-nc-appsdiag <url|[host/]owner/repo>[:<dir>] [version]
```

### Diagnose an app as the server ships it

See [App diagnostics](App-diagnostics#apps-the-server-ships).

```
gh-nc-appsdiag -s <server-version|master> <url|owner/repo>[:<dir>]
```

### Diagnose a tool at the head of a branch

See [App diagnostics](App-diagnostics#apps-without-releases).

```
gh-nc-appsdiag -b <branch> <url|[host/]owner/repo>[:<dir>]
```

### Diagnose a whole list unattended

See [[Batch runs]].

```
gh-nc-appsdiag -a [-l <file>] [<url|[host/]owner/repo>[:<dir>] [version]] ...
```

### Read the security findings

On the machine that holds the key. See [Security findings](Security-findings#reading-the-findings-gh-stats-security).

```
gh-stats-security <app-id>
```

### Keep a private copy of the site

See [[Private site copy]].

```
5 * * * * root /usr/local/bin/gh-stats-security-site -g www-data <site-dir> 2>&1 | logger -t gh-stats-security-site
```

## Hosted setup

### Dispatch the sampler from cron

See [Sampler workflow](Sampler-workflow#setting-it-up).

```
17,47 * * * * root gh workflow run gh-stats-sampler.yml -R <owner>/gh-stats >/dev/null 2>&1
```

### Query the hosted database locally

See [Sampler workflow](Sampler-workflow#querying-the-series-locally).

```sh
gh release download sampler-db -R <owner>/gh-stats -p downloads.sqlite.zst && zstd -d downloads.sqlite.zst
GH_STATS_DB=./downloads.sqlite gh-stats
```

### Full run: measure every app again

After a change to ncmake. `scope=all` is `appstore`, `shipped` and `unlisted` together; each can be run alone. See [[Measure workflow]].

```sh
gh workflow run gh-stats-measure.yml -R <owner>/gh-stats -f scope=all
```

### Seed the database

Once, before the first run. When a run stops with `no intact database`, use `gh release upload sampler-db` instead of `gh release create` while the release exists. See [Sampler workflow](Sampler-workflow#setting-it-up) and [[Keeping the database]].

```sh
gh-stats-prune -o /var/tmp/downloads.sqlite
zstd -19 -T0 /var/tmp/downloads.sqlite -o /var/tmp/downloads.sqlite.zst
gh release create sampler-db /var/tmp/downloads.sqlite.zst -R <owner>/gh-stats --prerelease --title "Sampler database" --notes "The sampler database, kept by the sampler workflow between runs."
```

### Dispatch the security check once a day

See [[Security workflow]].

```
23 4 * * * root gh workflow run gh-stats-security.yml -R <owner>/gh-stats >/dev/null 2>&1
```
