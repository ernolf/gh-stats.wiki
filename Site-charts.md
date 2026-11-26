# Site charts

> [!TIP]
> **TL;DR:** tick rows on the start page to put them into the charts above the table. **Shares** is a ring of downloads in a period, **Over time** draws them per hour, day or week.

## Picking the rows

* Ticking rows in the table puts them into the charts above it, in the order they were ticked; **Clear** unticks them all.
* A ticked row counts the release it shows, never its whole line or project: the downloads of several releases add up every update of the same users.
* On the [app page](App-page#releases), releases are ticked in the table of its releases, each a series of its own; the tick of a line ticks the releases of the line with the most downloads. The page has no **Clear**.
* **Split by** divides each row into its asset types.

## Shares

**Shares** is a ring of the downloads in the last 7, 30 or 90 days, in the last year or in total.

* A repository that was not sampled yet when the period began counts from its first sample.
* More than 10 series would repeat a colour, so the rest fold into one slice.

## Over time

**Over time** shows the downloads per hour, day or week, or the downloads in total at the end of each, over the last 7, 30 or 90 days, the last year or since the sampling began, as lines or bars, optionally on a log scale.

* A bucket that would give more than 2500 points over the range is disabled, and a disabled choice moves to the finest one left.
* The first sample of a repository is where its counting begins, not downloads within its bucket.
* Of more than 10 series, the 10 with the most downloads are drawn, and a note below the chart says so.

## Loading

* The downloads of a project are loaded the first time a chart needs them; until they have arrived, the charts drawn before stay.
* Downloads that could not be loaded are named in place of the charts, with **Try again** beside it.
* A rebuild of the site removes the files of the build before it. A page loaded before the rebuild reloads by itself with the same rows ticked, see [after a rebuild](Start-page#after-a-rebuild).
