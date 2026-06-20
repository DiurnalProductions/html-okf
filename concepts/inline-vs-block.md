---
id: html.inline-vs-block
type: concept
title: Inline vs Block Elements
description: Flow content categories — block-level containers versus phrasing (inline) content within the HTML content model.
tags: [html, inline, block, flow-content, phrasing]
prerequisites:
  - html.element-hierarchy
  - html.paragraphs
related:
  - html.links-anchors
  - html.media-embedding
  - html.parsing-nesting-rules
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Inline_elements
timestamp: 2026-01-01
---

## Summary

HTML distinguishes **flow content** (block-level containers like `p`, `div`, `section`) from **phrasing content** (inline elements like `a`, `span`, `em`, `strong`). Phrasing elements model text runs and small annotations; flow elements model document blocks. Nesting rules follow these categories — phrasing inside flow, phrasing inside phrasing, but not flow inside phrasing.

## Mental model

Two strata in the content tree:

```
section          ← flow (block container)
├── p            ← flow
│   ├── "text"   ← text nodes
│   ├── strong   ← phrasing (inline)
│   └── code     ← phrasing
└── ul           ← flow
    └── li       ← flow
        └── "text"
```

`display: inline` in CSS can change rendering but does not change HTML content models. An `div` is always flow content regardless of CSS. Respect the content model when building the tree.

## Example

```html
<p>This is <mark>highlighted</mark> and <time datetime="2026-01-01">dated</time>.</p>
<div>
  <p>Block inside block — valid.</p>
</div>
```

Invalid conceptual pattern:

```html
<span><p>Not valid — flow inside phrasing</p></span>
```

## Common mistakes

- Nesting block elements inside `span` or `a` (when `a` wraps interactive or flow content against spec intent).
- Using `br` as a block separator — use flow elements.
- Assuming `display:inline` in CSS fixes invalid HTML nesting.
- `div` inside `p` — parser closes `p` before `div`.
- Treating all "small" elements as interchangeable without checking content category.

## Related concepts

- [Paragraphs](/concepts/paragraphs.md) — Primary phrasing container
- [Links and Anchors](/concepts/links-anchors.md) — Phrasing navigation
- [Media Embedding](/concepts/media-embedding.md) — Embedded content category
