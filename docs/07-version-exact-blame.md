# 07 · Version-exact blame

The one piece of custom code in the platform. A small service with a single job:

```
{ message_literal, app_version }  →  { file, line, commit, author, date, ticket }
```

Given the text of a log line and the app version that emitted it, find the source line that
prints it and who last touched it — **in the code that version actually shipped**.

## Why it has to exist

The plan was to do this with the git host's API and no custom code. Three walls, in order:

1. **The blame API works — but only for a path you already know.** Blame answers "who wrote
   line 88 of this file". It cannot answer "which file contains this string".
2. **The code-search API returned nothing.** The instance had no advanced search indexing, so
   searching for a code string returned an empty array. There was no API path from a log literal
   to a file.
3. **Workflow code nodes are sandboxed** — no shell, no git.

So *something* has to clone the repository and run `git grep`. That something is this service.
It's a deliberately minimal port of the equivalent component in a larger internal RCA agent,
pointed at one repository.

Worth stating the general shape: **a capability gap in a platform API is a legitimate reason to
write code, and it's a much better reason than preference.** The rest of the platform is nodes
in a graph precisely because nothing forced it to be otherwise.

## The version-exact part

This is the bit that's easy to skip and changes the answer.

An installer hitting an error is running a *released build*, not `main`. Blame against the
default branch attributes the line to whoever last touched it since — which for an actively
developed file is frequently someone with no connection to the bug. Worse, the line numbers
drift, so you can blame the wrong line entirely.

So the ref is derived from the reported app version:

```
app_version  3.4.1+340001   →   tag  3.4.1_1_R
```

The tag scheme is non-semver and underscored, so mapping is a `git tag -l '<ver>_*'` and a
pick, not a string format. That's fine — the point is that **the ref is data from the log line,
not a constant.** Everything is then read at that ref, without checkout.

When no version is supplied — an ad-hoc question rather than a digest finding — the service
falls back to the latest release tag and **marks the result approximate**. Saying "this is
approximate because I didn't know your version" is a materially different answer from silently
blaming the tip.

## How it reads git

Four choices that matter:

**One warm persistent clone, not fresh-per-call.** The repository is ~115 MB. Cloning per
request would dominate the latency of everything else.

**Blobless partial clone** — `git clone --filter=blob:none`. Fast first clone, and **full
history retained**, which is what blame needs. The tempting alternative is a shallow
`--depth 1` clone, and it is silently wrong: shallow history attributes *every* line to the tip
commit. You get an answer, it's confident, and it's garbage.

**Read at a pinned ref, no checkout:**

```bash
git fetch --quiet
git grep -n -I -e "<static literal>" <ref>        # literal → file, line
git blame -w -C -C -C -L <line>,<line> <ref>      # line   → commit
git show -s --format=… <commit>                   # commit → author, date, subject
git log --follow -- <file>                        # survive file renames
```

`-w` ignores whitespace changes and `-C -C -C` follows code moved between files — without
those, a reformatting commit or a directory reorganization becomes your culprit. That
reorganization was real: a module had been moved wholesale between directory levels, and plain
blame credited the mover for everything in it.

**Grep the static segments only.** Log messages are templates:

```dart
Logger().error("Download failed for $fileName (Status: ${response.statusCode}) after $retries retries");
```

The interpolations differ per occurrence, so the literal from the log will never match the
source. Strip the templated parts and grep what's static — `"Download failed for"` — accepting
that this sometimes matches more than one site.

## Confidence, including "no"

```
POST /api/v1/blame
{ "query": "Analytics: sendData failed", "app_version": "3.4.1" }

200
{ "ref": "3.4.1_1_R", "sha": "7f0a15dd…",
  "matches": [ { "file": "…/analytics_service.dart", "line": 113, "in_log_string": true } ],
  "blame":   [ { "commit": "7f0a15dd", "author": "…", "date": "2026-04-05",
                 "subject": "…", "jira": "ABC-415", "mr": null } ],
  "confidence": "high" }
```

