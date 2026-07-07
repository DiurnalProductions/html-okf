---
type: Concept
title: Semantic HTML
description: "Using HTML elements for their inherent meaning so structure communicates purpose to browsers, search engines, and assistive technologies."
tags: [html, semantic, accessibility, meaning]
prerequisites:
  - concepts/document-structure
  - concepts/element-hierarchy
related:
  - concepts/meaning-vs-presentation
  - concepts/document-outline
  - concepts/content-organization
resource: "https://developer.mozilla.org/en-US/docs/Glossary/Semantics"
timestamp: 2026-01-01
---

## Summary

Semantic HTML chooses elements based on **what content means**, not how it should look. Elements like `nav`, `main`, `article`, and `button` carry built-in roles that browsers map to accessibility APIs and document outlines. Structure drives meaning; CSS handles presentation afterward.

## Mental model

The tree should read like an **outline of meaning**:

```
body
├── header        "This is the site banner"
├── nav           "This is primary navigation"
├── main          "This is the primary content"
│   └── article   "This is a self-contained piece"
└── footer        "This is the site footer"
```

Each semantic node tells consumers (browser, screen reader, search indexer) its purpose without extra attributes. Non-semantic wrappers (`div`, `span`) are neutral — use them only when no semantic element fits. Semantics are the default accessibility and SEO layer.

## Example

```html
<nav aria-label="Main">
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
  </ul>
</nav>
<main>
  <article>
    <h1>Report Title</h1>
    <p>Findings summary.</p>
  </article>
</main>
```

## Common mistakes

- Using `div` with a class name instead of `nav`, `main`, or `article`.
- Choosing `h1`–`h6` by font size rather than outline level.
- Using `button` for navigation links or `a` for actions that submit data.
- Adding ARIA roles that duplicate native semantics (`role="navigation"` on `nav`).
- Believing semantics are optional if the page "looks right" with CSS.

## Related concepts

- [Meaning vs Presentation](/concepts/meaning-vs-presentation.md) — Separating structure from style
- [Document Outline](/concepts/document-outline.md) — How semantics shape page structure
- [Content Organization](/concepts/content-organization.md) — Grouping content semantically
