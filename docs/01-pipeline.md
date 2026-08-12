# 01 · Pipeline overview

Getting a Flutter app's operational logs into a central ELK cluster, so mobile-side logs are
queryable in Kibana next to every backend service.

## The problem

A field-installer mobile app produced good logs and shipped none of them. When an installer
hit a failure in the field, the only way to see what happened was to ask them to send a
feedback ZIP from the device — assuming they noticed, assuming they bothered, assuming the
app hadn't been killed since. Meanwhile every backend service in the organization logged into
a central ELK cluster that engineers already lived in.

So the goal was narrow and unglamorous: **put the mobile logs where the backend logs already
are.** No new tool for the team to learn, no new dashboard to check — the same Kibana, one
extra filter.

## The shape

```
Flutter app
  │  Logger hook → LogShipper (in-memory buffer + on-disk queue)
  │  HTTPS POST /v1/mobile-logs — batched JSON, bearer token
  ▼
Java relay  (Spring Boot, Java 21 virtual threads)
  │  authenticate → validate → enrich → tag `log_source`
  │  structured (ECS) JSON written synchronously to container stdout
  ▼
Cluster log collector (Filebeat DaemonSet)
  │  tails container stdout, enriches with Kubernetes metadata
  ▼
Logstash → Elasticsearch → Kibana
```

Two documents cover the halves in detail: [02-log-shipper.md](02-log-shipper.md) for the
client, [03-relay.md](03-relay.md) for the server.

## Why a relay had to exist

The cheapest design is no relay: point the app at the log pipeline's HTTP input directly.
That was the first proposal and it was rejected outright — **exposing the log ingestion tier
to traffic originating outside the corporate network was not acceptable**, and reasonably so.
An ingest endpoint that accepts arbitrary log-shaped JSON from tens of thousands of phones is
a different threat surface than one that accepts it from pods inside the cluster.

So a relay became mandatory rather than optional, which turned out to be lucky. Having a
server-side component in the path is what makes several other things possible at all:

| Capability | Why it needs the relay |
|---|---|
| Trustworthy identity | The installer id on every log line comes from a **verified token claim**, never from the request body. A client-supplied identity field is worthless for attribution. |
| Clock-skew defense | A device with a wrong or manipulated clock can otherwise poison the index. The relay drops entries more than ±24h from server time. |
| Stream discrimination | The relay tags every line `log_source: mobile` or `log_source: relay`, so its own operational logs stay separable from the payload it forwards. |
| A throttle point | Rate limiting and payload caps live somewhere sane, rather than being the log pipeline's problem. |
| Schema tolerance | Best-effort per-entry handling: one malformed entry is dropped with a reason, rather than failing a batch of 100 and forcing the client to resend 99 good ones. |

### The transport that wasn't

Early on, someone pointed at how the company's *firmware* ships logs — `rsyslog` over
mTLS-encrypted syslog/TCP, with an on-disk queue and infinite retries — as a possible
reference. It's a good design for the device fleet and completely wrong for a phone app:

- rsyslog is a Linux system daemon. There's no Android or iOS equivalent and it can't run
  inside the app sandbox.
- Auth is mTLS with per-device X.509 certificates baked into firmware images. Provisioning
  and rotating tens of thousands of *phone* certificates is a real operational program.
- Transport is line-streamed syslog over a long-lived TCP connection. Mobile apps get paused,
  killed, backgrounded, and network-flipped constantly — precisely the regime a daemon model
  isn't built for.
- No batching or compression. Each line is its own frame, which is bad for cellular battery
  and data compared to periodic gzipped batches.

The only transferable signal from that reference was the *destination*: it confirmed the
organization already had a centralized ingest backbone worth aligning to at the **backend**,
not at the client.

## The next hop that didn't need building

With the relay accepted, the obvious next question was how it forwards: a Kafka topic, or a
direct HTTP call into Logstash? There was a whole comparison table — reconnect storms, `acks=all`
durability, backpressure behaviour, who owns which side of the trust boundary. Kafka won on
paper, mostly because a regional cellular outage draining thousands of device queues at once
is exactly the bursty workload Kafka is built for and HTTP inputs handle worst.

The comparison was moot. Reverse-engineering how an existing JVM service in the cluster
actually logged showed the answer: **it writes structured JSON to container stdout, and a
cluster-wide log collector DaemonSet does everything else.** No service in the estate had a
bespoke next-hop client. The relay reuses the same path, which means:

- Nothing to build. No producer config, no partition keying, no HTTP client, no schema
  negotiation.
- Multi-replica concerns evaporate. Every replica's stdout is captured independently by
  container id — no shared volume, no per-replica filename scheme, no ReadWriteOnce-vs-Many
  trap.
