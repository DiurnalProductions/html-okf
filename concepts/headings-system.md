---
id: html.headings-system
type: concept
title: Headings System
description: The h1–h6 heading elements that define hierarchical section titles and drive the document outline.
tags: [html, headings, outline, hierarchy]
prerequisites:
  - html.content-organization
  - html.document-outline
related:
  - html.sections-articles-navigation
  - html.meaning-vs-presentation
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements
timestamp: 2026-01-01
---

## Summary

Headings (`h1` through `h6`) are **section titles** in the document tree. Their numeric level expresses nesting depth in the outline — not font size. Each heading should introduce the content that follows until the next heading of equal or higher level.

## Mental model

Headings form a **numbered outline tree**:

```
h1  (depth 1 — document title)
  h2  (depth 2 — major section)
    h3  (depth 3 — subsection)
      h4  (depth 4)
```

Levels can skip visually in design but should not skip semantically (don't jump from `h2` to `h4`). Screen readers offer heading navigation — users jump between `h*` nodes in the tree. One primary `h1` per page is standard practice.

## Example

```html
<h1>Product Guide</h1>
<h2>Installation</h2>
<h3>Windows</h3>
<h3>macOS</h3>
<h2>Configuration</h2>
```

## Common mistakes

- Using headings for pull quotes, labels, or UI chrome text.
- Choosing `h3` because it "looks right" while breaking outline parentage.
- Multiple `h1` tags for styling different large titles on one page.
- Headings with no following content — orphan titles in the tree.
- Empty headings — wasted navigation points for assistive tech users.

## Related concepts

- [Document Outline](/concepts/document-outline.md) — Full page structure from headings
- [Sections, Articles, and Navigation](/concepts/sections-articles-navigation.md) — Containers that scope headings
- [Meaning vs Presentation](/concepts/meaning-vs-presentation.md) — Headings are not style hooks
