# Polarity

**A single-player geopolitical sandbox where you govern a state in words, and the world answers back.**
January 1, 1999 → 2040. Browser-based, English and Russian.

**[▶ Play in the browser](https://alexxnep.github.io/polarity-game/)** · [Wiki](https://github.com/alexxnep/polarity-game/wiki) · [Discussions](https://github.com/alexxnep/polarity-game/discussions) · [Report a bug](https://github.com/alexxnep/polarity-game/issues/new/choose)

![Polarity — title screen](assets/screenshots/01-splash-en.png)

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

**Offline.** Download the standalone [`index.html` from the latest release](https://github.com/alexxnep/polarity-game/releases/latest/download/index.html), or [from the repository](https://raw.githubusercontent.com/alexxnep/polarity-game/main/index.html), and open it locally. The file bundles the data, map, libraries and fonts. Network requests are limited when it is opened locally, so you cannot connect an external language model in this mode.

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
| ![Choosing a power](assets/screenshots/02-powers-en.png) | ![Course and goals](assets/screenshots/03-course-en.png) |
| Choosing a power | Course and goals |
| ![Domestic policy and a country dossier](assets/screenshots/04-politics-dossier-en.png) | ![Religions map mode](assets/screenshots/05-religions-en.png) |
| Domestic policy and a dossier | Religions map mode |
| ![North Atlantic Council](assets/screenshots/06-nato-council-en.png) | ![Analytical game reader](assets/screenshots/07-analytic-reader-en.png) |
| North Atlantic Council | Analytical game: the reader |

## Feedback

- **Bugs, data errors, translation issues** → [Issues](https://github.com/alexxnep/polarity-game/issues/new/choose) (forms guide you through what to include).
- **Ideas, questions, after-action reports, theory talk** → [Discussions](https://github.com/alexxnep/polarity-game/discussions).
- **Security problems** → privately, as described in [SECURITY.md](SECURITY.md).

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before posting. Do not attach API keys, personal data or save files with personal notes.

## Rights

Original materials of Polarity are not open source; personal play is permitted, other uses need permission — see [RIGHTS.md](RIGHTS.md). Third-party components keep their own licences: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
