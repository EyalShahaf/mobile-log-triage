# Decisions

The decision log, distilled. Kept in capture-the-decision style: what was chosen, *why*, and —
where it applies — what it superseded and what the reversal cost.

The superseded entries are deliberately not deleted. A decision log that only records the final
answer is a much less useful document than one that shows which reasoning turned out to be wrong,
because the reasoning is the part that transfers.

---

## Pipeline — transport and ingestion

**P1 · A server-side relay is mandatory, not optional.**
Direct mobile-to-log-pipeline exposure from outside the corporate network was refused, correctly.
The relay then became the place where verified identity, clock-skew defense, stream tagging, rate
limiting, and schema tolerance all live. A constraint that improved the design.

**P2 · `rsyslog` is not applicable to a phone app.** *(rejected reference architecture)*
The firmware fleet's log transport — mTLS syslog over long-lived TCP with per-device certificates
— fails on every axis for mobile: no OS support inside an app sandbox, unmanageable certificate
provisioning at phone scale, a connection model that assumes the process isn't being killed, and
no batching. The only transferable signal was the *destination*: align with the central backbone at
the backend, not the client.

**P3 · No bespoke next hop. Write structured JSON to stdout.** *(supersedes: Kafka vs. direct
Logstash)*
An entire comparison — reconnect storms, `acks=all`, backpressure, trust boundaries — was made
moot by reading how an existing service in the cluster actually logged: stdout, captured by a
cluster-wide collector. Nothing to build; multi-replica file concerns vanish; the pipeline's health
is already someone else's monitored surface. **Lesson: before designing a transport into shared
infrastructure, read how the infrastructure is already fed.**

