# Query output

> [!TIP]
> **TL;DR:** `--by` picks one row per asset, release, major, repository or owner. `--sort-by=<column>[:asc|desc],...` orders them. `--max-minor` and `--max-patches` thin the version tree, `--sanitize-tags` shortens the displayed tags.

These options belong to [`gh-stats`](Querying).

## Grouping: `--by`

By default every row is one release, with the counted assets summed up. The `owner` column shows `host/owner` for a repository on a Forgejo or Gitea host, so the hosts stay apart. `--by` picks another level:

| `--by=` | One row per |
|---|---|
| `asset` | release asset |
| `tag` | release, the same as the default |
| `major` | major version of a repository |
| `repo` | repository |
| `owner` | owner |

## Sorting: `--sort-by`

```
--sort-by=<column>[:asc|desc][,<column>[:asc|desc]]...
```

* The leftmost column is the primary key.
* The columns are `owner`, `repo`, `tag`, `published`, `major`, `asset` and `downloads`, as far as they exist at the chosen `--by` level: `published` only at release and asset level, `tag` not with `--by=owner`, `repo` or `major`.
* Without a direction, `downloads` and `published` sort descending and every other column ascending.
* Without `--sort-by` the order is `downloads:desc`, and unless `downloads` is one of the keys it is added as the last one, so equal rows keep a stable order.
* `tag` sorts by version, not as text: `v10` comes after `v9`, and any text in front of the version (`helm-chart-13.2.1`) is ignored.
* `owner`, `repo` and `asset` sort without regard to case.

## Thinning the version tree

An app maintained for several Nextcloud versions at once produces dozens of tags, most of them old patch releases. Two options prune that tree without hiding which branches exist:

| Option | Keeps | Example |
|---|---|---|
| `--max-patches=<n>` | the `<n>` newest patch releases of each minor series | at `4`, the `v5.10.x` line shows `.10`, `.9`, `.8`, `.7` and stops |
| `--max-minor=<n>` | the `<n>` newest minor series of each major version | at `2`, `v5.10.x` and `v5.9.x` remain and `v5.8.x` drops out |

* Together they give a compact overview: the newest minor branches, each with its newest patches.
* "Newest" is by version, not by date, so a late backport does not push an old series to the top.
* Both work only where there are releases to thin, that is at the default level and with `--by=tag` or `--by=asset`; with `--by=owner`, `repo` or `major` they are rejected.

## Shorter tags: `--sanitize-tags`

Some maintainers put a word in front of the version in their tag: `atrium-secureshare-v0.0.2`, `nc-v0.3.30`, `nextcloud-9.2.5`, `Release-4.4.0`. Sorting copes with that, but the `tag` column gets wide. `--sanitize-tags` shortens the displayed tag:

* `PREFIX-v<version>` becomes `v<version>` for any prefix, since the `v` marks where the version starts: `nc-v0.3.30` becomes `v0.3.30`.
* `PREFIX-<version>` becomes `<version>` only when the prefix is the owner or the repository name, ignoring case, or a known word (currently `Release`): `nextcloud-9.2.5` in an owner `nextcloud` becomes `9.2.5`.
* Anything else stays as it is. `helm-chart-13.3.1` in `nextcloud/all-in-one` is neither a `v` form, nor the owner or repository, nor a known word, so it is unchanged.

Only the display changes. Sorting, grouping and `--tag=` always work on the full tag, so to match `--tag=atrium-secureshare-v0.0.2`, simply leave the option out and the full tag is shown again.
