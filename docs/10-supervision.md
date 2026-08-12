# 10 · Supervision and spend

A read-only window onto the platform: what ran, who triggered it, whether it's healthy, and what
it costs. This is the layer that turns invisible plumbing into something you can show, trust, and
budget for — which is what determines whether it survives its first quarterly review.

![The supervision and spend dashboard](../screenshots/dashboard.png)

*Rendered from the [synthetic sample data](../examples/) — open the live page at [`dashboard/index.html`](../dashboard/index.html).*

## What it answers

- How many runs today and this week, split by kind (scheduled digest vs. interactive question)?
- **Who** asked each interactive question, and what did the agent conclude?
- Spend per day, week, month.
- Health: success vs. error rate, latency, time since last digest, tool-call counts.
- What has the platform *learned* lately — recent conclusions from the shared case-file.

That third-from-last one is the reason to build it at all. An automation nobody can see is an
automation nobody defends.

## Two sources, joined on execution id

The design question is where the numbers come from, and the answer is "both places, for different
reasons."

**Source 1 — the run ledger (`triage_runs`), written by the workflows.** One row per run, holding
the *business* context the raw execution record doesn't have:

```
workflow · exec_id · kind (digest|ask|ask-reply) · fired_by · status
new_count · surging_count · finding_count · note · thread_ref · created_at
```

**Source 2 — the automation platform's executions API, read by the backend.** For each execution
id, the *technical* truth derived from the run data: token counts, tool-call counts, duration,
status, and trigger mode.

**Why not just write tokens into the ledger?** Because the platform's agent node **hides token
usage** — it isn't exposed to downstream nodes. The usage lives only in the model sub-node's run
data, which a downstream code node can't reliably reach. The executions API *can* reach it.

So: the workflow logs the business event cheaply, and **the backend owns all token and cost
arithmetic.** That split is better than the alternative anyway — it keeps the workflow simple and
puts the math in one place where a rate change is a one-line edit.

Two details that bite:

- **Sum across every model invocation.** An agent loops, so one run contains N model calls. Read
  the estimate from each and sum; taking the first or last gives you a number that's wrong by a
  factor of the loop count. A four-call digest run came to ~19.4k in / 1.2k out.
- **Don't trust the in-workflow trigger-mode variable.** It reported "schedule" for a manual
  UI-triggered run. The execution record's own mode field is authoritative. So the ledger records
  the run *kind* — a semantic the workflow knows — and the backend derives *automatic vs. manual*
  from the execution. Two different questions that look like one.

**Persist what you compute.** The platform prunes old executions, so the backend writes computed
per-execution metrics to its own small SQLite on a periodic sync. The dashboard then never depends
on an execution still existing. Retention windows are somebody else's decision and can change
without telling you.

## Costing: estimate, then reconcile

```
cost = input_tokens × rate_in + output_tokens × rate_out   (+ cache reads at ~0.1× input)
```

Three things to get right:

**Label estimates as estimates.** The platform's token number is its own *estimate*, not the
provider's billing record. Every figure in the UI says so. A dashboard that presents an estimate
as a bill will eventually be contradicted by finance, and then nobody believes the rest of it
either.

**Store the rate as one documented constant.** Regional pricing differs from base pricing (~10%
in this case), rates change, and cache-read pricing is a different multiplier. One constant with a
comment beats the same number inlined in four places.

**Reconcile monthly against the provider's actual cost reporting** and calibrate the constant.
Estimate-then-reconcile is the standard pattern here and it's the honest one: you get a live
number continuously and a true number periodically, and the gap between them is itself
information.

For scale calibration: total spend across the platform's life was **single-digit dollars**, and
per-run cost was cents. The dominant cost driver is the **number of findings**, not log volume —
which is why the top-N bound in [05](05-fingerprinting.md#ranking) is a cost control as much as a
product one.

That claim got a real test. On 4 August 2026 the production rollout multiplied log volume ~250×
([05](05-fingerprinting.md#the-ramp-came)). Because the batched model call receives the ranked
top-N and nothing else, the per-run token cost is structurally unaffected — the clustering that
absorbs the volume happens in the search engine, for free. **If your cost scales with log volume,
you have put the model somewhere it shouldn't be.**

(The spend figures here are from the July operating period. The structural argument above survives
the ramp by construction; the exact dollar values were not re-measured for this write-up.)

## The implementation

Deliberately thin: a small FastAPI service and one HTML page.

```
n8n_client.py   read-only API client (stdlib urllib)
metrics.py      sum token estimates across model calls → tokens, cost, latency, tool calls
store.py        SQLite (WAL), incremental upsert by execution id, summary + series queries
sync.py         periodic poller
router.py       /api/v1/dashboard/{summary,runs,insights}
page.py         one embedded HTML page
```

**Zero new runtime dependencies** beyond the web framework — `urllib` and `sqlite3` are in the
standard library. **No build step, no npm, no CDN**: one HTML file with vanilla JS and hand-rolled
inline SVG for the charts.

That last choice deserves defending, because reaching for a charting library is the reflex. For a
handful of panels, a bar chart is a loop emitting `<rect>` elements — perhaps thirty lines. What
the library would have added is a build step, a dependency to keep current, a bundle to serve, and
a supply-chain surface. For an internal tool that must still work in two years with nobody
maintaining it, **a single file any engineer can open and edit** is the sustainable choice. Reach
for the library when you need interaction it would actually provide.

Layout: KPI cards (runs, spend 7d/30d, success rate, average latency, last digest, questions
answered), a stacked spend chart by day and kind, a runs table with a pinned totals row, and a
recent-conclusions panel linking each insight back to the chat message it came from.

A working reproduction of that page — same layout, synthetic data, one self-contained file —
is in [`dashboard/index.html`](../dashboard/index.html).

## Security posture

- **Read-only**, everywhere. The service can't mutate the automation platform.
- **The API key stays server-side**, injected as a masked CI variable. This is the reason it's a
  small service rather than a static page — a static page would have needed the key in the
  browser, which is not a tradeoff worth making for a convenience.
- **v1 had no application auth**, on the explicit basis that the network perimeter was the
  perimeter, matching the sibling service. That's a defensible position for an internal tool and
  an indefensible one the moment anything is exposed more widely — so it was written down as a
  tracked condition rather than left as an implicit assumption.

## What supervision is actually for

The thing that's easy to miss: this layer changed how the platform was *received*, more than how
it behaved.

Before it existed, "the triage agent" was a thing that posted messages, and reasonable questions
about it — is it running? what does it cost? is it any good? — had no answer short of asking the
person who built it. After, they were a link.

For any autonomous system that acts on its own schedule, **the observability layer is not
optional polish.** It's the difference between something a team tolerates and something a team
can be accountable for.

---

**Next:** [decisions.md](decisions.md) — the decision log.
