---
id: html.document-structure
type: concept
title: HTML Document Structure
description: The foundational skeleton of every HTML document — html, head, and body as the root of the document tree.
tags: [html, document-model, structure, fundamentals]
prerequisites: []
related:
  - html.dom-tree
  - html.head-element
  - html.semantic-html
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/html
timestamp: 2026-01-01
---

## Summary

Every HTML document is a single rooted tree whose top-level node is the `html` element. Inside it, two primary branches exist: `head` (metadata not rendered as page content) and `body` (the visible and interactive document content). HTML defines **structure**, not appearance — browsers parse this skeleton into a live document model before CSS or JavaScript are applied.

## Mental model

Think of an HTML document as a **tree with one root**, not as a scroll of text:

```
html
├── head          (metadata branch — invisible to users)
│   ├── title
│   ├── meta
│   └── link
└── body          (content branch — the page users see)
    ├── header
    ├── main
    └── footer
```

The `DOCTYPE` declaration precedes the tree and tells the browser which parsing mode to use, but it is not a node in the DOM. The `html` element is always the single root. The `head` and `body` are siblings — metadata and content are structurally separated so machines can read document properties without traversing visible content.

## Example

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Page Title</title>
  </head>
  <body>
    <main>
      <h1>Welcome</h1>
      <p>Content lives in the body branch.</p>
    </main>
  </body>
</html>
```

## Common mistakes

- Placing visible content (`div`, `p`, `h1`) inside `head` — it belongs in `body`.
- Omitting `lang` on `html`, which harms pronunciation and translation for assistive technologies.
- Treating `head` as optional — even minimal pages need charset and title metadata.
- Using multiple `html`, `head`, or `body` elements — the parser may recover, but the model becomes unpredictable.
- Confusing document structure with layout — `header`/`footer` in `body` are content landmarks, not the `head` element.

## Related concepts

- [DOM Tree](/concepts/dom-tree.md) — How the parsed structure becomes a node tree
- [Head Element](/concepts/head-element.md) — Deep dive into the metadata branch
- [Semantic HTML](/concepts/semantic-html.md) — Meaningful elements within the body
