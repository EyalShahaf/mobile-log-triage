# 08 · State and memory

What the platform remembers between runs, why it's split the way it is, and the failure mode
that shared memory introduced.

## Two questions, two stores

The instinct is one table. It's wrong, and the reason is that two different questions need
different stability properties:

| Store | Answers | Stability requirement |
|---|---|---|
| `triage_signatures` | *"Have we seen this pattern before?"* | Must be **token-stable** — the new-vs-seen arithmetic depends on it ([05](05-fingerprinting.md)) |
| `triage_insights` | *"What do we actually know about it?"* | Append-only history of conclusions, from either workflow |

Merging them breaks the first one. Free-form questions from the interactive path are often
one-off traces that aren't clustered signatures at all; writing those into the dedup store
creates junk rows and corrupts the counts the digest depends on. Keeping them apart costs one
extra table and protects the only piece of arithmetic in the system that has to be exactly
right.

A third table, `triage_runs`, is the audit ledger — one row per execution. That one's for
[supervision](10-supervision.md).

## Picking the store

An earlier design had Redis for fast counters plus a git-backed markdown knowledge base for
durable truth. Two tiers, deliberately: cheap-to-lose counters separate from versioned,
reviewable conclusions.

It was a good design for the constraint it was solving — an available Postgres credential whose
persistence across restarts was *unverified*, and whose name suggested it was in-memory. Building
durability on top of a store you're not sure is durable is how you find out the hard way.

Then the automation platform turned out to have a built-in structured **data table** feature:
durable in the platform's own database, browsable in its UI, zero external dependency. That's
strictly better than either tier, and it collapsed the design.

Worth noting what got *rejected* on the way, because the near-misses are instructive:

- The **in-memory-named Postgres credential** — used by 23 other workflows, which is exactly the
  kind of social proof that gets you to skip the durability question.
- A **Redis credential** — real and durable, kept as a fallback, unnecessary.
- The platform's **memory sub-nodes** — these are LLM *conversation* memory. Superficially the
  right name, entirely the wrong tool. Easy mistake to make from the node palette.

And one practical constraint that shaped the code: the platform's public API could **insert and
list** rows, and **create tables with columns**, but not update or delete rows. So the workflow
does upserts through the in-graph table node (which has full CRUD) while the setup script uses
the API. Deletion is UI-only, which means a bad row is a manual cleanup — plan a seeding
strategy accordingly.

## Upsert, verified

The pattern:

```
load all rows (return-all, execute-once, always-output-data)
  ↓
dedup + classify vs. store  — carry first_seen / ticket / suppressed forward
  ↓                            key on the stable fingerprint, emit all signatures + a research flag
research the flagged ones
  ↓
upsert: update existing fingerprints, insert new
```

Verified over three consecutive runs: run 1 inserted 25 signatures as `new`; runs 2 and 3
**updated in place** — stable row ids, `runs_seen` incrementing, no duplicates — `status` moved to
`seen` so the digest emptied out, and manually-added ticket annotations survived even on runs
that produced no findings.

That last clause is the one to actually test. "Does my write-back preserve the human's edits?" is
where these systems quietly destroy the curation that makes them useful.

Two implementation gotchas, both cost an hour:

- The upsert matched on a filter condition rather than the node's declared matching-columns
  field. Read what the node actually does, not what its labels suggest.
- The write-back node needs *always-output-data* set, or on quiet days (no findings) the whole
  write-back branch never executes — so a quiet day silently fails to record that it was quiet.

## The shared case-file

Both workflows — the daily digest and the interactive [Ask](09-delivery-and-ask.md) path — read
*and* write `triage_insights`, keyed on the same fingerprint the dedup store uses. So conclusions
compound: the digest surfaces prior interactive answers, and Ask builds on the digest's findings
("we previously concluded…").

Design details that mattered:

**Append and read-latest, not upsert.** Keeps the history — "investigated three times" is
information — and dodges a real hazard: an upsert keyed on a field that's occasionally empty
collides all the empty-keyed rows into one. Reads dedupe to the newest per fingerprint.

