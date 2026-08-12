# 05 · Fingerprinting and dedup

Half a million events a day, most of them the same few hundred problems repeated. This stage
collapses them, and decides what counts as *new*.

## Cluster in the engine, not in your code

The obvious implementation is: fetch the day's errors, normalize each message in a loop, group
by hash. It works fine at a few thousand documents a day and breaks completely later.

The failure isn't gradual. Search engines cap how many documents a single query returns
(10,000, typically), and you hit that ceiling the moment traffic ramps — which for a mobile app
means the moment the rollout gate opens. Then your clustering silently sees a truncated slice
of the day and reports confidently on it.

So the clustering happens **engine-side**, with a text-categorization aggregation and
`size: 0` — no documents fetched at all:

```json
{
  "size": 0,
  "query": { "bool": { "filter": [
    { "term":  { "kubernetes.labels.app_kubernetes_io/name": "mobile-log-relay" } },
    { "term":  { "json.log_source.keyword": "mobile" } },
    { "term":  { "json.log.level.keyword":  "ERROR" } },
    { "range": { "@timestamp": { "gte": "now-24h" } } }
  ]}},
  "aggs": {
    "patterns": {
      "categorize_text": { "field": "json.message", "size": 50 },
      "aggs": {
        "installers": { "cardinality": { "field": "json.installer_id.keyword" } },
        "devices":    { "cardinality": { "field": "json.device_id.keyword" } },
        "sessions":   { "cardinality": { "field": "json.session_id.keyword" } },
        "versions":   { "terms": { "field": "json.app_version.keyword" } },
        "platforms":  { "terms": { "field": "json.platform.keyword" } },
        "first_seen": { "min": { "field": "@timestamp" } },
        "last_seen":  { "max": { "field": "@timestamp" } }
      }
    }
  }
}
```

One query, no document ceiling, and the blast-radius statistics come back **nested under each
pattern** rather than requiring a second pass. A small code node reshapes the buckets into
signatures. On the pre-rollout data this produced ~25 clusters from a week of errors, each already
carrying its dimensions; at full fleet scale it returns ~361 from a single day.

### The ramp came

This decision was made in June, on a defensive argument: current volume was ~2,000 errors a day,
the full production rollout was pending, and a fetch-then-group implementation would break at some
unknown future point. That is exactly the kind of reasoning that gets cut in review as premature.

The rollout landed on **4 August 2026**:

| Date | Mobile `ERROR` / day |
|---|---|
| 1 Aug | 1,497 |
| 2 Aug | 2,563 |
| 3 Aug | 2,038 |
| **4 Aug** | **100,055** |
| 5 Aug | 435,776 |
| 6 Aug | 539,390 |
| 7 Aug | 488,225 |
| … | … |
| 11 Aug | 540,757 |

A ~253× increase, most of it inside 48 hours. The aggregation returned 361 signatures instead of
25, and the approach held: still engine-side, still `size: 0`, no document ceiling, no silent
truncation.

Had it been implemented the obvious way — fetch the day's errors, group them in code — 4 August
is the day it would have started returning the first 10,000 documents of half a million and
reporting on them with total confidence. **Not an error. Not an alert. A digest that silently
described 2% of the day.** That is the specific failure the `size: 0` aggregation was chosen to
avoid, and it would have been extremely hard to notice from the output.

### But a different ceiling did bite

Being honest about this, because the tidy version of the story is wrong: the stage **did** need a
change. Not for the reason it was designed against.

The scan node started dying at *exactly* 120 seconds — two runs at 120101 ms and 120030 ms. That
flatness is the tell: a hard ceiling, not a flaky socket. It reproduced outside the workflow with
plain `curl`, failing at 120.3 s with *"Remote end closed connection without response"*. It was
**Kibana's `server.socketTimeout`**, default 120000 ms. Retrying could never have fixed it.

The result-set ceiling was never the problem — `size: 0` had already removed it. The problem was
*query time*, which nobody had modelled. Measuring the variants placed the cost precisely: the
filters alone **0.3 s**, all seven blast-radius sub-aggs **0.5 s**, `categorize_text` on its own
**49.8 s**. It was 100% the categorization, growing linearly with matched documents. And Kibana
adds a consistent ~2.6× over the engine's own reported time, so the usable budget was **~46 s, not
120 s**.

The runtime history reads like a fuse burning down: **1.0–4.6 s** before the ramp, **11–26 s** in
the days after, **119.4 s** on 8 August — clearing the cutoff by six tenths of a second — and then
over.

The fix is one extra hop in front of the clustering:

```
ELK · 24h ERROR count (cheap)  →  compute sample p  →  ELK · cluster (24h ERRORs)
        ~0.3s, no aggs           p = min(0.5, 100000/count)      random_sampler at p
```

