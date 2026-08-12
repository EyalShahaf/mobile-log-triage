# 09 · Delivery and Ask

Two ways the platform reaches people: it **pushes** a digest every morning, and it **answers**
when asked. Same brain, same memory, opposite direction.

## Push: the daily digest

Posted to a private team channel at a fixed morning hour. The delivery decisions were mostly
about trust, not mechanics.

**Meet the team where they already are.** The digest goes to the chat tool the team lives in, not
to email and not to a dashboard someone has to remember to open. A finding nobody reads is
indistinguishable from a finding nobody produced.

**Reuse an existing bot credential.** There was already a service identity in the automation
platform authorized to post. Using it turned "delivery" from an OAuth provisioning project into a
node configuration — which is what let the first end-to-end version ship in days rather than
after a permissions conversation.

One thing this surfaced: that bot had only ever posted to *group chats* across the organization.
Posting to a **channel** is a different API resource with different scope requirements, and being
the first workflow to need it meant verifying the scope existed rather than assuming it.

**Post an all-clear on quiet days.** When nothing is new or surging, a one-line heartbeat instead
of silence. This is not decoration:

> Silence is ambiguous. "Nothing to report" and "the job is broken" look identical in a chat
> channel, and the second one can persist for weeks.

The heartbeat makes liveness observable by the same people who'd notice its absence.

**Human-in-the-loop first, autonomous second.** For the first stretch, a person reviewed the
digest before it went out. Automating the posting is a one-line change and was deliberately not
made until the content had earned it. An automated channel that posts something embarrassing in
week one doesn't get a week two.

### The card

Per finding: a severity indicator, the signature title, blast radius, the culprit with a link to
the exact blamed line, linked tickets, and the graded resolution with its how-to-confirm. Findings
separated by dividers; sections headed and bolded rather than run together as prose.

Formatting got a dedicated pass late on, and it was worth it. A wall of text containing correct
information gets skimmed and forgotten. Two specific fixes:

- **Put the answer in its own paragraph**, first. Not buried after the evidence that supports it.
- **Delete promises the system doesn't keep.** The footer had said "reply in-thread to follow up"
  from a version where that worked. It didn't anymore — see [multi-turn](#multi-turn-and-the-trigger-that-doesnt-fire).
  A stale affordance is worse than a missing one.

## Pull: the Ask workflow

Post a message containing a signal keyword in a dedicated channel; the agent investigates and
replies **in-thread**.

```
chat trigger (new channel message)      ← change notification, thin payload
  → parse ids → re-fetch the full message via the platform API
  → guard + parse the question                        ← the important node
  → load known signatures → load prior insights       ← LINEAR chain, order matters
  → build agent input   (question + catalog + PRIOR INVESTIGATIONS + conversation history)
  → investigate         (same model, same log/issue tools)
  → parse answer        (robust JSON extraction)
  → blame enrich        (call the blame service if it looks like a code exception)
  → build reply
  → fetch thread replies → post only if unanswered    ← race-free duplicate guard
  → reply in-thread
  → write insight → write run row
```

![The Ask workflow canvas — 24 nodes in four stage bands](../screenshots/ask-workflow.png)

