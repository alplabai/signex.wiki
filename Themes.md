# Themes

Signex ships with **7 built-in themes**, plus a **Custom** slot you can
import your own into. The default is **Signex**.

Switch themes via **Tools → Preferences… → Appearance**.

## Built-in themes

| Theme | Character |
|---|---|
| **Signex** *(default)* | The house palette — neutral chrome, dark-red power ports |
| **Alp Lab** | The Signex chrome with a cyan accent — for co-branded builds |
| **VS Code Dark** | Blue-tinted, familiar to developers |
| **Catppuccin Mocha** | Warm, pastel, low contrast |
| **GitHub Dark** | High-contrast, slightly blue-tinted dark |
| **Solarized Light** | Warm beige background — the one light theme |
| **Nord** | Cool blue-gray palette |

Every theme defines two colour sets:

- **UI chrome tokens** — background, paper, text, secondary text, accent,
  border, panel background, toolbar background, status-bar background,
  selection, hover, error, warning, success. These paint the dock tabs,
  menu bar, status bar, Active Bar, Properties panel, and dialogs.
- **Canvas palette** — background, paper, grid, cursor, wire, bus,
  junction, symbol body, body fill, pin, reference, value, net label,
  global label, hierarchical label, no-connect, power, selection.

## Switching themes

**Tools → Preferences…** (`Ctrl+,`) → **Appearance** → click a theme.

The theme applies **live as you click** — the panels and the canvas
re-colour immediately, so you can preview before committing. No restart.

## Colour rules

Element colours come from the active theme's canvas palette rather than
from a fixed rulebook — which means **power-port colour does vary by
theme**. It is a red-family colour in every built-in theme, but the exact
shade is the theme's own: dark red in Signex, coral in GitHub Dark,
pink in Catppuccin Mocha, and so on.

Wires, buses, labels, pins, and selection highlight likewise each have a
dedicated per-theme entry.

## Custom themes

There is no live colour-picker theme editor. Custom themes are handled as
**JSON files** you import and export from **Tools → Preferences… →
Appearance**:

- **⬆ Import Theme…** — load a theme JSON. It lands in the **Custom**
  slot and is selected immediately.
- **⬇ Export Theme…** — write the currently-selected theme out as JSON.

A theme file carries a display `name`, the full set of UI chrome
`tokens`, and the `canvas` palette — so it round-trips completely.

**The practical workflow:** select the built-in closest to what you want,
**Export Theme…**, edit the colour values in the JSON, then **Import
Theme…** it back.

## Fonts

Two fonts are bundled and always available:

- **Roboto** — the default UI font (menus, panels, dialogs, status bar).
- **Iosevka** — the default canvas font (text annotations, labels,
  references on the schematic).

Both are configurable:

- **UI font** — **Tools → Preferences… → Appearance → Font**. Picks from
  your installed system font families. **Requires a restart** to apply.
- **Canvas font** — the font picker in the **Properties** panel, which
  also carries bold and italic toggles.

## High-DPI rendering

On Windows, Signex ships a **per-monitor v2 DPI-aware manifest**, so the
GPU surface renders at native device pixels instead of being
bitmap-stretched. Without it the app looks soft at 125%/150% scaling and
on high-effective-DPI ultrawides.

If your display scale looks wrong (blurry text, tiny icons) on Windows,
check Settings → System → Display → Scale — Signex respects whatever you
set there.

## See also

- [Docking and Panels](Docking-and-Panels) — panel layout customisation
- [Multi-window Editing](Multi-window-Editing) — themes apply
  consistently across all windows
