# Diagrams

Three SVGs, each aimed at one thing that's hard to see from prose.

| Diagram | Shows |
|---|---|
| [`pipeline.svg`](pipeline.svg) | Device → relay → shared log pipeline, and **where durability lives** — the constraint that shapes the whole ingest design |
| [`triage-graph.svg`](triage-graph.svg) | The four stages of the daily workflow, plus **the funnel**: ~515,000 events → ~361 signatures → top ~10 → 5–6 findings → 1 digest, or about **90,000:1** |
| [`state-and-memory.svg`](state-and-memory.svg) | The three shared stores, who reads and writes each, and **the echo chamber** — the five steps by which a shared memory came to agree with itself |

## Rendering

Hand-written SVG, no toolchain. Each file:

- Uses CSS custom properties with a `prefers-color-scheme: dark` override, so it reads on
  light and dark backgrounds. The light palette is the default, so if a renderer ignores the
  media query the result is a light card — legible either way, never invisible text.
- Paints its own background rather than relying on the host page's, since a transparent SVG on
  an unknown background is how diagrams end up unreadable.
- Carries a `<title>` and `<desc>` for screen readers, referenced by `aria-labelledby`.
- Uses system font stacks — no embedded or remote fonts.

Nothing is generated, so editing means editing the XML. That's a deliberate trade: these are
explanatory diagrams that change rarely, and a hand-tuned layout reads better than anything a
graph layout engine produces for this kind of annotated figure.

## Embedding

```markdown
![Pipeline](diagrams/pipeline.svg)
```

GitHub renders SVG in markdown. Note that it strips `<script>` — there is none here — and
serves the file through a proxy, so any external reference would break. Everything is inline
for that reason.
