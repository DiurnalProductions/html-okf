---
type: Concept
title: SEO Structure
description: "HTML markup patterns that support search engine discoverability — titles, descriptions, headings, landmarks, and canonical structure."
tags: [html, seo, metadata, discoverability]
prerequisites:
  - concepts/meta-tags
  - concepts/link-relations
  - concepts/content-organization
related:
  - concepts/headings-system
  - concepts/semantic-html
resource: "https://developer.mozilla.org/en-US/docs/Glossary/SEO"
timestamp: 2026-01-01
---

## Summary

SEO-oriented HTML uses **semantic structure and metadata** so crawlers can understand page topic, hierarchy, and canonical identity. This is not a separate language — it is disciplined use of `title`, meta description, heading outline, `main` content, `link rel="canonical"`, and meaningful link text within the existing document tree.

## Mental model

Crawlers traverse the **same DOM tree** as browsers, weighting:

```
head
├── title              (primary page title in SERP)
├── meta description   (snippet candidate)
└── link canonical     (authoritative URL)

body
├── main
│   ├── h1             (primary topic)
│   ├── structured headings
│   └── meaningful internal links
└── nav
```

Structure in `body` reinforces metadata in `head`. Keyword stuffing in hidden elements or irrelevant meta tags violates the model — semantics and content quality dominate.

## Example

```html
<head>
  <title>DOM Tree — HTML Knowledge Pack</title>
  <meta name="description" content="Learn how HTML parses into a hierarchical DOM tree.">
  <link rel="canonical" href="https://example.com/concepts/dom-tree">
</head>
<body>
  <main>
    <h1>DOM Tree</h1>
    <p>HTML documents form a <a href="/concepts/document-structure">structured tree</a>.</p>
  </main>
</body>
```

## Common mistakes

- Missing or duplicate `h1` — unclear primary topic.
- `title` and `h1` completely unrelated — confuses indexing.
- Hidden text blocks for keywords — penalized as spam.
- Every page sharing identical meta description.
- Non-semantic `div` structure hiding content hierarchy from crawlers.

## Related concepts

- [Meta Tags](/concepts/meta-tags.md) — Head-level discoverability
- [Content Organization](/concepts/content-organization.md) — Body structure for crawlers
- [Semantic HTML](/concepts/semantic-html.md) — Meaningful elements
- [Headings System](/concepts/headings-system.md) — Topic hierarchy
