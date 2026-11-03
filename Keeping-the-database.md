# Keeping the database

> [!TIP]
> **TL;DR:** `gh-stats-db restore` takes the first intact copy from the releases `sampler-db` and `sampler-db-backup`. `gh-stats-db store` checks the database, backs it up, uploads it under a second name and renames it, so a release never holds the only copy.

`bin/gh-stats-db` restores and stores the sampler database wherever a workflow reads or writes it (see [[Sampler workflow]]).

## Restore

`gh-stats-db restore` takes the first copy that downloads, decompresses and passes `PRAGMA integrity_check`, in this order:

1. `downloads.sqlite.zst` in `sampler-db`;
2. `downloads.sqlite.zst.next` in `sampler-db`;
3. `downloads.sqlite.zst.prev` in `sampler-db`;
4. the backups in `sampler-db-backup`, newest first.

* Every copy but the first is taken with a warning that names it.
* It changes no release, so the site build uses it with read access only.

## Store

`gh-stats-db store` writes nothing unless:

* the database passes the integrity check;
* its compressed form decompresses to the same bytes;
* its newest run is not older than that of the restored copy;
* no table holds fewer rows. A table the run thins keeps every series instead.

Then:

1. The database goes to `sampler-db-backup` as `downloads-<UTC time>.sqlite.zst`. The first backup is preceded by the copy it replaces.
2. When the run restored `.next` or `.prev` because `downloads.sqlite.zst` was gone, that asset is renamed back.
3. The database is uploaded to `sampler-db` as `downloads.sqlite.zst.next`.
4. The old asset is renamed to `.prev`, the new one to `downloads.sqlite.zst`, and `.prev` is deleted.
5. The backups are thinned to the newest `SAMPLER_DB_BACKUPS` and the newest of each UTC day for `SAMPLER_DB_BACKUP_DAYS` days.

* An upload counts once the asset is complete and downloads to the same bytes.
* After every call that changes a release, the release is read again and the next step follows from what it holds, so a call that failed after it took effect is not repeated.
* At no point does a release hold the only copy.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `SAMPLER_DB_TAG` | `sampler-db` | the release of the database |
| `SAMPLER_DB_ASSET` | `downloads.sqlite.zst` | its asset |
| `SAMPLER_DB_BACKUP_TAG` | `sampler-db-backup` | the release of the backups, created as a prerelease when missing |
| `SAMPLER_DB_BACKUPS` | `48` | the newest backups that always stay |
| `SAMPLER_DB_BACKUP_DAYS` | `30` | the days for which the newest backup of each UTC day stays besides them |
| `SAMPLER_DB_ATTEMPTS` | `5` | how often a call to GitHub is tried |
| `SAMPLER_DB_CALL_TIMEOUT` | `300` | the seconds after which a call is given up |

## No intact database

A run that stops with `no intact database in the releases sampler-db and sampler-db-backup` found no copy it could use.

Seed the database again as in step 3 of [Setting it up](Sampler-workflow#setting-it-up), with `gh release upload sampler-db` instead of `gh release create` while the release exists.
