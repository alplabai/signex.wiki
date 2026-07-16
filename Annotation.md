# Annotation

Annotation is the process of giving every symbol a unique reference
designator (`R7`, `U3`, `C12`, …). Signex's annotation is **project-wide**
— it considers every sheet in the project, not just the active one — and
follows Altium's review-and-confirm workflow. Shipped in **v0.7.0**.

## Quick actions

Defaults from the **Altium** shortcut profile (all three are rebindable —
see [Keyboard Shortcuts](Keyboard-Shortcuts)):

| Shortcut | Action |
|---|---|
| `T` `A` | **Annotate Schematics…** — opens the Annotate dialog |
| `Alt+A` | **Annotate Schematics Quietly** — fills in missing designators immediately, **no dialog** |
| `Shift+Alt+A` | **Force Annotate All Schematics** — resets and renumbers everything immediately, **no dialog** |

> Of the three, only `T` `A` opens the Annotate dialog. `Alt+A` and
> `Shift+Alt+A` apply their change straight away with no review step and no
> confirmation — the Classic profile binds the same two keys to the same two
> immediate actions.
>
> The Altium profile also binds `T` `A` `E` to **Reset Schematic
> Designators…**, which opens the reset confirm described below.

The **Design → Annotation** submenu has the same entries plus
**Reset Schematic Designators…** and **Reset Duplicate Schematic
Designators…**.

## The Annotate dialog

A two-column Altium-style layout.

**Left — Schematic Annotation Configuration:**

- **Order of Processing** — four radio choices (Up Then Across, Across Then
  Down, Down Then Across, Across Then Up) with a preview diagram.
- **Process Location of** — Designator.
- **Replace Sub-Parts** — Off.
- **Matching Options** — the parameter names found on your symbols, each
  with a "Strictly" toggle.
- **Schematic Sheets To Annotate** — the open sheets, with Scope / Order /
  Start / Add Suffix columns.

**Right — Proposed Change List**, with columns **Lock | Current | Proposed
| Location**, plus an Annotation Summary underneath.

**Footer:** All On, All Off, Update Changes List, Reset All, Reset &
Renumber, Accept Changes, Close.

