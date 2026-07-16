# Keyboard Shortcuts

**Shortcuts in Signex are configurable.** Since v0.14 the bindings live in
keyboard-shortcut **profiles** — TOML files — and there is an in-app editor
at **Preferences ▸ Keyboard Shortcuts**.

Signex ships two built-in profiles:

| Profile | Id | Style |
|---|---|---|
| **Altium** *(default)* | `altium` | Altium-style, chord-driven (`P W`, `T A`, …) |
| **Classic** | `classic` | Single-key (`W` wire, `B` bus, `L` label, …) |

Built-in profiles are **read-only**. To change any binding, create a custom
copy first (see [Customizing](#customizing)).

> The two profiles are very different. Nearly every single-letter shortcut
> means something else — or nothing — depending on which one is active.
> Check which profile you're on before using the tables below.

---

## Reading these tables

The tables are transcribed from the shipped profiles. Some entries are
marked **†**:

> **†** — the key is bound in the profile and the keymap resolves it, but the
> command has no handler wired yet, so **pressing it does nothing**. These
> are listed for completeness (they appear in the shortcut editor) and are
> not a promise about behaviour. Anything unmarked is wired and works.

A few entries are marked **‡** — these are declared as pointer *gestures*
(`DoubleClick`, `Shift+Click`, `Alt+Click`). The keymap only compiles key
sequences, so gestures never resolve through it at all. The shortcut editor
shows them with state `Gesture`. Where a gesture works, it is because the
canvas implements it directly, not because the profile binds it.

A few more are marked **§** — the profile binds them, but the app intercepts
the key before the keymap runs, so a *different* action fires. These are
called out where they appear.

---

## Altium profile (default)

### File

| Shortcut | Action |
|---|---|
| `Ctrl+O` | Open document |
| `Ctrl+S` | Save document |
| `Ctrl+P` | Print / PDF preview |
| `Ctrl+F4` | Close active document **†** |

> **`Ctrl+W` does not close the tab.** In the Altium profile `Ctrl+W` places a
> **wire**. Closing the active document is `Ctrl+F4` — and that binding is not
> wired yet, so use the tab's close button.
>
> **`Ctrl+Q` does not quit.** It cycles the display unit —
> mm → mil → inch → µm → mm.

Save As has **no binding** in this profile — use the menu. (`Ctrl+Shift+S` is
Save As in the Classic profile only.)

### Edit

| Shortcut | Action |
|---|---|
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / Cut / Paste |
| `Ctrl+Shift+V` | Smart Paste |
| `Ctrl+D` | Duplicate |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Delete` | Delete selection |
| `Backspace` | Delete selection |
| `Ctrl+R` | Rubber-stamp copy **†** |
| `Insert` | Copy attributes / add vertex **†** |
| `F2` | In-place edit selected text **†** |
| `DoubleClick` | See below **‡** |

> **Redo is `Ctrl+Y`, not `Ctrl+Shift+Z`.** `Ctrl+Shift+Z` is unbound.
>
> **`F2` does not start in-place text editing.** That binding is not wired.
> In-place editing starts on **double-click** of a label or text note —
> see [Schematic Editing](Schematic-Editing).

The profile declares `DoubleClick` → *edit object properties*, but that is a
gesture the keymap never resolves, and double-click does **not** open a
properties dialog. What double-click actually does on the schematic canvas:

- on a **label** or **text note** — starts in-place text editing;
- on a **child-sheet symbol** in Select mode — opens that sheet;
- while a multi-click shape tool is armed — commits the shape.

### Transform

| Shortcut | Action |
|---|---|
| `Space` | Rotate selection 90° |
| `Shift+Space` | Rotate selection (bound to "rotate clockwise"; currently performs the same 90° rotation as `Space`) |
| `X` | Mirror horizontally |
| `Y` | Mirror vertically |

Rotate and mirror apply **only when exactly one symbol is selected**. See
[Schematic Editing](Schematic-Editing).

### Placement

| Shortcut | Action |
|---|---|
| `P P` | Components panel / place component |
| `P W` | Place wire |
| `Ctrl+W` | Place wire |
| `P N` | Place net label |
| `P V N` | Place Generic No-ERC directive **†** |
| `P V K` | Place Compile Mask directive **†** |
| `Tab` | Edit properties of the object being placed |
| `Enter` | Commit whichever multi-click buffer is armed (lasso selection, polyline) |
| `Escape` | Cancel the current tool / stage |

The Altium profile has **no binding for bus, text, junction, power port or
the shape tools** — reach those from the [Active Bar](Active-Bar), or switch
to the Classic profile.

### Modify

| Shortcut | Action |
|---|---|
| `M M` | Move object **†** |
| `E W` | Break wire **†** |

### View

| Shortcut | Action |
|---|---|
| `Home` | Zoom to fit |
| `Ctrl+PageDown` | Zoom to fit (show all design objects) |
| `G` | Open the grid picker |
| `Ctrl+Shift+G` | Toggle visible grid |
| `Shift+E` | Toggle electrical grid (snap hotspots) |
| `Ctrl+Q` | Cycle display unit |
| `F9` | Toggle AutoFocus |
| `PageUp` / `PageDown` | Zoom in / out at cursor **†** |
| `End` | Refresh / redraw **†** |
| `Shift+G` | Cycle snap grid backward **†** |
| `Ctrl+M` | Measure distance **†** |

> **`PageUp` / `PageDown` do not zoom.** Those bindings are not wired. Use the
> scroll wheel.

### Select

| Shortcut | Action |
|---|---|
| `Ctrl+A` | Select all |
| `Shift+F` | Find Similar Objects **†** |
| `Ctrl+Shift+X` | Toggle Cross Select Mode **†** |
| `Shift+Click` | Add object to the selection **‡** |

`Shift+Click` works because the canvas handles the modifier itself
(`Ctrl+Click` does the same). The profile also declares
`Alt+Click` → *highlight related net objects*, but nothing implements it:
the canvas ignores Alt entirely and the command has no handler. **`Alt+Click`
does nothing.**

There is **no default binding for cycling the selection mode** in either
profile. See [Selection and Filter](Selection-and-Filter).

### Search, design & panels

| Shortcut | Action |
|---|---|
| `Ctrl+F` | Find text |
| `Ctrl+H` | Find and replace |
| `Ctrl+Shift+P` | Open command palette |
| `Ctrl+,` | Open preferences |
| `F8` | Run ERC |
| `F5` | Open net colour palette |
| `T A` | Annotate schematic (dialog) |
| `T A E` | Reset schematic designators |
| `Alt+A` | Annotate schematic quietly (incremental) |
| `Shift+Alt+A` | Force annotate all schematics (reset & renumber) |
| `F1` | Keyboard shortcut reference |
| `Shift+F1` | Keyboard shortcut reference |
| `F3` | Find next **†** |
| `R I` | Report Manager / BOM **†** |
| `T P` | Open schematic preferences **†** |
| `F11` | Toggle Properties panel **†** |
| `F12` | Toggle schematic filter panel **†** |
| `Shift+F12` | Toggle schematic list panel **†** |
| `F4` | Toggle floating panels **†** |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous document tab **†** |
| `Ctrl+Space` | Cycle wiring mode **†** |

Tabs are switched and undocked with the mouse — see
[Multi-window Editing](Multi-window-Editing) and
[Docking and Panels](Docking-and-Panels).

> **`Ctrl+Shift+P` is the command palette, not Export PDF.** Printing / PDF is
> `Ctrl+P`.
>
> **`F1` opens the in-app shortcut reference**, not this wiki.

See [ERC and Validation](ERC-and-Validation), [Annotation](Annotation), and
[Net Color Pen](Net-Color-Pen) for what `F8`, the annotate keys, and `F5` do.

---

## Classic profile

Single-key placement, closer to a traditional EDA keymap. Select it in
**Preferences ▸ Keyboard Shortcuts ▸ Profile**, then press **Save** — the
switch does not take effect until you do.

### Placement

| Shortcut | Action |
|---|---|
| `W` | Place wire |
| `B` | Place bus |
| `L` | Place local net label |
| `T` | Place text |
| `A` | Place symbol (components panel) |
| `P` | Place power symbol **†** |
| `J` | Place junction **†** |
| `Q` | Place no-connect flag **†** |
| `Z` | Place wire-to-bus entry **†** |
| `Ctrl+L` | Place global label **†** |
| `H` | Place hierarchical label **†** |
| `S` | Draw hierarchical sheet **†** |
| `I` | Draw graphic line **†** |
| `Shift+B` | Place design block **†** |

> In the Classic profile `P` places a **power symbol**, not a component —
> component placement is `A`.

### Edit & transform

| Shortcut | Action |
|---|---|
| `R` | Rotate selection 90° |
| `Shift+R` | Rotate selection (bound to "rotate clockwise"; same 90° rotation as `R`) |
| `X` / `Y` | Mirror horizontally / vertically |
| `Delete` | Delete selection |
| `Ctrl+D` | Duplicate |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / Cut / Paste |
| `Ctrl+Shift+V` | Paste special |
| `E` | Properties / edit selected object **†** |
| `M` | Move **†** |
| `G` | Drag while keeping connections **†** |
| `F` / `U` / `V` | Edit footprint field / reference designator / value **†** |
| `O` | Autoplace fields **†** |
| `D` | Open datasheet **†** |
| `Insert` | Repeat last item **†** |
| `Shift+Space` | Cycle wire/bus/graphic-line mode |
| `/` | Switch segment posture **†** |
| `Backspace` | Undo last segment **†** |

### View & navigation

| Shortcut | Action |
|---|---|
| `Home` | Zoom to fit |
| `Ctrl+Home` | Zoom to all objects **†** |
| `F1` | Zoom in at cursor **§** |
| `F2` | Zoom out at cursor **†** |
| `Ctrl+F5` | Zoom to selection area **†** |
| `F4` | Center on cursor **†** |
| `F5` | Refresh / redraw **†** |
| `Space` | Reset local coordinates **†** |
| `Ctrl+Shift+G` | Toggle visible grid |
| `Ctrl+Q` | Cycle display unit |
| `N` / `Shift+N` | Next / previous grid **†** |
| `Alt+1` / `Alt+2` / `Alt+4` | Fast grid 1 / 2 / cycle **§** |
| `PageUp` / `PageDown` | Previous / next sheet **†** |
| `Alt+Left` / `Alt+Right` | Sheet navigation back / forward **†** |
| `Alt+Backspace` | Leave sheet **†** |
| `Alt+Up` | Navigate up hierarchy **†** |

> **`F1` does not zoom in.** The app's hardcoded `F1` handler takes the key
> before the keymap sees it, so `F1` opens the shortcut reference overlay in
> this profile too, and the "zoom in" binding never fires. Neither `F1` nor
> `F2` zooms — use the scroll wheel.

### File, select & other

| Shortcut | Action |
|---|---|
| `Ctrl+N` | New project |
| `Ctrl+O` | Open document |
| `Ctrl+S` / `Ctrl+Shift+S` | Save / Save as |
| `Ctrl+P` | Print / PDF preview |
| `Ctrl+A` | Select all |
| `Ctrl+Shift+A` | Unselect all **†** |
| `Ctrl+F` | Find |
| `F3` / `Shift+F3` | Find next / previous **†** |
| `Ctrl+G` | Show/hide search panel **†** |
| `Ctrl+Shift+P` | Open command palette |
| `Ctrl+,` | Open preferences |
| `Escape` | Cancel the current tool |
| `F8` | Run ERC |
| `F9` | Toggle AutoFocus |
| `Alt+A` | Annotate schematic quietly |
| `Shift+Alt+A` | Force annotate all schematics |
| `Ctrl+E` | Edit selected symbol in Symbol Editor **†** |
| `Ctrl+Shift+E` | Edit library symbol **†** |
| `Ctrl+Shift+F` | Import graphics **†** |
| `` ` `` / `~` | Highlight / clear net highlighting **†** |
| `Tab` / `Shift+Tab` | Next / previous item on highlighted net **†** |
| `Ctrl+4` / `Alt+3` | Select / expand connection, select node **§** |

> **§** — `Ctrl`/`Alt` + a digit `1`–`8` is handled by the app before the
> keymap ever sees it, so these bindings never reach their command. `Ctrl+4`
> **stores selection memory slot 4** and `Alt+1` / `Alt+2` / `Alt+3` / `Alt+4`
> **recall slots 1–4**. Rebinding the command in a custom profile will not
> help — pick a trigger that isn't a `Ctrl`/`Alt` digit. See
> [Keys that are not part of the keymap](#keys-that-are-not-part-of-the-keymap).

---

## Footprint editor

Both profiles bind the same three keys in the **footprint** context — they
apply only while a `.snxfpt` tab is focused:

| Shortcut | Action |
|---|---|
| `1` | Sketch mode |
| `2` | Pads mode |
| `3` | 3D view |

See [Footprint Editor](Footprint-Editor) and [Sketch Mode](Sketch-Mode).

---

## Keys that are not part of the keymap

These are handled directly by the app and are **not** rebindable through a
profile:

| Shortcut | Action |
|---|---|
| `F1` | Toggle the keyboard shortcut reference overlay |
| `Escape` | Close the deepest open modal (ERC → Annotate → Preferences → …), else reset the active tool |
| `Ctrl+1` … `Ctrl+8` | Store the current selection in memory slot 1–8 |
| `Alt+1` … `Alt+8` | Recall selection memory slot 1–8 |

---

## Contexts

Every binding carries a **context**. `Global` bindings are always live; the
others apply only when a matching surface is focused. Signex activates
contexts from the active tab — `Schematic`, `Pcb`, `Footprint` (which also
activates `Library`), and `Library` for symbol-editor and library-browser
tabs. The most specific context wins.

The shortcut editor shows each binding's context in its own column.

---

## Customizing

Open **Preferences ▸ Keyboard Shortcuts** (`Ctrl+,`, then pick *Keyboard
Shortcuts* under *System*).

The pane lists every binding in the active profile with columns
**Category · Command · Context · Shortcut · State**, plus a search box that
matches on command label, command id, or trigger text.

**Built-in profiles cannot be edited.** Rows in a built-in profile show the
state `Create custom`. To make changes:

1. Press **Create** — this copies the active profile into a new custom
   profile and activates it.
2. Find the command (use the search box).
3. Press **Edit** on its row. The **Edit Shortcut** card opens.
4. Press **Record**, then press the key combination you want. Up to three
   strokes are captured for a chord; a fourth starts a fresh capture.
5. Press **OK** to apply it to the pane. **Nothing changes until you press
   OK.**
6. Press **Save** in the Preferences footer.

> **The pane is a working copy.** Switching profile, creating a profile,
> importing one, and every rebind stay pending until you press **Save** —
> that is the step that writes the file and makes the bindings live.
> **Discard & Close** throws all of it away.

The other buttons on the **Edit Shortcut** card:

- **Stop** — ends recording, keeping what was captured.
- **Clear** — discards the captured strokes and restarts recording. It does
  *not* unbind the command; **OK** with nothing recorded is refused
  (*"Record at least one keystroke before applying."*).
- **Cancel** — closes the card without applying.

`Esc` is recorded as a key while the recorder is open, so it cannot be used
to dismiss the card — use **Cancel**.

Other controls:

- **Profile** — switch the active profile.
- **Import** / **Export** — custom profiles move as TOML files. Export works
  on a custom profile only; the built-ins cannot be exported.
- **Delete** — removes a custom profile. Deleting the active one falls back
  to the Altium built-in.

**Conflicts** are reported in the pane. Two bindings on the same trigger in
the same context show the state `Conflict`; when there are none the pane says
*"No conflicts detected in active keyboard shortcuts."* An unparseable
recorded trigger shows `Invalid`.

### The profile file

Custom profiles and the active-profile choice are saved to:

```
<config dir>/signex/keyboard_shortcuts.toml
```

The file declares a header and one or more profiles:

```toml
[signex_settings]
application = "signex"
file_kind = "keyboard_shortcuts"
version = 1

[keyboard_shortcuts]
active_profile = "my-profile"
```

Each profile carries `schema_version = 1`, a `profile_id` (lowercase ASCII,
digits, `-` and `_` only), a `profile_name`, `profile_kind`, and a list of
sections. A section has a `context` and a `bindings` table mapping trigger →
command id, plus an optional `unbind` table — an `unbind` entry suppresses
that command on that trigger, blocking a `bindings` entry for the same
command elsewhere in the profile.

Only custom profiles are written to this file; the built-ins are compiled
into the application.

---

## See also

- [Schematic Editing](Schematic-Editing) — what the editing commands do
- [Selection and Filter](Selection-and-Filter) — selection modes and the filter
- [Placement Tools](Placement-Tools) — the placement + drawing tools
- [Active Bar](Active-Bar) — the toolbar route to tools that have no default key
