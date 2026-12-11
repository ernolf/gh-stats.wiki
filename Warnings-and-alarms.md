# Warnings and alarms

> [!TIP]
> **TL;DR:** Two issues say when something needs a hand: **The site nears the size Pages serves** and **Workflows that stop passing**. Each is open at the level `warn` or `alarm`, assigned to the owner of the repository, and closed with an all-clear once everything is below its thresholds again. `gh-stats-alert` keeps both; the thresholds, and the intervals of the workflows a cron dispatches, are Actions variables.

## The two issues

| Issue | Kept by | `warn` from | `alarm` from |
|---|---|---|---|
| **The site nears the size Pages serves** | the `report` job of [[Site workflow]], after every build | `SITE_SIZE_WARN`, default `1GB` | `SITE_SIZE_ALARM`, default `1.2GB` |
| **Workflows that stop passing** | `gh-stats-watch.yml` | `WORKFLOW_FAIL_WARN`, default `1h` | `WORKFLOW_FAIL_ALARM`, default `4h` |

* An issue is opened when a threshold is crossed, with the label of its level, assigned to the owner of the repository, whom it mentions.
* A repository that lacks the label `warn` (`FF8C00`, "Crossed a warn threshold") or `alarm` (`B60205`, "Crossed an alarm threshold") gets it the first time an issue needs it, so a new repository or a copy needs no setup for them. A label that exists already, in any case, is left as it is, see [Labels](Architecture#labels).
* A move to the other level changes the label and comments with a mention. A check that finds what the issue already says writes nothing.
* Once everything is below its `_WARN` threshold again, a comment gives the all-clear and closes the issue. A closed issue stays closed; the next crossing opens a new one.
* Only what is certain counts, so an issue means what it says, see [The workflows](#the-workflows).

## The site size

* GitHub Pages documents a limit of 1 GB for a site, and it stopped serving this one at about 1.25 GB while the deployment still reported success ([#545](https://github.com/ernolf/gh-stats/issues/545)).
* The `build` job of [[Site workflow]] sums the sizes of the files of the site, and its `report` job compares the sum with the thresholds.
* The issue names the size of the build and the threshold it crossed.

## The workflows

`gh-stats-watch.yml` checks the runs on `main` of every `gh-stats-*` workflow but `gh-stats-request.yml`, which the issues of the site start:

* A workflow fails from the time a run created after its newest successful run ended red.
* Red is the conclusion `failure`, `timed_out` or `startup_failure`, or `cancelled` when a job exceeded its `timeout-minutes`, which an annotation of the job tells apart.
* A run cancelled by hand or by a newer run of its concurrency group counts for nothing, and so does a run that is still going.
* While a run created after the red one is still going, the failure counts only once a second run has ended red, or when the issue already lists the workflow: the newer run may yet pass.
* The workflows a cron dispatches fail as well once their newest run is one interval old, the time from one dispatch to the next: `gh-stats-sampler.yml` after `INTERVAL_SAMPLER`, default `30m`, `gh-stats-security.yml` after `INTERVAL_SECURITY` and `gh-stats-deps-recheck.yml` after `INTERVAL_DEPS_RECHECK`, default `24h` each.
* A cron entry that changes how often it dispatches one of them needs its variable changed as well.
* The issue lists each failing workflow with its level, the time it fails since, and its newest run, and each check updates the table.
* What the issue reports is kept in an HTML comment at the end of its body, which the next check reads.

## Thresholds

* A size is a number with a unit: `kB`, `MB` and `GB` count in steps of 1000, `KiB`, `MiB` and `GiB` in steps of 1024, and without a unit it is bytes.
* A duration takes `m`, `h` or `d`, and without a unit it is hours; an interval is a duration as well.
* Case does not matter, and a fraction takes a point: `1.1GB`, `900MiB`, `1.5h`, `90m`.
* A value is above 0. An empty or unset variable is the default.
* A value that cannot be read, or a `_WARN` above its `_ALARM`, fails the run and names the variable. A `_WARN` equal to its `_ALARM` skips the warning.

```sh
gh variable set SITE_SIZE_WARN -R <owner>/gh-stats --body 1.1GB
gh variable set WORKFLOW_FAIL_ALARM -R <owner>/gh-stats --body 2h
gh variable set INTERVAL_SAMPLER -R <owner>/gh-stats --body 1h
```

The other variables are in [Architecture](Architecture#repository-variables).

## When it runs

* The site size: with every build of the site.
* `gh-stats-watch.yml`: a cron on a host dispatches it every 15 minutes, for example with a drop-in `/etc/cron.d/gh-stats-watch`:

  ```
  */15 * * * * root gh workflow run gh-stats-watch.yml -R <owner>/gh-stats >/dev/null 2>&1
  ```

* Its `schedule` starts it every 6 hours as well, for when the cron stops. GitHub starts a scheduled run hours late or not at all, so it does not replace the cron.
* On demand through **Run workflow**. It has no inputs.

## Setting it up

1. Add the cron entry of [When it runs](#when-it-runs).
2. Set a variable only to change its default. Change `INTERVAL_SAMPLER`, `INTERVAL_SECURITY` or `INTERVAL_DEPS_RECHECK` together with the cron entry of its workflow.

## Commands

```sh
gh workflow run gh-stats-watch.yml -R <owner>/gh-stats
```

## What it reads and writes

| Reads | Writes |
|---|---|
| the runs of the workflows, the jobs and annotations of a cancelled run, the open issues, the labels, the variables `WORKFLOW_FAIL_WARN`, `WORKFLOW_FAIL_ALARM`, `INTERVAL_SAMPLER`, `INTERVAL_SECURITY` and `INTERVAL_DEPS_RECHECK` | the issue **Workflows that stop passing**, the labels `warn` and `alarm` where the repository lacks them |

* Permissions of `gh-stats-watch.yml`: `contents: read`; its `watch` job has `actions: read`, `checks: read` and `issues: write`.
