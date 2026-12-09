# Galacticube Docs

Документация мода [Galacticube 2](https://github.com/Galacticube-Labs/Galacticube) для GitHub Pages.

**Сайт:** https://galacticube-labs.github.io/docs/

## Локальный запуск

```bash
pip install -r requirements.txt
mkdocs serve
```

Сборка статики:

```bash
mkdocs build
```

Артефакт появится в `site/`.

## Деплой

При пуше в `main` workflow `.github/workflows/deploy.yml` собирает MkDocs Material и публикует на **GitHub Pages**.

В настройках репозитория: **Settings → Pages → Source = GitHub Actions**.

## Стек

- [MkDocs](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
