# Security findings

> [!TIP]
> **TL;DR:** the security targets of `gh-nc-appsdiag` write their output only encrypted, as `security.json.age`. `gh-stats-security` decrypts and prints it on the machine that holds the key. A finding goes through the stages confirmed, reported, fixed or overdue; only the list of overdue apps is public.

## The security targets

`secrets-audit`, `lint-actions`, `lint-actions-security`, `php-audit`, `runtime-audit` and `deps-audit` a second time, now with the advisories, run once the other targets are done, and apart from them.

* Their output goes neither to the screen nor to the log: they write into a temporary directory outside the run directory, and what they printed and found leaves the run only as `security.json.age`, encrypted with [age](https://age-encryption.org/) to the recipient in `NC_APPSDIAG_AGE_RECIPIENT`, but for the findings that are no security findings.
* Without a recipient, or without `age` and `jq`, they do not run.
* Their exit codes are not in `summary.json`, since one other than 0 would say that something was found.
* Every run with a recipient writes the file, and its plain text is padded with blanks to a multiple of `NC_APPSDIAG_SECURITY_PAD` bytes before it is encrypted, so neither its presence nor its size tells anything.
* A finding that another target marks with `"security": true` is taken out of that target's result and goes into the encrypted file as well.
* The findings that `secrets-audit`, `lint-actions`, `lint-actions-security`, `php-audit` and `runtime-audit` do not mark with `"security": true` are public like those of the other targets, as `<target>.json` beside the log.
  * The file holds these findings and nothing else of the result, and none at level `ok`, which would say that the target found nothing.
  * Every run with a recipient writes it, whatever the target found.
  * `deps-audit` keeps its public result from the run without the advisories.
  * `php-audit` adds the endpoints of its inventory: their number as `endpoints`, and as `endpointList` each with verb, path, controller method, OpenAPI scope and `source`, the file and line that declare it, without their access. The kinds page, API and public, which it derives from the access attributes, are all `route` there; OCS, DAV and capability stay.
  * `runtime-audit` keeps its whole result for the [run tables](Site-build#the-runs-of-runtime-audit-and-install-test-beside-it), without the status without credentials of every route that is no public page, since a 2xx there says the route is open to anyone; its findings at level `ok` stay for the badge **Runs clean**.

### The history scan

A run of `master` scans the whole history of the app with `secrets-audit` only once.

* It keeps that scan as `secrets-history.json.age`, encrypted like `security.json.age`, and beside it `secrets-history.json`, which holds only the newest commits the scan read and a checksum of the rules it scanned with, so it tells nothing about what was found.
* A later run of `master` looks for both in the newest earlier run of the same app below `NC_APPSDIAG_PRIOR`, copies them into its own run directory and scans only the commits that came since: every branch and tag without the commits of the kept scan.
* When the rules changed, through another version of gitleaks or of the analyser or a changed `.gitleaks.toml` or `.gitleaksignore`, it scans the whole history again and keeps that scan instead.
* A run of `master` without a kept scan clones the whole history; one with a kept scan clones without the contents of older files, and git fetches what the scan of the new commits needs.
* `gh-stats-security` adds the findings of the kept scan to those of the run.

### The recheck of the advisories

The [[Deps recheck workflow]] runs `deps-audit` with the advisories of the day again on the newest measured release of every app, without a build.

* It keeps the result as `deps-recheck.json.age` in the run directory, encrypted like `security.json.age` and padded the same way.
* `gh-stats-security` takes its `deps-audit` in place of the one of the run, unless the recheck left no result.
* The runner cannot read the kept scan, so a finding in it stays even after its commit has left the repository, until the next scan of the whole history replaces it.

### The key

The measure workflow takes the recipient from the repository variable `SECURITY_AGE_RECIPIENT` and installs `age` for it. The key that opens the file is never on the runner. The site maintainer creates it once, on the machine that reads the findings:

```
age-keygen -o ~/.config/gh-stats/age-identity.txt
gh variable set SECURITY_AGE_RECIPIENT -R <owner>/gh-stats --body <the public key age-keygen printed>
```

## Reading the findings: `gh-stats-security`

`gh-stats-security` fetches the data branch into a shallow clone in `~/.cache/gh-stats/data`, opens the `security.json.age` of the newest run of every version with the identity, together with the `secrets-history.json.age` a run of `master` carries and the `deps-recheck.json.age` of a [recheck](#the-recheck-of-the-advisories), and prints what it decrypted. Nothing of it is written to a file but by `--export` (see [[Private site copy]]). It needs `age`, `jq` and `git`.

```
gh-stats-security                        every app version with a result, warnings per target
gh-stats-security <app-id>               the warnings of each version of the app, and how to find them again
gh-stats-security -v <app-id> <version>  the same for one version, with the notes and the output of each target
```

| Option | Effect |
|---|---|
| `-i` | another identity file (default `$GH_STATS_AGE_IDENTITY`, else `~/.config/gh-stats/age-identity.txt`) |
| `-d` | another clone |
| `-n` | reads the clone without fetching |

## The stages of a finding

A warning the site maintainer acts on goes through stages. Each warning of the view of an app names its finding, `<target>:<id>`, followed by `:<file>` where it names a file, and the stage commands take the app id and that finding:

```
gh-stats-security --confirm <app-id> <finding>                          the warning of the newest measured release is a real issue
gh-stats-security --report <app-id> <finding> <channel> [<YYYY-MM-DD>]  it was reported to the maintainer of the app, through <channel>, on that day or today
gh-stats-security --deadline <app-id> <finding> <YYYY-MM-DD>            moves the deadline of a reported finding, to shorten or extend it
gh-stats-security --forget <app-id> <finding>                           drops the finding from the stages
gh-stats-security --stages                                              every finding with a stage and what it is now
```

| Stage | Stored | When |
|---|---|---|
| **confirmed** | yes | `--confirm`; only a warning of the newest measured release of the app can be confirmed |
| **reported** | yes | `--report`; only a confirmed finding can be reported. The deadline is `GH_STATS_SECURITY_DAYS` days after the report, 90 by default |
| **fixed** | no, computed | once the newest measured release of the app no longer has the finding |
| **overdue** | no, computed | once the deadline has passed and the finding is not fixed |

A finding that was never confirmed never becomes overdue.

The stages are kept encrypted to the same recipient, in the variable `SECURITY_STAGES` of the environment `security` of the repository. `gh-stats-security` reads and writes it with `gh`, logged in with write access to the repository; nothing but the encrypted text leaves the machine, and a finding without a stage is not in it.

## The public part: `--overdue`

`--overdue <file>` writes the only part of the stages that is public: the ids of the apps with an overdue finding, each with the day its earliest overdue finding was reported, as JSON.

* The [[Security workflow]] runs it on GitHub and keeps the file in the release `security`, from which the site build takes it.
* The site marks those apps and says nothing about the finding (see [Start page](Start-page#marks-below-the-name)).
