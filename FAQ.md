# FAQ / Troubleshooting

Answers to common questions. If your issue isn't here,
[open an issue](https://github.com/alplabai/signex/issues/new) or
[ask on Discussions](https://github.com/alplabai/signex/discussions).

## Getting started

### "Is Signex free?"

Yes. Signex Community (everything shipping today) is Apache-2.0
licensed, free forever. Signex Pro — planned for v3.0 — adds Signal
AI (Claude-powered design copilot), a plugin system, and live
collaboration; that'll be subscription. Cloud PLM (Signex 365) is a
separate, much later milestone. See the [Roadmap](Roadmap).

### "Do I need KiCad installed?"

No. Signex is a standalone editor with its own native file formats
(`.snxprj`, `.snxsch`, `.snxsym`, `.snxfpt`, `.snxlib`, `.snxpcb`). It
neither reads nor writes KiCad files, and doesn't need KiCad present.

If you have existing KiCad projects, you convert them once with the separate
[signex-kicad-import](https://github.com/alplabai/signex-kicad-import)
companion tool — see the next section.

### "Can I use it for commercial work?"

Yes. Apache-2.0 allows commercial use with no restrictions beyond
attribution (keep the copyright notice). No weird clauses.

### "Does it work offline?"

Editing is fully offline. Signex ships as a single binary, there is no
telemetry, and nothing about your design leaves the machine on its own.

The one network surface today is opt-in: the distributor adapters
(DigiKey, Mouser, LCSC, JLCPCB) call those vendors' APIs when you
configure credentials under **Tools → Preferences... → Distributor
APIs** and look a part up. Leave that pane alone and Signex makes no
network calls at all.

### "Where do I find my version?"

The window title bar — it reads `Signex <version>`, and
`• Signex <version> — N unsaved` when documents are dirty. (**Help → About
Signex** exists in the menu but isn't wired up yet.)

## File compatibility

### "Can I open KiCad files?"

No. Signex opens `.snxprj` and `.snxsch`; `.kicad_sch` / `.kicad_pcb` /
`.kicad_pro` do not open in Signex at all.

Migration is a **one-way conversion** you run once, with the optional
[signex-kicad-import](https://github.com/alplabai/signex-kicad-import)
companion tool (distributed independently, GPL-3.0-or-later). Run it against
your `.kicad_pro`, and open the resulting `.snxprj` from then on. Your KiCad
originals are not modified.

This changed at **v0.9**, the Apache-clean cutover: the KiCad parser and
writer left the main repo entirely so that Signex Community is a clean
Apache-2.0 codebase with no GPL in a consumer's build closure. See
[KiCad Compatibility](KiCad-Compatibility) and
[docs/LICENSING.md](https://github.com/alplabai/signex/blob/trunk/docs/LICENSING.md).

### "Is there a round-trip back to KiCad?"

No. Conversion is one-way, into Signex's native formats. Signex cannot write
KiCad files, so a project you migrate is a Signex project from that point on.
Keep your KiCad originals if you need to go back.

### "Why native formats instead of an existing one?"

`.snxsch` and its siblings are TOML manifests wrapping TSV bulk blocks:
line-diffable in git, one file per design, and roughly 5× smaller than the
equivalent JSON.

### "Can I open Altium `.SchDoc` files?"

Not today. A `signex-altium-import` companion — same one-way pattern as the
KiCad importer, distributed as its own repo and binary — is scoped on the
[Roadmap](Roadmap) at v4.3. That's a long way out; it is not a commitment.

### "A file won't open."

If it's a KiCad file, that's expected — see above.

If a native `.snx*` file genuinely doesn't parse,
[file an issue](https://github.com/alplabai/signex/issues/new) with the file
attached. Missing component libraries won't stop a project from opening: a
library that can't be found or read is logged and skipped, and the rest of
the project loads. Check the **Messages** panel for the warning.

## Editing

### "Shortcuts don't work."

Click on the canvas first. Shortcuts route to the focused document
tab. If a panel (Properties, Messages, etc.) has focus, shortcuts
don't reach the schematic.

If they work but do the *wrong* thing, check which profile you're on:
**Tools → Preferences...** (`Ctrl+,`) → **Keyboard Shortcuts**. Signex
defaults to the **Altium** profile, where tool shortcuts are chords (`P` `W`
for a wire). The **Classic** profile is single-key (`W` for a wire). `F1`
shows the live list for your active profile.

### "How do I rotate a component?"

Select it, press `Space` (counter-clockwise) or `Shift+Space`
(clockwise) — those are the default **Altium** profile's bindings; on the
**Classic** profile it's `R` and `Shift+R`. `X` and `Y` mirror it
horizontally / vertically on both profiles. All four also work during
placement.

### "Undo doesn't undo everything."

Each property edit is a separate undo step. If you made 5 field
changes, you need 5 `Ctrl+Z`s. This is deliberate — it lets you
undo specific edits without rolling back unrelated work.

Note redo is `Ctrl+Y`, not `Ctrl+Shift+Z`. History holds 100 entries per
document.

### "Where are Preferences?"

**Tools → Preferences...** (`Ctrl+,`). The sections are Appearance, Keyboard
Shortcuts, Electrical Rules, Distributor APIs, and Default Component Classes.

## Rendering

### "Text is blurry on my 4K display."

Signex ships a per-monitor-v2 DPI manifest on Windows. Check Settings
→ System → Display → Scale; on macOS, System Settings → Displays.
Signex respects whatever scale you pick there. If it's still blurry,
[file an issue](https://github.com/alplabai/signex/issues/new) — we
take high-DPI rendering seriously.

### "The canvas is frozen / very slow."

Usually a GPU driver issue. Note your Signex version from the title bar,
update your GPU driver, restart. If it persists on a freshly-updated driver,
file an issue with your GPU model and driver version.

Signex expects effective Vulkan 1.1 (Linux), DX12 (Windows), or Metal
(macOS) — in practice a GPU from 2014 or later. Older GPUs exposing only
legacy OpenGL may launch through a fallback path but will show rendering
glitches; they aren't supported.

### "Colours look wrong."

**Tools → Preferences... → Appearance** — make sure you're on a theme you
want. The default is **Signex**; the other built-ins are Alp Lab, VS Code
Dark, Catppuccin Mocha, GitHub Dark, Solarized Light, and Nord. If you've
imported a custom theme and it's fighting with something, switch back to a
built-in to isolate.

## ERC

### "ERC says there are errors but the design looks fine to me."

Look at the **ERC** panel — every finding's row ends with the sheet name,
the coordinates, and the sheet path, so the error might be on a different
sheet than the one you're looking at. (The **Messages** panel is a
different thing: it's the runtime log, not ERC results.) ERC is
project-wide, and since v0.14 it reads the same authoritative netlist
derivation as net colouring and export, so what it sees is what the rest
of the app sees.

If you genuinely disagree with a finding, **Tools → Preferences... →
Electrical Rules** lets you change the severity for that rule kind or turn
it off.

### "I see `BadHierSheetPin` but the sheet pin is there."

Check spelling. Sheet pin names must exactly match the matching
hierarchical label on the child — case-sensitive, whitespace-sensitive.

### "Duplicate Designator errors — but I only have one `R7`."

Check whether `R7` also exists on a different sheet — designators are
project-wide, not per-sheet.

To clear it, run **Design → Annotation → Reset Duplicate Schematic
Designators...**. Signex walks every sheet in the project (open tabs and
unopened sheets alike) and resets *only* the colliding references back to
`R?`; everything else keeps its number. Then run **Annotate Schematics
Quietly** (`Alt+A`) to fill the `?`s back in.

## Multi-window

### "Dragged a tab out and can't find it."

`Alt+Tab` (Windows/Linux) or `` Cmd+` `` (macOS — cycles windows within
the front app) gets you back to it. As of v0.14, detached windows —
modals, undocked tabs, detached panels — raise themselves to the front
when they open, so this should be rarer than it used to be.

### "How do I re-dock an undocked tab?"

Close the window, or drag its title bar over the main window's tab
bar.

### "Undocked window's shortcuts don't work."

Focus issue — click on the undocked window's canvas first.

### "Closing the main window closed the whole app."

Intentional. The main window is the orchestrator for all others, so closing
it exits Signex on every platform. It routes through the unsaved-changes
guard first: if anything is dirty, you get prompted before it quits.

## Annotation

### "Annotate moved `U1` to `U5`. I didn't want that."

**Design → Annotation → Annotate Schematics Quietly** (`Alt+A`) never
renumbers existing designators — it only fills in `?`. You probably ran
**Force Annotate All Schematics** (`Shift+Alt+A`), which is the one that
renumbers everything.

**Annotate Schematics...** opens the review-and-confirm dialog if you'd
rather see the changes before they land.

### "I want my designators to count per-sheet instead of per-project."

Not currently configurable. Signex follows Altium's project-wide
counting (R1 on sheet A, R2 on sheet B). If per-sheet counting is blocking
you, [open an issue](https://github.com/alplabai/signex/issues/new).

## General

### "How do I update Signex?"

Download the latest installer from the [Releases page](https://github.com/alplabai/signex/releases)
and run it. The installer (Windows `.exe`, macOS `.dmg`, Linux `.deb`)
upgrades in place.

On Linux AppImage, replace the file with the new one.

### "How do I report a bug?"

[Open an issue](https://github.com/alplabai/signex/issues/new) with:

- OS and version
- Signex version (from the title bar)
- Steps to reproduce
- Expected vs actual behaviour
- If relevant, the project files (anonymize if proprietary)

### "Is there a Discord / Slack?"

Community chat hasn't been set up yet. Use
[GitHub Discussions](https://github.com/alplabai/signex/discussions)
for questions — answers are indexed and searchable for the next
person with the same question.

### "Is my project data sent anywhere?"

Not by Signex itself. There's no telemetry, and no part of your design is
uploaded anywhere in the normal course of editing. The only outbound
traffic today is the distributor lookups described under
["Does it work offline?"](#does-it-work-offline) — opt-in, and they send a
part number, not your project.

Pro (v3.0+) will add Signal AI, a Claude-powered design copilot. That is
a network feature by definition and is not built yet; how it handles
design context will be documented when it ships.

### "When's the next release?"

No fixed date, and the roadmap is undated by policy — a version ships when
its scope is done. Track [the issues](https://github.com/alplabai/signex/issues)
and [milestones](https://github.com/alplabai/signex/milestones) on GitHub.
See the [Roadmap](Roadmap) for what each version contains.

### "Where's the changelog?"

Top of every GitHub Release page, or
[CHANGELOG.md](https://github.com/alplabai/signex/blob/trunk/CHANGELOG.md)
in the repo.
