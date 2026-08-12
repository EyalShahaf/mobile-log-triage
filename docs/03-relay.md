# 03 · The relay (server)

A Java service with one job: accept batched logs from mobile clients and get them into the
same pipeline every other service already feeds. It is deliberately close to trivial. Most of
the interesting content here is the constraints that keep it trivial, and the one assumption
that turned out to be wrong on a real device.

## The service

```
Spring Boot (Web MVC, not WebFlux) · Java 21 virtual threads
  POST /v1/mobile-logs
    ↓  verify caller identity from the token → installer id
    ↓  validate each entry (schema, ±24h clock skew)
    ↓  emit one structured log line per entry, synchronously
    ↓  return 200
```

That's the whole thing. Roughly one controller, one validator, one identity resolver, one
size-limit filter.

**Virtual threads over reactive.** The workload is thousands of concurrent requests doing
almost no computation and a little blocking I/O — the exact case virtual threads exist for.
Reactive would have bought the same concurrency at the price of a programming model every
future maintainer has to relearn.

**No async log appender.** This is load-bearing, not an oversight — see the
[ack contract](#the-acknowledgement-contract).

## "Stateless-ish": the constraint that removes a whole class of question

The first framing was "the relay should be stateless", which is too loose to be useful — a
JVM holding a connection pool isn't stateless and doesn't need to be. The precise version:

> **No log line may ever live only on the relay.**

At every instant, every log entry must be either (a) still on the client's on-device queue, or
(b) already accepted by the next hop. There must be no window where the relay is the sole
holder.

| State | Verdict |
|---|---|
| Connection pools, auth caches, rate-limit counters | **Fine** — losing them costs one re-auth or one extra lookup on restart |
| A ≤100 ms in-memory aggregation buffer | **Fine**, *if* the client is acknowledged only after the next hop accepts |
| A persistent on-disk queue for payloads | **Forbidden** — now the relay is the single point of persistence, and a pod dying before flush means building a recovery story |
| A deduplication window for incoming batches | **Forbidden** — adds correctness ambiguity for no gain. Make entries idempotent instead and let the index dedupe |

What this buys:

- **Horizontal scaling for free.** No shared state to coordinate, so replicas are independent.
- **Honest backpressure.** If the pipeline is slow, the relay is slow, the client's batches
  back up on the device — which is exactly the right place for them to back up. It's the only
  tier in the system with durable storage nobody is paying for.
- **A clear answer to "did we lose logs?"** The on-device queue is the source of truth. Any
  2xx the client received really did reach durable storage.

Under the final stdout-based design the constraint is satisfied more strongly than originally
framed: the relay's only output is a synchronous write, with no aggregation buffer and no
async appender, so there's no in-process queue for a crash to lose.

## The acknowledgement contract

End to end, for one batch:

1. Client POSTs the batch with a bearer token and an idempotency key.
2. Relay authenticates, validates, and attaches server-trusted fields — verified installer id,
   server receive time.
3. Relay emits every entry **synchronously**.
4. **Only then** does it return 200.
5. On any failure it returns 5xx, and the client retries from its queue.

Step 4 is the one people break. Returning `202 Accepted` before processing feels more correct
by REST convention and is wrong here, because the client uses 2xx as its **queue-eviction
signal**. A 202 that means "we'll get to it" tells the client to delete its only durable copy.

The same reasoning rules out the async appender. Spring's async appender with `neverBlock=true`
**silently drops** log events under pressure — which converts a batch the client has already
been told succeeded into nothing at all. Either use bounded blocking, or skip the async
appender entirely. We skipped it: the client's queue plus retry already handles the
backpressure that async buffering was there to smooth.

### An honest weakening

Worth stating plainly rather than hiding: once the next hop is "container stdout", a 200 means
the bytes are in the container's host-side log file, not that they're in Elasticsearch. The
collector typically scrapes within seconds, but there is a window where a simultaneous pod and
host-disk failure loses acknowledged lines.

Accepted, for three reasons: operational logs tolerate seconds of ingestion lag; the
acknowledged bytes are on a disk that survives container restarts; and pipeline outages
downstream don't propagate back to mobile — they back up in the collector's own local queue.

Naming the weakening is the point. "Synchronously forwarded to the next hop" and "durably
persisted in the search index" are different guarantees, and a design doc that blurs them will
mislead whoever debugs the gap at 3 a.m.

## Entry handling

**Keep the device timestamp, add a server one.** The client's `@timestamp` is more accurate
about when the event happened. `received_at` records when the server saw it. Replacing the
former with the latter destroys the ability to reconstruct an offline session's real timeline
— every entry from a 40-minute outage would collapse onto the reconnect instant.

**Drop entries outside ±24h of server time.** A device with a wrong or deliberately
manipulated clock otherwise writes into arbitrary index positions, including the future.
Dropped entries are logged with a reason so the drop rate is observable.

**Best-effort per entry.** A malformed entry is dropped with `reason=schema`, a skewed one with
`reason=skew`, and one bad entry never fails the batch. Returning 400 for the whole batch would
force the client to resend 99 good entries forever, since the bad one will fail identically
every time — a poison-pill loop.

**Cap the body before parsing it.** 5 MB, enforced by a filter that returns 413 before the
body is read. Batches are nominally 20–50 KB; the cap is a defensive ceiling, and enforcing it
pre-parse is what stops a hostile payload from costing you the parse.

**Status contract, documented for the client's retry policy:**

| Code | Meaning | Client should |
|---|---|---|
| 200 | Processed (possibly with per-entry drops) | Evict the batch |
| 400 | Malformed body | Discard — retrying is pointless |
| 401 | No verified identity | Refresh the token, then retry |
| 413 | Too large | Discard, split future batches |
| 5xx | Server or pipeline failure | Retry with backoff |

Publishing this table *to the client team* is what keeps a retry policy from infinite-looping
on a permanent 4xx.

## Auth, and the static token that wasn't

The first instinct was a static shared bearer token, rotated through the remote-properties
service. It's the lightest thing that could work and it feels proportionate for a log endpoint.

It's also indefensible, and the reason is specific: **a static token delivered through a
readable properties API can be lifted by anyone with read access to that API and replayed
indefinitely.** For an endpoint that accepts arbitrary log-shaped JSON, that's a fleet-wide
compromise from a single leak, with no per-caller attribution to scope the blast radius.

So: reuse the token the app already obtains at login — the same one every other backend
service accepts. Benefits fall out immediately.

- **Per-installer attribution for free.** The `installer_id` on every emitted line comes from
  the *verified claim*. Any body-supplied identity field is shadowed at emit time. This is what
  makes the field trustworthy enough to aggregate on later ([06](06-research-loop.md) leans on
  it heavily for blast-radius).
- **No new credential** to provision, store, or rotate. Expiry is the auth service's problem.
- **A stolen token authenticates one installer until it expires**, not the fleet.
- **Pre-login logs are dropped at the boundary** by design — and lose nothing in practice,
  because the client's queue buffers them until the first post-login flush.

Also rejected: a dedicated JWT issuer for the relay (duplicates existing infrastructure, adds
key management) and mTLS (certificate provisioning for a phone fleet, and inconsistent with
every other call the app makes).

### The assumption that broke on a real device

The platform had a shared identity layer — set a config property, get a validated principal in
the standard security context, no bespoke auth wiring. Every service in the group used it. The
relay used it. A smoke test with a valid token passed. Integration tests passed.

Then a real device on a real network, off the corporate VPN, ran a real session: **every batch
401'd.** Nothing shipped.

The cause is worth internalizing:

> The app sends an **identity-provider access token**. The platform's identity layer only
> validates **exchanged internal tokens**. Every other service worked because the **API
> gateway** validates the provider token and exchanges it before the request ever reaches the
> service. The relay is reached *outside* the gateway — so no exchange ever ran.

The design had reused a mechanism correctly and inherited an invisible precondition. Nothing in
the identity layer's documentation said "assumes a gateway performed an exchange upstream",
because for every existing consumer that was simply always true.

The fix stayed relay-side — no app change, no new gateway load: a highest-precedence security
filter chain on that one path, validating the provider token directly as an OIDC resource
server against the same token pool the gateway trusts, reading the caller id from the claim
that carries it, with a fallback to the standard subject claim so a cryptographically valid
token is never rejected over a *missing optional* claim.

Two lessons, both cheap in hindsight:

**Smoke tests that use the wrong credential type prove nothing.** The passing smoke test used
an already-exchanged token, obtainable by an engineer and unobtainable by the app. It exercised
a path no real client would ever take. If a test can only pass with a credential your users
can't produce, it isn't testing your auth.

**A green build can ship an inert fix.** The new filter chain lived in a package the
application didn't component-scan, so it was never registered — the fix compiled, deployed,
and did nothing. What caught it was adding a **happy-path** integration test: stand up a mock
OIDC issuer, sign a genuine token, assert a 200 with the right resolved identity. The existing
tests only asserted 401s for absent and malformed tokens — and the platform layer rejected
those identically, so they passed whether or not the new chain existed at all. *Negative tests
cannot detect an unregistered handler.* Every auth change needs at least one test that can only
pass if the new code actually runs.

### Public exposure

Reaching a mobile app on cellular means a genuinely internet-facing endpoint, which is worth
being deliberate about:

- **Lock the public surface to exactly one method and path.** Everything else — other methods,
  other paths, the health endpoint the edge itself probes — is refused at the edge. There is no
  reason for a log-ingestion host to answer anything but `POST /v1/mobile-logs`.
- **The edge body-size limit must match the application's cap**, or you're either rejecting
  valid batches at the wrong layer or accepting bodies you promised not to.
- **Validate from outside your own network.** An internal-only path can look perfectly healthy
  from a VPN-connected laptop and be unreachable from every real device — which is precisely
  what happened for several days. See below.

### The ingress detour

Worth recording because the failure was silent and the diagnosis was slow.

The organization had two separate ingress onboarding processes — one for internal, employee-facing
services, one for internet-facing, customer-facing ones. The request was filed against the
internal process. Everything provisioned successfully. The hostname resolved. TLS worked. The
smoke test returned 200.

All of it was an illusion produced by the laptop being on the corporate VPN. Public DNS
returned private-range addresses; a real phone on home WiFi got a connection error on every
single flush. The service had been "verified working" for days.

**Two takeaways.** When a service is mobile- or customer-facing, say so explicitly in the
infrastructure request and name the external process — an internal hostname pattern is the
unmistakable signature of having landed in the wrong one. And **any test whose result depends
on the tester's network position must be run from the network position of the real client.**
"It works on my machine" has a specific, boring, expensive form here.

## Discriminating the streams

The relay's own operational logs and the mobile payloads it forwards travel the *same* pipeline.
The original design kept them on strictly separate transports; that was reversed, and the
reversal is instructive.

The original reasoning had three legs, and building the thing knocked out all three:

1. *"Logback's crash semantics would apply to somebody else's data"* — moot once the async
   appender is gone. The write is synchronous and the client isn't acknowledged until it
   completes.
2. *"The two streams would be conflated in one index"* — moot: the service label already
   separates this service from every other, and one field separates the two streams within it.
   Two levels of filter, both free.
3. *"We'd need a bespoke forwarder for payloads"* — moot: the cluster collector already ships
   every service's stdout. There was nothing to build.

So: **one pipeline, discriminated by a field, not by an index.** Every line carries
`log_source: "relay" | "mobile"`. The original *intent* — don't drown the operational signal in
payload volume — is preserved exactly; only the mechanism collapsed from two transports to one
plus a field.

This is a pattern worth naming. When a design's rationale rests on properties of a mechanism
you haven't built yet, re-derive the rationale after you build it. Two of those three legs were
true when written and false three days later.

## Operational notes

A few things that cost time and generalize:

- **The shared identity layer is chatty.** Its service-token manager refreshes on a short cycle
  and logs a success line each time — roughly per minute — which drowns the service's own
  operational logs. Quiet that specific logger to `WARN` so failures still surface and success
  noise doesn't. Don't disable the manager; the refresh is required.
- **A local log file is still worth keeping** even when it isn't the shipping path — bounded by
  a rolling policy, it's what the framework's log-tail endpoint serves for in-pod debugging.
- **Scale on request rate, not CPU.** The default autoscaling metric won't trigger here: the
  work is dominated by log I/O, not computation. A reconnect storm can saturate the service
  without moving CPU much.
- **Peak load is calculable.** With an N-installer fleet and a 30-second flush interval, steady
  state is roughly `N / 30` requests per second, and a regional outage recovery is a multiple of
  that as queues drain simultaneously. Do this arithmetic before the load test, not after.

---

**Next:** [04-triage-agent.md](04-triage-agent.md) — what consumes all of this.
