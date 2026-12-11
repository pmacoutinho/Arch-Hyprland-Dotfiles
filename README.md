# Arch Hyprland Dotfiles

Personal configuration files for my Arch Linux setup running the Hyprland Wayland compositor.

![Arch](https://img.shields.io/badge/Arch_Linux-1793D1?style=flat&logo=arch-linux&logoColor=white)
![Hyprland](https://img.shields.io/badge/Hyprland-58E1FF?style=flat&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## Overview

| Component | Tool |
|-----------|------|
| WM | [Hyprland](https://hyprland.org/) |
| Bar | [Wayle](https://wayle.app/) (HyprPanel still configured: `~/.scripts/bar-switch hyprpanel`) |
| Terminal | [Kitty](https://sw.kovidgoyal.net/kitty/) |
| Launcher | [Rofi](https://github.com/davatorium/rofi) |
| Shell Prompt | [Starship](https://starship.rs/) |
| Lock Screen | [Hyprlock](https://github.com/hyprwm/hyprlock) |
| Idle Daemon | [Hypridle](https://github.com/hyprwm/hypridle) |
| Wallpaper | [Hyprpaper](https://github.com/hyprwm/hyprpaper) |
| Multiplexer | [Tmux](https://github.com/tmux/tmux) |
| Editor | [Neovim](https://neovim.io/) |
| Audio Visualizer | [Cava](https://github.com/karlstav/cava) |
| Color Scheme | Rosé Pine / Catppuccin Mocha |

## Structure

Managed with [GNU Stow](https://www.gnu.org/software/stow/). Each top-level directory is a stow package.

```
dotfiles/
├── bash/              # Shell configuration
├── cava/              # Audio visualizer + shaders
├── hypr/              # Hyprland, hyprlock, hypridle, hyprpaper
├── hyprpanel/         # Previous bar (archived upstream), kept for switching back
├── kitty/             # Terminal emulator
├── nvim/              # Neovim (git submodule -> Neovim-Configuration)
├── rofi/              # Application launcher theme
├── scripts/           # Utility scripts (VPN, screen keyboard, etc.)
├── wayle/             # Bar: layout, modules, VPN buttons (colours: theme-set)
├── wireplumber/       # Audio: shorter output names (the audio dropdown shows them)
├── starship/          # Shell prompt
└── tmux/              # Terminal multiplexer
```

Each package mirrors the layout it gets linked into, so `kitty/.config/kitty`
lands at `~/.config/kitty`. The `nvim` package is a
[git submodule](https://github.com/pmacoutinho/Neovim-Configuration) rather than
plain files — it lives in its own repository so it can be cloned standalone.

## Installation

### Prerequisites

```bash
sudo pacman -S stow hyprland kitty rofi starship tmux cava neovim tree-sitter-cli
```

`tree-sitter-cli` is required by the Neovim config — `nvim-treesitter` needs it
to build parsers. Neovim 0.12+ is also required.

### Clone and stow

```bash
cd ~/Documents
git clone --recurse-submodules https://github.com/pmacoutinho/Arch-Hyprland-Dotfiles.git
cd Arch-Hyprland-Dotfiles

# Stow everything
stow -t ~ bash hypr hyprpanel wayle wireplumber kitty nvim rofi cava starship scripts tmux nighttab

# Or stow individual packages
stow -t ~ hypr
stow -t ~ kitty
```

`--recurse-submodules` matters: without it the `nvim` package clones as an empty
directory. If you already cloned without it, run `git submodule update --init`.

`-t ~` also matters. Stow defaults its target to the *parent of the stow
directory*, so running plain `stow hypr` from `~/Documents/Arch-Hyprland-Dotfiles`
creates symlinks in `~/Documents` instead of `~`, and nothing in your real home
directory ends up managed. Always pass `-t ~`.

To remove symlinks for a package:

```bash
stow -D -t ~ hypr
```

## Post-install

- **Wayle**: install `wayle-bin` (AUR), then run `~/.scripts/wayle-nerd-icons` once (needs `ttf-iosevka-nerd` and `python-fonttools`): it turns HyprPanel's Nerd Font icons into Wayle icons and writes `~/.config/wayle/nerd-icons.toml`, the app → icon table. Its colours (`~/.config/wayle/theme.toml`) are written by `theme-set`; its sizes (copied from HyprPanel) are in `styles/index.scss`. Edits to `config.toml` need `wayle panel restart` (it's a stow symlink, so Wayle doesn't see them); the stylesheet reloads by itself. The volume/brightness indicator is `scripts/.scripts/osd.py` (Wayle's look, but upright like HyprPanel's; Wayle's own is horizontal only and turned off), started by `hyprland.lua`. The network button is a custom module (`network-status.sh`): the built-in one shows Wi-Fi whenever a VPN is up. So is the media button (`media-status.py`): Wayle's own can only cut a long title, this one scrolls it while playing. Its colours come from `styles/_theme.scss`, written by `theme-set` (git keeps the defaults: `git config filter.wayle-theme.clean ~/.scripts/wayle-theme-clean` once per clone). Clicking the clock opens `scripts/.scripts/calendar-menu.py`, Wayle's calendar plus your Proton Calendar events: it reads a Proton share link (Settings → Calendars → Share via link, full details) from the local, untracked `~/.config/proton-calendar/feed-url` (keep it private: anyone with the link can read the calendar), and needs `python-icalendar` and `python-recurring-ical-events`. The resources group (CPU, GPU and RAM usage, left, next to the dashboard; the GPU figure from `scripts/.scripts/gpu-status.py`) opens `scripts/.scripts/resources-menu.py`: CPU, GPU (NVIDIA via `nvidia-smi`, or AMD), RAM and disk with their values (Wayle's dashboard only shows percentage rings); CPU expands to each thread, temperatures and load, RAM to where it goes, swap (zram's compression too) and the apps using the most, and each Wi-Fi/wired link's download/upload speed. Low battery warnings (20, 15, 10 and 5 %; Wayle has none) come from `scripts/.scripts/battery-warn`, started by `hyprland.lua`. The dashboard shows your name and session buttons first, and its Idle Inhibit tile is a Night Mode switch (`scripts/.scripts/night-mode-tile`, started by `hyprland.lua`, toggles `toggleHyprsunset.sh`; its "Night Mode" label is drawn by `wayle-nerd-icons`, and its on/off look comes from `styles/_night-mode.scss`, written by `toggleHyprsunset.sh`: `git config filter.wayle-night.clean "sed 's/^\$night-mode: .*/\$night-mode: false;/'"` once per clone keeps it out of git). Its Power Saver tile is a Color Picker, as HyprPanel's dashboard had (`scripts/.scripts/color-picker-tile`, started by `hyprland.lua`: puts the power profile back and runs `hyprpicker`, the colour copied to the clipboard; it closes the dashboard first with an Escape key from a virtual keyboard, which needs `python-evdev`; its label is drawn by `wayle-nerd-icons` too).
- **HyprPanel weather** (only if you switch back to HyprPanel): Replace `YOUR_API_KEY_HERE` in `hyprpanel/.config/hyprpanel/config.json` with your [OpenWeatherMap](https://openweathermap.org/api) API key.
- **Wallpaper**: Place your wallpaper at `~/.config/wallpapers/sushi-dark.png` or update the path in `hypr/.config/hypr/hyprpaper.conf`.
- **Tmux plugins**: Install [TPM](https://github.com/tmux-plugins/tpm), then press `prefix + I` to install plugins.
- **Neovim**: On first launch [lazy.nvim](https://github.com/folke/lazy.nvim) installs the plugins and `nvim-treesitter` compiles its parsers. Let it finish, then restart. Check with `:checkhealth`.

## Updating the Neovim submodule

The `nvim` package points at a specific commit of
[Neovim-Configuration](https://github.com/pmacoutinho/Neovim-Configuration).
Editing config files through `~/.config/nvim` edits the submodule, so changes are
committed there first, then the pointer is bumped here:

```bash
cd ~/.config/nvim
git add -A && git commit -m "..." && git push

cd ~/Documents/dotfiles
git add nvim/.config/nvim && git commit -m "Bump nvim config" && git push
```

Skipping the second step leaves this repo pointing at the old commit. To pull
someone else's newer nvim config instead:

```bash
git submodule update --remote nvim/.config/nvim
```

## Custom VPN Module

The bar has three VPN buttons, one shown at a time (`wayle/.config/wayle/config.toml`):

| State | Colour | Description |
|-------|-------|-------------|
| Proton VPN | theme green | Connected via Proton VPN |
| Custom VPN | theme blue | Connected via an OpenVPN 3 profile (`~/.config/vpn-proton-menu/custom-vpn.conf`, local) |
| Disconnected | theme red | No VPN active |

Left click connects/disconnects; right click opens the VPN menu (`scripts/.scripts/vpn-proton-menu.py`).

When the network drops under a VPN (a sleep, or the Wi-Fi gone for a moment), `scripts/.scripts/vpn-recover` reconnects it once Wi-Fi or wired is back: Proton VPN if its kill switch was left on (it blocks DNS until Proton reconnects, which its app doesn't do by itself), and an OpenVPN 3 session still retrying. It's run by `after-resume` and by `vpn-recover-watch`, started by `hyprland.lua`.

## Acknowledgments

- [Hyprland](https://hyprland.org/)
- [Wayle](https://wayle.app/)
- [HyprPanel](https://hyprpanel.com/)
- [Catppuccin](https://github.com/catppuccin)
- [Rosé Pine](https://rosepinetheme.com/)
