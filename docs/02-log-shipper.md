# 02 · The log shipper (client)

The Flutter-side component: capture what the app logs, batch it, survive being offline, and
never be the reason the app is slow or the user's data plan is gone.

## Design constraints

1. **Zero app changes at the call sites.** Thousands of existing `Logger().info(...)` calls
   had to keep working untouched. Whatever ships logs hooks the logger, it doesn't replace it.
2. **Nothing on the hot path.** A log call is synchronous from the caller's perspective.
   Enqueuing must be a buffer append — no awaits, no disk writes, no serialization.
3. **The client owns durability.** The server is explicitly *not* allowed to be the only place
   a log line lives ([03-relay.md](03-relay.md)), which makes the on-device queue the source
   of truth for "did this line make it?"
4. **Killable at any moment.** On mobile the common shutdown is the OS killing the process
   with no notice. Any design that relies on a graceful teardown is wrong.

## Where to hook the logger

The existing logger had a single choke point — one private method every level went through —
which looks like the obvious hook. It wasn't. By that point the log had already been formatted
into a display string:

```
2026-05-26 14:33:00 level:info category:Network: GET /sites took 240ms
```

Hooking there means regex-parsing your own formatted output to recover the level, category,
and message you had structured two stack frames earlier. So the hook goes at each **level
method**, before formatting:

```dart
class Logger {
  static void Function(String level, String message, String category)? onLogShipperCallback;

  Future<void> info(dynamic log, {String category = ''}) async {
    final message = log.toString();
    onLogShipperCallback?.call('info', message, category);   // hook FIRST
    await _printLog(_format(LogLevel.info.name, message, category: category));
  }
  // identical in warning() and error()
}
```

Deliberately **not** hooked:

- `debug()` — debug-mode only. It never reaches a release build's diagnostics and shouldn't
  reach the index either.
- Screen-marker helpers — file-only navigation aids, not operational signal.
- Any pre-existing per-screen log callback. Chaining through one of those would have been
  cheaper by one line and would have broken the moment a screen overwrote it.

**The generalizable bit:** hook where the data is still structured. Every layer you let it
pass through is a layer you'll be parsing back out.

## The recursion guard

The shipper logs its own operations — "flush succeeded, 100 entries, 240 ms", "flush failed,
persisted to queue", "draining 340 queued entries". Those calls go through the same logger,
which calls the hook, which enqueues them, which eventually logs about it. Infinite recursion,
reached in the most boring way possible.

Three options:

| Approach | Verdict |
|---|---|
| Zone-local flag (`Zone.current[#shipper]`) | Semantically cleanest; adds zone overhead per call and is harder to debug |
| **Instance boolean flag** | **Chosen.** Dart isolates are single-threaded, so there's no race to lose |
| Bypass the logger entirely for self-logs | Loses the crash-reporter breadcrumb and the local file — the shipper's own operations become invisible exactly when you need them |

```dart
class LogShipper {
  bool _isInternalLog = false;

  void enqueue(String level, String message, String category) {
    if (_isInternalLog) return;                       // recursion guard
    if (!_enabled || _belowMinLevel(level)) return;
    _buffer.add(_buildEntry(level, message, category));
  }

  void _logSelf(String message, {String level = 'info'}) {
    _isInternalLog = true;
    try {
      switch (level) {
        case 'error':   Logger().error(message, category: 'LogShipper');
        case 'warning': Logger().warning(message, category: 'LogShipper');
        default:        Logger().info(message, category: 'LogShipper');
      }
    } finally {
      _isInternalLog = false;
    }
  }
}
```

The shipper's own operations stay visible in local logs, crash-reporter breadcrumbs, and
diagnostic bundles — just not in the central index. Every internal log goes through
`_logSelf()`; calling the logger directly from inside the shipper is the bug this exists to
prevent.

## The offline queue

The in-memory buffer covers the normal case. The on-disk queue covers the case that actually
matters: an installer in a basement with no signal for forty minutes.

Two choices worth calling out.

**Store raw maps, not typed objects.** The codebase had no typed adapters for its local
store anywhere — everything was raw maps in named boxes behind a thin wrapper. Introducing
code generation for one queue would have been a new pattern for future readers to learn, in
exchange for type safety on a structure that is about to be serialized to JSON anyway.
Matching the existing pattern was the right call.

**Evict oldest-first.** The queue is capped (10,000 entries — at ~200 bytes each, about 2 MB
worst case on disk). When a long outage overflows it, the *newest* entries win:

