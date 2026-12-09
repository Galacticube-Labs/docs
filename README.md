# Galacticube Wiki

Public documentation for [Galacticube 2](https://github.com/Galacticube-Labs/Galacticube).

**Site:** https://galacticube-labs.github.io/docs/

Built with **[Zensical](https://zensical.org/)** as the static-site engine (`theme.variant: modern`).  
Visual design is **original Galacticube** house styling (cube bevel panels, hull steel) — not a copy of another docs brand.

Public pages are **English-only**.

## Local

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
zensical serve
```

```bash
zensical build --clean
```

## Deploy

Push to `main` → GitHub Actions → Pages.
