# Jozi City Nights

Johannesburg twilight, midnight neon, and crisp Highveld morning — Jozi City Nights theme suite for Herdr. Source palette: [github.com/kmf/jozi-city-nights](https://github.com/kmf/jozi-city-nights).

This file is the brief for installing the Jozi City Nights themes into Herdr. It installs theme files only — no mods, keybindings, or layout overrides.

## What you get

- **`jozi-city-nights`** *(Dark)* — `#1b1e2e` buffer, `#1f2335` chrome, `#f935b1` accent. Deep twilight indigo with electric pink, gold, and neon green accents.
- **`jozi-midnight`** *(Dark)* — `#101014` buffer, `#14141b` chrome, `#f92aad` accent. Near-black midnight canvas with high-contrast neon accents.
- **`jozi-morning`** *(Light)* — `#d5d6db` buffer, `#c8c9d1` chrome, `#a0135b` accent. Cool Highveld morning light with deepened magenta, forest green, and navy ink.

- Full 16-color ANSI terminal palettes and all 24 Herdr semantic UI tokens (`canvas`, `chrome`, `surface`, `raised`, `border`, `accent`, etc.) on Herdr's default layout.
- Agent status colors:
  - `jozi-city-nights` (Dark): `#e0b401` working, `#f935b1` blocked, `#54e484` done, `#868eb7` idle.
  - `jozi-midnight` (Dark): `#e0b401` working, `#f92aad` blocked, `#54e484` done, `#868eb7` idle.
  - `jozi-morning` (Light): `#6a4f00` working, `#a0135b` blocked, `#156031` done, `#3f4d7d` idle.

## Built from

- **Themes (`themes/`)**:
- `themes/jozi-city-nights.json` (Dark)
- `themes/jozi-midnight.json` (Dark)
- `themes/jozi-morning.json` (Light)

## How to install

1. Copy all theme files into `~/.config/herdr-app/themes/`:
   ```sh
   mkdir -p ~/.config/herdr-app/themes
   cp themes/*.json ~/.config/herdr-app/themes/
   ```
2. Switch to a variant via Settings or:
   ```sh
   herdr-app do app.theme --name jozi-city-nights
herdr-app do app.theme --name jozi-midnight
herdr-app do app.theme --name jozi-morning
   ```

## Watch out

- **No `layouts/` or `mods/` folder:** Do not create or edit files in `layouts/` (which causes Herdr to generate `-edited` layouts). New `themes/*.json` files appear in Settings automatically.
- All color values are strict 6-digit `#rrggbb` hex strings per Herdr's theme schema.
- Terminal black (`ansi[0]`) is kept distinct from `background` on dark variants so black terminal text remains legible.

## Done when

1. Every file in `themes/*.json` is copied to `~/.config/herdr-app/themes/`.
2. Each variant switches cleanly via `herdr-app do app.theme --name <variant>` with zero errors.
3. No files are created in `~/.config/herdr-app/layouts/` or `~/.config/herdr-app/mods/`.
