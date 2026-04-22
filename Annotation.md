# Annotation

Annotation is the process of giving every symbol a unique reference
designator (`R7`, `U3`, `C12`, …). Signex's annotation is **project-wide**
— it considers every sheet in the project, not just the active one — and
follows Altium's review-and-confirm workflow. Shipped in **v0.7.0**.

## Quick actions

| Shortcut | Action |
|---|---|
| `Alt+A` | **Annotate** — fill in missing designators, leave existing ones alone |
| `Shift+Alt+A` | **Reset & Renumber** — blow away all designators, start from 1 |

Both open the Annotate dialog; nothing actually changes until you
**Accept** the proposed changes.

## The Annotate dialog

Altium-style two-column review:

```
┌──────────────────────────────────────────────────────────────────┐
│  Annotate                                                        │
├──────────────────────────────────┬───────────────────────────────┤
│  Before                          │  After                        │
├──────────────────────────────────┼───────────────────────────────┤
│  R?     (Sheet: Analog)          │  R1                           │
│  R?     (Sheet: Analog)          │  R2                           │
│  R?     (Sheet: Analog)          │  R3                           │
│  U?     (Sheet: PowerSupply)     │  U1                           │
│  C7     🔒 locked                │  C7   (unchanged)             │
│  …                               │  …                            │
├──────────────────────────────────┴───────────────────────────────┤
│                        [Reset All] [Reset & Renumber]            │
│                            [Reset Duplicates]                    │
│                                                                  │
│                                          [Cancel] [Accept]       │
└──────────────────────────────────────────────────────────────────┘
```

- **Before** column — current designator, including `?` for un-annotated
  symbols.
- **After** column — what the designator becomes if you click Accept.
- **🔒 locked** marker — symbol is excluded from annotation (its
  designator stays exactly as-is). Right-click a symbol → **Lock
  designator** to add this.
- Each row shows the sheet name for context so you can spot what's
  changing where.

## The four annotation modes

### 1. Annotate (default — `Alt+A`)

Fill in `?` designators by numbering symbols sheet-by-sheet, top-left
to bottom-right. **Never changes existing numbers.** Safe to re-run
throughout development.

### 2. Reset All (button in dialog)

Wipe every designator back to `?` — prepare for a clean renumber.
Usually followed by Reset & Renumber.

### 3. Reset & Renumber (`Shift+Alt+A`)

Same as Reset All + immediate renumber. Renumbers every non-locked
symbol from scratch, following the sheet-order rule. Use when a design
has drifted and references are scattered (`R12, R1, R47, R2` on the
same sheet).

### 4. Reset Duplicates

Only renumbers designators that collide (two `R7`s on the same project).
Leaves unique designators alone. Good for merging schematics from
different designers.

## Locking a designator

Some designators are part of the project's established identity —
`U1` is the main MCU, `BT1` is the battery. Right-click the symbol →
**Lock designator** to freeze that designator through every subsequent
Reset & Renumber pass.

Locked designators:

- Show 🔒 in the Annotate dialog
- Stay untouched by Reset All / Reset & Renumber / Reset Duplicates
- Can be unlocked via the same right-click menu

## Power ports

**Power ports are skipped.** `#PWR0001`, `#PWR0002`, … appear in
KiCad's netlist but aren't real parts — they're just visual flags for
the power-flag mechanism. Signex's annotation ignores them, both in
the proposed changes list and in the sheet symbol count.

## Sheet order

Multi-sheet annotation proceeds sheet-by-sheet. The order is:

1. Root sheet first
2. Hierarchical children in depth-first order, matching the sheet tree

Symbols within a sheet are numbered top-to-bottom then left-to-right
based on position. Ties broken by KiCad UUID (deterministic across
re-annotation runs).

## Design → Annotation menu

Full menu:

```
Design
  └── Annotation
      ├── Annotate                        Alt+A
      ├── Reset All Annotations
      ├── Reset & Renumber                Shift+Alt+A
      ├── Reset Duplicate Designators
      ├── ──────────────────────
      ├── Back-Annotate from PCB…         (v0.9+)
      └── Export Annotation Report…       (v0.9+)
```

## What annotation doesn't touch

- **Values** — `10k`, `100n`, `LM358`. Those are yours to set; annotation
  only ever touches the reference designator.
- **Footprints** — never touched.
- **Custom fields** — any extra properties (manufacturer, part number,
  cost) stay exactly as they were.
- **Net names** — untouched. A net called `VCC_3V3` remains `VCC_3V3`.

## Consistency with ERC

After annotation, ERC should pass two rules automatically:

- **MissingDesignator** — resolved, everything has a number.
- **DuplicateDesignator** — resolved, every number is unique.

Run `F8` (ERC) after Reset & Renumber to confirm.

## Undo

Annotation changes are a single undo step. `Ctrl+Z` after Accept rolls
the whole project's designators back to pre-annotate state. Useful if
the renumber result isn't what you expected.

## Troubleshooting

**"Annotate changed R7 to R12, but I wanted R7 to stay R7"** — lock
R7 (right-click → Lock designator) and re-run annotation. The lock
persists in the project file.

**"Some symbols still have `?` after annotation"** — they're either
locked, or they're power ports (intentionally skipped). Check the
Before column in the dialog.

**"Annotate dialog says 'No changes'"** — your project is already
fully annotated with no duplicates. Nothing for it to do.

**"Designators differ between KiCad and Signex after round-trip"** —
shouldn't happen. If it does, [file an issue](https://github.com/alplabai/signex/issues/new)
with both files attached.

## See also

- [ERC and Validation](ERC-and-Validation) — catches missing and
  duplicate designators
- [Schematic Editing](Schematic-Editing) — general editing flow
