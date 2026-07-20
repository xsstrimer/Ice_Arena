# Ice Arena

A single-page HTML5 air hockey arcade built for Yandex Games, powered by the Yandex Games SDK.

## Gameplay

Face off against an AI opponent on a top-down ice rink. Move your paddle, hit the puck past the bot's goal, and win the match within a 90-second timer.

- **Movement**: WASD or arrow keys
- **Hit**: Space or left mouse button (tap on touch devices)
- **Pause**: P or Esc

## Features

- Three difficulty levels (easy, medium, hard), each with its own AI behavior
- Coins earned through play, spendable in an in-game shop for cosmetic unlocks
- Full mouse, keyboard, and touch support
- Localized into 15+ languages, including English, Russian, Turkish, German, French, Ukrainian, Kazakh, Georgian, Armenian, and more
- Built entirely in a single `index.html` file, no external assets or build step required

## Tech

Vanilla JavaScript and Canvas 2D for rendering and physics, with the Yandex Games SDK v2 integrated for platform features (leaderboards, ads, etc. as supported by the SDK).

## Running locally

Since the game relies on the Yandex Games SDK, it's meant to run inside the Yandex Games platform. For local testing outside that environment, some SDK-dependent features may not initialize.