```dart
Future<void> _persistBatch(List<Map<String, dynamic>> entries) async {
  try {
    final box = _store.box(_queueCategory);
    final existing = (box.get(_queueKey, defaultValue: <dynamic>[]) as List).cast<Map>();
    final all = [...existing, ...entries];

    final trimmed = all.length > _maxQueueSize
        ? all.sublist(all.length - _maxQueueSize)     // FIFO eviction
        : all;

    if (trimmed.length < all.length) {
      _logSelf('Queue overflow: dropped ${all.length - trimmed.length} oldest entries',
               level: 'warning');
    }
    await box.put(_queueKey, trimmed);
  } catch (e, s) {
    // The deepest fallback failed: disk full, corruption, sandbox revoked.
    // We can't ship and can't even save locally — ring the crash reporter so the
    // device problem is visible out-of-app. Rare enough not to be noise.
    crashReporter.recordError(e, s, fatal: false,
        reason: 'LogShipper: queue persist failed (lost ${entries.length} entries)');
    _logSelf('Queue persist failed: $e', level: 'error');
  }
}
```

Oldest-first eviction matches the use case: for operational logs you care more about what's
happening now than what happened twelve hours ago. A crash-triage tool would want the
opposite policy, which is worth deciding consciously rather than inheriting from whichever
`removeAt` you typed first.

Note where the crash reporter gets involved: **only** when both the network path *and* the
disk fallback have failed. Ringing it on routine HTTP failures would produce constant noise
about a condition that is self-healing by design.

**Logout clears the queue,** deliberately. The local store's normal categories are wiped on
logout and the queue lives in one of them. Logging out should drop that session's unshipped
logs rather than shipping them under the next user's session.

## Flush triggers

Any of, whichever comes first:

1. Buffer reaches 100 entries
2. A 30-second periodic timer
3. App lifecycle goes to `paused` — the single most important trigger, because it's the last
   moment before the OS may kill the process
4. Connectivity flips false → true — drain the disk queue first, then the live buffer
5. Logout (see below)
6. Explicit dispose

