# Simulacron

Published at **https://www.philosophyofintelligence.life/Simulacron/**.

This repository currently contains only a locked **Coming Soon** holding page. Gameplay has not been implemented.

## Publishing

Edit the static site in this repository on `main`. The `Publish Simulacron` workflow validates the entry page and advances `web-release` without force-pushing. The Philosophy-of-intelligence website mounts that release as the `Simulacron` submodule. Its existing `Update site modules` workflow picks up new releases on its scheduled runs (currently every 15 minutes, subject to GitHub Actions scheduling delays), and publishes the website through GitHub Pages.

The exact public path is case-sensitive: `/Simulacron/`.

## Games catalogue

The locked card is first in the website's `/games/` roster. Its cover image belongs exclusively to that card and is maintained in `Philosophy-of-intelligence/games/simulacron-cover.webp`; it is not used by this holding page. The card has no launch link while the game is Coming Soon.