**Normalize the join key on the way in.** The model returns either a hash or a raw pattern
depending on how the question was phrased, so the write path re-normalizes to the same hash the
dedup store uses. Two stores keyed "the same way" that aren't actually keyed the same way is a
join that silently returns nothing, forever, with no error.

**Execution order in a graph is not what the picture implies.** A node with two branch inputs
from a common source *can* run before the second branch finishes. This was observed live: the
prompt-building node ran before the insights load completed, so the agent got an empty prior-conclusions
block and nobody noticed. The fix is a **linear chain** — load A → load B (execute-once) — reading
both via explicit node references rather than trusting the merged input. If a graph tool lets you
draw a fan-in, verify it actually joins.

## The echo chamber

The most interesting failure in the platform, and the one most likely to recur in anyone else's.

**What happened.** Someone asked the agent about a crash. It replied, confidently:
*"Confirmed — this is tracked as ticket X."* The blame was right; the ticket was not. Ticket X
was a **test-coverage** ticket that happened to touch the same file. The crash was untracked.

**The chain, which is the valuable part:**

1. The one-time seeding baseline had recorded the nuance correctly in prose: *"ticket X is
   adjacent to this area, not tracking this bug — file it under the epic."*
2. Seeding flattened that into the row's single `jira_key` field. **The nuance had nowhere to
   live.** A one-line prose caveat became a bare foreign key.
3. The prompt said, reasonably: *"if it matches a known signature, cite its ticket and status —
   do not re-investigate."* So the agent **skipped the issue-tracker check** and echoed the field.
4. It then counted the catalog entry **and** a prior stored insight as *two independent signals*
   — and graded the answer **Confirmed**.
5. Both descended from the same seed. The prior insight had *itself* inherited the ticket from
   the catalog a week earlier. And this run wrote its "Confirmed" conclusion back — making the
   echo self-reinforcing.

The tell that exposed it: the answer cited a culprit commit and a ticket **with no link between
them**. The commit's subject didn't mention the ticket. The ticket had been bolted on from the
catalog rather than derived from the evidence.

**Three fixes, all cheap:**

1. **Clear the bad seed.** A stale value in memory keeps producing wrong answers no matter how
   good the reasoning above it is.
2. **A cataloged ticket is a claim to verify, not a fact.** Both prompts now treat a stored
   `jira_key` as something to check against the issue tracker *this run* before attaching it or
   grading Confirmed. Adjacent ≠ tracking.
3. **A catalog entry and a catalog-derived insight count as ONE signal.** This is the real repair.
   The two-signal rule was sound; the implementation had no notion of provenance, so two
   *copies* of one signal passed a test designed to require two *sources*.

**The generalizable lesson**, which applies to any agent with persistent memory:

> A shared case-file can become an echo chamber. A cached fact laundered through a stored
> conclusion *looks* like independent corroboration. "Confirmed" requires genuinely independent
> signals — so your corroboration rule needs to track **provenance**, not just count citations.

This is what [06](06-research-loop.md#memory-that-compounds--carefully)'s rule — *recall prior
findings as leads to verify, never as evidence* — is defending against. Having the rule written
down was not sufficient; the enforcement had to be structural.

A secondary finding worth recording: the live fingerprint for this pattern differed from the
seeded one, which means the seeding predated the fingerprint normalization fix and left orphans.
Migrations leave sediment.

## Store sediment

On the subject of sediment: because row deletion was UI-only, the fingerprint-normalization
migration left 72 obsolete rows behind. They're **inert** — the dedup pass only iterates current
signatures, and the write-back only upserts current ones, so orphans are never read or written.
Cosmetic clutter, cleared by hand when convenient.

Worth saying because the alternative was worse: a migration that *deleted* the old rows through
a path the API didn't support would have been a scripting adventure with a real chance of losing
the annotations. Leaving provably-unreachable rows in place and documenting why is the cheaper
correct answer.

---

**Next:** [09-delivery-and-ask.md](09-delivery-and-ask.md) — getting it in front of people.
