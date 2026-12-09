# Contributing

## Repositories

| Repo | Purpose |
|------|---------|
| [Galacticube-Labs/Galacticube](https://github.com/Galacticube-Labs/Galacticube) | Mod code (Fabric + Forge) |
| [Galacticube-Labs/docs](https://github.com/Galacticube-Labs/docs) | This documentation site |

## Language

**Public materials are English-only** (docs site, Modrinth blurbs, public READMEs). In-game `ru_ru.json` (and other locales) remains fine for players.

## Docs workflow

```bash
pip install -r requirements.txt
mkdocs serve
```

Open http://127.0.0.1:8000/ — edit Markdown under `docs/`, PR to `main`.

GitHub Actions builds MkDocs Material and deploys to Pages.

## Visual style for this site

Match **in-mod** UI energy (dark space HUD / galactic map cyan `#00AAFF`), not the outdated brand book under `docs/brandbook/`.

## Mod code

- Fabric: `./gradlew.bat build` at repo root
- Forge: `./gradlew.bat build` in `forge/`
- Do not commit secrets or launcher profiles

## Textures

- **Blocks** — hand-grid house style (`texture_drafts/mars`, `moon`, …)
- **Map icons** — opaque 16×16 `v3d_bevel` cubes (except Earth Orbit)
