---
layout: default
title: Diagrams and photo viewers
subtitle: Mermaid diagrams and PhotoSwipe galleries
permalink: /theme-22
mermaid: true
gallery_alts:
  https://picsum.photos/seed/chulapa22a/900/600.webp: A stone breakwater beside calm water
  https://picsum.photos/seed/chulapa22b/900/600.webp: A rocky beach with wooded islands offshore
include_on_search: true
---

## Mermaid diagram

Set `mermaid: true` in a page's front matter and add a Mermaid code block.

```mermaid
flowchart LR
  A[Write content] --> B[Build with Jekyll]
  B --> C[Publish your site]
```

## PhotoSwipe gallery

Select an image to open the viewer. Use the arrow keys to move between images
and Escape to close it. Without JavaScript, each link opens the original image.
These sample images are served by Picsum Photos and require a network connection.

{% assign gallery_images = "https://picsum.photos/seed/chulapa22a/900/600.webp,https://picsum.photos/seed/chulapa22b/900/600.webp" %}
{% include_cached snippets/masonry.html external=gallery_images image_alts=page.gallery_alts photoswipe=true %}

Enable the viewer by passing the unquoted boolean `photoswipe=true` to
`snippets/masonry.html` or `snippets/carousel.html`.

See [diagrams and galleries](https://dieghernan.github.io/chulapa2/docs/rich-content) in the chulapa2 documentation
for every option.
