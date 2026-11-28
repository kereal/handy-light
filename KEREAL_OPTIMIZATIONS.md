# Kereal Optimizations

A running log of every modification done on top of upstream cjpais/Handy.
Entries that no longer describe the code are struck through and kept for
history; the current fork delta is listed under "Current fork delta".

---

## Current fork delta (v0.10.2+kereal.1)

1. **Vendored `transcribe-cpp-sys` 0.4.2** — see "Vendored transcribe-cpp-sys"
   below. Carries GigaAM v4 (Zapformer) support and two Windows cross-build
   fixes.
2. **Version suffix `+kereal.1`** in `package.json`, `src-tauri/Cargo.toml`,
   `src-tauri/tauri.conf.json` (SemVer build metadata; compares equal to the
   upstream base so the updater does not advertise upstream as newer).
3. **Footer branding**: `v{version} • kereal's mod`.
4. **Windows x86_64 cross-build recipe** in `BUILD.md` (WSL + `cargo xwin`),
   plus `scripts/build-windows-portable.sh` which packs a portable tarball
   with only the `x64` + `haswell` CPU ISA DLLs.

Upstream v0.10.2 already enables the `vulkan` GPU feature for Windows x86_64
and Linux, so no manifest change is needed for the GPU backend.

---

## Vendored `transcribe-cpp-sys`

**Files:** `vendor/transcribe-cpp-sys/`, `[patch.crates-io]` in
`src-tauri/Cargo.toml`

**Why:** three changes that are not in the 0.4.2 crates.io release.

### GigaAM v4 (Zapformer encoder)

Upstream `transcribe-cpp-sys` 0.4.2 supports only the GigaAM v3 Conformer
encoder. GigaAM v4 (ai-sage, ru+en, e2e RNN-T) replaces the encoder with a
Zapformer (4/11/4 layers, staged downsampling, causal frontend, RoPE). The
Rust wrapper `transcribe-cpp 0.4.2` is arch-agnostic, so only the C++ sources
change.

The port is the standalone prototype from 70sh1/transcribe.cpp:

- commit `4d860cd81b0b4cf89973d14e6a42d8891ca47f81`
- discussion: handy-computer/transcribe.cpp#279

It touches 8 files: `src/arch/gigaam/{encoder.cpp,encoder.h,model.cpp,
weights.cpp,weights.h}`, `src/transcribe-meta.{cpp,h}` and adds
`scripts/convert-gigaam-v4.py`.

Author-verified against PyTorch: encoder max abs error 0.00057, cosine
similarity 1.000000, character-identical output on 6 RU/EN clips; tested on
CPU and Metal.

**Verified in this fork on Windows x64** (portable build, `handy.exe
-f sample.wav --model gigaam-v4-e2e-rnnt-Q8_0`):

| device | backend | load | 4.5 s clip | text |
|---|---|---|---|---|
| CPU (`--device-index 1`) | CPU | 1.37 s | 0.61 s (7.4x RT) | «Важно различать глаголы и дополнения.» |
| Vulkan (`--device-index 0`) | Vulkan0 | 23.7 s | 3.11 s (1.5x RT) | identical |

Zapformer needs no new ggml-vulkan shader — the existing conv/matmul/softmax/
norm/swiglu/rope set covers it. CPU stays the faster path on this machine
(the integrated GPU loses to the CPU on these small batch shapes and pays a
large model-upload cost), so leave the accelerator on Auto unless a discrete
GPU is in play.

### Using the model

GigaAM v4 is not in the upstream model catalog
(`@handy-computer/models` 0.2.3), so it is loaded as a custom model: drop the
GGUF into Handy's models directory and it appears in the model list.

```bash
# portable install: <exe dir>/Data/models
curl -L -o /path/to/handy/Data/models/gigaam-v4-e2e-rnnt-Q8_0.gguf \
  https://huggingface.co/70sh1/gigaam-v4-e2e-rnnt-gguf/resolve/main/gigaam-v4-e2e-rnnt-Q8_0.gguf

# regular install: %APPDATA%\com.pais.handy\models
```

