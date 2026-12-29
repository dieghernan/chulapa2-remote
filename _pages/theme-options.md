---
layout: default
title: Metadata and video examples
subtitle: 'Page options in <span class="chulapa">chulapa2</span>'
permalink: /theme-options
seo_title: chulapa2 metadata and video examples
social_title: Explore chulapa2 page options
description: Examples of article metadata, social images and a video with complete descriptive metadata.
lang: en-GB
social_locale: en_GB
social_type: article
social_image: https://img.youtube.com/vi/1hXYuWTWVww/hqdefault.jpg
social_image_alt: Thumbnail of the Menorca travel video
social_image_width: 480
social_image_height: 360
social_image_type: image/jpeg
schema_image: https://img.youtube.com/vi/1hXYuWTWVww/hqdefault.jpg
include_on_search: true
# Set canonical_url only when this page should point to another canonical URL.
# List social_locale_alternates only when translated versions of this page exist.
---

The visible heading, browser title and social title can be configured
independently.
This page also declares its language and article type. The video thumbnail
represents
its content in social previews and article structured data.

## Video metadata

This example uses the video metadata of a sample video.
Replace all metadata together when embedding your own video. Upload dates use
ISO 8601 and durations use ISO 8601 durations, such as `PT2M52S`.

{% include snippets/video.html id="1hXYuWTWVww" provider="youtube"
   name="Menorca - Isla Bonita"
   thumbnail_url="https://img.youtube.com/vi/1hXYuWTWVww/hqdefault.jpg"
   upload_date="2019-07-27T12:44:00-07:00"
   description="Exploring Menorca with a Mavic Pro drone in 2019."
   duration="PT2M52S" %}

See [SEO and feeds](https://dieghernan.github.io/chulapa2/docs/seo-and-feeds) in the chulapa2 documentation for the
metadata of pages and videos.
