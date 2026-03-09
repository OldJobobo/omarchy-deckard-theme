# Omarchy Deckard Theme

Blade Runner-inspired blue/teal Retro-Futuristic theme. 

I started this theme because I wanted to try making a Blade Runner inspired setup, then kept pushing Omarchy theming—seeing how different I could make things look while leaning into retro-futurism and still keeping the UI sharp and usable for long sessions.

![Deckard preview](preview.png)

![Deckard preview 2](preview2.png)

## What’s included
- Hyprland: soft shadows, rounded corners, gap tuning (`hyprland.conf`)
- Hyprlock colors for ring/text (`hyprlock.conf`)
- Waybar/menus: Waybar, Wofi, Walker, SwayOSD, Mako styles aligned to the palette (`waybar.css`, `wofi.css`, `walker.css`, `swayosd.css`, `mako.ini`)
- Terminals: Alacritty (`alacritty.toml`), Kitty (`kitty.conf`), Ghostty (`ghostty.conf`), Warp (`warp.yaml`)
- Apps/tools: Aether/GTK overrides (`aether.override.css`), Chromium theme tint (`chromium.theme`), btop theme (`btop.theme`)
- Neovim: Aether colorscheme snippet for LazyVim (`neovim.lua`)
- Icons: pointer to Yaru-blue (`icons.theme`)
- Wallpapers: `backgrounds/0-crt-backroom.png`, `1-cyan-console.png`, `2-tyrell-hall.png`

## Quick start
Run the Omarchy installer to place everything where it belongs:

```bash
omarchy-theme-install https://github.com/OldJobobo/omarchy-deckard-theme
```

Wallpapers live in `backgrounds/`; `preview.png` and `preview2.png` show the intended look.

## Background previews

| | | |
| --- | --- | --- |
| ![](backgrounds/0-crt-backroom.png) | ![](backgrounds/1-cyan-console.png) | ![](backgrounds/2-tyrell-hall.png) |

## Notes
- Hyprland uses deep shadows and moderate gaps; adjust `gaps_out`/`gaps_in` in `hyprland.conf` if you prefer tighter layouts.
- Palette anchors: background `#001e49`, foreground `#7b8dd7`, teal accent `#4bbdfd`, violet accent `#8a8cff`, highlight cyan `#e655a5`. All configs reuse these for consistency.
