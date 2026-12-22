# konstantinosioannidis.github.io

GitHub turns these files into the website automatically after every change.

| To change | Edit |
|---|---|
| A talk, paper, course or personal post | one `.md` file in `_talks`, `_research`, `_publications`, `_teaching` or `_personal` |
| The text of a page, or the headings of a list | the file in `pages` |
| Profile panel, social links, top menu | `_config.yml` |
| Colours, sizes, spacing | `style.css` |
| PDFs, images, video | `files` |
| How paper and course pages are laid out | `_layouts/item.html` |
| What surrounds every page (menu, profile, footer) | `_layouts/default.html` |
| How the lists of papers and talks are built | `_includes` |

## Preview on your own computer

In the VS Code terminal, run `bundle install` once, then `bundle exec jekyll serve`, and open http://localhost:4000. Restart it after changing `_config.yml`.

## New talk

Add a file to `_talks`. It then appears on the talks page, the talk map and the paper's page.

```yaml
---
title: "Economic Science Association European Meeting"
paper: kme                  # file name of the paper, without .md
category: conferences       # seminars, conferences or workshops
date: 2025-09-06
location: Brno
country: Czechia
latitude: 49.199            # leave out both for online talks
longitude: 16.605
---
```

For two papers at the same event, add two files with the same title and year. The event is shown once on the talks page and the map, and on both papers' pages.

## New paper

Add a file to `_research` (`category: working` or `progress`; any other word hides it from the list) or `_publications` (`category: journals`, `conferences` or `consortium`). Leave out any field you do not need.

```yaml
---
title: "Title"
authors: "Konstantinos Ioannidis, Second Author"
category: working
stage: "Under review"       # research only
venue: "Journal"            # publications only
date: 2026-03-31            # publications only
funding: "Funder"
paperurl: /files/research/file.pdf
appendixurl: /files/research/file_app.pdf
link_publication: "https://..."
link_data: "https://..."
link_preregistration: "https://..."
link_demo: "https://..."
abstract: "Text"
keywords: "one, two"
jel_codes: "C91, D91"
---
```

When a paper is published, move its file from `_research` to `_publications` and keep the file name, so that its talks follow it.
