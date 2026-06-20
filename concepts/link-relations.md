---
id: html.link-relations
type: concept
title: Link Relations
description: The link element and rel attribute — connecting the document tree to external resources, stylesheets, icons, and semantic relationships.
tags: [html, metadata, link, rel]
prerequisites:
  - html.head-element
related:
  - html.meta-tags
  - html.links-anchors
  - html.seo-structure
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel
timestamp: 2026-01-01
---

## Summary

`link` elements in `head` (and `rel` on `a` in body) express **relationships** between the current document and other resources. Common `rel` values: `stylesheet`, `icon`, `canonical`, `alternate`, `preload`, `manifest`. These are tree metadata edges — not hypertext navigation for users (except when `a` is used).

## Mental model

`link` nodes are **outgoing typed edges** from the document root metadata:

```
head
├── link [rel="stylesheet" href="app.css"]
├── link [rel="icon" href="favicon.ico"]
├── link [rel="canonical" href="https://example.com/page"]
└── link [rel="alternate" hreflang="es" href="..."]
```

`rel` defines edge semantics. `href` defines target. Multiple links can share a `rel` with different `href` values (e.g., alternate languages). Preload hints prioritize resource fetching without embedding content in the body tree.

## Example

```html
<link rel="stylesheet" href="/css/main.css">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="canonical" href="https://example.com/docs/html">
<link rel="preconnect" href="https://fonts.example.com">
```

## Common mistakes

- Stylesheet `link` in `body` — invalid in HTML; belongs in `head`.
- Missing `rel` — link purpose undefined.
- `canonical` pointing to wrong URL — SEO confusion.
- `preload` without `as` attribute — browser cannot prioritize correctly.
- Using `link` for user navigation instead of `a` in body content.

## Related concepts

- [Head Element](/concepts/head-element.md) — Where most `link` elements live
- [Links and Anchors](/concepts/links-anchors.md) — `rel` on anchor elements
- [SEO Structure](/concepts/seo-structure.md) — Canonical and alternate links
