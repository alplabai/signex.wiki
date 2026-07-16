# Active Bar

The **Active Bar** is the floating toolbar that hovers over the editor
canvas. It's modelled on Altium Designer's equivalent — every common
placement and edit action is one click away without touching a menu.

Shipped in **v0.6.0** for the schematic. Since **v0.13** it is a
*unified* widget: the schematic, the symbol editor (`.snxsym`) and —
since **v0.14** — the footprint editor (`.snxfpt`) all build their bar
from the same underlying component, so the interaction rules below are
identical everywhere. Only the button set changes per editor.

## The core interaction — left acts, right opens

This is the one rule worth learning:

| Action | Result |
|---|---|
| **Left-click** a button | Runs its default action immediately |
| **Right-click** a button | Opens that button's dropdown menu |

Buttons that own a dropdown show a small **chevron** indicator. The
chevron is a *hint that a right-click menu exists* — it is not itself a
click target, and there is no separate ▼ zone to hit.

A few buttons have no default action of their own, so they open their
menu on **either** button: **Selection Filter** on every bar; **Snap
Options** and **Shapes** on the symbol and footprint bars; and **3D
Body** on the footprint bar. The Selection Filter and Snap Options
tooltips spell this out — *"Selection Filter (left or right click for
menu)"*.

### Last-used memory

On the **schematic** bar, the grouped placement buttons (Wiring, Power
Port, Harness, Sheet Symbol, Port / Connector, Directives, Text, Drawing
Tools) remember the **last entry you picked from the dropdown**. The
button's icon changes to match, and a left-click re-runs that entry —
Altium-style "most recent" behaviour.

**Example:** right-click **Drawing Tools** → pick **Arc**. The button now
shows the Arc icon. Left-click it → arms the Arc tool directly.
Right-click again → pick a different shape.

The symbol and footprint bars don't carry this memory — their buttons
keep a fixed icon.

## Schematic Active Bar

**13 buttons**, in 5 groups separated by thin vertical dividers:

```
[Filter] [Move] ║ [Select] [Align] ║ [Wiring] [Power] ║
[Harness] [Sheet] [Port] [Directives] ║ [Text] [Drawing] [NetColor]
```

(Names above are the buttons' tooltips; the **Drawing Tools** button's
menu is the Shapes menu.)

| Group | Buttons | Dropdown holds |
|---|---|---|
| **Filter / Move** | Selection Filter, Move / Transform | filter categories; move, rotate, flip, Z-order |
| **Select / Align** | Select, Align | selection modes; align + distribute |
| **Wiring** | Wiring, Power Port | wire, bus, bus entry, net label; the power-port styles |
| **Structure** | Harness, Sheet Symbol, Port / Connector, Directives | harness parts; sheet symbol/entry; port, off-sheet connector; parameter set, No-ERC, diff pair, blanket |
| **Annotate** | Text, Drawing Tools, Net Color | text string/frame/note; the shape tools; the net-colour palette |

### Draw-mode pill

While the **Wire** or **Bus** tool is armed, an extra pill appears at the
right end of the bar showing the current draw mode — **90°**, **45°**, or
**Any**. It is only present while one of those tools is active.

## Symbol editor Active Bar

**10 buttons** over the `.snxsym` canvas — 8 dropdown triggers, then the
two tool slots:

```
[Filter] [Snap] [Place/Move] [Select] [Align] [Pin] [Text] [Shapes] ║ [Select] [Place Pin]
```

The trailing **Select** and **Place Pin** slots stay at the end for
quick single-click access. Pure-graphics tools (Line / Arc / Circle /
Rectangle) live inside the **Shapes** dropdown to keep the bar slim.

## Footprint editor Active Bar

The same **8 dropdown triggers** lead the bar — Selection Filter, Snap
Options, Place / Move, Select, Align / Distribute, **3D Body**, Text,
Shapes — followed by tool buttons that change with the editor's mode.

**Pads mode:**

```
… ║ [Select] ║ [Place Pad] [Place Via] [Place String]
```

**Sketch mode** — the bar is *context-sensitive*. With nothing selected
it reads:

```
… ║ [Select] ║ [Line] [Rectangle] [Rounded Rect] [Circle] [Arc] [Tangent Arc] ║ [Fillet] [Trim] ║ [dimension input] [Linetype]
```

Select something and a **Modify** group appears: Mirror, Offset,
Rectangular Pattern, Circular Pattern, and **Make Pad from Profile**.
Constraint buttons appear the same way — only the constraints your
current selection can actually accept are shown, rather than a wall of
inert buttons.

The **Linetype** button is a tri-state pill cycling
Normal → Construction → Centerline → Normal.

**3D View mode** shows the 8 dropdown triggers only.

## Z-order

Z-order lives in the **Move / Transform** dropdown (right-click the Move
button), not as dedicated bar buttons:

| Entry | Action |
|---|---|
| **Bring To Front** | Move selection above everything |
| **Send To Back** | Move selection below everything |
| **Bring To Front Of** | Arms a picker — click another object, selection moves just above it |
| **Send To Back Of** | Arms a picker — click another object, selection moves just below it |

The two picker entries show a **gray-X cursor** while armed so you know
Signex is waiting for a second click.

## Context-aware enable/disable

Buttons grey out when their action can't apply:

- **Move / transform / align / distribute** — need at least one selected
  object.
- **Clear Net Color / Clear All Net Colors** — need at least one net that
  actually carries a colour override. The seven colour pickers and Custom
  Color stay always-on; they're the "arm and paint" phase.

A greyed button ignores left-clicks, but its **right-click dropdown still
opens** — so you can always browse a menu to discover what's in it and
why it's unavailable.

## Tooltips

Hover any button to see its name. Where a button's behaviour isn't
obvious, the tooltip spells out the split — e.g. *"Text (left-click
places String, right-click for menu)"*.

## Icons

Most Active Bar icons are SVG and theme-aware — icon lookups thread the
active theme through, so accent-tinted artwork re-colours the instant you
change themes.

Tools whose SVG icon hasn't been drawn yet fall back to a Unicode glyph.
You'll see these mainly in the footprint editor — the pad / via / string
tools, the sketch constraint buttons, and the Linetype pill.

## Limitations

- **The button set is fixed.** Reordering or adding/removing Active Bar
  buttons isn't supported.
- **Mouse-driven.** There's no keyboard tab-through of the bar itself.
  Most actions also have a keyboard shortcut, and **shortcuts are
  user-configurable as of v0.14** — see
  [Keyboard Shortcuts](Keyboard-Shortcuts).

## See also

- [Placement Tools](Placement-Tools) — what each placement button
  actually does
- [Schematic Editing](Schematic-Editing) — general editing flow
- [Keyboard Shortcuts](Keyboard-Shortcuts) — shortcut profiles and the
  in-app keymap editor
