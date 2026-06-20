---
id: html.media-accessibility
type: concept
title: Media Accessibility
description: Accessible patterns for embedded media — alternative text, captions, transcripts, and descriptive naming in the document tree.
tags: [html, accessibility, media, a11y]
prerequisites:
  - html.media-embedding
  - html.accessibility-tree
related:
  - html.images
  - html.audio-video
  - html.semantic-mapping-assistive-tech
resource: https://developer.mozilla.org/en-US/docs/Learn/Accessibility/Multimedia
timestamp: 2026-01-01
---

## Summary

Media in the HTML tree must be **perceivable and understandable** without sight or hearing. Images need appropriate `alt`; video needs captions; audio needs transcripts; complex figures need `figcaption`. The accessibility tree exposes media nodes with names derived from these HTML attributes — not from CSS or JavaScript alone.

## Mental model

Each media node needs a **text pathway** parallel to the sensory content:

```
figure
├── img [alt="Bar chart: Q4 revenue up 12%"]
└── figcaption "Revenue by quarter"

video
├── track [kind="captions"]
└── track [kind="descriptions"]  (optional extended audio description)
```

Decorative branches should be pruned from the accessibility tree (`alt=""`, `role="presentation"` only when appropriate). Informative media stays in the tree with meaningful names.

## Example

```html
<figure>
  <img src="chart.png" alt="Bar chart showing 12% revenue growth in Q4">
  <figcaption>Figure 2: Quarterly revenue</figcaption>
</figure>

<audio controls>
  <source src="podcast.mp3" type="audio/mpeg">
</audio>
<p><a href="podcast-transcript.html">Read transcript</a></p>
```

## Common mistakes

- Informative images with empty `alt`.
- Decorative images with redundant verbose descriptions.
- Auto-playing media without user control or pause mechanism.
- Videos with automatic captions assumed sufficient without review.
- `iframe` without `title` describing embedded content purpose.

## Related concepts

- [Accessibility Tree](/concepts/accessibility-tree.md) — How media appears to assistive tech
- [Images](/concepts/images.md) — Alt text specifics
- [Audio and Video](/concepts/audio-video.md) — Track elements
- [Semantic Mapping to Assistive Technologies](/concepts/semantic-mapping-assistive-tech.md) — Names and descriptions
