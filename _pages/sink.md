---
header_image: https://images.unsplash.com/photo-1664695407561-72d0d171e44e?auto=compress&fm=webp&fit=crop&w=1200&q=80
header_image_alt: The iron and glass front of the Mercado de San Miguel in Madrid
image_small: https://images.unsplash.com/photo-1664695407561-72d0d171e44e?auto=compress&fm=webp&fit=crop&w=700&q=65
title: '<span class="chulapa">chulapa2</span> components sink'
subtitle: 'The main <span class="chulapa">chulapa2</span> components on one page'
excerpt: Callouts, code, math, diagrams, galleries, document lists and more, on one page.
layout: default
header_type: post
project_links:
  - label: 'Read the docs'
    url: https://dieghernan.github.io/chulapa2/docs
    icon: bi bi-book
date: 2020-12-31
last_modified_at: 2026-12-29
tags: [demo, image, bootstrap]
categories: [demo]
show_tags: true
show_categories: true
show_comments: true
include_on_search: true
show_breadcrumb: true
show_date: true
show_sociallinks: true
show_author: true
citation: true
author:
  name: Guest Author
  url: https://example.com/guest/
  avatar: /assets/img/avatars/guest-author.webp
  location: Madrid
  links:
    - url: https://github.com/example
      icon: bi bi-github
      label: GitHub
    - url: https://x.com/example
      icon: bi bi-twitter-x
      label: X
show_sidetoc: true
h_max: 3
mathjax: true
mermaid: true
permalink: /sink
gallery_alts:
  https://picsum.photos/id/1015/1200/800.webp: A river winding between rocky cliffs
  https://picsum.photos/id/1016/800/1200.webp: Red rock canyon at sunset
  https://picsum.photos/id/1018/1200/800.webp: A road below green cliffs in the mist
  https://picsum.photos/id/1019/800/1000.webp: Dark clouds over the sea
  https://picsum.photos/id/1036/1200/800.webp: A yellow tent in a snowy mountain camp
  https://picsum.photos/id/1039/800/1200.webp: A waterfall in a green valley
  /assets/img/kitchen-sink/dunes.webp: Illustrated dunes
  /assets/img/kitchen-sink/forest.webp: Illustrated green woodland
  /assets/img/kitchen-sink/harbor.webp: Illustrated harbor
gallery_previews:
  https://picsum.photos/id/1015/1200/800.webp: https://picsum.photos/id/1015/600/400.webp
  https://picsum.photos/id/1016/800/1200.webp: https://picsum.photos/id/1016/400/600.webp
  https://picsum.photos/id/1018/1200/800.webp: https://picsum.photos/id/1018/600/400.webp
  https://picsum.photos/id/1019/800/1000.webp: https://picsum.photos/id/1019/400/500.webp
  https://picsum.photos/id/1036/1200/800.webp: https://picsum.photos/id/1036/600/400.webp
  https://picsum.photos/id/1039/800/1200.webp: https://picsum.photos/id/1039/400/600.webp
series:
  - id: demos
    order: 1
---


{% include snippets/series-chapters.html %}

