---
id: html.head-element
type: concept
title: Head Element
description: The head element as the metadata branch of the document tree — title, charset, stylesheets, scripts, and machine-readable properties.
tags: [html, metadata, head]
prerequisites:
  - html.document-structure
related:
  - html.meta-tags
  - html.link-relations
  - html.seo-structure
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/head
timestamp: 2026-01-01
---

## Summary

The `head` element holds **document metadata** — information about the page, not primary user-visible content. Children include `title`, `meta`, `link`, `style`, `script`, `base`. Browsers and crawlers read this branch while building the document; it is parsed as part of the tree before body rendering.

## Mental model

`head` is a **sibling branch** to `body`, not inside it:

```
html
├── head                    (metadata subtree)
│   ├── meta [charset]
│   ├── title
│   ├── meta [name="description"]
│   ├── link [rel="stylesheet"]
│   └── script
└── body                    (content subtree)
    └── ...
```

Nothing in `head` should be primary page content. Metadata here influences tab title, encoding, social previews, resource loading, and SEO — all without appearing as body flow content.

## Example

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>HTML Knowledge Pack</title>
  <link rel="stylesheet" href="styles.css">
</head>
```

## Common mistakes

- Visible headings or paragraphs in `head` — belongs in `body`.
- Omitting `charset` early — risk of mojibake.
- Multiple `title` elements — unpredictable behavior.
- Placing `meta viewport` in `body` — must be in `head`.
- Duplicating metadata across `head` and inline body without purpose.

## Related concepts

- [Meta Tags](/concepts/meta-tags.md) — Named metadata properties
- [Link Relations](/concepts/link-relations.md) — `link` element relations
- [HTML Document Structure](/concepts/document-structure.md) — Head vs body roles
