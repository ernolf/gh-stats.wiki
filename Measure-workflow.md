# Measure workflow

> [!TIP]
> **TL;DR:** `gh-stats-measure.yml` builds and checks app versions with ncmake through `gh-nc-appsdiag`, one matrix job per version, and pushes the results to `apps/` on the branch `data`. A version without a result is measured again, up to three attempts, then listed in one open issue.

## What it does

It builds and checks app versions with ncmake through `gh-nc-appsdiag` (see [[App diagnostics]]), in three jobs:

1. `plan` lists the versions from the event or from the input `versions`; without either, the apps of the input `scope`.
   * With the `sources.json` of the release `catalogue` it lists the releases that are no release asset as well, and `measure` checks out the tag the file names for them.
2. `measure` runs one matrix job per version, at most 8 at a time, or as many as the variable `MEASURE_MAX_PARALLEL` says, see [Architecture](Architecture#repository-variables).
   * With `SECURITY_AGE_RECIPIENT` set, it checks out the history scans the branch `data` keeps.
   * It uploads its run directory as an artifact.
3. `collect` adds all results to `apps/` on the branch `data`, thins them with `gh-stats-data-prune`, records the versions of Podman and ncmake in `tools.json` and dispatches the versions beyond the first 256 as a new run. The list goes as the artifact `apps` of the run, which the event names, since it can exceed what a `repository_dispatch` event carries.

### Measuring again

A version whose run says nothing about the app is measured again:

* one that did not complete;
* one whose rebuild was stopped at its time limit;
* one with a result jq cannot read;
* one whose job left no outcome.

A failed target or an app that does not build is a result and stays as it is.

* `collect` dispatches the versions to measure again as a new run, up to three attempts in all.
* What still has no result then goes into one open issue titled **App versions without a result**, labelled `appsdiag` and assigned to the owner of the repository.
* Later reports go into it as comments, so a notification goes out only then.
* Once the issue is closed, `gh-stats-catalogue.yml` sends those versions again.

## When it runs

* On `repository_dispatch` events of the type `measure`, which the [[Catalogue workflow]] and the [[Request workflow]] send.
* On demand through **Run workflow**, with the inputs below.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `versions` | empty | `"<app-id> <version>"` pairs, separated by commas; empty measures the apps of `scope` |
| `scope` | `appstore` | without `versions`, which apps to measure |

| `scope` | Measures |
|---|---|
| `appstore` | the newest stable version of every App Store app, or the newest pre-release of one without, and that of each of its `MEASURE_LINES` older release lines |
| `shipped` | the apps the server ships, as `gh-stats-catalogue.yml` sends them but whether or not they have a complete run |
| `unlisted` | the apps outside the App Store, as `gh-stats-catalogue.yml` sends them but whether or not they have a complete run |
| `all` | the three |

## Commands

After a change to ncmake, measure every app again (full run):

```sh
gh workflow run gh-stats-measure.yml -R <owner>/gh-stats -f scope=all
```

`-R <owner>/gh-stats` names the repository; in a clone of it, `gh` takes it from the remote and `-R` can be left out.

## What it writes

Results that are kept:

* `summary.json`;
* the results of the ncmake analysers;
* the `info.xml` they read;
* the release diff;
* under `deps/`, the lock files the build wrote, for the [[Deps recheck workflow]];
* with the variable `SECURITY_AGE_RECIPIENT` set, the encrypted `security.json.age` of the [security targets](Security-findings#the-security-targets);
* of a run of `master`, the [history scan](Security-findings#the-history-scan) of `secrets-audit` it carries on, `secrets-history.json.age` and `secrets-history.json`.

* A file above 1 MiB other than the encrypted ones is stored as `<name>.gz`.
* The console log and the build output stay in the artifact.

| Reads | Writes |
|---|---|
| release `catalogue` | `apps/` on branch `data`, the issue of the versions without a result, the label `appsdiag` where the repository lacks it |

* Permissions: `contents: read`; only its `collect` job has `contents: write`, `issues: write` and `actions: write`, and its `plan` job has `actions: read` to download the list of the run that dispatched it.
* A measure job holds no secret and cannot write, see [Architecture](Architecture#the-measure-jobs-hold-no-secret-and-cannot-write).
