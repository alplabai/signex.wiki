# Installation

Pre-built installers are published with every tagged release on the
[Releases page](https://github.com/alplabai/signex/releases). Pick the one
that matches your OS and architecture.

## Windows

**Recommended:** the InnoSetup installer.

1. Download `signex-setup-x86_64-<version>.exe` (or `-aarch64-` on ARM
   Windows) from the latest release.
2. Run it. Choose install location (default: `C:\Program Files\Signex`), decide
   whether to create a Desktop shortcut.
3. Launch from the Start menu.

**Portable mode:** if you'd rather avoid a system install, grab the
`signex-windows-x86_64-<version>.zip` and run `signex.exe` from wherever
you unzipped it. No registry touches, nothing installed.

**File associations:** the installer registers Signex as a handler for
`.kicad_sch`, `.kicad_pcb`, and `.kicad_pro`. Double-clicking those files
in Explorer opens them in Signex.

## macOS

Download `signex-macos-aarch64-<version>.dmg` from the latest release.

1. Open the DMG. Drag `Signex.app` to the `Applications` folder.
2. First launch: right-click `Signex.app` → **Open** (macOS Gatekeeper
   flags unsigned apps the first time). Future launches open normally.
3. Signex registers itself as the editor for `.kicad_sch` and `.kicad_pro`
   files — you can change this in Finder → Get Info → Open with.

**Intel Macs:** currently not shipped as a signed DMG. Build from source
(see below) — Signex runs on Intel; it's just not a release target yet.

## Linux

Two installer formats plus a tarball:

- **Debian / Ubuntu:** `sudo dpkg -i signex_<version>_amd64.deb` — installs
  to `/opt/signex`, registers `.desktop` entry and MIME types.
- **AppImage:** `chmod +x signex-<version>-x86_64.AppImage && ./signex-<version>-x86_64.AppImage`
  — no install, runs from wherever you place it.
- **Portable tarball:** `signex-linux-x86_64-<version>.tar.gz` — untar and
  run `./signex` from inside. No install, no AppImage wrapper.

**Dependencies:** Signex links against system Vulkan for GPU rendering. If
you see *"failed to find a supported graphics adapter"*, install your
distro's Vulkan runtime (`vulkan-tools`, `mesa-vulkan-drivers` on
Debian/Ubuntu).

## Build from source

See [Building from Source](Building-from-Source).

## Verifying downloads

Every release ships a `SHA256SUMS` file. Verify your download before
running:

```bash
# Linux / macOS
sha256sum -c SHA256SUMS

# Windows (PowerShell)
Get-FileHash signex-setup-x86_64-0.7.0.exe | Format-List
```

The hash in the file should match what `Get-FileHash` prints.

## Troubleshooting

- **Windows SmartScreen warning** — normal on first launch of unsigned
  binaries. Click "More info" → "Run anyway". Code signing is on the
  roadmap for v1.0.
- **macOS "cannot be opened because the developer cannot be verified"** —
  right-click → **Open** the first time, or `xattr -d com.apple.quarantine /Applications/Signex.app`.
- **Linux Vulkan errors** — `vulkaninfo` should list at least one physical
  device. If it doesn't, your GPU driver isn't exposing Vulkan.

If installation still fails, [open an issue](https://github.com/alplabai/signex/issues/new)
with your OS version, GPU, and the full error text.
