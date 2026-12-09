# Addon API overview

Galacticube exposes the **`galacticube:addon`** entrypoint so other mods can add systems, planets, and arrival logic.

## Capabilities

- Register **solar systems** and galaxy objects
- Register **destinations** (dimension + gravity + environment)
- Callbacks: arrive, planet tick, galaxy init
- Show up on the **galactic map** (icon + lang keys)

## Minimal `fabric.mod.json`

```json
{
  "entrypoints": {
    "galacticube:addon": ["your.package.YourAddon"]
  },
  "depends": {
    "galacticube": "*"
  }
}
```

Implement `GalacticubeAddon.onInitialize(GalacticubeApi api)` — runs **before** registries freeze.

## Datapack

Each destination world needs:

- `data/<ns>/dimension/<path>.json`
- `data/<ns>/dimension_type/<path>.json`

If the world fails to load, Galacticube logs an error at server start.

## Shipping jars

Publish the **remapped** jar from `build/libs/` (intermediary), not `build/devlibs/`.

Full reference: [API reference](api.md).
