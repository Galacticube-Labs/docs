# Addon Quickstart

Galacticube exposes the **`galacticube:addon`** entrypoint so third-party mods can register new star systems, planets, moons, environmental hazards, and flight callbacks.

## 1. Declare the Entrypoint

In your mod's `fabric.mod.json`:

```json
{
  "entrypoints": {
    "galacticube:addon": ["com.example.myaddon.MyGalacticubeAddon"]
  },
  "depends": {
    "galacticube": "*"
  }
}
```

## 2. Implement `GalacticubeAddon`

`onInitialize(GalacticubeApi api)` runs **before** Minecraft registries freeze:

```java
package com.example.myaddon;

import ru.galacticube.api.*;

public class MyGalacticubeAddon implements GalacticubeAddon {
    @Override
    public void onInitialize(GalacticubeApi api) {
        // Register systems, galaxy objects, destinations, and callbacks here
    }
}
```

## 3. Provide Dimension Datapacks

For every custom destination world, include standard Minecraft dimension definitions:

- `data/<namespace>/dimension/<path>.json`
- `data/<namespace>/dimension_type/<path>.json`

If a registered destination's world fails to load, Galacticube logs a clear error on server startup.

## 4. Ship Remapped Jars

Always publish the **intermediary-remapped** jar from `build/libs/*.jar` — **never** `build/devlibs/`.

Next: [Addon API Reference](addon-api.md).
