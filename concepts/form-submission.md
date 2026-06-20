---
id: html.form-submission
type: concept
title: Form Submission Model
description: How browsers collect named controls from the form tree and encode data for HTTP submission — conceptually, without implementation APIs.
tags: [html, forms, submission, http]
prerequisites:
  - html.forms
  - html.inputs
related:
  - html.validation
  - html.inputs
resource: https://developer.mozilla.org/en-US/docs/Learn/Forms/Sending_and_retrieving_form_data
timestamp: 2026-01-01
---

## Summary

When a form is submitted, the browser **walks the form subtree**, gathers successful controls (those with `name` and appropriate state), encodes them, and sends an HTTP request to the `action` URL using the `method`. This is the conceptual bridge between the HTML tree and server-side processing.

## Mental model

Submission is a **tree traversal** producing key-value pairs:

```
form [method="post" action="/register"]
├── input [name="user" value="alice"]     → user=alice
├── input [name="agree" checked]        → agree=on
└── input [name="spam" disabled]        → (excluded)

POST /register
Content-Type: application/x-www-form-urlencoded

user=alice&agree=on
```

`GET` appends encoded data to the URL query string. `POST` sends it in the request body. `enctype="multipart/form-data"` is required for file inputs. Submit triggers from `button type="submit"` or `input type="submit"` within the form.

## Example

```html
<form action="/search" method="get">
  <input name="q" type="search">
  <button type="submit">Search</button>
</form>
<!-- Submits to /search?q=user+query -->
```

## Common mistakes

- Expecting unchecked checkboxes to submit `false` — they submit nothing.
- File upload without `enctype="multipart/form-data"`.
- `button` without `type` inside form — defaults to `submit` unintentionally.
- Multiple submit buttons without distinguishing `name`/`value` when needed.
- Sensitive data via `method="get"` — exposed in URL, history, referrer.

## Related concepts

- [Forms](/concepts/forms.md) — Container attributes
- [Input Elements](/concepts/inputs.md) — Control participation rules
- [Validation](/concepts/validation.md) — Blocks submission when invalid
