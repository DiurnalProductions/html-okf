---
id: html.images
type: concept
title: Images
description: The img and picture elements for embedding raster and vector images with alternative text and responsive sources.
tags: [html, images, img, alt, responsive]
prerequisites:
  - html.media-embedding
related:
  - html.media-accessibility
  - html.media-embedding
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img
timestamp: 2026-01-01
---

## Summary

The `img` element embeds an **image resource** into the tree as a void, replaced node. The required `alt` attribute provides a text alternative when the image cannot be displayed or must be described for assistive technologies. `picture` with `source` children enables responsive image selection.

## Mental model

Images are **leaf nodes referencing binary or vector assets**:

```
figure
├── picture
│   ├── source [media="(min-width: 800px)"]
│   ├── source [type="image/webp"]
│   └── img [src] [alt="description"]
└── figcaption
```

`alt` carries meaning:

- Descriptive alt when the image conveys information
- Empty alt (`alt=""`) when image is purely decorative
- No alt omission — always present on `img`

`srcset` and `sizes` let the browser choose resolution-appropriate assets from the tree attributes alone.

## Example

```html
<img src="logo.png" alt="Company Name">
<picture>
  <source srcset="hero.webp" type="image/webp">
  <img src="hero.jpg" alt="Team collaborating in office">
</picture>
```

## Common mistakes

- Missing or filename-based `alt` text (`alt="IMG_4521.jpg"`).
- Using `img` for icons that need accessible names without accompanying text.
- Decorative images with verbose alt — noise for screen reader users.
- Stretching small images — provide adequate resolution via `srcset`.
- Putting essential text inside images instead of HTML text.

## Related concepts

- [Media Embedding](/concepts/media-embedding.md) — General embedding model
- [Media Accessibility](/concepts/media-accessibility.md) — Alt text and figure patterns
