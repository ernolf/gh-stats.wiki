# Roadmap

gh-stats is in early development. The command line tools are in daily use; what follows is planned. Open work is tracked in the [issues](https://github.com/ernolf/gh-stats/issues).

## Sampler

* **Check the API budget before a run.** Read the remaining budget first and skip the run when it would not get through, instead of running into the limit halfway. Failed requests are to be counted and reported rather than dropped silently, so that a gap in the series can no longer pass for a quiet hour. Background in [[Scheduling]] and [[Data model]].
* **Map release repositories to development repositories.** Some apps publish their releases from a separate repository, such as `nextcloud-releases/<app>`, while they are developed elsewhere. [`gh-nc-appslist`](App-diagnostics#release-repositories) already resolves this for its list; the sampler and `gh-stats` are to know the relation as well.

## Presentation

* **Web interface.** A small standalone web application, not a Nextcloud app, that shows the series: charts, breakdowns per repository and per asset, download rates over time.
* **Nextcloud Analytics integration.** Feed the series into a dataset of the [Analytics](https://github.com/Rello/analytics) app. Analytics ships a GitHub download source of its own, but it shows only the current totals, not the history, intervals, grouping and rates gh-stats records.
