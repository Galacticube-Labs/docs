# Galacticube Wiki

Public documentation for [Galacticube 2](https://github.com/Galacticube-Labs/Galacticube).

**Site:** https://galacticube-labs.github.io/docs/

Built with **[Zensical](https://zensical.org/)** (reads `mkdocs.yml`). Public pages are **English-only**.

## Local

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
pip install -r requirements.txt
zensical serve
```

Build:

```bash
zensical build --clean
```

Output: `site/`.

## Deploy

Push to `main` → `.github/workflows/deploy.yml` → GitHub Pages (`zensical build --clean`).

## Style

Calm dark slate — cube destination icons, no neon glow. Matches the mod’s space UI without cyber accents.
