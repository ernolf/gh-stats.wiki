# Web interface

> [!TIP]
> **TL;DR:** [ernolf.github.io/gh-stats](https://ernolf.github.io/gh-stats/) is a static site. The browser loads one SQLite database and answers every view with a query against it. The start page lists the projects in tabs, each app has a page of its own, and a workflow rebuilds the site after every sampler upload.

The site shows the series the [sampler workflow](Sampler-workflow) collects.

* It is static and has no server side.
* The browser loads one SQLite database and answers every view with a query against it, through [sql.js](https://github.com/sql-js/sql.js), SQLite compiled to WebAssembly.

## Pages on the web interface

| Page | What it covers |
|---|---|
| **[[Start page]]** | projects, tabs, marks, filters, release lines, columns, the settings kept across a reload |
| **[[Checks and findings]]** | the columns Abandoned, Endpoints, Class loader, Unreferenced routes, Checks and Security and the findings of a version a click on them opens |
| **[[Site charts]]** | Shares and Over time above the table |
| **[[App page]]** | the page of each app at `#app/<app id>` and of the server at `#server` |
| **[[Site build]]** | how the site is built, why the database is loaded whole, `gh-stats-site-db` |
| **[[Shipped apps list]]** | `gh-nc-shipped`, the apps the server ships |
| **[[Unlisted apps list]]** | `gh-nc-unlisted`, the apps outside the App Store and the server |
