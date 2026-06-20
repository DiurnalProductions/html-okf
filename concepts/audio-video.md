---
id: html.audio-video
type: concept
title: Audio and Video
description: Native audio and video elements for embedding time-based media with tracks, controls, and fallback content.
tags: [html, audio, video, multimedia]
prerequisites:
  - html.media-embedding
related:
  - html.media-accessibility
  - html.images
resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video
timestamp: 2026-01-01
---

## Summary

`audio` and `video` elements embed **time-based media** in the document tree. Child `source` elements specify format variants; `track` adds captions, subtitles, and descriptions. The `controls` attribute exposes native playback UI. Media participates in the tree as replaced elements with accessible name and state from attributes and child tracks.

## Mental model

Time-based media nodes branch to **variants and text tracks**:

```
video
├── source [src="movie.webm" type="video/webm"]
├── source [src="movie.mp4" type="video/mp4"]
├── track [kind="captions" srclang="en"]
└── p (fallback text if video unsupported)
```

The browser selects a playable `source`, exposes controls if requested, and surfaces text tracks to the accessibility tree. Autoplay and muted attributes affect user experience and policy — use deliberately.

## Example

```html
<video controls width="640" poster="preview.jpg">
  <source src="talk.webm" type="video/webm">
  <source src="talk.mp4" type="video/mp4">
  <track kind="captions" src="talk.vtt" srclang="en" label="English">
  <p>Your browser does not support video. <a href="talk.mp4">Download</a>.</p>
</video>
```

## Common mistakes

- Video without captions for speech content.
- Autoplay with sound — disruptive and often blocked.
- No fallback content inside the element for unsupported browsers.
- Relying on `poster` alone to convey information available only in the video.
- Single format without `source` alternatives — compatibility gaps.

## Related concepts

- [Media Embedding](/concepts/media-embedding.md) — Embedding model
- [Media Accessibility](/concepts/media-accessibility.md) — Captions and transcripts
- [Images](/concepts/images.md) — `poster` image attribute
