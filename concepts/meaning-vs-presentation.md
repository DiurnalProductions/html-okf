---
id: html.meaning-vs-presentation
type: concept
title: Meaning vs Presentation
description: HTML conveys structure and meaning; CSS conveys appearance. Presentation must not be encoded in markup choices.
tags: [html, semantic, css, separation-of-concerns]
prerequisites:
  - html.semantic-html
related:
  - html.document-outline
  - html.headings-system
resource: https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Document_and_website_structure
timestamp: 2026-01-01
---

## Summary

HTML answers **what** content is; CSS answers **how** it looks. Choosing `h2` because you want large bold text misuses the heading system. Choosing `table` for layout misrepresents tabular data. The browser parses semantic structure first, then applies author stylesheets — never the reverse.

## Mental model

Two parallel layers operate on the same tree:

```
DOM tree (HTML)          →  meaning, roles, outline, forms
         ↓ parsed first
Render tree + styles (CSS) →  colors, layout, typography
         ↓
JavaScript (optional)    →  behavior, dynamic updates
```

Markup is not a styling shortcut. If you need visual emphasis, use `em`/`strong` for linguistic emphasis, not `b`/`i` unless presentation-only (rare). If you need layout columns, use CSS on semantic containers — not nested `table` elements.

## Example

```html
<!-- Wrong: heading level chosen for size -->
<h4 class="big-title">Welcome</h4>

<!-- Right: heading level reflects outline; CSS controls size -->
<h1 class="page-title">Welcome</h1>
```

```html
<!-- Wrong: presentation in markup -->
<font color="red">Error</font>

<!-- Right: meaning in markup, presentation in CSS -->
<p class="error">Error</p>
```

## Common mistakes

- Selecting heading tags based on visual size from a design mockup.
- Using `br` for vertical spacing instead of CSS margins.
- Employing `table` for non-tabular layout.
- Hiding meaning in class names (`div.login-button`) instead of `button`.
- Inline `style` attributes for systemic layout instead of stylesheets.

## Related concepts

- [Semantic HTML](/concepts/semantic-html.md) — Elements chosen for meaning
- [Headings System](/concepts/headings-system.md) — Outline levels vs visual hierarchy
- [Document Outline](/concepts/document-outline.md) — Structure independent of CSS
