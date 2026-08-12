# 05 · Fingerprinting and dedup

Thousands of events a day, most of them the same handful of problems repeated. This stage
collapses them, and decides what counts as *new*.

## Cluster in the engine, not in your code

The obvious implementation is: fetch the day's errors, normalize each message in a loop, group
by hash. It works fine at a few hundred documents a day and breaks completely later.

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
signatures. On real data this produced ~25 clusters from a week of errors, each already carrying
its dimensions.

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
  log volume. A 400× traffic increase doesn't change the model bill.
- More than about ten items in a digest is a list nobody reads. The bound is a product
  constraint that happens to also be a cost constraint.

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
