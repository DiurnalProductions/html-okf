---
id: html.aria-enhancement
type: concept
title: ARIA as Enhancement Layer
description: Accessible Rich Internet Applications attributes — enhancing the accessibility tree when native HTML semantics are insufficient, never replacing them.
tags: [html, accessibility, aria, a11y]
prerequisites:
  - html.semantic-mapping-assistive-tech
related:
  - html.accessibility-tree
  - html.validation
  - html.semantic-html
resource: https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA
timestamp: 2026-01-01
---

## Summary

ARIA (`role`, `aria-*` attributes) **augments** the accessibility tree when native HTML cannot express required semantics — custom widgets, live regions, complex relationships. ARIA does not change HTML structure or behavior; it adds metadata for assistive technologies. **First rule of ARIA: use native HTML elements when possible.**

## Mental model

ARIA is an **overlay annotation** on DOM nodes:

```
div [role="tablist"]              ← ARIA fills semantic gap
├── button [role="tab" aria-selected="true"]
└── button [role="tab" aria-selected="false"]

vs native:

nav                               ← prefer native semantics
└── a [href]                        (no ARIA needed)
```

ARIA attributes of note:

- `role` — widget type when no native element fits
- `aria-label` / `aria-labelledby` — name when visible label insufficient
- `aria-describedby` — supplementary description (errors, hints)
- `aria-live` — announces dynamic updates
- `aria-hidden` — removes decorative subtrees from accessibility tree

## Example

```html
<!-- Prefer native -->
<button aria-expanded="false" aria-controls="menu-panel">Menu</button>
<ul id="menu-panel" hidden>...</ul>

<!-- Error association -->
<label for="email">Email</label>
<input id="email" aria-describedby="email-error" aria-invalid="true">
<p id="email-error">Enter a valid email address.</p>
```

## Common mistakes

- `role="button"` on `div` without keyboard and focus behavior.
- `aria-label` duplicating visible text unnecessarily.
- `role="navigation"` on native `nav` — redundant.
- ARIA on elements that already have correct implicit semantics — conflicts.
- `aria-hidden="true"` on ancestors of focusable descendants.
- Using ARIA to fix bad structure instead of choosing correct HTML elements.

## Related concepts

- [Semantic HTML](/concepts/semantic-html.md) — Always try first
- [Semantic Mapping to Assistive Technologies](/concepts/semantic-mapping-assistive-tech.md) — What ARIA augments
- [Accessibility Tree](/concepts/accessibility-tree.md) — Where ARIA lands
- [Validation](/concepts/validation.md) — `aria-invalid` and `aria-describedby` for errors
