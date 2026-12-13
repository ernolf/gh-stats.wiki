# Glossary

> [!TIP]
> **TL;DR:** the terms this wiki uses, each with a short meaning and the page that explains it.

| Term | Meaning | Page |
|---|---|---|
| **A**, **E**, **D** | the letters of the column **Enabled**: always enabled, enabled by default, disabled by default | [Start page](Start-page#shipped-apps) |
| abandoned | a package that ships with a release and that `deps-audit` names as abandoned by its maintainers | [Checks and findings](Checks-and-findings#abandoned) |
| API budget | the 5000 REST API requests per hour of a GitHub account, shared by every tool logged in as it | [Scheduling](Scheduling#the-api-budget) |
| archive counter | the downloads of the source archives of a release that a Forgejo host counts, sampled as the assets `archive/<tag>.zip` and `archive/<tag>.tar.gz` | [Data model](Data-model#asset) |
| bare owner | a target that names only a user or an organisation; the sampler expands it to all its non-archived repositories | [[Configuration]] |
| baseline | the first sample of an asset, which holds the whole count from before sampling began and is never drawn | [[Time series and charts]] |
| bucket | one slice of an interval in `--table` and `--plot`, holding the downloads per hour within it | [[Time series and charts]] |
| catalogue | the App Store's `apps.json`, with the releases the platform lists add, and `appapi_apps.json`, kept in the release `catalogue` | [[Monitoring the App Store]] |
| change-only series | `samples` and `repo_stats` store a row only when a value changed; a missing row means "unchanged" | [[Data model]] |
| Checks | the count of the warnings the ncmake analysers found in the release a row shows | [[Checks and findings]] |
| complete run | a run that holds every result its `summary.json` lists and none of the findings `STALE_FINDINGS` names | [[Catalogue workflow]] |
| data branch | the branch `data`, one commit without history, holding the extract and the results of the measurements | [[Architecture]] |
| development repository | the repository an app is developed in when a release of it is downloaded from another one | [Release sources](Release-sources#finding-the-development-repository) |
| drop-in | a `*.json` in `/etc/gh-stats/targets.d/` whose targets are appended to the main list | [[Configuration]] |
| ExApp | an AppAPI app of `appapi_apps.json`; ncmake does not build it, so it is never measured | [[App page]] |
| extract | `catalogue/releases.jsonl` on the branch `data`, one sorted line per release of the catalogue | [[Catalogue workflow]] |
| finding | a warning of a security target, named `<target>:<id>`, followed by `:<file>` where it names a file | [[Security findings]] |
| forge | the software a git host runs, `github`, `gitea` for Forgejo and Gitea, `gitlab` or `bitbucket`, which decides the path of the source tree at a tag | [Release sources](Release-sources#finding-the-forge) |
| found owner | an owner the code search of GitHub has named, kept in `found` of `unlisted.json` and scanned for unlisted apps | [Unlisted apps list](Unlisted-apps-list#the-code-search) |
| history scan | the scan of the whole history of an app with `secrets-audit`, made once by a run of `master` | [Security findings](Security-findings#the-history-scan) |
| interval | every `<when>` but `now`, `days` and `repo-stats`; it reports the downloads within it, not the totals | [[Querying]] |
| measurement | a build and check of an app version with ncmake through `gh-nc-appsdiag` | [[Measure workflow]] |
| nightly | an App Store upload that is never stable and is replaced under the same version | [Start page](Start-page#release-lines) |
| overdue | the stage of a reported finding whose deadline has passed and that is not fixed | [Security findings](Security-findings#the-stages-of-a-finding) |
| placeholder id | an id with a character other than a letter, a digit, `-` and `_`, as `{{app_id}}` in the `info.xml` of a template, which a generator fills in; such an app is not measured | [Start page](Start-page#apps-outside-the-app-store) |
| platform list | `platform/<version>/apps.json` of the App Store, every release that runs on one server version; names the releases `apps.json` leaves out | [[Platform lists]] |
| pre-release | a release flagged as one by its host, or with a pre-release version or tag | [Start page](Start-page#release-lines) |
| private copy | the copy of the whole site with the decrypted security results, which `gh-stats-security-site` keeps for the site maintainer | [[Private site copy]] |
| project | the repositories that publish one app or one piece of software, one row on the start page | [Start page](Start-page#projects) |
| release asset | a file attached to a release on GitHub, Forgejo or Gitea, whose download counter the sampler reads | [[Data model]] |
| release comparison | the file by file comparison of the App Store tarball with the one `make dist` builds | [[Release comparison]] |
| release line | the major.minor of a version; a project has one per major.minor | [Start page](Start-page#release-lines) |
| restrictable | whether the server can restrict an app to groups | [Start page](Start-page#cannot-be-restricted-to-groups) |
| run (sampler) | one pass of `gh-release-sampler`, recorded in the table `runs` | [[Data model]] |
| run (measurement) | one run directory of `gh-nc-appsdiag` with its `summary.json` and results | [[Run results]] |
| scope | the input of the measure workflow that picks the apps to measure without `versions`: `appstore`, `shipped`, `unlisted` or `all` | [Measure workflow](Measure-workflow#inputs) |
| security targets | the targets whose findings show where an app can be attacked; they write their output only encrypted | [[Security findings]] |
| shipped app | an app the Nextcloud server ships in its archive | [[Shipped apps list]] |
| site database | the SQLite file `gh-stats-site-db` builds for the site | [[Site build]] |
| sources | `sources.json`, the repository and tag of each release that is no release asset, and the development repositories | [[Release sources]] |
| stages | confirmed, reported, fixed and overdue, the steps a security finding goes through | [Security findings](Security-findings#the-stages-of-a-finding) |
| stale finding | a finding an analyser no longer reports, listed in `STALE_FINDINGS`; a run that still carries one is measured again | [Architecture](Architecture#repository-variables) |
| target (list entry) | an entry of the target list: a bare owner, an `owner/repo` or a `host/owner/repo` | [[Configuration]] |
| target (make) | an ncmake target a run of `gh-nc-appsdiag` offers, such as `reuse` or `deps-audit` | [[Diagnostic targets]] |
| tool | a template or developer tool, a repository `UNLISTED_TOOLS` names, listed in the tab **Tools** | [[Unlisted workflow]] |
| unlisted app | a Nextcloud app that is neither in the App Store catalogue nor shipped by the server | [[Unlisted apps list]] |
