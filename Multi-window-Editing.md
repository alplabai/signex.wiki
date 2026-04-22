# Multi-window Editing

Signex v0.7 rebuilt on top of `iced::daemon` — every undocked tab,
panel, and modal can become a real OS window. You can have the root
sheet open on one monitor, a child sheet on a second monitor, and the
Preferences dialog floating on top, all at once.

## Undocking a tab

**Drag a tab out of the tab bar.** When your cursor leaves the bar, a
ghost preview shows that the tab is about to detach. Drop anywhere
outside the main window → the tab becomes its own OS window.

- The new window has native OS decorations (title bar, close/min/max).
- The tab disappears from the main window's tab bar.
- Both windows render the same schematic independently — each has its
  own **pan, zoom, selection, and undo stack**.
- Edits in one window are immediately visible in the other because
  both windows share the same underlying engine for that file.

**Re-dock:** close the undocked window, or drag its title bar back over
the main window's tab bar — the tab reattaches and stays where you
dropped it.

## The architecture (short version)

This part is for the curious. You can skip if you don't care.

Signex's internal model:

- `DocumentState::engines: HashMap<PathBuf, Engine>` — one Engine per
  open document. Every undocked-tab window shares this engine if it
  shows the same tab, so edits are instantly consistent.
- `InteractionState::canvases: HashMap<window::Id, SchematicCanvas>` —
  one canvas per window. Canvas state (pan/zoom/hover/tentative
  selection) is per-window.
- `DocumentState::window_active_path: HashMap<window::Id, PathBuf>` —
  each window can show a different tab. Undocked windows follow the
  main window's active path when they first detach, then diverge.

The net effect: two windows can show the same document with different
pan/zoom and different selections — you can edit the same schematic
from two viewpoints simultaneously.

## Two editing strategies

### 1. Same document, two views

Drag a tab out. Now you have two independent views of the same
schematic. Useful for:

- Editing a symbol in one window while watching its placement impact
  on a netlist summary in the other
- Keeping a zoomed-out overview on one monitor and a zoomed-in
  detail on another
- Reviewing a big change — two windows, two people, same document

Both windows see every edit instantly. Undoing in one window undoes
in both — it's the same undo stack under the hood.

### 2. Different documents, different windows

Have multiple tabs open. Drag each one out. Now you have N independent
windows, each editing a different schematic file. Useful for:

- Working on two schematics at once (e.g. a main board and a
  daughterboard)
- Copying symbols or subcircuits between designs across windows
- Running ERC on one project while another builds

## Dialogs and modals

Preferences, ERC Rules, Annotate dialog, Pin Connection Matrix — all
become real OS windows, not embedded panels. You can drag them to a
second monitor, leave them open while working, and they stay on top
of their parent window.

## Panel detach

Dock panels (Messages, Selection Filter, Properties, Hierarchy) can
also be undocked:

- Drag a panel header out of the dock region → it floats as a
  draggable overlay.
- Drag it further out of the main window → it becomes a real OS
  window.
- Right-click the panel's header → **Close** to dismiss, **Detach**
  to make it a window.

## macOS behaviour

- Closing the main window **exits Signex** (matches Altium's behaviour
  in a single-document workflow; macOS "keep app running with no
  windows" is not what EE folk expect).
- Cmd+W closes the active tab, same as Ctrl+W on Windows/Linux.
- Full-screen mode is per-window — the main window can be full-screen
  while an undocked tab is in a regular window.

## Windows & Linux behaviour

- Each undocked tab has the standard Windows snap / half-screen hotkeys
  via the OS window manager.
- Linux: tested on X11 and Wayland. Known limitation on some Wayland
  compositors — the ghost preview during drag may not render; the
  undock still works, it just looks slightly less polished.

## Per-window resize hit zones

The main window has borderless chrome (custom title bar) but still
supports diagonal resize. Signex overlays invisible 8-pixel hit zones
at the corners — drag from any corner to resize along that axis. This
is why the cursor changes to a diagonal resize arrow when you approach
a corner, even though the window appears frameless.

Undocked tabs use native OS decorations, so resize works the normal
OS way there.

## DWM rounded corners (Windows 11)

On Windows 11, Signex asks the Desktop Window Manager to round the
main window's corners via `DwmSetWindowAttribute` with
`DWMWA_WINDOW_CORNER_PREFERENCE`. Silent no-op on Windows 10 and
earlier, plus all non-Windows platforms. Gives the app a first-class
look on modern Windows without any per-frame rendering cost.

## Limitations

- **No cross-window drag of objects yet.** Copy/paste works across
  windows (they share the clipboard), but dragging a symbol from one
  window onto the canvas of another isn't supported. Tracked for v0.9.
- **No window-arrangement memory across sessions.** Undocked windows
  close with their parent; on next launch everything comes back as
  docked tabs. Save/restore of the full window layout is planned for
  v0.9.
- **Hierarchical sheet navigation** in an undocked window opens the
  child as a tab *in that window*, not in the main window. Use the
  tab bar in the undocked window to flip between root and child.

## See also

- [Docking and Panels](Docking-and-Panels) — panel undock/redock
  mechanics
- [Hierarchical Sheets](Hierarchical-Sheets) — how sheet navigation
  interacts with windows
- [Keyboard Shortcuts](Keyboard-Shortcuts) — Ctrl+Tab / Ctrl+Shift+Tab
  for tab switching within a window
