---
layout: default
title: Diagrams and photo viewers
subtitle: Examples introduced in Chulapa 2.2.0
permalink: /theme-22
mermaid: true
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

{% assign gallery_images = "https://picsum.photos/seed/chulapa22a/900/600,https://picsum.photos/seed/chulapa22b/900/600" %}
{% include_cached snippets/masonry.html external=gallery_images photoswipe=true %}

Enable the viewer by passing the unquoted boolean `photoswipe=true` to
`snippets/masonry.html` or `snippets/carousel.html`.

chulapa2 does not render Mermaid diagrams or open the PhotoSwipe viewer yet:
the diagram shows as code and the images open as plain links. Both wait for
the optional behaviors audit in
[dieghernan/chulapa2#58](https://github.com/dieghernan/chulapa2/issues/58).
See the [migration guide](https://github.com/dieghernan/chulapa2/blob/main/development/migrating-from-chulapa.md) for the
current status of each option.
