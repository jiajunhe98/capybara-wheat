# 🌾 Capybara & Wheat · 水豚与小麦值

A tiny browser game. Steer a cartoon capybara, collect **Wheat Points (小麦值)**, and once you
have banked enough you can take your **cat girlfriend** on holiday and pick a country.

**▶ Play: https://jiajunhe98.github.io/capybara-wheat/**

## Features

- **One single HTML file.** No build step, no dependencies, no external assets, no tracking.
  Everything — capybara, cat, wheat, and all six destination scenes — is drawn at runtime
  with the Canvas 2D API, and the sound effects are synthesised with the Web Audio API.
- **Bilingual.** English / 中文, auto-detected from your browser and switchable live at any
  time with the `EN` / `中文` button.
- **Works offline.** Save the file and double-click it.
- **Desktop and mobile.** Keyboard controls plus on-screen buttons on touch devices.

## How to play

| Control | Action |
| --- | --- |
| `←` `→` or `A` `D` | Move |
| `Space` or `↑` | Jump |
| On-screen buttons | Mobile |

Each run lasts 60 seconds.

| Item | Effect |
| --- | --- |
| 🌾 Wheat | +3 |
| ✨ Golden ear | +10 |
| 🌶️ Chilli | −5 and resets your combo |
| 🍊 Yuzu | +5 seconds |

Catching items back to back builds a combo multiplier up to **×5**.

## The holiday

Wheat Points bank across runs and are saved in `localStorage`. At **100** points the travel
agency unlocks, then each destination costs points — so you replay to afford the further ones.

| Destination | Cost |
| --- | --- |
| 🇯🇵 Japan · 日本 | 100 |
| 🇪🇬 Egypt · 埃及 | 130 |
| 🇮🇹 Italy · 意大利 | 150 |
| 🇳🇿 New Zealand · 新西兰 | 180 |
| 🇮🇸 Iceland · 冰岛 | 200 |
| 🇧🇷 Brazil · 巴西 | 250 |

Brazil is the capybara's homeland, so it is the most expensive trip. Visited countries get a 🎫 stamp.

## Running locally

Just open `index.html` in any modern browser. There is nothing to install.

## Licence

MIT