| `confidence` | Meaning |
|---|---|
| `high` | Exactly one static match |
| `low` | Multiple matches, or the literal was mostly dynamic |
| `none` | Not found — and the agent **records a gap** rather than guessing |

That third value is the important one. A blame service that always returns *something* trains
everyone to distrust all of its output. Returning `none` and having the caller state "couldn't
locate the source line" is the behaviour that makes `high` mean something.

The commit subject also carries the ticket key by convention, so ticket attribution comes free
from a subject-line regex. That's a nice payoff for a commit-message convention nobody enjoys
enforcing.

## Blame is a better regression signal than a log lookback

An unexpected result worth recording.

The question "is this a new regression or a long-standing latent bug?" seemed like a job for the
log history — count occurrences per release, see when it starts. But log history only reaches
back as far as the pipeline has existed, which at that point was *days*.

**The commit date answered it immediately.** A null-dereference the model had guessed was a
regression in the current release was blamed to a commit fourteen months old. Latent, not new —
established from one blame call, no lookback needed.

So blame is wired as a **deterministic downstream call** rather than an agent tool: gate on
`source_layer = mobile-code`, call it, merge the culprit into the finding. It runs on every
eligible finding rather than when the model thinks to ask, because it's cheap and the signal is
too good to leave to discretion.

The general lesson: **a cheap deterministic signal that is strictly better than the model's
guess should not be optional.** Reserve agency for the questions that genuinely need judgment.

## Deployment

Three homes were considered:

| Option | Verdict |
|---|---|
| **Small containerized service** | **Chosen.** The workflow engine has no filesystem or git, so an HTTP call beats a shell-out node, and the clone state lives outside the automation tool |
| Shell-out from a workflow node | Requires the node type enabled plus git plus credentials on the automation host. Fragile, and the internal precedent was explicitly "don't do git in the automation tool" |
| Local, on a laptop | **Used first, deliberately.** Proved the grep-plus-blame-plus-ticket logic against real errors with zero infrastructure. Not reachable from a hosted engine, so dev-only |

That last row is the sequencing worth stealing: **build the risky logic locally first.** The
only genuinely uncertain thing was whether a log literal reliably maps to a source line at all.
Proving that on a laptop in an afternoon retired the project's biggest unknown before any
infrastructure conversation started.

### Let the platform do the platform work

The container itself was never hand-rolled. The organization had a self-service developer
portal with a "create service" golden path, which scaffolds a repository already containing a
Dockerfile, a CI pipeline, Kubernetes deployment values, and — behind one toggle — an ingress URL.

![The service-scaffolding form: a title, a system, owners, and toggles for K8s ingress, cloud deploy, autoscaling](../screenshots/service-scaffold.png)

*One form. The `Use K8S ingress` toggle is the whole deployment conversation.*

So the work was: fill in the form, then add the feature. No Dockerfile written, no Helm chart
authored, no infrastructure ticket filed. Whatever your organization's equivalent is — a
golden path, a service template, a cookiecutter — **find it before you write a Dockerfile.**
The interesting part of this service is fifty lines of `git` invocation; everything around it
was somebody else's solved problem.

Two simplifications in the deployed version:

- **Clone on container start into ephemeral storage**, with periodic fetch — no persistent
  volume. A blobless clone of a 115 MB repo is fast enough that surviving restarts isn't worth a
  volume, a mount, and the permissions argument that comes with it.
- **Non-blocking startup**, so the health check passes while the clone is still running.
  Otherwise the orchestrator kills the pod for being slow to start, forever.

Access is a **read-only deploy token** scoped to the one repository. The service reads code and
history; it has no reason to be able to write anything, and a token that can't push can't be
turned into a supply-chain problem.

`git grep` across the whole tree took ~65 ms against the warm clone. The performance worry was
misplaced; the correctness worries — shallow clones, default-branch blame, moved files — were
the real ones.

---

**Next:** [08-state-and-memory.md](08-state-and-memory.md) — what the platform remembers.
