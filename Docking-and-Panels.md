# Docking and Panels

Signex uses a custom **DockArea** layout — three panel regions around
the canvas, plus floating panels and panels promoted to their own OS
window.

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

Each region holds multiple panels as **tabs** — click a tab name to
switch.

## Default layout

On a fresh install:

| Region | Panels |
|---|---|
| **Left** | Projects, Components, Library, Signal |
| **Right** | Properties, Messages |
| **Bottom** | ERC |

## Available panels

The full panel set. Some only appear once a document of the right kind
is open:

| Panel | Purpose | Requires |
|---|---|---|
| **Projects** | Project tree, sheets, open files | — |
| **Components** | Component browser — Project / Installed / Global mounts | — |
| **Library** | Open `.snxlib` libraries and drill into their components | — |
| **Navigator** | Project-wide sheet / hierarchy tree | Schematic |
| **Properties** | Context-aware property editor for the selection | Schematic |
| **ERC** | Electrical Rules Check results | Schematic |
| **Messages** | Info / warning / error output | — |
| **SCH Library** | Symbols inside the active `.snxsym` container | — |
| **Footprint Library** | Every `.snxfpt` beside the open footprint | — |
| **History** | Per-file git history for the active tab (last 50 commits) | — |
| **Filter** † | Selection filter | Schematic |
| **SCH Filter** † | Schematic object filter | Schematic |
| **SCH List** † | Schematic object list inspector | Schematic |
| **Signal** † | Signal / design review | Schematic |
| **DRC** † | Design Rule Check results | Schematic |
| **BOM Studio** † | Bill-of-materials management | Schematic |
| **Favorites** † | Favorite components and snippets | — |
| **Snippets** † | Reusable schematic snippets | Schematic |
| **Layer Stack** † | PCB layer stackup | PCB |
| **Net Classes** † | Net class definitions | PCB |
| **Variants** † | Design variant management | Schematic |
| **Output Jobs** † | Manufacturing output config | Schematic |
| **To-Do** † | Task and issue tracking | — |
| **Wiki** † | Project documentation wiki | — |

**† Placeholder.** These panels mount and dock like any other, but their
body is currently a title and a one-line description — the feature behind
them isn't built yet. They are listed here because they appear in the
Panels popup, not because they do anything. The ten unmarked panels above
are the working set.

Panels gated on a document kind are simply hidden from the panel list
until that document type is open.

## Opening and re-opening panels

**The Panels button** — bottom-right of the status bar. Opens a popup
listing every currently-available panel, with a **✓** against the ones
already open somewhere (docked, floating, or in a detached window).
Clicking an entry mounts that panel in the **right** region.

**The View menu** carries direct entries for seven panels: Projects,
Components, Navigator, Properties, ERC, Messages, Signal. Each opens into
a fixed region — Projects and Components on the left, Navigator and
Properties on the right, ERC, Messages and Signal at the bottom.

**The command palette** (`Ctrl+Shift+P` in both built-in profiles) carries
an **Open Panel: <name>** command for every panel.

## Resizing dock regions

Drag the divider between the canvas and a dock region:

| Region | Default | Range |
|---|---|---|
| Left | 240 px | 100–500 px |
| Right | 220 px | 100–500 px |
| Bottom | 120 px | 60–400 px |

## Collapsing a region

Each region has a **collapse toggle** in its title bar. Collapsing slides
the region away, leaving a narrow **rail** of panel titles — click a title
to expand the region again with that panel active. More canvas, panels
still one click away.

The left and right rails render their titles rotated vertically, above an
expand arrow. The bottom rail is a thin horizontal strip of titles.

## Floating panels

Drag a panel's tab out of its region to **undock** it into a floating
panel — an overlay that sits on top of the canvas. From there:

- Drag its title bar to reposition it
- Drop it over a dock region — or against the window's left, right, or
  bottom edge — to dock it there
- Its title-bar **✕** re-docks it to the **right** region
- Drag it past the edge of the main window to promote it to a real OS
  window

## Detached panel windows

A detached panel becomes its own resizable, decorated OS window. Closing
that window **re-docks the panel to the right column**.

**Detached windows open focused (v0.14).** Previously a detached panel,
undocked tab, or detached modal opened at the default window level with
no raise — on Windows it could land *behind* the main window, and you had
to move the main window to find the dialog you'd just opened. Each of
these now takes focus as it settles.

## Per-window docking

Each window has its own DockArea. An undocked tab window has its own set
of dock regions, though they're typically empty for that window. The main
window is where the full panel set lives by default.

## Layout persistence

Each region's **panel list** and its **collapsed** flag persist across
sessions — close Signex with Properties on the right and the bottom
region collapsed, and the next launch comes back that way. Region sizes
do not persist (see Limitations).

Layout is stored **per user, not per project** — in `prefs.json` under
your OS config directory — so changing projects doesn't reshuffle your
panels.

## Keyboard

In the default **Altium** shortcut profile, `Ctrl+Tab` / `Ctrl+Shift+Tab`
switch between **document tabs** in the tab bar at the top. They do not
switch panel tabs. The **Classic** profile does not bind them.

Panel tabs have no dedicated keyboard shortcuts. As of v0.14 shortcuts
are user-configurable — see [Keyboard Shortcuts](Keyboard-Shortcuts).

## Limitations

- **No layout presets.** Named save/restore of layouts ("Design Review
  layout", "Routing layout") isn't supported.
- **No layout-on-project-open.** Switching projects keeps the current
  layout.
- **Region sizes aren't persisted.** Which panels sit where, and whether a
  region is collapsed, survive a restart; the dragged widths and heights
  reset to their defaults.

## See also

- [Multi-window Editing](Multi-window-Editing) — full panel-to-window
  promotion story
- [Active Bar](Active-Bar) — the on-canvas floating toolbar, separate
  from the dock system
