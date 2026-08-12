# 06 · The research loop

The stage that turns "an error happened" into "here's what it is, how bad, whose commit, and
the one check that would confirm it."

This is the part that had to be *disciplined* rather than clever. A summarizer that produces a
confident, wrong root cause is worse than no summarizer, because it costs the team the time to
disprove it and then costs the tool its credibility permanently.

## The core move: decide to go get more data

The distinction that makes this an agent rather than a transform:

> A fixed transform receives one batch of data and reasons over it. An agent notices what's
> missing and fetches it.

The canonical case: a signature isn't in memory, so on its face it's "new". But *new to the
store* and *new in the world* are different claims, and only one of them is interesting. A
single historical lookback separates them — and turns a scary-looking error into a graded,
ranked finding.

Concretely, from real runs during the pre-rollout period:

| Signature | Without lookback | With lookback |
|---|---|---|
| Analytics send failure | "a scary error" | 5 events, 1 installer, brand new in the current build → **low, watch it** |
| Host lookup failure | "network errors!" | 42 events, 2 installers, Android only → **environmental, don't blame code** |
| Download failure | "a scary error" | 166 events, 3 installers, both platforms, concentrated → **higher, investigate** |
| Null dereference | model *guessed* a regression in the current release | 652 events going back three releases → **long-latent, not a regression** |

That last row is the one that justifies the whole stage. The model's unaided guess was wrong in
the way that matters most: it would have sent someone hunting through a release diff for a bug
that had been there for a year.

## The loop

Per surviving signature:

**1 · Frame perspectives as source layers.** Adapted from perspective-guided question
generation (the technique STORM uses for article research): treat each possible *source layer*
as a perspective that interrogates the signature — mobile code, embedded webview, device
firmware, connectivity/environment, backend. Each asks its own diagnostic questions.

The point isn't taxonomy, it's **anti-anchoring**. Without this the model latches onto the
first plausible cause and assembles support for it. Forcing every layer to ask its own
questions is what surfaces "actually this is the installer's WiFi" before three paragraphs have
been written about a retry bug.

**2 · Turn each question into a query.** The layer questions generate the concrete lookbacks —
first-seen, trend, blast-radius, version correlation, session timeline. Questions first, queries
second; a query catalog without questions behind it gets run out of habit.

**3 · Pre-commit the verification method.** *Before* running the lookups, write per hypothesis
what evidence would **confirm** it and what would **refute** it.

This is the highest-leverage rule in the document. Written up front, it's a prediction; written
afterwards, it's a rationalization — and an LLM asked to justify a conclusion it already reached
will always succeed. As a bonus, the pre-committed text *is* the finding's `how_to_confirm`
field, so the honesty mechanism and a user-facing deliverable are the same artifact.

**4 · Gather grounded evidence.** Every claim cites its source: a document id, a query plus
result, or a commit SHA. No uncited assertions. Evidence keeps `query`, `raw_excerpt`, and
`interpretation` as **distinct fields** — collapsing them into one prose blob is how an
interpretation quietly becomes a quotation.

**5 · Confirm only on ≥2 independent signals.** Promote to *Confirmed* only when at least two
independent signals corroborate — trend, blast-radius, and version correlation are independent
of each other. One signal caps the finding at *Likely*.

