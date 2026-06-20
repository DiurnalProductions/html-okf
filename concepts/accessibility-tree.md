---
id: html.accessibility-tree
type: concept
title: Accessibility Tree
description: The parallel semantic tree derived from the DOM — exposing roles, names, and states to assistive technologies.
tags: [html, accessibility, a11y, assistive-technology]
prerequisites:
  - html.dom-tree
  - html.semantic-html
related:
  - html.semantic-mapping-assistive-tech
  - html.aria-enhancement
  - html.media-accessibility
resource: https://developer.mozilla.org/en-US/docs/Glossary/Accessibility_tree
timestamp: 2026-01-01
---

## Summary

The accessibility tree is a **simplified semantic projection** of the DOM built by the browser. It includes nodes with roles (button, heading, link), names (from labels, text, alt), and states (checked, expanded, invalid). Assistive technologies consume this tree — not the raw HTML source or visual layout.

## Mental model

Two trees exist over the same document:

```
DOM tree (full structure)          Accessibility tree (semantic subset)
body                               Root
├── nav                            ├── navigation "Main"
│   └── a                          │   └── link "Home"
├── main                           ├── main
│   └── button                     │   └── button "Submit"
└── img [alt=""]  (decorative)     (pruned or ignored)
```

Not every DOM node appears in the accessibility tree. Decorative elements may be omitted. Semantic HTML populates the tree with correct implicit roles. CSS `display:none` and `visibility:hidden` remove content from the accessibility tree; `aria-hidden` can hide subtrees deliberately.

## Example

```html
<nav aria-label="Main">
  <a href="/">Home</a>
</nav>
<main>
  <h1>Page Title</h1>
  <button type="button">Continue</button>
</main>
```

Accessibility tree exposes: navigation (named "Main") → link "Home"; main → heading level 1 "Page Title"; button "Continue".

## Common mistakes

- Assuming screen readers read HTML source — they read the accessibility tree.
- `div` with click handler but no role, name, or keyboard support — invisible or unusable.
- `aria-hidden="true"` on focusable content — traps or confuses users.
- Decorative icons without `alt=""` — noise in the tree.
- Believing CSS alone can fix missing semantic structure.

## Related concepts

- [DOM Tree](/concepts/dom-tree.md) — Source structure
- [Semantic Mapping to Assistive Technologies](/concepts/semantic-mapping-assistive-tech.md) — Roles, names, states
- [ARIA as Enhancement Layer](/concepts/aria-enhancement.md) — Augmenting the tree
- [Media Accessibility](/concepts/media-accessibility.md) — Media in the accessibility tree