This page shows the main components in use. Open
[its source](https://github.com/dieghernan/chulapa2-remote/blob/main/_pages/sink.md)
to copy one, or read [Add rich content](https://dieghernan.github.io/chulapa2/docs/rich-content)
to learn how each works.

## The market

The stalls open early, and [the shared tables](#the-tables) fill before noon.

### The tables

Visitors compare prices and stay for a second round.

<figure class="blockquote">
  <blockquote>
    <p>The market is the heart of the square.</p>
  </blockquote>
  <figcaption class="blockquote-footer">A local vendor</figcaption>
</figure>

> Ask for the market's own bread.
>
> > A nested quote keeps its indent without a second border.
>
> Then find a table outside.

<figure class="figure">
  <img class="img-fluid rounded" src="https://images.unsplash.com/photo-1609780447631-05b93e5a88ea?auto=compress&fm=webp&fit=crop&w=800&h=500&q=80" width="800" height="500" loading="lazy" alt="Crates of fruit stacked on a market stall">
  <figcaption class="figure-caption">Stalls at opening time</figcaption>
</figure>

![Lit market stalls on a dark street](https://images.unsplash.com/photo-1549366970-6b64335a55cb?auto=compress&fm=webp&fit=crop&w=800&h=500&q=80){: loading="lazy" width="800" height="500"}

Stalls at closing time, after the last round of the day.
{: .caption}

## Callouts

A class after a paragraph turns it into a callout:

```markdown
Review the opening hours before you go.
{: .callout-note}
```

Review the [opening hours](#task-list-and-footnotes) before you go.
{: .callout-note role="note" aria-label="Note"}

Arrive early to [find a table](#task-list-and-footnotes).
{: .callout-tip role="note" aria-label="Tip"}

Some stalls [close on Mondays](#task-list-and-footnotes).
{: .callout-important role="note" aria-label="Important"}

Card payments may need a [minimum amount](#task-list-and-footnotes).
{: .callout-warning role="note" aria-label="Warning"}

Do not leave [bags](#task-list-and-footnotes) unattended.
{: .callout-caution role="note" aria-label="Caution"}

## Disclosures

<details class="my-3">
  <summary>Additional information</summary>
  <p>This disclosure opens and closes without JavaScript.</p>
</details>

## Icons

<p class="d-flex flex-wrap gap-5">
  <span><i class="bi bi-geo-alt" aria-hidden="true"></i> Madrid</span>
  <span><i class="bi bi-calendar-event" aria-hidden="true"></i> Saturday</span>
  <a href="https://icons.getbootstrap.com/"><i class="bi bi-bootstrap" aria-hidden="true"></i> Bootstrap Icons</a>
</p>

## Task list and footnotes

- [x] Check the opening hours.
- [ ] Bring a reusable bag.

The market opens on Sundays and public holidays.[^hours]

[^hours]: Some stalls open later in winter.

## Table

| Stall | Opens | Closes |
| --- | --- | --- |
| Fruit | 08:00 | 14:00 |
| Bakery | 07:30 | 13:30 |

## Code

```ruby
puts "The market opens at 08:00"
```

## Mathematics

For a right triangle, the Pythagorean theorem states that $$a^2 + b^2 = c^2$$.

The area under the line $$y = x$$ on the unit interval is

$$
\int_0^1 x\,dx = \frac{1}{2}.
$$

MathML needs no script. See it in the
[Markdown cheatsheet]({{ '/cheatsheets/01-markdown-cheat-sheet' | relative_url }}#formulas).

## Diagrams

```mermaid
flowchart LR
  accTitle: Planning a market visit
  accDescr: Check the opening hours, then browse the stalls and find a table.
  A[Check the hours] -->|Market is open| B[Browse the stalls]
  B --> C[Find a table]
```

## Document lists

The three latest posts:

{% include components/simplelist.html cacheddocs=site.posts cachedlimit=3 heading_level=3 %}

## Search box

A search box for any page, such as the 404 page:

{% include search/local.html %}

## Series navigation

Pages in a series link to each other. This is the panel of the cheatsheets:

{% assign series_example = site.cheatsheet | first %}
{% include snippets/series-chapters.html series_page=series_example %}

## Media

{% include snippets/video.html provider="youtube" id="1hXYuWTWVww"
   name="Menorca - Isla Bonita"
   description="Aerial footage of Menorca, filmed in 2019 with a Mavic Pro drone."
   thumbnail_url="https://img.youtube.com/vi/1hXYuWTWVww/hqdefault.jpg"
   upload_date="2019-07-27T12:44:00-07:00"
   duration="PT2M52S" %}

```liquid
{% raw %}{% include snippets/video.html provider="youtube" id="1hXYuWTWVww" name="Menorca - Isla Bonita" %}{% endraw %}
```

{% include snippets/spotify.html id="51UMKmK4msZFxtUhOu06zs" title="Belief by John Mayer on Spotify" %}

```liquid
{% raw %}{% include snippets/spotify.html id="51UMKmK4msZFxtUhOu06zs" title="Belief by John Mayer on Spotify" %}{% endraw %}
```

## Images

[![A road below green cliffs in the mist](https://picsum.photos/id/1018/1200/800.webp){: loading="lazy" width="1200" height="800" srcset="https://picsum.photos/id/1018/600/400.webp 600w, https://picsum.photos/id/1018/1200/800.webp 1200w" sizes="auto, 100vw"}](https://picsum.photos/id/1018/1200/800.webp){: data-photoswipe="image"}

A caption is a paragraph with the `caption` class. Select the image to open it full screen.
{: .caption}

## Galleries

Galleries take a comma-separated list of image URLs in `external`, or the
site's own images through `internal`. `gallery_alts` in the front matter
describes each image, and `gallery_previews` names a lighter copy to show in
the page.

### External

{% assign externalgallery = "https://picsum.photos/id/1015/1200/800.webp,https://picsum.photos/id/1016/800/1200.webp,https://picsum.photos/id/1018/1200/800.webp,https://picsum.photos/id/1019/800/1000.webp,https://picsum.photos/id/1036/1200/800.webp,https://picsum.photos/id/1039/800/1200.webp" %}


{% include snippets/masonry.html external=externalgallery image_alts=page.gallery_alts image_previews=page.gallery_previews photoswipe=true %}

```liquid
{% raw %}{% include snippets/masonry.html external=externalgallery image_alts=page.gallery_alts image_previews=page.gallery_previews photoswipe=true %}{% endraw %}
```

### Internal

{% include snippets/masonry.html internal="kitchen-sink" image_alts=page.gallery_alts photoswipe=true index_sort="basename" index_sort_asc=true %}

## Carousels

### External

The carousel reuses the gallery previews. Select a photo to open the original.

{% include snippets/carousel.html external=externalgallery image_alts=page.gallery_alts image_previews=page.gallery_previews photoswipe=true label="Landscape photos" interval=4000 controls=true indicators=true %}

```liquid
{% raw %}{% include snippets/carousel.html external=externalgallery image_alts=page.gallery_alts image_previews=page.gallery_previews photoswipe=true label="Landscape photos" interval=4000 controls=true indicators=true %}{% endraw %}
```

### Internal

{% include snippets/carousel.html internal="kitchen-sink" image_alts=page.gallery_alts label="Landscape illustrations" index_sort="basename" index_sort_asc=true interval=4000 controls=true indicators=true %}

## Map

A [Leaflet](https://leafletjs.com/) map of Madrid. The map loads as you
approach this section.

<div id="sink-leaflet-map" class="leaflet-container my-3" style="height: 22rem" role="region" aria-label="Plaza Mayor, Madrid" hidden></div>
<p><span id="sink-leaflet-status" role="status"></span><a href="https://www.openstreetmap.org/#map=13/40.4153/-3.7074">Open the map on OpenStreetMap</a></p>
<template id="sink-leaflet-assets">
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
    integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin="anonymous">
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"
    integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin="anonymous"></script>
</template>
<script>
  {
    const container = document.getElementById("sink-leaflet-map");
    const status = document.getElementById("sink-leaflet-status");
    const observer = new IntersectionObserver(async (entries) => {
      if (!entries.some(entry => entry.isIntersecting)) return;
      observer.disconnect();
      const assets = document.getElementById("sink-leaflet-assets").content;
      try {
        await Promise.all(Array.from(assets.children, asset => new Promise((resolve, reject) => {
          const node = document.importNode(asset, true);
          node.onload = resolve;
          node.onerror = reject;
          document.head.append(node);
        })));
        showMap(container, status);
      } catch {
        container.hidden = true;
        status.textContent = "The interactive map could not be loaded. ";
      }
    }, { rootMargin: "600px" });
    container.hidden = false;
    observer.observe(container);
  }

  function showMap(container, status) {
    const map = L.map(container, { scrollWheelZoom: false }).setView([40.4153, -3.7074], 13);
    const tiles = L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png", {
      attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
    });
    let loadedTile = false;
    tiles.once("tileload", () => { loadedTile = true; });
    tiles.once("load", () => {
      if (!loadedTile) status.textContent = "Map imagery could not be loaded. ";
    });
    tiles.addTo(map);
    L.marker([40.4153, -3.7074], { alt: "Plaza Mayor" }).addTo(map).bindPopup("Plaza Mayor").openPopup();
  }
</script>

{% include photo-credit.html id="market-header" %}
{% include photo-credit.html id="market-opening" %}
{% include photo-credit.html id="market-closing" %}
