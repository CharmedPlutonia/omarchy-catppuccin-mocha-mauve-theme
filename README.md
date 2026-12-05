# Catppuccin Mocha Mauve Theme for Omarchy

A Catppuccin Mocha-based theme for [Omarchy](https://omarchy.org) that uses **mauve** (`#cba6f7`) for **all borders** (window title borders, widget borders, menus, popups, notifications, etc.).

**Only the top bar and its widgets** use mauve-colored text. Everything else uses the standard Catppuccin Mocha text color (`#cdd6f4`).

## Features

- Full Catppuccin Mocha palette
- Mauve accent / borders everywhere
- Mauve text restricted to the top bar (and its modules/widgets)
- Mauve app icons and titlebar Omarchy logo (Omarchy 4.6+ icon sets)
- Normal foreground text for the rest of the shell, menus, notifications, etc.
- Compatible with Omarchy's theme system (colors.toml + shell.toml)
- **Titlebar**: Background set to the darker base `#1e1e2e` (by making `lighter_background` equal the background so the titlebar derivation falls back to `selection`, which is also set to `#1e1e2e`). Window control buttons use the theme foreground (core Omarchy titlebar code hardcodes button color to `foreground`; shipping a custom `.lua` is not possible for git-installed themes).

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

This theme ships with one background by default, called 'Night Bike'.

## Customization

- **colors.toml** — core palette, icon roles (`icon_main`, `icon_mark`), Hyprland border color, and titlebar background (via the `lighter_background` / `selection` fallback used by Omarchy's titlebar setup).
- **shell.toml** — bar text color and all shell surface borders

After editing, re-apply with `omarchy theme set <theme-name>`.

## Credits

- [Catppuccin](https://catppuccin.com) for the beautiful Mocha palette
- [Omarchy](https://omarchy.org) for the excellent desktop

## License

MIT
