# Справочник Addon API

Актуально для линейки **2.1.x**. Исходный черновик также лежит в репозитории мода: `docs/ADDON_API.md`.

## Entrypoint

```json
"entrypoints": {
  "galacticube:addon": ["your.package.YourAddon"]
},
"depends": {
  "galacticube": "*"
}
```

`GalacticubeAddon.onInitialize(GalacticubeApi api)` — **до** freeze реестров.

## Система + планета

```java
var sys = new SolarSystem(id("mysys"), StarType.G, 0xFFFFD700, 1f, 1f)
    .withSortOrder(50)
    .withCompanion(null) // или id соседней системы (двойная звезда)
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

## Lang

Если display keys не заданы, по умолчанию:

- `gui.galacticube.system.<path>`
- `gui.galacticube.system.<path>_short`
- `gui.galacticube.system.<path>_header`

## События

| Callback | Когда |
|----------|--------|
| `PlanetArriveCallback` | После прибытия ракеты |
| `PlanetTickCallback` | Каждый тик в зарегистрированном мире |
| `GalaxyInitCallback` | Инициализация галактики |
| `SystemRegisterCallback` | Регистрация системы |
| `PlanetRegisterCallback` | Регистрация планеты/объекта |

## Иконки на карте

Для GUI-назначений Galacticube ожидает **непрозрачный 16×16 куб** (стиль `v3d_bevel`), кроме особых случаев вроде орбитальной станции.

## Datapack миров

Обязательно:

- `data/<ns>/dimension/<path>.json`
- `data/<ns>/dimension_type/<path>.json`

## Публикация jar

Используйте `build/libs/*.jar` (intermediary remap), **не** `build/devlibs/`.
