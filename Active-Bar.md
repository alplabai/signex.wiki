# Active Bar

The **Active Bar** is the floating 14-button toolbar that hovers over
the schematic canvas. It's modelled on Altium Designer's equivalent —
every common placement and edit action is one click away without
touching a menu.

Shipped in **v0.6.0**; extended in v0.7.0 with Z-order picker buttons.

## Layout

```
┌────────────────────────────────────────────────────────────────┐
│ [W] [B] [L] [P] ║ [Line▼] [Shape▼] ║ [Sheet▼] ║ [NC] [Jct] ║    │
│ [T] ║ [Z▼] ║ [🎨] [⚡] [🔍] [❓]                                │
└────────────────────────────────────────────────────────────────┘
```

Grouped by function, separated by thin vertical dividers:

| Group | Buttons |
|---|---|
| **Place nets** | Wire, Bus, Net Label, Component |
| **Draw** | Line, Shape dropdown (Rectangle / Circle / Arc / Polygon) |
| **Place sheet** | Hierarchical Sheet (dropdown: Sheet block / Sheet Pin / Hierarchical Label) |
| **Place markers** | No-ERC marker, Junction |
| **Text** | Text annotation |
| **Z-order** | Bring to Front, Send to Back, Just Above (picker), Just Below (picker) |
| **Quick tools** | Net Color Pen (`F5`), AutoFocus (`F9`), ERC (`F8`), Help |

## Dropdown buttons (triangle indicator)

Any button with a ▼ triangle opens a dropdown when clicked. Clicking
the main button uses the **last-selected** entry from the dropdown —
Altium-style "most recent" behaviour.

**Example:** click **Shape ▼** → pick **Arc**. The Shape button now
says "Arc" until you pick something else. Click the main part of the
button → arms the Arc tool directly. Click the ▼ → pick a different
shape.

## Z-order picker buttons

Four buttons for stacking order (v0.7):

| Button | Action |
|---|---|
| **Bring to Front** | Move selection above everything |
| **Send to Back** | Move selection below everything |
| **Just Above** | Arms a picker — click another object, selection moves to just above it |
| **Just Below** | Arms a picker — click another object, selection moves to just below it |

The picker buttons show a **gray-X cursor** while armed so you know
Signex is waiting for a second click. `Esc` cancels the picker.

## Floating over canvas

The Active Bar renders via Iced's Stack widget, layered on top of the
schematic canvas. It:

- Sits at a fixed offset from the top-left (currently ~16 px inset)
- Ignores canvas zoom — its size stays constant regardless of pan/zoom
- Captures clicks before they reach the canvas, so you can't
  accidentally place a component through a button

## Context-aware enable/disable

Some buttons disable themselves when they don't make sense:

- **Z-order buttons** — greyed out until something is selected
- **ERC** — always available if a schematic is open
- **Net Color Pen** — always available if a schematic is open

Greyed buttons don't respond to clicks. Hover shows the reason
("No selection" etc.).

## Tooltips

Hover any button for ~0.5 s to see:

- The action name
- The keyboard shortcut (if any)
- A one-line description

## Hiding / showing

**View → Show Active Bar** toggles its visibility. Hidden Active Bar
means you work from the menu bar + keyboard shortcuts only. The toggle
persists per-project.

## Icons

All Active Bar icons are SVG, loaded lazily via `iced::widget::svg`.
Colour theming is automatic — icons use the theme's foreground colour
and switch the instant you change themes.

## Limitations

- **Not yet customisable.** The button set is fixed. Reordering or
  adding/removing buttons is planned for v0.9 alongside shortcut
  customisation.
- **No keyboard tab-through.** Buttons are mouse-driven. All actions
  also have keyboard shortcuts, though (see
  [Keyboard Shortcuts](Keyboard-Shortcuts)).

## See also

- [Placement Tools](Placement-Tools) — what each placement button
  actually does
- [Schematic Editing](Schematic-Editing) — general editing flow
- [Keyboard Shortcuts](Keyboard-Shortcuts) — most Active Bar actions
  also have a shortcut
