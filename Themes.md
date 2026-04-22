# Themes

Signex ships with **6 built-in themes**. The default is Altium Dark —
matching the look and feel of Altium Designer's default chrome.

Switch themes via **Preferences → Themes** or the Theme dropdown in the
status bar.

## Built-in themes

| Theme | Character | When to use |
|---|---|---|
| **Altium Dark** *(default)* | Neutral gray chrome, white chevrons, Altium's signature muted palette | Professional EE work; closest to Altium's look-and-feel |
| **VS Code Dark** | Blue-tinted, familiar to developers | If you spend most of your day in VS Code |
| **Catppuccin Mocha** | Warm, pastel, low contrast | Long sessions where high contrast gets tiring |
| **GitHub Dark** | High-contrast, slightly blue-tinted dark | If you're used to GitHub's code viewer |
| **Solarized Light** | Warm beige background, designed for readability | Daylight work, paper-like printing preview |
| **Nord** | Cool blue-gray palette | If you like clean, muted Scandinavian aesthetics |

Every theme covers:

- Panel chrome (dock tabs, menu bar, status bar)
- Canvas background and grid
- Schematic element colours (wires, pins, symbols, labels)
- Active Bar and floating UI
- Properties panel and dialogs
- Selection highlights, hover colours, error markers

## Switching themes

**From the status bar:** click the theme name at the right of the status
bar → pick from the dropdown.

**From Preferences:** **Preferences → Themes** → tick a theme → **Apply**.
The theme switches instantly (no restart).

## Colour rules

All themes follow the same **Altium parity** rules so schematics look
consistent across themes:

- Wires use the theme's accent colour.
- Power rails are always red (`VCC`-family) and blue (`GND`-family) —
  these don't vary by theme. If the theme's accent is red, wires stay
  the theme accent and power stays a dedicated red.
- ERC error markers: red (never theme-recoloured).
- ERC warnings: yellow.
- ERC info: blue.
- Selection highlight: theme-specific bright accent (usually cyan or
  yellow).

## Custom themes

A proper **theme editor** is planned for v0.9. For now, themes are
defined in Rust source (`crates/signex-types/src/theme.rs`) and
require a rebuild to change.

If you want a custom theme today, you can:

1. Fork the repo.
2. Copy one of the built-in theme definitions in
   `crates/signex-types/src/theme.rs`.
3. Tweak the colour values.
4. Build and run locally.

When the editor ships in v0.9, you'll be able to:

- Import/export theme files (`.snxthm` — all Signex project-level
  files use the `snx` prefix)
- Edit every colour live with instant canvas preview
- Share themes via the Community Themes directory

## Fonts

Two fonts are bundled:

- **Roboto** — UI chrome (menus, panels, dialogs, status bar).
  Bundled and used regardless of OS fonts.
- **Iosevka** — canvas font (text annotations, labels, references on
  the schematic). Monospace, 0.55-em-per-character — chosen because
  it matches KiCad's internal text metrics very closely.

Neither is configurable in v0.7. Font customisation is planned
alongside the theme editor in v0.9.

## High-DPI rendering

Signex ships a per-monitor v2 DPI manifest, so UI scales correctly on
4K / 5K displays. On a 200% scaling display, icons, fonts, and the
canvas grid all scale — there's no bitmap stretching.

If your display scale looks wrong (blurry text, tiny icons), check:

- **Windows** — Settings → System → Display → Scale. Signex respects
  whatever you set here.
- **macOS** — Display Scaling options. Retina panels render at native
  resolution.
- **Linux** — `GDK_DPI_SCALE` or Wayland fractional scaling. Known
  issue: some Wayland compositors report incorrect DPI to Iced.

## Accessibility

- **High contrast mode** — planned for v0.9 alongside the theme editor.
- **Dyslexia-friendly font option** — under consideration.
- **Keyboard-only navigation** — mostly works; see
  [Keyboard Shortcuts](Keyboard-Shortcuts). Tab/Shift-Tab through
  panels is the known gap, tracked for v0.9.

## See also

- [Docking and Panels](Docking-and-Panels) — panel layout customisation
- [Multi-window Editing](Multi-window-Editing) — themes apply
  consistently across all windows
