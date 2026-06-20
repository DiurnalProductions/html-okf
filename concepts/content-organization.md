---
id: html.content-organization
type: concept
title: Content Organization
description: Principles for grouping, ordering, and hierarchically structuring page content within the DOM tree.
tags: [html, organization, structure, grouping]
prerequisites:
  - html.semantic-html
related:
  - html.headings-system
  - html.sections-articles-navigation
  - html.seo-structure
resource: https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Document_and_website_structure
timestamp: 2026-01-01
---

## Summary

Content organization is how you **arrange the body tree** so readers and machines understand relationships between blocks of information. Group related content under semantic parents, establish clear hierarchy with headings, and separate recurring chrome (header, nav, footer) from primary content (`main`).

## Mental model

Organize the body as **nested regions of purpose**:

```
body
├── header          (site identity — repeated)
├── nav             (wayfinding — repeated)
├── main            (unique primary content per page)
│   ├── article(s)  (self-contained compositions)
│   └── aside       (tangentially related)
└── footer          (meta links, copyright — repeated)
```

Each region is a subtree. Primary content should live in one `main` landmark. Articles can nest sections; lists group homogeneous items. Order in the tree affects tab order and screen reader reading order (before CSS reordering).

## Example

```html
<body>
  <header><h1>Site Name</h1></header>
  <nav>...</nav>
  <main>
    <article>
      <h2>Post Title</h2>
      <p>Body text.</p>
    </article>
  </main>
  <footer><p>© 2026</p></footer>
</body>
```

## Common mistakes

- Multiple `main` elements on a single page.
- Burying primary content deep in unlabeled `div` wrappers.
- Mixing unrelated topics in one `article` without sectional headings.
- Omitting landmarks — users cannot jump to main content efficiently.
- Organizing by visual layout columns instead of logical content groups.

## Related concepts

- [Headings System](/concepts/headings-system.md) — Hierarchy within groups
- [Sections, Articles, and Navigation](/concepts/sections-articles-navigation.md) — Specific organizational elements
- [SEO Structure](/concepts/seo-structure.md) — Organization for discoverability
