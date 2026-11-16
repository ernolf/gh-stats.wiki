# Security workflow

> [!TIP]
> **TL;DR:** `gh-stats-security.yml` decides which apps have an overdue security finding and uploads the list as `security-overdue.json` to the release `security`. It is the only workflow that holds the key, as the secret `SECURITY_AGE_IDENTITY` of the environment `security`.

## What it does

* It decides which apps have an overdue security finding with `gh-stats-security --overdue` (see [The stages of a finding](Security-findings#the-stages-of-a-finding)).
* It uploads the list as `security-overdue.json` to the release `security`, which its first run creates.
* It checks out only `summary.json`, `security.json.age`, `secrets-history.json.age` and `deps-recheck.json.age` of the branch `data`.
* It decrypts them and the variable `SECURITY_STAGES` with the secret `SECURITY_AGE_IDENTITY`, and writes nothing it decrypts to the log or to a file beyond that list.
* Without the secret it fails.
* The concurrency group `security` keeps two runs apart.

That workflow is the only place besides the machine of the site maintainer that holds the identity. It runs no code of an app, reads the branch `data` as data, and gets the identity from the secret `SECURITY_AGE_IDENTITY` of the environment `security`.

## When it runs

* The measure workflow dispatches it after every push of new results, so a release that fixes a finding counts at once.
* The [[Deps recheck workflow]] dispatches it after every push of its results.
* A deadline passes without a measurement, so a cron on a host dispatches it once a day as well (see [Setting it up](#setting-it-up)).
* On demand through **Run workflow**.
* It has no inputs.

The site shows the new list with its next build.

## Setting it up

1. Create the environment `security` under **Settings** → **Environments**.
2. Limit its **Deployment branches** to `main`.
3. Store the identity file in it:

   ```
   gh secret set SECURITY_AGE_IDENTITY -e security -R <owner>/gh-stats < ~/.config/gh-stats/age-identity.txt
   ```

4. Dispatch it once a day from cron on a host, for example with a drop-in `/etc/cron.d/gh-stats-security`:

   ```
   23 4 * * * root gh workflow run gh-stats-security.yml -R <owner>/gh-stats >/dev/null 2>&1
   ```

How the key is created is described in [Security findings](Security-findings#the-key).

## What it reads and writes

| Reads | Writes |
|---|---|
| branch `data`, the variable `SECURITY_STAGES` | `security-overdue.json` in release `security` |

* Permissions: `contents: read`; its `overdue` job has `contents: write` and, in the environment `security`, the secret `SECURITY_AGE_IDENTITY`.
* Why only this workflow holds the key is explained in [Architecture](Architecture#only-one-workflow-holds-the-key-to-the-security-findings).
