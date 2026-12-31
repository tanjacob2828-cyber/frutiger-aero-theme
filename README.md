# Frutiger Aero — Discord theme

A Frutiger Aero / Windows Vista–era theme for Discord: a photoreal daylight vista
painted entirely in CSS gradients (sky, cumulus banks, cirrus, low sun bloom, haze-softened
hill ranges, a luminous lime meadow, drifting bubbles) behind deep-frosted glass panes,
glossy aqua pills, Vista-style buttons and a custom aqua scrollbar — plus a **Clear**
variant that swaps the CSS vista for a real Frutiger Aero wallpaper (sun rays, soap
bubbles, dandelion seeds, sunlit meadow) embedded straight into the stylesheet.

![preview](preview.png)

## Features

- **Frosted backdrop is pure CSS** — no external images, fonts, or scripts. Every layer is a `radial-gradient` / `linear-gradient` tile.
- **Photoreal sky** — 184 gradient layers on `#app-mount`: cumulus clusters, cirrus streaks, low sun bloom, low stratus wisps, azure-to-pale horizon gradient.
- **Animated bubbles** — `#app-mount::after` paints one seamless bubble strip (16 bubbles, `background-size: 100% 50%`, `repeat-y`) that rises one strip height per loop (`aero-bubble-rise`, 36s linear) while swaying ±12px (`aero-bubble-sway`, 11s alternate). Both animations run on the compositor.
- **Frosted landscape** — 91 layers on `#app-mount::before`: 13 hazy hill ellipses, horizon haze + glow, pushed-out-of-focus sunlit grass, 30-bump irregular field crest, feathered meadow base (no hard horizon line), bokeh highlights and soft light sweeps. No grass-stripe texture — the meadow is smooth.
- **Clear backdrop is a real photo-style wallpaper** — `aero-clear.theme.css` paints a 2560×1440 WebP of a Frutiger Aero meadow (azure sky, sun rays, glossy soap bubbles, dandelions, sunlit grass) on `#app-mount::before`, embedded as a `data:` URI (base64, line-wrapped with CSS continuations). No network request, so Discord's `img-src` CSP whitelist is satisfied with no Vencord CSP rule and no external host. The animated bubble strip still drifts over it.
- **Glass UI** — every pane (chat, channel list, server rail, member list, user panel, header bar, composer) stacks four soft surface layers over a translucent tint: a white specular that dies inside the top few pixels, a diagonal sheen from the upper-left, a cyan bloom under the top edge and a cool foot; 1px glass rim highlights plus a low-alpha inset cyan glow add depth without strong borders or layout shift. Glossy aqua selected-channel pill, Aero buttons, pale-green mention highlight, slim aqua scrollbar, legible headers and readable offline members.
- **Two variants in one download** — `aero.theme.css` (frosted glass) and `aero-clear.theme.css` (**Clear**: all 14 `backdrop-filter`s set to `none`, `--aero-blur: 0px`, and `#app-mount::before` carries the embedded wallpaper in place of the CSS vista).
- **Horizon at 57%** of the viewport for the frosted vista; the whole scene derives from a single `H` constant in the generator.

## Install

Download both theme files if you want the Clear variant too.

### Vencord
1. Download [`aero.theme.css`](aero.theme.css) (and [`aero-clear.theme.css`](aero-clear.theme.css) for the Clear variant).
2. Drop them into `%APPDATA%\Vencord\themes\` (Windows) or `~/.config/Vencord/themes/` (Linux/macOS).
3. Open Vencord Settings → Themes and flip the switch on **Frutiger Aero** — or on **Frutiger Aero (Clear)** for the unblurred photo backdrop.

### BetterDiscord
1. Download [`aero.theme.css`](aero.theme.css) (and [`aero-clear.theme.css`](aero-clear.theme.css) for Clear).
2. Drop them into `%APPDATA%\BetterDiscord\themes\` (Windows) or `~/Library/Application Support/BetterDiscord/themes/` (macOS).
3. Open BetterDiscord Settings → Themes and enable **Frutiger Aero** or **Frutiger Aero (Clear)**.

### Switching between frosted and clear
Both files carry the standard metadata header (`@name`, `@author`, `@version`, `@description`), so both show up as separate entries in the Themes list. Turn one off and the other on — no editing needed. The Clear file also overrides `#app-mount::before` with its photo backdrop, so if both are on at once, Clear's background wins.

## Preview

Open [`preview.html`](preview.html) in a browser for a mock Discord window (no client required) that uses the real stylesheet.

## Customising

- The theme exposes its palette through CSS custom properties on `:root` (`--aero-blue`, `--aero-cyan`, `--aero-deep`, `--aero-glass-chat`, `--aero-glass-panel`, `--aero-glass-rail`, `--aero-glass-float`, `--aero-blur`, …). Recolor from that block.
- `--aero-blur` sets the pane blur radius; set it to `0px` to drop pane blur inside the frosted file. The full Clear look is more than that: `aero-clear.theme.css` also sets all `backdrop-filter`s to `none` and swaps the CSS landscape for the embedded wallpaper.
- To change the Clear image, replace the base64 payload inside `background-image: url("data:image/webp;base64,…")` on `#app-mount::before` (keep the trailing `\` line continuations if you wrap it). A wide 16:9 image works best — it is drawn with `background-size: cover`.
- Frosted layout is tuned for 16:9 viewports; the vista uses viewport-percentage coordinates and `background-attachment: fixed`.

## Version

`2.11.0` — Clear variant now uses an embedded **Frutiger Aero photo-style wallpaper** (2560×1440 WebP, `data:` URI) instead of the CSS sharp-focus vista; the sharp blade-row stripes, bokeh and haze washes are gone from Clear. Frosted variant keeps the v2.9.0 glass surface and v2.8.0 vista but loses the faint grass-stripe texture tiles (93 → 91 layers) so the meadow reads smooth. Animated bubbles (v2.8.0) still drift over both.

`2.10.0` — Clear had a sharp-focus CSS vista (hard ridges, crisp blade rows). Superseded.

## Credits

- Clear wallpaper: **LightGames.org** — "Frutiger Aero wallpapers" (51 wallpapers, MIT license; https://lightgames.org/frutiger-aero-wallpapers/). Downscaled to 2560×1440 WebP and embedded in `aero-clear.theme.css`.
- Theme CSS: original work, MIT.

## License

MIT — see [LICENSE](LICENSE). Do whatever you like with it.
