# Screenshots

| File | What it is |
|---|---|
| [`digest-workflow.png`](digest-workflow.png) | The daily digest workflow's canvas — 31 nodes across four stages |
| [`ask-workflow.png`](ask-workflow.png) | The interactive Ask workflow — 24 nodes, most of the interesting ones defensive |
| [`dashboard.png`](dashboard.png) | The supervision and spend view, rendered from the synthetic sample data |
| [`service-scaffold.png`](service-scaffold.png) | The developer-portal form that scaffolded the blame service — repo, Dockerfile, CI, deploy and ingress |
| [`social-preview.png`](social-preview.png) | The repo's share card |

## Provenance

The two canvas captures are **real screenshots of the running workflows**, with four internal
details removed from each: the org name in the sticky-note title, an internal ticket key, an
internal tool name in a stage-label parenthetical, and (digest only) a caption showing the log
cluster's hostname. Each region was covered with its sampled local background colour and, where
it carried text worth keeping, redrawn in a matching font — so these read as clean captures
rather than censored ones. Everything else is untouched: node names, topology, stage bands.

Worth noting how the coordinates were found, because the first attempt was wrong. Eyeballing
5-pixel text off zoomed crops was off by two pixels, which clipped the last letter of
"Investigate" and the top of a node label. The fix was to stop guessing: scan the image for
dark-pixel column runs, find the largest inter-run gap (the word boundary), and erase from
there. Deterministic, and it caught a second error where an earlier estimate had erased the
*front* of a label instead of its trailing parenthetical.

The scaffolding capture is cropped to the modal — the dimmed page behind it was internal — with
the service name replaced and a second owner's chip removed. Note for anyone doing the same: a
chip's rounded end-caps sit a few pixels outside its text run, so a rect measured from the text
leaves two faint grey arcs behind. Measure the fill, not the glyphs.

The dashboard capture is **not** a screenshot of the production page. That one carried a real
customer site id and inverter serial in its insights panel, plus an internal classification
marking — so instead, [`dashboard/index.html`](../dashboard/index.html) reproduces the same
layout from the [synthetic sample data](../examples/), and this PNG is a capture of that. It's
an openable page rather than a picture, which is more useful anyway.

## Reading the canvases

Both graphs are laid out in four stage bands, matching the docs:

**Digest** — [`docs/04-triage-agent.md`](../docs/04-triage-agent.md)
1. *Scan & cluster* — schedule → 24h of errors → fingerprint signatures
2. *Dedup & gate* — load seen-state → dedup + rank → collect → prior insights → anything new?
3. *Investigate* — the model with its tools → parse findings → version-exact blame
4. *Deliver & persist* — digest or all-clear to chat, then three write-backs

**Ask** — [`docs/09-delivery-and-ask.md`](../docs/09-delivery-and-ask.md)
1. *Receive & guard* — trigger → re-fetch the full message → **the guard node**
2. *Ground in the case-file* — known signatures + prior insights, as a linear chain
3. *Investigate* — the same model and tools
4. *Answer & record* — parse → blame → pre-post dedup → reply in-thread → write back

A few things are more legible on the canvas than in prose. The `anything new?` branch in the
digest is visibly the gate — one arm carries the whole investigation, the other goes straight to
a two-node all-clear. In the Ask graph, `fetch thread replies → post only if unanswered` sits
between building the reply and sending it, which is the
[race-free duplicate guard](../docs/09-delivery-and-ask.md#the-dedup-that-had-a-race). And the
model node's three sub-nodes hanging below it are the whole tool surface: one model, one log
tool, one issue tool.
