# Run results

> [!TIP]
> **TL;DR:** each run of `gh-nc-appsdiag` writes one directory `<logs>/[<host>/]<owner>/<repo>/<version>/<timestamp>/`. `summary.json` in it is the file to build on; `console.log` holds the full output.

## The run directory

```
<logs>/[<host>/]<owner>/<repo>/<version>/<timestamp>/
    console.log         the full output of the run, without colours
    summary.json        what was measured and with what
    info.xml            appinfo/info.xml of the measured tree
    <target>.json       the machine-readable analyser results
    security.json.age   what the security targets found, encrypted
    secrets-history.json.age
                        the scan of the whole history by secrets-audit,
                        encrypted (master only)
    secrets-history.json
                        the newest commits and the rules of that scan
    deps-recheck.json.age
                        deps-audit with the advisories of a later day,
                        encrypted (written by the deps recheck workflow)
    deps/<lock file>    a lock file deps-audit read that the release does
                        not track, as the build wrote it
    <name>.orig         the app's own GNUmakefile, makefile and Makefile,
                        except one that is the ncmake stub byte for byte
    release/diff.txt    the comparison as diff wrote it
    release/diff.tsv    the same, one path per line: kind, class, path
    release/diff.json   the same, with tarball, signature, counts and the
                        version the shipped info.xml declares
```

## How the path is built

| Case | Path |
|---|---|
| repository on GitHub | no host directory |
| repository on another host | a directory of its host above the owner |
| repository in nested groups | a directory for each group |
| app below the repository root | its app id between repository and version: `<logs>/[<host>/]<owner>/<repo>/<app-id>/<version>/<timestamp>/` |
| run with `-s` | the server release in place of the version, as `server-35.0.2` or `server-master`, because a shipped app keeps its version over several server releases |
| run with `-b` | the branch in place of the version, as `branch-stable35`, because its head moves on under the version it declares |

* The version is that of the run, as asked for or picked, so two releases of an app never share a directory, also where their `info.xml` declares the same version.
* A version measured twice gets two timestamps side by side, so an older release can be measured later without touching what a newer one wrote.
* A run that ends before the inventory has read the version still gets its directory, named after the requested version or `unversioned`.
* An aborted run offers its checkout for removal like a finished one.

## `info.xml`

* It is the `appinfo/info.xml` of the checkout at the ref the run measured, the file the analysers read and their findings quote.
* For a run with `-s` that is the checkout at the commit the archive was built from, not the copy unpacked from the archive.
* `summary.json` lists it among the result files.

## `summary.json`

`summary.json` is the file to build on. It holds:

* the app, and the host of its repository in `repo_host`;
* the directory of an app below the root in `subdir` (null for one at the root);
* the app id;
* the version `info.xml` declares in `version` and the one asked for in `requested_version`;
* in `restrictable` whether the server can restrict the app to groups: `false` when the `<types>` of its `info.xml` hold `filesystem`, `prelogin`, `authentication`, `logging` or `prevent_group_restriction`, null without `info.xml`;
* the server release of a run with `-s` in `server` (`v35.0.2` or `master`, null otherwise) and the `$OC_Build` of its archive in `server_build` (null without one);
* the branch of a run with `-b` in `branch` (null otherwise);
* the commit and tag measured;
* the ncmake ref (null where the files that ran differ from main), the head of main, the paths that differ and the stub URL;
* the host: name, CPU model, CPU count, memory;
* the inventory;
* in `transifex` whether the app has `.tx/config` (`config`) and the languages `l10n/` holds (`languages`), null for a run that never got to the app;
* every target with exit code and seconds, and in `json_skipped` why a target that keeps its JSON from a second run has none, or why a target was skipped (null otherwise), in `analyser` whether it is one of the analysers with a JSON result, in `stopped` the line a failed target printed last before the error of make (null otherwise), and in `json_invalid` the first line of the jq error for a target whose result jq cannot read (null otherwise): that result is not kept, and the target counts as failed;
* the result files;
* the release comparison with its counts and the version the shipped `info.xml` declares.

### `build_file` in the inventory

`build_file` names the file make read in the app as it came, before the stub went in, and its kind. It is null for an app without a build file.

| Kind | Meaning |
|---|---|
| `ncmake-stub` | a short file that names ncmake |
| `ncmake-copy` | a long one, a committed copy of the ncmake core |
| `foreign` | any other |

### `status` and `reason`

| `status` | Meaning |
|---|---|
| `completed` | the run got to the end |
| `stopped` | the run was declined before the stub went in |
| `aborted` | the run ended early otherwise |

`reason` holds the error message an aborted run ended with, and is null where there is none.
