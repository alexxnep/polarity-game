# Security Policy

## Supported versions

Only the latest published build receives security fixes. Older builds remain available in the release history as-is.

## Reporting a vulnerability

Please **do not open a public issue** for a vulnerability. Use GitHub's private reporting: **Security → Report a vulnerability** in this repository, or use the [private vulnerability report form](https://github.com/alexxnep/polarity-game/security/advisories/new).

Include the build version, browser, and steps to reproduce. Never include a working API key; revoke any key that may have been exposed.

Gameplay bugs, balance concerns, historical inaccuracies, and crashes without a security impact belong in [Issues](https://github.com/alexxnep/polarity-game/issues/new/choose).

## Security notes for players

- Use a separate API key for the game and set a spending limit with the provider.
- Do not load save files from people you do not trust.
- Version 1.2 save files include model settings, including the API key. Clear the key and save again before sharing a save file.
- On a shared computer, clear the key in **Settings → Model** when you finish.
- Check downloaded builds against [`SHA256SUMS.txt`](SHA256SUMS.txt).