A cheap count first, then a probability sized so the categorization always chews **~100k
documents** whatever the window holds. Flat by measurement where the old query was linear:
537k→**16 s**, 1.17M→**23 s**, 2.79M→**9.4 s**.

Two alternatives were measured and rejected, which is the part worth stealing. A plain `sampler`
aggregation is fast but **does not scale `doc_count`** — 7,514 reported against 76,817 actual —
which would have corrupted every volume number in the digest. A *fixed* probability buys a constant
factor and still grows with volume, so it just moves the next outage out about 5×. Only making `p`
adaptive makes the cost flat.

Note what the difference in remedy cost tells you. The engine-side design needed a sampler bolted
in front. The fetch-and-group design would have needed **replacing**, mid-incident, during the
busiest week the platform had seen. Same symptom class, two orders of magnitude apart in blast
radius.

### What sampling costs, precisely

Sampling is not free, and the bill lands somewhere non-obvious. My first guess was that
per-signature counts would need scaling by `1/p`. That was wrong, and the measurements say why:

| Quantity | Under sampling |
|---|---|
| 24h total (`hits.total`) | **Exact** — the sampler only wraps the aggregation |
| Bucket `doc_count` | **Scaled back up by the engine**, within **2.3%** of exact |
| `cardinality` sub-aggs | **Not scaled at all** |

That last row is the real cost. Blast radius — installers, devices, sessions — is a `cardinality`
aggregation, so it reads about **1.6× low, and non-uniformly**: ÷1.4 to ÷3.5 depending on the
signature. Since blast radius carries a ×10 weight in the ranking score, sampling quietly tilts
the ranking **toward concentrated signatures** and away from diffuse ones. The exact remedy, if it
starts to matter, is a second pass — take the surviving category keys and run a `filters`
aggregation with cardinality sub-aggs over the full window, measured at ~0.5 s.

The sample size was chosen on **fidelity, not the clock** — query time is nearly flat from 10k to
200k documents at this volume, so there was no reason to go small. Against an exact baseline: 10k
gave 68% top-25 recall with installers off by 6.5×; 50k gave 76% and 2.5×; **100k gave 84% and
1.6×**. Better on every axis for about five more seconds.

