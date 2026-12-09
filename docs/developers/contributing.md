# Building & Contributing

## Repositories

| Repository | Purpose |
|------------|---------|
| [Galacticube-Labs/Galacticube](https://github.com/Galacticube-Labs/Galacticube) | Mod source code (Fabric + Forge 1.20.1) |
| [Galacticube-Labs/docs](https://github.com/Galacticube-Labs/docs) | This documentation site (GitHub Pages) |

## Dual-Loader Architecture (Fabric + Forge)

Galacticube ships both **Fabric** and **Forge** 1.20.1 builds from a single repository:

- Shared gameplay, UI, assets, and data live under `src/`.
- `forge/build.gradle` syncs shared resources and adapts common Java sources automatically, with loader-specific adapters under `forge/src/`.

### Building Locally

```bash
# Fabric (repo root)
./gradlew build

# Forge
cd forge && ./gradlew build
```

## Art & Texture Rules

- **Block textures** — 16×16 opaque hand-authored pixel grids with hue-shifted palettes (cooler shadows, warmer highlights). No procedural noise/blur fills.
- **Galactic Map GUI icons** — opaque 16×16 `v3d_bevel` cubes (no circular sphere cutouts, except Earth Orbit's rotated station).

## Contributing to This Wiki

All public documentation is **English-only**.

```bash
pip install -r requirements.txt
mkdocs serve
```

Preview locally at `http://127.0.0.1:8000/`, then open a PR against `main` in `Galacticube-Labs/docs`.
