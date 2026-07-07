---
type: Concept
title: Labels
description: "The label element and accessible name binding — associating human-readable names with form controls in the tree."
tags: [html, forms, labels, accessibility, a11y]
prerequisites:
  - concepts/inputs
  - concepts/forms
related:
  - concepts/validation
  - concepts/semantic-mapping-assistive-tech
resource: "https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label"
timestamp: 2026-01-01
---

## Summary

`label` elements provide the **accessible name** for form controls. Association methods: wrapping the control, or linking via `for` (label) matching `id` (control). Clicking a label focuses or activates its control. Without labels, the accessibility tree lacks proper names for inputs.

## Mental model

Labels create an **explicit edge** between name and control:

```
form
├── label [for="email"]  ──associates──►  input [id="email"]
│   └── "Email address"
└── label
    ├── input [type="checkbox"]
    └── "Remember me"    (implicit association via wrapping)
```

Screen readers announce the label text when the control receives focus. `fieldset`/`legend` group related controls with a collective name — another hierarchy pattern in the form subtree.

## Example

```html
<label for="username">Username</label>
<input id="username" name="username" type="text" autocomplete="username">

<fieldset>
  <legend>Notification preferences</legend>
  <label><input type="checkbox" name="notify" value="email"> Email</label>
  <label><input type="checkbox" name="notify" value="sms"> SMS</label>
</fieldset>
```

## Common mistakes

- `placeholder` as the only visible identifier — insufficient for accessibility.
- `for` attribute pointing to wrong or missing `id`.
- Multiple labels incorrectly associated with one control inconsistently.
- Clickable custom widgets without programmatic label or `aria-labelledby`.
- `legend` omitted from `fieldset` — group loses accessible name.

## Related concepts

- [Input Elements](/concepts/inputs.md) — What labels name
- [Semantic Mapping to Assistive Technologies](/concepts/semantic-mapping-assistive-tech.md) — Accessible names
- [Validation](/concepts/validation.md) — Error messages must be associated too
