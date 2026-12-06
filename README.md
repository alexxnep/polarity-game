# Polarity · Полярность

**A single-player geopolitical sandbox where you govern a state in words, and the world answers back.**
January 1, 1999 → 2040. Browser-based, English and Russian.

**[▶ Play in the browser](https://alexxnep.github.io/polarity-game/)** · [Wiki](https://github.com/alexxnep/polarity-game/wiki) · [Discussions](https://github.com/alexxnep/polarity-game/discussions) · [Report a bug](https://github.com/alexxnep/polarity-game/issues/new/choose) · [Русская версия ↓](#полярность)

![Polarity — title screen](assets/screenshots/01-splash-en.webp)

## What it is

You play a government, not a leader. Orders, diplomatic notes, public statements and instructions to ambassadors are written as text; a chancellery shows how it understood them, and the turn resolves against a world of states, alliances, markets, media and your own society, each acting on its own interests and partial knowledge.

Two layers keep the game honest. The **registry** — territory, economy, armed forces, treaties, parliaments, influence, legitimacy — is plain deterministic code, and it is the only source of truth. A **language model**, if you connect one, interprets your orders and voices other actors, but it can only *propose* changes; the engine checks them against time, resources, state capacity and the rules of each institution before anything happens. Declaring that you take France starts a campaign whose outcome is computed, not narrated.

The world resists along four axes: time (reforms and ratifications take turns), state capacity (only a few major undertakings at once), uncertainty (wars, votes and elections are probabilistic) and incomplete knowledge (reports can be late, biased or false).

- 7 great powers and 13 regional powers with their own courses and goals; any other country is playable without a course.
- A stylised atlas with 1,351 regions and modes for relations, influence, alliances, trade, resources, peoples and migration, religions, military situation and hotspots.
- Domestic politics with parliaments, laws, budget, security measures and national movements; defence, war and nuclear policy.
- The UN General Assembly and Security Council, the EU Council, the North Atlantic Council, CIS and SCO councils, norms and conventions; treaties and alliances you can draft yourself.
- A technology frontier through 2040 (milestones after 2024 are a forecast).
- **Analytical game** — the same match read through political science, IR and sociology: regime types, effective number of parties, polarity, a reader of concepts, schools and cases.
- At the 2040 horizon, *the judgement of history*; after it you can stay in the world.

## How to play

**Online.** Open the [browser version](https://alexxnep.github.io/polarity-game/). Desktop browser, 1440×900 or larger recommended.

**Offline.** Download `index.html` from the [latest release](https://github.com/alexxnep/polarity-game/releases/latest) (or from this repository) and open it from disk. The build is self-contained: data, map, libraries and fonts are inside the file, and it makes no network requests unless you connect a model.

**Language model (optional, recommended).** Without a model, the map, the sheets and the turn cycle work, and many actions launched from the sheets carry a ready interpretation. Free-text orders, the Direct line and the written voice of the world need a model. Open *Settings → Model* and enter any OpenAI-compatible endpoint, model name and key — OpenRouter, DeepSeek, OpenAI, or a local LM Studio / Ollama server. Step-by-step instructions: [Wiki → Connecting a model](https://github.com/alexxnep/polarity-game/wiki/Connecting-a-Model).

## Saves, keys and privacy

Saves and settings live in your browser's local storage. They do not sync between browsers or devices, and clearing site data deletes them — use *Saves → export to file* for anything you want to keep.

An API key you enter is stored in the same local storage and is sent only to the provider you configured, together with the game's requests; that provider's terms apply. In build 1.2 exported save files also include the key, so clear it before sharing a save. Never post keys in issues, discussions or screenshots. See [SECURITY.md](SECURITY.md).

## Status

Current build: **1.2** (December 2026). Playable from start to 2040, still rough in places; known issues and plans are tracked in [Issues](https://github.com/alexxnep/polarity-game/issues). Changes by version: [CHANGELOG.md](CHANGELOG.md). Verify a download against [SHA256SUMS.txt](SHA256SUMS.txt).

This repository publishes the playable build and documentation; source code and build tools are not included.

## About the project

Polarity is also an experiment in turning theory into something you can act within. Concepts such as orders of justification (Boltanski and Thévenot), imagined communities (Anderson), actor-networks (Latour) or the distribution of the sensible (Rancière) are used only where they change a calculation in the game — the reception of an argument, the cost of breaking a public promise, the slow drift of a national narrative. The Analytical game then lets you read the same situation through competing frameworks.

It is a designed model, not a forecast and not a decision-support tool. Parameters and scenario assumptions are part of the design, and figures marked as estimates in the game are open to correction — see [Wiki → Historical data and accuracy](https://github.com/alexxnep/polarity-game/wiki/Historical-Data-and-Accuracy).

## Screenshots

| | |
|---|---|
| ![Choosing a power](assets/screenshots/02-powers-en.webp) | ![Course and goals](assets/screenshots/03-course-en.webp) |
| Choosing a power | Course and goals |
| ![Domestic policy and a country dossier](assets/screenshots/04-politics-dossier-en.webp) | ![Religions map mode](assets/screenshots/05-religions-en.webp) |
| Domestic policy and a dossier | Religions map mode |
| ![North Atlantic Council](assets/screenshots/06-nato-council-en.webp) | ![Analytical game reader](assets/screenshots/07-analytic-reader-en.webp) |
| North Atlantic Council | Analytical game: the reader |

## Feedback

- **Bugs, data errors, translation issues** → [Issues](https://github.com/alexxnep/polarity-game/issues/new/choose) (forms guide you through what to include).
- **Ideas, questions, after-action reports, theory talk** → [Discussions](https://github.com/alexxnep/polarity-game/discussions).
- **Security problems** → privately, as described in [SECURITY.md](SECURITY.md).

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before posting. Do not attach API keys, personal data or save files with personal notes.

## Rights

Original materials of Polarity are not open source; personal play is permitted, other uses need permission — see [RIGHTS.md](RIGHTS.md). Third-party components keep their own licences: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

## Полярность

**Геополитическая песочница для одного игрока: вы управляете государством словами, мир отвечает.**
С 1 января 1999 года до 2040-го. В браузере, на русском и английском.

**[▶ Играть в браузере](https://alexxnep.github.io/polarity-game/)** · [Вики](https://github.com/alexxnep/polarity-game/wiki/Главная) · [Обсуждения](https://github.com/alexxnep/polarity-game/discussions) · [Сообщить об ошибке](https://github.com/alexxnep/polarity-game/issues/new/choose)

### Что это

Игрок управляет государством как коллективной волей руководства, а не отдельным человеком. Приказы, ноты, заявления и инструкции послам пишутся текстом; канцелярия показывает, как она их поняла, а ход разрешается в мире, где государства, союзы, рынки, медиа и собственное общество действуют из своих интересов и при неполном знании.

Игру держат два слоя. **Реестр** — территории, экономика, армии, договоры, парламенты, влияние, легитимность — это обычный детерминированный код и единственный источник истины. **Языковая модель**, если её подключить, толкует приказы и говорит за других акторов, но только предлагает изменения: движок проверяет их по времени, ресурсам, ёмкости аппарата и правилам институтов. Фраза «захватываем Францию» запускает кампанию, исход которой считается, а не сочиняется.

Мир сопротивляется по четырём осям: время (реформы и ратификации занимают ходы), ёмкость аппарата (одновременно ведётся лишь несколько крупных дел), неопределённость (войны, голосования и выборы вероятностны) и неполное знание (донесения запаздывают, искажаются, бывают ложными).

- 7 великих и 13 региональных держав со своими курсами и целями; за любую другую страну можно играть без курса.
- Стилизованный атлас: 1351 регион, режимы отношений, влияния, союзов, торговли, ресурсов, народов и миграции, религий, военной обстановки и очагов.
- Внутренняя политика: парламенты, законы, бюджет, меры безопасности, национальные движения; оборона, война, ядерная политика.
- Генассамблея и Совет Безопасности ООН, Совет ЕС, Североатлантический совет, советы СНГ и ШОС, нормы и конвенции; собственные договоры и союзы.
- Технологический фронтир до 2040 года (рубежи после 2024-го — прогноз).
- **Аналитическая игра** — та же партия, прочитанная через политологию, МО и социологию: типы режимов, эффективное число партий, полярность, хрестоматия понятий, школ и сюжетов.
- На горизонте 2040 года — «суд истории», после которого можно остаться в мире.

### Как играть

**Онлайн:** [браузерная версия](https://alexxnep.github.io/polarity-game/), лучше на компьютере с экраном от 1440×900.

**Без сети:** скачайте `index.html` из [последнего релиза](https://github.com/alexxnep/polarity-game/releases/latest) или из репозитория и откройте с диска. Данные, карта, библиотеки и шрифты внутри файла; сетевых запросов нет, пока не подключена модель.

**Языковая модель** (необязательно, но желательно). Без модели работают карта, листы и цикл хода, многие действия из листов приходят с готовым толкованием. Свободный текст приказов, прямая линия и голос мира требуют модели. *Настройки → Модель*: адрес любого OpenAI-совместимого API, имя модели и ключ — OpenRouter, DeepSeek, OpenAI или локальные LM Studio и Ollama. Подробно: [Вики → Подключение модели](https://github.com/alexxnep/polarity-game/wiki/Подключение-модели).

### Сохранения, ключи и приватность

Сохранения и настройки хранятся в локальном хранилище браузера, не синхронизируются между браузерами и устройствами и пропадают при очистке данных сайта. Важные партии выгружайте в файл через окно «Сохранения».

Введённый ключ хранится там же и передаётся только выбранному провайдеру вместе с запросами игры; действуют условия этого провайдера. В сборке 1.2 ключ попадает и в выгруженный файл сохранения — очистите его перед тем, как делиться сохранением. Не публикуйте ключи в Issues, обсуждениях и на скриншотах. Подробнее — [SECURITY.md](SECURITY.md).

### Состояние

Текущая сборка — **1.2** (декабрь 2026). Партия проходится до 2040 года, местами сборка ещё сырая; известные проблемы и планы — в [Issues](https://github.com/alexxnep/polarity-game/issues), изменения по версиям — в [CHANGELOG.md](CHANGELOG.md), контрольная сумма — в [SHA256SUMS.txt](SHA256SUMS.txt). В репозитории публикуются сборка и документация, исходный код и инструменты сборки не входят.

### О замысле

«Полярность» — ещё и попытка перевести теорию в среду, внутри которой можно действовать. Режимы обоснования Болтански и Тевено, воображаемые сообщества Андерсона, акторы-сети Латура, раздел чувственного Рансьера включены в игру только там, где меняют расчёт: приём довода, цену нарушенного публичного обещания, медленный дрейф национального нарратива. Аналитическая игра позволяет прочитать одну и ту же ситуацию через конкурирующие рамки.

Это сконструированная модель, а не прогноз и не инструмент принятия решений. Параметры и сценарные допущения — часть замысла; цифры, помеченные в игре как оценки, открыты для уточнения — см. [Вики → Исторические данные и точность](https://github.com/alexxnep/polarity-game/wiki/Исторические-данные-и-точность).

### Обратная связь

Ошибки, неточности данных и перевода — в [Issues](https://github.com/alexxnep/polarity-game/issues/new/choose); идеи, вопросы, отчёты о партиях и разговоры о теории — в [Discussions](https://github.com/alexxnep/polarity-game/discussions); уязвимости — приватно, по [SECURITY.md](SECURITY.md). Перед публикацией загляните в [CONTRIBUTING.md](CONTRIBUTING.md).

### Права

Оригинальные материалы «Полярности» не распространяются по открытой лицензии: личная игра разрешена, остальное — по согласованию, см. [RIGHTS.md](RIGHTS.md). Сторонние компоненты — на своих условиях: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