Which leaves the honest caveat: at 84% recall, **roughly one signature in six drops out of the
top-25 between runs**. Combined with the fingerprint churn from
[hashing the clusterer's output](#the-fingerprint-normalize-then-hash), a shifted key can surface
as a spurious `new` — so the two problems compound rather than sitting side by side.

Three things generalize:

- **When you know a step change is coming, design for the far side of it.** The cost here was
  writing an aggregation instead of a loop — hours, once. The cost of the other choice would have
  been a silently wrong digest during the busiest week the platform had seen.
- **A truncation bug that produces plausible output is worse than a crash.** If clustering had
  thrown at 10,001 documents, someone would have fixed it that morning. Returning a confident
  summary of an arbitrary 2% slice is the failure mode you find months later, by accident.
- **Designing against one limit does not clear the others.** The document ceiling was anticipated
  and neutralised; the query timeout behind it was not. Scale usually has more than one wall, and
  removing the first one just means you meet the second at speed.

### Clustering normalizes the message, not the record

Worth being explicit about, because it's a common misreading: categorization normalizes the
*message text* for grouping purposes. It does not discard the dimensions. Installer counts,
device counts, session counts, versions, and platforms ride alongside each signature, and every
raw field stays queryable in the index.

So the research stage can still ask "*which* installers, on which platform, starting when" for
any signature, with a targeted follow-up aggregation. Nothing is lost by clustering; the
clustering is just the index into the detail.

## The fingerprint: normalize, then hash

Each signature needs a stable id. The obvious choice — hash the pattern string the clusterer
emitted — is a trap, and it cost a re-reported bug in production to find.

**What happened.** The first production digest re-reported an already-known, already-ticketed
issue. The dedup store had it. The dedup logic was correct. The problem was that the clusterer
had emitted a *near-duplicate* pattern for the same underlying error — one extra token, a
different word order — which hashed differently, which read as never-seen-before.

**Why.** Text categorization is not token-stable run to run. Its output depends on the
distribution of messages in *that* run's sample, so the same real-world error can be described
slightly differently on Tuesday than it was on Monday. Hashing that output means your identity
function inherits its instability, and known issues resurface at random — the exact failure the
dedup gate exists to prevent.

**The fix** — normalize before hashing:

```js
// lowercase → split on whitespace → sorted unique tokens → join → djb2
function fingerprint(pattern) {
  const norm = [...new Set(pattern.toLowerCase().split(/\s+/).filter(Boolean))]
    .sort()
    .join(' ');
  let h = 5381;
  for (let i = 0; i < norm.length; i++) h = ((h << 5) + h + norm.charCodeAt(i)) | 0;
  return (h >>> 0).toString(16);
}
```

Sorted-unique tokens make the hash immune to word-order drift and to a duplicated or dropped
token. The raw pattern is still stored alongside, for display — humans need the readable
version.

**Was it too aggressive?** That was the real worry: a normalization this lossy could merge
genuinely distinct errors. Checked against 72 known signatures, it merged exactly **one** pair
— and that pair *was* the same issue phrased two ways. So it eliminated the drift without
over-merging. Over-merge risk is acceptable for short log patterns, and the investigation stage
reviews the findings anyway; fuzzy matching is the escalation if it ever bites.

**Two lessons.** Don't derive a stable identity from a component whose output isn't stable —
normalize into your own identity space first. And when you do introduce a lossy normalization,
*measure the merge rate against your existing corpus* before shipping it. "One pair out of 72,
and it was correct" is the sentence that makes it safe to deploy.

Migration was a re-seed: recompute normalized fingerprints for all known patterns, verify the
current 24-hour window came back **0-new** under the new scheme, and confirm the previously
re-reported issue now mapped to a seen fingerprint.

## The dedup gate

For each signature in the current window, against the durable store:

| Store state | Action |
|---|---|
| Absent | **new** → research |
| Present, count within its baseline | **seen** → bump `last_count` / `last_seen`, stop |
| Present, count spiked vs baseline | **surging** → research |
| Present, `suppressed = true` | stop, always — a manual mute |
| Present in store, absent this window | **resolved** → note it, stop |

Two details that matter more than they look:

**Carry state forward.** When updating a row, `first_seen`, any linked ticket, and the
suppression flag must survive the update. Losing `first_seen` destroys the "is this new?"
question permanently; losing the ticket link makes the agent re-investigate solved problems.

**Key on the stable fingerprint, never on the model's groupings.** The investigation stage
merges signatures semantically ([04](04-triage-agent.md#6--investigate)), and those merges are
a *presentation* decision that can legitimately differ run to run. If the store keyed on them,
its identity would become non-deterministic and dedup would drift again. Findings carry a list
of the fingerprints they absorbed; the store keys on the fingerprints.

## Ranking

Survivors are scored by **novelty × volume × severity**, and the top ~10 go forward. Two reasons
this bound exists:

- It caps investigation cost per run, and cost scales with the number of findings rather than
  log volume. The 253× traffic increase on 4 August did not change the model bill, because the
  batched call still receives ten signatures.
- More than about ten items in a digest is a list nobody reads. The bound is a product
  constraint that happens to also be a cost constraint.

The ranking got substantially more load-bearing after the ramp, and this is the part of the design
that post-ramp reality strains rather than validates. With 361 signatures a day, the top 10 cover
67% of events and the top 50 cover 94% — so a long tail of low-volume signatures now never gets
looked at unless it surges into the top ten. Sampling
([above](#what-sampling-costs-precisely)) sharpens it twice over: about one signature in six drops
out of the top-25 between runs, and because `cardinality` is not scaled, the blast-radius term that
carries a ×10 weight in this score now under-reports diffuse signatures more than concentrated
ones. The ranking is being asked to do more work on slightly worse inputs. At 25 signatures a day, "top 10" was most of the
picture; at 361 it is a genuine sampling decision. Raising N is the wrong reflex (it costs
proportionally and lengthens a digest nobody would finish); the better answer is probably a
low-priority sweep on a longer cadence, so the tail is seen weekly rather than never.

## What the store looks like

Ten columns, one row per signature:

| Column | Purpose |
|---|---|
| `fingerprint` | Normalized hash — the key |
| `pattern` | Raw pattern, for display |
| `first_seen` / `last_seen` | ISO timestamps |
| `last_count` | Event count in the run that last saw it |
| `runs_seen` | How many runs have seen it — the surge baseline |
| `status` | `new` / `surging` / `seen` |
| `jira_key` | Linked issue keys, if any |
| `suppressed` | Manual mute — never re-report |
| `last_finding` | Short note from the run that last touched the row |

Synthetic sample rows: [examples/signatures.sample.json](../examples/signatures.sample.json).
Schema: [workflows/data-tables.schema.json](../workflows/data-tables.schema.json).

`suppressed` earns its place: there is always a signature that is real, understood, unfixable
this quarter, and infuriating to be told about daily. Without a mute, someone mutes the whole
channel instead.

---

**Next:** [06-research-loop.md](06-research-loop.md) — what happens to the survivors.
