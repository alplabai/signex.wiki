# Keyboard Shortcuts

Signex defaults to **Altium Designer-compatible shortcuts**. If you're
coming from Altium, everything here should feel familiar. Coming from
KiCad? Most KiCad shortcuts also work — Signex recognises both sets
where they don't conflict.

All shortcuts route to the **focused document** (schematic tab). Click
on the canvas first if shortcuts seem to be ignored.

## File & Project

| Shortcut | Action |
|---|---|
| `Ctrl+O` | Open project |
| `Ctrl+S` | Save current file |
| `Ctrl+Shift+S` | Save as |
| `Ctrl+P` | Print |
| `Ctrl+Shift+P` | Export PDF *(v0.8)* |
| `Ctrl+W` | Close active tab |
| `Ctrl+Q` | Quit Signex |

## View & Navigation

| Shortcut | Action |
|---|---|
| `Home` | Zoom to fit |
| `PgUp` / `PgDn` | Zoom in / out |
| `Z` then `S` | Zoom to selection |
| `Z` then `A` | Zoom to all |
| `End` | Redraw canvas |
| `Shift` + drag | Pan |
| `Middle-drag` | Pan |
| `Ctrl+Scroll` | Zoom (alternative) |

## Selection

| Shortcut | Action |
|---|---|
| Click | Select (replace) |
| `Ctrl` + click | Add to / remove from selection |
| Left-drag | Box select |
| `S` | Enter Lasso mode (freehand) |
| `Shift+S` | Cycle selection mode (Inside / Outside / Touching) |
| `Ctrl+A` | Select all |
| `Esc` | Deselect / cancel |

See [Selection and Filter](Selection-and-Filter) for the full story.

## Editing

| Shortcut | Action |
|---|---|
| `Ctrl+C` / `Ctrl+V` | Copy / Paste |
| `Ctrl+X` | Cut |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / Redo (100 levels) |
| `Del` | Delete selection |
| `F2` | Edit text in place |
| `Space` | Rotate selection 90° CCW |
| `X` | Mirror horizontal |
| `Y` | Mirror vertical |
| `Tab` | During placement: pre-configure properties before dropping |

## Placement Tools

| Shortcut | Places |
|---|---|
| `W` | Wire |
| `B` | Bus |
| `L` | Net Label |
| `P` | Component (opens Place Component dialog) |
| `J` | Junction |
| `N` | Netlist-visible No-ERC marker |
| `T` | Text |

### Drawing tools

| Shortcut | Draws |
|---|---|
| *(Active Bar → Draw dropdown)* | Line |
| *(Active Bar → Draw dropdown)* | Rectangle |
| *(Active Bar → Draw dropdown)* | Circle |
| *(Active Bar → Draw dropdown)* | Arc (3-click) |
| *(Active Bar → Draw dropdown)* | Polygon (click-by-click) |

During drawing / placement, press `Tab` to open the property pre-configuration
dialog (width, fill, stroke colour, etc.) before placing.

See [Placement Tools](Placement-Tools) for full usage of each.

## Validation & Analysis (v0.7)

| Shortcut | Action |
|---|---|
| `F8` | Run ERC (Electrical Rules Check) |
| `F9` | Toggle AutoFocus (dim unrelated objects) |
| `F5` | Net Color Pen (paint a net with a colour) |
| `Alt+A` | Annotate schematic |
| `Shift+Alt+A` | Reset & Renumber annotations |

See [ERC and Validation](ERC-and-Validation), [Annotation](Annotation),
and [Net Color Pen](Net-Color-Pen).

## Object Order (Z-order)

| Shortcut | Action |
|---|---|
| *(Active Bar → Z-order)* | Bring to Front |
| *(Active Bar → Z-order)* | Send to Back |
| *(Active Bar → Z-order)* | Just Above (picker) |
| *(Active Bar → Z-order)* | Just Below (picker) |

## Panels & Windows

| Shortcut | Action |
|---|---|
| `Ctrl+Tab` | Next tab |
| `Ctrl+Shift+Tab` | Previous tab |
| Drag tab out of bar | Undock into a new window (see [Multi-window Editing](Multi-window-Editing)) |
| Drag panel header | Undock / re-dock panel |

## Help

| Shortcut | Action |
|---|---|
| `F1` | Open this wiki |
| `Ctrl+?` | Shortcut reference overlay |

---

## Customization

Shortcut customization is on the roadmap for **v0.9**. For now, the
bindings above are the fixed defaults. If a shortcut conflicts with your
OS (common with `Ctrl+W` on some Linux compositors), rebind at the OS
level for the time being.