The GGUF header carries `general.architecture = gigaam` and
`stt.gigaam.encoder.type = zapformer`, so Handy's GGUF prober recognises it
(`gigaam` is in `KNOWN_ARCHES`) and lists ru/en with no streaming or
translation support.

Headless check (no GUI needed):

```bash
handy.exe --list-models
handy.exe -f speech.wav --model gigaam-v4-e2e-rnnt-Q8_0
```

`--list-models` shows the custom model with a `✓` once it is on disk; the
transcription run prints the text and the chosen backend.

**Undo:** see "Dropping the vendor" below.

### Windows clang-cl/MSVC fixes

1. `ggml/src/ggml-cpu/CMakeLists.txt` (MSVC branch, `GGML_AVX_VNNI`): append
   `-mavxvnni` for clang-cl. clang-cl defines `__AVXVNNI__` but without the
   arch flag rejects `always_inline _mm256_dpbusd_avx_epi32` in `sgemm.cpp`
   when compiling `ggml-cpu-alderlake`.
2. `ggml/src/CMakeLists.txt`: link `advapi32` to each backend library and to
   `ggml-base` (the dynamic-backends/MODULE path and the static path), for
   `RegOpenKeyExA` / `RegQueryValueExA` / `RegCloseKey` in `ggml-cpu.cpp`'s
   Windows CPU-brand probe. MODULE libraries do not transitively propagate
   PRIVATE link deps of `ggml-base`, and upstream only fixed the
   static-consumer path in `cmake/transcribe-install.cmake`.

**Verify:** `cargo xwin build --release --target x86_64-pc-windows-msvc`
finishes without `sgemm.cpp` avxvnni errors or `RegOpenKeyExA` undefined
symbols.

### Dropping the vendor

```bash
git rm -r vendor/transcribe-cpp-sys
# remove the transcribe-cpp-sys line from [patch.crates-io] in
# src-tauri/Cargo.toml and let cargo resolve the crates.io 0.4.2 again
```

Do that when upstream transcribe-cpp-sys ships Zapformer (watch
handy-computer/transcribe.cpp#279) — keep the two CMake fixes vendored
until upstream carries them.

---

## Portable tarball with a filtered ISA set

**Files:** `scripts/build-windows-portable.sh`

Upstream Handy's Windows release ships every CPU backend `ggml-cpu` can
build (sandybridge, sse42, haswell, skylakex, alderlake, cannonlake,
cascadelake, icelake, x64) — ~9.5 MB and a 9-way dlopen race at startup.
The script copies only the exe, the runtime DLLs, `ggml-vulkan.dll` and the
`x64` + `haswell` CPU modules.

Output: `/tmp/handy-kereal-<version>.tar.gz` (version from `package.json`,
build metadata stripped).

---

## ~~Older cycles (history only)~~

These entries described the old dual-engine fork (ONNX `transcribe-rs` for
Parakeet/Moonshine/SenseVoice/GigaAM-v3/Canary/Cohere, the WebSocket proxy
backend, the native Windows overlay). Upstream v0.10.2 consolidated every
model on `transcribe-cpp` and replaced the overlay path; per the 2026-11-28
reset those fork features were dropped instead of carried forward:

- ~~Drop dead dependencies (`rdev`, `tungstenite`)~~ — `rdev` is back as an
  upstream dependency (v0.10.2 uses it); `tungstenite` is gone with the WS
  proxy.
- ~~Native Windows overlay / brightness pulse~~ — dropped; upstream's
  WebView overlay + `place_windows_overlay` is used instead.
- ~~WebSocket proxy backend~~ — deleted (`src-tauri/src/managers/
  ws_transcription.rs`, `src/components/settings/TranscriptionBackend.tsx`,
  related settings and commands).
- ~~Old ONNX chunking fixes for `transcribe-rs`~~ (`max_audio_ms` chunk
  caps, hangover, carry-forward) — upstream has its own chunked decode in
  `audio_toolkit/chunking.rs`.
- ~~Audit findings~~ (signal-hook, ferrous-opencc, `natural`+`strsim`,
  `reqwest` decoders) — no longer maintained; upstream owns the dep list.
