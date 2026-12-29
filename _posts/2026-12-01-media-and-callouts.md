---
title: Media and callouts
subtitle: Videos, Spotify, galleries and the five callouts
excerpt: The media snippets and callout classes that chulapa2 brings back from chulapa.
categories: [demo]
tags: [demo, media, image, kramdown]
gallery_alts:
  https://picsum.photos/id/1015/1200/800.webp: A river winding between rocky cliffs
  https://picsum.photos/id/1016/800/1200.webp: Red rock canyon at sunset
  https://picsum.photos/id/1018/1200/800.webp: A road below green cliffs in the mist
  https://picsum.photos/id/1019/800/1000.webp: Dark clouds over the sea
  https://picsum.photos/id/1036/1200/800.webp: A yellow tent in a snowy mountain camp
  https://picsum.photos/id/1039/800/1200.webp: A waterfall in a green valley
---

chulapa2 keeps chulapa's media snippets at their paths, so a post includes
them with one line of Liquid. Callouts are Kramdown classes on any block.

## Callouts

Add a callout class after a paragraph, as in `{: .callout-note}`.

Check the [snippet reference](https://github.com/dieghernan/chulapa2#readme) for every parameter.
{: .callout-note role="note" aria-label="Note"}

Pin the theme to a commit with `remote_theme: dieghernan/chulapa2@<commit>`.
{: .callout-tip role="note" aria-label="Tip"}

Galleries take external URLs or images of the site itself.
{: .callout-important role="note" aria-label="Important"}

Players load their provider's page when they come into view.
{: .callout-warning role="note" aria-label="Warning"}

Font Awesome icons need `fa_version` or `fa_kit_code` in `_config.yml`.
{: .callout-caution role="note" aria-label="Caution"}

## Video

```liquid
{% raw %}{% include snippets/video.html provider="youtube" id="1hXYuWTWVww" name="Menorca - Isla Bonita" %}{% endraw %}
```

{% include snippets/video.html provider="youtube" id="1hXYuWTWVww" name="Menorca - Isla Bonita" %}

`provider` also accepts `vimeo`, `dailymotion`, `google-drive` and
`bilibili`, and `fileurl` plays a video file. `snippets/youtube.html` is a
shortcut for YouTube.

## Spotify

```liquid
{% raw %}{% include snippets/spotify.html id="51UMKmK4msZFxtUhOu06zs" title="Belief by John Mayer on Spotify" %}{% endraw %}
```

{% include snippets/spotify.html id="51UMKmK4msZFxtUhOu06zs" title="Belief by John Mayer on Spotify" %}

## Galleries

Both galleries take a comma-separated list of image URLs in `external`, or
the site's own images through `internal`. `gallery_alts` in the front matter
describes each image.

{% assign sample_gallery = "https://picsum.photos/id/1015/1200/800.webp,https://picsum.photos/id/1016/800/1200.webp,https://picsum.photos/id/1018/1200/800.webp,https://picsum.photos/id/1019/800/1000.webp,https://picsum.photos/id/1036/1200/800.webp,https://picsum.photos/id/1039/800/1200.webp" %}

### Masonry

```liquid
{% raw %}{% include snippets/masonry.html external=sample_gallery image_alts=page.gallery_alts %}{% endraw %}
```

{% include snippets/masonry.html external=sample_gallery image_alts=page.gallery_alts %}

### Carousel

```liquid
{% raw %}{% include snippets/carousel.html external=sample_gallery image_alts=page.gallery_alts label="Landscapes" controls=true indicators=true %}{% endraw %}
```

{% include snippets/carousel.html external=sample_gallery image_alts=page.gallery_alts label="Landscapes" controls=true indicators=true %}
