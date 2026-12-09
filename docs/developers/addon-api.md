# Addon API Reference

Valid for the **2.1.x** series.

## Registering a Star System & Planet

```java
var sys = new SolarSystem(id("mysys"), StarType.G, 0xFFFFD700, 1f, 1f)
    .withSortOrder(50)
    .withCompanion(null) // or sibling system Identifier for binary stars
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
    .withLanding(0, 80, 0)           // optional fixed landing pad
    .withEnvironment(PlanetEnvironment.none()
        .withMildNightCold(true)));  // optional hazards
```

## Default Localization Keys

If `.withDisplayKeys(...)` is omitted, Galacticube resolves:

- `gui.galacticube.system.<path>`
- `gui.galacticube.system.<path>_short`
- `gui.galacticube.system.<path>_header`

## Event Callbacks

| Callback | Fired When |
|----------|------------|
| `PlanetArriveCallback` | After a player arrives at a destination by rocket |
| `PlanetTickCallback` | Every server tick while a player is in a registered destination |
| `GalaxyInitCallback` | During galaxy registry initialization |
| `SystemRegisterCallback` | When a `SolarSystem` is registered |
| `PlanetRegisterCallback` | When a `GalaxyObject` is registered |

## Map Icon Guidelines

Destination icons on the Galactic Map should be **opaque 16×16 cubes** (`alpha = 255` on every pixel) using a subtle 1px top-left/bottom-right bevel (`v3d_bevel`) so they blend seamlessly with built-in worlds.