Sixteen nodes on the main path, and most of the interesting ones are defensive. Note `fetch thread replies → post only if unanswered` sitting between building the reply and sending it — that is the [race-free duplicate guard](#the-dedup-that-had-a-race), and it has to be there rather than earlier.

### The trigger delivers almost nothing

The change notification contains an id and a reference — **no text, no sender**. So the full
message has to be re-fetched through the platform's API. And the platform's chat node can only
*post root messages*, so both the re-fetch and the in-thread reply go through direct API calls
using the bot's credential rather than through the convenient node.

Generalizable: **verify the trigger's actual payload before designing around it.** The
documentation describes the event; the payload is what you get.

### The guard, and the infinite loop

The single most important node runs on *every* channel message and decides whether to answer. It
must handle five things, and the first one is not optional:

**1 · Idempotency.** Answer each message id at most once.

Here's why, and it is a genuinely nasty interaction:

> **Posting the reply mutates the root message** — it now has a reply. The platform fires a
> *fresh* change notification for the **same root message id**. Without deduplication, that
> re-fetches the original question, answers it again, posts another reply — which mutates the
> root message again.

An infinite loop, live, four duplicate answers deep before it was stopped. Nothing in the design
predicted it, because the trigger is described as firing on new messages and this was, formally,
a change to an existing one.

**2 · Self-exclusion.** Never answer the bot itself — checked on the user field, the application
field, *and* a name pattern. Belt and braces, because the identity of your own bot arrives
differently depending on how the message was posted.

**3 · Single-shot.** Skip messages that are themselves thread replies.

**4 · Signal keyword** in the HTML-stripped body. With a gotcha: **the reply footer must not
contain the trigger phrase**, or the bot's own replies match the signal and you are back to
loop-adjacent behaviour by a different route.

**5 · Freshness backstop.** Ignore messages older than ten minutes, so a backfill or a
re-delivery of old notifications doesn't produce a burst of answers to last week's questions.

Expected benign side effect: every answered question produces one extra short execution — the
echo — which halts at the guard. Harmless, and worth documenting so it doesn't read as a bug in
the run ledger.

### The dedup that had a race

The idempotency check used the workflow's static data, and that has a subtle flaw: **static data
commits at execution end.** When the same message is delivered twice and the runs overlap — more
likely with a slow agent (~86 s) and duplicated subscriptions — the second run reads an *empty*
seen-set and answers again. Observed live: one duplicate reply.

The race-free fix is a **pre-post check**: immediately before replying, fetch the thread's
replies and abort if the bot has already replied.

```
build reply → fetch thread replies → post only if unanswered → reply in-thread
```

This makes a duplicate structurally impossible for the real seconds-apart case, because the
check reads the same shared state the reply writes. The general principle: **when you need
mutual exclusion, check the resource you're about to mutate, not a local cache of your intent.**

An operational rule fell out of it too: **edit the workflow while deactivated, activate last.**
Editing an active workflow churned the platform's change subscriptions and left orphaned ones
delivering duplicates — which was what made the race frequent enough to observe.

### Parsing the answer

The agent returns one JSON object:

```json
{ "answer": "...", "confidence": "Confirmed|Likely|Hypothesis|Needs-investigation",
  "root_cause": "...", "blame_query": "...", "source_layer": "...",
  "known_match": { "fingerprint": "...", "jira": "..." },
  "jira_keys": ["..."], "evidence": ["..."], "how_to_confirm": "..." }
```

Except sometimes it doesn't — sometimes it wraps the JSON in prose, or in a fenced code block.
So extraction is layered: try the fence, else take from the first `{` to the last `}`, else fall
back to a degraded answer that still posts something useful. Plus a prompt rule demanding JSON
only.

**Always build the tolerant parser.** A strict parser that's right 95% of the time produces a
silent failure every twenty questions, and the fallback path costs ten lines.

One field deserves a note: `blame_query` must be a **logged-message literal**, never a stack
frame or a framework symbol. The model will happily offer `NullPointerException` or a class name,
and grepping the source for those returns hundreds of matches or none. The prompt has to be
explicit that this field is "text you saw in the log", not "the name of the problem".

### Validated

Two real questions, end to end: *"QR scanning errors?"* → **Likely**, matched an existing ticket,
culprit line identified with an approximate-ref caveat (no version was supplied). *"Image load
errors?"* → **Confirmed**, three linked tickets. One clean in-thread reply each; the echo
execution correctly skipped; both table writes landed.

## Multi-turn, and the trigger that doesn't fire

Follow-up questions in the same thread were the obvious next feature, and it was built: the guard
accepting replies, a thread gate for transcript and turn count, a three-turn cap with a polite
notice, conversation history in the prompt.

Then it was tested live, and produced the definitive finding:

> **The channel-message trigger fires only on top-level messages. Never on thread replies.**

A follow-up reply produced **zero executions**. Every event the workflow had ever received had a
null reply-parent — including the "re-notifications" that caused the infinite loop, which had
always been *root* re-deliveries, not reply events. The platform delivers replies via a resource
the trigger doesn't watch.

So true in-thread multi-turn needs a **poller**: a scheduled workflow that reads recent active
threads from the run ledger, fetches each thread's replies, finds an unanswered user follow-up,
and runs the investigation core — ideally by calling it as a sub-workflow rather than duplicating
the agent.

**That was deferred**, and the reasoning is worth being explicit about: a poller is a real
subsystem with its own executions, failure modes, and cost, in service of a nice-to-have. The
single-shot path — one question, one investigated answer — was working perfectly. So the
multi-turn code was reverted to keep the live workflow clean, and the design captured here.

**The actual lesson is about sequencing.** The plan had explicitly flagged this capability as
unverified and had listed "confirm the trigger fires on replies" as a five-minute de-risking step
to do *first*. That step got interpreted as "we've been receiving events that look like replies,
so it works" — reasoning from an assumption about events already in hand rather than capturing a
real reply event.

> Verify a trigger-fires-on-X assumption by producing a real X and watching for the execution.
> Not by inferring it from traffic you already have.

Two seams were built into the single-shot version so the fast-follow stays a drop-in rather than a
retrofit: the **thread key is persisted** on every run, and the prompt already accepts a
`conversation_history` block that is simply empty. Both were free at build time and both are the
painful part to add later.

---

**Next:** [10-supervision.md](10-supervision.md) — knowing what it did and what it cost.