Thresholds 1, 2, and the queue cap are all remote-tunable ([config](#configuration)).

### One flush at a time

The race is unremarkable and guaranteed: the timer fires at t=30s while the buffer also
crosses 100 entries at t=30.1s, and two flushes go out concurrently.

```dart
bool _flushInFlight = false;

Future<void> _flush({String reason = 'timer'}) async {
  if (_flushInFlight || _buffer.isEmpty) return;
  _flushInFlight = true;
  try {
    final batch = List<Map<String, dynamic>>.from(_buffer);
    _buffer.clear();
    final ok = await _postBatch(batch);
    if (!ok) await _persistBatch(batch);
    _logSelf('Flush $reason: entries=${batch.length}, status=${ok ? "ok" : "queued"}');
  } finally {
    _flushInFlight = false;
  }
}
```

A proper mutex would serialize flushes instead of dropping the redundant one. That's worse
here: **dropping a flush is free** — the next trigger is at most 30 seconds away — while
queuing flushes amplifies backpressure into the relay exactly when it's already struggling.

### Drain ordering on reconnect

```
1. Drain the disk queue in FIFO order, batched, through the same POST path
2. Once the queue is empty, flush the live buffer
3. If a batch fails mid-drain, push the remainder back to disk — don't lose ordering
```

Connectivity has a few seconds of stability debounce before this fires, which is fine: the
alternative is thrashing on a flapping connection.

### Shutdown

```dart
Future<void> dispose() async {
  _timer?.cancel();
  _lifecycleSub?.cancel();
  _connectivitySub?.cancel();
  Logger.onLogShipperCallback = null;        // unregister BEFORE the final flush
  if (_buffer.isNotEmpty) {
    await _flush(reason: 'dispose').timeout(
      const Duration(seconds: 1),
      onTimeout: () async {
        final remaining = List<Map<String, dynamic>>.from(_buffer);
        _buffer.clear();
        await _persistBatch(remaining);
      },
    );
  }
}
```

Ordering matters twice. Unregister the hook **first**, so anything logged during teardown
(the store closing, subscriptions cancelling) doesn't enqueue into a shutting-down buffer.
Cancel subscriptions before flushing, so a lifecycle event mid-dispose doesn't start a new
one. And cap the final network attempt at one second — app shutdown must not block on a
socket.

Mostly, though, `dispose()` doesn't run at all. The OS just kills the process. The real
defense is the 30-second timer plus the `paused` flush, which together keep the unshipped
window small enough not to matter.

## Retry, in two layers

A single batch POST fails for many different reasons, and they deserve different responses.

**Layer 1 — in-call retry, for a transient blip.** Exponential backoff with jitter: 200 ms →
600 ms → 1.8 s, ±20%, max 2 retries.

Retry on: connection errors and timeouts, HTTP 5xx, 408, 429.
Do **not** retry on: 4xx other than 408/429 — those mean a bug or a bad credential, and
retrying makes it worse — or TLS errors, which won't fix themselves on attempt two.

**Layer 2 — persist, for a real outage.** When Layer 1 is exhausted, the batch goes to disk
and the next timer or reconnect drains it.

**No drop-and-forget.** A batch is either accepted or persisted. The only path that loses data
is the disk write itself failing, which rings the crash reporter (above).

## Idempotency

Retries mean duplicates, so duplicates have to be free.

**Per batch** — a UUID in an `X-Idempotency-Key` header. Genuinely useful for correlating
"rejected batch X" in the relay's own logs; not load-bearing for deduplication, because the
relay is deliberately stateless and doesn't keep a dedup window.

**Per entry** — the composite `(device_id, session_id, sequence_no)`, embedded in every entry
and used as the Elasticsearch document `_id`. **This is where deduplication actually
happens.** Two deliveries of the same entry produce the same `_id` and the index upserts.

```dart
Map<String, dynamic> _buildEntry(String level, String message, String category) => {
  '@timestamp':  DateTime.now().toUtc().toIso8601String(),
  'log_severity': level,
  'log_message':  message,
  'category':     category,
  'device_id':    _deviceId,     // UUID, generated once, persisted permanently
  'session_id':   _sessionId,    // UUID, regenerated each init()
  'sequence_no':  _sequenceNo++, // monotonic within the session
  // + static context: app_version, os_version, platform, environment
};
```

Both keys, not one: the batch key survives only until the app restarts, while the entry key
makes a retry safe across a restart, a re-queue, and a differently-batched second attempt.
`sequence_no` also reconstructs per-session ordering at query time, which matters because
timestamps from a device clock are not a reliable sort key.

## Configuration

Six values, all server-controlled, none requiring an app release:

| Key | Default | Purpose |
|---|---|---|
| `logShippingEnabled` | `false` | Kill switch. **Defaults off** — a rollout you can't stop isn't a rollout |
| `logShippingMinLevel` | `info` | Minimum level to ship. Set to `warning` in production (see [01](01-pipeline.md#what-the-log-stream-looked-like)) |
| `logShippingEndpoint` | `""` | Relay URL |
| `logShippingBufferSize` | `100` | Flush threshold |
| `logShippingFlushIntervalSec` | `30` | Periodic flush |
| `logShippingMaxQueueSize` | `10000` | Disk queue cap |

These went into an existing remote-properties service rather than the app's feature-flag
system. The distinction was worth being pedantic about: **feature flags were per-site and
per-user booleans; these are global values of mixed type.** Same-looking infrastructure,
different semantics, and putting them in the flag system would have meant abusing it within a
month. The properties service also came with versioning, an audit trail, and per-key revert
— so "who turned off log shipping at 2 a.m. and when" is answerable.

Notably there is **no** `logShippingApiKey`. An earlier draft had one, and it was the right
thing to delete — see the auth discussion in [03-relay.md](03-relay.md#auth-and-the-static-token-that-wasnt).

### Reading config: poll, don't subscribe

The properties repository mutates its cached object in place, so consumers can't observe
changes. Three options for noticing a kill-switch flip mid-session:

| Approach | Latency on a flip | Cost |
|---|---|---|
| **Re-read at the top of each flush** | ~90 s worst case (60 s server cache + 30 s flush interval) | **Zero. Chosen.** |
| Add a change notifier to the repository | Instant | A cross-cutting change well beyond this feature |
| Read once at init | App lifetime | Kill switch only works on next cold start — useless |

Ninety seconds is fine, because of what the kill switch is *for*: an overloaded relay. And an
overloaded relay returns 5xx, which the client already handles by queuing to disk. The switch
is for stopping a sustained problem, not for interrupting one in flight.

That said, a change notifier on that repository is the natural cross-cutting upgrade for any
organization treating remote properties as a hot-reloadable config plane. Recognizing the
right refactor and declining to do it inside an unrelated feature is its own skill.

## Redaction at the source

One decision worth recording because the reasoning is easy to get backwards.

The app logs QR deep-link contents during device commissioning. Those links carry both a WiFi
password field and an HMAC verification field. The password gets masked. **The HMAC does
not** — an HMAC output isn't a credential; its security rests on the server-side signing key,
not on the digest staying secret. Masking it would have cost real diagnostic value ("did this
QR validate, and what did the device compute?") for zero security gain.

Redaction is applied client-side at the source *and* again at the relay as defense in depth.
The client's copy is the one that matters: a field never sent is a field that can't leak.

---

**Next:** [03-relay.md](03-relay.md) — the server side.
