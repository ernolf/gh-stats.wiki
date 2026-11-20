# Release comparison

> [!TIP]
> **TL;DR:** `gh-nc-appsdiag` fetches the tarball the App Store ships for the version, runs `make dist` and compares the two trees file by file. Each difference has a kind and a class; only the class `content` is worth reading.

The App Store is what people install from, so its tarball is the only reference that matters.

## Which tarball

* The tool takes the download URL of exactly this version from the App Store catalogue.
* If the catalogue has none, it falls back, for an app on GitHub, to a `.tar.gz` attached to the GitHub release of the tag, in the app's repository or in `nextcloud-releases/<repo>`.
* For an app below the repository root, see [App diagnostics](App-diagnostics#apps-below-the-repository-root); for an app the server ships, see [App diagnostics](App-diagnostics#apps-the-server-ships).

## Kinds and classes

The tarball is unpacked, `make dist` is run if nothing is staged yet, and the two trees are compared file by file. Every difference has a **kind**:

| Kind | Meaning |
|---|---|
| `shipped-only` | in the tarball, not in the staged tree |
| `staged-only` | in the staged tree, not in the tarball |
| `differ` | in both, with different content |

and a **class**, which separates what every comparison shows from what this app shows:

| Class | Covers | Why |
|---|---|---|
| `signature` | `appinfo/signature.json`, shipped only | only the App Store signs a release |
| `composer-autoload` | `vendor/autoload.php` and `vendor/composer/`, differing | another composer run writes another autoloader for the same packages |
| `sourcemap` | `*.map` | |
| `content` | everything else | the part worth reading |

## Signature

A shipped tree with `appinfo/signature.json` is checked with ncmake's `make integrity-check`, as the server checks an installed app.

* The root is `resources/codesigning/root.crt` of `SERVER_REPO`, fetched for the check and removed after it.
* The result is `integrity-check.json` beside the other analyser results.

| State | Meaning |
|---|---|
| `valid` | hashes, signature and issuer hold; the run shows the **Signed** badge |
| `invalid` | one warning per class and directory, which names its files, folded on the site, and one per problem without a file, with its detail |
| `unsigned` | no `signature.json`: not checked, no finding |

The classes are those of ncmake: `EXTRA_FILE`, `FILE_MISSING`, `INVALID_HASH`, `CERTIFICATE_CN`, `CERTIFICATE_MISMATCH`, `CERTIFICATE_UNTRUSTED` and `INVALID_SIGNATURE`.

## Install of the shipped tarball

`install-test` installs the staged tree. When the shipped tree differs from it in more than the class `signature`, the tarball itself is installed as well, with ncmake's `make install-test TARBALL=<tarball>`: only the shipped bytes show a file the release lacks or references in vain.

* The result is `install-test-tarball.json`, beside `install-test.json`; the site shows both, and the **Installs** badge needs both without a warning.
* With no difference but the signature, the install of the stage stands for the tarball, and nothing more runs.
* A release of the server archive has no tarball of its own and is not installed again.

## Release without a tag

A release the App Store ships from a download no tag of its repository belongs to is listed in `sources.json` with the repository and `tag: null`. Asked for such a version, `gh-nc-appsdiag` measures what ships instead of ending the run.

* The tarball is downloaded over https only and up to `NC_APPSDIAG_TARBALL_MAX_BYTES`, and unpacked beside the checkout.
* `php-compat` reads the unpacked tree, `install-test` installs the tarball as `install-test-tarball`, and a signed tarball goes through `integrity-check`.
* Every other target, the security targets included, needs the source: it is marked **not measurable: no tag**, never passed.
* `summary.json` has `"source": "tarball"`, the download, and no `head`; a run from a tag has `"source": "tag"`.
* The missing tag is a warning of its own, `no-tag`: nobody can rebuild the release from its source.
* The site says the release was measured from the shipped tarball, with no tag.

## Version

The version the `appinfo/info.xml` of the shipped tree declares goes into `release/diff.json` and `summary.json`. The checks read the `info.xml` of the tag, so only this one tells the two cases apart that `version-drift` reports alike:

| Shipped `info.xml` | Meaning |
|---|---|
| declares the release, the tag another version | the tarball was not packaged from the tag as it stands: the version is set when the release is packaged, or the tarball comes from another commit. The tag does not hold the source that ships, a build from the tag declares the other version, and the two cannot be compared file by file |
| does not declare the release | the release ships a wrong version |

## Output

* The console lists the `content` differences in full and counts the rest.
* `release/diff.txt`, `release/diff.tsv` and `release/diff.json` carry every entry (see [[Run results]]).
* The tarball and the unpacked tree are tens of megabytes and can be fetched again, so they are offered for removal afterwards, while the diff files stay.
