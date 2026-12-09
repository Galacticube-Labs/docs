# Addon API reference

Valid for the **2.1.x** line. Upstream notes also live in the mod repo as `docs/ADDON_API.md`.

## Entrypoint

```json
"entrypoints": {
  "galacticube:addon": ["your.package.YourAddon"]
},
"depends": {
  "galacticube": "*"
}
```

`GalacticubeAddon.onInitialize(GalacticubeApi api)` runs **before** registry freeze.

## System + planet

```java
var sys = new SolarSystem(id("mysys"), StarType.G, 0xFFFFD700, 1f, 1f)
    .withSortOrder(50)
    .withCompanion(null) // or sibling system id for binaries
    .withDisplayKeys(
        "gui.mymod.system.mysys",
        "gui.mymod.system.mysys_short",
        "gui.mymod.system.mysys_header");
api.galaxy().registerSystem(sys);

api.galaxy().registerObject(new GalaxyObject(
    id("myplanet"), sys.id(), GalaxyObjectType.PLANET,
    "gui.mymod.destination.myplanet",
    "mymod:textures/gui/planet.png",
    1, 18f, true, null));

api.destinations().register(Destination.of(id("myplanet"), MY_WORLD, 4, true)
    .withGravity(0.9)
    .withLanding(0, 80, 0)
    .withEnvironment(PlanetEnvironment.none()
        .withMildNightCold(true)));
```

## Lang defaults

If display keys are omitted:

- `gui.galacticube.system.<path>`
- `gui.galacticube.system.<path>_short`
- `gui.galacticube.system.<path>_header`

## Events

| Callback | When |
|----------|------|
| `PlanetArriveCallback` | After rocket arrival |
| `PlanetTickCallback` | Each tick in a registered world |
| `GalaxyInitCallback` | Galaxy init |
| `SystemRegisterCallback` | System registered |
| `PlanetRegisterCallback` | Planet/object registered |

## Map icons

Prefer **opaque 16×16 `v3d_bevel` cubes**. Earth Orbit-style silhouettes are special-cased.

## World datapack

Required:

- `data/<ns>/dimension/<path>.json`
- `data/<ns>/dimension_type/<path>.json`

## Publish

Ship `build/libs/*.jar` (intermediary remap), **not** `build/devlibs/`.
