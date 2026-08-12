# Example data

Synthetic sample rows for each of the three stores, so the data model is legible without any
real log content.

| File | Store | Rows |
|---|---|---|
| [`signatures.sample.json`](signatures.sample.json) | `triage_signatures` — dedup / seen-state | 7 |
| [`insights.sample.json`](insights.sample.json) | `triage_insights` — the shared case-file | 5 |
| [`runs.sample.json`](runs.sample.json) | `triage_runs` — the run ledger | 5 |

Schemas and column semantics: [`../workflows/data-tables.schema.json`](../workflows/data-tables.schema.json).

## These are fabricated

Every pattern, count, timestamp, commit, and conclusion here was written for this repo. No
production log content, no real error signatures, no real commits or authors. The error
patterns are deliberately generic Dart/Flutter failure modes — a null-check operator on a null
value, a closed stream controller, a DNS failure — rather than anything application-specific.

What *is* faithful is the **shape**: field names, value ranges, the status vocabulary, the
distribution of a realistic day (one very high-volume low-severity signature, a couple of
genuinely new ones, one suppressed environmental signature, one with insufficient signal), and
the relationships between the three stores.

The `fingerprint` values are real hashes — computed with the actual
[normalize-then-hash function](../docs/05-fingerprinting.md#the-fingerprint-normalize-then-hash)
over the sample patterns, so the joins between the files actually work if you load them.

## Fields prefixed with `_`

Not columns. They carry context that lives elsewhere in the real system, included so you can
read one file instead of three:

- **`_blast_radius`, `_app_versions`, `_platforms`** on a signature — these ride *alongside* a
  signature in flight, from the nested aggregation, and are handed to the research stage. They
  are not persisted on the row.
- **`_backend_derived`** on a run — tokens, cost, model calls, duration, and trigger mode are
  computed by the [supervision backend](../docs/10-supervision.md) from the platform's
  executions API, not written by the workflow. The row's own `input_tokens` / `output_tokens` /
  `cost_usd` columns are deprecated and always `0`, for the reason described there.

## Reading the rows

A few of them are deliberately illustrative:

- **`c0f56f36`** (null check) — the case for [version-exact blame](../docs/07-version-exact-blame.md#blame-is-a-better-regression-signal-than-a-log-lookback).
  Present in two versions and easy to read as a fresh regression; the blamed commit is fourteen
  months old. Graded *Likely* on two independent signals, with no ticket — because none exists,
  and inventing an adjacent one is [how the echo chamber started](../docs/08-state-and-memory.md#the-echo-chamber).
- **`ac3205fb`** (host lookup) — `suppressed: true`. Real, understood, environmental, and
  infuriating to be told about daily. The row that stops someone muting the whole channel.
- **`b7c00e3a`** (closed stream) — the only *Confirmed* finding, on four independent signals
  including a tracker issue **verified during that run** rather than copied from the catalog.
- **`a3c585c7`** (HTTP status) — a finding whose conclusion is that the log line is itself the
  bug. The underlying failure is unobservable until the message is fixed, so the resolution is
  "make it observable, then re-triage."
- **`9d7cc7b8`** (config timeout) — *Needs-investigation*, with a recorded gap and a
  discriminating next check instead of a guess. This is what the
  [confidence ladder](../docs/glossary.md#resolution-confidence-ladder) is for.
- **Run `204`** — an "echo" execution that halts at the guard, costing nothing. Expected
  behaviour, not a bug; documented so it doesn't read as one in the ledger.