The word **independent** is doing all the work here, and it is exactly where this rule failed
in production. See [the echo chamber](08-state-and-memory.md#the-echo-chamber).

**6 · One bounded gap pass.** If a high-importance gap remains after the deterministic
baseline, run *one* more targeted query. Not a loop — one. "Deterministic floor plus a single
agentic follow-up" is a phrase worth keeping, because the unbounded version is where cost and
latency go to die.

**7 · Temporal sanity.** A fix commit dated *after* the signature's first appearance weakens a
blame. Flag it rather than asserting the culprit. This check is cheap and catches a whole class
of confidently wrong attribution.

## Classify before you blame

Every signature gets a source layer, and the layer determines what happens next:

| Source layer | Action |
|---|---|
| **Mobile code** (findable log literal) | Blame → culprit commit, author, ticket. Possibly file an issue |
| **Webview** | Report; the web layer is blamed separately |
| **Device / firmware** | Report with a category — not a mobile code bug |
| **Connectivity / environment** | Report; **do not blame code**. Someone's signal dropped |
| **Backend** | Report and pivot on the trace id to the server-side logs |

Cheap to implement, and it's most of what separates a tool people trust from a tool people
mute. The fastest way to lose a team is to page a developer about a commit when the actual cause
was a basement with no reception.

## The output: a graded finding

```
Finding
  fingerprint(s), signature title
  severity · trend (new|surging|steady) · count · blast_radius (installers/devices/sessions)
  app_versions · platforms
  source_layer            # mobile-code | webview | firmware | connectivity | backend
  blame?                  # only when source_layer = mobile-code and a literal was found
    { file, line, commit, author, date, ticket, confidence }
  suggested_resolution    # ALWAYS present, and graded:
    { confidence: confirmed | likely | hypothesis | needs-investigation,
      text,                 # the fix, OR the research direction
      how_to_confirm }      # the discriminating check — never a bare guess
  evidence[]              # each with query, raw excerpt, interpretation
  investigation_trace_ref
  known_issue_ref
```

**Never emit a bare fix.** Every suggestion carries a confidence level and a how-to-confirm.
When signal is thin, the honest output is a research *direction* with the exact next queries —
not a guess dressed as an answer. The four levels are in the
[glossary](glossary.md#resolution-confidence-ladder).

The severity calibration that needed fixing: the model kept marking long-latent bugs as lower
severity *because* they were latent. But **latent ≠ low impact.** A crash that's been shipping
for a year and hits 600 sessions a month is severe; its age is a separate signal about urgency
and blame, not about impact. Severity tracks blast radius and crash-nature; regression status
is its own dimension. Worth checking your own prompt for this conflation — it's an easy one to
absorb from human phrasing.

## Borrowing from a full RCA platform

There was an existing, much larger root-cause-analysis agent to learn from. The useful framing
was: **take the discipline, skip the platform.** At ~10 findings a day, most of a full platform
is machinery for a scale you don't have.

**Worth copying:**

- The **casefile** structure — Hypothesis / Evidence / Recommendation — with the gate that a
  terminal verdict requires at least one recorded piece of evidence.
- **Separated evidence fields** (query / raw excerpt / interpretation), as above.
- The **prompt method block**: a numbered method, an explicit shallow-vs-deep directive, and two
  rules worth quoting nearly verbatim — *"always finalize; a partial recorded result beats an
  unrecorded exploration"* and *"a plausible mechanism is not enough."*
- **`record_gap` instead of silently giving up.** The digest states what it *couldn't* check.
  A stated gap is information; a silent one is a lie by omission.
- **Read-only by construction** — a deny-by-default tool allowlist. The agent has no write or
  execute path to production, structurally rather than by prompt instruction.
- A **depth knob**: shallow (proximate cause plus one hop) vs deep (trace to origin), to control
  cost per triage tier.

**Worth skipping until you have hundreds of findings:** a vector store with recall scoring,
decay and garbage collection (a flat file plus dedup-by-text suffices); causal-chain modelling;
a run registry with websocket event replay; code-intelligence indexing; every non-log data
source.

The judgment being exercised is knowing which half is which — and the honest test is volume. At
ten findings a day, a vector store with a 180-day half-life is a beautiful solution to a problem
you will not have for two years.

## Guardrails

Non-negotiable, and mostly learned from someone else's production experience:

- **Budgets** — max tool calls per signature, max wall-clock, a spend cap, and per-run plus
  global rate limits.
- **A give-up rule** — stop after N failed lookups. An agent that can't find something will
  keep trying with slight variations until something else stops it.
- **A stall watchdog** that *interrupts and finalizes* rather than hanging. Paired with the
  always-finalize prompt rule, a stall produces a partial recorded finding instead of nothing.
- **Per-run deduplication and result clamping** on read tools — clamp each result to a few KB
  with a "narrow your query" note, and drop byte-identical repeat reads. This is the single
  biggest lever on context bloat and cost. Raw aggregation responses are *verbose*; one
  unclamped run put 17k tokens of mostly-braces into the final prompt.
- **A wind-down message injected at ~80% of budget**, so the agent finalizes deliberately
  instead of being cut off.
- **Pin the data snapshot** per run — index, time window, cursor — so a run is reproducible.
  Without this, "why did it say that?" is unanswerable a day later.

On spend caps specifically: the framework's model node returns token counts, not dollars, so a
hard USD cap isn't directly expressible. Accumulate tokens → cost in your own loop and break.
And note that at a deterministic floor bounded by dedup → top-10 → a token cap, the worst case
was already well under a dollar per run, so the cap was insurance rather than necessity. Know
which one you're building.

## Memory that compounds — carefully

Persist findings and recall them on later runs, scored by similarity × recency-decay ×
recurrence. The rule that makes this safe:

> **Recall prior findings as leads to verify, never as evidence.**

Stale conclusions look exactly like fresh ones in a prompt. A prior finding is a hypothesis with
a head start, not a corroborating signal — and the day that distinction blurs is the day the
system starts agreeing with itself. That day arrived; it's documented in
[08-state-and-memory.md](08-state-and-memory.md#the-echo-chamber).

---

**Next:** [07-version-exact-blame.md](07-version-exact-blame.md) — finding the culprit commit.
