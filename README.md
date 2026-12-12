# herdr-app-jozi-city-nights

Johannesburg twilight, midnight neon, and crisp Highveld morning — Jozi City Nights theme suite for Herdr. Ported from [kmf/jozi-city-nights](https://github.com/kmf/jozi-city-nights) for [Herdr](https://herdr.dev).

## Variants

- **`jozi-city-nights`** *(Dark)* — `#1b1e2e` buffer, `#1f2335` chrome, `#f935b1` accent. Deep twilight indigo with electric pink, gold, and neon green accents.
- **`jozi-midnight`** *(Dark)* — `#101014` buffer, `#14141b` chrome, `#f92aad` accent. Near-black midnight canvas with high-contrast neon accents.
- **`jozi-morning`** *(Light)* — `#d5d6db` buffer, `#c8c9d1` chrome, `#a0135b` accent. Cool Highveld morning light with deepened magenta, forest green, and navy ink.

## Installation

### Via Herdr Agent

In any Herdr terminal, prompt your agent:

```text
Add the Herdr themes from github.com/kmf/herdr-app-jozi-city-nights
```

The agent will read `RECIPE.md` and copy `themes/*.json` into `~/.config/herdr-app/themes/`.

### Manual Installation

```sh
git clone https://github.com/kmf/herdr-app-jozi-city-nights.git
cp herdr-app-jozi-city-nights/themes/*.json ~/.config/herdr-app/themes/
```

Herdr automatically discovers new files in `~/.config/herdr-app/themes/`.

## Usage

Pick a variant in Herdr **Settings → Appearance**, switch live from the CLI:

```sh
herdr-app do app.theme --name jozi-city-nights
herdr-app do app.theme --name jozi-midnight
herdr-app do app.theme --name jozi-morning
```

Or pair light and dark modes in `~/.config/herdr-app/settings.json`:

```json
{
  "theme": {
    "light": "jozi-morning",
    "dark": "jozi-city-nights"
  }
}
```

## License

MIT — see [LICENSE](LICENSE).