- The pipeline's own health — collector lag, Logstash backpressure, index health — is already
  monitored by the team that owns it. Not our alerting surface.

The lesson generalizes past logging: **before designing a transport into shared
infrastructure, go read how the infrastructure is already fed.** The cheapest integration is
usually the one every neighbour already uses, and it's often not what the design conversation
starts from.

### It wasn't quite free

The assumption that "the collector digests arbitrary JSON automatically" did not hold on
first deploy. The pipeline treated the ECS line as plain text and dumped the entire JSON blob
into a single message field — where it promptly exceeded the field's length limit and became
unindexable. It took a one-time pipeline change to enable JSON decoding for the namespace,
after which the fields landed **namespaced under a `json.*` prefix** (`json.message`,
`json.log.level`, `json.log_source`, …) rather than at the top level.

That prefix is itself a feature: it keeps the app's `ecs.version` from colliding with the
collector's own, since the two speak different ECS versions. But it means every query and
dashboard targets `json.*`, and the discriminator fields the collector adds stay top-level.
Worth knowing before you write fifty saved searches.

## Querying it

Two levels of filter on every query:

```
# level 1 — this service, not the other several hundred
kubernetes.labels.app_kubernetes_io/name : "mobile-log-relay"

# level 2 — the payload, not the relay's own chatter
json.log_source : "mobile"
```

Getting level 1 right took some looking. The intuitive discriminators are useless in a shared
chart: the container name is a constant baked into the chart, and the platform's own app tag
is a constant too. The Kubernetes recommended labels (`app_kubernetes_io/name` and
`/instance`), populated per-deployment by the shared chart and surfaced by the collector, are
the fields that actually vary per service.

Level 2 has a subtlety worth stealing: the relay's controller tags its own lines, but
framework and startup logs carried no `log_source` at all and rendered as empty in Kibana. A
small structured-logging customizer defaults `log_source: relay` on any line that doesn't tag
itself, returning nothing when the field is already present. Now the two values *partition*
the service's entire stream, so `log_source: relay` is an exhaustive filter with no gaps —
which matters the moment you build a dashboard panel that assumes the two counts sum to the
total.

## What the log stream looked like

Once real traffic flowed, the volume distribution decided the rollout policy:

A real device on staging, shipping *every* level, gave the distribution that decided the policy:

| Level | Share of shipped lines |
|---|---|
| INFO | **99.75%** — and 96% of that was a single network category |
| WARN | ~0.1% — mostly missing-translation noise |
| ERROR | ~0.1% |

Shipping everything was never going to be affordable or useful. Production ships at `WARN`
and above via a remotely-tunable minimum level — roughly a 400× reduction — with INFO
available on demand when someone needs it for targeted debugging. Verified in production eight
days after rollout: mobile `INFO` volume is **zero**, so the min-level gate is doing its job.

What arrives instead, at full fleet scale (measured 12 Aug 2026, 24h):

| Stream | Volume |
|---|---|
| mobile `ERROR` | **515,458** |
| mobile `WARN` | ~440,000 |
| relay's own logs | ~117,000, almost all INFO |

For scale: the week before the rollout, mobile `ERROR` ran at ~2,000/day. Whatever you measure
pre-ramp, assume the real number is two to three orders of magnitude away, and design for that
rather than for what you can see.

This is worth measuring *before* designing retention. The capacity conversation with the
infrastructure team went much better with a measured per-session line count than it would
have with the initial estimate, which spanned two orders of magnitude.

## Audit the logs before you ship them

One genuinely high-value step happened before any of the pipeline existed: reading a single
session's log file end to end and asking what any of it was for.

A ~2.5-minute flow produced 484 lines. About 70% was noise:

- A configuration list of 384 items dumped verbatim into one ~4,500-character line — three
  times per session, because a save path re-read and re-parsed its own write.
- Twenty-plus feature flags each logging "fetching flag X" plus a request-started and
  request-finished pair — sixty lines to report that twenty flags all returned 200.
- Six lines of HTTP-library boilerplate per error, explaining what a 500 status code means and
  linking to documentation, with zero diagnostic value.

Meanwhile the actual failure in that session — a 500 on a validation call — logged only
`Failed to validate: 500`. The server's error body, the part that says *why*, was visible only
in an analytics event and never in the log.

**Shipping logs turns log quality from a local matter into a bandwidth, storage, and
signal-to-noise problem.** Cutting the volume offenders and adding the missing context was
cheaper than paying to transport and index the noise forever — and it's much easier to justify
before the pipeline exists than after.

---

**Next:** [02-log-shipper.md](02-log-shipper.md) — the client side.
