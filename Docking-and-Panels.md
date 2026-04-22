# Docking and Panels

Signex uses a custom **DockArea** layout — three panel regions around
the canvas plus floating/undocked panels. Every panel is draggable,
tab-able, collapsible, and can become its own OS window.

## The three dock regions

```
┌──────────────────────────────────────────────┐
│                Tab Bar                        │
├──────┬─────────────────────────────┬─────────┤
│      │                             │         │
│ LEFT │        Canvas               │  RIGHT  │
│      │                             │         │
│      │                             │         │
├──────┴─────────────────────────────┴─────────┤
│               BOTTOM                          │
└──────────────────────────────────────────────┘
```

- **Left** — traditionally used for the project/hierarchy tree,
  component libraries
- **Right** — Properties panel, Selection Filter
- **Bottom** — Messages panel (ERC results), status output

Regions can hold multiple panels as **tabs** — click a tab name to
switch.

## Docked panels shipped today

| Panel | Default location | Purpose |
|---|---|---|
| **Project** | Left | Sheet hierarchy, open files, recent |
| **Libraries** | Left | KiCad symbol library tree |
| **Properties** | Right | Context-aware property editor for the selection |
| **Selection Filter** | Right | Toggle selectability of object types |
| **Messages** | Bottom | ERC output, info / warning / error pips |
| **Hierarchy** | Left | Project-wide sheet tree |

## Dragging a panel

**Drag a panel's header** to move it. While dragging:

- Drop zones light up in each dock region (a translucent overlay
  shows where the panel would land)
- Drop on a region → the panel joins that region as a new tab
- Drop on an empty area of the window → the panel floats as an
  overlay
- Drop **outside the window** → the panel becomes a real OS window
  (see [Multi-window Editing](Multi-window-Editing))

## Collapsing a panel

Each dock region has a **collapse toggle** (small arrow at the region
boundary). Clicking it slides the region away, leaving only a
1-line-tall spine with the region's panel titles visible — click a
title to expand that panel.

Collapsing gives you more canvas space while keeping panels one click
away.

## Resizing dock regions

Drag the **region divider** (the thin strip between the canvas and a
dock region) to resize. Minimum region width is ~120 px so the
contents stay readable; maximum is ~50% of the window's major axis.

## Tab drag-reorder

Within a region, drag a tab name left/right to reorder tabs. Visual
feedback (translucent preview + insertion line) shows where the tab
will land.

## Floating panels

An undocked-but-not-windowed panel is a **floating panel**. It sits on
top of the canvas:

- Drag its header to reposition
- Click the × in its header to close
- Click the ⇱ to re-dock to the last region it came from
- Right-click header → **Detach** to promote it to its own OS window

## Close and re-open

Closing a panel removes it from the dock. Re-open via:

- **View → Panels** menu → tick the panel name
- **`F1` → Show panel → …** (planned for v0.9)

Closed panels remember their last location — re-opening puts them
back where they were.

## Ghost drag preview

While dragging a panel or tab, a translucent "ghost" follows the
cursor. The ghost is the panel's current rendered state, so you can
see where you're dropping without losing visual context.

Ghost also drags when undocking to another window — drag a panel out,
the ghost follows across monitors until you drop.

## Per-window docking

Each window has its own DockArea. An undocked tab window has its own
set of dock regions (though they're typically empty for that window).
The main window is the only one where the full panel set lives by
default.

## Layout persistence

The dock layout persists across sessions — close Signex with
Properties on the right, bottom region collapsed, and Messages
floating; next launch restores exactly that. Layout is stored per
user, not per project (changing projects doesn't reshuffle panels).

## Keyboard

- `Ctrl+Tab` / `Ctrl+Shift+Tab` — switch between document tabs in the
  tab bar at the top. Does **not** switch panel tabs.
- Panel tabs don't currently have keyboard shortcuts (planned for
  v0.9 alongside keyboard customisation).

## Limitations

- **No layout presets.** Save/restore of named layouts is planned for
  v0.9 ("Design Review layout", "Coding layout", etc.).
- **No layout-on-project-open.** Switching projects keeps the current
  layout. If you want a project-specific layout, save it to a user
  preset (when presets land in v0.9).

## See also

- [Multi-window Editing](Multi-window-Editing) — full panel-to-window
  promotion story
- [Active Bar](Active-Bar) — the on-canvas floating toolbar, separate
  from the dock system
