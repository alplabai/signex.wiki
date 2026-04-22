# FAQ / Troubleshooting

Answers to common questions. If your issue isn't here,
[open an issue](https://github.com/alplabai/signex/issues/new) or
[ask on Discussions](https://github.com/alplabai/signex/discussions).

## Getting started

### "Is Signex free?"

Yes. Signex Community (everything shipping today) is Apache-2.0
licensed, free forever. Signex Pro — planned for v3.0 — adds Signal
AI (Claude-powered design copilot), real-time collaboration, and
cloud PLM; that'll be subscription.

### "Do I need KiCad installed?"

No. Signex is a standalone editor that reads/writes KiCad files. You
can have both installed side-by-side, or just use Signex.

### "Can I use it for commercial work?"

Yes. Apache-2.0 allows commercial use with no restrictions beyond
attribution (keep the copyright notice). No weird clauses.

### "Does it work offline?"

Yes, fully offline. Signex ships as a single binary with zero network
dependencies. Optional features (Pro's Signal AI in v3.0+) will need
a network, but the Community edition never phones home.

## File compatibility

### "Can I open KiCad 9 files?"

Yes. Full KiCad 8 and 9 support.

### "Can I open Altium `.SchDoc` files?"

Not directly yet. Export from Altium to KiCad first (there are
community converters), then open the KiCad files in Signex. Direct
Altium import is on the long-term roadmap.

### "Will Signex corrupt my KiCad file?"

No, and we take regressions on this seriously. Every save goes
through an AST-based pipeline that byte-diffs identically to KiCad's
own output on unchanged regions. If you find drift, file an issue.

### "I opened a KiCad file and it won't load."

Most likely a library path problem — a custom library is referenced
but not findable. Check **Preferences → Libraries** and add the
library's folder. Then re-open the project.

If the file genuinely doesn't parse, [file an issue](https://github.com/alplabai/signex/issues/new)
with the file attached.

## Editing

### "Shortcuts don't work."

Click on the canvas first. Shortcuts route to the focused document
tab. If a panel (Properties, Messages, etc.) has focus, shortcuts
don't reach the schematic.

### "How do I rotate a component?"

Select it, press `Space`. Also works during placement —
press `Space` while dragging a new component to rotate before
dropping.

### "How do I delete a wire segment in the middle of a run?"

Click the segment to select just that segment (not the whole run),
press `Del`. The remaining segments stay connected correctly (Signex
retopologises the net automatically).

### "How do I move a component label without moving the component?"

Click the label directly (not the symbol). You'll see a blue ghost
line from the symbol's anchor — drag the label. The symbol stays in
place.

### "Undo doesn't undo everything."

Each property edit is a separate undo step. If you made 5 field
changes, you need 5 `Ctrl+Z`s. This is deliberate — it lets you
undo specific edits without rolling back unrelated work.

### "Copy-paste between projects doesn't keep my custom symbols."

It should — Signex copies the symbol definition, not just the
reference. If the paste doesn't include the custom symbol, please
[file an issue](https://github.com/alplabai/signex/issues/new) with a
minimal reproduction.

## Rendering

### "Text is blurry on my 4K display."

Signex ships a per-monitor DPI manifest. On Windows, check Settings
→ System → Display → Scale; on macOS, System Settings → Displays.
Signex respects whatever scale you pick there. If it's still blurry,
[file an issue](https://github.com/alplabai/signex/issues/new) — we
take high-DPI rendering seriously.

### "The canvas is frozen / very slow."

Usually a GPU driver issue. Check the system tray for the version of
Signex you're running (`Help → About`), update your GPU driver,
restart. If it persists on a freshly-updated driver, file an issue
with your GPU model and driver version.

### "Colours look wrong."

**Preferences → Themes** — make sure you're on a theme you want.
Altium Dark is the default. If you've set a custom accent colour and
it's fighting with the theme, revert to a built-in theme to
isolate.

### "Power ports render oddly rotated."

Power-port labels are supposed to stay upright regardless of the
port's rotation (Altium parity — labels always readable). If a label
is sideways, [file an issue](https://github.com/alplabai/signex/issues/new)
with the project attached.

## ERC

### "ERC says there are errors but the design looks fine to me."

Look at the Messages panel's sheet context — the error might be on a
different sheet than the one you're looking at. ERC is project-wide
(v0.7).

If you genuinely disagree with ERC's finding, you can
**Preferences → ERC → Rules** and change the severity for that rule
kind, or set it to **Off** entirely.

### "I see `BadHierSheetPin` but the sheet pin is there."

Check spelling. Sheet pin names must exactly match the matching
hierarchical label on the child — case-sensitive, whitespace-sensitive.

### "Duplicate Designator errors — but I only have one `R7`."

Run **Design → Annotation → Reset Duplicate Designators**. Signex
walks the whole project and renumbers anything that collides. Or
check if `R7` exists on a different sheet.

## Multi-window

### "Dragged a tab out and can't find it."

The undocked window might be behind other windows, or on a different
monitor. `Alt+Tab` (Windows/Linux) or `Cmd+Tab` (macOS) cycles
through all Signex windows.

### "How do I re-dock an undocked tab?"

Close the window, or drag its title bar over the main window's tab
bar.

### "Undocked window's shortcuts don't work."

Focus issue — click on the undocked window's canvas first.

### "Closing the main window closed the whole app."

Intentional. On Windows/Linux, Signex exits when the main window
closes (the main window is the orchestrator for all others). macOS
matches this for consistency — Altium and other EDA tools behave the
same way.

## Annotation

### "Annotate moved `U1` to `U5`. I didn't want that."

**Design → Annotation → Annotate** (just `Alt+A`) never renumbers
existing designators — only fills in `?`. You probably ran **Reset
& Renumber** (`Shift+Alt+A`), which is the one that renumbers
everything.

To prevent `U1` from ever changing again, right-click `U1` → **Lock
designator**. Locked designators survive every annotation pass.

### "I want my designators to count per-sheet instead of per-project."

Not currently configurable. Signex follows Altium's project-wide
counting (R1 on sheet A, R2 on sheet B). Per-sheet counting is under
consideration for v1.1; open an issue if it's blocking you.

## General

### "How do I update Signex?"

Download the latest installer from the [Releases page](https://github.com/alplabai/signex/releases)
and run it. The installer (Windows `.exe`, macOS `.dmg`, Linux `.deb`)
upgrades in place.

On Linux AppImage, replace the file with the new one.

### "How do I report a bug?"

[Open an issue](https://github.com/alplabai/signex/issues/new) with:

- OS and version
- Signex version (`Help → About`)
- Steps to reproduce
- Expected vs actual behaviour
- If relevant, the project files (anonymize if proprietary)

### "Is there a Discord / Slack?"

Community chat hasn't been set up yet. Use
[GitHub Discussions](https://github.com/alplabai/signex/discussions)
for questions — answers are indexed and searchable for the next
person with the same question.

### "Is my project data sent anywhere?"

No. Signex Community is fully offline. Pro (v3.0+) will optionally
use Claude for design-copilot features — that routes through
Anthropic's API *only when you invoke the AI*, and never auto-sends
project context without your explicit action.

### "When's v0.8?"

No fixed date. Track [the issues](https://github.com/alplabai/signex/issues)
and [milestones](https://github.com/alplabai/signex/milestones) on
GitHub. See the [Roadmap](Roadmap) for what v0.8 actually contains.

### "Where's the changelog?"

Top of every GitHub Release page, or
[CHANGELOG.md](https://github.com/alplabai/signex/blob/main/CHANGELOG.md)
in the repo.
