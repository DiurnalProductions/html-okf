---
id: html.parsing-nesting-rules
type: concept
title: Parsing and Nesting Rules
description: How browsers interpret HTML markup, enforce nesting constraints, and build the DOM tree from source text.
tags: [html, parsing, nesting, dom]
prerequisites:
  - html.document-structure
  - html.dom-tree
related:
  - html.element-hierarchy
  - html.inline-vs-block
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Guidelines/Creating_a_document
timestamp: 2026-01-01
---

## Summary

HTML parsing transforms a stream of characters into a DOM tree using defined rules. Browsers are **forgiving** — malformed markup is corrected rather than rejected — but corrections follow predictable algorithms. Nesting rules determine which elements may contain which children; violating them causes the parser to restructure the tree, often silently.

## Mental model

Parsing is a **tree-construction algorithm**, not a simple top-to-bottom read:

1. Tokenize the source into tags, attributes, and text.
2. Insert nodes according to content models (what each element may contain).
3. Close implied elements when a new tag makes the current nesting invalid.
4. Produce a single rooted tree.

```
<p><div>text</div></p>   →   parser closes <p> before <div>
                              because <p> cannot contain block elements

Result tree:
body
└── p (empty or closed)
└── div
    └── text "text"
```

Void elements (`img`, `br`, `input`) never have closing tags and never have children. Raw text elements (`script`, `style`) treat inner content as text, not markup.

## Example

```html
<!-- Invalid nesting: li must be inside ul or ol -->
<li>Orphan item</li>

<!-- Parser may wrap or relocate; do not rely on error recovery -->
<table>
  <tr><td>Cell</td></tr>
</table>
```

Valid table structure requires `tbody` (often implied):

```
table
└── tbody (implied)
    └── tr
        └── td → "Cell"
```

## Common mistakes

- Nesting block elements inside `p` — the parser closes the `p` early.
- Omitting `tbody`, `thead`, `tfoot` in tables and expecting direct `tr` children to behave consistently across contexts.
- Placing interactive content inside interactive content (e.g., button inside link).
- Relying on browser error recovery instead of writing valid nesting.
- Using `div` soup to bypass content model rules — structure becomes meaningless.

## Related concepts

- [Element Hierarchy](/concepts/element-hierarchy.md) — Content categories and valid nesting
- [DOM Tree](/concepts/dom-tree.md) — The output of parsing
- [Inline vs Block Elements](/concepts/inline-vs-block.md) — Flow content nesting rules
