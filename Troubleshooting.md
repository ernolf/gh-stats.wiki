# Troubleshooting

> [!TIP]
> **TL;DR:** Find the symptom in the table below and jump to its section. Most gaps in the numbers come from the API budget; a hanging machine points to an out-of-tree kernel module in the network path.

| Symptom | Section |
|---|---|
| A repository answers 404, or was renamed | [A target is gone or was renamed](#a-target-is-gone-or-was-renamed) |
| `hosts without a Forgejo or Gitea API` | [A host is reported without a Forgejo or Gitea API](#a-host-is-reported-without-a-forgejo-or-gitea-api) |
| A gap in the numbers, then a jump | [The numbers show a gap, then a jump](#the-numbers-show-a-gap-then-a-jump) |
| `ERROR: ... not found - has the sampler run yet?` | [ERROR: ... not found - has the sampler run yet?](#error--not-found---has-the-sampler-run-yet) |
| The machine hangs during a sampler run | [The machine hangs during a sampler run](#the-machine-hangs-during-a-sampler-run) |
| A chart is too wide | [A chart is too wide](#a-chart-is-too-wide) |
| A chart still shows old data | [A chart still shows old data](#a-chart-still-shows-old-data) |
| The App Store no longer answers | [The App Store no longer answers](#the-app-store-no-longer-answers) |

## A target is gone or was renamed

Nothing breaks. A repository that was deleted or made private answers 404; the sampler carries on with the rest. An explicit `owner/repo` entry for it, including one that comes from the App Store catalogue, is listed under `repositories not found (404):` at the end of every run until the entry goes from the list. The run does not fail for it. Under a bare owner it simply drops out of the listing. Its rows already in the database stay, and since no new sample arrives, its last value carries on unchanged in every query.

A request that got a server error (5xx) or no answer is repeated a few times, and so is one GitHub answers with 401: now and then it refuses a few requests of a run while the others with the same token succeed. One that still fails is listed under `<n> API requests got a server error, no answer or a 401 of GitHub, the next run asks again:` and does not fail the run either. A token GitHub refuses fails the run before the first request, when the sampler reads its API budget. Only a request with any other answer than 200, 304, 404, a server error or a 401 of GitHub makes it exit 1.

The sampler stores every repository under the name the target list gives it. The host redirects the old name of a renamed repository, so an entry under the old name goes on working, and the sampler records the current name in the table `repos` (see [[Data model]]). `gh-stats` keeps the two names apart: once the entry or a bare owner switches to the new name, a series of its own starts there. The [[Web interface]] counts both under the current name, the rows of the old name filling in what the new one lacks.

## A host is reported without a Forgejo or Gitea API

`hosts without a Forgejo or Gitea API, their repositories are not sampled:` lists a host of a `host/owner/repo` target that did not answer `https://<host>/api/v1/version` as Forgejo and Gitea do: it runs another forge, is down, or hides its API behind a bot check. Its repositories are left out of the run, which goes on with the rest and does not fail. The next run asks the host again.

## The numbers show a gap, then a jump

The most likely cause is the API budget. A run that the remaining budget does not cover is skipped and reports `skipped: ...`; a budget that runs out during a run leaves the remaining repositories without an answer, and the run lists them at the end. Either way they read as unchanged until their next successful sample, which then carries the whole difference. The sampler's output, in the journal with the cron job from [[Scheduling]], shows which happened. Check the budget:

```sh
gh api rate_limit --jq '.resources.core | "\(.remaining)/\(.limit), reset \(.reset | todate)"'
```

If it is regularly close to zero, run the sampler less often, shorten the target list, or move other tools off the account. [[Scheduling]] shows how to estimate the cost of a run.

## `ERROR: ... not found - has the sampler run yet?`

`gh-stats` did not find the database. Either the sampler has not completed a run yet, or the two tools look in different places: `gh-stats` does not derive the path from `GH_STATS_DIR`. Set `GH_STATS_DB` for both, best in [`gh-stats.env`](Configuration#variables).

## The machine hangs during a sampler run

Every API request is its own HTTPS connection, and expanding whole owners turns a run into a burst of many short-lived connections. That is harmless in itself, but it can bring out a latent bug in an **out-of-tree kernel module in the network path**, such as a netfilter hook that does work per connection or per packet. Such modules taint the kernel and do not always keep up with the internals of the running kernel, and a sudden churn of connections is exactly the load that exposes their bugs.

One confirmed case is [`netatop`](https://www.atoptool.nl/netatop.php), the per-process network add-on of `atop`. During a sampler run it caused a `general protection fault` in the context of the `gh` process, froze the kernel and took the machine down until a manual reset. The sampler was the trigger, not the cause.

The same risk applies to other out-of-tree traffic accounting modules, to antivirus, EDR, VPN or DPI agents with a netfilter component in the kernel, and to out-of-tree network drivers under load. The in-tree netfilter (`nf_conntrack`, `nftables`, `iptables`) is not in this class. The worst a burst does there is fill the connection tracking table (`nf_conntrack: table full, dropping packet`), which is a matter of sizing, not a fault.

To check a host:

```sh
cat /proc/sys/kernel/tainted
lsmod
```

A non-zero taint value means some module taints the kernel; look in `lsmod` for anything in the network path that is not part of the kernel.

If you need per-process network statistics, use the eBPF-based successor **`netatop-bpf`**, which needs no kernel module and does not taint the kernel. Otherwise remove or blacklist the offending module, or keep the target list and the sampling frequency modest.

## A chart is too wide

Every bucket is one column, and with `--by` every bucket holds one bar per group plus a gap. Widen the bucket (`--plot=6h` instead of `--plot=1h`), shorten the range, or narrow the selection. The result is cached, so the same call after widening the terminal returns at once; see [[Time series and charts]].

## A chart still shows old data

`--table` and `--plot` results are cached for 15 minutes by default, and a relative range like `3d` is frozen for that time. Add `--no-cache`, or lower `GH_STATS_CACHE_TTL`.

## The App Store no longer answers

The App Store bans an IP address for an hour when its catalogue is fetched too often. `gh-nc-appstore-targets` keeps using its cached copy in that case and tries again on its next run. Fetch at most a few times a day, or switch to the `appdata` or `ebtb` source, which make no requests at all; see [[Monitoring the App Store]].
