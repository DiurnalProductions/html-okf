---
type: Concept
title: Validation
description: "HTML constraint validation — required fields, types, patterns, and browser-native error handling before form submission."
tags: [html, forms, validation, constraints]
prerequisites:
  - concepts/inputs
  - concepts/labels
  - concepts/form-submission
related:
  - concepts/forms
  - concepts/aria-enhancement
resource: "https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation"
timestamp: 2026-01-01
---

## Summary

HTML provides **declarative constraints** on form controls: `required`, `type`, `min`/`max`, `pattern`, `minlength`/`maxlength`, and `step`. Browsers evaluate these before submission and surface validation state in the UI and accessibility tree. Validation is part of the form interaction system — not an afterthought added only in script.

## Mental model

Constraints attach to **control nodes** in the form tree:

```
input [type="email" required pattern=".+@.+\..+"]
      │
      ├── valid state    → participates in submission
      └── invalid state  → blocks submit, shows message
```

Validation flow:

1. User interacts with control
2. Browser checks constraint attributes against value
3. `:valid` / `:invalid` states apply (for CSS)
4. Submit blocked if any invalid control in form
5. First invalid control focused with error message

Associate errors with `aria-describedby` when enhancing beyond native messages.

## Example

```html
<label for="age">Age</label>
<input id="age" name="age" type="number" min="18" max="120" required>

<label for="code">Promo code</label>
<input id="code" name="code" pattern="[A-Z]{3}-\d{4}" title="Format: ABC-1234">
```

## Common mistakes

- Validation only in JavaScript with no HTML constraints — loses native behavior.
- `type="email"` assumed sufficient without `required` when field is mandatory.
- Cryptic `pattern` without `title` explaining expected format.
- Disabling submit without explaining which fields failed.
- `novalidate` on form without accessible alternative validation strategy.

## Related concepts

- [Input Elements](/concepts/inputs.md) — Types and constraint attributes
- [Labels](/concepts/labels.md) — Error text association
- [Form Submission Model](/concepts/form-submission.md) — Submission blocked when invalid
