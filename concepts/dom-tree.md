---
type: Concept
title: DOM Tree
description: "The structural document model — a hierarchical tree of nodes representing an HTML document after parsing."
tags: [html, dom, document-model, tree]
prerequisites:
  - concepts/document-structure
related:
  - concepts/parsing-nesting-rules
  - concepts/element-hierarchy
  - concepts/accessibility-tree
resource: "https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model"
timestamp: 2026-01-01
---

## Summary

The Document Object Model (DOM) is the browser's in-memory representation of an HTML document as a **tree of nodes**. Each element, text fragment, and comment is a node with a parent, children, and siblings. This concept describes the structural model — how markup becomes a traversable hierarchy — not the JavaScript API used to manipulate it.

## Mental model

HTML is **not a linear document**. It is a rooted tree:

```
Document
└── html (element node)
    ├── head (element node)
    │   └── title (element node)
    │       └── "Page Title" (text node)
    └── body (element node)
        └── main (element node)
            ├── h1 (element node)
            │   └── "Welcome" (text node)
            └── p (element node)
                └── "Hello." (text node)
```

Every node except the root has exactly one parent. Element nodes can have child nodes (elements, text, comments). The tree is the canonical structure browsers, CSS selectors, and assistive technologies reason about. Parsing transforms tag markup into this tree; rendering walks it.

## Example

```html
<ul>
  <li>First</li>
  <li>Second</li>
</ul>
```

Tree representation:

```
ul
├── li → text "First"
└── li → text "Second"
```

The `ul` is the parent; each `li` is a child and a sibling of the other `li`.

## Common mistakes

- Imagining HTML as a flat sequence of tags rather than nested parent-child relationships.
- Assuming whitespace between tags always creates meaningful text nodes (it often does, affecting layout).
- Expecting "closing tags you forgot" to leave holes — parsers insert implied nodes and may re-parent elements.
- Conflating the DOM tree with the visual layout tree — they are related but not identical.
- Believing JavaScript creates HTML — scripts mutate an already-parsed tree.

## Related concepts

- [Parsing and Nesting Rules](/concepts/parsing-nesting-rules.md) — How markup becomes this tree
- [Element Hierarchy](/concepts/element-hierarchy.md) — Valid parent-child content models
- [Accessibility Tree](/concepts/accessibility-tree.md) — A parallel tree derived from the DOM
