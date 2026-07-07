---
type: Concept
title: Input Elements
description: "Form controls — input, textarea, select, button — as interactive leaf and branch nodes in the form subtree."
tags: [html, forms, input, controls]
prerequisites:
  - concepts/forms
related:
  - concepts/labels
  - concepts/validation
  - concepts/form-submission
resource: "https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input"
timestamp: 2026-01-01
---

## Summary

Input elements are **interactive nodes** that accept user data. `input` (many `type` values), `textarea` (multiline text), `select`/`option` (choices), and `button` (actions) each expose semantics to the accessibility tree. The `name` attribute identifies submitted values; `type` determines behavior and validation rules.

## Mental model

Controls are **typed leaves** under `form`:

```
form
├── input [type="text" name="username"]
├── input [type="checkbox" name="agree" value="yes"]
├── textarea [name="bio"]
├── select [name="country"]
│   ├── option [value="us"]
│   └── option [value="ca"]
└── button [type="submit"]
```

Common `input` types: `text`, `email`, `password`, `number`, `date`, `checkbox`, `radio`, `file`, `hidden`. Each type maps to platform UI and constraint validation. Radio buttons with the same `name` form a mutually exclusive set in the tree.

## Example

```html
<input type="text" name="search" autocomplete="name" maxlength="100">
<input type="radio" name="plan" id="basic" value="basic">
<label for="basic">Basic plan</label>
<textarea name="message" rows="4" cols="40"></textarea>
```

## Common mistakes

- `input` without associated label — inaccessible name.
- `type="text"` for emails or numbers when semantic types exist.
- Duplicate `id` values breaking label association.
- `placeholder` used instead of `label` — placeholder is not a label.
- Submit `input` instead of `button` — limits accessible button content.

## Related concepts

- [Labels](/concepts/labels.md) — Naming controls
- [Validation](/concepts/validation.md) — Constraints on inputs
- [Forms](/concepts/forms.md) — Parent container
