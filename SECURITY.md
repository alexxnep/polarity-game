# Security Policy · Политика безопасности

## Supported versions

Only the latest published build (currently **1.2**) receives fixes. Older builds stay in the release history as they are.

## What counts as a security issue

Polarity is a static, single-file browser game. It has no server and no accounts. The realistic risks are on the player's side:

- **API keys.** A key entered in *Settings → Model* is stored in the browser's local storage and sent only to the endpoint you configured. Report anything that could leak it elsewhere: to another host, into a save file, into logs or the page title.
- **Model output.** Text returned by a language model is untrusted input. Report any case where it can execute script, inject markup or change the game state outside the engine's checks.
- **Save files.** Imported save files are untrusted input. Report any save that can run code, break the page permanently or read data it should not.
- **Unexpected network requests.** Without a connected model, the build should make no network requests at all.

Gameplay bugs, balance, historical inaccuracies and crashes without a security angle belong in [Issues](https://github.com/alexxnep/polarity-game/issues/new/choose).

## How to report

Please **do not open a public issue** for a vulnerability. Use GitHub's private reporting: **Security → Report a vulnerability** in this repository ([direct link](https://github.com/alexxnep/polarity-game/security/advisories/new)).

Include the build version, browser, steps to reproduce and, if relevant, a minimal save file or model response. Never include a working API key; revoke any key that may have been exposed.

You can expect an acknowledgement within 7 days. This is a one-person project, so a fix may take longer; you will be told what is planned and credited in the advisory unless you ask otherwise.

## Advice for players

- Use a separate API key for the game with a spending limit set at the provider.
- Do not load save files from people you do not trust.
- In build 1.2 a save file includes the model settings with the API key. Clear the key and save again before sharing a save.
- On a shared computer, clear the key in *Settings → Model* when you finish.
- Check downloads against [`SHA256SUMS.txt`](SHA256SUMS.txt).

---

## Кратко по-русски

Исправления получает только последняя сборка (сейчас 1.2). Уязвимость — это всё, что может увести API-ключ куда-либо кроме выбранного провайдера, выполнить код через ответ модели или файл сохранения, или заставить сборку без подключённой модели обращаться в сеть.

Не открывайте публичный Issue: сообщите приватно через **Security → Report a vulnerability** ([прямая ссылка](https://github.com/alexxnep/polarity-game/security/advisories/new)). Укажите версию, браузер и шаги воспроизведения; рабочий ключ не прикладывайте, а возможно раскрытый — отзовите. Ответ — в течение 7 дней.

Игрокам: заведите для игры отдельный ключ с лимитом расходов, не загружайте чужие сохранения, перед тем как делиться файлом сохранения, очистите ключ в настройках и сохраните заново (в 1.2 ключ попадает в сохранение), на общем компьютере очищайте ключ после игры, сверяйте скачанный файл с `SHA256SUMS.txt`.
