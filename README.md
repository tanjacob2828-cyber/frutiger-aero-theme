# Frutiger Aero — Discord theme

A Frutiger Aero / Windows Vista–era theme for Discord: a photoreal daylight vista
painted entirely in CSS gradients (sky, cumulus banks, cirrus, low sun bloom, haze-softened
hill ranges, a luminous lime meadow), sitting behind deep-frosted glass panes, glossy aqua
pills, Vista-style buttons and a custom aqua scrollbar.

![preview](preview.png)

## Features

- **Pure CSS backdrop** — no external images, fonts, or scripts. Every layer is a `radial-gradient` / `linear-gradient` tile.
- **Photoreal sky** — 184 gradient layers on `#app-mount`: bubbles, cumulus clusters, cirrus streaks, low sun bloom, low stratus wisps, azure-to-pale horizon gradient.
- **Landscape** — 93 layers on `#app-mount::before`: 13 hazy hill ellipses, horizon haze + glow, pushed-out-of-focus sunlit grass, sparse perspective blade texture, 30-bump irregular field crest, feathered meadow base (no hard horizon line).
- **Glass UI** — deep-frosted glass panes for chat, channel list, server rail and member list; glossy aqua selected-channel pill; Aero buttons; pale-green mention highlight; slim aqua scrollbar; legible headers and readable offline members.
- **Horizon at 57%** of the viewport; the whole scene derives from a single `H` constant in the generator.

## Install

### Vencord
1. Download [`aero.theme.css`](aero.theme.css).
2. Drop it into `%APPDATA%\Vencord\themes\` (Windows) or `~/.config/Vencord/themes/` (Linux/macOS).
3. Open Vencord Settings → Themes → enable **Frutiger Aero**.

### BetterDiscord
1. Download [`aero.theme.css`](aero.theme.css).
2. Drop it into `%APPDATA%\BetterDiscord\themes\` (Windows) or `~/Library/Application Support/BetterDiscord/themes/` (macOS).
3. Open BetterDiscord Settings → Themes → enable **Frutiger Aero**.

The file carries the standard metadata header (`@name`, `@author`, `@version`, `@description`), so it loads in either client mod.

## Preview

Open [`preview.html`](preview.html) in a browser for a mock Discord window (no client required) that uses the real stylesheet.

## Customising

- The theme exposes its palette through CSS custom properties on `:root` (`--aero-blue`, `--aero-cyan`, `--aero-deep`, `--aero-glass-chat`, `--aero-glass-panel`, `--aero-glass-rail`, `--aero-glass-float`, …). Recolor from that block.
- Layout is tuned for 16:9 viewports; the vista uses viewport-percentage coordinates and `background-attachment: fixed`.

## Version

`2.7.4` — horizon at 57%, soft feathered seam, lime meadow (`#cff26e → #276f26`), 13 hill ridges, no trees.

## License

MIT — see [LICENSE](LICENSE). Do whatever you like with it.
