---
layout: landingpage
title: A landing page
subtitle: A post with another layout and an image header
header_type: image
header_image: https://picsum.photos/id/1015/1200/400.webp
header_image_width: 1200
header_image_height: 400
header_image_alt: A river winding between rocky cliffs
image_small: https://picsum.photos/id/1015/810/270.webp
categories: [landing-page]
tags: [example, demo, layout, image]
---

This post uses the `landingpage` layout, which gives the whole page the colors
of a hero, from the header to the footer. `header_type: image` centers the image
above the title. Set the image's original width and height in pixels to reserve
space while it loads. Use the same aspect ratio for the smaller copy.

```yaml
layout: landingpage
header_type: image
header_image: https://picsum.photos/id/1015/1200/400.webp
header_image_width: 1200
header_image_height: 400
header_image_alt: A river winding between rocky cliffs
image_small: https://picsum.photos/id/1015/810/270.webp
```

See the other [layouts](https://dieghernan.github.io/chulapa2/docs/front-matter#layouts)
and [headers](https://dieghernan.github.io/chulapa2/docs/front-matter#header).
