# Selection and Filter

Selection is the gateway to every editing action. Signex has box and lasso
selection, additive `Ctrl+click`, and a Selection Filter that disables whole
classes of objects.

Shortcuts below are the **Altium profile** defaults — see
[Keyboard Shortcuts](Keyboard-Shortcuts).

## The basics

| Gesture | Result |
|---|---|
| **Click** | Select one object (replace current selection) |
| **Click empty space** | Clear selection |
| **`Ctrl+click`** | Add the object to the selection, or remove it if already selected |
| **Left-drag from empty space** | Box selection |
| **`Ctrl+A`** | Select all objects on the active sheet |
| **`Esc`** | Cancel any armed tool and reset to Select |

`Ctrl+click` is the additive gesture: click an unselected object to add it,
click a selected one to drop it back out. It respects the Selection Filter —
a `Ctrl+click` on a filtered-out class does nothing. On macOS this is
`Cmd+click`. `Ctrl+click` on empty space leaves the selection alone.

> **`Shift+click` does not extend the selection.** The Altium profile declares
> `Shift+Click` for "toggle selection", but it is a *pointer gesture* — the
> keymap only resolves key sequences, so it never fires. On the canvas,
> `Shift+click` on an object behaves like a plain click (it replaces the
> selection); on empty space it does nothing. Use `Ctrl+click` instead.

> **`Ctrl+A` ignores the Selection Filter** — it selects everything on the
> sheet regardless of which chips are off.

## Selection memory

| Shortcut | Action |
|---|---|
| `Ctrl+1` … `Ctrl+8` | Store the current selection in slot 1–8 |
| `Alt+1` … `Alt+8` | Recall the selection stored in slot 1–8 |

These are handled directly by the app and are not rebindable.

## Selection modes

The schematic box-select engine knows two working modes:

| Mode | What gets selected with a box |
|---|---|
| **Inside** *(default)* | Only objects **fully inside** the rectangle |
| **Touching** | Objects that overlap the rectangle |

> **In practice you get Inside.** There is no "Outside" mode on the
> schematic, and nothing in the v0.14.0 UI switches the mode:
>
> - The Active Bar's **Select** dropdown lists *Inside Area*, *Outside Area*,
>   *Touching Rectangle* and *Touching Line*, but those four entries only
>   re-arm the Select tool — they do not change the mode.
> - A *Cycle selection mode* command exists internally, but it ships unbound
>   in both profiles, and the in-app keymap editor only lists commands that
>   already have a binding — so it cannot be reached from the UI either.
>
> Treat schematic box selection as Inside-only for now. The **footprint
> editor** has its own three-mode picker (Inside / Touching / Outside) that
> *does* work — see [Footprint Editor](Footprint-Editor).

The rest of the **Select** dropdown does work: **Lasso Select** (below),
**All** (same as `Ctrl+A`) and **Connection** (below). *Toggle Selection* is
the one dead entry — it only re-arms the Select tool.

## Connection (expand to net)

**Active Bar → Select → Connection** grows the selection along the net.
Select a wire, bus, junction or net label first, then invoke it: Signex walks
every wire, bus, junction and label reachable through shared endpoints and
selects the lot. Symbols and their pins are deliberately left out — this
picks net geometry only.

> It needs a seed. With nothing selected — or with only a symbol selected —
> **Connection** just re-arms the Select tool; it does not make the next click
> walk the net.

## Lasso (freehand)

Arm it from **Active Bar → Select → Lasso Select**. The first click anchors
the polygon; then move the cursor freely and Signex samples the path as you
go. A **second click closes and commits** it (`Enter` also commits). `Esc` or
right-click cancels.

An object joins the lasso selection when its anchor point falls inside the
polygon.

Lasso selection is useful when the objects you want aren't aligned to a
bounding box — e.g. selecting the analog section of a schematic without
grabbing the digital section adjacent to it.

The lasso respects the Selection Filter.

## Selection Filter

The functional Selection Filter is the **Selection Filter** dropdown on the
[Active Bar](Active-Bar) — two rows of six chips, one per object class.
**Turn a chip off** to stop Signex selecting objects of that class.

> The dockable **Filter** panel is a placeholder in this release — it renders
> a stub reading *"All object types enabled"* and has no controls. Use the
> Active Bar's Selection Filter dropdown.

Object classes (twelve, in the order the dropdown shows them):

| Chip | Covers |
|---|---|
| **Components** | Symbols that aren't power ports |
| **Wires** | Wires |
| **Buses** | Buses and bus entries |
| **Sheet Symbols** | Child sheet blocks and sheet pins |
| **Sheet Entries** | *(nothing — see below)* |
| **Net Labels** | Labels |
| **Parameters** | Symbol reference and value fields |
| **Ports** | *(nothing — see below)* |
| **Power Ports** | Symbols flagged as power |
| **Texts** | Text notes |
| **Drawing Objects** | Lines, rectangles, circles, arcs, polygons |
| **Other** | Junctions and no-connects |

