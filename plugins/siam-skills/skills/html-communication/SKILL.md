---
name: html-communication
description: Use when the user asks to communicate through an HTML document.
metadata:
  harness: [claude, codex]
  platform: [darwin, linux]
  scope: fleet
  requires: "npx (postplan is run via npx)"
---

# HTML Communication

## When to Use

Use this skill when the user wants a plan, spec, write-up, findings, summary,
report, comparison, or set of UI mocks presented as readable HTML.

Do not use it for HTML that ships as part of a product.

## Document

Create one self-contained HTML file, capped at 512 KB.

- Write it like a spec, not a landing page: dense, scannable, no hero,
  decorative chrome, marketing voice, or em dashes.
- Default to true black (`#000`), white primary text, and dark gray only for
  secondary surfaces or accents.
- Make it mobile-readable with a responsive viewport and no fixed-width layout.
- Use semantic HTML, inline CSS, inline SVG, and HTTPS or data-URL images.
- Use an inline classic script only when interactivity materially helps. Keep
  scripted pages useful without JavaScript; the sandbox blocks storage, fetch,
  workers, frames, forms, and popups.
- In script-free files, give external links `target="_blank"` and
  `rel="noopener noreferrer"`. If any script exists, omit `target="_blank"`.

Never include external or module scripts, inline event handlers, `javascript:`
URLs, forms, frames, embeds, objects, applets, meta refresh, linked stylesheets,
secrets, private URLs, or local filesystem paths.

## Visuals

Make visuals look better than the first version that works. Before uploading,
give charts, illustrations and mocks one more pass on type, spacing, color and
detail. Polish the content itself; the ban on decorative chrome still holds.

When the content has numbers, comparisons, or a timeline, build the page
around charts, not paragraphs. Start from
`references/starter.html` (tested headline, bars, before/after, stat row,
line chart, A-vs-B line split at 50%, dot plot with a normal band, legend,
footer).

- Headline states the finding with its number ("Hydrogen is 3x faster than
  Carbon"); an optional gray second line holds the qualifier.
- Two or more numbers in a sentence become a chart: bars for comparisons,
  stacked bars for phases, same-scale bars plus "72x" for before/after, a
  stat row for key metrics, a line with a normal band and numbered events for
  trends, tick strips for per-entity activity.
- One accent for the point, gray for the rest. Label marks with their
  values, big totals on the right, small legend at the bottom.
- Display face for the headline and big numbers, mono for units, axes and
  footer, `tabular-nums` everywhere.
- One mono footer line: source, sample size, dates, method.
- No chart library: the starter is hand-written HTML, CSS and inline SVG,
  which is also all Postplan allows. For dense data (hundreds of points,
  scatter, log scales), render a static SVG in Node with Observable Plot or d3
  plus `jsdom`, inline it, and restyle it to these rules.
- Fonts: system sans and mono (`-apple-system`, `ui-monospace`) for most
  pages. For a condensed or serif headline, embed one woff2 as a data URL
  from `https://cdn.jsdelivr.net/npm/@fontsource/<font>/files/<font>-latin-<weight>-normal.woff2`
  (Bebas Neue or Anton condensed, Source Serif 4 serif, JetBrains Mono;
  about 15 to 20 KB each).
- Check at desktop width and at 390px (`html_preview` in T3). Redo it if
  there is no chart or a label is clipped.

## UI Mocks

When the user asks for variants:

- Render real styled variants, not descriptions.
- Label them `A`, `B`, `C`... for easy selection.
- Lay them out for direct comparison.
- Keep one file across iterations so its Postplan URL stays stable.

## Publish

Uploading is part of this skill. Do not stop at the local file.

1. Write the HTML file locally. If it lives in a git repo, commit before
   uploading: the CLI records the repo's commit per version, and uploading
   with uncommitted changes marks the version "dirty" with a stale message.
2. Run `npx postplan upload <file path>`.
3. Report the URL that Postplan prints, plus the local path.

Re-upload the same absolute path to update the existing URL. Use
`npx postplan upload <file path> --new` only when a new draft is wanted.

If validation fails, fix the markup and retry. If a scripted upload needs
authentication, ask the user to run `postplan auth set <api-key>`, then retry
without removing the requested interactivity.

Never open a browser or claim the document is hosted before upload succeeds.
Do not verify in a browser unless the user asks.

## In T3 Code

When the `mcp__t3-code__*` tools exist, show the page in the thread after a
successful upload with `html_preview` then `html_render`, passing the file
`path` (inline `html` costs the whole file in tokens).
