# Установка

## Требования

- Minecraft **1.20.1**
- **Java 17+**
- Один из загрузчиков:
    - [Fabric Loader](https://fabricmc.net/) ≥ 0.15.11 + [Fabric API](https://modrinth.com/mod/fabric-api)
    - **Forge** 1.20.1 (сборка `galacticube-forge-*.jar`)

## Fabric

1. Установите Fabric Loader для 1.20.1.
2. Положите в `mods/`:
    - `fabric-api-*.jar`
    - `galacticube-fabric-<версия>.jar`
3. Запустите игру.

Скачать релиз: [Modrinth](https://modrinth.com/mod/galacticube) или [GitHub Releases](https://github.com/Galacticube-Labs/Galacticube/releases).

## Forge

1. Установите Forge 1.20.1.
2. Положите в `mods/` только `galacticube-forge-<версия>.jar` (не Fabric-jar).
3. Запустите игру.

!!! warning "Не смешивайте jar"
    Fabric- и Forge-сборки **не взаимозаменяемы**. В профиле должен лежать jar своего загрузчика.

## Выделенный сервер

На сервер ставятся те же зависимости и тот же jar, что и у клиентов.

| Загрузчик | Что ставить на сервер |
|-----------|------------------------|
| Fabric | Fabric API + `galacticube-fabric-*.jar` |
| Forge | `galacticube-forge-*.jar` |

Версия мода у всех игроков должна совпадать с сервером.

## Проверка

После входа в мир:

1. В креативе найдите блок **Орбитальная ракета Mk I**.
2. Откройте достижения — должна появиться ветка Galacticube.
3. Нажмите клавишу карты / откройте ракету — должна работать галактическая карта.

Если мод не загрузился — смотрите `logs/latest.log` на строки `galacticube`.
