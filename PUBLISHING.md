# Publishing Guide / Как публиковать

This repository is the public source of truth for SteamOperationHub downloads,
release notes, and news. The repository front page (`README.md`) is the product
overview for end users; this file is for maintainers and agents.

Этот репозиторий — публичный источник истины для загрузок SteamOperationHub,
release notes и новостей. Главная страница (`README.md`) — продуктовый обзор для
пользователей; этот файл — для мейнтейнеров и агентов.

## Structure / Структура

- `releases/<version>.<lang>.md` contains localized release notes.
- `news/<slug>.<lang>.md` contains localized announcements and roadmaps.
- `latest-release.json` and `latest-news.json` power Telegram bot shortcuts.
- `releases/index.json` and `news/index.json` contain the complete metadata indexes.
- `templates/` contains localized starting templates for new publications.
- `README.md` is the product overview. It is overwritten by the release workflow
  (`cp README.md release-repo/README.md`) from the private source repository, so
  edit the product text there, never here.
- GitHub Discussions is the public chronological feed for news, announcements,
  maintenance notices, and roadmaps.

Every publication must include `ru`, `en`, and `uk` Markdown files with matching
shared metadata. Telegram notifications use only `telegramTitle`,
`telegramSummary`, and the link to the full Markdown publication.

## Publishing / Публикация

```bash
npm ci
npm run generate
npm test
npm run check
```

Commit the publication files and generated JSON indexes together. Telegram
release broadcasts start automatically after a successful tag-based desktop
release. A newly added news slug automatically creates one localized GitHub
Discussion, writes its URL back to the publication metadata, and broadcasts the
localized notification through `@SteamOperationHubBot`. Editing an existing
slug does not create another Discussion or broadcast.

Agents can accept natural-language publication requests such as:

```text
Опубликуй новость о новой функции...
Опубликуй анонс о предстоящем обновлении...
Опубликуй maintenance о технических работах...
Опубликуй roadmap о планах развития...
```

The agent creates the `ru/en/uk` Markdown set from `templates/news.*.md` and
updates the indexes. The workflow handles the Discussion and automatic Telegram
broadcast.
