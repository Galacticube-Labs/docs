# Addon API — обзор

Galacticube предоставляет entrypoint **`galacticube:addon`**, чтобы сторонние моды добавляли системы, планеты и реакции на прибытие.

## Возможности

- Регистрация **солнечных систем** и объектов галактики
- Регистрация **назначений** (измерение + гравитация + среда)
- Колбэки: прибытие, тик на планете, инициализация галактики
- Отображение на **галактической карте** (иконка + lang-ключи)

## Минимальный `fabric.mod.json`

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

Класс аддона реализует `GalacticubeAddon.onInitialize(GalacticubeApi api)` и вызывается **до** заморозки реестров.

## Datapack

Для каждого мира назначения нужны:

- `data/<ns>/dimension/<path>.json`
- `data/<ns>/dimension_type/<path>.json`

Если измерение не загрузилось, Galacticube пишет ошибку в лог при старте сервера.

## Сборка

Публикуйте **remap**-jar из `build/libs/` (intermediary), не `build/devlibs/`.

Полный справочник: [API](api.md).
