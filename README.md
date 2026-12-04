English | [简体中文](README.zh-CN.md)

# richuff.github.io

The static site behind [richuff.top](https://richuff.top/) — a personal blog sharing notes and
experience on frontend, backend, Android, and Unity development.

## About

- Generated with [Hexo](https://hexo.io/) 7 and the Hingle theme
- Posts are grouped by year (`2024/`, `2025/`, `2026/`) with archives, categories, tags, and a
  client-side search index (`search-index.json`)
- This repository contains the **published output** served by GitHub Pages; the Hexo source is
  maintained separately

## Structure

| Path | Purpose |
| --- | --- |
| `index.html` | Home page |
| `2024/`, `2025/`, `2026/` | Posts grouped by year |
| `archives/`, `categories/`, `tags/` | Archive, category, and tag pages |
| `page/` | Paginated post listings |
| `static/`, `js/` | Theme assets, Mermaid support, and site scripts |
| `search-index.json` | Prebuilt client-side search index |

## Viewing locally

Because the site is plain static output, serve the repository root over HTTP:

```bash
python -m http.server 8080
```

Then open <http://localhost:8080/>.

## Deployment

The `main` branch is served by GitHub Pages at <https://richuff.top/>.

## Notes

The files here are generated. Make content changes in the Hexo source and publish again instead of
editing the generated HTML by hand.
