# Galacticube Docs

Public documentation for [Galacticube 2](https://github.com/Galacticube-Labs/Galacticube).

**Site:** https://galacticube-labs.github.io/docs/

Public pages are **English-only**.

## Local

```bash
pip install -r requirements.txt
mkdocs serve
```

```bash
mkdocs build
```

Output: `site/`.

## Deploy

Push to `main` → `.github/workflows/deploy.yml` → GitHub Pages.

Repo settings: **Pages → Source = GitHub Actions**.

## Stack

- [MkDocs](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- Theme CSS tuned to in-mod galactic map / HUD colors
