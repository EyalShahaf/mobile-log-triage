# Workflows

Sanitized n8n exports of both workflows, plus the schemas for the three data tables they
share. These are the real graphs — node topology, all the code nodes, and the full agent
system prompts — with every internal value replaced by a placeholder.

| File | Nodes | What it is |
|---|---|---|
| [`digest.workflow.json`](digest.workflow.json) | 31 | The scheduled daily digest — scan → cluster → dedup → investigate → blame → post → persist |
| [`ask.workflow.json`](ask.workflow.json) | 24 | The interactive path — a question in chat → an investigated answer in-thread |
| [`data-tables.schema.json`](data-tables.schema.json) | — | The three shared stores, with column semantics |

The commentary for both lives in [docs/04-triage-agent.md](../docs/04-triage-agent.md) and
[docs/09-delivery-and-ask.md](../docs/09-delivery-and-ask.md).

## What was replaced

Nothing here works out of the box, deliberately — every value that pointed at real
infrastructure is now a placeholder you have to fill in.

| Placeholder | What goes there |
|---|---|
| `https://kibana.internal.example.com` | Your Kibana / Elasticsearch host (the digest queries `/internal/bsearch`) |
| `https://mcp-gateway.internal.example.com/mcp` | Your MCP gateway endpoint, or swap the node for direct tools |
| `https://blame-service.internal.example.com` | Your [blame service](../docs/07-version-exact-blame.md) |
| `https://git.example.com/org/mobile-app` | Your git host, for the deep links in the digest card |
| `https://example.atlassian.net` | Your issue tracker |
| `logs-*` | Your log index pattern |
| `mobile-log-relay` | Your service's `app_kubernetes_io/name` label value |
| `REPLACE_WITH_YOUR_TEAM_ID`, `19:REPLACE_WITH_YOUR_CHANNEL_ID@thread.tacv2` | Your chat team and channel ids |
| `REPLACE_WITH_YOUR_BOT_USER_ID` | Your bot's user id, for the self-exclusion guard |
| `REPLACE_WITH_{SIGNATURES,INSIGHTS,RUNS}_TABLE_ID` | The three data-table ids, on every Data Table node. The node's `cachedResultName` still shows which table each one wants |
| `REPLACE_WITH_YOUR_PROJECT_ID` | Your n8n project id, in the same nodes' cached URLs |
| `ABC-123` / `XYZ-456`, and the `(?:ABC|XYZ)` regexes | Your issue-key prefixes |
| Credentials | Referenced **by name only**, with no ids. Create your own and re-select them on each node |

Credential blocks carry a name and nothing else. No keys, tokens, or credential
identifiers are present in either file — the export format references credentials rather
than embedding them, and the ids have been stripped as well.

## Importing

1. **Create the three data tables first**, from
   [`data-tables.schema.json`](data-tables.schema.json). The workflows reference tables by
   id, so they have to exist before the nodes can be repointed.
2. **Create the credentials** you need: a model provider, whatever log and issue-tracker
   tools you're using, and a chat bot with permission to post to a channel.
3. **Import both workflows.** Expect a wall of validation complaints — that's the
   placeholders.
4. **Repoint every Data Table node** at your table ids.
5. **Fill in the placeholders** from the table above.
6. **Seed the signatures table** before activating, or the first run will treat the entire
   standing backlog as new and produce an enormous digest. See
   [cold start](../docs/04-triage-agent.md#cold-start).
7. **Activate the digest first.** Let it run a few mornings before enabling the interactive
   path — the interactive path reads state the digest writes, and it's much easier to debug
   one direction at a time.

## Things worth knowing before you edit them

Each of these cost real time to find. Longer versions in the docs.

- **Edit while deactivated; activate last.** Editing an active workflow churns the chat
  platform's change subscriptions and leaves orphaned ones delivering duplicate events —
  which is what turns the Ask path's dedup race from theoretical into observable.
  ([D6](../docs/decisions.md))
- **The two table loads must be a linear chain**, with the second set to execute-once, read
  via explicit node references. A fan-in from a common source can execute the downstream
  node *before* the second branch finishes — silently, producing an empty prior-conclusions
  block. ([08](../docs/08-state-and-memory.md#the-shared-case-file))
- **`parse findings` needs always-output-data**, or the write-back branch never runs on a
  quiet day and the run goes unrecorded.
- **Don't remove the guard node's idempotency check.** Posting a reply mutates the root
  message, which re-fires the trigger for the same message id. Without it: an infinite loop.
  ([D4](../docs/decisions.md))
- **Don't put the trigger phrase in the reply footer**, or the bot matches its own signal.
- **The upsert matches on a filter condition**, not the node's matching-columns field. An
  empty condition is a validation error, not a match-all.
- **Scope the MCP tool nodes to specific tools.** They default to exposing everything on the
  server; one malformed tool schema among dozens fails the entire model call.
- **Keep the model call batched.** The agent node runs once per input item, so the `collect
  signatures` node aggregating the ranked set into a single item is what prevents N
  back-to-back calls and the throttling that follows — and it produces better findings.
  ([A7](../docs/decisions.md))

## Regenerating these files

They're produced by a substitute-then-verify script that rewrites every string in the JSON
tree and then re-scans the output against a deny-list of internal markers, failing the build
if any survive. The script lives with the internal source, not here — but the pattern is
worth copying if you ever publish a workflow export: **make the redaction a program with a
test, not a careful read-through.** A 50KB JSON file has too many places for a hostname to
hide.
