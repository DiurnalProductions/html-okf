---
id: html.semantic-mapping-assistive-tech
type: concept
title: Semantic Mapping to Assistive Technologies
description: How HTML semantics map to platform accessibility APIs — roles, accessible names, descriptions, and states exposed to screen readers and other AT.
tags: [html, accessibility, a11y, screen-reader]
prerequisites:
  - html.accessibility-tree
  - html.semantic-html
related:
  - html.labels
  - html.aria-enhancement
  - html.headings-system
resource: https://developer.mozilla.org/en-US/docs/Learn/Accessibility/What_is_accessibility
timestamp: 2026-01-01
---

## Summary

Browsers **map HTML elements to accessibility roles** automatically: `button` → button, `h2` → heading level 2, `nav` → navigation. Accessible names come from associated labels, element text, or `alt`. States (expanded, selected, invalid) reflect DOM properties and ARIA attributes. This mapping is how structure becomes perceivable interaction for assistive technology users.

## Mental model

Each semantic node produces an **accessibility API object**:

```
HTML element     →  Role        +  Name           +  State
─────────────────────────────────────────────────────────────
button           →  button      +  "Submit"       +  (default)
input[type=checkbox] → checkbox  +  label text     +  checked
h2               →  heading     +  "Section"      +  level=2
a [href]         →  link        +  link text      +  (default)
```

The mapping chain: HTML → DOM → accessibility tree → platform API (e.g., NSAccessibility, UI Automation, AT-SPI) → assistive technology. Break any link — wrong element, missing label, duplicate ID — and the name or role degrades.

## Example

```html
<label for="search">Search</label>
<input id="search" type="search" name="q">

<h2>Results</h2>
<ul>
  <li><a href="/item-1">First result</a></li>
</ul>
```

Screen reader hears: "Search, search field"; heading "Results, level 2"; "link, First result".

## Common mistakes

- Custom widgets without keyboard semantics or names.
- Icon-only buttons with no accessible name (`aria-label` or visible text).
- Heading levels chosen for size — navigation by heading becomes useless.
- Dynamic content changes without live region or focus management.
- Tables for layout — row/column semantics mislead screen reader users.

## Related concepts

- [Accessibility Tree](/concepts/accessibility-tree.md) — The derived tree
- [Labels](/concepts/labels.md) — Primary naming mechanism for forms
- [ARIA as Enhancement Layer](/concepts/aria-enhancement.md) — When native mapping is insufficient
- [Headings System](/concepts/headings-system.md) — Heading navigation
