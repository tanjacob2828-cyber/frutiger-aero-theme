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
- **Two variants in one download** — `aero.theme.css` (frosted glass) and `aero-clear.theme.css` (**Clear**: all 14 `backdrop-filter`s set to `none`, `--aero-blur: 0px`, AND its own sharp-focus vista — no bokeh blobs, no out-of-focus foreground, no haze washes, no `filter: blur()` on `#app-mount::before`, hard-edged hill ridges / field crest / meadow seam, and crisp repeating-gradient blade rows in the foreground, so the background genuinely reads in focus).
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
Both files carry the standard metadata header (`@name`, `@author`, `@version`, `@description`), so both show up as separate entries in the Themes list. Turn one off and the other on — no editing needed. The Clear file also overrides `#app-mount::before` with its sharp-focus vista, so if both are on at once, Clear's unblurred, in-focus background wins.

## Preview

Open [`preview.html`](preview.html) in a browser for a mock Discord window (no client required) that uses the real stylesheet.

## Customising

- The theme exposes its palette through CSS custom properties on `:root` (`--aero-blue`, `--aero-cyan`, `--aero-deep`, `--aero-glass-chat`, `--aero-glass-panel`, `--aero-glass-rail`, `--aero-glass-float`, `--aero-blur`, …). Recolor from that block.
- `--aero-blur` sets the pane blur radius; set it to `0px` to drop pane blur inside the frosted file. The full Clear look is more than that: `aero-clear.theme.css` also sets all `backdrop-filter`s to `none` and replaces the soft-focus landscape with a sharp one (hard ridges, crisp blades, no `filter: blur()` on `#app-mount::before`).
- Layout is tuned for 16:9 viewports; the vista uses viewport-percentage coordinates and `background-attachment: fixed`.

## Version

`2.10.0` — Clear variant now ships a **sharp-focus vista**: no bokeh highlights, no out-of-focus foreground blobs, no haze washes, no `filter: blur(0.5px)` on `#app-mount::before`; hard-edged hill ridges, field crest and meadow seam, and crisp foreground blade texture (three repeating-gradient blade sizes). Frosted `2.9.0` glass surface pass unchanged (layered specular / sheen / cyan-bloom / foot gradients, subtle white top-edge reflections, low-alpha inset cyan inner glow, softened borders). Horizon at 57%, lime meadow (`#cff26e → #276f26`), 13 hill ridges, animated rising/swaying bubbles.

## License

MIT — see [LICENSE](LICENSE). Do whatever you like with it.
