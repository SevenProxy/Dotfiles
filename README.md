# Dotfiles

My personal Wayland/Linux configuration files.

## Structure

Each WM/DE profile has its own folder, with its related app configs inside:

- `sway_config/` - Sway profile
  - `sway/`, `waybar/`, `wofi/`, `foot/`, `kitty/`, `fuzzel/`, `swayr/`, `swappy/`
- `sway_config_dark/` - Sway dark profile
  - `sway/`, `waybar/`, `wofi/`, `foot/`, `kitty/`, `fuzzel/`, `swayr/`, `swappy/`
- `hyprland_config/` - Hyprland profile
  - `hypr/`, `waybar/`, `wofi/`, `swaync/`, `kitty/`, `foot/`, `fuzzel/`, `fastfetch/`, `zsh/`

Shared configs (WM-independent):

- `fish/` - Shell
- `nvim/` - Editor
- `neofetch/` - Fetch tool
- `vesktop/themes/` - Vesktop themes (themes only)
- `wallpapers/` - Wallpapers

> Profiles are kept separate to avoid mixing different setups.
