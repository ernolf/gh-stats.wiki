# Repository popularity

> [!TIP]
> **TL;DR:** `gh-stats repo-stats` prints the current stars, forks and watchers of each repository, most stars first. Only the repository filters and `--sort-by` apply.

`repo-stats` is a mode of its own of [`gh-stats`](Querying). It ignores releases and prints the current stars, forks and watchers of each repository, from the most recent values the sampler recorded. The **Stars** column of the [start page](Start-page#columns) shows the same values per project:

```
owner   repo                     stars  forks  watchers
------  -----------------------  -----  -----  --------
ernolf  NcDavTray                16     0      1
ernolf  files_sharing_raw        9      0      1
ernolf  twofactor_oath           4      1      0
ernolf  admin_audit_http_client  1      0      0
```

## Options

* Only the repository filters apply here: `--host`, `--owner`, `--repo` and `--exclude-repo`, matched as described in [[Query filters]].
* `--sort-by` takes `stars`, `forks`, `watchers`, `owner` and `repo`.
* The three numbers sort descending by default, so the most popular come first.
* Without `--sort-by` the order is `stars:desc`.
* All release options are ignored in this mode.

## Examples

```sh
# every repository, most stars first
gh-stats repo-stats

# one owner's repositories, ranked by forks
gh-stats repo-stats --owner=nextcloud-releases --sort-by=forks

# by watchers, then by name, without one noisy repository
gh-stats repo-stats --sort-by=watchers,repo --exclude-repo=all-in-one
```
