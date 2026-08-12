# 04 · The triage agent

Once the logs are in Kibana, somebody has to read them. Nobody was going to.

That's the honest starting point. A pipeline that makes ~500,000 errors a day queryable has
moved the problem, not solved it — the errors are now *available* rather than *addressed*. What
closes the gap is something that reads them every morning and hands the team a short list.

## What it does

```
daily 07:00
  ↓
pull the last 24h of mobile ERRORs from the log store
  ↓
cluster them into signatures, engine-side
  ↓
dedup against durable seen-state          → known and not surging? stop here
  ↓  (new / re-surging only)
rank by novelty × volume × severity, take top ~10
  ↓
investigate: one LLM call, with tools (log history, issue tracker) and prior conclusions
  ↓
blame the culprit commit — only for errors that are plausibly code bugs
  ↓
post a ranked digest to a team chat channel   (or a one-line "all clear")
  ↓
write back: seen-state, conclusions, a run ledger row
```

![The daily digest workflow canvas — 31 nodes in four stage bands](../screenshots/digest-workflow.png)

*The real canvas. Four stage bands left to right; the `anything new?` node is the [dedup gate](05-fingerprinting.md#the-dedup-gate) — one arm carries the whole investigation, the other drops to a two-node all-clear.*

A second workflow, [Ask](09-delivery-and-ask.md), is the pull counterpart: post a question in a
channel and the same brain investigates and replies in-thread, reading and writing the same
memory.

Half a million events become ~361 signatures become a handful of findings. That last collapse is
the whole product.

## Why a visible node graph, not a service

The implementation is a **decomposed workflow graph** in n8n — one node, or a small group, per
stage — rather than a single custom service with the orchestration inside it. As an engineering
choice on the merits, a service would be defensible and probably cleaner to test.

It was the right call anyway, for a reason that isn't technical: the goal included **getting a
skeptical team to adopt automation they didn't ask for.** A graph you can open and watch execute,
node by node, with the data visible at each hop, is a fundamentally different object to a team
than a container that posts messages. When the digest says something wrong — and it will — the
question "why did it say that?" is answered by clicking the node, not by asking the person who
wrote it to check the logs.

The only custom code in the whole platform is the [blame service](07-version-exact-blame.md),
and that exists because of one hard capability gap, not by preference.

Two related boundaries held throughout:

- **No building or testing the app inside the workflow.** "Verify the fix" means triggering the
  existing CI pipeline and polling it. Compiling a Flutter app inside an automation node is a
  road with no end.
- **No repository mirroring.** The blame service touches exactly one repo, read-only, at a
  pinned ref.

## Stage by stage

### 1 · Schedule

Daily, fixed hour, 24-hour window. A morning digest matches how the team already worked and
matched an existing internal convention for daily reports, which is worth more than picking the
theoretically optimal cadence.

### 2 · Pull, scoped

The query is deliberately narrow:

```
app     = <the relay service>            # the k8s service label
log_source = "mobile"                    # exclude the relay's own health chatter
log.level  = "ERROR"                     # WARN is a later iteration
@timestamp >= now-24h
```

Scope is a design decision, not a performance one: including WARN would roughly double the volume
with mostly missing-translation noise, and the signal would drown. At current fleet scale that
filter is the difference between ~515,000 documents and ~955,000.

### 3 · Cluster into signatures

Engine-side, with a text-categorization aggregation and `size: 0` — **zero documents fetched**.
Blast-radius statistics nest under each pattern in the same query. Since the volume ramp a cheap
count and a computed sampling probability run in front of it, so the aggregation always processes
~100k documents and stays inside the query timeout. Details, the fingerprint subtlety, and what
sampling costs you in [05-fingerprinting.md](05-fingerprinting.md).

### 4 · Dedup

The single most important guard in the system. Known and not re-surging → bump the counter and
stop. New or surging → continue.

Without this you have a cron job that re-reports yesterday's issues every morning, which trains
the team to mute the channel inside a week. At that point the platform is worse than nothing,
because it has consumed the team's willingness to be notified.

### 5 · Rank

Score survivors by novelty × volume × severity; take the top ~10. This bounds investigation cost
per run, and — because cost scales with *findings*, not log volume — it's what makes the whole
thing affordable as traffic grows.

### 6 · Investigate

One LLM call for the whole batch, with tools. Full treatment in
[06-research-loop.md](06-research-loop.md).

**Batch the call, don't loop it.** The framework's agent node runs once per input item, so
handing it ten signatures produced ten back-to-back model calls, which promptly hit throughput
throttling on a shared inference profile. Aggregating the ranked set into a *single* item —
`{signature_count, signatures: […]}` — returning an array of findings, fixed the throttling and
was cheaper.

It was also **strictly better output**, which was the surprise. With every signature in one
context, the model merges signatures that share a root cause but were logged at different layers
or phrasings. Observed on real data: three variants of one "already exists elsewhere" condition
at identical blast radius; two phrasings of one network failure; an image-load error and a
downstream null-check on the same path at identical radius. Ten hash-distinct signatures
collapsed to five or six real findings — which is what "a handful of findings" was supposed to
mean all along.

Each finding carries the list of fingerprints it absorbed, so traceability survives the merge.

### 7 · Blame, when it's plausible

Only for errors classified as mobile *code* problems with a findable log literal. Connectivity
failures, device/firmware errors, and backend 5xx get reported with a category and no culprit —
because paging a developer about an installer's WiFi dropping is how a tool loses credibility.
See [07-version-exact-blame.md](07-version-exact-blame.md).

### 8 · Deliver and persist

Ranked digest to a private channel, or a one-line all-clear on quiet days. Then three writes:
seen-state, conclusions, and a run-ledger row. [09](09-delivery-and-ask.md) and
[10](10-supervision.md).

## Cold start

The first run sees everything as new and produces an enormous digest. Two options: seed the
store so current signatures are marked seen, or accept one fat first run.

We did a variant of the first — a one-time **baseline** pass that inventoried the standing
backlog, graded it, blamed what was blamable, cross-referenced existing tickets, and seeded it
all as "seen". Steady state then starts genuinely small, and the baseline doubles as a useful
artifact in its own right: a one-page inventory of what production was actually doing, which
nobody had ever had.

One caution learned the hard way: **whatever you seed, the agent will later treat as
established fact.** A nuance in the baseline's prose — "this ticket is *adjacent* to the bug,
not tracking it" — flattened into a single ticket field on the seeded row, and months later
came back as a confident wrong answer. See [08-state-and-memory.md](08-state-and-memory.md#the-echo-chamber).

## A deterministic floor with an agentic ceiling

The sequencing that lets the thing "decide" without wandering:

1. **Always** run a deterministic baseline for every new signature — first-seen, trend,
   blast-radius, version correlation. Cheap and predictable.
2. **Let the model request more** only when that baseline is inconclusive.
3. Ship fully deterministic first; enable the agentic loop once it has earned trust.

This ordering is worth defending. It means the system has a floor of usefulness that doesn't
depend on the model behaving, and the agentic part is an *enhancement* rather than the load-bearing
element. It also means the first version could ship while the agent-tooling questions were still
open — and they stayed open for a while, for infrastructural reasons that had nothing to do with
the design.

## Tooling: governed, not hand-built

Getting the model to *call* tools was the single most frustrating part of the build, and the
resolution generalizes.

Hand-built HTTP tool nodes failed twice, in two different ways: first on a schema-field
mismatch (the tool node's parameter names differ from the plain HTTP node's, and the model
provider rejects a malformed tool schema outright), then on a framework-internal error when the
model actually tried to invoke one. Both were the *plumbing*, not the concept.

What worked was **governed MCP tools** — server-provided JSON schemas, a canonical tool node,
central auth. Once those were wired, the agentic loop ran first try, and ran well: a four-turn
investigation that pulled 30 days of history to establish an error was long-latent rather than a
new regression, then searched the issue tracker and found the error was already fixed and closed.

The moment that settled the argument for agentic over deterministic: the model issued a query
with a syntax error (a reserved word needing quotes), read the error, and **retried it correctly**.
No deterministic pipeline recovers from its own malformed query.

Two practical notes:

- **Scope tool access explicitly.** Both tool nodes defaulted to exposing everything on their
  server. One malformed schema among ~50 tools fails the entire model call, and a large tool
  catalog bloats context and invites wandering. Select the handful you need.
- **Verify unattended auth separately.** OAuth credentials that work while your session is live
  are not proof they work on a 07:00 scheduled run. Server-side automation generally needs a
  service identity, not a personal one.

## Prompts as versioned files

The system prompt lives in **git**, with a changelog, and is deployed to the live node by a small
sync script that reads the file, pushes it, and verifies what landed.

Rolling back a prompt regression is then `git checkout <rev> -- prompts/... && sync`, which is a
meaningfully different experience from trying to remember what the prompt said last Tuesday. It
also creates the seam for a future where the agent fetches its own prompt dynamically rather than
carrying a static copy.

Prompt text is source code. It has bugs, regressions, and a blame history, and it deserves the
same handling.

---

**Next:** [05-fingerprinting.md](05-fingerprinting.md) — turning half a million events into a few
hundred signatures.
