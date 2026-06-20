---
id: html.element-hierarchy
type: concept
title: Element Hierarchy
description: Parent-child relationships, content models, and the categorical organization of HTML elements in the document tree.
tags: [html, hierarchy, elements, content-model]
prerequisites:
  - html.parsing-nesting-rules
  - html.dom-tree
related:
  - html.semantic-html
  - html.inline-vs-block
  - html.paragraphs
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Content_categories
timestamp: 2026-01-01
---

## Summary

HTML elements are organized into **content categories** that define valid parent-child relationships. Every element occupies a position in the tree with ancestors, descendants, and siblings. Understanding hierarchy means knowing not just tag names but which nodes may legally contain which other nodes.

## Mental model

The document tree has **layers of specialization**:

```
html
└── body
    └── main                    (landmark — top-level sectioning)
        └── article             (self-contained composition)
            ├── header          (introductory content for article)
            ├── section         (thematic grouping)
            │   └── p           (phrasing inside flow content)
            │       └── a       (phrasing inside phrasing)
            └── footer
```

Elements belong to categories: metadata, sectioning, heading, flow, phrasing, embedded, interactive. A child must satisfy its parent's **content model**. Sectioning elements establish document structure; phrasing elements live inside flow content; embedded elements represent external resources.

## Example

```html
<article>
  <h2>Article Title</h2>
  <p>Paragraph with <strong>emphasis</strong> and <a href="/more">a link</a>.</p>
  <figure>
    <img src="chart.png" alt="Sales chart">
    <figcaption>Q4 results</figcaption>
  </figure>
</article>
```

Hierarchy: `article` → `h2`, `p`, `figure` → `img`, `figcaption`.

## Common mistakes

- Skipping heading levels in the tree (`h1` then `h4`) — breaks outline hierarchy.
- Using `div`/`span` where a semantic parent exists — flattens meaningful structure.
- Nesting headings inside headings — invalid and confusing for outline algorithms.
- Placing flow content inside phrasing-only contexts without understanding the parser fixup.
- Treating all elements as interchangeable containers.

## Related concepts

- [Semantic HTML](/concepts/semantic-html.md) — Choosing elements by meaning
- [Inline vs Block Elements](/concepts/inline-vs-block.md) — Flow vs phrasing distinction
- [Paragraphs](/concepts/paragraphs.md) — Basic flow content nodes
