# Installation

Pre-built installers are published with every tagged release on the
[Releases page](https://github.com/alplabai/signex/releases). Pick the one
that matches your OS and architecture.

**Signex releases are not code-signed.** Windows binaries are unsigned and
macOS binaries are ad-hoc signed but *not* notarized. Both OSes will warn you
on first launch. The steps below tell you how to get past it — read your
platform's section rather than clicking through blind.

## What ships

| Platform | Artifacts | Architectures |
|---|---|---|
| Windows | InnoSetup installer `.exe`, portable `.zip` | x86_64, aarch64 |
| macOS | `.dmg` | aarch64 (Apple Silicon) only |
| Linux | `.deb`, AppImage, portable tarball | x86_64 only |

There is **no Intel-Mac build** and **no arm64 Linux build**. See
[Build from source](Building-from-Source) if you need either.

## Windows

**Recommended:** the InnoSetup installer.

1. Download `signex-setup-x86_64-<version>.exe` (or `signex-setup-aarch64-<version>.exe`
   on ARM Windows) from the latest release.
2. Run it. The installer asks whether to install for all users or just you;
   for-all-users installs to `C:\Program Files\Signex`, a per-user install
   goes under your local app data. A Desktop shortcut is offered but is
   **unchecked** by default.
3. Launch from the Start menu.

**Portable mode:** if you'd rather avoid a system install, grab
`signex-windows-x86_64-<version>.zip` and run `signex.exe` from wherever you
unzipped it. No registry keys, no file associations, nothing installed.

**File associations:** the installer registers Signex as the handler for its
own native formats — `.snxprj`, `.snxsch`, `.snxpcb`, `.snxfpt`, `.snxsym`,
`.snxlib`, `.snxsim`, `.snxpkg`, `.snxmat`, `.snxcfg`, `.snxmod`. The keys are
written under `HKEY_CURRENT_USER`, so they apply to your account only and are
removed on uninstall.

Note that double-clicking an associated file launches Signex but does **not**
load that file — Signex does not currently take a file path from the OS. Open
your document from inside the app with **File → Open...** (`Ctrl+O`).

**SmartScreen:** the installer is unsigned, so Windows shows *"Windows
protected your PC"* the first time you run it. Click **More info** →
**Run anyway**.

## macOS

Download `signex-macos-aarch64-<version>.dmg` from the latest release.
**macOS 11 (Big Sur) or newer** is required.

1. Open the DMG. Drag `Signex.app` to the `Applications` folder.
2. First launch: right-click `Signex.app` → **Open**, then confirm in the
   dialog. Later launches open normally.
3. The app bundle declares the native `.snx*` formats, so Finder associates
   them with Signex; change that in Finder → Get Info → Open with. As on
   Windows, double-clicking a file launches Signex without loading it — use
   **File → Open...** (`Ctrl+O`).

**Why the warning?** The app bundle is *ad-hoc* signed (`codesign --sign -`).
Apple Silicon refuses to launch an entirely unsigned binary at all, so ad-hoc
signing is the minimum that lets Signex run — but it does not vouch for
origin, and the DMG carries the quarantine flag, so Gatekeeper reports
*"cannot be verified"* / *"unidentified developer"*. Proper Developer ID
signing and notarization need a paid Apple Developer membership and are not
in place yet.

If right-click → Open doesn't clear it, strip the quarantine flag manually:

```bash
xattr -d com.apple.quarantine /Applications/Signex.app
```

**Intel Macs:** no `x86_64` build is published, and the Apple Silicon `.dmg`
will **not** run on an Intel Mac — Rosetta 2 translates Intel binaries to run
on Apple Silicon, not the other way round. On an Intel Mac,
[build from source](Building-from-Source).

## Linux

Three formats, all `x86_64`:

- **Debian / Ubuntu:** `sudo dpkg -i signex_<version>_amd64.deb` — installs
  the binary to `/usr/bin/signex`, plus a `.desktop` entry, the freedesktop
  MIME types for the `.snx*` formats, and their icons. Package dependencies:
  `libc6`, `libgcc-s1`, `libxkbcommon0`, `libxkbcommon-x11-0`,
  `libwayland-client0`, `libx11-6`, `libxcursor1`, `libxrandr2`, `libxi6`,
  `libxinerama1`, `libvulkan1`. If `dpkg` complains about any of them,
  `sudo apt-get install -f` pulls them in.
- **AppImage:** `chmod +x Signex-<version>-x86_64.AppImage && ./Signex-<version>-x86_64.AppImage`
  — no install, runs from wherever you place it.
- **Portable tarball:** `signex-linux-x86_64-<version>.tar.gz` — untar and run
  `./signex` from inside. No install, no AppImage wrapper.

**Graphics:** Signex renders through `wgpu` (via iced), and the `.deb` depends
on `libvulkan1`. If startup fails with *"a suitable graphics adapter or device
could not be found"*, install your distro's Vulkan runtime
(`mesa-vulkan-drivers` / `vulkan-tools` on Debian/Ubuntu).

## Coming from KiCad?

Signex does not open `.kicad_sch` / `.kicad_pcb` / `.kicad_pro` files. It
edits its own native `.snx*` formats. Migration is a **one-way conversion**
you run once, using the separate
[signex-kicad-import](https://github.com/alplabai/signex-kicad-import)
companion tool: point it at your `.kicad_pro`, and open the resulting
`.snxprj` in Signex from then on. Your KiCad originals are left untouched.

The companion is distributed independently of Signex and is installed
separately — see its own repository for downloads and usage.

## Build from source

See [Building from Source](Building-from-Source).

## Verifying downloads

Every release ships a `SHA256SUMS.txt` file covering all published artifacts.
Verify your download before running it:

```bash
# Linux / macOS — run in the directory holding SHA256SUMS.txt and the artifact
sha256sum -c SHA256SUMS.txt --ignore-missing
```

```powershell
# Windows (PowerShell)
Get-FileHash signex-setup-x86_64-0.14.0.exe -Algorithm SHA256 | Format-List
```

The hash PowerShell prints should match the line for that file in
`SHA256SUMS.txt`.

## Troubleshooting

- **Windows SmartScreen warning** — expected; the binaries are unsigned.
  **More info** → **Run anyway**.
- **macOS "cannot be opened because the developer cannot be verified"** —
  expected; the bundle is ad-hoc signed, not notarized. Right-click →
  **Open** the first time, or run the `xattr -d` command above.
- **macOS "Signex is damaged and can't be opened"** — this is what an
  unsigned binary looks like on Apple Silicon. Re-download from the Releases
  page; the shipped DMG is ad-hoc signed and should not produce it.
- **Linux Vulkan errors** — `vulkaninfo` should list at least one physical
  device. If it doesn't, your GPU driver isn't exposing Vulkan.

If installation still fails, [open an issue](https://github.com/alplabai/signex/issues/new)
with your OS version, GPU, and the full error text.
