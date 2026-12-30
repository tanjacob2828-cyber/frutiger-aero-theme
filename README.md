# Frutiger Aero — Discord theme

A Frutiger Aero / Windows Vista–era theme for Discord: a photoreal daylight vista
painted entirely in CSS gradients (sky, cumulus banks, cirrus, low sun bloom, haze-softened
hill ranges, a luminous lime meadow, drifting bubbles), sitting behind deep-frosted glass
panes, glossy aqua pills, Vista-style buttons and a custom aqua scrollbar.

![preview](preview.png)

## Features

- **Pure CSS backdrop** — no external images, fonts, or scripts. Every layer is a `radial-gradient` / `linear-gradient` tile.
- **Photoreal sky** — 184 gradient layers on `#app-mount`: cumulus clusters, cirrus streaks, low sun bloom, low stratus wisps, azure-to-pale horizon gradient.
- **Animated bubbles** — `#app-mount::after` paints one seamless bubble strip (16 bubbles, `background-size: 100% 50%`, `repeat-y`) that rises one strip height per loop (`aero-bubble-rise`, 36s linear) while swaying ±12px (`aero-bubble-sway`, 11s alternate). Both animations run on the compositor.
- **Landscape** — 93 layers on `#app-mount::before`: 13 hazy hill ellipses, horizon haze + glow, pushed-out-of-focus sunlit grass, sparse perspective blade texture, 30-bump irregular field crest, feathered meadow base (no hard horizon line).
- **Glass UI** — every pane (chat, channel list, server rail, member list, user panel, header bar, composer) stacks four soft surface layers over a translucent tint: a white specular that dies inside the top few pixels, a diagonal sheen from the upper-left, a cyan bloom under the top edge and a cool foot; 1px glass rim highlights plus a low-alpha inset cyan glow add depth without strong borders or layout shift. Glossy aqua selected-channel pill, Aero buttons, pale-green mention highlight, slim aqua scrollbar, legible headers and readable offline members.
- **Two variants in one download** — `aero.theme.css` (frosted glass) and `aero-clear.theme.css` (**Clear**: the same theme with all 14 `backdrop-filter`s set to `none`, so the vista shows sharp behind the glass).
- **Horizon at 57%** of the viewport; the whole scene derives from a single `H` constant in the generator.

## Install

Download both theme files if you want the Clear variant too.

### Vencord
1. Download [`aero.theme.css`](aero.theme.css) (and [`aero-clear.theme.css`](aero-clear.theme.css) for the Clear variant).
2. Drop them into `%APPDATA%\Vencord\themes\` (Windows) or `~/.config/Vencord/themes/` (Linux/macOS).
3. Open Vencord Settings → Themes and flip the switch on **Frutiger Aero** — or on **Frutiger Aero (Clear)** for the unblurred background.

### BetterDiscord
1. Download [`aero.theme.css`](aero.theme.css) (and [`aero-clear.theme.css`](aero-clear.theme.css) for Clear).
2. Drop them into `%APPDATA%\BetterDiscord\themes\` (Windows) or `~/Library/Application Support/BetterDiscord/themes/` (macOS).
3. Open BetterDiscord Settings → Themes and enable **Frutiger Aero** or **Frutiger Aero (Clear)**.

### Switching between frosted and clear
Both files carry the standard metadata header (`@name`, `@author`, `@version`, `@description`), so both show up as separate entries in the Themes list. Turn one off and the other on — no editing needed. (Running both at once just lets the Clear file override the frosted blur.)

## Preview

Open [`preview.html`](preview.html) in a browser for a mock Discord window (no client required) that uses the real stylesheet.

## Customising

- The theme exposes its palette through CSS custom properties on `:root` (`--aero-blue`, `--aero-cyan`, `--aero-deep`, `--aero-glass-chat`, `--aero-glass-panel`, `--aero-glass-rail`, `--aero-glass-float`, `--aero-blur`, …). Recolor from that block.
- `--aero-blur` sets the pane blur radius; set it to `0px` for a clear background without switching files (only the `backdrop-filter` declarations in the second half of the file need to be `none` for the full clear look — that is exactly what `aero-clear.theme.css` does).
- Layout is tuned for 16:9 viewports; the vista uses viewport-percentage coordinates and `background-attachment: fixed`.

## Version

`2.9.0` — glass surface pass: layered specular / sheen / cyan-bloom / foot gradients on every pane, subtle white top-edge reflections, low-alpha inset cyan inner glow, softened borders, readable contrast preserved; horizon at 57%, soft feathered seam, lime meadow (`#cff26e → #276f26`), 13 hill ridges, animated rising/swaying bubbles, Clear variant (all `backdrop-filter`s `none`).

## License

MIT — see [LICENSE](LICENSE). Do whatever you like with it.
