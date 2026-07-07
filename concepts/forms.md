---
type: Concept
title: Forms
description: "The form element as a structured interaction system — grouping controls, defining submission endpoints, and encoding user input."
tags: [html, forms, interaction, submission]
prerequisites:
  - concepts/document-structure
  - concepts/element-hierarchy
related:
  - concepts/inputs
  - concepts/labels
  - concepts/form-submission
resource: "https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form"
timestamp: 2026-01-01
---

## Summary

A `form` is a **subtree of interactive controls** that collects user input and submits it to a server or triggers client-side handling. Forms are not mere collections of inputs — they define method, action, encoding, and the associative grouping of fields. The browser's form submission model operates on this tree structure.

## Mental model

Forms are **interaction branches** in the document tree:

```
main
└── form [action="/search" method="get"]
    ├── label → input [name="q"]
    ├── fieldset
    │   ├── legend "Shipping"
    │   └── input [name="address"]
    └── button [type="submit"]
```

Named controls (`name` attribute) become submission keys. The form establishes:

- **Where** data goes (`action` URL)
- **How** it travels (`method`: `get` or `post`)
- **How** it is encoded (`enctype` for files)

## Example

```html
<form action="/subscribe" method="post">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required>
  <button type="submit">Subscribe</button>
</form>
```

## Common mistakes

- Inputs outside `form` without `form` attribute association when grouping is intended.
- Missing `name` on controls — values excluded from submission.
- Using `div` click handlers instead of `button type="submit"`.
- Multiple unrelated workflows in one form without `fieldset` separation.
- `method="get"` for sensitive data — appears in URL and logs.

## Related concepts

- [Input Elements](/concepts/inputs.md) — Controls within forms
- [Labels](/concepts/labels.md) — Accessible field binding
- [Form Submission Model](/concepts/form-submission.md) — How data leaves the tree
