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

At ~515,000 documents the categorization aggregation started running past **Kibana's 120-second
socket timeout**. The result-set ceiling was never the problem — `size: 0` had already removed it.
The problem was *query time*, which nobody had modelled.

The fix is one extra hop in front of the clustering:

```
ELK · 24h ERROR count (cheap)  →  compute sample p  →  ELK · cluster (24h ERRORs)
```

A cheap count first, then a sampling probability chosen so the aggregation always processes on the
order of 100k documents regardless of the day's volume. One node and a few lines of arithmetic —
and it only works at all because this stage is looking for *patterns*: a sample large enough to
contain every signature that matters, with per-signature counts scaled back up by `1/p`.

Note what the difference in remedy cost tells you. The engine-side design needed a sampler bolted
in front. The fetch-and-group design would have needed **replacing**, mid-incident, during the
busiest week the platform had seen. Same symptom class, two orders of magnitude apart in blast
radius.

**Two consequences worth recording**, both of which make the
[long tail](#ranking) worse rather than better:

- Per-signature counts are now **estimates**. Anything comparing them across the sampling change
  is comparing different measurements.
- A signature with a handful of events in half a million **may not appear in the sample at all**.
  Rare-but-real signatures are now probabilistically invisible, not merely unranked.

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
([above](#but-a-different-ceiling-did-bite)) sharpens that: a rare signature may not reach the
ranking at all, because it may not be in the sample. At 25 signatures a day, "top 10" was most of the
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
