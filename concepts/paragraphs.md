---
id: html.paragraphs
type: concept
title: Paragraphs
description: The p element as the fundamental block-level container for textual flow content in the document tree.
tags: [html, text, paragraphs, flow-content]
prerequisites:
  - html.element-hierarchy
related:
  - html.inline-vs-block
  - html.links-anchors
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/p
timestamp: 2026-01-01
---

## Summary

The `p` element represents a **paragraph** — a distinct block of phrasing content. In the tree, each `p` is a sibling block node among other flow content (`h1`–`h6`, `ul`, `figure`, etc.). Paragraphs cannot contain block-level children; the parser closes a `p` when it encounters block content.

## Mental model

Body text lives in **leaf-ish block nodes**:

```
main
├── h1
├── p          "First paragraph subtree"
│   ├── text
│   ├── em     (phrasing child)
│   └── a      (phrasing child)
└── p          "Second paragraph — sibling, not nested"
```

Paragraphs separate rhetorical units. Line breaks inside a paragraph use phrasing elements or natural wrapping — not multiple `p` tags for every visual line.

## Example

```html
<p>The <abbr title="HyperText Markup Language">HTML</abbr> tree models
documents hierarchically. <a href="/dom-tree">Learn about the DOM</a>.</p>
```

## Common mistakes

- Nesting `p` inside `p` — invalid; parser splits them.
- Using `p` for non-text blocks (images alone, forms) — wrong content model.
- Using `br` repeatedly instead of separate `p` elements for distinct paragraphs.
- Empty `p` elements for spacing — use CSS margins on semantic blocks.
- Placing lists or tables inside `p` — parser will close the paragraph first.

## Related concepts

- [Inline vs Block Elements](/concepts/inline-vs-block.md) — What may live inside `p`
- [Links and Anchors](/concepts/links-anchors.md) — Phrasing content within paragraphs
- [Element Hierarchy](/concepts/element-hierarchy.md) — Flow content rules
