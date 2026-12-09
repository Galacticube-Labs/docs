# Вклад в проект

## Репозитории

| Репозиторий | Назначение |
|-------------|------------|
| [Galacticube-Labs/Galacticube](https://github.com/Galacticube-Labs/Galacticube) | Код мода (Fabric + Forge) |
| [Galacticube-Labs/docs](https://github.com/Galacticube-Labs/docs) | Эта документация |

## Документация

1. Форкните / клонируйте `docs`.
2. Установите зависимости:

    ```bash
    pip install -r requirements.txt
    ```

3. Локальный предпросмотр:

    ```bash
    mkdocs serve
    ```

    Откройте http://127.0.0.1:8000/

4. Правьте Markdown в `docs/`, отправьте PR в `main`.

Сайт собирается GitHub Actions и публикуется на GitHub Pages.

## Код мода

- Сборка Fabric: `./gradlew.bat build` в корне.
- Сборка Forge: `./gradlew.bat build` в `forge/`.
- Не коммитьте секреты и локальные профили лаунчера.

## Стиль текстур

- **Блоки** — hand-grid house style (`texture_drafts/mars`, `moon`, …).
- **Иконки карты** — opaque 16×16 `v3d_bevel` кубы (кроме Earth Orbit).

Подробности — в `.cursor/rules` репозитория мода.
