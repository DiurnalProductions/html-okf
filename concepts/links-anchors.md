---
id: html.links-anchors
type: concept
title: Links and Anchors
description: The a element for hypertext navigation — linking nodes in the document tree to URLs, fragments, and external resources.
tags: [html, links, anchors, hypertext, navigation]
prerequisites:
  - html.inline-vs-block
related:
  - html.paragraphs
  - html.link-relations
  - html.semantic-html
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a
timestamp: 2026-01-01
---

## Summary

The anchor element (`a`) creates **hypertext links** — edges from a point in the document tree to another resource or location. The `href` attribute defines the target; link text (or accessible name) defines the purpose. Links are phrasing content and enable the fundamental web navigation model.

## Mental model

Links are **typed connections** from a node to a destination:

```
p
└── a [href="/guide"]
    └── "Read the guide"   (link text — the accessible name)
```

Three common target types:

- **Absolute URL** — another page or origin (`https://example.com/page`)
- **Relative URL** — resolved against current document (`/about`, `../index.html`)
- **Fragment** — same-document anchor (`#section-id`) targeting an element with matching `id`

The tree gains navigability through `href`; crawlers and assistive tech use link text to describe destinations.

## Example

```html
<p>See the <a href="/concepts/dom-tree">DOM tree concept</a> for structure.</p>
<p>Jump to <a href="#pricing">pricing</a>.</p>
<a href="https://example.com" rel="noopener">External site</a>
```

## Common mistakes

- Non-descriptive link text ("click here", "read more") — harms accessibility and SEO.
- Empty links with no accessible name.
- Using `a` with `button` behavior for form actions — use `button` or `submit`.
- Nesting interactive elements (`button` inside `a`, or multiple links wrapping the same content).
- Omitting `rel` attributes on untrusted external targets when opening new contexts.

## Related concepts

- [Link Relations](/concepts/link-relations.md) — `rel` on `link` and `a` elements
- [Inline vs Block Elements](/concepts/inline-vs-block.md) — Phrasing placement rules
- [Semantic HTML](/concepts/semantic-html.md) — Links vs buttons
