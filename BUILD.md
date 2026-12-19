# Build Instructions

This guide covers how to set up the development environment and build Handy from source across different platforms.

## Prerequisites

### All Platforms

- [Rust](https://rustup.rs/) (latest stable)
- [Bun](https://bun.sh/) package manager
- [Tauri Prerequisites](https://tauri.app/start/prerequisites/)
- [CMake](https://cmake.org/download/) (must be on `PATH`):
  - macOS: `brew install cmake`
  - Windows: `winget install Kitware.CMake`
  - Linux: included in the package lists below

### Platform-Specific Requirements

#### macOS

- Xcode Command Line Tools
- Install with: `xcode-select --install`

#### Windows

- Microsoft C++ Build Tools: Visual Studio 2019/2022 with C++ development
  tools, or Visual Studio Build Tools 2019/2022
- [Vulkan SDK](https://vulkan.lunarg.com/sdk/home) from LunarG — required to
  build the Vulkan GPU backend (`vulkan-shaders-gen` needs the SDK's headers
  and `glslc`):

  ```powershell
  winget install KhronosGroup.VulkanSDK
  ```

  Open a new terminal afterward so `VULKAN_SDK` is set.

> [!NOTE]
> Windows' 260-character path limit used to break the native Vulkan build in
> most checkouts. Since `transcribe-cpp` 0.1.3 the build works around it
> automatically (it compiles through a short NTFS junction — no admin rights
> or setup needed), so a normal checkout just builds. If you still hit
> path-limit errors, see
> [Windows build fails with path-limit errors](#windows-build-fails-with-path-limit-errors-msb3491--ftk1011--msb6003)
> in Troubleshooting.

#### Linux

- Build essentials
- ALSA development libraries
- Install with:

  ```bash
  # Ubuntu/Debian
  sudo apt update
  sudo apt install build-essential clang libclang-dev libevdev-dev libasound2-dev pkg-config libssl-dev libvulkan-dev vulkan-tools glslc spirv-headers glslang-tools libgtk-3-dev libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev libgtk-layer-shell0 libgtk-layer-shell-dev patchelf cmake

  # Fedora/RHEL
  sudo dnf groupinstall "Development Tools"
  sudo dnf install alsa-lib-devel pkgconf openssl-devel vulkan-devel glslc \
    clang clang-devel libevdev-devel \
    spirv-headers-devel spirv-tools-devel glslang \
    gtk3-devel webkit2gtk4.1-devel libappindicator-gtk3-devel librsvg2-devel \
    gtk-layer-shell gtk-layer-shell-devel \
    cmake

  # Arch Linux
  sudo pacman -S base-devel clang libevdev shaderc spirv-headers glslang alsa-lib pkgconf openssl vulkan-devel \
    gtk3 webkit2gtk-4.1 libappindicator-gtk3 librsvg gtk-layer-shell \
    cmake
  ```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone git@github.com:cjpais/Handy.git
cd Handy
```

### 2. Install Dependencies

```bash
bun install
```

### 3. Start Dev Server

```bash
bun tauri dev
```

### 4. Build for Production

```bash
bun run tauri build
```

This compiles a release binary and generates platform-specific bundles (deb, rpm, AppImage on Linux; dmg on macOS; msi on Windows).

## Windows x86_64 cross-build from WSL (this dev machine)

Handy's Windows binary is cross-compiled from this WSL environment with
`cargo xwin` (no MSVC needed — clang-cl + the xwin SDK do the job).

**Prerequisites (already set up on this machine):**

- `cargo-xwin` installed; the xwin SDK is cached under `~/.cache/cargo-xwin`.
- `llvm-rc` on `PATH`, symlinked as
  `~/.local/bin/llvm-rc -> /usr/lib/llvm-19/bin/llvm-rc` (compiles the exe's
  icon/version resources; without it the build fails with `program not found`).
- Vulkan SDK headers cached under `~/.cache/vulkansdk-win` (headers +
  `lib-x64/vulkan-1.lib`), used for the `vulkan` feature that upstream enables
  for Windows x86_64.
- System `glslc` (SPIR-V compiler) and CMake's SPIR-V headers — the
  `vulkan-shaders-gen` helper builds with the host (Linux) compiler, so no
  Windows-side `glslc` and no Wine are needed.
- A clean SPIRV include dir for the cross-target build (see the
  `GGML_VULKAN_SPIRV_INCLUDE_DIR` flag below): the system `SPIRV-Headers`
  config puts the host `/usr/include` into the ggml-vulkan include path,
  which makes clang-cl resolve `<stdint.h>` to the host glibc header and
  fail with `bits/libc-header-start.h' file not found`. Pointing the target
  at `~/.cache/vulkansdk-win/spirv-inc/` (a symlink to `/usr/include/spirv`)
  keeps the shader headers reachable without leaking `/usr/include`:

```bash
mkdir -p ~/.cache/vulkansdk-win/spirv-inc
ln -sfn /usr/include/spirv ~/.cache/vulkansdk-win/spirv-inc/spirv
```

**Build (production binary with the frontend embedded):**

First rebuild the frontend — `dist/` is gitignored and the release build
embeds whatever is there, so a stale `dist/` silently ships the old UI:

```bash
bun install
bun run build
```

Then cross-compile:

```bash
cd src-tauri
CARGO_BUILD_JOBS=2 NUM_JOBS=2 \
  PATH="$HOME/.local/bin:$PATH" \
  TRANSCRIBE_CMAKE_ARGS="-DVulkan_INCLUDE_DIR=$HOME/.cache/vulkansdk-win/include -DVulkan_LIBRARY=$HOME/.cache/vulkansdk-win/lib-x64/vulkan-1.lib -DVulkan_GLSLC_EXECUTABLE=/usr/bin/glslc -DGGML_VULKAN_SPIRV_INCLUDE_DIR=$HOME/.cache/vulkansdk-win/spirv-inc" \
  cargo xwin build --release \
    --target x86_64-pc-windows-msvc \
    --features tauri/custom-protocol
```

After the relink, confirm the fresh UI made it in (the asset hash must be in
the exe): `strings handy.exe | grep <hash-from-bun-output>` — the `main-*.js`
name from the frontend build appears verbatim in the binary.

- `--features tauri/custom-protocol` is **mandatory**: without it Tauri
  compiles in dev mode and the WebView tries to load `http://localhost:1420`
  (the Vite dev server) instead of the embedded `dist/` assets — the app
  opens but shows "can't load this page" and does nothing.
- `CARGO_BUILD_JOBS=2 NUM_JOBS=2` caps the build's memory. The Vulkan shader
  generator emits a ~216 MB `mul_mm.comp.cpp` (4.2M lines) that the clang
  frontend cannot compile within ~6 GB of RAM; the machine has 15 GB, so the
  Vulkan build fits — but keep the jobs caps anyway.
- `transcribe-cpp` 0.6.0 is used via a vendored `transcribe-cpp-sys` 0.6.0
  carrying two Windows cross-build fixes upstream misses in the
  clang-cl/MSVC path (`-mavxvnni` for the `ggml-cpu` alderlake target, and
  `advapi32` for the dynamic-backends CPU-brand probe) — see the
  `[patch.crates-io]` comment in `src-tauri/Cargo.toml`. GigaAM v4 is
  upstream in 0.6.0, so no fork model port is needed.

Output: `src-tauri/target/x86_64-pc-windows-msvc/release/handy.exe` with the
`ggml*.dll` / `transcribe.dll` runtime libraries next to it.

**Portable tarball:** `scripts/build-windows-portable.sh` collects the exe and
the runtime DLLs (keeping only the x64 + haswell CPU ISA variants) into
`/tmp/handy-kereal-<version>.tar.gz`.

**Installing to the Windows machine** (Windows disk is mounted at `/mnt/c`):

1. Quit Handy completely first (tray icon → Quit). The exe is locked while
   the app runs and `cp` fails with "Permission denied".
2. Copy the binary and runtime libraries:

```bash
DEST=/mnt/c/Users/MAX/AppData/Local/Handy
SRC=src-tauri/target/x86_64-pc-windows-msvc/release
cp "$SRC/handy.exe" "$DEST/"
for f in "$SRC"/ggml*.dll "$SRC/transcribe.dll"; do cp "$f" "$DEST/"; done
```

**Note for agent sessions:** long builds launched in the background get killed
when the launching shell exits — use `setsid nohup ... > log 2>&1 </dev/null &`
and monitor the log file. Foreground runs with `timeout` also work.

## Linux Install (from source)

The raw binary (`src-tauri/target/release/handy`) cannot run standalone — it needs Tauri resource files (tray icons, sounds, VAD model) to be co-located at the expected path.

**Install from the deb bundle** (works on any Linux distro):

```bash
cd /tmp
ar x /path/to/Handy/src-tauri/target/release/bundle/deb/Handy_*_amd64.deb data.tar.gz
tar xzf data.tar.gz
sudo cp usr/bin/handy /usr/bin/
sudo cp -a usr/lib/. /usr/lib/
sudo cp -r usr/share/icons/hicolor/* /usr/share/icons/hicolor/
sudo cp usr/share/applications/Handy.desktop /usr/share/applications/
```

The runtime libraries live in the app-private `/usr/lib/Handy/` (on the binary's rpath), so no `ldconfig` step is needed.

After subsequent rebuilds, copy the binary and any refreshed runtime libraries:

```bash
sudo cp src-tauri/target/release/handy /usr/bin/
sudo mkdir -p /usr/lib/Handy
sudo cp -a src-tauri/transcribe-libs/. /usr/lib/Handy/
```

Resources only need re-copying if they change upstream (new icons, sounds, models, etc.).

## Troubleshooting

### macOS Accessibility remains enabled after a local rebuild

Local builds use the ad-hoc `signingIdentity: "-"`. A rebuild can have a new macOS code
identity while the old **System Settings > Privacy & Security > Accessibility** entry
remains visibly enabled, leaving Handy on `Waiting...`.

After installing the final bundle at `/Applications/Handy.app`, quit Handy, clear only its
stale Accessibility record, then reopen it:

```bash
osascript -e 'tell application id "com.pais.handy" to quit' || true
tccutil reset Accessibility com.pais.handy
open /Applications/Handy.app
```

Grant Accessibility again when prompted. This does not reset Microphone or other TCC
services, and official releases normally do not need it.

For optional diagnosis, compare the designated requirements of the previous and rebuilt
bundles:

```bash
codesign -dr - /path/to/previous/Handy.app 2>&1
codesign -dr - /Applications/Handy.app 2>&1
```

An ad-hoc requirement contains a `cdhash`; a changed requirement confirms the rebuild is
not covered by the old grant. The reset procedure does not require this check.

See [issue #1618](https://github.com/cjpais/Handy/issues/1618) for the related onboarding
and stale-permission report.

### AppImage build fails on Arch / rolling-release distros

`linuxdeploy` bundles its own `strip` binary which is too old to process system libraries built with newer toolchains on rolling-release distros (Arch, CachyOS, Manjaro, EndeavourOS).

The error from Tauri:

```
Bundling Handy_*_amd64.AppImage
failed to bundle project `failed to run linuxdeploy`
```

Tauri swallows the real linuxdeploy error. To see it, run linuxdeploy manually:

```bash
cd src-tauri/target/release/bundle/appimage
~/.cache/tauri/linuxdeploy-x86_64.AppImage --appimage-extract-and-run \
  --appdir Handy.AppDir --plugin gtk --output appimage
```

**Workaround:** The binary, deb, and rpm bundles all build fine — only the AppImage step fails. To skip it:

```bash
bun run tauri build -- --bundles deb
```

Then install using the deb extraction method above.

### Windows build fails with path-limit errors (`MSB3491` / `FTK1011` / `MSB6003`)

On Windows the native build can fail partway through `transcribe-cpp-sys` with
any of these (all the same root cause):

```
error MSB3491: Could not write lines to file "...VCTargetsPath.tlog\VCTargetsPath.lastbuildstate".
Path: ... exceeds the OS max path limit. The fully qualified file name must be less than 260 characters.
```

```
FileTracker : error FTK1011: could not create the new file tracking log file:
...\vulkan-shaders-gen-build\...\cmTC_xxxxx.tlog\link.write.1.tlog.
The system cannot find the path specified.
```

```
error MSB6003: The specified task executable "CL.exe" could not be run.
System.IO.DirectoryNotFoundException: Could not find a part of the path ...
```

This is **not** a code or toolchain problem — it's Windows' legacy 260-character
path limit (`MAX_PATH`), overflowed by the Vulkan shader generator's nested
CMake build tree on top of Cargo's already-deep
`target\release\build\<crate>-<hash>\out\build\...` directory.

Since `transcribe-cpp` 0.1.3 this is mitigated automatically: the native build
compiles through a short NTFS junction under `%LOCALAPPDATA%\tcs` (created
without admin rights), so a normal checkout builds with no setup. Enabling
Windows long paths does **not** reliably help here — MSBuild's native
`FileTracker` (`tracker.exe`) ignores the long-paths flag — which is why the
junction, not the registry flag, is the fix.

If you still see the errors above, junction creation was likely blocked
(filesystem or corporate policy) — the failing build's log then contains a
`transcribe-cpp-sys: could not create short build junction ...` warning — or
your checkout is deep enough to overflow even the shortened layout. Work
around either case with a short Cargo target directory:

```powershell
# Per-shell:
$env:CARGO_TARGET_DIR = "C:\h"

# Or persist it for all future terminals (note: redirects ALL your
# Rust projects' build output, not just Handy):
[Environment]::SetEnvironmentVariable('CARGO_TARGET_DIR', 'C:\h', 'User')
```

Artifacts then land in `C:\h\release\...` instead of the repo's
`src-tauri\target\`. Open a **new terminal** if you persisted the variable —
it is only picked up by freshly started processes. Then `bun run tauri dev`
and `bun run tauri build` work normally.

### Windows `tauri build` fails at bundling with `program not found`

If the build compiles all the way to `Built application at: ...\handy.exe` and
then fails with:

```
Signing C:\...\handy.exe with a custom signing command
failed to bundle project `program not found`
```

that's the code-signing step: `tauri.conf.json` configures a custom
`signCommand` (`trusted-signing-cli`, Azure Trusted Signing) that only exists
in the release CI environment. Local development doesn't need it:

```powershell
# Development (no bundling/signing at all):
bun run tauri dev

# Or compile a release binary without the installer/signing step:
bun run tauri build --no-bundle
```
