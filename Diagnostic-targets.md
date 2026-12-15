# Diagnostic targets

> [!TIP]
> **TL;DR:** a run of `gh-nc-appsdiag` offers the ncmake targets below one by one. Most of them write a JSON result beside the log. The targets whose findings show where an app can be attacked run apart, as the [[Security findings]] targets.

## The targets

| Target | What it answers |
|---|---|
| `help` | which targets ncmake offers for this app |
| `consistency-audit` | whether the files of the app agree with each other, for instance the version in `info.xml` and `package.json`, or the PHP and Node versions named in several places |
| `reuse` | whether every file carries licence and copyright information, as the [REUSE](https://reuse.software/) specification asks |
| `changelog-lint` | whether the App Store finds this release in the changelog: `CHANGELOG.md` under exactly that name, a section for the version, translated `CHANGELOG.<code>.md` with a code the store reads |
| `lint-agents` | whether a coding agent can use the files written for it: each skill against the Agent Skills specification, the relative links, the Claude Code stubs, and the markdownlint rules that matter to an agent |
| `lint-containerfiles` | what hadolint finds in the Containerfiles and Dockerfiles |
| `lint-markdown` | what markdownlint finds in the Markdown files, without the files for coding agents |
| `lint-php-syntax` | whether every PHP file passes `php -l`, once per PHP version: those of a `.php-version` in the checkout, else the default of ncmake |
| `lint-shell` | what shellcheck finds in the shell scripts |
| `lint-version` | whether `package.json`, `composer.json` and `package-lock.json` state the version of `appinfo/info.xml`, as the lint-version workflow of ncmake-workflows checks |
| `lint-vue-imports` | which files import from the root of `@nextcloud/vue` instead of the path of a component |
| `lint-web` | what ESLint, Stylelint and html-validate find in an app without a `package.json`, as the lint-web workflow of ncmake-workflows does |
| `lint-yaml` | what yamllint finds in the YAML files |
| `l10n-lint` | which source strings the Nextcloud translation team would reject in its review before the first Transifex sync |
| `build` | builds the app with ncmake |
| `deps-audit` | which of the dependencies that ship are abandoned, and under which licences they ship |
| `build-audit` | why the bundle is the size it is: what in the bundler config, `package.json` and `src/` costs bytes in the delivered build |
| `bundle-report` | what a browser downloads when a page of the app opens |
| `build-verify` | whether the build output in the checkout comes from the source beside it; it builds the app twice in a scratch tree and compares |
| `php-compat` | whether the dependencies and the shipped PHP files work on the PHP floor of the app and on the newest PHP its highest declared server runs on, each checked in its own container |
| `install-test` | whether the staged app enables on a real Nextcloud server, the lowest and the highest major it declares, and whether the server then answers its pages without a server error and logs no error that names the app; then the app's PHPUnit suite runs on the same servers |
| `runtime-audit` | whether what the app registers works on the same servers: every route, command, background job, setup check, settings page, the capabilities and WebDAV, with the log of the server read for each step |
| `dist` | stages the file set that would ship under `build/stage/<app_id>/` and packs it into a tarball |

In any ncmake checkout, `make help` lists the targets and `make help-<target>` describes one in full.

## JSON results

* `consistency-audit`, `build-audit`, `bundle-report`, `changelog-lint`, the `lint-*` targets, `l10n-lint`, `deps-audit`, `build-verify`, `php-compat`, `install-test` and the [signature check](Release-comparison#signature) `integrity-check` run once with `JSON=<file>`: each prints its report as usual and writes the machine-readable result beside the log in the same run.
* `reuse` cannot do both in one run, so it runs a second time with `ARGS=--json` for the file, but only when the first run linted: every lint ends in a `# SUMMARY` section.
* Without that section, the REUSE tool never got to the files, because the app is not set up for REUSE, the app check stopped the target or the tool refused its configuration. The log then says so in an `appsdiag:` line with the line the run stopped with, and there is no `reuse.json`.

## Special runs of a target

* **`build-verify --fresh`.** When `build` ran before `build-verify` in the same run and exited 0, `build-verify` also gets `--fresh`: from the files alone it cannot tell an ignored output that `make build` just wrote from a stale one.
* **`build-audit PROVE=1`.** Where a known defect of the toolchain leaves the source maps of the build short, it also builds a copy of the checkout with the versions that fix the defect and says whether that build succeeds and fixes the maps. The copy builds only where a defect applies, and the sizes of the run stay those of the app's own build.
* **`install-test PHPUNIT=1`.** The checkout carries the tests, the PHPUnit configuration and the dev dependencies the staged tree leaves out, so the app's PHPUnit suite runs on each server after the install. An app without a PHPUnit configuration has no suite, which is an `info` finding and no failure. The shipped tarball carries no tests, so `install-test-tarball` runs without.
* **`l10n-lint` only with `.tx/config`.** Only an app set up for the Transifex sync goes through the review of the translation team. Without `.tx/config` the target is skipped with that reason, which `summary.json` keeps as `json_skipped`, and the image of the translation bot does not run.
* **`deps-audit NO_ADVISORIES=1`.** The results of a run are public, and a published vulnerability of a package that ships would be named there before the app has a release with the fix. The abandoned packages and the licences stay, and every result carries the note that the advisories were not checked.

## Order

* The linters read the tracked files and run before the build.
* `deps-audit` runs after it, since it reads `composer.lock`, which `make build` writes in an app that does not commit it.
* `install-test` follows `php-compat`: it installs what the build staged.
* `secrets-audit`, `lint-actions`, `lint-actions-security`, `php-audit` and `runtime-audit` are not among them, since their findings show where an app can be attacked, `runtime-audit` a route that answers without credentials; they run among the [security targets](Security-findings#the-security-targets), which keep the findings that show no such place public.

## Changing the lists

| Variable | Sets |
|---|---|
| `NC_APPSDIAG_TARGETS` | the offered targets and their order |
| `NC_APPSDIAG_CLEAN_TARGETS` | the clean-up targets |
| `NC_APPSDIAG_TARGETS_ASK` | the targets that need an explicit yes |
| `NC_APPSDIAG_JSON` | which results are kept as JSON |
| `NC_APPSDIAG_JSON_RERUN` | which of those run a second time for it |

Release and deploy targets are not offered by default, since they act outside the checkout. The defaults are in [[App diagnostics variables]].
