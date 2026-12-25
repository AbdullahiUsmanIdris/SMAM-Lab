# Structural Mechanics and Additive Manufacturing Lab website

Website for the lab led by Muhammet Muaz Yalçın at Sakarya University. Adapted from the MIT-licensed [Fraser Lab site](https://github.com/fraser-lab/fraser-lab.github.io); see `LICENSE`.

## Preview

    bundle install
    bundle exec jekyll serve

## Publish

Push to a GitHub repository, then turn on Pages under Settings > Pages. The address is set in `_config.yml` (`url` and `baseurl`); change it there if the repository moves.

## Edit

- People: `_members/`. For a portrait, save a square image in `static/img/members/` and change `image`.
- Papers: `_publications/`, one file each.
- News: `_posts/YYYY-MM-DD-title.md`.
- Figures and credits: `static/img/pub/` and `_data/figures.json`.

## Turkish version

Pages under `tr/` mirror the English ones. Update both when you change text.

- Shared labels: `_data/i18n.yml`
- People: `role_tr`, `image_alt_tr` and `bio_tr` in each `_members/` file
- News: a file with the same name in `_posts/` and `tr/_posts/`
- Figure captions: `alt_tr` in `_data/figures.json`

## Image licences

Figures are CC BY 4.0 or CC BY-NC 4.0, not MIT. Sources are in `_data/figures.json` and on the gallery page. The two CC BY-NC figures cannot be used commercially.
