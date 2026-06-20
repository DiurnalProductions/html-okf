---
id: html.meta-tags
type: concept
title: Meta Tags
description: The meta element for document-level name-value metadata — charset, viewport, description, and social sharing properties.
tags: [html, metadata, meta, seo]
prerequisites:
  - html.head-element
related:
  - html.seo-structure
  - html.link-relations
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta
timestamp: 2026-01-01
---

## Summary

`meta` elements declare **named properties** about the document in the `head` subtree. They use `name`/`content`, `property`/`content` (Open Graph), or special attributes like `charset` and `http-equiv`. Meta tags do not render visible content — they inform browsers, search engines, and social platforms.

## Mental model

Meta nodes are **key-value leaves** on the head branch:

```
head
├── meta [charset="utf-8"]
├── meta [name="viewport" content="..."]
├── meta [name="description" content="..."]
├── meta [property="og:title" content="..."]
└── title
```

Order matters for some properties (`charset` should appear early). Each meta node is a void element — no children, just attributes carrying document facts.

## Example

```html
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="OKF knowledge base for HTML semantics and structure.">
<meta name="robots" content="index, follow">
```

## Common mistakes

- Duplicate conflicting `description` meta tags.
- `viewport` disabling zoom (`user-scalable=no`) — accessibility harm.
- Keyword stuffing in `meta name="keywords"` — largely ignored, adds noise.
- Open Graph tags in `body` instead of `head`.
- Relying on meta description that mismatches actual page content.

## Related concepts

- [Head Element](/concepts/head-element.md) — Parent container
- [SEO Structure](/concepts/seo-structure.md) — Broader discoverability markup
- [Link Relations](/concepts/link-relations.md) — Complementary head metadata via `link`
