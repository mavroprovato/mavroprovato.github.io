# Public website

Source for https://www.mavroprovato.net, built with [Jekyll](https://jekyllrb.com/) and the
[Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme.

## Local development

Requires the Ruby version in `.ruby-version` (e.g. via `rvm install ruby-4.0.10`). Then install the dependencies:

```shell
bundle install
```

Run a local server with live reload:

```shell
jekyll serve --livereload
```

The site will be available at http://localhost:4000. Restart the server after changing `_config.yml`.

## Deployment

Every push to `master` builds and deploys the site to GitHub Pages via
[GitHub Actions](.github/workflows/pages.yml).
