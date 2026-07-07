---
type: Concept
title: Media Embedding
description: "Embedding external resources — images, audio, video, documents — as nodes in the HTML document tree."
tags: [html, media, embedding, resources]
prerequisites:
  - concepts/inline-vs-block
  - concepts/element-hierarchy
related:
  - concepts/images
  - concepts/audio-video
  - concepts/iframes
  - concepts/media-accessibility
resource: "https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding"
timestamp: 2026-01-01
---

## Summary

Media embedding inserts **external resources** into the document tree as specialized element nodes. Unlike text, embedded resources are referenced by URL (`src`, `srcset`, `poster`) and may require alternative text, captions, or fallbacks. The browser fetches and presents them within the parsed structure — before author scripts run.

## Mental model

Embedded nodes are **leaves that point outward**:

```
article
├── p
├── figure              (groups media + caption)
│   ├── img [src]       (replaced element — no children)
│   └── figcaption
└── video [src]
    └── source          (child specifies media variant)
```

Categories:

- **Replaced elements** (`img`, `video`, `audio`) — content comes from external resource
- **Nested contexts** (`iframe`, `embed`, `object`) — child browsing context or plugin object
- **Linked resources** (`picture` with `source` children) — responsive selection among variants

## Example

```html
<figure>
  <img src="diagram.png" alt="System architecture diagram">
  <figcaption>Figure 1: Component layout</figcaption>
</figure>
```

## Common mistakes

- Embedding media without text alternatives or captions.
- Using media elements for decoration without empty alt or CSS backgrounds appropriately.
- Autoplaying audio/video without user control — accessibility and UX harm.
- Treating `iframe` as a generic `div` — it creates a separate document tree.
- Omitting dimensions or aspect ratio hints — causes layout shift during load.

## Related concepts

- [Images](/concepts/images.md) — Still image embedding
- [Audio and Video](/concepts/audio-video.md) — Time-based media
- [Iframes](/concepts/iframes.md) — Nested browsing contexts
- [Media Accessibility](/concepts/media-accessibility.md) — Inclusive embedding patterns
