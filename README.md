# Houzhen Liu — Academic Website

A lightweight Jekyll personal website hosted on GitHub Pages, with a visual style adapted from [Qirun Zeng's academic website](https://qirunzeng.github.io/). No external theme, UI framework, icon library, web font, or JavaScript dependency.

## Local preview

```sh
bundle install
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000`.

## Editing content

| What to edit | File |
| --- | --- |
| Name, role, affiliation, email, profile links, avatar | `_data/profile.yml` |
| Homepage introduction, selected paper IDs, Service | `index.md` |
| Publications (titles, authors, links, venue) | `_data/publications.yml` |
| News / recent updates (newest first) | `_data/news.yml` |
| Projects | `_data/projects.yml` |
| Full CV (education, experience, skills, awards) | `cv.html` |
| Navigation items & site URL | `_config.yml` |
| Portrait photo | `images/profile.jpg` (1:1, replace with your own photo) |

The homepage renders `index.md` body inside `_layouts/home.html`, which uses `_includes/profile.html`, `_includes/publication.html`, and `_includes/news.html`. All pages share `_layouts/default.html` and `assets/css/main.css`.

## Existing URLs

- `/` — homepage (also redirects `/about/` and `/about.html`)
- `/publications/` — publications
- `/projects/` — projects
- `/cv/` — CV (also redirects `/resume`)
- `/news/` — all news updates

## Design

Light and dark themes follow the system preference and can be toggled from the header; the choice is stored in `localStorage` under `hl-theme`. The layout has a sticky header, a 200px sticky profile column on desktop, a single-column responsive view on smaller screens, and system fonts. Styling tokens live in the top of `assets/css/main.css`; small interactions (copy email, theme toggle, publication tag alignment) live in `assets/js/site.js`.
