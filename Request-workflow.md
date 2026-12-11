# Request workflow

> [!TIP]
> **TL;DR:** `gh-stats-request.yml` acts on the issues the buttons of an app page open: it measures a version, removes its check, or removes a repository from the sampler database. It acts only for a user with write, maintain or admin, else once such a user adds the label `approved`. Closing the issue rejects it.

## What it does

The site is static, so a button can only prefill a new issue. The workflow reads its title:

| Issue title | Effect |
|---|---|
| `Measure <app-id> <version>` | sends the version to `gh-stats-measure.yml` and pins it |
| `Remove the check of <app-id> <version>` | removes its results from the branch `data` and lifts its pin |
| `Measure <app-id> as Nextcloud <release> ships it` | the same for a shipped app, as the server release, or master, ships it |
| `Remove the check of <app-id> as Nextcloud <release> ships it` | the same for a shipped app, as the server release, or master, ships it |
| `Remove <host>/<owner>/<repo> from the database` | removes a repository the sampler counts as unreachable from the sampler database |

### The title

* The title must match a strict pattern.
* An issue whose title does not, such as a work issue that starts with one of these words, is left as it is: no label, no comment, no close.
* The version must be one the catalogue ships as a stable release, or the newest pre-release of an app without one, `1.0.0-beta.1`, as `gh-nc-appslist` lists it, which also names the repository that is measured.
* An app the catalogue does not hold must be one the `unlisted.json` of the catalogue lists without a release tarball and not as an ExApp, with the version of one of the tags it keeps, read from the first digit on; gh-stats then builds the app from that tag.
* A shipped app must be one the `shipped.json` of the catalogue lists for that server release, which names its repository and directory.
* A server release is also a pre-release, `36.0.0rc1`, matched without regard to case.

### Who may ask

* Anyone can open such an issue, so it is acted on only for a user with the permission write, maintain or admin on this repository.
* When the author has it, right away.
* Otherwise once such a user adds the label `approved`, which runs this workflow again with that user as the sender.
* A repository that lacks the label `approved` gets it as soon as a request waits for approval, so the user who approves finds it; the same holds for `appsdiag` and `sampler`, which the workflow gives a request when it is opened, see [Labels](Architecture#labels).
* The permission of the sender is asked every time; the API answers maintain as write and triage as read.
* Closing the issue rejects it.

### Pinned and removed versions

The branch `data` holds both lists under `requests/`, one `[<host>/]<owner>/<repo>[:<directory>] <version>` per line in lower case, with the directory only for an unlisted app below the root of its repository.

* A pinned version keeps all its results whatever `MEASURE_LINES` says.
* A removed one is not sent again by `gh-stats-catalogue.yml` as a version without a result, until a new request measures it.
* A shipped app has the line `-s v<release> <owner>/<repo>[:<directory>]`, for master `-s master ...`.

What always keeps its result:

* the newest stable version of a repository, or the newest pre-release of one without a stable version;
* the newest tag of an unlisted app;
* a shipped app as the newest release of its server major, the newest pre-release of a major without a release, or master ships it, unless the release enables it always.

### Removing a repository

* A removed repository leaves every table of the sampler database but keeps its row in `repos`, marked as removed, so the sampler neither asks it again nor adds it back from the catalogue.
* The removal runs in the concurrency group of the sampler, so no sampler run restores the database before the removal has uploaded it.
* A run that queues in that group while the removal still waits for a sampler run replaces it; adding the label `approved` again repeats it.

## The runs of a request

| Run | Name |
|---|---|
| `gh-stats-request.yml`, the run that acts | `Request #<number>: <title>` |
| `gh-stats-request.yml`, on any other label | `Issue #<number>: label <label>, nothing to do` |
| `gh-stats-request.yml`, on an issue that is no request | `Issue #<number>: no request, nothing to do` |
| `gh-stats-measure.yml` | `Measure app versions: request #<number>, [<host>/]<owner>/<repo>[:<directory>] <version>` |

* A button opens the issue with the label `appsdiag`, so GitHub sends `opened` and `labeled` and the workflow runs twice; the run on the label has nothing to do and skips its jobs.
* The measurement closes the issue with a link to its run, then starts `gh-stats-site.yml` and `gh-stats-security.yml`.
* In their concurrency groups a newer pending run replaces an older one, which shows as cancelled: several requests in a row build the site once at the end.

## When it runs

* On `issues` events of the types `opened` and `labeled`.
* It has no inputs and no **Run workflow**.

## What it reads and writes

| Reads | Writes |
|---|---|
| release `catalogue`, branch `data`, release `sampler-db` | `requests/` and `apps/` on branch `data`, `measure` events, release `sampler-db`, the request issue, the labels `appsdiag`, `sampler` and `approved` where the repository lacks them |

* Permissions: `contents: read`; its `permission` job has `issues: write`, its `request` and `remove` jobs `contents: write`, `issues: write` and `actions: write`.
* The buttons are described on [[App page]].
