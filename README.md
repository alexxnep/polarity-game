# Polarity

**A single-player geopolitical sandbox and grand-strategy political simulation in which you govern a state.** The game spans 1 January 1999 to 2040.

**[▶ Play in your browser](https://alexxnep.github.io/polarity-game/)** · [Wiki](https://github.com/alexxnep/polarity-game/wiki) · [Discussions](https://github.com/alexxnep/polarity-game/discussions) · [Report an issue](https://github.com/alexxnep/polarity-game/issues/new/choose)

![Polarity — title screen](assets/screenshots/01-splash-en.png)

## About the game (version 1.2)

> **Protect your API keys:** API keys are included in exported save files in the current build. Remove any key before sharing a save, and never post one in an issue, discussion, or screenshot. See [SECURITY.md](SECURITY.md).

You play as the collective leadership of a state. Orders, diplomatic notes, statements, and instructions to ambassadors are written in free text. The chancellery shows how it interpreted them; the turn then resolves in a world where other countries, alliances, markets, media, and your own society act in their own interests.

The simulation rests on two layers:

* **A deterministic ledger is the source of truth.** It records territories, the economy, armed forces, treaties, parliaments, influence, and legitimacy. An optional language model interprets orders and speaks for external actors, but can only propose changes; the game engine checks them against time, resources, administrative capacity, and institutional rules.
* **The world pushes back in four ways:** time (reforms and ratifications take several turns), administrative capacity (only a limited number of major affairs can be handled at once), uncertainty (wars, votes, and elections have probabilistic outcomes), and incomplete information (reports may be delayed, distorted, or false).

Key features include:

* **Countries and powers:** 7 great powers and 13 regional powers, each with its own course and goals, plus the option to play as any other country.
* **A stylized atlas:** 1,351 regions and map layers for diplomatic relations, influence, alliances, trade, resources, peoples and migration, religion, military activity, and areas of tension.
* **Domestic and foreign policy:** parliaments, laws, budgets, security measures, national movements, defence, war, and nuclear policy.
* **International institutions:** the UN General Assembly and Security Council, the Council of the EU, the North Atlantic Council, the CIS and SCO councils, international norms and conventions, and custom treaties and alliances.
* **A technological frontier:** the development of capabilities and their constraints through 2040.
* **An academic perspective:** explore a campaign through political science, international relations, sociology, and related fields, including regime types, the effective number of parties, polarity, and a reader of concepts, schools, and cases.
* **A campaign finale:** in 2040, the “judgment of history” concludes the campaign, after which you can remain in the same world and continue playing.

## How to play

[**Play online in your browser.**](https://alexxnep.github.io/polarity-game/)

**Play offline.** Download the version 1.2 standalone [`index.html` file from the latest release](https://github.com/alexxnep/polarity-game/releases/latest/download/index.html), or [download it from the repository](https://raw.githubusercontent.com/alexxnep/polarity-game/main/index.html), and open it locally. The file includes the game data, map, libraries, and fonts. Network requests are limited when opened locally, so external language models cannot be connected in this mode.

## Project status

The current build is **version 1.2** (December 2026). A campaign can be played through 2040, although some elements are still rough. Known issues and planned work are tracked in [Issues](https://github.com/alexxnep/polarity-game/issues). See the [changelog](CHANGELOG.md) for the current build notes. The file checksum is recorded in [SHA256SUMS.txt](SHA256SUMS.txt).

## Project aims

Polarity is designed as a space in which political and international theory can be tried out, not merely read: the same crisis can be examined through different analytical frameworks.

The current version is a playable foundation, not a finished academic platform. Further development aims to deepen the simulation, expand its theoretical framework, connect game mechanics more closely to social-science concepts, and make its assumptions more transparent.

The simulation is a constructed system, not a forecast or a decision-making tool. Its parameters and scenario framing are intentional design choices; values marked as estimates are open to correction. See the Wiki page on [historical data and accuracy](https://github.com/alexxnep/polarity-game/wiki/Historical-Data-and-Accuracy).

## Screenshots

| | |
|---|---|
| ![Choosing a power](assets/screenshots/02-powers-en.png) | ![Course and goals](assets/screenshots/03-course-en.png) |
| Choosing a power | Course and goals |
| ![Domestic policy and a country dossier](assets/screenshots/04-politics-dossier-en.png) | ![Religions map mode](assets/screenshots/05-religions-en.png) |
| Domestic policy and a dossier | Religions map mode |
| ![North Atlantic Council](assets/screenshots/06-nato-council-en.png) | ![Analytical game reader](assets/screenshots/07-analytic-reader-en.png) |
| North Atlantic Council | Analytical game reader |

## Feedback, contributions, and rights

* **Bugs, inaccurate data, and localization issues:** [open an issue](https://github.com/alexxnep/polarity-game/issues/new/choose).
* **Ideas, questions, play reports, and discussions of theory:** join [Discussions](https://github.com/alexxnep/polarity-game/discussions).
* **Security vulnerabilities:** report them privately as described in [SECURITY.md](SECURITY.md).

Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the [Code of Conduct](CODE_OF_CONDUCT.md). Polarity's original materials are not distributed under an open-source licence. Personal play is permitted; other uses require prior permission. See [RIGHTS.md](RIGHTS.md). Third-party components remain subject to their own terms; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
