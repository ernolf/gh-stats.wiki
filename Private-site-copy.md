# Private site copy

> [!TIP]
> **TL;DR:** `gh-stats-security-site <site-dir>` downloads the newest build of the public site and adds the decrypted security results to it, for the site maintainer only. Run it every few minutes from cron and serve `<site-dir>/current` on a port nobody else reaches.

The terminal shows the findings app by app. To read them as a table that sorts and opens like the public site, `gh-stats-security-site` keeps a private copy of the whole site with the security results in it.

## What it does

* It downloads the site that the newest run of `gh-stats-site.yml` on `main` uploaded for Pages, whether Pages serves it or not. While Pages does not serve a build, as with a site past the size Pages serves, the copy still shows the newest data.
* It adds what `gh-stats-security --export` decrypted to its database, with the findings of each run in `security/<run dir>/findings.json` beside the output of its security targets.
  * A secret in the history that counts in another release carries that release as `counted_in`; the one it counts in carries the releases it was found in as `found_in`.
* It keeps what `gh-stats-security --export` made of each run in `<site-dir>/export`, in plain text like the build, and decrypts only a run that is new or whose files have changed.
* It adds the time it added the security results to `config.json`; the page shows it beside the time the public site was built.
* It switches `<site-dir>/current` to the new build. The build before it stays as the fallback.
* A run that the database of the site does not hold is left out.
* It builds nothing when the current build was made from the same site run, the same head of the data branch and the same versions of both tools, and nothing while a run before it still builds; both end quietly.

## Running it

```
gh-stats-security-site [-i <identity>] [-d <dir>] [-g <group>] <site-dir>
```

| Option or variable | Effect |
|---|---|
| `-i`, `-d` | passed to `gh-stats-security` (see [[Security findings]]) |
| `-g` | the group the web server reads the build as; the files are not readable for others |
| `GH_STATS_SITE_ATTEMPTS` | how often a call to GitHub that fails is tried, after a pause; 5 by default |
| `GH_STATS_SECURITY_ATTEMPTS` | the same for the calls of `gh-stats-security` |
| `GH_STATS_DATA_BRANCH` | the data branch whose head it compares, as `gh-stats-security` reads it; `data` by default |

`gh` must be logged in to download the artifact. `gh-stats-security --export <out-dir>` alone writes the same results as SQL, and the output of every security target as a file, into a new directory. With `-c <cache>` it keeps what it made of each run there for the next export, as `gh-stats-security-site` does.

A drop-in `/etc/cron.d/gh-stats-security-site` refreshes the copy every ten minutes:

```
4-59/10 * * * * root /usr/local/bin/gh-stats-security-site -g www-data <site-dir> 2>&1 | logger -t gh-stats-security-site
```

`logger` puts the line of each build and every error into the journal, where `journalctl -t gh-stats-security-site` shows them.

## Serving it

Everything below `<site-dir>` is plain text. Serve it only on a port that no router forwards, from a host that only the site maintainer reaches.

* [`etc/gh-stats-security-site.apache.conf.sample`](https://github.com/ernolf/gh-stats/blob/main/etc/gh-stats-security-site.apache.conf.sample) is an Apache virtual host for it: it serves `<site-dir>/current` over TLS on a port of its own, with basic authentication against `<site-dir>/htpasswd`.
* The authentication is on while the line `Define GH_STATS_SITE_AUTH` stands, and off once it is commented out, for a network that only the site maintainer reaches.

A user is added with

```
htpasswd -c <site-dir>/htpasswd <user>
```

## What the copy shows

The page shows the column **Security** (see [Checks and findings](Checks-and-findings#security)) and the findings of each security target only where its database has security results, so the public site stays as it is.
