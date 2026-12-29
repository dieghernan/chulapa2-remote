# chulapa2 remote

A demo site that uses [chulapa2](https://github.com/dieghernan/chulapa2), a
Jekyll theme on Bootstrap 6, as a remote theme on GitHub Pages.

[See the live site](https://dieghernan.github.io/chulapa2-remote/).

To start a personal blog, use
[chulapa2-101](https://github.com/dieghernan/chulapa2-101), a template with
step-by-step instructions. This repository shows more of the theme:

- [Sample posts](./_posts/) and a [paginated blog index](./blog/index.html).
- A [sample collection](./_cheatsheet/) with Markdown and kramdown cheatsheets.
- Tag and category clouds, and an archive by year.
- A [GitHub Actions workflow](.github/workflows/) for deploying the site.
- A page with the main [chulapa2 components](./_pages/sink.md), and [another](./_pages/current_skin.md) with the Bootstrap components in the current skin.
- The Expressive skin, with its own dark mode.
- A sample 404 page.
- A sample [`_config.yml`](_config.yml) with the theme and optional settings.
- A sample [`algolia-search.yml`](algolia-search.yml) for indexing the site in Algolia with GitHub Actions. The comments at the top of the file explain how to use it.
- Sample files for extending the theme with your [own scripts](./_includes/custom/) and [CSS](./assets/css/).

## Use this example

1. Fork or clone this repository.
2. In your repository, open **Settings > Pages** and set **Source** to
   **GitHub Actions**.
3. In `_config.yml`, change `title`, `description`, `author`, `url`,
   `baseurl` and `repository` to yours, and `comments` to your own provider
   or none.
4. Change the name in `manifest.webmanifest`, and the icons beside it.
5. Replace the sample content. Every push to `main` publishes the site.

To preview it on your computer, run `bundle install` and
`bundle exec jekyll serve`.

`remote_theme` loads the latest chulapa2 at every build. To stay on one
version, append a tag or commit, such as `dieghernan/chulapa2@<commit>`.

See the [configuration reference](https://dieghernan.github.io/chulapa2/docs/configuration)
for every option.

## License

[MIT](LICENSE). The photos come from [Unsplash](https://unsplash.com/), with
their credits in [`_data/photo_credits.yml`](_data/photo_credits.yml), and
from [Lorem Picsum](https://picsum.photos/).
The site icon adapts letters from the Chulapa typeface by Joancarles Casasín
and Pablo Gámez, from an idea by Silvia Fernández Palomar, Ayuntamiento de
Madrid, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
