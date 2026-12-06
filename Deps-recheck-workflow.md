# Deps recheck workflow

> [!TIP]
> **TL;DR:** `gh-stats-deps-recheck.yml` runs `deps-audit` again, with the advisories of the day, on the newest measured release of every app, without a build. The result stays encrypted as `deps-recheck.json.age` in the run directory, and [[Security workflow]] takes it in place of the `deps-audit` of the run.

## What it does

An advisory is often published long after the release it concerns, so the result of a measurement goes stale while the release stays the same. The workflow checks every measured release again, in three jobs:

1. `plan` lists with `gh-stats-deps-recheck --list` the newest run of every app that has a `security.json.age`, a release of the app before every server release, and splits them into at most 16 lists.
2. `recheck` runs one matrix job per list, at most 8 at a time, or as many as the variable `DEPS_RECHECK_MAX_PARALLEL` says, see [Architecture](Architecture#repository-variables), with a read-only token.
   * It checks out of the branch `data` only `summary.json`, `deps-audit.json` and `deps/` of the runs.
   * `gh-stats-deps-recheck` checks the release out at the commit of its `summary.json`, puts back the lock files the run kept under `deps/` and runs `make deps-audit` with the advisories; the bundle comes from the `deps-audit.json` of the run.
   * The result goes encrypted to `SECURITY_AGE_RECIPIENT` into an artifact.
3. `collect` copies the results into the run directories that still exist on the branch `data`, pushes them and dispatches [[Security workflow]].

* A run is skipped, with a line that says why, where its `deps-audit.json` does not name the packages of the bundle or a lock file is neither in the release nor under `deps/`: both are runs from before the [measure workflow](Measure-workflow#what-it-writes) kept them. The next measurement of the app fills them in.
* A recheck that left no result keeps the `deps-audit` of the run.
* Without `SECURITY_AGE_RECIPIENT` it fails.

## When it runs

* A cron on a host dispatches it once a day, for example with a drop-in `/etc/cron.d/gh-stats-deps-recheck`:

  ```
  47 2 * * * root gh workflow run gh-stats-deps-recheck.yml -R <owner>/gh-stats >/dev/null 2>&1
  ```

* On demand through **Run workflow**.
* It has no inputs.

## What it reads and writes

| Reads | Writes |
|---|---|
| `summary.json`, `deps-audit.json` and `deps/` of the runs on the branch `data`, the variable `SECURITY_AGE_RECIPIENT` | `deps-recheck.json.age` in the run directories on the branch `data` |