> The **Ports** and **Sheet Entries** chips are drawn and toggle, but no
> object class maps to either, so turning them off changes nothing today.
> Bus entries filter under **Buses**, and sheet pins under **Sheet Symbols**.

The dropdown also carries an **All - On** / **All - Off** toggle that flips
every chip at once.

**Example use case:** you want to box-select all labels in a region without
grabbing the wires they're attached to. Turn everything off except **Net
Labels** → box-select → only labels are in the resulting selection.

### Filter presets

A preset is a named filter set. Clicking one **replaces** the active filter
set with the chips it holds — handy for jumping straight to a
"labels only" or "wires and buses" configuration.

Presets are defined in the [Properties Panel](Properties-Panel) under the
**Custom Selection Filters** section: **+** adds one (up to **four**), the
name field renames it, its own chip grid picks which classes it covers, and
**Delete** removes it. They persist between sessions.

Once defined, presets appear as buttons on the Selection Filter dropdown's
top row, beside the All toggle — that is where you apply them.

### The filter gates every selection path

The filter applies to single-click, `Ctrl+click`, box and lasso selection
alike. If you turn **all** classes off, nothing is selectable. (`Ctrl+A` is
the exception — it ignores the filter.)

> **A single click does not fall through to the next object.** Signex picks
> the highest-priority object under the cursor *first*, then checks it
> against the filter. If that object's class is filtered out, the click
> selects **nothing** — it does not reach past it to the object below. Box
> and lasso selection do not have this quirk: they filter the whole set, so
> the objects you left enabled are all selected.

## Multi-select edits

When multiple objects are selected (via box, lasso, `Ctrl+click` or `Ctrl+A`):

- Move applies to the entire selection as a group.
- **Rotate and mirror do not.** They act only when the selection is exactly
  one symbol — see [Schematic Editing](Schematic-Editing).

## Hit priority

When several objects overlap at the cursor, a single click selects the
highest-priority one. Priority runs:

1. Drawings (line / rect / circle / arc / polygon)
2. Sheet pins
3. Sheet blocks (child sheets)
4. Text notes
5. Labels
6. No-connects
7. Junctions
8. Bus entries
9. Buses
10. Wires
11. Symbol value field
12. Symbol reference field
13. Symbols (largest, lowest priority)

Wires and buses are hit-tested against their stroke, not their bounding box,
so a diagonal wire only picks up near the line itself. Everything else uses
its bounding box with a small margin.

> **`Alt`+click does not cycle through overlapping objects.** The Altium
> profile declares `Alt+Click` for "highlight related net objects", but it is
> a pointer gesture that never resolves, and the command is unwired. There is
> no click-cycling today. Filtering the top object's class out does **not**
> promote the one beneath it either — see below. To reach a buried object,
> box-select it or move the object on top.

## AutoFocus

`F9` toggles **AutoFocus**. With it on **and a selection present**, Signex
fades everything outside the selection's bounding box (plus a margin) behind
a translucent dark overlay.

> AutoFocus dims by *region*, not by object — it does not dim "unrelated"
> objects individually, and with nothing selected it has no visible effect.

## Not available yet

Declared in the UI or the shortcut catalog, but **not functional** in
v0.14.0:

- **Find Similar Objects** — present in the canvas right-click menu but
  greyed out; the `Shift+F` binding resolves to nothing. There is no
  "select same value / same footprint / same net" flow.
- **Clear Filter** (right-click menu) — greyed out.
- **Toggle Cross Select Mode** (`Ctrl+Shift+X`) — unwired.
- **Toggle Selection** (Select dropdown) — only re-arms the Select tool.
- **Touching box-select mode** — implemented, but nothing in the UI reaches
  it; schematic box selection is Inside-only. See *Selection modes* above.
- **Unselect all** (`Ctrl+Shift+A`, Classic profile) — unwired. Use `Esc`.
- **Select / expand connection** and **select node** (`Ctrl+4` / `Alt+3`,
  Classic profile) — these *keys* do nothing. `Ctrl+1`–`8` and `Alt+1`–`8`
  are claimed by selection memory before any profile sees them, and neither
  command has a handler. The feature itself is reachable from
  **Active Bar → Select → Connection** — see above.

## See also

- [Schematic Editing](Schematic-Editing) — what to do with a selection
- [Properties Panel](Properties-Panel) — editing properties
- [Keyboard Shortcuts](Keyboard-Shortcuts) — full cheat-sheet
- [Active Bar](Active-Bar) — where the Selection Filter and Select dropdowns live
