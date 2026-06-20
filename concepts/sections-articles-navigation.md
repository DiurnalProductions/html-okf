---
id: html.sections-articles-navigation
type: concept
title: Sections, Articles, and Navigation
description: Sectioning and landmark elements — section, article, nav, aside, header, footer — for structuring page regions in the DOM tree.
tags: [html, sectioning, landmarks, nav, article]
prerequisites:
  - html.headings-system
  - html.content-organization
related:
  - html.document-outline
  - html.semantic-html
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/section
timestamp: 2026-01-01
---

## Summary

Sectioning elements divide the document tree into **named regions** with semantic roles. `nav` marks navigation links; `main` wraps primary content; `article` is self-contained and independently distributable; `section` groups thematically related content with a heading; `aside` holds tangential content; `header`/`footer` bracket introductory and closing content for their ancestor.

## Mental model

Landmarks are **major branches** of the body tree:

```
body
├── header     (intro for body or nearest sectioning ancestor)
├── nav        (link collections for wayfinding)
├── main       (primary content — one per page)
│   ├── article
│   │   ├── header
│   │   ├── section
│   │   └── footer
│   └── aside
└── footer
```

`article` suits blog posts, comments, widgets. `section` requires a heading when used as a generic grouping — otherwise prefer `div`. `nav` should contain navigational links, not every link on the page.

## Example

```html
<main>
  <article>
    <header>
      <h1>Article Title</h1>
      <p>By Author, <time datetime="2026-01-01">Jan 1</time></p>
    </header>
    <section>
      <h2>Introduction</h2>
      <p>...</p>
    </section>
    <footer>Tags: html, semantic</footer>
  </article>
  <aside>
    <h2>Related</h2>
    <nav aria-label="Related posts">...</nav>
  </aside>
</main>
```

## Common mistakes

- Wrapping every `div` in `section` without headings — adds noise, not structure.
- Putting site-wide navigation inside `article` instead of top-level `nav`.
- Multiple `main` landmarks — confuses skip-navigation and screen readers.
- Using `article` for layout columns — articles are compositions, not grids.
- `header`/`footer` confused with `head` element — they live in `body`.

## Related concepts

- [Content Organization](/concepts/content-organization.md) — Broader grouping principles
- [Document Outline](/concepts/document-outline.md) — How sectioning shapes outline
- [Semantic HTML](/concepts/semantic-html.md) — Why landmarks matter
