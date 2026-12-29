# The Land of Oz

Source for [ozzieliu.com](https://ozzieliu.com), a Jekyll blog. Version 3.0 (ruby slippers).

## The 3.0 design

- **Look:** clean and minimal, with a crystal orb logo. Newsreader for headings and post text, Inter for everything else. Emerald links that turn ruby on hover. Light and dark follow the reader's system setting.
- **Home:** the 3 newest notes on top, then posts, newest first, 5 to a page (`paginate` in `_config.yml`).
- **Top bar:** Notes, Archive, About, RSS, plus GitHub and LinkedIn icons.
- **Posts:** date and reading time, title, optional cover image, tags, then links to the previous and next post.
- **Footer:** shows `version` and `build_name` from `_config.yml`. Change both there for the next release.
- **Feeds:** posts at `/feed.xml`, notes at `/notes.xml`.

## Publish

Merging to `main` publishes the site. The `Deploy blog` workflow builds it and pushes the result to [ozzieliu/ozzieliu.github.io](https://github.com/ozzieliu/ozzieliu.github.io), which GitHub Pages serves. It takes a couple of minutes.

Pull requests run a test build (`build-check.yml`) and never deploy.

## Write a post

Add `_posts/YYYY-MM-DD-my-title.md`:

```markdown
---
layout: post
title: "My title"
date: "2026-12-30 09:00"
tags: [data-science, ai]
description: "One line for link previews."
img: my-cover.jpg   # optional, from assets/img/
---

Post text in Markdown.
```

Unfinished posts can wait in `_drafts/`, which isn't published.

## Write a note

Notes are short dated lines, like a shop's daily log: what you shipped, where you're working from, what's on your mind. The 3 newest show on Home, all of them on `/notes/` grouped by month, and each gets its own page and an entry in `/notes.xml`.

Add `_notes/YYYY-MM-DD.md`, one file per day:

```markdown
---
date: 2026-12-30
---
One or two lines about the day. Markdown and links work.
```

Keep it to a line or two. Anything longer is probably a post.

## Preview locally

```sh
bundle install
bundle exec jekyll serve --drafts
```

Then open http://localhost:4000.

## Where things live

| Path | What it is |
| --- | --- |
| `_config.yml` | Site title, version and build name, analytics ID |
| `_layouts/`, `_includes/` | Page templates, header, footer, orb logo |
| `assets/css/site.css` | All styles, light and dark |
| `assets/img/` | Post images |
| `about.html`, `notes.html`, `tags.html` | About, notes archive, and the Archive page (posts by tag, at `/projects/`) |
| `_plugins/lazy_images.rb` | Lazy-loads images in posts |
| `.github/workflows/` | Deploy and pull request build checks |

## License

Started from the [Flexible-Jekyll](https://github.com/artemsheludko/flexible-jekyll) theme by Artem Sheludko, under the GNU General Public License v3.0. See `LICENSE`.
