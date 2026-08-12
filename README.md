<div align="center">

# Mobile Log Triage

**Getting a Flutter app's logs into a central ELK cluster — then building an agent that reads them every morning so nobody has to.**

![Docs](https://img.shields.io/badge/docs-12%20design%20notes-4C6EF5)
![Client](https://img.shields.io/badge/client-Dart%20%2F%20Flutter-38BDF8?logo=flutter&logoColor=white)
![Relay](https://img.shields.io/badge/relay-Java%2021%20·%20Spring%20Boot%203.5-007396?logo=springboot&logoColor=white)
![Agent](https://img.shields.io/badge/agent-n8n%20%2B%20Bedrock-EA4B71?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/license-MIT%20%2F%20CC--BY--4.0-green)

</div>

---

## What this is

A write-up of a two-part production system I designed and built at SolarEdge, on the log
stream of a field-installer mobile app:

1. **A pipeline** that ships the mobile app's operational logs into the same central ELK
   cluster every backend service already feeds — so mobile-side logs are queryable next to
   everything else.
2. **An agent** that consumes that stream: every morning it clusters the last 24 hours of
   errors, discards what it already knows, investigates what's left, blames the culprit
   commit, and posts a ranked digest to the team's chat. A second workflow answers ad-hoc
   questions against the same brain and the same memory.

This repo is the **design and the reasoning**, not the employer's source tree: the
architecture, the decisions with their rationale, the algorithms, sanitized workflow
exports, and the failure modes that cost me a day each. Everything internal — hostnames,
credentials, ticket ids, production log contents, colleagues' names, proprietary source —
has been left out by construction. See [Scope and redaction](#scope-and-redaction).

## Why it's interesting

Mobile logs are a genuinely worse problem than backend logs, and a daily error digest is a
genuinely worse problem than an alerting rule. A few things that fell out of building both:

- **The client is the durability layer, not the server.** The relay is deliberately
  forbidden from being the only place a log line lives. That one constraint removes the
  entire "did we lose logs when the pod died?" class of question — [03-relay.md](docs/03-relay.md).
- **Clustering has to happen in the search engine, not in your code.** Fetching the day's
  errors to group them in JavaScript hits the 10k-document ceiling the moment traffic ramps —
  and then silently reports on a truncated slice. This one stopped being hypothetical on
  4 August 2026, when the production rollout took error volume from ~2,000/day to ~500,000/day
  overnight. An aggregation with `size: 0` took a 253× increase without ever meeting that ceiling,
  because it fetches *nothing*. A **different** wall did appear — the aggregation began exceeding
  Kibana's 120s query timeout — and the remedy was an adaptive sampler in front of it rather than a
  rewrite. Worth reading for the second half: the cost of sampling landed on `cardinality`, not on
  the counts I expected, which means it taxes the *ranking*.
  [05-fingerprinting.md](docs/05-fingerprinting.md#the-ramp-came).
- **Hashing the clusterer's own output is a trap.** Text categorization isn't token-stable
  between runs, so a raw-string fingerprint drifts and yesterday's known issue comes back as
  new. Normalizing before hashing was the fix, and finding out took a re-reported bug in
  production — [05-fingerprinting.md](docs/05-fingerprinting.md).
- **A shared memory between two agents becomes an echo chamber.** One stale ticket
  reference, laundered through a stored conclusion, came back as "independent corroboration"
  and produced a confident, wrong answer. The fix is a rule about what counts as a *second*
  signal — [08-state-and-memory.md](docs/08-state-and-memory.md).
- **Blame is only meaningful at the version the user actually ran.** Blaming `main` gives
  you the wrong commit for anyone on an older build; a shallow clone attributes everything
  to the tip — [07-version-exact-blame.md](docs/07-version-exact-blame.md).
- **Answering in a chat thread can make the platform answer itself.** Posting a reply
  mutated the message the trigger was watching, which fired the trigger again — an infinite
  loop, live, four replies deep — [09-delivery-and-ask.md](docs/09-delivery-and-ask.md).

## The thing itself

![The daily digest workflow canvas — 31 nodes across four stage bands](screenshots/digest-workflow.png)

The daily digest, as it actually runs: scan and cluster → dedup and gate → investigate → deliver
and persist. The `anything new?` node in the middle is the gate that makes the whole thing
tolerable to a team; one arm carries the full investigation, the other drops to a two-node
all-clear. The interactive [Ask](screenshots/ask-workflow.png) graph is the mirror image.

![The supervision and spend dashboard](screenshots/dashboard.png)

And the layer that made it defensible: what ran, who asked, whether it's healthy, what it cost.
Rendered here from [synthetic sample data](examples/) — the page is
[openable](dashboard/index.html).

## Shape of the thing

```
┌── the pipeline ─────────────────────────┐  ┌── the agent ────────────────────────┐
│                                         │  │                                     │
│  Flutter app                            │  │  daily 07:00                        │
│    LogShipper (batch · queue · retry)   │  │    ↓                                │
│      ↓ HTTPS POST, batched JSON         │  │  cluster 24h of errors → signatures │
│    Java relay                           │  │    ↓                                │
│      validate · authenticate · tag      │  │  dedup against durable seen-state   │
│      ↓ structured JSON on stdout        │  │    ↓                                │
│    log collector → Logstash → ES        │  │  investigate (LLM + log/issue tools)│
│      ↓                                  │  │    ↓                                │
│    Kibana ─────────────────────────────────▶  blame the culprit commit           │
│                                         │  │    ↓                                │
└─────────────────────────────────────────┘  │  ranked digest → team chat          │
                                             │  + ad-hoc Q&A on the same memory    │
                                             └─────────────────────────────────────┘
```

Full diagrams: [diagrams/](diagrams/).

## What the numbers looked like

Useful for calibrating whether any of this applies to you:

Measured on **12 Aug 2026**, eight days after the production rollout:

| | |
|---|---|
| **What the whole thing does** | Turns **515,458 errors a day into a digest you read in five minutes** — about **90,000:1**, or 99.999% of the noise removed, for roughly **$3 a month** |
| Mobile `ERROR` volume | **~500,000/day** — 515,458 in the last 24h, ~3.0 M since the 4 Aug ramp |
| The week before the ramp | **~2,000/day.** The rollout multiplied error volume ~253× overnight |
| Events → signatures | ~515,000 events → **361 signatures** in 24h. Top 10 cover 67% of events, top 50 cover 94% |
| Fleet behind it | ~6,800 installers · ~8,700 devices · ~16,700 sessions per day |
| Level policy | Production ships `WARN`+, so mobile `INFO` is **zero** by design. When a staging device shipped every level, 99.75% of it was `INFO` (96% of that one network category) — which is what settled the policy |
| Cost per digest run | ~$0.07–0.15 in model tokens, **unchanged by the 253× jump** — the batched call is bounded by top-N findings, not by log volume. That is ~$0.0000002 per error triaged |
| Time to blame a log literal | ~65 ms `git grep` across the tree, against a warm blobless clone |

The row worth dwelling on is the ramp. The design was built for a volume step that hadn't
happened yet; it happened on 4 August, and the two decisions made *because* of it — clustering in
the search engine and bounding the model call by findings rather than by events — are why absorbing
it cost **one extra node** rather than a rewrite. It did cost that node: a query-time ceiling
appeared behind the document ceiling, and an adaptive sampler now runs in front of the clustering.
Both the win and its asterisk are in
[05-fingerprinting.md](docs/05-fingerprinting.md#but-a-different-ceiling-did-bite).

> Figures above are log-store measurements taken on 12 Aug 2026. The findings-per-run and
> per-run cost numbers date from the July operating period and were not re-measured for this
> write-up; the *bound* on them is structural, but treat the exact values as of July.

## The documents

| # | Doc | What's in it |
|---|-----|--------------|
| 01 | [Pipeline overview](docs/01-pipeline.md) | End-to-end architecture, and why a relay had to exist at all |
| 02 | [The log shipper (client)](docs/02-log-shipper.md) | Hooking a logger, the recursion guard, the offline queue, flush triggers, retry layering, idempotency keys, remote config |
| 03 | [The relay (server)](docs/03-relay.md) | "Stateless-ish", the acknowledgement contract, stdout-as-transport, and an auth model that broke on a real device |
| 04 | [The triage agent](docs/04-triage-agent.md) | The whole graph, stage by stage, and why it's a visible node graph rather than a service |
| 05 | [Fingerprinting and dedup](docs/05-fingerprinting.md) | Engine-side clustering, the normalize-then-hash fingerprint, the surge test |
| 06 | [The research loop](docs/06-research-loop.md) | Source layers as perspectives, pre-committed verification, the two-signal rule, budgets and stall guards |
| 07 | [Version-exact blame](docs/07-version-exact-blame.md) | Log literal → file → line → commit → ticket, at the tag the user ran |
| 08 | [State and memory](docs/08-state-and-memory.md) | Two tiers of state, three tables, the shared case-file, and how it became an echo chamber |
| 09 | [Delivery and Ask](docs/09-delivery-and-ask.md) | The digest card, the all-clear heartbeat, the interactive path, and the notification loop |
| 10 | [Supervision and spend](docs/10-supervision.md) | A run ledger, recovering token counts the framework hides, estimate-then-reconcile costing |
| — | [Decisions](docs/decisions.md) | The decision log: what was chosen, what it superseded, and what it cost |
| — | [Glossary](docs/glossary.md) | Event / Signature / Finding / Known issue, and the confidence ladder |

## Also here

- **[workflows/](workflows/)** — sanitized n8n exports of both workflows plus the data-table
  schemas. Import-ready once you fill in the placeholders; see
  [workflows/README.md](workflows/README.md).
- **[examples/](examples/)** — synthetic, schema-faithful sample rows for each store, so the
  data model is legible without any real log content.
- **[diagrams/](diagrams/)** — architecture and graph diagrams (SVG, readable in light and dark).
- **[screenshots/](screenshots/)** — the two workflow canvases and the dashboard, with a note on
  exactly what was redacted from each and how.
- **[dashboard/](dashboard/)** — the supervision page rebuilt as one self-contained file over the
  synthetic data. No build step, no dependencies, hand-rolled SVG charts.
- **[deck/](deck/)** — a single-file HTML deck covering the platform end to end.

Both the deck and the dashboard are live, no clone required:

| | |
|---|---|
| **The deck** | https://eyalshahaf.github.io/mobile-log-triage/deck/ |
| **The dashboard** | https://eyalshahaf.github.io/mobile-log-triage/dashboard/ |
| **Landing page** | https://eyalshahaf.github.io/mobile-log-triage/ |

## Scope and redaction

Built at SolarEdge; published as a personal write-up with the employer's specifics removed.
Concretely, none of the following appears anywhere in this repo: internal hostnames or
endpoints, credentials or credential identifiers, chat channel or tenant identifiers, issue
tracker keys and links, production log contents, customer or site identifiers, proprietary
source code or file paths, and colleagues' names. Where a real value mattered to the
explanation it's replaced with a placeholder like `logs-*` or
`https://kibana.internal.example.com`.

Redaction was done as a program with a test rather than a careful read-through — a
substitute-then-verify pass over the workflow JSON, and a 16-category scan of the whole tree that
fails on any surviving marker. That's what caught three data-table ids and a project id hiding in
resource-locator fields after the first pass looked clean. The screenshots got the same treatment
by pixel measurement rather than by eye; [screenshots/README.md](screenshots/README.md) records
what came out of each.

The system-level facts that remain — that a mobile app ships logs to a central ELK cluster
through a Java relay, and that an n8n workflow triages them — are architecture, not secrets.
The engineering is the point; the infrastructure it happened to run on is not.

## License

Code and configuration under [MIT](LICENSE). Prose and diagrams under
[CC BY 4.0](LICENSE#documentation). Attribution welcome, not required.
