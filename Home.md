# <img src="https://cdn.jsdelivr.net/gh/ernolf/gh-stats@main/site/img/gh-stats.svg" alt="" width="48" align="absmiddle"> gh-stats

> [!TIP]
> **TL;DR:** install `gh-release-sampler` and `gh-stats`, write the owners and repositories to watch into `/etc/gh-stats/targets.json`, run the sampler from cron, then query with `gh-stats`. The commands are in **[[Installation]]**.

> [!NOTE]
> Looking for a command? **[[Common tasks]]** lists them by task. A term unclear? See the **[[Glossary]]**.

GitHub shows how often a release asset was downloaded, but only as one cumulative number per asset, as of right now. There is no history, so no downloads per hour, per day or per week, and no way to tell whether a release is still being picked up or stopped moving a year ago. gh-stats samples those counters on a schedule into a small SQLite time series and answers questions over any interval: totals, deltas, hourly rates, charts, grouped by owner, repository, tag, major version or asset.

Its main use case is the Nextcloud App Store, where most apps publish their releases on GitHub and some on a Forgejo or Gitea host such as Codeberg, whose releases count downloads the same way. One helper turns the App Store catalogue into the sampler's target list, so every app that releases there is sampled without a hand-kept list. Two more tools look at the other side of a release: what it is built from, and how that compares with what the App Store actually ships.

> [!IMPORTANT]
> **Early development.** gh-stats is under active development. The command line tools are in daily use, the [[Web interface]] shows a first start page, and options, the database schema and output formats may still change. Planned features are tracked in the [issues](https://github.com/ernolf/gh-stats/issues).

## 🧰 The tools

| Tool | What it does |
|---|---|
| `gh-release-sampler` | Runs from cron and records the download count of every release asset of the configured owners and repositories. It writes a row only when a value changed, so the database stays small at any sampling rate. Also records stars, forks and watchers. |
| `gh-stats` | Queries the series: current totals, deltas over any interval, hourly rates, as a table, a time series or a column chart. |
| `gh-stats-prune` | Thins the database to one value per hour for recent weeks and one per day before that, without changing any value at an hour or day end. |
| `gh-stats-site-db` | Builds the database the [[Web interface]] queries in the browser, from a copy of the sampler database. |
| `gh-nc-appstore-targets` | Builds the sampler's target list from the Nextcloud App Store catalogue. |
| `gh-nc-appsdiag` | Diagnoses a Nextcloud app release with the [ncmake](https://github.com/ernolf/ncmake) analysers and compares what its build stages with the tarball the App Store ships. One app at a time or a whole list unattended. |
| `gh-nc-appslist` | Writes the app list that `gh-nc-appsdiag` runs through, from the App Store catalogue. |

## 🚀 Where to go from here

**Setting it up**: **[[Installation]]** covers the requirements, getting the scripts, authenticating `gh` and keeping the tools current. **[[Configuration]]** explains the target list, the drop-in directory and the site config file shared by all tools.

**Running the sampler**: **[[Scheduling]]** is about cron, run duration, the lock and the GitHub API budget a run consumes. **[[Sampler workflow]]** samples on GitHub Actions every 30 minutes. **[[Monitoring the App Store]]** adds every Nextcloud app that releases on GitHub, Forgejo or Gitea to the target list.

**Reading the numbers**: **[[Querying]]** describes `gh-stats` with its intervals, filters, grouping and sorting. **[[Time series and charts]]** covers `--table` and `--plot`, including the coloured per-group bars and the log scale. **[[Web interface]]** describes the site, **[[Site build]]** how it is built.

**Looking inside a release**: **[[App diagnostics]]** describes `gh-nc-appsdiag`, **[[Batch runs]]** `gh-nc-appslist` and runs over a whole list.

## ⚠️ The one thing to read early

Sampling and querying are separate on purpose. Whatever was never sampled cannot be reconstructed afterwards, because GitHub keeps no history of the counter. So collect broadly and narrow down at query time: listing a whole owner instead of single repositories costs little and keeps every later question open. What it does cost is GitHub API requests, and those come out of a budget of 5000 per hour shared by everything that uses the same account. **[[Scheduling]]** shows how to size the target list and the interval against it.

## 📚 Everything else

| Page | What it answers |
|---|---|
| **[[Architecture]]** | How the sampler, the measurement and the site run on GitHub Actions and Pages, where their data lives, and the limits behind the design |
| **[[Data model]]** | The database tables, how the change-only series works, what a delta means, and how to run your own SQL safely; **[[Thinning the database]]** how it is thinned |
| **[[Keeping the database]]** | How the workflows restore and store the sampler database without ever holding only one copy |
| **[[Troubleshooting]]** | Missing targets, an exhausted API budget, and the kernel modules a sampler run can expose |

## 🤝 Getting help

Something broken, something unclear, or an idea? Open an [issue](https://github.com/ernolf/gh-stats/issues).
