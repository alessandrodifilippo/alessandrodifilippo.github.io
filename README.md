# alessandrodifilippo.github.io

Source code of my personal academic website: [alessandrodifilippo.github.io](https://alessandrodifilippo.github.io).

The site is built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme. Every push to `main` rebuilds it automatically (see `.github/workflows/deploy.yml`), and the built site is published from the `gh-pages` branch.

## Where things are

| What                                     | File                            |
| ---------------------------------------- | ------------------------------- |
| About page (home)                        | `_pages/about.md`               |
| Research                                 | `_pages/research.md`            |
| Teaching                                 | `_pages/teaching.md`            |
| CV                                       | `assets/pdf/Curriculum ADF.pdf` |
| Profile photo                            | `assets/img/prof_pic.jpg`       |
| Social links (email, LinkedIn, Lichess)  | `_data/socials.yml`             |
| Site title, description, search keywords | `_config.yml`                   |
| My style tweaks                          | `_sass/_custom.scss`            |

Everything else (`_layouts/`, `_includes/`, `_plugins/`, the other files in `_sass/`, ...) belongs to the theme. Leaving those files untouched makes it easier to update the theme later.

## News section (currently off)

The news section is kept but switched off. To turn it on:

1. Add items to `_news/`. The three example files show the format. They contain `published: false`, so they don't appear on the site.
2. In `_pages/about.md`, set `announcements: enabled: true` to show the latest news on the home page.
3. Optionally, set `published: true` in `_pages/news.md` to get a full news archive at `/news/`.

## Editing

For text changes, editing the files directly on GitHub is fine: the site updates a few minutes after each commit.

To preview the site on your own computer, run `docker compose up` and open http://localhost:8080. For more, see the [al-folio documentation](https://github.com/alshedivat/al-folio#readme).

## License

The al-folio theme is released under the MIT license (see `LICENSE`).
