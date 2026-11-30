<div align="center">

# SOH

**Operations Hub for Steam Workflows**

[![Version](https://img.shields.io/github/v/release/AzamatMurra/steamoperationhub-releases?style=flat-square&label=version)](https://github.com/AzamatMurra/steamoperationhub-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-lightgrey?style=flat-square)](#download--скачать)
[![License](https://img.shields.io/badge/license-Proprietary-red?style=flat-square)](#plans--тарифы)

[Download](#download--скачать) · [Release notes](https://github.com/AzamatMurra/steamoperationhub-releases/releases) · [News & roadmap](https://github.com/AzamatMurra/steamoperationhub-releases/discussions) · [Plans in Telegram](https://t.me/SteamOperationHubBot?start=plans) · [Support](https://t.me/SteamOperationHubBot)

</div>

---

## Overview / Обзор

SOH is a desktop-first operations hub for managing Steam workflows at scale. It combines account management, proxy assignment, inventory views, bulk trade/sell/buy flows, Steam Guard confirmations, and Telegram-based licensing.

SOH — desktop-приложение для массовой работы со Steam-сценариями. В одном интерфейсе собраны аккаунты, прокси, инвентарь, bulk trade/sell/buy, Steam Guard подтверждения и лицензирование через Telegram.

---

## Features / Возможности

- **Accounts / Аккаунты**: import, groups, tags, archive mode, quick account actions.
- **Proxies / Прокси**: proxy assignment, availability checks, protocol detection, proxy-lane aware workflows.
- **Inventory / Инвентарь**: account inventory views, sync, value summaries, balances, and preparation for bulk flows.
- **Bulk operations / Массовые операции**: trade, sell, buy, and cancel listings with per-account progress.
- **Steam Guard**: maFile support, trade/market confirmations, and session-aware operations.
- **Licensing / Лицензии**: Free activation, subscription purchase, CryptoBot payment, and license key delivery through Telegram.

---

## Plans / Тарифы

| | **Free** | **Pro** | **Team** |
|---|:---:|:---:|:---:|
| Price / Цена | $0 | $5/mo or $40/year | $15/mo or $120/year |
| Accounts / proxies | up to 60 | up to 1000 | up to 5000 |
| Devices | 1 | 1 | up to 5 |
| Core workflows | yes | yes | yes |
| Premium features as they ship | no | yes | yes |

Purchase and activation are handled by the Telegram bot: [@SteamOperationHubBot](https://t.me/SteamOperationHubBot?start=plans).

Покупка и активация выполняются через Telegram-бота: [@SteamOperationHubBot](https://t.me/SteamOperationHubBot?start=plans).

---

## Download / Скачать

Latest builds for Windows and macOS are published here:

Актуальные сборки для Windows и macOS публикуются здесь:

[Releases](https://github.com/AzamatMurra/steamoperationhub-releases/releases/latest)

Windows builds update themselves in the app. macOS builds are ad-hoc signed (no Apple certificate, no notarization), so there is no in-app auto-update on macOS: install new versions manually from the same Releases page.

Сборки для Windows обновляются прямо в приложении. Сборки для macOS выходят с ad-hoc подписью (без сертификата Apple и без нотаризации), поэтому автообновления в приложении на macOS нет: новая версия ставится вручную с той же страницы Releases.

> **macOS first launch:** after moving the app into Applications, clear the quarantine flag in Terminal:
>
> `xattr -dr com.apple.quarantine /Applications/SteamOperationHub.app`
>
> **Первый запуск на macOS:** после переноса приложения в Applications снимите карантин в Терминале:
>
> `xattr -dr com.apple.quarantine /Applications/SteamOperationHub.app`
>
> Compatibility note: installers, application bundles, and release files may still use the internal name `SteamOperationHub`.
>
> Примечание о совместимости: установщики, пакеты приложения и файлы релизов пока могут использовать внутреннее имя `SteamOperationHub`.

---

## Getting Started / Начало работы

1. Download the latest release for your platform.
2. Install and launch SOH. On macOS, move the app to Applications and clear the quarantine flag first (see [Download](#download--скачать)).
3. Activate the Free plan through Telegram or enter a paid license key.
4. Add Steam accounts and proxies, then start working with inventory or bulk operations.

1. Скачайте последнюю сборку для своей платформы.
2. Установите и запустите SOH. На macOS сначала перенесите приложение в Applications и снимите карантин (см. [Скачать](#download--скачать)).
3. Активируйте Free-план через Telegram или введите платный лицензионный ключ.
4. Добавьте Steam-аккаунты и прокси, затем работайте с инвентарём или bulk-операциями.

---

## Support / Поддержка

Questions, bugs, and subscription issues: [@SteamOperationHubBot](https://t.me/SteamOperationHubBot).

Вопросы, баги и вопросы по подписке: [@SteamOperationHubBot](https://t.me/SteamOperationHubBot).

---

<sub>Maintainers and agents: see [PUBLISHING.md](PUBLISHING.md) for repository structure, index generation, and the publication flow.</sub>