> Several controls on the left are presentational today. The dialog says so
> itself: *"Parameter matching is visual grouping only — the annotation
> engine ignores these checkboxes for now"* and *"Scope / Start / Suffix
> columns are visual for v0.7"*. **Order of Processing is one of them** —
> the picker records your choice and redraws the preview, but the numbering
> engine's order is fixed (see [Sheet and symbol
> order](#sheet-and-symbol-order)). Picking a different order does not
> change the result.

## The four annotation modes

### 1. Accept Changes / Annotate Quietly (`Alt+A`)

Fill in designators that still end in `?`, using a per-prefix counter
shared across the whole project. **Never changes an existing number.** Safe
to re-run throughout development.

**Accept Changes** is disabled when there is nothing to do.

### 2. Reset All (button in dialog)

Wipe every non-locked designator back to `<prefix>?`. Prepares a clean
renumber; usually followed by Reset & Renumber.

### 3. Reset & Renumber / Force Annotate All (`Shift+Alt+A`)

Reset to `?` then immediately renumber every non-locked symbol from
scratch. Use when references have drifted (`R12, R1, R47, R2` on one
sheet).

The confirm dialog warns: *"This cannot be undone through Ctrl+Z alone —
consider saving first."* Take that seriously — see [Undo](#undo).

### 4. Reset Duplicate Designators

Finds references used by more than one symbol across the whole project and
resets **just those** to `<prefix>?`. Unique designators are left alone.
Good for merging schematics from different designers.

> This mode **resets duplicates to `?`; it does not renumber them.** Run an
> annotate pass afterwards to give them numbers.

## Locking a designator

Some designators are part of the project's established identity — `U1` is
the main MCU, `BT1` is the battery.

Lock a designator with the **Lock button in the Annotate dialog's Proposed
Change List** — the leftmost column of each row. A locked row shows a tick,
displays its current designator as the proposal, and renders muted.

Accept Changes, Reset All, and Reset & Renumber all skip locked
designators and leave them exactly as they are.

> **Reset Duplicate Designators does not honour locks.** It is the one mode
> that ignores the Lock column — a locked designator that is duplicated
> elsewhere in the project still gets reset to `<prefix>?`. If you need a
> specific designator preserved, check it isn't a duplicate before running
> that mode.

> **Locks are session-only.** The lock set starts empty every time Signex
> launches and is not written to the project file or the preferences. There
> is no right-click "Lock designator" on the canvas; the dialog's Lock
> column is the only place to set one.

## Power ports

**Power ports are skipped.** Annotation ignores any symbol flagged as a
power symbol, and any reference beginning with `#` (`#PWR0001`, …). They
are excluded from the numbering passes, the duplicate scan, and the
proposed-change list.

## Sheet and symbol order

Within a sheet, symbols are numbered by **position Y, then position X, then
UUID** — top-to-bottom, then left-to-right, with UUID breaking ties so
re-annotation is deterministic. This order is fixed in the engine and is
not affected by the dialog's Order of Processing picker.

Across sheets, a single per-prefix counter is shared so numbers never
collide project-wide. A seeding pass first reads every already-annotated
symbol across all open engines, so the result doesn't depend on which sheet
is processed first. The passes then run: other open tabs → project sheets
that aren't open (parsed from disk) → the active tab.

> The processing order is **not** "root sheet first, then children
> depth-first". Sheet hierarchy does not drive annotation order.

## What annotation doesn't touch

- **Values** — `10k`, `100n`, `LM358`. Annotation only ever touches the
  reference designator.
- **Footprints** — never touched.
- **Custom fields** — manufacturer, part number, cost, and any other
  properties stay exactly as they were.
- **Net names** — untouched. A net called `VCC_3V3` remains `VCC_3V3`.

## Sheets that aren't open get written to disk

Annotation covers project sheets you never opened. Those are parsed from
disk, annotated with the shared counter, and **saved back immediately**.

This is what makes designators unique project-wide, but it has a
consequence worth knowing: those writes land on disk before you have looked
at them, and they are outside the undo history of any open tab.

## Undo

Undo does **not** cleanly roll back an annotation pass. The reset confirm
dialog says as much.

- Each open tab records its own history entry, so `Ctrl+Z` undoes the
  change **for the active tab only** — you would need to undo in each
  affected tab separately.
- Sheets that weren't open were already written to disk and cannot be
  undone from within Signex at all. Re-open the sheet and undo there, or
  restore it from version control.

Save (or commit) before a Reset & Renumber.

## Consistency with ERC

After annotation, the **Duplicate reference designator** rule should pass —
every number is unique.

Note that ERC has **no "missing designator" rule**: the duplicate rule
skips references still ending in `?`, so an un-annotated symbol is not
flagged by ERC. Use the Annotate dialog's Proposed Change List to find
symbols that still need numbers.

Run `F8` after Reset & Renumber to confirm.

## Troubleshooting

**"Annotate changed R7 to R12, but I wanted R7 to stay R7"** — lock the row
in the Annotate dialog before running, and re-run. Remember the lock is
session-only.

**"Some symbols still have `?` after annotation"** — they're either locked,
they're power ports (intentionally skipped), or their reference has no
alphabetic prefix to number from.

**"The dialog says annotation has nothing to do"** — every symbol already
carries a designator. Use Reset All or Reset & Renumber to renumber from
scratch.

**"I picked a different Order of Processing and nothing changed"** —
expected; the picker isn't wired to the engine yet.

## See also

- [ERC and Validation](ERC-and-Validation) — catches duplicate designators
- [Schematic Editing](Schematic-Editing) — general editing flow
- [Keyboard Shortcuts](Keyboard-Shortcuts) — rebinding the annotate
  commands
