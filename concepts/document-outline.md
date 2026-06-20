---
id: html.document-outline
type: concept
title: Document Outline
description: The logical heading hierarchy that structures a document for navigation, assistive technologies, and machine-readable page maps.
tags: [html, outline, headings, structure]
prerequisites:
  - html.semantic-html
  - html.element-hierarchy
related:
  - html.headings-system
  - html.content-organization
  - html.sections-articles-navigation
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements
timestamp: 2026-01-01
---

## Summary

The document outline is the **hierarchical map of sections** derived primarily from heading elements (`h1`–`h6`) and sectioning elements (`section`, `article`, `nav`, `aside`). It describes how content is nested by topic, independent of visual styling. Assistive technologies expose this outline for in-page navigation.

## Mental model

Think of the page as a **collapsible tree of topics**:

```
h1 — Page Title
├── h2 — Section A
│   ├── h3 — Subsection A.1
│   └── h3 — Subsection A.2
└── h2 — Section B
    └── h3 — Subsection B.1
```

Sectioning elements (`section`, `article`) group related content and associate headings with their scope. The outline is not visual indentation — it is semantic nesting. A single visible `h1` per page (or per embedded document) is conventional for clarity.

## Example

```html
<main>
  <h1>Annual Report</h1>
  <section>
    <h2>Financial Summary</h2>
    <p>Revenue increased 12%.</p>
    <section>
      <h3>Regional Breakdown</h3>
      <p>APAC led growth.</p>
    </section>
  </section>
  <section>
    <h2>Outlook</h2>
    <p>Continued investment planned.</p>
  </section>
</main>
```

## Common mistakes

- Multiple `h1` elements without a deliberate multi-document pattern.
- Skipping levels (`h2` → `h4`) — breaks predictable outline traversal.
- Using headings for styling non-heading text.
- Empty `section` elements without headings — unnamed sections confuse outline consumers.
- Relying on `div` class names instead of heading hierarchy for structure.

## Related concepts

- [Headings System](/concepts/headings-system.md) — The `h1`–`h6` mechanism
- [Content Organization](/concepts/content-organization.md) — Grouping content into logical units
- [Sections, Articles, and Navigation](/concepts/sections-articles-navigation.md) — Sectioning elements
