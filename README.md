# chulapa2 remote

This example uses [chulapa2](https://github.com/dieghernan/chulapa2)
through `jekyll-remote-theme`. Clone or fork this repository to reuse the
example.

It contains a basic configuration that gives you a site with:

- [Sample posts](./_posts/) and a [paginated blog index](./blog/index.html).
- A [sample collection](./_cheatsheet/) with Markdown and kramdown cheatsheets.
- Tag and category clouds for the posts.
- A [GitHub Actions workflow](.github/workflows/) for deploying the site.
- The Expressive skin, with its own dark mode, and a [demo page](./_pages/current_skin.md) with the Bootstrap components in the current skin.
- A sample 404 page.
- A sample [`_config.yml`](_config.yml) with the theme and optional settings.
- A sample [`algolia-search.yml`](algolia-search.yml) for indexing the site in Algolia with GitHub Actions. See the guidance at the top of the file.
- Sample files for extending the theme with your [own scripts](./_includes/custom/) and [CSS](./assets/css/).

Edit your site details in `_config.yml` and replace the sample content.
Run `bundle install` and `bundle exec jekyll serve` to preview your site.
`remote_theme` follows the latest chulapa2 commit. To pin a version, append
a tag or commit to it, for example `dieghernan/chulapa2@<commit>`, and
rebuild.

See the [configuration reference](https://dieghernan.github.io/chulapa2/docs/configuration)
for every option.
