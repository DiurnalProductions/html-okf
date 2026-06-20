---
id: html.iframes
type: concept
title: Iframes
description: The iframe element as a nested browsing context — embedding another HTML document tree inside the current page.
tags: [html, iframe, embedding, browsing-context]
prerequisites:
  - html.media-embedding
related:
  - html.document-structure
  - html.media-accessibility
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe
timestamp: 2026-01-01
---

## Summary

An `iframe` creates a **nested browsing context** — a separate document tree loaded inside a hole in the parent page. The parent tree contains an `iframe` node; the child document has its own `html` root, `head`, and `body`. This is embedding at the document level, not merely displaying a media file.

## Mental model

The page tree contains a **portal to another tree**:

```
body
├── main
│   └── p
└── iframe [src="widget.html"]
    └── (separate document tree)
        html
        ├── head
        └── body
            └── ...
```

Parent and child documents are isolated by default (separate DOM, separate origin rules). The `title` attribute names the embedded context for assistive technologies. `sandbox` can restrict child capabilities.

## Example

```html
<iframe
  src="https://example.com/embed/chart"
  title="Interactive sales chart"
  width="600"
  height="400"
  loading="lazy"
></iframe>
```

## Common mistakes

- Missing or generic `title` — users cannot identify embedded content.
- Embedding untrusted content without `sandbox` restrictions.
- Using `iframe` for same-page layout instead of semantic HTML structure.
- Zero-size iframes for tracking — accessibility and privacy concerns.
- Expecting parent CSS to style child document contents — separate trees, separate stylesheets.

## Related concepts

- [Media Embedding](/concepts/media-embedding.md) — Resource embedding overview
- [HTML Document Structure](/concepts/document-structure.md) — Each iframe has full structure
- [Media Accessibility](/concepts/media-accessibility.md) — Naming embedded contexts