**P4 · The relay may never be the sole holder of a log line.** *(refined from "the relay should be
stateless")*
Connection pools, auth caches, and rate counters are fine. A persistent payload queue or a dedup
window are not. Every entry is either still on the device or already accepted downstream. Buys free
horizontal scaling, honest backpressure, and an unambiguous answer to "did we lose logs?"

**P5 · Return 2xx only after the entries are emitted — never 202-before-processing.**
The client uses 2xx as its queue-eviction signal, so an early acknowledgement tells it to delete
its only durable copy. Same reasoning rules out an async log appender whose overflow policy
silently drops events.

**P6 · One pipeline, discriminated by a field — not two transports.** *(supersedes: strictly
separate paths for relay-own vs. forwarded logs)*
All three legs of the original rationale were knocked out by the implementation: no crash-loss risk
once the async appender was gone, no stream conflation given a service label plus one field, and no
forwarder to build. The *intent* — don't drown operational signal in payload volume — was
preserved exactly. **Lesson: when a rationale rests on properties of a mechanism you haven't built
yet, re-derive it after you build it.**

**P7 · Default `log_source` on lines that don't tag themselves.**
The controller tagged its own lines; framework and startup logs rendered as empty. A structured-logging
customizer defaults the field so the two values *partition* the stream with no gaps — which matters
the first time a dashboard panel assumes the counts sum to the total.

**P8 · Keep the device timestamp; add a server one.**
Replacing the device's `@timestamp` with receive time collapses an entire offline session onto the
reconnect instant. Keep both, and drop entries beyond ±24h of server time.

**P9 · Best-effort per entry, not per batch.**
A malformed entry is dropped with a reason; one bad entry never fails a batch. Rejecting the batch
would force the client to resend 99 good entries against an entry that fails identically every time
— a poison pill.

---

## Pipeline — client

**C1 · Hook the logger at the level methods, not the shared formatter.**
The single choke point receives an already-formatted display string. Hooking there means
regex-parsing your own output to recover structure you had two frames earlier. **Hook where the
data is still structured.**

**C2 · Recursion guard by instance flag, not zone-local state.**
The shipper logs its own operations, which re-enters the hook. Dart isolates are single-threaded, so
a boolean is race-free, fast, and debuggable. Bypassing the logger entirely was rejected: it would
have made the shipper's own operations invisible precisely when needed.

**C3 · Raw maps in the existing store wrapper, not typed adapters.**
The codebase had zero typed adapters anywhere. Introducing code generation for one queue means a new
pattern for every future reader, in exchange for type safety on something about to be JSON anyway.

**C4 · Evict oldest-first on queue overflow.**
For operational logs, recent beats complete. A crash-triage tool would want the opposite — worth
deciding consciously rather than inheriting from whichever list operation you typed first.

**C5 · Drop a redundant concurrent flush; don't queue it.**
A flag, not a mutex. Dropping a flush is free — the next trigger is ≤30 s away — while serializing
flushes amplifies backpressure into the relay exactly when it's already struggling.

**C6 · Idempotency at both batch and entry level.**
Batch UUID for correlation in logs; the composite `(device_id, session_id, sequence_no)` as the
document id, which is where deduplication actually happens. The entry key is what makes a retry safe
across an app restart and a differently-batched second attempt.

**C7 · Two retry layers with different triggers.**
In-call exponential backoff for transient blips (5xx, 408, 429, connection errors); persist to disk
for real outages. Never retry other 4xx or TLS errors. No drop-and-forget: a batch is sent or
persisted.

**C8 · Config in the remote-properties service, not the feature-flag system.**
Flags were per-site/per-user booleans; these are global values of mixed type. Same-looking
infrastructure, different semantics — and the properties service brought versioning, audit, and
per-key revert for free.

**C9 · Poll config on each flush; don't add a change notifier.**
~90 s worst-case latency on a kill-switch flip, at zero infrastructure cost. Acceptable because an
overloaded relay returns 5xx, which the client already handles by queuing. Recognizing that the
notifier is the *right* cross-cutting refactor and declining to do it inside an unrelated feature is
the actual decision.

**C10 · Mask the password field; do not mask the HMAC.**
An HMAC output isn't a credential — its security rests on the server-side key, not on the digest
being secret. Masking it would cost real diagnostic value for zero security gain.

**C11 · No static shared ingestion token.** *(rejected, and worth recording as rejected)*
A static token delivered through a readable properties API can be lifted by anyone with read access
and replayed indefinitely — a fleet-wide compromise from one leak, with no per-caller attribution.
Reusing the per-installer login token gives verifiable attribution for free and nothing new to
rotate.

**C12 · Validate the identity-provider token directly on the public path.** *(supersedes: reuse the
platform identity layer as-is)*
The platform's identity layer validates *exchanged* internal tokens; every other service worked
because an API gateway performed the exchange upstream. This endpoint sits outside the gateway, so
no exchange ran, and a real device 401'd on every batch. **Two lessons: a smoke test using a
credential your users can't produce isn't testing your auth; and negative-only tests cannot detect
an unregistered handler — the fix shipped inert behind a green build until a happy-path test caught
it.**

---

## Agent — architecture

**A1 · A decomposed, visible node graph — not one external engine.**
Observable, demoable, and legibly built in the tool the team was being asked to adopt. When the
digest is wrong, "why did it say that?" is answered by clicking a node. A service would have been
cleaner to test and worse at the actual goal.

**A2 · Dedup is mandatory before research.**
The make-or-break guard. A daily job that re-reports known issues trains the team to mute the
channel within a week — at which point the platform is *worse than nothing*, having consumed the
team's willingness to be notified.

**A3 · Cluster engine-side with a text-categorization aggregation at `size: 0`.**
Fetch-then-group-in-code hits the 10k document ceiling the moment traffic ramps, and then silently
reports on a truncated slice. Nested aggregations return per-signature blast radius in the same
query. Validated at 25 clusters on pre-rollout data — and then tested for real on **4 August
2026**, when the production rollout took mobile errors from ~2,000/day to ~500,000/day. The
document ceiling never came into play and the aggregation returned 361 signatures instead of 25;
the fetch-and-group alternative would have spent that week confidently describing the first 10,000
documents of half a million. **But a second wall did appear**: past ~515k documents the
aggregation exceeded Kibana's 120s socket timeout — a hard ceiling, reproducible at 120.3s with
plain `curl`, and `categorize_text` was 100% of the cost at 49.8s on its own. Fix: a cheap count
plus an adaptive `p = min(0.5, 100000/count)` so the categorization always processes ~100k
documents. Flat by measurement (537k→16s, 2.79M→9.4s) where it had been linear. One node, not a
rewrite — which is the actual measure of how much the original decision bought. **The cost is not
where I first assumed**: the engine scales bucket `doc_count` back up within 2.3% and the total
stays exact, but `cardinality` is not scaled, so blast radius reads ~1.6× low and non-uniformly —
and it carries a ×10 weight in the ranking. See
[05](05-fingerprinting.md#what-sampling-costs-precisely).

**A4 · Preserve dimensions; clustering normalizes the message, not the record.**
Installers, devices, sessions, versions, and platforms ride alongside each signature and every raw
field stays queryable. The cluster is an index into the detail, not a replacement for it.

**A5 · Fingerprint the *normalized* pattern, never the clusterer's raw output.** *(bug-driven)*
Text categorization isn't token-stable run to run, so a raw-string hash drifts and known issues
resurface as new — the anti-spam failure, live, on the first production digest. Fix: lowercase →
split → sorted-unique tokens → join → hash. Verified against 72 known signatures: exactly one merge,
and it was correct. **Don't derive a stable identity from an unstable component; and measure a lossy
normalization's merge rate against your corpus before shipping it.**

**A6 · Key the store on the stable fingerprint, not the model's semantic groupings.**
Merges are a presentation decision that can legitimately differ run to run. Keying on them makes the
store's identity non-deterministic. Findings carry the fingerprints they absorbed.

**A7 · One batched model call, not one per signature.**
The agent node runs once per input item, so ten signatures meant ten back-to-back calls and
throughput throttling on a shared inference profile. Aggregating into a single item was cheaper, and
**strictly better output**: with all signatures in one context the model merges those sharing a root
cause across different layers and phrasings — ten hash-distinct signatures to five or six real
findings.

**A8 · Blame only when the source layer is plausibly code.**
Connectivity, firmware, and backend errors get a category and no culprit. Paging a developer about
an installer's WiFi is how a tool loses credibility permanently.

**A9 · Deterministic floor, agentic ceiling.**
Always run the cheap predictable baseline; let the model request more only when it's inconclusive.
The system has a floor of usefulness that doesn't depend on the model behaving, and the first version
could ship while the tooling questions were still open.

**A10 · Every finding carries a graded resolution and a how-to-confirm.**
A bare fix that's sometimes wrong erodes trust the way alert noise does. Grading makes it safe for
the system to be uncertain out loud.

**A11 · Pre-commit the verification method before running the lookups.**
Written up front it's a prediction; written after it's a rationalization — and a model asked to
justify a conclusion it already reached always succeeds. The pre-committed text *is* the
user-facing how-to-confirm.

**A12 · Confirmed requires ≥2 *independent* signals — provenance, not citation count.**
*(hardened after a live failure)*
Trend, blast radius, and version correlation are independent. A catalog entry and an insight derived
from that same catalog entry are **one** signal. See A20.

**A13 · Cite everything.** Document id, query plus result, or commit SHA. Evidence keeps query, raw
excerpt, and interpretation as distinct fields — collapsing them is how an interpretation becomes a
quotation.

**A14 · Copy the discipline of a full RCA platform; skip the platform.**
Take the casefile structure, the evidence gate, the always-finalize rule, the budget guards, and the
read-only tool allowlist. Skip the vector store with decay and GC, causal-chain modelling, the run
registry with event replay, and code-intelligence indexing. **The honest test is volume**: at ten
findings a day, a 180-day-half-life vector store solves a problem you won't have for two years.

**A15 · Severity tracks impact; latency-of-discovery is a separate dimension.** *(prompt
calibration)*
The model kept downgrading long-latent bugs *because* they were latent. Latent ≠ low impact.
Severity is blast radius and crash-nature; regression status is its own urgency-and-blame signal.

---

## Agent — tooling and infrastructure

**A16 · Governed tool integrations over hand-built ones.** *(supersedes two failed attempts)*
Hand-built HTTP tool nodes failed twice — once on a parameter-name mismatch that made the provider
reject the tool schema, once on a framework-internal error at invocation. Both were plumbing, not
concept. Server-provided schemas through the canonical tool node worked first try. **Refines, rather
than refutes, the earlier "orchestrate evidence as graph nodes" decision: the problem was hand-built
tools, not agent tools.**

**A17 · Scope tool access explicitly; never expose the whole catalog.**
One malformed schema among ~50 tools fails the entire model call, and a large catalog bloats context
and invites wandering.

**A18 · Blame is a deterministic downstream call, not an agent tool.**
It's cheap, and the commit date is a *strictly better* regression signal than a log lookback when
your log history is only days deep — it dated a supposed regression as fourteen months latent.
**A cheap deterministic signal that beats the model's guess shouldn't be optional.**

**A19 · Custom code only where a platform API can't reach.**
Blame exists because the git host had no code-search index, so there was no API path from a log
literal to a file, and sandboxed code nodes can't run git. That's a capability gap — a much better
reason to write code than preference.

**A20 · A shared case-file needs provenance tracking, or it becomes an echo chamber.**
*(the most instructive failure)*
A stale ticket reference, flattened from a prose caveat into a bare foreign key during seeding, was
echoed by the prompt's "don't re-investigate known signatures" rule, then counted alongside an
insight *derived from itself* as two independent signals — producing a confident wrong "Confirmed".
Fixes: clear the seed, treat a cached ticket as a claim to verify *this run*, and count
catalog-plus-catalog-derived-insight as one signal. Full chain in
[08](08-state-and-memory.md#the-echo-chamber).

**A21 · Persistence via the platform's built-in data tables.** *(supersedes Redis + git-backed KB)*
The two-tier design was correct for its constraint — an available Postgres credential whose
durability was unverified. A built-in durable, browsable, dependency-free table store is strictly
better than either tier. Rejected on the way: the in-memory-named Postgres credential (used by 23
other workflows — social proof is not a durability guarantee), and the LLM *conversation* memory
sub-nodes, which have the right name and are the wrong tool.

**A22 · Two stores, not one: dedup state and conclusions.**
The dedup store must stay token-stable for the new-vs-seen arithmetic. Free-form questions are often
one-off traces that aren't clustered signatures, so writing them there creates junk rows and
corrupts the counts.

**A23 · Append and read-latest in the case-file; don't upsert.**
Keeps the history ("investigated three times") and avoids an upsert keyed on an occasionally-empty
field collapsing every empty-keyed row into one.

**A24 · Prompts are versioned files, deployed by a sync tool.**
Rollback becomes `git checkout <rev> && sync`. **Prompt text is source code**: it has bugs,
regressions, and a blame history.

**A25 · Recover token counts from the execution record, not the workflow.**
The agent node hides usage from downstream nodes; it exists only in the model sub-node's run data,
reachable through the executions API. So the workflow logs the business event and the **backend owns
all cost arithmetic** — which is better factoring anyway. Sum across *every* model call in a run.

**A26 · Estimate, label, reconcile.**
The platform's token figure is an estimate; every displayed number says so, the rate is one
documented constant, and it's reconciled monthly against the provider's actual cost reporting. A
dashboard that presents an estimate as a bill gets contradicted once and then distrusted entirely.

**A27 · Persist computed metrics locally; the platform prunes executions.**
Retention windows are someone else's decision and can change without notice.

**A28 · One HTML file, no build step, no CDN, hand-rolled SVG charts.**
For a handful of panels a bar chart is thirty lines. A library adds a build step, a dependency to
maintain, a bundle, and a supply-chain surface — in exchange for interaction these panels don't
need. **For an internal tool that must still work in two years with nobody maintaining it, a single
readable file wins.**

---

## Delivery

**D1 · Reuse an existing bot credential.**
Turned delivery from an OAuth provisioning project into node configuration, which is why the first
end-to-end version shipped in days. Caveat discovered: posting to a *channel* is a different API
resource from posting to a group chat, with different scope requirements.

**D2 · Post a one-line all-clear on quiet days.**
"Nothing to report" and "the job is broken" look identical in a chat channel, and the second can
persist for weeks.

**D3 · Human-in-the-loop first; automate the posting second.**
An automated channel that posts something embarrassing in week one doesn't get a week two.

**D4 · Idempotency on the interactive path is mandatory.** *(bug-driven, live)*
Posting a reply **mutates the root message**, which fires a fresh change notification for the same
message id → re-answer → re-post → infinite loop. Four duplicate answers before it was stopped.

**D5 · Guard against duplicates by checking the resource, not a local flag.** *(race, live)*
Workflow static data commits at execution *end*, so overlapping deliveries both read an empty
seen-set. The race-free fix is a pre-post check: fetch the thread's replies and abort if already
answered. **For mutual exclusion, check the resource you're about to mutate, not a cache of your
intent.**

**D6 · Edit the workflow while deactivated; activate last.**
Editing an active workflow churned the platform's change subscriptions and left orphans delivering
duplicates — which is what made D5's race frequent enough to observe.

**D7 · The reply footer must not contain the trigger phrase.**
Or the bot's own replies match its own signal keyword.

**D8 · Always write the tolerant parser.**
The model sometimes wraps its JSON in prose or a code fence. Extraction is layered — fence, then
first `{` to last `}`, then a degraded fallback that still posts something useful. A strict parser
that's right 95% of the time fails silently every twenty questions; the fallback is ten lines.

**D9 · `blame_query` must be a logged-message literal, not a symbol.**
The model will offer an exception class name, which greps to hundreds of matches or none. The prompt
has to say "text you saw in the log", not "the name of the problem".

**D10 · Multi-turn deferred; the trigger doesn't fire on thread replies.** *(definitive negative
result)*
Built, tested live, produced **zero executions** on a follow-up reply — every event ever received had
a null reply-parent, including the "re-notifications" behind D4, which were always root
re-deliveries. In-thread multi-turn needs a poller subsystem; deferred as a nice-to-have, and the
live workflow reverted to clean single-shot. **The de-risking step was in the plan and got satisfied
by inference instead of by producing a real reply and watching for an execution.** Two seams were
built into the MVP so the fast-follow is a drop-in: the thread key is persisted, and the prompt
already accepts an empty conversation-history block.

**D11 · Format for skimming.**
Answer first, in its own paragraph. Headed sections rather than prose. And delete promises the system
doesn't keep — the footer invited in-thread follow-ups long after D10 made that impossible. **A stale
affordance is worse than a missing one.**

---

## What the reversals have in common

Four of the biggest — P3, P6, A16, A21 — share a shape: **a decision was made correctly from the
information available, then the information changed.** In every case the original reasoning was
sound and its premises expired. The failure mode isn't bad judgment; it's not going back to re-check
premises once the thing exists.

The other cluster — A5, A20, C12, D4, D5, D10 — are all **assumptions that only a real execution
could falsify**: a clusterer's token stability, a shared memory's provenance, which token type a
gateway hands you, what mutating a message does to a trigger, when static data commits, whether an
event fires at all. None were findable by reading documentation, and all were cheap to find by
running one real case deliberately.

Which is the practical summary: **for every assumption you'd have to be lucky to catch in
production, spend the five minutes to produce one real instance of it first.**
