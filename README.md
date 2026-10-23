# Catppuccin Mocha Mauve Theme for Omarchy

A Catppuccin Mocha-based theme for [Omarchy](https://omarchy.org) that uses **mauve** (`#cba6f7`) for **all borders** (window title borders, widget borders, menus, popups, notifications, etc.).

**Only the top bar and its widgets** use mauve-colored text. Everything else uses the standard Catppuccin Mocha text color (`#cdd6f4`).

## Features

- Full Catppuccin Mocha palette
- Mauve accent / borders everywhere
- Mauve text restricted to the top bar (and its modules/widgets)
- Normal foreground text for the rest of the shell, menus, notifications, etc.
- Compatible with Omarchy's theme system (colors.toml + shell.toml)

## Installation

### Via Omarchy Menu (recommended)

1. Open the Omarchy menu: `Super + Space` (or `Super + Alt + Space`)
2. Go to **Install → Style → Theme**
3. Paste this URL:

   ```
   https://github.com/CharmedPlutonia/omarchy-catppuccin-mocha-mauve-theme.git
   ```

4. The theme will be installed and can be selected from the theme picker (`Super + Ctrl + T` or Appearance → Theme).

### Via Terminal

```bash
omarchy theme install https://github.com/CharmedPlutonia/omarchy-catppuccin-mocha-mauve-theme.git
omarchy theme set catppuccin-mocha-mauve
```

(The installed theme name will be the directory/repo name without the `omarchy-` prefix and `-theme` suffix, or the folder name as-is depending on version. Check the theme menu if needed.)

## Backgrounds

This theme does not ship wallpapers by default. Add your own:

- Place images in `~/.config/omarchy/backgrounds/catppuccin-mocha-mauve/` (or the theme name that appears after install)
- Or put them in the theme's `backgrounds/` folder before installing

Cycle them with `Super + Ctrl + W`.

## Customization

- **colors.toml** — core palette and Hyprland border color
- **shell.toml** — bar text color and all shell surface borders

After editing, re-apply with `omarchy theme set <theme-name>`.

## Credits

- [Catppuccin](https://catppuccin.com) for the beautiful Mocha palette
- [Omarchy](https://omarchy.org) for the excellent desktop

## License

MIT
