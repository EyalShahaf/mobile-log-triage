# Glossary and naming standards

Consistent vocabulary across docs, code, prompts, and the digest. Loose synonyms — "entry",
"error", "alert", "issue" — get mapped onto one of these. This is cheap to establish early and
expensive to retrofit, because the terms end up in table columns, JSON fields, and prompt text.

## The lineage

```
Events ──fingerprint──▶ Signature ──researched in a run──▶ Finding ──persisted/curated──▶ Known issue
```

| Term | Definition |
|---|---|
| **Event** | One raw log document — a single line the app emitted. (Not "entry".) |
| **Fingerprint** | The stable hash identifying a class of events: `hash(normalized pattern)`. See [05](05-fingerprinting.md#the-fingerprint-normalize-then-hash). |
| **Signature** | The human-readable error class the fingerprint points to. *"42 events of this signature."* |
| **Finding** | What the agent produces **per run** for one signature: evidence plus a verdict — severity, trend, blast radius, source layer, blame, graded resolution, how-to-confirm. The unit shown in the digest. **This is "the AI summary."** |
| **Known issue** | The **durable** record for a signature across runs: fault layer, root cause, resolution, owner, code reference. A finding matches one or creates one. |
| **Digest** | The daily set of findings posted to chat. |
| **Investigation trace** | The agent's recorded tool calls and evidence behind a finding — the "see full investigation" click-through. |
| **Source layer** | Where the error originates: `mobile-code` / `webview` / `firmware` / `connectivity` / `backend`. Decides whether to blame code at all. |
| **Blast radius** | Distinct installers / devices / sessions affected. The severity input that matters most, and the reason a verified identity field is worth having ([03](03-relay.md#auth-and-the-static-token-that-wasnt)). |
| **Surging** | A known signature whose rate has spiked against its own baseline. Treated as new for research purposes. |
| **Suppressed** | A signature manually muted — real, understood, and not worth reporting again. |

The Event → Signature distinction is the one worth being strict about. "We had half a million
errors yesterday" and "we had 361 problems yesterday, ten of which mattered" are both true and
only one of them is useful.

## Resolution-confidence ladder

Every finding's suggested resolution carries **exactly one** level:

| Level | Meaning | What gets emitted |
|---|---|---|
| **Confirmed** | Matches a known issue with a verified resolution, or the evidence is conclusive | The fix |
| **Likely** | Grounded in the blamed line plus the symptom; plausible but unverified | The fix **+ the one check that would confirm it** |
| **Hypothesis** | A candidate cause with a discriminating test | *"If X then Y; to confirm, check Z"* |
| **Needs investigation** | Insufficient signal | The concrete next queries or data to gather |

**Rule: never emit a bare fix.** Always attach the confidence level and a **how-to-confirm** —
the discriminating evidence. When unsure, degrade to a research direction rather than guessing.

Two constraints on how *Confirmed* is reached, both learned rather than designed:

- It requires **≥2 independent** corroborating signals ([06](06-research-loop.md)). One signal
  caps a finding at *Likely*.
- **Independent** means different provenance, not different citations. Two copies of one cached
  fact are one signal — see [the echo chamber](08-state-and-memory.md#the-echo-chamber).

## Why the ladder matters more than the accuracy

A triage tool's failure mode isn't being wrong. It's being wrong *confidently*, because that's
what costs the reader time and the tool its credibility — and credibility doesn't come back.

A finding that says *"probably this line; to be sure, check whether X coincides with Y"* is
useful even when the guess is wrong, because the reader knows what they're holding and the check
is right there. A finding that says *"the bug is here"* and is wrong twice teaches everyone to
stop reading.

Grading is what makes it safe for the system to be uncertain out loud.

---

Terms are operationalized in [05](05-fingerprinting.md) (Event / Signature / Fingerprint),
[06](06-research-loop.md) (Finding / Investigation / the ladder), and
[08](08-state-and-memory.md) (Known issue).
